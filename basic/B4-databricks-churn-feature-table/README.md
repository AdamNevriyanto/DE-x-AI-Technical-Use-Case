# B4 · Churn model from a clean feature table (Databricks)

## Goal
Build a clean, tested customer feature table, then train a simple churn model and track it with MLflow.

## Skills
- **Data engineering:** Feature table design (one row per customer), data quality checks, point-in-time thinking
- **AI:** Classic ML (scikit-learn), MLflow tracking, model registry in Unity Catalog

## Before you start
Databricks workspace with Unity Catalog and ML-enabled compute.

## Plan (we do one step at a time)
1. Load sample customer and activity data
2. Build the feature table (aggregates per customer) and add quality checks
3. Split train and test data
4. Train a simple model and log runs with MLflow
5. Register the best model in Unity Catalog
6. Score a batch of customers and write the predictions table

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
