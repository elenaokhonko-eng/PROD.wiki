# Edge Function - `decision_url_inbox`

## Purpose

`decision_url_inbox` is a server-side URL inbox for published decisions.

It is designed to:

- upsert published decision source URLs into `public.decision_sources_inbox`
- normalize and canonicalize URLs before storage
- optionally return the next N inbox items to process
- mark inbox items as `ingested`, `skipped`, or `error`

This function is part of the decision-source ingestion pipeline. It is an internal operational utility and is not meant to be exposed directly to clients.

---

## Function Type

Backend inbox and queue-management function  
Internal processing workflow  
Not user-facing

---

## Trigger Method

**POST only**

The function rejects non-POST requests and returns:

```json
{
  "ok": false,
  "error": "Use POST"
}
```

with HTTP `405`.

---

## Supported Actions

The function uses the `action` query parameter on the request URL.

Supported actions are:

- `upsert` - default action
- `next`
- `mark`

Example endpoints:

- `POST /decision_url_inbox?action=upsert`
- `POST /decision_url_inbox?action=next`
- `POST /decision_url_inbox?action=mark`

If `action` is not provided, the function defaults to:

- `upsert`

If the action is unknown, the function returns HTTP `400`.

---

## Authentication Model

This function is designed for **server-side use only**.

It uses:

- `SUPABASE_SERVICE_ROLE_KEY`

The source code explicitly notes:

- do not expose to client

There is no JWT or end-user auth flow inside the function itself. Safe usage depends on keeping the endpoint behind trusted server-side orchestration.

---

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

If either is missing, the function returns:

```json
{
  "ok": false,
  "error": "Missing SUPABASE_URL or SUPABASE_SERVICE_ROLE_KEY env var"
}
```

with HTTP `500`.

---

## Inbox Status Values

The function supports these status values:

- `new`
- `ingested`
- `skipped`
- `error`

These values are used both for filtering and for marking processing outcomes.

---

## High-Level Flow

1. Validate that the request method is `POST`
2. Validate required environment variables
3. Create a Supabase service-role client
4. Read the `action` query parameter, defaulting to `upsert`
5. Parse the request JSON body, defaulting to an empty object on parse failure
6. Route to one of three handlers:
   - `upsert`
   - `next`
   - `mark`
7. Execute the corresponding database operation
8. Return structured JSON output

---

## URL Normalization and Canonicalization

Before URLs are stored or matched, the function canonicalizes them.

### Canonicalization Rules

The function:

- trims the input
- forces the protocol to `https:`
- removes known tracking parameters
- sorts remaining query parameters alphabetically
- removes trailing slash for non-root paths
- preserves root `/` paths as-is

### Tracking Parameters Removed

The canonicalization logic strips these parameters when present:

- `utm_source`
- `utm_medium`
- `utm_campaign`
- `utm_term`
- `utm_content`
- `gclid`
- `fbclid`
- `mc_cid`
- `mc_eid`
- `session`
- `sid`

This reduces duplicate records caused by marketing or session parameters.

### Canonicalization Output

The helper returns:

- `canonical`
- `host`
- `path`

These values are used for storage and deduplication.

---

## Source Document ID Extraction

The function tries to derive a `source_doc_id` from the canonical URL.

### Extraction Rules

It first checks:

- `?id=...`

If not found, it falls back to:

- the last non-empty path segment

The fallback path segment is only accepted if its length is between:

- `8`
- `80`

If no plausible ID is found, `source_doc_id` becomes `null`.

This is a heuristic only; it does not guarantee a true upstream document ID.

---

## Input Validation

The helper `requireString` validates required string fields.

A value is considered invalid if it is:

- missing
- not a string
- an empty or whitespace-only string

When validation fails, the function throws an error like:

```text
Missing or invalid 'field_name'
```

The outer catch returns that error in JSON with HTTP `400`.

---

## Action: `upsert`

### Purpose

Adds or updates one or more decision source URLs in `decision_sources_inbox`.

### Request Shapes

The function accepts either:

#### Single-item payload

```json
{
  "source_url": "https://example.com/decision/123",
  "source_url_raw": "https://example.com/decision/123?utm_source=test",
  "source_system": "AFCA",
  "jurisdiction_code": "AU",
  "forum_name": "AFCA",
  "domain": "financial",
  "notes": "optional note"
}
```

#### Batch payload

```json
{
  "items": [
    {
      "source_url": "https://example.com/decision/123",
      "source_system": "AFCA",
      "jurisdiction_code": "AU",
      "forum_name": "AFCA",
      "domain": "financial"
    }
  ]
}
```

### Required Fields Per Item

- `source_url` or `source_url_raw`
- `source_system`
- `jurisdiction_code`
- `forum_name`
- `domain`

### Derived Fields Written

For each item, the function derives:

- `source_url` - canonical URL
- `source_url_raw`
- `source_host`
- `source_path`
- `source_doc_id`
- `status = "new"`

### Database Operation

The function performs:

- `.upsert(rows, { onConflict: "source_url", ignoreDuplicates: false })`

This means:

- the canonical `source_url` is the conflict key
- duplicate canonical URLs are updated rather than ignored

### Fields Selected in Response

After upsert, it returns:

- `source_url`
- `status`
- `discovered_at`

### Success Response Example

```json
{
  "ok": true,
  "inserted_or_updated": 1,
  "items": [
    {
      "source_url": "https://example.com/decision/123",
      "status": "new",
      "discovered_at": "2026-03-21T00:00:00.000Z"
    }
  ]
}
```

---

## Action: `next`

### Purpose

Returns the next N inbox rows to process.

### Request Body

```json
{
  "limit": 10,
  "status": "new",
  "source_system": "AFCA",
  "jurisdiction_code": "AU",
  "forum_name": "AFCA",
  "domain": "financial"
}
```

### Fields

#### `limit` (optional)

Number of rows to return.

- Default: `10`
- Minimum enforced: `1`
- Maximum enforced: `50`

#### `status` (optional)

Inbox status filter.

- Default: `new`

#### `source_system` (optional)

Optional equality filter.

#### `jurisdiction_code` (optional)

Optional equality filter.

#### `forum_name` (optional)

Optional equality filter.

#### `domain` (optional)

Optional equality filter.

### Database Query Behavior

The function queries `decision_sources_inbox` and:

- filters by `status`
- optionally filters by `source_system`, `jurisdiction_code`, `forum_name`, and `domain`
- orders by `discovered_at` ascending
- limits results to the requested amount

This makes it behave like a simple work-queue fetch for oldest matching items first.

### Fields Returned

Each returned item includes:

- `source_system`
- `source_url`
- `source_url_raw`
- `source_doc_id`
- `source_host`
- `source_path`
- `jurisdiction_code`
- `forum_name`
- `domain`
- `discovered_at`
- `status`
- `notes`

### Success Response Example

```json
{
  "ok": true,
  "count": 2,
  "items": [
    {
      "source_system": "AFCA",
      "source_url": "https://example.com/decision/123",
      "source_url_raw": "https://example.com/decision/123",
      "source_doc_id": "123",
      "source_host": "example.com",
      "source_path": "/decision/123",
      "jurisdiction_code": "AU",
      "forum_name": "AFCA",
      "domain": "financial",
      "discovered_at": "2026-03-21T00:00:00.000Z",
      "status": "new",
      "notes": null
    }
  ]
}
```

---

## Action: `mark`

### Purpose

Updates the status of a canonical source URL.

### Request Body

```json
{
  "source_url": "https://example.com/decision/123",
  "status": "ingested",
  "notes": "processed successfully"
}
```

### Required Fields

- `source_url`
- `status`

### Allowed Status Values

- `new`
- `ingested`
- `skipped`
- `error`

If the provided status is not one of those values, the function returns:

```json
{
  "ok": false,
  "error": "Invalid status"
}
```

with HTTP `400`.

### Matching Behavior

The function canonicalizes the provided `source_url` before updating, so callers do not need to send a perfectly normalized URL as long as it canonicalizes to the stored form.

### Database Operation

The function updates:

- `status`
- `notes`

for rows matching the canonical `source_url`.

### Fields Selected in Response

It returns:

- `source_url`
- `status`
- `notes`

### Success Response Example

```json
{
  "ok": true,
  "updated": 1,
  "rows": [
    {
      "source_url": "https://example.com/decision/123",
      "status": "ingested",
      "notes": "processed successfully"
    }
  ]
}
```

---

## What It Reads

### `decision_sources_inbox`

The function reads from this table in two main ways:

#### During `next`

It reads:

- `source_system`
- `source_url`
- `source_url_raw`
- `source_doc_id`
- `source_host`
- `source_path`
- `jurisdiction_code`
- `forum_name`
- `domain`
- `discovered_at`
- `status`
- `notes`

#### During `mark`

It matches rows by:

- `source_url`

---

## What It Writes

### `decision_sources_inbox`

During `upsert`, the function writes:

- `source_system`
- `source_url`
- `source_url_raw`
- `source_host`
- `source_path`
- `source_doc_id`
- `jurisdiction_code`
- `forum_name`
- `domain`
- `notes`
- `status`

During `mark`, the function updates:

- `status`
- `notes`

---

## Error Handling

### Method Errors

Non-POST requests return HTTP `405`.

### Validation Errors

Missing or invalid input fields return HTTP `400`.

### Unknown Action

Unknown actions return HTTP `400`.

### Database Errors

Supabase query or mutation errors return HTTP `500` inside a JSON response.

### Outer Catch

Unhandled thrown errors return:

```json
{
  "ok": false,
  "error": "message"
}
```

with HTTP `400`.

This means some operational errors return `400` while Supabase failures inside the action handlers return `500`.

---

## Why It Exists

Without this function:

- decision source URLs would need to be inserted manually
- duplicate URLs with tracking parameters could create noisy records
- there would be no simple queue-like way to fetch the next URLs to process
- downstream ingestion workflows would have no standard way to mark source URLs as completed or failed

With this function:

- source URLs are normalized before storage
- canonical URL deduplication becomes consistent
- workers can fetch the oldest pending inbox items
- processing status can be updated in a simple, standard way
- the decision ingestion pipeline gets a lightweight operational inbox

---

## Tier / Access

**Internal only**

This function should not be exposed directly to clients.

It uses:

- service-role Supabase access
- direct writes to operational ingestion tables

It is suited for:

- backend orchestration
- ingestion workers
- admin tooling
- scheduled jobs
- internal crawl or scrape pipelines

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- `decision_sources_inbox`

---

## Risks

- no built-in auth guard beyond possession of the endpoint and server secrets
- `source_doc_id` extraction is heuristic and may be inaccurate for some source systems
- `next` does not lock rows, so multiple workers could fetch the same `new` items concurrently
- `mark` updates by canonical URL only and does not enforce single-row expectations explicitly
- upsert always resets written rows to `status = "new"`, which may unintentionally reopen previously processed items if reused carelessly
- parse-failure fallback to `{}` may hide malformed request bodies until field validation runs
- outer catch returns `400` for thrown errors, which may blur caller vs server fault boundaries

---

## Suggested Improvements

- add explicit internal auth beyond service-role environment use
- add row claiming or lease-based locking for worker concurrency
- preserve prior non-`new` status on selected upserts when appropriate
- support bulk marking
- store ingestion attempt counters and timestamps
- store processor metadata such as worker name or job ID
- return structured error codes consistently
- support stronger source-specific document ID extraction rules
- add optional dedupe by `(source_system, source_doc_id)` when available

---

## Current Hard-Coded Defaults

- default action: `upsert`
- default `next.limit`: `10`
- maximum `next.limit`: `50`
- default `next.status`: `new`
- protocol normalization: `https`
- default upsert status: `new`

---

## Example Requests

### Upsert One URL

```json
{
  "source_url": "https://example.com/decisions/123?utm_source=test",
  "source_system": "AFCA",
  "jurisdiction_code": "AU",
  "forum_name": "AFCA",
  "domain": "financial"
}
```

### Fetch Next Items

```json
{
  "limit": 10,
  "status": "new",
  "source_system": "AFCA"
}
```

### Mark an Item

```json
{
  "source_url": "https://example.com/decisions/123",
  "status": "ingested",
  "notes": "decision imported successfully"
}
```
