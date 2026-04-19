# regulatory_clauses table

## Purpose
The `regulatory_clauses` table stores individual clauses extracted or normalized from regulatory documents.

It breaks larger regulatory documents into smaller, addressable units such as:
- duties
- obligations
- definitions
- rule statements
- loss-sharing provisions

This makes regulatory reasoning more precise and searchable.

---

## Key Concept

Whole regulatory documents are too large and too broad for precise matching.

This table turns them into:
→ clause-level knowledge units

That enables:
- targeted retrieval
- clause-level citation
- precise rule mapping to case facts

---

## Deployed vs roadmap

The **production** table (see `supabase/migrations/*_remote_schema.sql`) currently stores: `id`, `document_id`, `clause_ref`, `clause_type`, `title`, `text_content`, `source_ref`, `created_at`, `embedding`. Richer clause metadata (structured `conditions` / `exceptions`, applicability windows, etc.) may be added later — treat such fields as **roadmap** until they appear in a migration. Narrative in [[GuideBuoy Data Schema Reference]] §1 describes this split explicitly.

---

## Core Fields

### Identity
- `id`
- `document_id` — parent regulatory document

---

### Clause Identity
- `clause_ref` — stable clause reference
- `clause_type` — type of clause (duty, definition, remedy, etc.)
- `title`

---

### Content
- `text_content` — the actual clause text

---

### Source Tracking
- `source_ref` — provenance / source location

---

### Metadata
- `created_at`

---

### Search / Retrieval
- `embedding` — vector representation for semantic retrieval

---

## How It Is Used

Clauses are used for:

1. matching case facts to obligations
2. grounding decision logic
3. supporting report citations
4. retrieval-augmented generation
5. regulatory explanation in outputs

---

## Relationship to Other Tables

- `regulatory_documents` → full source document
- `regulatory_clauses` → clause-level rule units

Also conceptually linked to:
- decision runs
- policy decisions
- report generation
- retrieval systems

---

## Design Significance

This table enables:

- **fine-grained regulatory retrieval**
- **clause-level explainability**
- **better semantic search**
- **more precise legal / policy grounding**

Without this table:
→ the system must reason over full documents, which is noisy and imprecise

With it:
→ the system can cite specific rule units

---

## Important Pattern

Clauses should be:

- traceable to a source document
- stable in reference
- typed consistently
- embedding-ready

This preserves:
→ reproducibility  
→ trust  
→ explainability  

---

## Risks / Things to Watch

- inconsistent `clause_type` taxonomy
- weak `clause_ref` stability
- missing linkage back to source document sections
- embedding drift if clause text changes
- duplicate clauses across versions of the same document