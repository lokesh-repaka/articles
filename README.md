# 🛡️ Enterprise AI Governance & Security Architecture Series

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Articles](https://img.shields.io/badge/Articles-Published-success.svg)](articles/)
[![Keycloak](https://img.shields.io/badge/IAM-Keycloak_24+-red.svg)](https://www.keycloak.org/)
[![SPIFFE/SPIRE](https://img.shields.io/badge/Zero--Trust-SPIFFE%2FSPIRE-blueviolet.svg)](https://spiffe.io/)
[![OpenFGA](https://img.shields.io/badge/ReBAC-OpenFGA-purple.svg)](https://openfga.dev/)
[![Policy-as-Code](https://img.shields.io/badge/Policy--Engine-Open_Policy_Agent-green.svg)](https://www.openpolicyagent.org/)
[![HashiCorp Vault](https://img.shields.io/badge/Secrets-HashiCorp_Vault-black.svg)](https://www.vaultproject.io/)
[![OpenMetadata](https://img.shields.io/badge/Data_Governance-OpenMetadata-orange.svg)](https://open-metadata.org/)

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

---

## 🛠️ Companion Hands-On Labs

Each article in this repository includes fully reproducible, production-style companion code under its respective `code/` directory.

To run the Article 01 laboratory (Keycloak + PostgreSQL + OPA + FastAPI AI Backend):

```bash
cd articles/01-ai-and-identity-governance/code
docker-compose up -d
```

---

## 📂 Repository Organization

```text
├── .gitignore                                 <-- Ignores *.excalidraw, logs, system files
├── README.md                                  <-- Master series index & roadmap
└── articles/
    ├── 01-ai-and-identity-governance/
    │   ├── README.md                          <-- Article 01: AI Governance, Keycloak IAM & OPA
    │   ├── images/                            <-- Architectural diagrams
    │   └── code/                              <-- Runnable Keycloak + OPA + FastAPI lab
    ├── 02-agent-identity-governance-spiffe-spire/
    │   ├── README.md                          <-- Article 02: SPIFFE/SPIRE & mTLS for AI Agents
    │   └── images/                            <-- 6 custom SPIFFE/SPIRE & mTLS diagrams
    ├── 03-authorization-governance-openfga/
    │   ├── README.md                          <-- Article 03: Fine-grained ReBAC with OpenFGA
    │   └── images/                            <-- Editorial cover + 5 OpenFGA & JML diagrams
    ├── 04-policy-governance-opa/
    │   ├── README.md                          <-- Article 04: Policy-as-Code with OPA & Envoy
    │   └── images/                            <-- Editorial cover + 4 OPA/Envoy PDP-PEP diagrams
    ├── 05-secrets-governance-hashicorp-vault/
    │   ├── README.md                          <-- Article 05: Secrets Governance with HashiCorp Vault
    │   └── images/                            <-- Editorial cover + 4 Vault & Transit diagrams
    └── 06-data-governance-openmetadata/
        ├── README.md                          <-- Article 06: Data Governance with OpenMetadata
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
