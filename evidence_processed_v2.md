# Edge Function - Evidence Document Parsing and Verification

## Purpose

This edge function processes uploaded case documents for scam or financial dispute cases.

It performs the following tasks:

- classifies each document into a controlled evidence type
- extracts readable text from the document
- captures supporting evidence spans
- extracts transactions when present
- verifies whether the predicted type matches the declared document type
- chunks extracted text for downstream retrieval
- writes structured extraction outputs for later analytics and decisioning

This function is part of the document ingestion and evidence-indexing pipeline. It is not a user-facing function. It is an internal processing workflow used after document upload.

---

## Function Type

Backend enrichment and verification function  
Internal processing workflow  
Not user-facing

---

## Trigger Method

**POST only**

The function accepts a JSON request body and can run in one of two modes:

- single document mode
- case batch mode

It rejects requests with invalid JSON and returns an error if neither `document_id` nor `case_id` is provided.

---

## Purpose in the Pipeline

This function sits between file upload and downstream case reasoning.

It turns raw uploaded files into:

- normalized evidence classification
- extracted text content
- verification records
- text chunks
- structured document summaries
- structured transaction extractions

That makes the document usable for search, retrieval, analytics, evidence review, and later decision support.

---

## Supported Evidence Types

The function classifies documents into exactly one of these evidence types:

- `PHISHING_EMAIL_COPY_OR_DESCRIPTION`
- `BANK_ACCOUNT_STATEMENT_SHOWING_TRANSACTIONS`
- `CREDIT_CARD_STATEMENT_SHOWING_TRANSACTIONS`
- `SMS_LOG_ALL_TRANSACTION_NOTIFICATIONS`
- `SMS_LOG_TOKEN_BINDING_NOTIFICATIONS`
- `SMS_LOG_BANK_ACCOUNT_LIMIT_NOTIFICATIONS`
- `SMS_LOG_CREDIT_CARD_BLOCKING_NOTIFICATIONS`
- `BANK_SCAM_FRAUD_HOTLINE_CALL_LOG`
- `BANK_SCAM_FRAUD_HOTLINE_CALL_RECORDING`
- `POLICE_REPORT_OF_FRAUD_SCAM`
- `TRANSACTIONS_DISPUTE_REPORT_RAISED_WITH_BANK`
- `BANK_DISPUTED_TRANSACTIONS_OFFICIAL_RESPONSE_COPY`
- `BANK_SRF_INVESTIGATION_REPORT_OR_OFFICIAL_RESPONSE`
- `BANK_EMAILS_OR_COMMUNICATIONS_ADDITIONAL`
- `RAW_BANK_ACCOUNT_LOGIN_AND_IP_DATA`
- `TIMELINE_NOTES`
- `CYBER_EXPERT_REPORT`
- `OTHER`

Legacy UI values are also mapped into the new enum where possible. For example, values such as `BANK_STATEMENT`, `POLICE_REPORT`, `DISPUTE_FORM`, and `LOGIN_LOGS` are normalized into the newer evidence taxonomy.

---

## Duty Category Mapping

After classification, the function maps the evidence type into a duty category.

Possible categories include:

- `FI_NOTIFICATION_DUTY`
- `FI_RESPONSE_DUTY`
- `FI_INVESTIGATION_DUTY`
- `FI_MONITORING_DUTY`
- `SCAM_ORIGIN_EVIDENCE`
- `LAW_ENFORCEMENT_EVIDENCE`
- `USER_ASSERTION_EVIDENCE`
- `EXPERT_EVIDENCE`
- `GENERAL`

Examples:

- SMS notification evidence maps to `FI_NOTIFICATION_DUTY`
- hotline call records map to `FI_RESPONSE_DUTY`
- SRF investigation responses map to `FI_INVESTIGATION_DUTY`
- login and IP data maps to `FI_MONITORING_DUTY`
- phishing material maps to `SCAM_ORIGIN_EVIDENCE`

---

## Tier Flags

The function also derives tier-related flags for downstream use.

### `critical`

Marked `true` for evidence such as:

- bank account statements
- credit card statements
- police reports
- raw bank login and IP data
- dispute reports raised with the bank

### `escalation_grade`

Marked `true` for evidence such as:

- SRF investigation reports
- bank hotline call recordings
- cyber expert reports
- official disputed transaction responses from the bank

These flags are stored with content and chunk metadata so downstream workflows do not have to recalculate them.

---

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GEMINI_API_KEY`

If any of these are missing, the function returns HTTP 500 with an error message.

---

## Request Body

### Single Document Mode

```json
{
  "document_id": "uuid",
  "force": false
}
```

### Case Batch Mode

```json
{
  "case_id": "uuid",
  "force": false,
  "continue_on_error": true,
  "max_docs": 100,
  "reprocess_errors_only": false
}
```

### Fields

#### `document_id` (optional)

Processes one specific document.

#### `case_id` (optional)

Processes documents belonging to one case.

#### `force` (optional)

- `false` -> reuse existing parsed content where available
- `true` -> rerun parsing and overwrite current derived content for the active model and pipeline version

#### `continue_on_error` (optional)

- `true` -> continue processing remaining case documents if one fails
- `false` -> stop on first failure in batch mode

#### `max_docs` (optional)

Maximum number of case documents to inspect in batch mode.

- Default: `100`
- Allowed range enforced by code: `1-500`

#### `reprocess_errors_only` (optional)

When `true`, batch mode only targets documents already marked as failed or holding a processing error.

---

## Processing Modes

### Single Document Mode

When `document_id` is provided, the function processes one document and returns a single result object.

### Case Batch Mode

When `case_id` is provided, the function:

1. loads documents for the case
2. sorts them by upload date
3. filters out in-flight documents
4. optionally filters to failed documents only
5. skips already ready documents unless `force = true`
6. processes selected documents one by one

This lets the function operate both as a targeted reprocessor and as a case-level batch worker.

---

## What It Reads

### From `case_documents`

- `id`
- `case_id`
- `document_type`
- `mime_type`
- `original_filename`
- `filename`
- `storage_bucket`
- `storage_path`

### From `case_documents_content`

- `id`
- `text_content`
- `content_json`

### From Supabase Storage

The uploaded binary file from the specified bucket and path.

---

## What It Writes

### `case_documents`

Status and result fields are updated throughout the workflow, including:

- `processing_status`
- `processing_error`
- `is_processed`
- `content_latest_id`
- `verified_document_type`
- `verification_status`
- `verification_confidence`

### `case_documents_content`

Stores parsed content and metadata, including:

- `document_id`
- `model`
- `prompt_version`
- `pipeline_version`
- `text_content`
- `content_json`
- `parse_status`
- `parse_errors`

### `case_document_verifications`

Stores the verification record, including:

- declared document type
- predicted document type
- confidence
- decision
- reason
- evidence spans
- model
- prompt version

### `case_document_chunks`

Stores paragraph-style chunks with metadata such as:

- request ID
- creation timestamp
- evidence type
- duty category
- tier flags

### `case_document_extractions`

Writes at least one summary extraction and, where available, a transactions extraction.

---

## Reuse vs Reprocessing Logic

If a matching content row already exists for the same:

- `document_id`
- `model`
- `prompt_version`
- `pipeline_version`

and `force` is `false`, the function reuses the stored parsed content instead of calling Gemini again.

If no matching content exists, or `force` is `true`, the function downloads the binary file and reprocesses it. This reduces repeated model cost when content has already been parsed.

---

## MIME Detection

The function attempts to determine MIME type using:

1. the existing stored MIME type if valid
2. file signature inspection for:
   - PDF
   - PNG
   - JPEG
3. file extension fallback

If none of those work, it defaults to `image/jpeg`.

---

## Gemini Processing

The function sends the file to Gemini with a prompt that instructs the model to:

1. extract readable text as `raw_text`
2. assign exactly one `predicted_document_type`
3. return a confidence score
4. provide 3 to 6 evidence spans
5. extract transactions if present

The model is called through:

- model: `gemini-3-pro-preview`
- generation mode: strict JSON output
- temperature: `0.1`

The function then parses the returned JSON safely and falls back to a minimal structure if parsing fails.

---

## Verification Logic

The function compares:

- the declared document type from the UI
- the predicted document type from Gemini
- the confidence score

It then assigns one of these decisions:

- `accepted`
- `rejected`
- `needs_review`

Rules:

- matching declared and predicted type with confidence >= `0.8` -> `accepted`
- mismatching declared and predicted type with confidence >= `0.8` -> `rejected`
- low confidence or missing data -> `needs_review`

If the declared type came from an older legacy enum, the reason string records the mapping used.

---

## Chunking Logic

After parsing, the function chunks text into paragraph-style segments.

Chunking behavior:

- target size: roughly `1100` characters
- respects paragraph boundaries where possible
- skips chunk creation if no text exists

Chunks are written to `case_document_chunks` with metadata to support retrieval and analytics.

---

## Extractions Written

### `doc_summary_v3`

Always written after successful processing.

Includes fields such as:

- `predicted_document_type`
- `confidence`
- `declared_document_type`
- `declared_document_type_mapped`
- `verification_decision`
- `verification_reason`
- `evidence_spans`
- `has_transactions`
- `duty_category`
- `tier_flags`

### `transactions_v1`

Written only if transaction-like entries were extracted.

Includes:

- structured transactions array
- predicted document type

---

## Processing Status Values

The function updates `case_documents.processing_status` as it moves through stages:

- `parsing`
- `verifying`
- `chunking`
- `extracting`
- `ready`
- `failed`

If any error occurs, the function records the error text, marks the document as failed, and sets `is_processed = false`.

---

## Processing Flow

1. Validate required environment variables
2. Parse JSON request body
3. Determine whether request is single-document or case-batch mode
4. Load the target document or case documents
5. Mark the document as `parsing`
6. Check whether parsed content already exists for the active model and pipeline version
7. Reuse prior content if available and `force = false`
8. Otherwise download the file from Supabase Storage
9. Infer MIME type
10. Call Gemini to classify and extract
11. Normalize evidence type
12. Compute duty category and tier flags
13. Store parsed content in `case_documents_content`
14. Compare declared and predicted document type
15. Write verification result
16. Chunk extracted text
17. Write summary extraction
18. Write transactions extraction if transactions were found
19. Update the document to `ready`
20. Return structured result data

In case batch mode, this flow repeats for each selected document.

---

## Example Success Output - Single Document

```json
{
  "ok": true,
  "requestId": "uuid",
  "mode": "single",
  "result": {
    "ok": true,
    "document_id": "uuid",
    "content_id": "uuid",
    "gemini_ran": true,
    "mime_used": "application/pdf",
    "predicted_document_type": "BANK_ACCOUNT_STATEMENT_SHOWING_TRANSACTIONS",
    "duty_category": "GENERAL",
    "tier_flags": {
      "critical": true,
      "escalation_grade": false
    },
    "verification_status": "accepted",
    "chunks_created": 8,
    "transactions_extracted": 12
  }
}
```

---

## Example Success Output - Case Mode

```json
{
  "ok": true,
  "requestId": "uuid",
  "mode": "case",
  "case_id": "uuid",
  "listed": 5,
  "selected": 3,
  "failed": 0,
  "results": [
    {
      "ok": true,
      "document_id": "uuid",
      "content_id": "uuid",
      "predicted_document_type": "POLICE_REPORT_OF_FRAUD_SCAM"
    }
  ]
}
```

These examples reflect the response structure used by the function, though exact values vary by run.

---

## Why It Exists

Without this function:

- uploaded documents remain largely unstructured
- evidence type quality depends entirely on UI selection
- downstream retrieval lacks reliable chunked text
- later case reasoning has weaker document grounding
- transaction data remains buried inside raw documents

With this function:

- evidence is normalized to a controlled taxonomy
- declared document type can be checked against model prediction
- extracted text becomes retrievable
- evidence spans provide traceability
- transactions become machine-readable
- downstream case review and analytics become more reliable

---

## Internal Access

This is an internal processing function.

It should not be exposed directly to the frontend for arbitrary public use without additional guardrails, because it uses:

- service role access
- storage reads
- model calls
- internal tables for parsing, verification, and extraction

It is best suited for internal workflows, admin actions, controlled triggers, or queue-driven processing.

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- Supabase Storage
- Gemini Generative Language API
- case document tables in Postgres
- structured extraction tables for chunks, content, and verifications

---

## Risks

- repeated reprocessing can increase model cost
- defaulting unknown MIME types to JPEG may mis-handle unusual files
- strict evidence typing can still produce `OTHER` for ambiguous documents
- legacy enum mapping may hide UI inconsistencies if not monitored
- in-flight documents are skipped in case mode, so stuck records may need separate operational handling
- verification depends on confidence threshold and may still require manual review
- failed parsing writes error text but does not implement retry backoff by itself

---

## Suggested Improvements

- add auth guardrails for who may invoke batch processing
- add request-level idempotency handling
- add retry strategy and backoff for Gemini failures
- add explicit support for more MIME types
- add metrics for accepted, rejected, and needs-review outcomes
- add monitoring for legacy enum usage
- add queue or job orchestration for large case batches
- track token usage and model cost
- add versioned extraction schemas for future compatibility
- add dead-letter handling for repeatedly failing documents

---

## Current Hard-Coded Settings

- model: `gemini-3-pro-preview`
- prompt version: `sota_v3_evidence_index_exact`
- pipeline version: `fanout_v3_evidence_index_exact`
- chunk target size: about `1100` characters
- verification confidence threshold: `0.8`
