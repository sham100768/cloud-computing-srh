# Lambda vs Kappa: one table, two ways

I built the same table, carrier reliability per day for ocean shipments, in two ways. The Lambda way is a Spark batch job on Dataproc that reads the raw archive in Cloud Storage. The Kappa way replays the Kafka log through the same Beam pipeline I use for live data, and a query then builds the table.

| | Lambda (Spark batch) | Kappa (Kafka replay) |
|---|---|---|
| Run time | about 42 minutes | about 20 minutes (check in the Dataflow console) |
| Machines | one e2-standard-4 Dataproc node | one Dataflow worker plus the Kafka node |
| Code | `reliability.sql` and `run-batch.sh` | the same Beam pipeline as live, plus `build-stream-table.sh` |
| Rows in the result | 19 | 18 |

## Do the tables match?

Almost. All 18 carrier and date rows are identical: the same arrival counts and the same on-time shares. The batch table has one extra row with a NULL carrier and a NULL date, 204 arrivals. The streaming pipeline checks every event (`parse_event`) and drops the ones that are malformed, while the Spark job counts whatever is in the archive. I didn't find the exact lines behind the NULL row, so I can't say for sure why it appears. A sample of the archive from 4 December showed normal events only. Adding `WHERE carrier IS NOT NULL AND arrival_date IS NOT NULL` to `reliability.sql` would make the two tables match.

## Which one for Alpine

Alpine needs data within 15 minutes, a 55% on-time target per lane and a budget of $20 a month. I would keep the Kappa way: one pipeline, one set of rules, and when a rule changes I replay the log instead of maintaining a second code base. The Spark job was slower here because the archive is thousands of tiny files, and it needs its own cluster. I would keep Spark only for rare one-off backfills. The open question is cost: a streaming worker running all day may not fit into $20, so I would check that before deciding.