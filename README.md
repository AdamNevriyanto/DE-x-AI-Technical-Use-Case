# DE x AI Technical Use Cases

Hands-on scenarios that show how data engineering and AI work together, from basic to medium level.

## How DE and AI work together
- **DE feeds AI.** A model is only as good as its data. DE makes data clean, tested, governed and fresh (tables, features, document chunks).
- **AI works inside DE pipelines.** An AI step is one more transform: classify, summarize, extract fields, create embeddings for search (RAG), flag anomalies.
- **DE runs AI in production.** Scheduling, monitoring, cost control, access rules and lineage.

## Platforms
1. Databricks (Enterprise)
2. Snowflake (Enterprise)
3. AWS (S3, IAM, Bedrock / SageMaker)
4. Confluent Cloud (existing cluster and Flink compute pool)

## Roadmap
| # | Scenario | Main DE skill | Main AI skill | Status |
|---|---|---|---|---|
| B1 | [Classify customer reviews (Databricks)](basic/B1-databricks-review-classification/README.md) | Medallion layers, Delta | AI SQL functions | Not started |
| B2 | [Enrich support tickets (Snowflake)](basic/B2-snowflake-ticket-enrichment/README.md) | Stage + COPY INTO | Cortex functions | Not started |
| B3 | [Extract fields from invoice text (AWS)](basic/B3-aws-invoice-extraction/README.md) | S3 + IAM + Athena | Bedrock JSON extraction | Not started |
| B4 | [Churn model from a clean feature table (Databricks)](basic/B4-databricks-churn-feature-table/README.md) | Feature table + quality checks | ML + MLflow | Not started |
| M1 | [Q&A chatbot over your documents (Databricks RAG)](medium/M1-databricks-rag-chatbot/README.md) | Incremental chunking pipeline | Embeddings + RAG | Not started |
| M2 | [Tested AI transforms with dbt (Snowflake + dbt)](medium/M2-snowflake-dbt-cortex/README.md) | dbt models + tests | Cortex in dbt, Cortex Search | Not started |
| M3 | [Real-time fraud detection (Confluent + Databricks)](medium/M3-confluent-fraud-detection/README.md) | Kafka + Flink SQL streaming | Real-time anomaly scoring | Not started |
| M4 | [Run and watch it in production (Databricks Workflows)](medium/M4-orchestration-monitoring/README.md) | Orchestration + alerts | Drift + LLM cost monitoring | Not started |

## How each scenario works
- Each scenario README has the goal, the plan and a progress log.
- We do one step at a time. After each step the README gets what we did, lessons and gotchas.
- At the end of a scenario we add production notes.
- One git branch and one pull request per scenario, for example `scenario/b1-databricks-review-classification`.

## Extra tools (only where needed)
- **dbt** in M2: tests, lineage and version control for SQL transforms.
- **Orchestrator** in M4 (Databricks Workflows or Airflow): run steps in order, on a schedule, with alerts.
