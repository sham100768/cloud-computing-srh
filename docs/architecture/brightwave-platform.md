
# Brightwave Electronics — Data Platform Architecture

## Architecture choice: Lambda

Brightwave requires shipment visibility within 5 minutes and at least 98% on-time reliability on every air freight lane. A Lambda architecture combines real-time tracking with batch analytics while reusing the existing BigQuery data platform.

```mermaid
flowchart LR
    subgraph speed["LIVE / SPEED LAYER"]
        events["Air shipment tracking events<br/>Future"]
        pubsub["Pub/Sub<br/>Future"]
        dataflow["Dataflow streaming<br/>Future"]
        live["BigQuery live tables<br/>Future"]
        ops["Operations dashboard<br/>5-minute freshness"]
        alerts["Reliability alerts<br/>Below 98%"]

        events --> pubsub --> dataflow --> live
        live --> ops
        live --> alerts
    end

    subgraph batch["BATCH LAYER"]
        source["Bookings and flight schedules<br/>Existing data"]
        gcs["Cloud Storage<br/>Built"]
        dataproc["Dataproc batch processing<br/>Future"]
        curated["BigQuery curated tables<br/>Built"]
        analytics["Lane reliability analytics<br/>98% target"]

        source --> gcs --> dataproc --> curated --> analytics
    end

    live --> analytics
```

## Component responsibilities

| Component | Processing type | Responsibility |
|---|---|---|
| Pub/Sub | Live | Ingest air shipment tracking events |
| Dataflow | Live | Process events continuously |
| BigQuery live tables | Live | Store recent shipment status |
| Cloud Storage | Batch | Store booking and schedule data |
| Dataproc | Batch | Process historical shipment data |
| BigQuery curated tables | Batch | Store analytical datasets |
| Operations dashboard | Live | Display current shipment status |
| Reliability analytics | Batch + live | Monitor on-time performance per lane |

## Design justification

- The live layer supports the strict 5-minute freshness requirement.
- The batch layer calculates historical arrival delays and on-time performance.
- Reliability is monitored separately for PVG → ORD, DXB → FRA and SIN → LHR.
- Alerts are generated when a lane's on-time rate falls below 98%.
- Existing Cloud Storage and BigQuery resources are reused to control costs.

## Constraints

- Monthly cloud infrastructure budget: $35.
- Target freshness: 5 minutes.
- Target on-time reliability: 98% on every lane.
- New streaming infrastructure must be cost-controlled.
