# case_documents table

## Purpose
The `case_documents` table stores uploaded evidence files linked to a case.

It is the system’s main record of:
- what evidence was uploaded
- where it is stored
- whether it has been processed
- how it was classified and verified

This table is the entry point into the evidence processing pipeline.

---

## Key Concept

A case can have many supporting documents:
- bank statements
- screenshots
- emails
- letters
- receipts
- PDFs
- other uploaded evidence

This table tracks each document as a managed evidence object.

---

## Core Fields

### Identity
- `id` — unique document identifier
- `case_id` — parent case

---

### File Details
- `filename` — stored filename
- `original_filename` — original user-uploaded filename
- `file_size`
- `mime_type`

---

### Classification
- `document_type` — claimed or assigned type
- `verified_document_type` — verified / system-inferred type
- `exhibit_label` — human-friendly evidence label

---

### Upload / Storage
- `upload_date`
- `file_url`
- `storage_provider`
- `storage_bucket`
- `storage_path`

---

### Processing State
- `is_processed`
- `processing_status`
- `processing_error`

---

### Verification
- `verification_status`
- `verification_confidence`

---

### Integrity / Linking
- `sha256` — content hash
- `content_latest_id` — latest related content/version record

---

## How It Is Used

Documents are:

1. Uploaded by users or the system
2. Stored in Supabase Storage or another storage layer
3. Classified and verified
4. Passed into:
   - chunking
   - extraction
   - evidence processing
   - reporting

---

## Relationship to Other Tables

- `cases` → parent case
- `case_documents` → evidence file registry
- downstream likely includes:
  - chunks
  - extracted content
  - evidence processing results

This table is the bridge between:
→ stored files  
and  
→ structured evidence intelligence  

---

## Design Significance

This table enables:

- **evidence traceability**
- **storage governance**
- **processing orchestration**
- **document verification**

Without it, evidence handling becomes:
→ ad hoc and untraceable

With it, evidence becomes:
→ structured, auditable, and pipeline-ready

---

## Risks / Things to Watch

- mismatch between `document_type` and `verified_document_type`
- broken storage references
- duplicate uploads without hash handling
- processing failures not surfaced clearly
- missing linkage to downstream extracted content
- txt files cant be not processed downstream
