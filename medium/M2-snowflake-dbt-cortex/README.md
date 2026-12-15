# M2 · Tested AI transforms with dbt (Snowflake + dbt)

## Goal
Rebuild the B2 pipeline as dbt models with tests and lineage, with Cortex calls inside the models, and add Cortex Search for ticket lookup.

## Skills
- **Data engineering:** dbt project structure (staging/marts), sources, tests, incremental models, lineage docs
- **AI:** Cortex functions inside dbt models, Cortex Search service

## Before you start
Snowflake from B2, dbt Core (or dbt Cloud / dbt Projects on Snowflake). Why dbt: version-controlled SQL, tests and lineage that plain scripts lack.

## Plan (we do one step at a time)
1. Install dbt and connect it to Snowflake
2. Define sources and staging models for the tickets
3. Add tests (not_null, unique, accepted_values)
4. Add an incremental mart model that calls Cortex only for new rows
5. Generate dbt docs and look at the lineage graph
6. Create a Cortex Search service on the tickets and query it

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
