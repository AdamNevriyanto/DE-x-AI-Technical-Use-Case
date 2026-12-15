# B1 · Classify customer reviews (Databricks)

## Goal
Load raw product reviews, clean them through bronze, silver and gold Delta tables, and use Databricks AI SQL functions to add a sentiment and topic label to each review.

## Skills
- **Data engineering:** Medallion architecture (bronze/silver/gold), Delta tables, Unity Catalog (catalog/schema/volume)
- **AI:** AI SQL functions (`ai_classify`, `ai_analyze_sentiment`, `ai_query`) as one more transform step

## Before you start
Databricks workspace with Unity Catalog, a SQL warehouse or serverless compute. To verify: AI functions availability in your region (Databricks docs, "AI Functions").

## Plan (we do one step at a time)
1. Create a catalog, schema and volume for the scenario
2. Upload a sample reviews CSV to the volume
3. Bronze: load the raw file as-is into a Delta table (add load time and file name)
4. Silver: clean it (types, nulls, duplicates, trim text)
5. Call AI functions on a small sample first, and look at cost and speed
6. Gold: write the enriched table (review + sentiment + topic)
7. Simple check queries: label counts, rows with no label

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
