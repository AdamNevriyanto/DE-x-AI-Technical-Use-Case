# M3 · Real-time fraud detection (Confluent + Databricks)

## Goal
Stream card transactions through Kafka, compute features with Flink SQL, flag suspicious transactions in real time, and land the results for analysis.

## Skills
- **Data engineering:** Kafka topics, Schema Registry (Avro/JSON schema), Flink SQL windows, sink to Databricks or Snowflake
- **AI:** Rule plus anomaly scoring on stream features (Flink AI/ML functions or a model endpoint)

## Before you start
Confluent: existing cluster and Flink compute pool, rights to create topics, Flink statements, schemas and service principals (no new cluster needed). To verify: whether Flink ML functions (e.g. `ML_PREDICT`, `ML_DETECT_ANOMALIES`) are enabled in your environment.

## Plan (we do one step at a time)
1. Create the transactions topic with a schema in Schema Registry
2. Create a service principal and API key with only the needed rights
3. Produce sample transactions (Datagen connector or a small Python producer)
4. Write Flink SQL features: count and amount per card per time window
5. Add fraud flags (rules first, then anomaly scoring)
6. Write alerts to a new topic
7. Land the alerts in Databricks or Snowflake and build a small report

## Progress log
_Updated after each step: what we did and the result._

| Step | Date | What we did | Result |
|---|---|---|---|

## Lessons learned
_Filled in as we go._

## Gotchas
_Errors I hit, the cause, and the fix._

## Production notes
_Added at the end of the scenario._
