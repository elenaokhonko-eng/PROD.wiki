# case_document_chunks table

## Purpose
The `case_document_chunks` table stores segmented pieces of document content.

It converts:
→ full documents  
into  
→ smaller, structured chunks suitable for AI processing  

This is required because LLMs cannot process large documents efficiently in one pass.

---

## Key Concept

Documents are broken into chunks so they can be:
- processed by AI models
- embedded into vector space
- searched and retrieved efficiently

Each chunk represents a **small, addressable unit of content**.

---

## Core Fields

### Identity
- `id` — unique chunk identifier
- `content_id` — reference to the parent content/document version

---

### Chunk Content
- `chunk_index` — order within the document
- `chunk_text` — actual text content

---

### Positioning
- `page_start`
- `page_end`
- `char_start`
- `char_end`

These allow mapping back to the original document.

---

### Structure
- `section_title` — logical section
- `chunk_type` — type of content (text, table, header, etc.)

---

### Metadata
- `metadata` — additional structured info (JSON)
- `created_at`

---

## How It Is Used

Chunks are:

1. Created after document ingestion
2. Used for:
   - AI extraction
   - embeddings / vector search
   - retrieval-augmented generation (RAG)
   - highlighting source references

---

## Relationship to Other Tables

- `case_documents` → original file
- `case_document_chunks` → processed text segments
- downstream:
  - extraction runs
  - embeddings tables
  - evidence processing

---

## Design Significance

This table enables:

- **scalable AI processing**
- **precise referencing of evidence**
- **RAG pipelines**
- **explainability (source grounding)**

Without chunking:
→ large documents become unusable for LLM workflows  

---

## Important Pattern

Chunks must be:

- ordered (`chunk_index`)
- traceable (page + char positions)
- consistent in size

This ensures:
→ reliable downstream processing

---

## Risks / Things to Watch

- poor chunk size (too large or too small)
- loss of context across chunks
- incorrect page/character mapping
- inconsistent `chunk_type` usage