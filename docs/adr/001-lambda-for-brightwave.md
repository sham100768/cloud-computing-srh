
# ADR 001: Use Lambda Architecture for Brightwave Electronics

## Status
Accepted

Date: 2026-11-20

## Context

Our launch customer is Brightwave Electronics (SHP03), an air-freight shipper focused on reliability.

The platform must meet three targets:
- **Freshness:** Operations data must be available within 5 minutes.
- **Reliability:** At least 98% on-time arrivals on every lane.
- **Budget:** Maximum monthly cloud infrastructure cost of $35.

The three lanes are PVG → ORD, DXB → FRA and SIN → LHR.

Our October 2026 BigQuery analysis covered 189 shipments. All three lanes achieved 100% on-time arrivals:
- DXB → FRA: 58 shipments, 1.8 hours average delay.
- SIN → LHR: 61 shipments, 0.7 hours average delay.
- PVG → ORD: 70 shipments, 1.3 hours average delay.

Historical performance meets the reliability target, but the platform also needs near-real-time tracking to identify delays before arrival.

## Options considered

1. **Lambda architecture:** Separate live and batch processing layers. Streaming events provide current shipment visibility, while batch processing supports historical reliability analytics.

2. **Kappa architecture:** Use a single streaming pipeline for both real-time and historical processing. Historical data can be reprocessed by replaying events.

3. **Batch-only architecture:** Process shipment data periodically. This is simpler but may not meet the strict 5-minute freshness requirement.

## Decision

We chose **Lambda architecture** because Brightwave needs both near-real-time operational visibility and reliable historical lane-level analytics.

The live layer will use Pub/Sub and Dataflow to process tracking events and update BigQuery live tables. The batch layer will process historical bookings and flight schedules into curated BigQuery tables.

This design separates operational monitoring from historical analysis while reusing existing Google Cloud resources.

## Consequences

- **Cost:** The monthly budget is limited to $35. Existing Cloud Storage and BigQuery resources will be reused, and managed services will be configured carefully. Actual streaming and processing costs must be validated before production deployment.
- **Freshness:** The live processing layer is designed to keep the operations view within the 5-minute target.
- **Reliability:** Lane-level metrics and alerts will monitor whether on-time performance remains above 98%.
- **Complexity:** Two processing paths require separate pipelines, monitoring and maintenance.
- **What gets harder:** Maintaining consistent business logic across batch and streaming layers can be challenging. Operating both layers may also increase infrastructure costs compared with Kappa.