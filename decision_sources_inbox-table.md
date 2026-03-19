# decision_sources_inbox table

## Purpose
The `decision_sources_inbox` table acts as the **ingestion queue for external decision sources**.

It stores discovered decision URLs before they are:
- fetched
- parsed
- structured
- inserted into `public_decisions`

This is the **entry point of the precedent ingestion pipeline**.

---

## Key Concept

This table represents:

→ "We found a decision, but haven’t processed it yet"

It separates:

- discovery
- processing
- storage

This is critical for building a scalable and reliable ingestion system.

---

## Core Fields

### Identity
- `id`

---

### Source Identification
- `source_system`
- `source_url` (canonical)
- `source_url_raw`
- `source_host`
- `source_path`
- `source_doc_id`

Used for:
- deduplication
- traceability
- crawl control

---

### Classification
- `jurisdiction_code`
- `forum_name`
- `domain`

---

### Discovery Metadata
- `discovered_at`

Represents when the source was identified (not processed).

---

### Processing State
- `status`

Typical values:
- `new`
- `queued`
- `processing`
- `processed`
- `failed`
- `skipped`

---

### Notes / Debugging
- `notes`

Used for:
- error messages
- manual review notes
- processing comments

---

## How It Is Used

### 1. Discovery Phase
Sources are inserted here via:
- crawlers
- APIs
- manual input

---

### 2. Processing Pipeline

Edge functions or jobs:

1. pick records with `status = 'new'`
2. fetch content from `source_url`
3. extract structured data
4. insert into `public_decisions`
5. update status → `processed`

---

### 3. Failure Handling

If something goes wrong:

- `status = 'failed'`
- `notes` contains error details

Allows:
→ retries  
→ debugging  
→ monitoring  

---

## Relationship to Other Tables

- feeds → `public_decisions`
- complements → `regulatory_documents` ingestion (if similar pipeline exists)

---

## Design Significance

This table enables:

- **asynchronous ingestion**
- **retryable pipelines**
- **scalable crawling**
- **clear separation of concerns**

Without this:
→ ingestion becomes fragile  

With this:
→ ingestion becomes production-grade  

---

## Important Pattern

This is a **queue table**.

Best practices:
- never delete records (audit trail)
- always update `status`
- process in batches
- avoid duplicate URLs

---

## Risks / Things to Watch

- duplicate `source_url`
- stuck records in `processing`
- missing retry logic
- inconsistent status values
- lack of monitoring/alerts

---

## Future Enhancements (Optional)

- add `retry_count`
- add `last_attempt_at`
- add `priority`
- add `processing_duration`