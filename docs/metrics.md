
# Brightwave Electronics — Lane Reliability Metrics

## Customer profile

- **Shipper ID:** SHP03
- **Customer:** Brightwave Electronics
- **Focus:** Reliability
- **Transport mode:** Air
- **Freshness target:** 5 minutes
- **On-time reliability target:** 98% on every lane
- **Monthly cloud budget:** $35

A shipment is considered on time if its actual arrival is no more than 24 hours after its planned arrival.

## Lane-level metrics

| Origin | Destination | Trade lane | Shipments | Average delay (hours) | On-time (%) | Target (%) | Meets target |
|---|---|---|---:|---:|---:|---:|---|
| DXB | FRA | Middle East-Europe | 58 | 1.8 | 100.0 | 98 | Yes |
| SIN | LHR | Asia-Europe | 61 | 0.7 | 100.0 | 98 | Yes |
| PVG | ORD | Transpacific | 70 | 1.3 | 100.0 | 98 | Yes |
| **Total** | | | **189** | | **100.0** | **98** | **Yes** |

## Findings

- All three air freight lanes currently meet the 98% on-time reliability target.
- DXB → FRA has the highest average delay at 1.8 hours.
- SIN → LHR has the lowest average delay at 0.7 hours.
- The observed data shows 100% on-time arrivals across all 189 shipments.

## Architecture implications

- The operations view must be refreshed within 5 minutes.
- The platform must monitor each lane independently and alert the team if reliability falls below 98%.
- The monthly cloud infrastructure cost must remain within $35.
- A streaming pipeline is worth evaluating to support the strict freshness requirement.

## Data source and methodology

- **Source:** BigQuery `cc-sonal.freight.bookings` joined with `cc-sonal.freight.schedules`.
- **Filter:** `shipper_id = 'SHP03'`.
- **Delay:** Difference between actual and planned arrival, measured in hours.
- **On-time definition:** Arrival delay less than or equal to 24 hours.
- Bookings without a matching schedule were excluded by the inner join.
