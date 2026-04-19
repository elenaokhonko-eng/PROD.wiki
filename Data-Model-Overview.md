# Data Model Overview

## Purpose
This section explains the core database structure of GuideBuoy.

The system is centered around a **case lifecycle**, from intake → evidence → extraction → decision → reporting.

**Start here for architecture + governance:** [[GuideBuoy Data Schema Reference]] — design principles, pipeline boundaries, and **schema truth** notes (what is deployed vs roadmap).

**Frontend (Elena) handover:** [[Frontend Integration Handover]] — which Edge Functions to call, which tables to read for gaps / documents / tier‑0 / paid report, and entitlement RPCs.

---

## Core Entities


- [[cases table]]
- [[case_narratives table]]
- [[case_intake table]]
- [[case_events table]]
- [[case_extract_runs table]]
- [[case_validation_runs table]]
- [[case_decision_runs table]]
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
- [[user_entitlements table]]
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
- **Ground truth & learning** (`case_outcomes`, external precedents) are isolated from the **live** eligibility path — see [[GuideBuoy Data Schema Reference]] §0–§2.11
- **`v_latest_validation`** views are keyed by **`extract_run_id`**, not `case_id` — see [[v_latest validation view]]