# case_documents_content table

## Purpose
The `case_documents_content` table stores the parsed and normalized content of a document.

It represents the transformation from:
→ raw file (PDF, image, etc.)  
to  
→ structured, machine-readable content  

This is the foundation for chunking and downstream AI processing.

---

## Key Concept

A document is not directly usable by AI.

It must first be:
1. parsed (OCR / text extraction)
2. normalized
3. structured

Each parsing attempt creates a **new content version**.

---

## Core Fields

### Identity
- `id` — unique content record
- `document_id` — parent document

---

### Parsing / Processing
- `model` — model used for parsing (OCR / AI)
- `prompt_version` — parsing prompt version
- `pipeline_version` — overall pipeline version

---

### Content
- `text_content` — full extracted text
- `content_json` — structured representation of content

---

### Metadata
- `language`
- `page_count`
- `parsed_at`

---

### Status
- `parse_status` — success / failed / partial
- `parse_errors` — errors encountered

---

### Integrity
- `content_sha256` — hash of parsed content

---

## How It Is Used

Content records are:

1. Created after document upload
2. Used as input for:
   - chunking (`case_document_chunks`)
   - extraction pipelines
   - embeddings / RAG

---

## Relationship to Other Tables

- `case_documents` → raw file
- `case_documents_content` → parsed content
- `case_document_chunks` → segmented content

This is the **middle transformation layer**.

---

## Design Significance

This table enables:

- **versioned parsing**
- **reprocessing with improved models**
- **traceability of parsing logic**
- **stable downstream chunking**

Without this layer:
→ reprocessing would overwrite previous results  

---

## Important Pattern

Never overwrite parsed content.

Always:
→ create a new content record when:
- model changes
- pipeline improves
- parsing logic is updated

---

## Risks / Things to Watch

- inconsistent `content_json` structure
- missing linkage to latest content (`content_latest_id`)
- poor OCR quality affecting downstream pipelines
- not reprocessing documents when pipeline improves