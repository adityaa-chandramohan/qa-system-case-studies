# Case Study 09: Streaming Application Architectures

**Domain:** Real-Time Data & Event Streaming — Multiple Architecture Strategies
**Complexity:** Very High
**Regulatory Context:** Varies by domain — this case study covers testing strategy across five distinct streaming patterns

---

## 1. Overview

Streaming applications are fundamentally different from request-response systems. They are
stateful, order-sensitive, and often unbounded in time. A bug in a streaming pipeline may not
surface immediately — it might manifest as silent data loss, out-of-order events, or incorrect
aggregations hours or days later. This case study covers five distinct streaming architectures
and what changes about testing for each.

---

## 2. Streaming Pattern Comparison

```mermaid
graph TD
    subgraph Patterns ["Streaming Architecture Patterns"]
        PA[A: Event Streaming\nKafka / Pub-Sub]
        PB[B: Real-Time Push\nWebSocket / SSE]
        PC[C: Micro-Batch\nSpark Structured Streaming]
        PD[D: IoT Data Ingestion\nMQTT → Time-Series]
        PE[E: Video / Media Streaming\nHLS / DASH / WebRTC]
    end

    subgraph Fit ["Best Fit"]
        PA --> F1[Domain events\nAudit logs\nCDC pipelines]
        PB --> F2[Live dashboards\nNotifications\nCollaborative editing]
        PC --> F3[Analytics aggregations\nML feature pipelines]
        PD --> F4[Sensor telemetry\nFleet tracking\nSmart devices]
        PE --> F5[Video conferencing\nLive broadcasts\nVOD platforms]
    end
```

---

## 3. Pattern A — Event Streaming (Kafka / Azure Service Bus)

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Producers ["Event Producers"]
        APP1[Order Service]
        APP2[Payment Service]
        APP3[Inventory Service]
        CDC[Debezium CDC: DB Change Events]
    end

    subgraph Kafka ["Apache Kafka / Azure Event Hubs"]
        T_ORDERS[Topic: orders — 12 partitions]
        T_PAYMENTS[Topic: payments — 6 partitions]
        T_INVENTORY[Topic: inventory — 6 partitions]
        T_DLQ[Topic: dlq — Dead Letter Queue]
        SR[Schema Registry: Avro / Protobuf]
    end

    subgraph Consumers ["Event Consumers"]
        FRAUD[Fraud Detection Consumer]
        NOTIFY[Notification Consumer]
        ANALYTICS[Analytics Consumer]
        AUDIT[Audit Log Consumer]
        RECON[Reconciliation Consumer]
    end

    subgraph Processing ["Stream Processing"]
        FLINK[Apache Flink: Stateful Processing]
        KSQL[ksqlDB: SQL on Streams]
    end

    APP1 -->|"Avro message"| T_ORDERS
    APP2 -->|"Avro message"| T_PAYMENTS
    APP3 -->|"Avro message"| T_INVENTORY
    CDC --> T_ORDERS
    T_ORDERS --> FRAUD
    T_ORDERS --> NOTIFY
    T_ORDERS --> ANALYTICS
    T_ORDERS --> AUDIT
    T_PAYMENTS --> RECON
    T_ORDERS --> FLINK
    T_PAYMENTS --> FLINK
    FLINK -->|"Enriched events"| T_ORDERS
    T_ORDERS --> KSQL
    FRAUD -->|"Failed messages"| T_DLQ
    SR --> APP1
    SR --> FRAUD
```

#### Data Flow — Event Lifecycle

```mermaid
flowchart LR
    SVC([Service]) --> |"Publish OrderPlaced event\n+ Avro schema version"| SR[Schema Registry]
    SR --> |"Schema validated"| KAFKA[(Kafka Topic)]
    KAFKA --> |"Partition by orderId"| CONS[Consumer Group]
    CONS --> |"Process event"| PROC[Event Processor]
    PROC --> |"Success"| ACK[Commit offset]
    PROC --> |"Failure after 3 retries"| DLQ[Dead Letter Topic]
    DLQ --> |"Alert + manual review"| OPS[Operations]
    ACK --> |"At-least-once guaranteed"| KAFKA
```

#### Sequence Diagram — Exactly-Once Processing

```mermaid
sequenceDiagram
    participant P as Producer (Order Service)
    participant K as Kafka (Idempotent Producer)
    participant C as Consumer (Fraud Service)
    participant DB as Consumer State Store

    P->>K: Produce OrderPlaced (transactional, idempotency key)
    K-->>P: ACK (offset 1041)
    C->>K: Poll (consumer group: fraud-service)
    K-->>C: OrderPlaced (offset 1041)
    C->>DB: BEGIN transaction
    C->>DB: Process event, write result
    C->>K: Commit offset 1041 (within same transaction)
    DB-->>C: COMMIT success
    Note over C,K: If C crashes before commit: offset NOT committed
    Note over C,K: On restart: re-reads offset 1041, processes again
    Note over C,K: Idempotency key in DB prevents double-processing
```

#### State Management Diagram (Flink)

```mermaid
stateDiagram-v2
    [*] --> IDLE : Flink job started
    IDLE --> PROCESSING : Event arrives
    PROCESSING --> WINDOWING : Accumulate events in time window
    WINDOWING --> AGGREGATING : Window closes (tumbling: 5min)
    AGGREGATING --> EMITTING : Emit aggregated result
    EMITTING --> CHECKPOINTING : Periodic checkpoint (every 30s)
    CHECKPOINTING --> IDLE : Checkpoint complete
    PROCESSING --> RECOVERING : Failure detected
    RECOVERING --> CHECKPOINTING : Restore from last checkpoint
    CHECKPOINTING --> IDLE : State restored
```

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Consumer lag — processor can't keep up with producer rate | Throughput | High | High | P1 |
| Schema evolution breaks consumer (field removed in Avro) | Schema | Medium | High | P1 |
| Duplicate events processed (at-least-once without idempotency) | Delivery Semantics | Medium | High | P1 |
| Out-of-order events cause incorrect state in stateful processor | Ordering | Medium | High | P1 |
| Dead letter queue not monitored — silent data loss | Observability | High | High | P1 |
| Kafka partition rebalance causes processing pause | Availability | Medium | Medium | P2 |
| Consumer offset committed before processing complete | Consistency | Low | High | P1 |
| Flink checkpoint failure — state lost on restart | State Recovery | Low | Critical | P1 |

### Test Strategy

| Layer | Type | Tooling |
|---|---|---|
| Unit | Event processor logic in isolation | pytest, JUnit |
| Schema | Avro/Protobuf schema compatibility | Schema Registry compatibility check, buf |
| Integration | Producer → Kafka → Consumer round-trip | Testcontainers (Kafka), EmbeddedKafka |
| Delivery semantics | Exactly-once: inject crashes at various points | Custom test harness with offset tracking |
| Ordering | Out-of-order event injection | Custom producer with deliberate reordering |
| DLQ | Poison message handling, DLQ alerting | Custom test messages |
| Consumer lag | Slow consumer under high producer rate | k6 producer + Kafka consumer lag metric |
| State recovery | Kill Flink job mid-window, verify checkpoint restore | Chaos injection |

### Key Scenarios

**STRM-A-01 — At-least-once with idempotent consumer**
Inject a crash between event processing and offset commit. On restart, the event is re-delivered.
The consumer's idempotency key check must prevent double-processing effects in the state store.

**STRM-A-02 — Schema incompatibility is caught before deploy**
Remove a required field from the Avro schema. The schema registry compatibility check must reject
the registration. `buf breaking` or the registry's own check must block the producer deploy.

**STRM-A-03 — Out-of-order event handled correctly**
Events for the same order arrive out of sequence (event at T+5 arrives before T+3). The stateful
processor must handle this correctly — either buffer and reorder within the allowed lateness
window, or apply the events idempotently regardless of order.

---

## 4. Pattern B — Real-Time Push (WebSocket / Server-Sent Events)

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Clients ["Real-Time Clients"]
        BROWSER[Browser: Dashboard]
        MOB3[Mobile: Live Feed]
    end

    subgraph Gateway ["WebSocket / SSE Gateway"]
        WSGATE[WebSocket Gateway: Socket.io / native WS]
        CONN_MGR[Connection Manager]
        PRESENCE[Presence Service]
        AUTH_WS[Auth: JWT on connection upgrade]
    end

    subgraph Backend ["Backend Event Sources"]
        KAFKA2[(Kafka: Event Bus)]
        SVC4[Application Services]
        REDIS3[(Redis Pub/Sub: Fan-out)]
    end

    BROWSER -->|"WS Upgrade (JWT)"| WSGATE
    MOB3 -->|"WS Upgrade (JWT)"| WSGATE
    WSGATE --> AUTH_WS
    WSGATE --> CONN_MGR
    WSGATE --> PRESENCE
    KAFKA2 -->|"Domain events"| WSGATE
    SVC4 --> REDIS3
    REDIS3 -->|"Fan-out to subscribed connections"| WSGATE
    WSGATE -->|"Push to client"| BROWSER
    WSGATE -->|"Push to client"| MOB3
```

#### Sequence Diagram — WebSocket Connection Lifecycle

```mermaid
sequenceDiagram
    participant C as Browser Client
    participant GW as WebSocket Gateway
    participant AUTH2 as Auth Service
    participant REDIS4 as Redis Pub/Sub
    participant SVC5 as Backend Service

    C->>GW: HTTP Upgrade (GET /ws, Authorization: Bearer JWT)
    GW->>AUTH2: Validate JWT + extract userId, subscriptions
    AUTH2-->>GW: {valid: true, userId: "U-123", rooms: ["dashboard:orders"]}
    GW->>REDIS4: SUBSCRIBE channel:dashboard:orders:U-123
    GW-->>C: 101 Switching Protocols (connection established)

    Note over SVC5,C: Server pushes event
    SVC5->>REDIS4: PUBLISH channel:dashboard:orders:U-123 {event: "OrderPlaced", data: {...}}
    REDIS4-->>GW: Message received
    GW-->>C: WebSocket frame: {type: "OrderPlaced", data: {...}}

    Note over C,GW: Client sends message
    C->>GW: WebSocket frame: {type: "subscribe", channel: "inventory"}
    GW->>REDIS4: SUBSCRIBE channel:inventory:U-123
    GW-->>C: {type: "subscribed", channel: "inventory"}

    Note over C,GW: Connection lost
    C--xGW: TCP disconnect
    GW->>REDIS4: UNSUBSCRIBE all channels for U-123
    GW->>GW: Clean up connection state
```

#### Sequence Diagram — Reconnection with Message Recovery

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as WebSocket Gateway
    participant STORE as Event Store (Redis Stream)

    C->>GW: Connect (lastEventId: "evt-1040")
    GW->>STORE: XRANGE events evt-1041 + (events since disconnect)
    STORE-->>GW: [evt-1041, evt-1042, evt-1043]
    GW-->>C: Replay missed events
    GW-->>C: Switch to live stream
```

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| JWT not revalidated after token expiry on long-lived connection | Auth | High | Critical | P1 |
| Message fan-out storm — single event triggers 100K WS pushes | Scalability | Low | High | P1 |
| Client misses events during reconnection window | Reliability | High | High | P1 |
| WS connection leak — disconnected clients not cleaned up | Resource Mgmt | Medium | High | P2 |
| Message ordering not guaranteed under Redis cluster failover | Ordering | Low | Medium | P2 |
| Backpressure not applied — slow client blocks gateway thread | Flow Control | Medium | Medium | P2 |

### Key Scenarios

**STRM-B-01 — JWT expiry on live connection**
Given a client connected via WebSocket with a JWT that expires 5 minutes into the connection,
when the JWT expires, the gateway must close the connection with a `4001 Unauthorized` close code,
not continue to push data to an unauthenticated connection.

**STRM-B-02 — No events missed during reconnect**
Given a client disconnects for 30 seconds and reconnects with `lastEventId`, the gateway must
deliver all events published during the disconnection window in order, with no gaps.

**STRM-B-03 — 10,000 concurrent WebSocket connections**
Under 10,000 concurrent WebSocket connections each receiving 1 push/second, gateway CPU and
memory must remain stable and per-client push latency P99 ≤ 100ms.

---

## 5. Pattern C — Micro-Batch Streaming (Spark Structured Streaming)

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Sources ["Streaming Sources"]
        KAFKA3[(Kafka Topics)]
        FILES[(S3 / ADLS: File drops)]
    end

    subgraph SparkPipeline ["Spark Structured Streaming Pipeline"]
        INGEST[Source Reader: Kafka / File]
        TRANSFORM[Transformation: Filter, Enrich, Join]
        AGG[Aggregation: Windowed Group-By]
        STATE[State Store: RocksDB]
        WATERMARK[Watermark: Handle late data]
        SINK_WRITE[Sink Writer]
    end

    subgraph Sinks ["Output Sinks"]
        DW2[(Data Warehouse: Snowflake / Synapse)]
        KAFKA4[(Kafka: Downstream topics)]
        DELTA[Delta Lake: Lakehouse]
    end

    subgraph Checkpointing ["Fault Tolerance"]
        CP[Checkpoint Dir: ADLS / S3]
    end

    KAFKA3 --> INGEST
    FILES --> INGEST
    INGEST --> TRANSFORM
    TRANSFORM --> WATERMARK
    WATERMARK --> AGG
    AGG --> STATE
    AGG --> SINK_WRITE
    SINK_WRITE --> DW2
    SINK_WRITE --> KAFKA4
    SINK_WRITE --> DELTA
    STATE --> CP
    SINK_WRITE --> CP
```

#### Windowing and Watermark Diagram

```mermaid
sequenceDiagram
    participant E as Event Stream
    participant W as Watermark
    participant WIN as Window [10:00–10:05]
    participant OUT as Output

    E->>W: event {orderId:1, eventTime: 10:01}
    E->>W: event {orderId:2, eventTime: 10:03}
    E->>W: event {orderId:3, eventTime: 10:04}
    W->>W: Current watermark = max(eventTime) - 2min = 10:02
    Note over WIN: Window [10:00–10:05] still open (watermark < 10:05)
    E->>W: event {orderId:4, eventTime: 10:06}
    W->>W: Watermark advances to 10:04
    E->>W: event {orderId:5, eventTime: 10:08}
    W->>W: Watermark advances to 10:06 > 10:05
    WIN->>OUT: CLOSE window [10:00–10:05], emit aggregate (orders 1,2,3)
    E->>W: LATE event {orderId:6, eventTime: 10:02} — arrives at 10:09
    W->>W: eventTime 10:02 < watermark 10:06 → DROP (beyond allowed lateness)
    Note over WIN,OUT: Late data beyond watermark is dropped or sent to side output
```

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Late data beyond watermark silently dropped | Late Data | High | High | P1 |
| State store grows unbounded — OOM on long-running job | State Mgmt | Medium | High | P1 |
| Checkpoint restore fails — job reprocesses from Kafka offset | Recovery | Low | High | P1 |
| Duplicate output on exactly-once sink failure and retry | Delivery | Low | High | P1 |
| Window size mismatch between pipeline and downstream consumer expectations | Schema | Medium | Medium | P2 |
| Trigger interval too short — micro-batch overhead exceeds throughput | Performance | Medium | Medium | P2 |

### Key Scenarios

**STRM-C-01 — Late event handling**
Inject an event with an `eventTime` 3 minutes behind the current watermark. Verify it is routed
to the configured late-data side output (if enabled) and does not corrupt the already-emitted
window aggregate.

**STRM-C-02 — Checkpoint restore correctness**
Kill the Spark job mid-window. Restart from checkpoint. Verify the output is exactly the same
as if the job had run continuously — no duplicate windows, no missing events from the in-flight batch.

**STRM-C-03 — State store size under continuous load**
Run the pipeline for 24 hours. State store size must remain bounded (eviction policy working).
OOM must not occur.

---

## 6. Pattern D — IoT Data Ingestion (MQTT → Time-Series)

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Devices ["IoT Devices / Edge"]
        SENSOR1[Temperature Sensor]
        SENSOR2[Pressure Sensor]
        GPS[GPS Tracker]
        GATEWAY_EDGE[Edge Gateway: Protocol normalisation]
    end

    subgraph Ingestion ["Ingestion Layer"]
        MQTT[MQTT Broker: HiveMQ / Azure IoT Hub]
        BRIDGE[MQTT → Kafka Bridge]
        VALIDATOR[Schema Validator + Enricher]
    end

    subgraph Processing ["Stream Processing"]
        KAFKA5[(Kafka: Raw telemetry)]
        FLINK2[Flink: Anomaly Detection + Windowing]
        ALERT_SVC[Alert Service]
    end

    subgraph Storage ["Storage"]
        TSDB[(InfluxDB / TimescaleDB: Time-Series)]
        DL[(Data Lake: Parquet / Delta)]
    end

    subgraph Consumers2 ["Consumers"]
        DASH2[Live Dashboard: Grafana]
        ML[ML Feature Store]
        MAINT[Predictive Maintenance Service]
    end

    SENSOR1 -->|"MQTT publish"| GATEWAY_EDGE
    SENSOR2 --> GATEWAY_EDGE
    GPS --> GATEWAY_EDGE
    GATEWAY_EDGE -->|"MQTT over TLS"| MQTT
    MQTT --> BRIDGE
    BRIDGE --> KAFKA5
    KAFKA5 --> VALIDATOR
    VALIDATOR --> FLINK2
    FLINK2 --> ALERT_SVC
    FLINK2 --> TSDB
    FLINK2 --> DL
    TSDB --> DASH2
    DL --> ML
    FLINK2 --> MAINT
```

#### Sequence Diagram — Sensor Telemetry to Alert

```mermaid
sequenceDiagram
    participant S as Temperature Sensor
    participant GW as Edge Gateway
    participant MQTT2 as MQTT Broker
    participant K as Kafka
    participant FL as Flink Processor
    participant TSDB2 as InfluxDB
    participant AL as Alert Service

    S->>GW: Publish: temp=87°C, deviceId=D-42, timestamp=T
    GW->>GW: Normalise payload, add deviceType, location
    GW->>MQTT2: PUBLISH /devices/D-42/telemetry {temp:87, ...}
    MQTT2->>K: Bridge to Kafka topic: iot.telemetry
    K->>FL: Consume event
    FL->>FL: Windowed avg over 5min: avgTemp=84.3°C
    FL->>TSDB2: Write time-series point (deviceId, temp, timestamp)
    FL->>FL: Check threshold: avgTemp > 80°C for > 3min → ALERT
    FL->>AL: POST /alerts {deviceId: D-42, metric: temperature, value: 84.3}
    AL->>AL: Deduplicate (same device, same metric, < 10min)
    AL->>OPS: Send PagerDuty alert
```

#### Device State Machine

```mermaid
stateDiagram-v2
    [*] --> OFFLINE : Device manufactured
    OFFLINE --> PROVISIONING : Device registered in IoT Hub
    PROVISIONING --> ONLINE : First telemetry received
    ONLINE --> DEGRADED : Missed heartbeats (2 of 5)
    ONLINE --> OFFLINE : Missed heartbeats (5 of 5)
    DEGRADED --> ONLINE : Heartbeat recovered
    DEGRADED --> OFFLINE : Continued missed heartbeats
    OFFLINE --> ONLINE : Reconnection
    ONLINE --> MAINTENANCE : Manual flag set
    MAINTENANCE --> ONLINE : Flag cleared
    ONLINE --> DECOMMISSIONED : Device retired
    DECOMMISSIONED --> [*]
```

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Device clock drift — events with future or past timestamps | Time Sync | High | High | P1 |
| Burst of telemetry on reconnect floods ingestion pipeline | Back-pressure | High | High | P1 |
| Duplicate telemetry (QoS 1 at-least-once) causes duplicate alerts | Delivery | High | Medium | P2 |
| Missing heartbeat not detected — device failure silent | Device Health | Medium | High | P1 |
| MQTT broker unavailable — edge gateway must buffer locally | Availability | Low | High | P1 |
| Schema change on device firmware deployed without registry update | Schema | Medium | High | P1 |

### Key Scenarios

**STRM-D-01 — Device clock drift handling**
Given a device that publishes a telemetry event with a timestamp 10 minutes in the future
(clock drift), the ingestion pipeline must either reject the event (if drift > threshold) or
normalise the timestamp using server receive time, and must not corrupt windowed aggregations.

**STRM-D-02 — Burst reconnect does not drop events**
Given a device that has been offline for 1 hour and reconnects with 3,600 buffered events,
the ingestion pipeline must accept and process the burst without dropping events or triggering
false alerts from the temporarily high throughput.

**STRM-D-03 — Alert deduplication**
Given a device that breaches a threshold for 10 consecutive minutes, the alert service must
emit exactly one alert (not one per Flink window evaluation) until the threshold is resolved.

---

## 7. Pattern E — Video / Media Streaming (HLS / DASH / WebRTC)

### Architecture

#### Component Diagram

```mermaid
graph TD
    subgraph Ingest ["Ingest (Live / VOD)"]
        CAM[Camera / Encoder: RTMP]
        UPLOAD[VOD Upload: MP4 / MOV]
    end

    subgraph Transcoding ["Transcoding Pipeline"]
        INGEST_SVC[Ingest Service: RTMP receiver]
        TRANS[Transcoder: FFmpeg / MediaConvert]
        PACKAGER[Packager: HLS + DASH segments]
        THUMB[Thumbnail Generator]
    end

    subgraph CDN ["Content Delivery"]
        ORIGIN[Origin Server]
        CDN2[CDN: Azure Front Door / CloudFront]
        MANIFEST[Manifest Server: .m3u8 / .mpd]
    end

    subgraph Adaptive ["Adaptive Bitrate (ABR)"]
        ABR_360[360p stream]
        ABR_720[720p stream]
        ABR_1080[1080p stream]
        ABR_4K[4K stream]
    end

    subgraph WebRTC ["Real-Time (WebRTC)"]
        STUN[STUN Server]
        TURN[TURN Server]
        SFU[Selective Forwarding Unit]
    end

    subgraph Clients2 ["Clients"]
        WEB2[Web Player: HLS.js / video.js]
        MOB4[Mobile Player: AVPlayer / ExoPlayer]
        P2P[WebRTC Peer]
    end

    CAM -->|"RTMP"| INGEST_SVC
    UPLOAD --> TRANS
    INGEST_SVC --> TRANS
    TRANS --> PACKAGER
    PACKAGER --> ABR_360
    PACKAGER --> ABR_720
    PACKAGER --> ABR_1080
    PACKAGER --> ABR_4K
    PACKAGER --> MANIFEST
    PACKAGER --> ORIGIN
    ORIGIN --> CDN2
    MANIFEST --> CDN2
    CDN2 --> WEB2
    CDN2 --> MOB4
    P2P <-->|"ICE / DTLS"| STUN
    P2P <-->|"Media relay"| TURN
    P2P <-->|"SFU: forward selected streams"| SFU
```

#### Adaptive Bitrate (ABR) Sequence

```mermaid
sequenceDiagram
    participant P as Player (HLS.js)
    participant CDN3 as CDN
    participant MANIFEST2 as Manifest Server
    participant NET as Network Conditions

    P->>CDN3: GET master.m3u8 (HLS master manifest)
    CDN3-->>P: [360p, 720p, 1080p, 4K renditions + bandwidth hints]
    P->>P: Probe: start with lowest bitrate
    P->>CDN3: GET 360p/segment001.ts
    CDN3-->>P: segment (fast download — low bandwidth)
    P->>P: Measure download speed: 2 Mbps → select 720p
    P->>CDN3: GET 720p/segment002.ts
    CDN3-->>P: segment
    P->>P: Measure: 8 Mbps → upgrade to 1080p
    P->>CDN3: GET 1080p/segment003.ts

    Note over NET,P: Network degrades
    NET->>P: Bandwidth drops to 1.5 Mbps
    P->>P: Buffer level falling — downgrade
    P->>CDN3: GET 720p/segment004.ts
    CDN3-->>P: segment (faster download)
    P->>P: Buffer recovered
```

#### VOD Transcoding State Diagram

```mermaid
stateDiagram-v2
    [*] --> UPLOADED : File uploaded to origin store
    UPLOADED --> QUEUED : Job submitted to transcoder
    QUEUED --> TRANSCODING : Worker picks up job
    TRANSCODING --> PACKAGING : Segments encoded, packager starts
    PACKAGING --> PUBLISHING : Segments uploaded to CDN origin
    PUBLISHING --> AVAILABLE : Manifest updated, playback enabled
    TRANSCODING --> FAILED : Encoder error
    PACKAGING --> FAILED : Packager error
    FAILED --> QUEUED : Retry (up to 3 attempts)
    FAILED --> ERROR : Max retries exceeded
    AVAILABLE --> ARCHIVED : Content policy: archive after 1 year
    ARCHIVED --> [*]
```

### Risk Register

| Risk | Area | Likelihood | Impact | Priority |
|---|---|---|---|---|
| ABR player selects too-high bitrate — rebuffering | ABR Logic | High | High | P1 |
| Live stream ingest gap — missing segments in HLS playlist | Live Ingest | Medium | Critical | P1 |
| CDN cache miss storm — all players request origin simultaneously | CDN | Low | High | P1 |
| Transcoding produces corrupted output — black frames, audio desync | Transcoding | Low | High | P1 |
| WebRTC TURN relay overloaded — call drops for symmetric NAT users | WebRTC | Medium | High | P2 |
| DRM license server unavailable — premium content unplayable | DRM | Low | Critical | P1 |
| Manifest not updated after new segment available — playback stalls | Live | Medium | High | P1 |

### Key Scenarios

**STRM-E-01 — ABR adapts correctly to bandwidth drop**
Given a player streaming at 1080p, when network bandwidth is throttled to 1.5 Mbps (simulated
via Toxiproxy / Charles Proxy), the player must downgrade to 720p or 360p within 2 segment
fetches without a rebuffering event.

**STRM-E-02 — Live stream segment availability SLA**
Given a live encoder publishing at 2-second segments, each segment must be available on the CDN
within 6 seconds of the encoder timestamp (3-second latency budget). Monitor segment availability
continuously during a 1-hour live test.

**STRM-E-03 — Transcoding output integrity**
Given an uploaded MP4, the transcoded HLS output must pass: (a) correct duration ± 0.5s,
(b) no black frames > 100ms, (c) audio/video sync offset < 40ms, (d) valid segment checksums.
Automated with ffprobe assertions.

**STRM-E-04 — WebRTC call quality under packet loss**
Given a WebRTC peer-to-peer call, when 5% packet loss is injected (Netem / tc), the call must
degrade gracefully (lower resolution, not a dropped call) and recover within 5 seconds when packet
loss is removed.

---

## 8. Cross-Pattern Test Strategy Matrix

| Concern | Event Streaming (A) | Real-Time Push (B) | Micro-Batch (C) | IoT Ingest (D) | Video (E) |
|---|---|---|---|---|---|
| **Ordering** | Partition-level ordering, offset tracking | Redis Streams ordering, lastEventId | Watermark + event time | MQTT QoS levels, timestamp normalisation | HLS segment sequence numbers |
| **Delivery semantics** | At-least-once + idempotent consumer | At-least-once push, reconnect replay | Exactly-once with checkpoint | QoS 1 MQTT (at-least-once) | Segment retry, manifest versioning |
| **Late data** | DLQ for out-of-window events | lastEventId replay window | Watermark + allowed lateness | Clock drift tolerance | N/A (live segments are skipped) |
| **Failure recovery** | Offset commit + DLQ | Reconnect + replay from lastEventId | Checkpoint restore | Edge buffer + reconnect burst | Transcoder retry, CDN failover |
| **Observability** | Consumer lag, DLQ depth | Connected clients, push latency | Batch processing time, watermark lag | Device heartbeat, telemetry rate | Rebuffering rate, segment availability SLA |
| **Security** | Schema registry access, Kafka ACLs | JWT on WS upgrade + periodic revalidation | Checkpoint access control | MQTT TLS + device certificates | DRM license, signed CDN URLs |

---

## 9. Observability — All Patterns

### Key Metrics

| Pattern | Critical Metric | Healthy Threshold |
|---|---|---|
| Event Streaming | Consumer lag (per partition) | ≤ 10,000 messages or ≤ 60s |
| Event Streaming | DLQ depth | = 0 (any growth pages on-call) |
| Real-Time Push | Connected clients (WebSocket) | Stable (sudden drop → disconnect cascade) |
| Real-Time Push | Push latency P99 | ≤ 100ms |
| Micro-Batch | Batch processing time | ≤ trigger interval (no accumulation) |
| Micro-Batch | Watermark lag | ≤ 2× allowed lateness |
| IoT Ingest | Device heartbeat miss rate | < 1% |
| IoT Ingest | Telemetry ingest lag | ≤ 30s |
| Video | Rebuffering ratio | < 0.5% of playback time |
| Video | Segment availability latency | ≤ 6s for live |

---

## 10. Lessons & Decisions

**Consumer lag is the streaming equivalent of a queue depth — alert on it.** A Kafka consumer
group that is consistently falling behind will eventually miss its processing SLA. Instrument
consumer lag per partition and set aggressive alerting thresholds before incidents, not after.

**Dead letter queues are only useful if they are monitored.** Every streaming pipeline must
have a DLQ, and every DLQ must have an alert. A DLQ with no monitor is a silent data loss sink.

**Watermarks are a trade-off, not a guarantee.** Setting a watermark of 2 minutes means you
accept that events arriving more than 2 minutes late will be dropped or routed to a side output.
Test the late data path explicitly — it is often untested until production data surprises you.

**WebSocket JWT revalidation is almost always missing.** Most implementations validate the JWT
on connection upgrade but never again. A token that expires 1 hour into a 4-hour session will
continue to push data to an unauthenticated connection. Build periodic re-validation into the
gateway and test token expiry against live connections.

**ABR testing requires network simulation, not just unit tests.** You cannot verify adaptive
bitrate behaviour by mocking the network. Use Toxiproxy, Charles Proxy, or browser DevTools
network throttling to simulate real bandwidth conditions and verify the player's adaptation logic
behaves correctly at the boundaries.

---

## 11. References

- [Apache Kafka: Exactly-Once Semantics](https://kafka.apache.org/documentation/#semantics)
- [Apache Flink: Event Time and Watermarks](https://nightlies.apache.org/flink/flink-docs-release-1.19/docs/concepts/time/)
- [IETF RFC 6455: WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [MQTT 5.0 Specification: QoS Levels](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [Apple HLS Specification](https://developer.apple.com/documentation/http-live-streaming)
- [MPEG-DASH: Dynamic Adaptive Streaming over HTTP](https://www.iso.org/standard/83314.html)
- [WebRTC: Real-Time Communication for the Web](https://webrtc.org/)
- [Toxiproxy: Network Condition Simulation](https://github.com/Shopify/toxiproxy)
