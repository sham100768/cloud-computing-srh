# Session 6: air events through Pub/Sub

## Webhook

URL: https://cc-sandeep.ey.r.appspot.com

Bad (OCEAN) request:

''''
HTTP/2 400
{"error":"only AIR events are accepted here; got mode 'OCEAN'. Ocean events go through Kafka."}
''''

## Duplicates query (last 15 minutes)

''''
messages  pubsub_message_ids  distinct_events
400       400                 380
''''

20 duplicates: each got its own Pub/Sub message ID, so only event_id reveals them.

## Pub/Sub or Kafka for my launch customer's air events?


My launch customer is SHP01 Alpine Outdoor, which ships by sea only, so the air events I sent through Pub/Sub are not its own traffic, but the comparison still applies to its ocean events. Alpine's focus is cost, with a budget of $20 a month, a freshness target of 15 minutes and a reliability target of 55% on time on every lane. A 15-minute freshness target does not need a streaming platform that runs all day. Pub/Sub with the BigQuery subscription is managed, costs almost nothing when idle, and delivers events into the table within seconds, which is far inside the target. My Kafka cluster needs a GKE node and three disks that cost money even when nothing is happening, and a single node alone costs more than $20 a month. Kafka's strengths, a 30-day replayable log and consumer-group rewinds, are not needed for Alpine's targets, while Pub/Sub's weaker points (7-day seek and duplicate delivery) can be handled by deduplicating on event_id. So for Alpine I would use Pub/Sub, and I would only choose Kafka for a customer that needs long replays or much higher throughput.