# B2 · Enrich support tickets (Snowflake)

## Goal
Load support tickets from files into Snowflake, then use Cortex AI functions to add sentiment, a short summary and an English translation.

## Skills
- **Data engineering:** Stages, file formats, `COPY INTO`, roles and warehouses, clean tables
- **AI:** Cortex AI SQL functions (`SENTIMENT`, `SUMMARIZE`, `TRANSLATE`, `COMPLETE` / `AI_COMPLETE`)

## Before you start
Snowflake role that can create a database and warehouse, and use Cortex (`SNOWFLAKE.CORTEX_USER` database role). To verify: which models your region supports, or whether cross-region inference must be enabled.

## Plan (we do one step at a time)
1. Create a role, warehouse, database and schema for the scenario
2. Create a file format and an internal stage, and upload sample ticket files
3. Load the raw table with `COPY INTO` and check the load history
4. Build a clean table (types, duplicates, empty text)
5. Try each Cortex function on 5 rows, then on all rows
6. Save the enriched table and compare the result with Databricks B1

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
