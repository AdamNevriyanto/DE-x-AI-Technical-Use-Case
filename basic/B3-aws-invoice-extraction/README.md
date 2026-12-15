# B3 · Extract fields from invoice text (AWS)

## Goal
Store invoice text files in S3, call a Bedrock model to return clean JSON fields (vendor, date, total), and query the result with Athena.

## Skills
- **Data engineering:** S3 bucket layout (raw/processed), least-privilege IAM role, Glue Data Catalog, Athena
- **AI:** Bedrock prompt design for structured JSON output, validation of model output

## Before you start
AWS account with admin rights, Bedrock model access enabled in one region. To verify: which models are available in your chosen region.

## Plan (we do one step at a time)
1. Create the S3 bucket with raw/ and processed/ prefixes
2. Create an IAM role with only the permissions needed (S3 read/write on this bucket, Bedrock invoke)
3. Enable model access in Bedrock and test one prompt in the console
4. Write a small Python script (boto3) that reads a file, calls Bedrock, and writes JSON
5. Validate the JSON (required fields, types) and send bad results to an errors/ prefix
6. Create an Athena table on processed/ and query totals by vendor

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
