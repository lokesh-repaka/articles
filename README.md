# 🛡️ Enterprise AI Governance & Security Architecture Series

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Articles](https://img.shields.io/badge/Articles-Published-success.svg)](articles/)
[![Keycloak](https://img.shields.io/badge/IAM-Keycloak_24+-red.svg)](https://www.keycloak.org/)
[![SPIFFE/SPIRE](https://img.shields.io/badge/Zero--Trust-SPIFFE%2FSPIRE-blueviolet.svg)](https://spiffe.io/)
[![OpenFGA](https://img.shields.io/badge/ReBAC-OpenFGA-purple.svg)](https://openfga.dev/)
[![Policy-as-Code](https://img.shields.io/badge/Policy--Engine-Open_Policy_Agent-green.svg)](https://www.openpolicyagent.org/)
[![HashiCorp Vault](https://img.shields.io/badge/Secrets-HashiCorp_Vault-black.svg)](https://www.vaultproject.io/)
[![OpenMetadata](https://img.shields.io/badge/Data_Governance-OpenMetadata-orange.svg)](https://open-metadata.org/)
[![Model & Prompt Governance](https://img.shields.io/badge/Model_%26_Prompt_Governance-MLflow_%2B_LiteLLM-0194E2.svg)](https://mlflow.org/)
[![Runtime & FinOps](https://img.shields.io/badge/Runtime_%26_FinOps-E2B_%2B_ContextForge-0F766E.svg)](articles/09-agent-runtime-governance/README.md)

> A curated, engineering-first repository of deep-dive architectural guides, real-world failure analyses, production blueprints, and hands-on implementations for securing and governing Autonomous AI Agents in enterprise environments.

---

## 📚 Articles & Architecture Guides

| # | Article Title | Core Focus | Architecture & Code | Status |
| :-: | :--- | :--- | :---: | :-: |
| **01** | [**The Missing Guardrail in AI: Why "Prompt Rules" Won't Save You and How Identity Governance Protects Production**](articles/01-ai-and-identity-governance/README.md) | AI Governance fundamentals, Replit DB drop & frontier model sandbox escape postmortems, Keycloak Human IAM, OPA policy gates, and a glimpse into SPIFFE/SPIRE. | [Companion Code](articles/01-ai-and-identity-governance/code/) | ✅ Published |
| **02** | [**Agent Identity Governance with SPIFFE & SPIRE: Cryptographic Identity, Attestation, and mTLS for Multi-Agent AI Systems**](articles/02-agent-identity-governance-spiffe-spire/README.md) | Multi-agent authentication problem, SPIFFE vs. SPIRE, Trust Domains, 7-step Node & Workload Attestation, Workload vs. Logical Agent identity, and hands-on LangGraph + Docker + mTLS lab. | [Hands-On Lab Repo](https://github.com/data-guru0/SPIFEE-SPIRE-Agent-Identity-Governance.git) | ✅ Published |
| **03** | [**Authorization Governance with OpenFGA: Relationship-Based Access Control (ReBAC) for Humans and AI Agents**](articles/03-authorization-governance-openfga/README.md) | Solving NexaBank's 8 compliance findings, dual-identity (Keycloak + SPIRE → OpenFGA) checks, Maker-Checker SoD, conditional agent caps, orphaned JML cleanup, and policy CI/CD testing. | [Hands-On Lab Repo](https://github.com/data-guru0/OpenFGA-Auhtorization-Governance.git) | ✅ Published |
| **04** | [**Policy Governance with Open Policy Agent (OPA) & Envoy Proxy: Enforcing Deterministic Business Rules for AI Agents**](articles/04-policy-governance-opa/README.md) | Policy vs. Authorization Governance, PDP (OPA) vs. PEP (Envoy `ext_authz`), modular Rego (`envoy_authz.rego`, `tools.rego`, `data.json`), missing-field trap, fail-closed vs. fail-open, and stopping an unapproved ₹75,000 transfer. | [Hands-On Lab Repo](https://github.com/data-guru0/OPA-and-Envoy-Proxy-Policy-Governance.git) | ✅ Published |
| **05** | [**Secrets & Credentials Governance with HashiCorp Vault: Zero Hardcoded Secrets, Dynamic DB Leases, and Transit Encryption for AI Agents**](articles/05-secrets-governance-hashicorp-vault/README.md) | Eliminating `.env` leaks, Vault architecture & Shamir Seal/Unseal, AppRole machine auth, least-privilege HCL policies, dynamic PostgreSQL users, Transit Encryption-as-a-Service, Vault Agent rotation, and 3-level revocation. | [Hands-On Lab Repo](https://github.com/data-guru0/Hashicorp-Vault---Secrets-Credentials-Governance.git) | ✅ Published |
| **06** | [**Data Governance for AI with OpenMetadata: Cataloging, PII Classification, Data Quality, Lineage, and Data Products**](articles/06-data-governance-openmetadata/README.md) | Connecting databases (90+ connectors), 5 ingestion agents, Catalog vs. Discovery & FQN, Glossaries vs. Descriptions, Tags + OPA, Auto-PII, Profiling & Quality Incidents, Lineage, Data Domains/Products & Collaboration. | [Hands-On Lab Repo](https://github.com/data-guru0/OpenMetadata-for-Data-Governance) | ✅ Published |
| **07** | [**Model Governance for Enterprise AI: Evaluating, Registering, Shadowing, Canarying, and Auditing LLMs with DeepEval, MLflow, and LiteLLM**](articles/07-model-governance-mlflow-litellm/README.md) | 7-week model lifecycle (Nova vs. Atlas vs. Sentinel), DeepEval & Ragas exams, cross-family judge, MLflow `@champion`/`@challenger` registry, LiteLLM shadow & canary routing, 15s auto-rollback, drift checks & SHA-256 audit chains. | [Hands-On Lab Repo](https://github.com/data-guru0/Model-Governance-Crash-Course) | ✅ Published |
| **08** | [**Prompt Governance for Enterprise AI: Prompt-as-Code, MLflow Registries, CI Eval Gates, and Zero-Downtime Rollbacks**](articles/08-prompt-governance/README.md) | Why "it's just text" breaks prod, Git PR Maker-Checker reviews, MLflow Prompt Registry (`@challenger`/`@production` aliases), DeepEval/Promptfoo CI gates, structural injection defense & 1-second alias rollback. | [Prompt Registry Blueprint](articles/08-prompt-governance/README.md#5-minimal-implementation-mlflow-prompt-registry--alias-rollback) | ✅ Published |
| **09** | [**Agent Runtime & Cost Governance: Sandboxing, Guardrails, MCP/A2A Controls, FinOps Budgets, Kill Switches, and Dry-Run Safety**](articles/09-agent-runtime-governance/README.md) | 10-pillar live agent governance: Firecracker/E2B/AGT sandboxing, LLM gateways, NeMo/Bedrock guardrails, IBM ContextForge MCP & A2A controls, **4-tier AI FinOps & loop circuit breakers**, HITL interrupts, memory hygiene & pre-commit dry runs. | [Runtime Governor Blueprint](articles/09-agent-runtime-governance/README.md#6-reference-implementation-a-governed-runtime-wrapper-in-python) | ✅ Published |

---

## 🏗️ How the 9 Governance Layers Connect (Enterprise Banking Reference Architecture)

Every article in this series builds on realistic enterprise banking scenarios (**NexaBank & NovaBank**), showing how nine open-source pillars interlock to govern autonomous AI systems from human login to versioned models & prompts to live runtime execution and database commit:

```mermaid
flowchart TD
    Human["01. Human User - Keycloak OIDC JWT (Roles, Groups, JML)"] --> Agent["02. AI Workload - SPIFFE and SPIRE Attestation (Short-Lived SVID + mTLS)"]
    Model["07. Model Governance - DeepEval + MLflow + LiteLLM (Exam, Shadow, Canary, Drift)"] -. "Serves governed @champion LLM" .-> Runtime
    Prompt["08. Prompt Governance - Git PR + MLflow Prompt Registry + CI Gates (@production alias)"] -. "Supplies verified system prompt" .-> Runtime
    Agent --> Runtime["09. Runtime and Cost Governance - Sandbox + Guardrails + ContextForge MCP + FinOps Caps + Dry-Run"]
    Runtime --> ReBAC["03. Fine-Grained Authorization - OpenFGA ReBAC (Dual Check + Maker-Checker SoD)"]
    ReBAC --> PEP["04. Policy Gate - Envoy PEP + OPA Rego PDP (Fail-Closed Thresholds and Risk Rules)"]
    Meta["06. Data Governance - OpenMetadata (Catalog, Quality Gates, Lineage, PII and Tier Tags)"] -. "Feeds PII and Tier 1 tags" .-> PEP
    PEP --> Vault["05. Secrets and Crypto - HashiCorp Vault (AppRole/JWT Auth, Dynamic DB Leases, Transit PII EaaS)"]
    Vault -. "Issues gateway LLM and MCP keys" .-> Model
    Vault --> DB["Governed Enterprise Databases and Banking APIs"]
    Meta -. "Catalogs, profiles, and tests" .-> DB
```

1. **[Part 1 — Human Identity (Keycloak)](articles/01-ai-and-identity-governance/README.md):** Proves *who the human user is* (`anita`, `rahul`), manages Joiner-Mover-Leaver (JML) lifecycles, and shows why natural-language system prompts fail without deterministic gates.
2. **[Part 2 — Agent Identity (SPIFFE & SPIRE)](articles/02-agent-identity-governance-spiffe-spire/README.md):** Proves *which containerized AI workload is calling* (`spiffe://.../agent/payment` vs. `fake-agent`) via kernel-level attestation and Mutual TLS—eliminating spoofable agent names.
3. **[Part 3 — Fine-Grained Authorization (OpenFGA)](articles/03-authorization-governance-openfga/README.md):** Replaces hardcoded allowlists with Relationship-Based Access Control (ReBAC), enforcing **dual human + agent checks** (stopping the Confused Deputy) and **Maker-Checker** Separation of Duties.
4. **[Part 4 — Policy Governance (OPA + Envoy Proxy)](articles/04-policy-governance-opa/README.md):** Intercepts every outgoing tool call at an unbypassable Envoy PEP (`ext_authz`) and evaluates Rego business rules, environment scopes, risk scores, and ₹50,000 approval thresholds in fail-closed mode.
5. **[Part 5 — Secrets Governance (HashiCorp Vault)](articles/05-secrets-governance-hashicorp-vault/README.md):** Eliminates `.env` API keys and static DB passwords across all agents—issuing 2-minute dynamic PostgreSQL roles, encrypting beneficiary accounts (`NXB-00099999`) via Transit EaaS, and rotating legacy tokens via Vault Agent.
6. **[Part 6 — Data Governance (OpenMetadata)](articles/06-data-governance-openmetadata/README.md):** Governs the underlying databases that AI agents and fraud models consume—automating schema cataloging, PII classification (fed directly into **Part 4's OPA policies**), data quality incident alerts, and end-to-end lineage.
7. **[Part 7 — Model Governance (MLflow + LiteLLM + DeepEval)](articles/07-model-governance-mlflow-litellm/README.md):** Governs foundation model upgrades—requiring independent Model Risk sign-off, cross-family offline exams, `@challenger` registration, zero-risk LiteLLM shadow mirroring, 15-second auto-rollback canaries, weekly drift probes, and PostgreSQL hash-chained audit logs.
8. **[Part 8 — Prompt Governance (MLflow Prompt Registry + CI)](articles/08-prompt-governance/README.md):** Governs system instructions as code—enforcing Maker-Checker Git PRs, CI schema/token/safety regression checks, immutable `prompts:/...` URIs, structural injection boundaries, and 1-second `@production` alias rollbacks.
9. **[Part 9 — Agent Runtime & Cost Governance](articles/09-agent-runtime-governance/README.md):** Wraps the live `Think → Act → Observe` loop in risk-matched sandboxes (`Firecracker`/`E2B`/`AGT`), multi-stage guardrails, **IBM ContextForge** MCP & A2A controls, **4-tier AI FinOps spend ceilings**, duplicate-call loop breakers, durable HITL checkpoints, dry-run validation, and instant kill switches.

---

## 🚀 Quick Navigation: Published Articles

### Article 01: The Missing Guardrail in AI & Identity Governance
👉 **[Read Article 01 Here](articles/01-ai-and-identity-governance/README.md)**
* **Natural language is not an authorization boundary:** Telling an AI *"DO NOT touch production"* in a system prompt is advice, not governance.
* **Human IAM with Keycloak:** Realms, Client Roles, JML Lifecycle, and Separation of Duties (SoD).
* **Deterministic Policy Gates:** Mechanically blocking destructive actions (`DROP`, `DELETE`) with Open Policy Agent before reaching production data.

### Article 02: Agent Identity Governance with SPIFFE & SPIRE
👉 **[Read Article 02 Here](articles/02-agent-identity-governance-spiffe-spire/README.md)**
* **Authentication vs. Authorization:** Why SPIFFE/SPIRE proves *which* agent is calling before any policy engine decides *what* it can do.
* **Two-Level Attestation & Short-Lived SVIDs:** Node Attestation + Kernel-Level Workload Attestation eliminating static API keys and self-declared names.
* **Workload vs. Logical Agent Identity:** Isolating multi-agent frameworks into dedicated workloads for granular zero-trust attribution.
* **Hands-On Lab:** Stopping a `fake-agent` impersonation attack against a LangGraph research workflow using Docker, SPIRE, and Mutual TLS (mTLS).

### Article 03: Authorization Governance with OpenFGA
👉 **[Read Article 03 Here](articles/03-authorization-governance-openfga/README.md)**
* **From RBAC to ReBAC:** Separating Authorization Models (rules) from Relationship Tuples (facts) to scope access by `user → group → case → document`.
* **Stopping the Confused Deputy:** Enforcing dual OpenFGA checks on **both** the Keycloak human identity and the SPIRE agent identity.
* **Maker-Checker SoD & Conditional Agent Limits:** Encoding `reviewer but not preparer` exclusions and runtime transaction ceilings (`within_limit`) in `.fga` rules.
* **Day-2 Operations:** Auditing with `list-users`/`list-objects`, catching orphaned JML access, emergency kill switches, immutable model rollbacks, and `fga model test`.

### Article 04: Policy Governance with OPA & Envoy Proxy
👉 **[Read Article 04 Here](articles/04-policy-governance-opa/README.md)**
* **Authorized ≠ Compliant:** Why passing identity and authorization checks still requires Policy-as-Code for approval limits, risk scoring, and environment rules.
* **PDP vs. PEP Architecture:** Decoupling policy evaluation (**OPA + Rego**) from network interception and enforcement (**Envoy Proxy `ext_authz`**) with a private zero-bypass backend network.
* **Fail-Closed Discipline:** Avoiding the Rego missing-field trap (`not input.field`) and configuring Envoy `failure_mode_allow: false` so OPA outages never become silent allows.
* **Hands-On Lab:** Stopping an unapproved ₹75,000 production transfer with structured `403` denial reasons and full OPA decision audit logs.

### Article 05: Secrets & Credentials Governance with HashiCorp Vault
👉 **[Read Article 05 Here](articles/05-secrets-governance-hashicorp-vault/README.md)**
* **Zero Hardcoded Secrets:** Moving LLM API keys, partner tokens, and DB passwords out of `.env` files into Vault's encrypted Cryptographic Barrier & Shamir Seal/Unseal model.
* **AppRole & Least-Privilege HCL:** Same Python code for Research & Payment agents, strictly separated by path-based ACLs—plus a metadata-only Auditor policy (`kv/metadata/*`).
* **Dynamic PostgreSQL Leases & Transit EaaS:** Short-lived auto-dropped DB users (`2m` TTL) and AES-256-GCM PII encryption where keys never leave Vault.
* **Day-2 Rotation & Revocation:** Zero-downtime secret rotation via **Vault Agent** sidecar and 3-tier incident revocation (Policy → Token → Secret ID).

### Article 06: Data Governance for AI with OpenMetadata
👉 **[Read Article 06 Here](articles/06-data-governance-openmetadata/README.md)**
* **Unified Catalog & 5 Ingestion Agents:** Connecting 90+ sources (PostgreSQL, Snowflake, MySQL) with automated Metadata, Usage, Lineage, Profiler, and Auto-Classification agents.
* **Glossaries, Tiers & OPA Policy Context:** Combining asset descriptions with approved Business Glossaries and feeding `Tier 1–5` / `PII` tags into OPA access policies.
* **Data Quality, Profiling & Lineage:** Detecting missing emails and negative transactions automatically, opening assignable Incidents, and tracing `stg_* → risk_score → fraud_training_features`.
* **Domains, Data Products & Collaboration:** Curating Consumer-Aligned Data Products, pairing UI policies with true database security, and scheduling recurring governance workflows.

### Article 07: Model Governance with MLflow, LiteLLM & DeepEval
👉 **[Read Article 07 Here](articles/07-model-governance-mlflow-litellm/README.md)**
* **Never Hot-Swap Production LLMs:** Governing the complete unit (`Model + System Prompt + Params + Route`) with independent Model Risk sign-off and SHA-256 proposal/card fingerprints.
* **Cross-Family Offline Exams & Slices:** Scoring quality and safety with DeepEval & Ragas using an independent judge (`qwen3.8-27b`) and per-intent slices—catching why safety-tuned *Sentinel* (`0.97` safety) still fails on over-refusal (`0.64` helpfulness).
* **Shadow Mirroring & 15s Auto-Rollback Canaries:** Zero-latency background mirroring via LiteLLM, human review of critical judge flags, gradual `5% → 25% → 50% → 100%` rollouts, and 15-second automated rollback watchdogs.
* **Retire Warm, Drift Checks & Immutable Audits:** Keeping `@retired` champions warm for 1-click rollback, weekly golden-set drift probes, and PostgreSQL trigger-enforced SHA-256 hash chains.

### Article 08: Prompt Governance for Enterprise AI
👉 **[Read Article 08 Here](articles/08-prompt-governance/README.md)**
* **Prompt-as-Code & Registries:** Moving multiline prompt strings out of Python code into Git-reviewed templates and immutable **MLflow Prompt Registry** URIs (`prompts:/nova-assist-system/2`).
* **Automated CI Gates & Co-Versioning:** Blocking merges on JSON schema, safety, accuracy, or token-count regressions (`DeepEval` / `Promptfoo`) and re-verifying prompts whenever models change.
* **1-Second Alias Rollbacks & Injection Defense:** Promoting/reverting via mutable `@production` aliases with zero container restarts, while isolating `system` instructions from untrusted RAG/user data.

### Article 09: Agent Runtime & Cost Governance
👉 **[Read Article 09 Here](articles/09-agent-runtime-governance/README.md)**
* **Blast-Radius Sandboxing & Guardrails:** Tiered runtime isolation (`AGT` `< 1ms` middleware → `Docker + gVisor` → `Firecracker / E2B / Daytona` microVMs) paired with LLM Gateways (`LiteLLM`, `Bifrost`, `Portkey`, `TensorZero`) and 3-stage input/tool/output guardrails (`NeMo`, `Guardrails AI`, `Bedrock`).
* **MCP & A2A Protocol Governance:** Filtering external tool visibility and brokering OAuth via **IBM ContextForge (`mcp-context-forge`)**, plus SPIFFE mTLS and `max_hops` limits on cross-framework **A2A** delegation.
* **AI Agent FinOps & Cost Circuit Breakers:** Defeating `O(N^2)` context bloat and Denial-of-Wallet attacks with **4-tier spend budgets** (`per-call`, `per-run $`, `per-tenant`, `per-agent`), 20B→120B model cascading, prefix/semantic caching, and 3× duplicate-call loop breakers.
* **Kill Switches, HITL, Memory & Dry Runs:** Sub-second Redis/Vault/Gateway kill switches, durable `interrupt()` HITL checkpoints, tenant-scoped `Redis`/`Qdrant` memory hygiene, and pre-commit `dry_run=True` validation.

---

## 🛠️ Companion Hands-On Labs & Reference Blueprints

Every article is paired with a reproducible Docker Compose laboratory or reference implementation so you can test attacks, policy denials, dynamic leases, lineage graphs, canary rollouts, prompt alias rollbacks, and runtime budget circuit breakers locally:

| Part | Lab Stack | Location |
| :-: | :--- | :--- |
| **01** | Keycloak 24 + OPA + PostgreSQL + FastAPI AI Assistant | Local: [`articles/01-ai-and-identity-governance/code/`](articles/01-ai-and-identity-governance/code/) |
| **02** | SPIRE Server/Agent + LangGraph + Envoy/Python mTLS + `fake-agent` | [SPIFEE-SPIRE-Agent-Identity-Governance](https://github.com/data-guru0/SPIFEE-SPIRE-Agent-Identity-Governance.git) |
| **03** | OpenFGA + NexaBank Fraud Ops Copilot + `fga model test` | [OpenFGA-Auhtorization-Governance](https://github.com/data-guru0/OpenFGA-Auhtorization-Governance.git) |
| **04** | Envoy Proxy (`ext_authz`) + OPA (`tools.rego`) + Groq AI Assistant | [OPA-and-Envoy-Proxy-Policy-Governance](https://github.com/data-guru0/OPA-and-Envoy-Proxy-Policy-Governance.git) |
| **05** | HashiCorp Vault (KV v2, Dynamic Postgres, Transit, Vault Agent) + LangGraph | [Hashicorp-Vault---Secrets-Credentials-Governance](https://github.com/data-guru0/Hashicorp-Vault---Secrets-Credentials-Governance.git) |
| **06** | OpenMetadata 2.0.5 + Airflow + Elasticsearch + 3 Seeded NexaBank Postgres DBs | [OpenMetadata-for-Data-Governance](https://github.com/data-guru0/OpenMetadata-for-Data-Governance) |
| **07** | LiteLLM Gateway + MLflow 3.18 + DeepEval + Governance Console + Postgres 17 | [Model-Governance-Crash-Course](https://github.com/data-guru0/Model-Governance-Crash-Course) |
| **08** | MLflow 3+ Prompt Registry (`@challenger` / `@production` alias rollback) | [`articles/08-prompt-governance/README.md`](articles/08-prompt-governance/README.md#5-minimal-implementation-mlflow-prompt-registry--alias-rollback) |
| **09** | Python `AgentRunGovernor` (FinOps Cap + Loop Breaker + Kill Switch + Dry-Run + HITL) | [`articles/09-agent-runtime-governance/README.md`](articles/09-agent-runtime-governance/README.md#6-reference-implementation-a-governed-runtime-wrapper-in-python) |

To spin up the **Part 1** laboratory directly from this repository:

```bash
cd articles/01-ai-and-identity-governance/code
docker compose up -d
```

---

## 📂 Repository Organization

```text
├── .gitignore                                 <-- Ignores *.excalidraw, local notes, logs, system files
├── LICENSE                                    <-- MIT License
├── README.md                                  <-- Master series index & 9-layer architecture overview
└── articles/
    ├── 01-ai-and-identity-governance/
    │   ├── README.md                          <-- Part 1: AI Governance, Keycloak IAM & OPA
    │   ├── images/                            <-- Editorial cover + 4 architectural diagrams
    │   └── code/                              <-- Runnable Keycloak + OPA + FastAPI lab
    ├── 02-agent-identity-governance-spiffe-spire/
    │   ├── README.md                          <-- Part 2: SPIFFE/SPIRE & mTLS for AI Agents
    │   └── images/                            <-- Editorial cover + 6 SPIFFE/SPIRE & mTLS diagrams
    ├── 03-authorization-governance-openfga/
    │   ├── README.md                          <-- Part 3: Fine-grained ReBAC with OpenFGA
    │   └── images/                            <-- Editorial cover + 5 OpenFGA & JML diagrams
    ├── 04-policy-governance-opa/
    │   ├── README.md                          <-- Part 4: Policy-as-Code with OPA & Envoy
    │   └── images/                            <-- Editorial cover + 4 OPA/Envoy PDP-PEP diagrams
    ├── 05-secrets-governance-hashicorp-vault/
    │   ├── README.md                          <-- Part 5: Secrets Governance with HashiCorp Vault
    │   └── images/                            <-- Editorial cover + 4 Vault & Transit diagrams
    ├── 06-data-governance-openmetadata/
    │   ├── README.md                          <-- Part 6: Data Governance with OpenMetadata
    │   └── images/                            <-- 1:1 Hand-drawn whiteboard cover & 3 cheat sheets
    ├── 07-model-governance-mlflow-litellm/
    │   ├── README.md                          <-- Part 7: Model Governance with MLflow & LiteLLM
    │   └── images/                            <-- 1:1 Hand-drawn whiteboard cover & 3 cheat sheets
    ├── 08-prompt-governance/
    │   ├── README.md                          <-- Part 8: Concise Prompt Governance & MLflow Registry
    │   └── images/                            <-- 1:1 Hand-drawn whiteboard cover & lifecycle sheet
    └── 09-agent-runtime-governance/
        ├── README.md                          <-- Part 9: Agent Runtime & Cost Governance
        └── images/                            <-- 1:1 Hand-drawn whiteboard cover & 3 cheat sheets
```

---

## 👤 Author

**Lokesh Repaka**  
*AI Engineering, Enterprise Architecture & AI Governance*  
* [GitHub Profile](https://github.com/lokesh-repaka)

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
