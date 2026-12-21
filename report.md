# Greenleaf Foods (SHP04): Project Report

## 1. Architecture and why

I built a freight analytics platform for Greenleaf Foods, which ships packaged food by ocean. Its goods have a limited shelf life, so warehouse teams must re-plan as soon as a vessel slips. Three targets shaped my design: **60-second freshness**, **at least 65% on-time arrivals on every lane** and a budget of **$100 per month**.

```mermaid
flowchart LR
    O[Ocean events] --> K[Kafka on GKE] --> D[Dataflow]
    A[Air events] --> W[App Engine webhook] --> P[Pub/Sub] --> D
    D --> R[(Cloud Storage raw archive)]
    D --> L[(BigQuery live_events)] --> S[live_status view]
    F[Scheduled carrier files] --> G[(Cloud Storage)] --> B[(BigQuery tables)] --> E[Reliability reporting]
```

I used **both Kafka and Pub/Sub**. Greenleaf's ocean events go through Kafka. I also built a Pub/Sub path for air events: an App Engine webhook validates each event and publishes it to Pub/Sub, and rejects ocean events. Dataflow combines both streams, archives the incoming messages in five-minute files, validates and deduplicates them, and writes them to BigQuery. Operations staff read the latest status from the `live_status` view. Greenleaf is ocean-only, so its own data uses the Kafka path.

Separately, scheduled carrier files are stored in Cloud Storage, loaded into BigQuery and transformed with SQL into reliability tables for executives.

## 2. Service choices and trade-offs

### Kafka and Pub/Sub ([ADR 002](../docs/adr/002-kafka-vs-pubsub.md))

I kept **Kafka** for ocean events because its partitioned, retained log supports consumer groups and replay. The cost is that I have to operate brokers and persistent disks on GKE.

I used **Pub/Sub** for air events because it is managed and needs no brokers. In my Pub/Sub tests:

- The 20 events I inspected showed delays of 34–117 ms. This is a small sample of one stage, not end-to-end freshness.
- I replayed messages by seeking a subscription back 10 minutes.
- 401 messages held only 382 distinct event IDs, so unique message IDs do not remove repeated business events.

I therefore propose moving Greenleaf's ocean events to Pub/Sub (section 5).

### Lambda, not Kappa ([ADR 001](../docs/adr/001-processing-pattern.md))

Greenleaf has live events and scheduled carrier files, so I chose a streaming path and a batch path. I rejected Kappa because it would need every file turned into events and replayed consistently. The price of Lambda is two paths to monitor and a risk that their logic drifts apart.

### BigQuery, not Databricks, for reporting ([ADR 003](../docs/adr/003-bigquery-vs-databricks.md))

BigQuery is serverless and already receives both paths. I used Databricks to explore Delta Lake, time travel and machine learning, but running it in production would add data movement, cost and complexity. I also explored Spark on Dataproc; my design needs no permanent cluster.

## 3. What I tried, what failed, what I changed

**Journeys were being merged.** Grouping by `shipment_id` alone could combine separate journeys in my event-based reliability analysis. I changed the journey key to carrier, shipment, origin and destination.

**Message counts did not equal event counts.** Comparing raw and distinct events showed repeats (19 among the 401 Pub/Sub messages). The pipeline now deduplicates on `event_id` over a 10-minute period, and I reconcile counts using distinct valid events. Repeats arriving after that period still need idempotent storage.

**Events were flowing, but were not demonstrably fresh.** On 15 December the newest Greenleaf event was about 9 seconds old, but P95 event age was about 560 seconds. A Kafka lag snapshot showed only 4 messages, so there was no large backlog at that moment. I have not yet identified the cause. I also found that my alert watched only the air path. My next fix is to timestamp each stage and alert on the ocean path.

I also added Terraform, a GitHub Actions workflow (format, validation and Python tests; green on main), a Pub/Sub backlog alert with a one-minute threshold, and billing alerts.

## 4. Meeting the targets: freshness, reliability, budget

| Target | Measured | How measured | Verdict |
|---|---|---|---|
| Freshness: 60 s | P95 event age about 560 s; latest 9 s | BigQuery, 174 SHP04 events over 10 minutes | **Not demonstrated** |
| Reliability: 65% per lane | 1 of 4 lanes passes | 114 October 2026 bookings joined to schedules | **Missed** |
| Budget: $100/month | €21.87 net workshop spend; $270.53 always-on estimate | Billing report; cost model | **Always-on design misses** |

**Freshness.** The P95 age is about 500 seconds above the target. Event age is not the same as processing latency, so I would record event, receipt and BigQuery availability times, then measure P95 from receipt to availability.

**Reliability.** On-time means arrival no more than 24 hours after schedule.

| Lane | Shipments | On time | Gap to 65% |
|---|---:|---:|---:|
| GBFXT → CNSHA | 29 | 79.3% | +14.3 points |
| NLRTM → USHOU | 30 | 56.7% | −8.3 points |
| CNSHA → NLRTM | 31 | 54.8% | −10.2 points |
| CNYTN → USLAX | 24 | 45.8% | −19.2 points |

Atlas Ocean and Northwind Lines carried 48 of the 114 bookings but delivered only 18 on time (37.5%). I would review carriers lane by lane, starting with CNYTN → USLAX. The samples are small, and my platform can reveal delays but cannot control vessels ([metrics](../docs/metrics.md)).

**Budget.** From 16 November to 15 December, gross usage was €69.67 and net spend €21.87 after savings. That is workshop use, not continuous operation. Running the Kafka/GKE and Dataflow setup all month is estimated at $270.53, which is **$170.53 over budget** before variable charges. I stopped or scaled down GKE, Dataflow and Dataproc after testing ([cost estimate](../docs/cost-estimate.md)).

## 5. The redesign

This section is a proposal and has not been deployed.

### Raw archive first, then Pub/Sub

```mermaid
flowchart LR
    X[Events and sensors] --> I[Ingestion service]
    I -->|1. store| R[(Raw archive)]
    I -->|2. publish after storing| P[Pub/Sub]
    P --> D[Dataflow] --> C[(BigQuery)] --> V[Status and reports]
    P --> T[Alert processing] --> N[Warehouse team]
    R -.->|replay| P
```

Each event will be **stored in the Cloud Storage raw archive first and then published to Pub/Sub**. The ingestion service acknowledges the sender only after both steps succeed. This preserves the original message even if publishing or processing fails. A reconciliation job republishes archived events that were not published, and stable event IDs make retries safe. It also replaces the Kafka brokers I currently operate.

The trade-off is an extra write inside the 60-second budget and a storage operation per event. At about 1.5 million events a month, one write each would cost roughly $7.50 (assuming $0.005 per 1,000 writes, excluding sensors). I will load-test latency and consider small batches if cost or delay is too high.

### Response to the evolution brief

| Requirement | Design change |
|---|---|
| Temperature readings every minute; unsafe ones reach the warehouse in 60 s | Separate alert path; keep readings for one year |
| Vessel more than 12 hours late | Notify only the destination warehouse team within 5 minutes |
| Up to 25 shippers, strictly isolated | Tenant identity from credentials, access policies, deletion across all copies within 30 days ([ADR 004](../docs/adr/004-multi-tenant-isolation.md)) |
| 99.5% availability, region loss | Multi-zone services; RPO of 1 hour; proposed RTO of 4 hours ([ADR 005](../docs/adr/005-availability-and-disaster-recovery.md)) |
| Five engineers | Separate dev, test and production; remote Terraform state; reviewed pipelines ([ADR 006](../docs/adr/006-engineering-environments-and-cicd.md)) |
| Shipper API and carrier benchmarks | Per-tenant quotas; suppress lanes with fewer than five shippers ([ADR 007](../docs/adr/007-benchmark-privacy-and-api-protection.md)) |

### Cost

The platform ceiling is an average of $50 per shipper, or $1,250 a month for 25. My partial estimate gives Greenleaf about $11.38 a month: a $10.25 share of one Dataflow worker plus $1.13 of sensor storage. This **does not yet prove it fits the $100 budget**, because raw writes, API, notifications, monitoring, networking and recovery are not fully priced.

### Migration without losing data

1. Build the new path with Terraform while the Kafka path keeps serving Greenleaf.
2. Send events to both, and backfill history from the raw archive.
3. Reconcile event IDs, counts, time ranges, statuses and reliability results.
4. Test freshness, duplicates, alert routing and recovery, then switch.
5. Retire Kafka only after acceptance and the rollback window ([migration plan](../docs/redesign/migration-plan.md)).

**Riskiest step and rollback.** Switching Greenleaf's live ingestion could lose events or delay a temperature alert. I will roll back if events are unaccounted for, targets are missed or results differ without explanation. I would route Greenleaf to the old path, preserve the archive and replay affected events with idempotent writes. I would limit dual running to two weeks unless reviewed, and prevent duplicate notifications.

### What I changed after the board

At the board, I was asked to show in my v2 architecture diagram that raw data is stored in the raw archive before it moves to Pub/Sub. I updated the [v2 diagram](../docs/architecture/v2.md) so that events are stored first, then published to Pub/Sub, and only then processed. This preserves the original data for replay if publishing or processing fails.

## 6. Conclusion

I built a working platform that brings live shipment events and scheduled carrier files into BigQuery, using Kafka for ocean events and Pub/Sub for air events. It gives Greenleaf a clear view of where its risk lies: only one of four lanes meets the 65% reliability target, and CNYTN → USLAX needs attention first.

The platform does not yet meet all of Greenleaf's targets. I have not demonstrated 60-second freshness, and running my current setup continuously would exceed the $100 budget. My priorities are to measure freshness at each stage, then test the proposed raw-archive-first design with Pub/Sub against both targets before switching over.

My main lesson is that a working pipeline is not the same as a proven service. Each target needs its own measurement, monitoring and cost check.
