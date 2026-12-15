# M1 · Q&A chatbot over your documents (Databricks RAG)

## Goal
Build a pipeline that turns documents into chunks and embeddings, index them with Vector Search, and answer questions with an LLM using only those documents.

## Skills
- **Data engineering:** Incremental ingestion of documents, chunking pipeline, Delta change data feed, Unity Catalog governance
- **AI:** Embeddings, Mosaic AI Vector Search, RAG prompt, simple answer evaluation

## Before you start
Databricks workspace with Vector Search and Model Serving available. To verify: Vector Search and foundation model endpoints in your region.

## Plan (we do one step at a time)
1. Upload sample PDFs or markdown docs to a volume
2. Parse and chunk the documents into a Delta table (with change data feed on)
3. Create a Vector Search endpoint and a Delta Sync index on the chunks
4. Test similarity search with a few questions
5. Build the RAG step: retrieve chunks, then ask the LLM with them
6. Evaluate answers on a small question set and note failures
7. Add a new document and confirm the index updates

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
