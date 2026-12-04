# Session 7: speed layer on Dataflow

## What my pipeline does

One Beam pipeline reads ocean events from Kafka and air events from Pub/Sub. First it writes every message exactly as it arrived into the raw bucket, so the originals are never lost. Then it parses each message and drops the ones that are unusable: broken JSON, missing or empty fields, or an unknown event type. It sets each event's timestamp to the time it happened, not the time it arrived, and removes duplicates using the event_id. Good events go into freight.live_events, and the latest event per shipment is available through the live_status view. A second branch counts departures per port in 5-minute windows of event time and writes them to freight.departures_by_port.

## Freshness for my launch customer

My launch customer, SHP01 Alpine Outdoor, needs data no more than 15 minutes old. On Dataflow, the newest row in live_events was 3 seconds old (seconds_behind = 3) while the ocean producer was writing, so the target is met with a lot of room. The job graph's data freshness (watermark age) was higher, around 10 minutes, because the watermark also waits for the 10-minute duplicate memory and for open windows to close. The two measure different things: seconds_behind looks at the newest row in the table, and the watermark tracks the oldest event the pipeline is still waiting for.

## What I would change for Alpine

Alpine's focus is cost, with a budget of $20 a month. A streaming job runs all day, and its worker plus the Kafka node would cost more than that budget, even though a 15-minute freshness target does not need streaming. I would change the pipeline to load events in batches every 10 minutes, or use the Pub/Sub to BigQuery subscription directly, and keep the raw archive. That keeps freshness inside 15 minutes at a much lower cost.