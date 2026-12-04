# Jyotirmoy Bardhan

### Principal AI Architect & Forward Deployed Engineering (FDE) Lead
**Distributed Systems · Enterprise AI Platforms · Agentic AI Governance · Multi-Cloud (AWS · Microsoft Azure · Google Cloud)**

---

## Executive Profile

I am a **Principal AI Architect and Forward Deployed Engineering (FDE) Lead** with **18 years** of progression from Python backend engineering and lead machine learning engineering to enterprise architecture authority across **AWS, Microsoft Azure, and Google Cloud**. I design, govern, and forward-deploy regulated, multi-tenant enterprise AI and distributed systems—owning baseline-to-target architectures (**TOGAF ADM, Zachman, C4, ArchiMate, Cloud Well-Architected Reviews, ADRs**), build-versus-buy TCO, and production cutovers across **12–35 member cross-functional programmes**.

Every production agentic platform I architect enforces one non-negotiable invariant:

> **Models propose, deterministic services decide.**

AI agents never hold external write or trade-execution credentials. Proposals pass through typed read-only MCP/A2A boundaries, CFG grammar-constrained schemas, deterministic OPA/Rego policy gates, cryptographic approval tokens, bitemporal RLS ledgers, monotonic epoch-fenced outboxes, and Multi-AZ recovery (`<4h RTO, <15m RPO`)—taking systems well beyond POCs into sustained production scale.

---

## Verified Production Impact Across Regulated Programmes

| Dimension | Verified Production Outcome |
|---|---|
| **Duplicate External Dispatches** | Reduced by **96%–97%** (`3.4% → <0.1%`, zero policy breaches) via monotonic `workflow_epoch` fencing & ack reconciliation |
| **Multi-System Writeback Completion** | Lifted **91.4% → 99.4%** at **99.9% availability** with zero un-reconciled commits |
| **AI Inference Unit Economics** | Cut per-unit inference cost by **34%–56%** (`$0.19 → $0.125/doc`, `$0.68 → $0.37/packet`, `$0.94 → $0.41/unit`) |
| **Operational & FinOps ROI** | **54.8% net reduction** in median completion time (matched-cohort), **19.5 → 4.2 day** turnaround, **20%–30%** vendor overspend cut |

---

## Signature Reference Pattern: Governed Agentic Execution

```mermaid
flowchart LR
    subgraph Propose["Probabilistic Proposal Plane (Zero Write Credentials)"]
        A["Bounded Agent / LLM<br/>(Bedrock · Azure Foundry · Vertex AI)"]
        M["SHA-256-Pinned Read-Only MCP<br/>& Signed A2A Agent Cards"]
        CFG["CFG-Constrained JSON<br/>(XGrammar / Outlines) + Span Verifier"]
        A <--> M
        A --> CFG
    end

    subgraph Decide["Deterministic Control Plane"]
        OPA["Stage-1 OPA/Rego Policy Gate<br/>& Optimistic Concurrency"]
        HITL["Tier-0/1/2 Human Approval<br/>(Temporal Signals / Cryptographic Ref)"]
        OUT["Fenced Transactional Outbox<br/>(Monotonic Epoch + Ack Reconciliation)"]
        OPA --> HITL --> OUT
    end

    subgraph Audit["Authoritative State & WORM Governance"]
        PG["Bitemporal RLS Ledger<br/>(PostgreSQL 16+ · CMEK)"]
        WORM["Immutable WORM Audit<br/>(S3 Object Lock · GCS · Blob)"]
        OTEL["Zero-PHI OTel GenAI<br/>& Unit-Cost FinOps"]
        OUT --> PG
        OUT --> WORM
        OUT -.-> OTEL
    end

    CFG --> OPA
```

---

## Architectural Invariants & Systems Engineering Depth

### 1. Two-Stage Write Authority & Deterministic Control Planes
- **Zero-Write Agent Sandboxes:** External write, clinical submission, and trade-execution credentials are stripped from all LLM runtimes and MCP tool servers; agents emit strictly **CFG grammar-constrained JSON** (`XGrammar` / `Outlines`).
- **Policy-as-Code Gates:** Sub-5 ms to ~250 ms **OPA/Rego** policy engines enforce suitability, 30-day wash-sale blocks, Delegation-of-Authority (DoA) budget thresholds, and regulatory compliance before any human or automated dispatch.
- **Cryptographic Approval Binding:** Tier-0/1/2 human sign-offs bind via **Temporal signals**, step-up MFA, and short-lived KMS-signed approval tokens (`approval_ref`, 5-min TTL).

### 2. Durable Orchestration, Concurrency Fencing & Fault Isolation
- **Dual-Runtime Separation:** **Temporal** (or Azure Durable Functions) owns multi-day, crash-resilient outer workflows, timers, and human waits; **LangGraph (`StateGraph`)** owns strictly bounded single-step reasoning subgraphs (`≤6` tool calls); signed **A2A Agent Cards** govern asynchronous cross-boundary delegation.
- **Concurrency & Idempotency:** Atomic transactional outboxes (`FOR UPDATE SKIP LOCKED`), monotonic **`workflow_epoch` / `order_epoch`** fencing tokens, asynchronous destination-state & read-before-retry ack reconciliation, FHIR `If-Match` ETag optimistic concurrency (`409 STALE_PRECONDITION`), and strict 3-state externalized ledgers (`TRANSPORT_ACK` → `DOWNSTREAM_ACCEPTED` → `WORKFLOW_COMPLETED`).
- **Streaming & Replay Discipline:** Decoupled **Apache Kafka / Amazon MSK** intake and **Apache Flink** / **Dataflow (Apache Beam)** enrichment sustaining sub-second freshness under bursts; explicit source-scoped amendment semantics in PostgreSQL; immutable **S3 / Blob / GCS** controlled replay over in-place mutation.

### 3. Bitemporal Grounding, Hybrid Retrieval & Knowledge Graphs
- **Bitemporal Canonical State:** Authoritative operational truth lives in **PostgreSQL 16+ (Row-Level Security, `valid_at` vs. `known_at`, per-tenant KMS CMEKs)** rather than mutable vector memory—preserving auditable historical accuracy across retroactive policy, tax-lot, or clinical amendments.
- **Verifiable Hybrid RAG & Graphs:** Dual BM25 lexical + HNSW/k-NN vector retrieval (`pgvector`, Qdrant, Amazon OpenSearch, Azure AI Search, Vertex AI Vector Search) fused via Reciprocal Rank Fusion (`k=60`) with **deterministic byte-offset/SHA-256 span verification** (`99.6%` grounding) and depth-capped **Amazon Neptune (Gremlin)** compatibility traversals subordinated to exact-identifier precedence (`<400 ms` SLO).

### 4. Inference Architecture, Latency Engineering & Unit-Cost FinOps
- **Layered Routing Cascade:** `<5 ms` Aho-Corasick pre-filtering and calibrated classical ML scoring (**LightGBM / XGBoost**, Platt calibration) route routine work away from frontier models; **expected-value (EV) gated routing**, **prompt-prefix KV-caching**, dynamic token caps, and a self-hosted **`vLLM` / `SGLang` Tier-S** escape hatch cut per-unit inference cost **34%–56%**.
- **Workload Isolation:** Interactive copilot, Quick Review, and CFO/TPRM query pools are strictly isolated from overnight batch sweeps and month-end ERP backfills, sustaining `≤380 ms–500 ms` p95 control-plane latency under 10× load.

### 5. Zero-Trust AI Security, Privacy & LLMOps Release Gates
- **Hostile-Payload Containment:** Hardware-isolated **Firecracker MicroVMs** for untrusted external portals and **zero-credential OCR / Document AI sandboxes** (`0.92` calibrated quarantine) neutralize indirect prompt injection and payload poisoning; **SPIFFE/SPIRE** mTLS, **RFC 8693 OAuth**, build-time SHA-256 MCP manifest pinning, **VPC Service Controls**, and **Binary Authorization** harden runtime boundaries.
- **Privacy & Regulatory Assurance:** **Cloud DLP** commercial redaction + BigQuery **k-anonymity** cohort guards (`1,500+` enterprises), **Microsoft Presidio** zero-PHI OpenTelemetry GenAI tracing, and **WORM** immutable audit retention satisfying **FINRA 3110/3120/3130, SEC 17a-4, HIPAA 45 CFR §164.312, 42 CFR Part 2, SOC 2 Type II, SOX, and PCI-DSS SAQ-A**.
- **Release-Blocking Evaluation & DR:** SME-adjudicated golden datasets (`n ≥ 500–1,250`, Cohen's `κ ≥ 0.80–0.85`), **Promptfoo / DeepEval** adversarial CI gates, two-breach hourly PSI drift auto-rollback, 30-second Valkey tenant kill switches, 5-tuple atomic manifest rollbacks, and Multi-AZ DR drills (`<4h RTO, <15m RPO`).

---

## Engineering Trade-Offs I Optimize For

| Common Anti-Pattern | Production Pattern Adopted | Accepted Trade-Off |
|---|---|---|
| Direct LLM write tool-calling | Read-only SHA-256-pinned MCP + CFG JSON + OPA/Rego + fenced outbox | `5 ms–250 ms` policy gate overhead to guarantee zero unauthorized mutations |
| Fine-tuning LLMs on volatile policies | Bitemporal hybrid RAG + deterministic byte-offset/SHA-256 span verifier | Retrieval & span-verification engineering for instant policy currency (`99.6%` grounding) |
| Blind retries on external write timeouts | Monotonic `workflow_epoch` fencing + destination-state ack reconciliation | Explicit async ack state machine eliminating **96%–97%** of duplicate dispatches |
| All-frontier LLM routing on shared pools | Deterministic/ML cascade + EV-gated routing + KV-caching + `vLLM`/`SGLang` + pool isolation | Multi-tier routing complexity cutting inference unit cost **34%–56%** |
| Tenant ACL views over raw benchmark data | Mandatory Cloud DLP redaction + BigQuery k-anonymity cohort suppression | Suppressing small niche cohorts to guarantee zero cross-tenant NDA leakage |
| Pure vector search on technical specs | Exact-identifier precedence + mandatory compatibility filters + bounded Gremlin graph | Lower recall on ambiguous queries accepted over incompatible recommendations |

---

## Core Technical Stack & Multi-Cloud Matrix

| Capability Domain | Technologies & Patterns |
|---|---|
| **Enterprise Architecture & Governance** | TOGAF ADM, Zachman Framework, C4, ArchiMate, AWS/Azure/GCP Well-Architected Reviews, ADRs, Build-vs-Buy TCO, Staged Canary Cutovers (`5% → 25% → 100%`) |
| **Agentic AI, Orchestration & Protocols** | LangGraph (`StateGraph`), Temporal, Azure Durable Functions, MCP (SHA-256 pinning), A2A (signed Agent Cards), XGrammar/Outlines CFG JSON, Saga Compensation |
| **Multi-Cloud AI Platforms & FinOps** | **AWS:** Bedrock, Textract, Transcribe, ECS Fargate, EKS, PrivateLink · **Azure:** AI Foundry, Azure OpenAI, Document Intelligence, AI Search, AKS/ACA, APIM · **GCP:** Vertex AI (Gemini, Vector Search, Document AI, KFP v2, Model Registry), GKE, Cloud Run, Apigee · **FinOps:** EV-gated routing, KV-caching, vLLM/SGLang |
| **Distributed Systems & Streaming** | Python, FastAPI, TypeScript, React, Docker, Terraform; PostgreSQL 16+ (RLS, bitemporal, `pgvector`), Redis/Valkey, BigQuery, Apache Iceberg, ClickHouse; Kafka/MSK, Apache Flink, Pub/Sub, Dataflow (Beam), Azure Service Bus, EventBridge/SQS FIFO |
| **RAG, Graphs, ML & Federated Learning** | Hybrid BM25 + HNSW/k-NN (`pgvector`, Qdrant, OpenSearch, Azure AI Search, Vertex Vector Search), Amazon Neptune (Gremlin), Sentence-BERT, LightGBM, XGBoost, Flower (`FedXgbBagging`) |
| **Zero-Trust AI Security & LLMOps** | SPIFFE/SPIRE mTLS, RFC 8693 OAuth, OPA/Rego, Firecracker MicroVMs, VPC-SC, Binary Authorization, KMS/Key Vault CMEKs, Cloud DLP & Microsoft Presidio, WORM (SEC 17a-4 / HIPAA / 42 CFR Part 2 / SOX), Promptfoo, DeepEval, Langfuse, OpenTelemetry GenAI |

---

## Career Progression & Education

- **Principal AI Architect & FDE Lead** — *TT Infotechs, Bengaluru* *(Oct 2022 – Present)* · Enterprise architecture authority & forward-deployed cutover leadership across AWS, Azure, and Google Cloud (14–24 member programmes).
- **Senior AI Solutions Architect** — *TT Infotechs, Mumbai* *(Nov 2019 – Sep 2022)* · End-to-end cloud AI/ML solution architectures, HLDs/LLDs, and technical direction across a **35-member engineering team**.
- **Lead Machine Learning Engineer** — *Sansotech Solutions, Pune* *(Sep 2017 – Oct 2019)* · Technical leadership for a **27-member ML engineering team** spanning modeling, training–serving parity, and production reliability.
- **Senior Machine Learning Engineer** — *Niv-Tech Solutions, Bengaluru* *(Aug 2014 – Aug 2017)* · Production predictive ML pipelines, inference services, and enterprise integration.
- **Software Engineer (Python / Backend)** — *Niv-Tech Solutions, Hyderabad* *(Nov 2008 – Jul 2014)* · Production backend services, REST APIs, and relational persistence in Python, Django, Flask, and SQL.

**Education:** Master of Computer Applications (MCA) — *IGNOU* · B.Sc. (Mathematics) — *University of Calcutta*
