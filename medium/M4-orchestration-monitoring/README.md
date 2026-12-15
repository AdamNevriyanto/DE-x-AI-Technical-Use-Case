# M4 · Run and watch it in production (Databricks Workflows)

## Goal
Turn earlier scenarios into a scheduled job with retries and alerts, and monitor data quality, model drift and LLM cost.

## Skills
- **Data engineering:** Orchestration (task dependencies, retries, schedules), alerts, system tables
- **AI:** Lakehouse Monitoring for drift, inference tables, LLM cost tracking

## Before you start
Databricks workspace. Why an orchestrator: steps must run in order, on a schedule, and alert someone when they fail. Airflow is the alternative if you need one tool across platforms.

## Plan (we do one step at a time)
1. Turn B1 or B4 notebooks into a Databricks job with several tasks
2. Add a schedule, retries and failure alerts
3. Add a data quality task that stops the job on bad data
4. Set up monitoring on the predictions or enriched table
5. Query system tables for job and AI cost
6. Compare Databricks Workflows with Airflow in a small table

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
