# ADR: System One Decision Layer (Laya / Jev) & Multi-Tenant Hybrid RAG for Custom CSKH & Storefront Consultation

- **Status:** Accepted
- **Date:** 2026-12-19
- **Context:** Omni-Core (`Go`) + GOSO (System Two) + CRM Next.js + Storefront (Reference vertical: Pin Nam Phương)
- **Topology:** Two-server split — `251` (`45.32.102.251`, App & Realtime) + `105` (`45.77.46.105` / private VLAN `10.40.96.3`, Data & AI)

---

## 1. Problem & Hardware Reality

We need a multi-tenant RAG + decision architecture where:
1. Every tenant (`tenant_id`) can input **custom CSKH knowledge** (policies, FAQs, tone/rules, price tables, and staff-approved Golden Q&A) and auto-sync **live Storefront product catalogs** (prices, promos, SKUs, descriptions, links).
2. We have **no pre-existing CSKH training dataset**, and GOSO (System Two) is evolving rapidly.
3. Hardware constraints measured on 2026-12-19 strictly bound what we can self-host:

| Server | CPU | RAM | Disk Free | GPU | Role |
|---|---|---|---|---|---|
| **`251`** (`45.32.102.251`) | 6 vCPU Xeon (busy — load ~6–7) | 15 GiB (~11 GiB avail after cleanup) | 52 GiB (82%) | None | App & Realtime (`omni-core`, `omni-web`, `storefront`, `goso`, gateways, `redis`, `nsqd`) — **ZERO AI/RAG containers allowed here** |
| **`105`** (`10.40.96.3`) | 4 vCPU AMD EPYC (load ~1.5, ~2.2 vCPU free) | 11 GiB (**7.9 GiB avail**) | **153 GiB** (35%) | None | Data & AI (`omni_db`, `pgvector`, `Laya ONNX` sidecar, lightweight NSQ doc parser) |

---

## 2. Core Architectural Decisions

### 2.1. Vector Store: `pgvector/pgvector:pg16-alpine` on `105`
- **Decision:** Upgrade `omni_db` on `105` from `postgres:16-alpine` to **`pgvector/pgvector:pg16-alpine`** (matching `musl` libc!) and enable extensions `vector`, `pg_trgm`, `unaccent`.
- **Why not Qdrant/Milvus right now?**
  - Scope is Custom CSKH KB + Storefront Catalog + Golden Q&A (tens to hundreds of thousands of chunks across tenants, NOT millions of raw chat/crawler posts).
  - **Transactional consistency:** Product price/visibility edits (`PUT /api/v1/catalog/products/{id}`) and KB deletions stay strictly consistent with Postgres — no stale prices leaked to customers.
  - **Single-query Hybrid Search (BM25/FTS + Vector RRF):** Exact lexical match via `tsvector` catches exact SKUs (`PNP-1608`, `LR6W`, `LR03`, `CR2032`) that pure dense vectors confuse, while `halfvec` HNSW handles Vietnamese semantic synonyms.
  - **Collation safety guardrail:** NEVER swap a `postgres:16-alpine` (`musl`) data directory directly onto Debian (`glibc`) `pgvector/pgvector:pg16`. Use **`pgvector/pgvector:pg16-alpine`** (or clean `pg_dump` / `pg_restore` into a new container).

### 2.2. Embeddings: External API Provider behind `EmbeddingProvider` Port
- **Decision:** Use an external API embedding model (`text-embedding-3-small` with Matryoshka `dimensions=512` or Gemini embedding `dim=768`) behind a clean Go port `EmbeddingProvider`.
- **Why not local CPU embeddings on `105`?**
  - `105` has only ~2.2 free vCPUs without GPU; bulk PDF/Excel ingestion would saturate CPU and impact Postgres / `crawler-worker`.
  - Vietnamese CSKH slang/abbreviations ("pin tiểu", "hóa đơn đỏ", "lấy sỉ 1 thùng") perform significantly better with API embeddings at negligible cost (~$0.02 / 1M tokens).
- **Anti-lock-in rule:** Every `kb_chunks` row MUST record `embedding_model` and `embedding_dim`, with an NSQ re-index job per tenant if the provider ever changes to self-hosted ONNX (`multilingual-e5-small` INT8).

### 2.3. System One Decision Layer: `Laya` ONNX (Primary on `105`) + `Jev` (Optional Shadow Benchmark)
- **Decision:** Introduce a provider-agnostic Go port `SystemOneDecider` (`Choice`, `Score`, `Noul`) in `omni-core` supporting `mock | laya | jev` and execution modes `shadow | active` (following `@buberlo/jev-core` principles).
- **Deployment on `105` (`10.40.96.3:8095`, internal VLAN only):**
  - Run `convaiinnovations/laya` (Apache 2.0, mmBERT-base 322M params, ONNX Runtime) with hard resource caps:
    - `cpus: "1.5"`
    - `mem_limit: 1536m`
    - `OMP_NUM_THREADS=2`
- **Role & Guardrails:**
  - System One **never generates free-form customer text** and **never widens permissions** (cannot override `TierEvaluator`, `replygate`, or tenant isolation).
  - Keep calls bounded to **1–2 high-value gates per inbound turn** on CPU (`Intent/Handoff Router` + optional `Grounding Judge` in `shadow` mode) to protect latency and `105` CPU headroom.
  - Log `(state_digest, question, decision, human_correction)` to build a real RLCD fine-tuning dataset over 2–4 weeks of CRM operation.

### 2.4. Document Parsing: Lightweight Native / Rust Worker over NSQ (Reject Heavy OCR)
- **Decision:** Reject heavy Python OCR stacks (e.g., Docling full OCR consuming 2–4 GB RAM / 4 cores on CPU-only `105`).
- Use lightweight Go native parsers (`excelize` for `.xlsx`/`.csv`, text extraction for `.docx`/`.pdf`/`.md`) or a bounded `Kreuzberg` sidecar consuming NSQ `kb.ingest.jobs` with `concurrency=1`.

---

## 3. End-to-End Pipeline

```mermaid
flowchart LR
    In["Inbound Msg (Zalo/FB/IG/Tele/WA/LINE/Email)"] --> Gate["Debounce + TierEvaluator + ReplyGate"]
    Gate --> S1["System One (Laya ONNX on 105)<br/>Intent / Handoff / NeedRAG"]
    S1 -- "Complaint / Escalation" --> Human["HUMAN_TAKEN_OVER + Staff Notify"]
    S1 -- "NeedRAG = true" --> RAG["Hybrid Search on 105<br/>pgvector halfvec + tsvector RRF<br/>(tenant_id scoped)"]
    RAG --> S2["System Two (GOSO on 251)<br/>Top-K Chunks + Custom CSKH Rules + CustomerContext"]
    S2 --> Judge["System One Grounding Judge<br/>(shadow -> active)<br/>Check price/policy hallucination"]
    Judge --> Out["Outbound Reply + Storefront Link"]
    Out --> Loop["CRM 1-Click 'Save to KB'<br/>+ RLCD Decision Logs"]
```

---

## 4. Three-Layer Multi-Tenant CSKH Input Model

Every tenant (`tenant_id`) owns isolated knowledge across 3 layers:
1. **CSKH Profile & Rules:** Tone/pronouns, business hours, strict non-hallucination rules, escalation triggers.
2. **Live Storefront Catalog (Auto-Sync via NSQ):** Automatically chunks & embeds active/published products (name, SKU, category, price, sale price, description, availability, `/san-pham/{slug}` URL) whenever created/updated in CRM.
3. **Custom CSKH KB:**
   - Structured Policy / FAQ / Script cards (tagged: shipping, warranty, VAT, wholesale, objection handling).
   - Uploaded documents (`.xlsx` price lists, `.docx`, `.pdf`, `.md`) parsed via NSQ.
   - 1-click **Golden Q&A** saved directly from verified staff replies in CRM chat.

---

## 5. Phased Delivery Plan

- **Phase 1 — Hybrid RAG Foundation & Storefront Consultation MVP** *(~300 MB RAM on `105`)*:
  - Upgrade `105` Postgres to `pgvector/pgvector:pg16-alpine` & create `kb_documents` / `kb_chunks` schema.
  - `EmbeddingProvider` port + API implementation + Hybrid Search (FTS + Vector RRF) service.
  - NSQ-backed Live Storefront Catalog Auto-Sync + Custom CSKH KB CRUD API.
  - Wire RAG retrieval + Tenant CSKH Rules into GOSO prompt builder.
  - CRM Next.js UI (`/ai/knowledge`) for Custom CSKH Cards, Catalog Sync toggle, and live test search.
- **Phase 2 — System One (`Laya` ONNX) on `105` & Shadow Evaluation** *(+1 GB RAM, capped 1.5 vCPU)*:
  - Deploy `Laya` ONNX sidecar on `10.40.96.3:8095` (internal VLAN only, resource-capped).
  - Implement `SystemOneDecider` (`mock | laya | jev`, `shadow | active`) + decision audit log table.
  - Wire Pre-RAG Intent/Handoff Router & Post-Generation Grounding Judge (`shadow` first).
- **Phase 3 — Lightweight Document Upload & Continuous Learning Flywheel**:
  - NSQ worker for `.xlsx` / `.docx` / `.pdf` / `.md` ingestion (`concurrency=1`).
  - 1-click **"Save to Knowledge Base"** button on CRM chat staff messages + RLCD log export.
