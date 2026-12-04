# Session 6: air events through Pub/Sub

## Webhook

URL: https://cc-sandeep.ey.r.appspot.com

Bad (OCEAN) request:

```
HTTP/2 400
{"error":"only AIR events are accepted here; got mode 'OCEAN'. Ocean events go through Kafka."}
```

## Duplicates query (last 15 minutes)

```
messages  pubsub_message_ids  distinct_events
400       400                 380
```

20 duplicates: each got its own Pub/Sub message ID, so only event_id reveals them.

## Pub/Sub or Kafka for my launch customer's air events?


My launch customer is SHP01 Alpine Outdoor. It only ships by sea, so the air events I sent today aren't really its traffic, but the same question applies to its ocean events. Alpine cares most about cost: $20 a month, data no older than 15 minutes, and 55% on time on every lane. Fifteen minutes is a lot of slack, so I don't need something that runs around the clock. Pub/Sub with the BigQuery subscription costs almost nothing when it's idle and had events in the table within seconds. Kafka on my GKE node costs more than $20 a month before it handles a single event, and the disks cost money even when nothing runs. What I give up is Kafka's long replay: Pub/Sub's seek only goes back 7 days, and I saw it send some events twice, so I'd deduplicate on event_id. For Alpine that is an acceptable trade, so I'd go with Pub/Sub and keep Kafka for a customer who needs long replays or much higher volume.