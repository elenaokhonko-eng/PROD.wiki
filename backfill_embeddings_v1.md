# Edge Function - `backfill_embeddings_v1`

## Purpose

`backfill_embeddings_v1` generates missing vector embeddings for knowledge-base records.

It enriches:

- `regulatory_clauses`
- `public_decisions`

This enables:

- semantic search
- similarity matching
- retrieval-augmented generation (RAG)

---

## Function Type

Backend maintenance / enrichment function  
Not user-facing

---

## Trigger Method

**POST only**

---

## Inputs

### Request Body Example

```json
{
  "table": "regulatory_clauses",
  "limit": 50,
  "force": false,
  "model": "text-embedding-3-small"
}

### Fields

#### `table` (required)

Allowed values:

- `regulatory_clauses`
- `public_decisions`

#### `limit` (optional)

- Default: `50`
- Range: `1–200`

#### `force` (optional)

- `false` — only rows without embeddings
- `true` — regenerate embeddings

#### `model` (optional)

- Default: `text-embedding-3-small`

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GuideBuoy_EdgeFunction` (OpenAI key)

---

## What It Reads

### `regulatory_clauses`

- `clause_ref`
- `title`
- `clause_type`
- `source_ref`
- `text_content`

### `public_decisions`

- `forum_name`
- `case_number`
- `decision_at`
- `outcome`
- `outcome_favours`
- `issues`
- `summary`

---

## What It Writes

- `embedding` (vector)

Stored as:

```text
[0.1, 0.2, ...]

## Processing Flow

1. Validate environment variables
2. Reject non-POST requests
3. Parse request body
4. Validate table name
5. Fetch candidate rows
6. Build embedding text
7. Skip rows with short or empty content
8. Call OpenAI embeddings
9. Update embedding column
10. Return summary

---

## Output Example

```json
{
  "ok": true,
  "table": "regulatory_clauses",
  "processed": 50,
  "updated": 47,
  "failed_count": 3,
  "embedding_model": "text-embedding-3-small"
}

## Why It Exists

Without embeddings:

- no semantic search
- weak retrieval
- poor precedent matching

With embeddings:

- meaningful similarity search
- better decision support
- stronger report generation

---

## Tier / Access

**Internal only**

Should **NOT** be:

- exposed to frontend
- tied to user tiers

Used by:

- admin
- cron jobs
- maintenance workflows

---

## Dependencies

- Supabase (service role client)
- OpenAI embeddings API
- pgvector-compatible embedding column

---

## Risks

- high API cost (especially with `force = true`)
- overwriting embeddings without versioning
- poor text quality → poor embeddings
- silent skips for short text

---

## Suggested Improvements

- `embedded_at`
- `embedding_model`
- `embedding_version`
- retry handling
- batching / pagination
- admin auth guard