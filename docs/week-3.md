# Week 3: Lambda, Kappa and a lakehouse

## My two versions

Both versions build the same table, carrier reliability per day for ocean shipments, and both work.

- **Lambda:** a Spark batch job on one Dataproc e2-standard-4 machine reads the raw archive in Cloud Storage. It took about 42 minutes, because the archive is over 40,000 tiny files. The query is `reliability.sql`, run by `run-batch.sh`. It gave 19 rows.
- **Kappa:** I replayed the Kafka log through the same Beam pipeline I use for live data, on Dataflow, and built the table with a query. It took about 15 to 20 minutes and gave 18 rows.

## What the comparison showed

All 18 carrier and date rows were identical in arrivals and on-time share. The batch table had one extra group, with a NULL carrier and NULL date, 204 arrivals. In Databricks I found the cause: 1,772 of the 144,670 messages (about 1.2%) use schema version 2, which calls the fields `carrier_code` and `occurred_at` instead of `carrier` and `event_time`. Spark counted those arrivals under NULL. The Beam pipeline dropped them, because it requires `event_time`. So neither version was fully right.

Today's gold table reads both field names, so these events are counted under their real carrier. Gold has 18 rows and 18,365 arrivals in total. That is the same total as the batch table (18,365 across 19 rows, including the 204 arrivals in the NULL group) and 204 more than the stream table (18,161). Those 204 arrivals are exactly the ones the Beam pipeline dropped. So the gold table is the only one of the three that is both complete and clean.

## Where a lakehouse fits for Alpine

Alpine ships ocean freight only, needs data within 15 minutes, has a $20 a month budget and wants 55% on time on every lane.

Delta tables gave me one copy of the raw data, bronze, silver and gold layers, time travel to undo my mistake, and a model in the same place. The model showed that knowing the carrier matters: the lane-only model scored 0.558, the same as always saying "on time", and adding the carrier raised it to 0.724 (balanced accuracy 0.727). But the carrier mostly repeats what the reliability table already shows. The useful version is for an ops team watching shipments already on the water.

For Alpine's budget I think a full Databricks setup is too much. BigQuery already runs the reliability table with plain SQL at low cost. I would keep BigQuery for the table and use Databricks only if Alpine wants models. I haven't checked Databricks prices beyond the free edition.