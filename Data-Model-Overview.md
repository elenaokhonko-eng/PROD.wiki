# Data Model Overview

## Purpose
This section explains the core database structure of GuideBuoy.

The system is centered around a **case lifecycle**, from intake → evidence → extraction → decision → reporting.

---

## Core Entities


- [[cases table]]
- [[case_narratives table]]
- [[case_intake table]]
- [[case_events table]]
- [[case_extract_runs table]]
- [[case_validation_runs table]]
- [[case_entitlements table]]
- [[case_documents table]]
- [[case_document_chunks table]]
- [[case_documents_content table]]
- [[case_document_extractions table]]
- [[case_document_verifications table]]
- [[case_documents_enriched view]]
- [[public_decisions table]]
- [[v_latest_validation view]]
- [[v_latest_validation_run view]]
- [[regulatory_documents table]]
- [[regulatory_clauses table]]
- [[case_outcomes table]]
- [[decision_sources_inbox table]]
- [[reports table]]
- [[backfill_embeddings_v1]]
- [[evidence_processed_v2]]
- [[run_case_extract_v3]]
- [[run_case_decision_v1]]
- [[tier‐0 narrative generator]]
- [[run_report_selfserve_v1]]
- [[decision_url_inbox]]

---

## Data Flow (High Level)

1. Case is created
2. Documents are uploaded
3. Documents are chunked
4. Extraction runs process evidence
5. Decision runs evaluate eligibility/strength
6. Reports are generated

---

## Important Notes

- The database is designed for **AI-driven workflows**
- Most tables support **multi-stage processing**
- JSON fields are used for flexible AI outputs