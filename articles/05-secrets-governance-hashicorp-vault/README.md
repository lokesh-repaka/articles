# Secrets & Credentials Governance with HashiCorp Vault: Zero Hardcoded Secrets, Dynamic DB Leases, and Transit Encryption for AI Agents

*Part 5 of the Enterprise AI Governance Series: eliminating `.env` leaks and static shared passwords in autonomous AI systems—mastering Vault's Cryptographic Barrier, Shamir Seal/Unseal, AppRole machine auth, least-privilege HCL policies, dynamic PostgreSQL credentials, Transit Encryption-as-a-Service, and zero-code Vault Agent rotation.*

![Secrets & Credentials Governance with HashiCorp Vault](images/cover_secrets_governance_hashicorp_vault.jpg)

> **📚 Enterprise AI Governance Series (Part 5 of 9):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · **05. Secrets Governance (Vault)** *(You are here)* · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · [09. Runtime & Cost Governance](../09-agent-runtime-governance/README.md)
>
> **Series Context:** Across Parts [**01**](../01-ai-and-identity-governance/README.md)–[**04**](../04-policy-governance-opa/README.md), we built human IAM (**Keycloak**), agent workload identity (**SPIFFE/SPIRE**), fine-grained authorization (**OpenFGA**), and zero-bypass policy enforcement (**OPA + Envoy**). Yet in those earlier labs, containers still relied on static database passwords or `.env` `GROQ_API_KEY` files to bootstrap. Here in **Part 5**, we eliminate static `.env` secrets altogether—governing LLM keys, short-lived PostgreSQL leases, and PII encryption using **HashiCorp Vault**.

---

## Table of Contents
1. [Why Hardcoded Secrets Fail in AI Systems](#1-why-hardcoded-secrets-fail-in-ai-systems)
2. [HashiCorp Vault Architecture & The Shamir Seal/Unseal Model](#2-hashicorp-vault-architecture--the-shamir-sealunseal-model)
   - [Core Components](#core-components)
   - [Sealing, Unsealing & Shamir's Secret Sharing](#sealing-unsealing--shamirs-secret-sharing)
3. [Machine Authentication (AppRole) & Least-Privilege HCL Policies](#3-machine-authentication-approle--least-privilege-hcl-policies)
   - [Tokens vs. Secrets](#tokens-vs-secrets)
   - [Path-Based ACL Policies & Default Deny](#path-based-acl-policies--default-deny)
4. [Static KV vs. Dynamic Database Credentials & Transit Encryption](#4-static-kv-vs-dynamic-database-credentials--transit-encryption)
   - [Dynamic PostgreSQL Credentials (Leases & TTLs)](#dynamic-postgresql-credentials-leases--ttls)
   - [Cryptographic Barrier vs. Transit Secret Engine](#cryptographic-barrier-vs-transit-secret-engine)
5. [Hands-On Lab: Governing NexaBank's AI Agents with HashiCorp Vault](#5-hands-on-lab-governing-nexabanks-ai-agents-with-hashicorp-vault)
   - [Setup, Initialization & Unsealing](#setup-initialization--unsealing)
   - [Storing Static Secrets in KV v2 & Writing HCL Policies](#storing-static-secrets-in-kv-v2--writing-hcl-policies)
   - [Authenticating Agents via AppRole & Proving Least Privilege](#authenticating-agents-via-approle--proving-least-privilege)
   - [Issuing Dynamic PostgreSQL Credentials & Encrypting PII with Transit](#issuing-dynamic-postgresql-credentials--encrypting-pii-with-transit)
6. [Day-2 Operations: Zero-Code Rotation (Vault Agent) & Incident Revocation](#6-day-2-operations-zero-code-rotation-vault-agent--incident-revocation)
   - [Vault Agent Sidecar Rotation](#vault-agent-sidecar-rotation)
   - [Three Levels of Revocation: Policy vs. Token vs. Secret ID](#three-levels-of-revocation-policy-vs-token-vs-secret-id)
7. [Production Secrets Governance Checklist](#7-production-secrets-governance-checklist)
8. [What's Next: Data Governance with OpenMetadata](#8-whats-next-data-governance-with-openmetadata)
9. [Conclusion](#9-conclusion)

---

## 1. Why Hardcoded Secrets Fail in AI Systems

Every production AI application depends on sensitive credentials—**LLM API keys** (Groq, OpenAI, Gemini), **database usernames and passwords**, **external partner API tokens**, and **internal service tokens**.

During early prototyping, teams almost always store these values in `.env` files or environment variables. In enterprise AI systems, that convenience creates four critical failure modes:

1. **Accidental Exposure:** A single `git push` of a `.env` file to a repository leaks every credential at once. Deleting the file in a later commit does not help—the secret remains in Git history until manually rotated and revoked.
2. **Over-Privileged Shared Access:** When multiple AI agents share one `.env` file or database login, a Research Agent inherits the exact same payment credentials as a Payment Agent—and database audit logs only ever show one shared username.
3. **Painful Rotation & Revocation:** Hardcoded secrets have no automatic expiration (TTL). Rotating a leaked password requires editing configs and redeploying every dependent service, which means rotations rarely happen in practice.
4. **LLM Unpredictability & Prompt Injection:** Autonomous agents process untrusted user input and external documents. If a prompt injection manipulates an agent's tool calls, any broad secret sitting inside the agent's environment is immediately at risk.

**Secrets & Credentials Governance** solves this by moving credentials out of code and into a dedicated, policy-enforced secrets engine—most notably **HashiCorp Vault** (with emerging alternatives like Infisical in the ecosystem)—delivering four core pillars: **encrypted central storage**, **least-privilege access control**, **automatic expiration/rotation/revocation**, and **full audit logging**.

---

## 2. HashiCorp Vault Architecture & The Shamir Seal/Unseal Model

HashiCorp Vault acts as a zero-trust broker between your workloads (Web UI, backend apps, AI agents, Kubernetes pods) and every sensitive credential they require.

![HashiCorp Vault Architecture & Shamir Seal/Unseal Model](images/vault_core_architecture.jpg)

### Core Components

| Component | Responsibility |
| :--- | :--- |
| **Clients** | Humans (UI/CLI), backend apps, or AI agents communicating with Vault over its HTTPS API. |
| **Auth Methods** | Verify client identity before issuing access: **AppRole** (machines/AI agents), **Kubernetes** (Pods), **OIDC/JWT** (humans via IdP). |
| **Tokens** | Short-lived session passes issued after authentication, carrying attached policies and TTL limits. |
| **ACL Policies (HCL)** | Path-based rules written in HashiCorp Configuration Language enforcing **Default Deny**. |
| **Secrets Engines** | Pluggable modules mounted at paths: **KV** (`kv/`), **Database** (`database/`), **Transit** (`transit/`), plus cloud engines (**AWS, GCP, Azure**). |
| **Expiration Manager** | Tracks **Leases** and **TTLs**, automatically revoking dynamic credentials when time expires. |
| **Cryptographic Barrier** | Encrypts all Vault data automatically before it touches the persistent **Storage Backend**. |

### Sealing, Unsealing & Shamir's Secret Sharing

When Vault starts (or is locked during an emergency), it begins in a **Sealed** state: it knows where its encrypted storage lives, but cannot decrypt a single byte.

To prevent any single administrator from holding the keys to the kingdom, Vault uses **Shamir's Secret Sharing** to split its master unseal key into `N` shares with a threshold `T` (for example, `5` total shares with a threshold of `3`, or `3` shares with a threshold of `2` in our local lab). Any `T` operators must submit their shares to reconstruct the encryption key in memory and **Unseal** Vault.

> **Critical Distinction — Unseal Keys vs. Root Token:** **Unseal keys** unlock the Cryptographic Barrier so Vault can operate. The **Root Token** authorizes super-admin configuration *after* unsealing. Never hand a Root Token to an application or AI agent; revoke or lock it away once initial bootstrap is complete.

---

## 3. Machine Authentication (AppRole) & Least-Privilege HCL Policies

Storing a secret inside Vault does not grant any AI agent permission to read it. Vault strictly separates **who you are** (Authentication) from **what paths you may touch** (Authorization).

![Machine Auth (AppRole) & Least-Privilege HCL Policies](images/vault_approle_and_hcl_policies.jpg)

### Tokens vs. Secrets

* A **Token** (`hvs.CAES...`) is a temporary **entry pass** issued after authentication (with a short **TTL** like 15 minutes and a **max TTL** of 1 hour).
* A **Secret** is the protected payload the client actually wants (such as a Groq API key or temporary PostgreSQL password).

For autonomous AI agents running outside Kubernetes, **AppRole** is the standard machine authentication method. Each agent receives a **`role_id`** (identifying the role, like a username) and a time-limited **`secret_id`** (e.g., 24-hour TTL, like a password) delivered by a trusted orchestrator. The agent exchanges those for a short-lived Vault token bound strictly to its role's policies.

> **Bridging Part 2 (SPIFFE/SPIRE) to Vault:** When your AI agents already carry cryptographic workload identities issued by **SPIRE** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) or Kubernetes Service Accounts, you can enable Vault's **JWT/OIDC or Kubernetes Auth Method** so each agent authenticates directly with its short-lived **SPIFFE JWT-SVID** (`spiffe://nexabank.internal/agent/payment`)—removing even the bootstrap `secret_id` delivery step!

### Path-Based ACL Policies & Default Deny

Vault is **deny-by-default**: any path not explicitly granted in HCL returns `permission denied`. Notice how cleanly Vault separates duties across three distinct identities in NexaBank:

* **`research-agent`:** Can read `kv/data/ai/groq`, `kv/data/research/*`, and request `database/creds/research-readonly`. **Denied** all payment secrets.
* **`payment-agent`:** Can read `kv/data/ai/groq`, `kv/data/payments/*`, request `database/creds/payments-writer`, and call `transit/encrypt/nexabank-pii`. **Denied** research secrets and **denied** decryption!
* **`auditor` (Human):** Granted `["list", "read"]` on **`kv/metadata/*`** only. In KV v2, `kv/metadata/...` holds secret names and version history while `kv/data/...` holds actual secret values—giving auditors complete oversight **without ever exposing a single API key**.

---

## 4. Static KV vs. Dynamic Database Credentials & Transit Encryption

Vault does far more than store static key-value pairs—its **Database** and **Transit** engines eliminate two of the hardest security problems in enterprise AI.

![Dynamic Database Credentials & Transit Encryption-as-a-Service](images/static_vs_dynamic_db_and_transit.jpg)

### Dynamic PostgreSQL Credentials (Leases & TTLs)

Instead of giving every AI agent a permanent shared database password, the **Database Secrets Engine** generates **just-in-time PostgreSQL users** on demand:

1. Vault connects to PostgreSQL with its own `vault_admin` account—and immediately **rotates `vault_admin`'s password** so no human operator even knows it.
2. When `research-agent` requests `database/creds/research-readonly`, Vault executes a SQL **Creation Statement** creating a brand-new user (`v-approle-research-...`) assigned strictly to the `research_readonly` Postgres group (no PII, no writes, no `DELETE`/`TRUNCATE`) with a **2-minute TTL** (10-minute max TTL).
3. When the lease expires—or when an admin clicks **Revoke lease**—Vault's Expiration Manager automatically runs `DROP ROLE IF EXISTS "{{name}}";`, permanently deleting that user from PostgreSQL.

If a credential leaks, it dies automatically within minutes—and every database query is uniquely attributable to the exact agent and lease that ran it.

### Cryptographic Barrier vs. Transit Secret Engine

Teams frequently confuse Vault's two encryption layers:

* **Cryptographic Barrier:** Automatically encrypts secrets stored **inside** Vault (like your Groq API key in `kv/`). It does *not* touch data stored in your external PostgreSQL database.
* **Transit Secrets Engine (Encryption as a Service):** Encrypts and decrypts **external application data** (such as customer beneficiary account numbers stored in PostgreSQL) without storing the data in Vault. Once Anita Rao's transfer to beneficiary account `NXB-00099999` clears Envoy + OPA ([Part 4](../04-policy-governance-opa/README.md)), the Payment Agent sends plaintext `NXB-00099999` to `transit/encrypt/nexabank-pii` and writes only versioned ciphertext (`vault:v1:...`) to the ledger. **The AES-256-GCM encryption key never leaves Vault**, and because the Payment Agent only has `encrypt` permission (never `decrypt`), even a compromised Payment Agent cannot decrypt historical ledger PII!

---

## 5. Hands-On Lab: Governing NexaBank's AI Agents with HashiCorp Vault

Follow along with the complete open-source LangGraph + Groq + HashiCorp Vault lab:

👉 **Reference Repository:** [data-guru0/Hashicorp-Vault---Secrets-Credentials-Governance](https://github.com/data-guru0/Hashicorp-Vault---Secrets-Credentials-Governance.git)

What makes this lab especially illuminating is that **`research-agent` and `payment-agent` run the exact same Python image and codebase**—and **no container reads `.env` for `GROQ_API_KEY`**. Every secret comes exclusively from Vault, proving that **Vault identity and HCL policy—not prompts or code—are the true security boundary**.

### Setup, Initialization & Unsealing

```bash
git clone https://github.com/data-guru0/Hashicorp-Vault---Secrets-Credentials-Governance.git
cd Hashicorp-Vault---Secrets-Credentials-Governance
cp .env.example .env
# Set GROQ_API_KEY and GROQ_MODEL=openai/gpt-oss-120b in .env

docker compose up -d --build
```

1. Open the Vault Web UI at `http://localhost:8200` (and the NexaBank AI App at `http://localhost:8088`).
2. **Initialize Vault:** Enter **Key shares = `3`**, **Key threshold = `2`**, download the generated keys + Initial Root Token, submit **Key 1** and **Key 2** to **Unseal**, and sign in with the Root Token. *(In production, automate initialization/unsealing via Cloud KMS/HSM auto-unseal and manage secrets via IaC/Terraform rather than manual UI entry.)*

---

### Storing Static Secrets in KV v2 & Writing HCL Policies

1. Enable a **KV** Secrets Engine at path `kv` and store three secrets:
   * `ai/groq` → `api_key=<your Groq key>`
   * `research/market-data` → `api_key=mkt_demo_9f2c41d7a6e3b815`
   * `payments/core-banking` → `service_token=cbs_svc_2024_5b7e2a90c4d1`
2. Create three least-privilege ACL policies under **Policies → Create ACL policy**:

```hcl
# Policy 1: research-agent
path "kv/data/ai/groq"                  { capabilities = ["read"] }
path "kv/data/research/*"               { capabilities = ["read"] }
path "database/creds/research-readonly" { capabilities = ["read"] }
```

```hcl
# Policy 2: payment-agent
path "kv/data/ai/groq"                  { capabilities = ["read"] }
path "kv/data/payments/*"               { capabilities = ["read"] }
path "database/creds/payments-writer"   { capabilities = ["read"] }
path "transit/encrypt/nexabank-pii"     { capabilities = ["update"] }
```

```hcl
# Policy 3: auditor (human oversight — metadata & history only, zero secret values!)
path "kv/metadata/*"                    { capabilities = ["list", "read"] }
```

---

### Authenticating Agents via AppRole & Proving Least Privilege

Enable **AppRole** under **Access → Authentication Methods**, then open Vault's built-in **`>_` Web Console** to create the machine roles with tight lifetimes (**15m token TTL**, **1h max TTL**, **24h Secret ID TTL**):

```bash
write auth/approle/role/research-agent token_policies=research-agent token_ttl=15m token_max_ttl=1h secret_id_ttl=24h
write auth/approle/role/payment-agent  token_policies=payment-agent  token_ttl=15m token_max_ttl=1h secret_id_ttl=24h

# Generate Role ID + Secret ID for each agent
read  auth/approle/role/research-agent/role-id
write -f auth/approle/role/research-agent/secret-id

read  auth/approle/role/payment-agent/role-id
write -f auth/approle/role/payment-agent/secret-id
```

Deliver each pair on the app's **Agent Identities** tab and test in the **Assistant** tab:
* **Research Agent** asks *"What are today's INR exchange rates?"* → **ALLOWED** (`kv/ai/groq` + `kv/research/market-data`).
* **Research Agent** asks *"Get a quote for transferring 15000 INR from C-1001"* → **DENIED** (`Vault DENIED: kv/payments/core-banking · permission denied`), even though the LLM proposed the payment tool!

---

### Issuing Dynamic PostgreSQL Credentials & Encrypting PII with Transit

1. **Database Engine:** Enable **Databases** at `database`, create PostgreSQL connection `nexabank-postgres` (`postgresql://{{username}}:{{password}}@postgres:5432/nexabank?sslmode=disable`), and click **Rotate and enable** so only Vault knows `vault_admin`'s password.
2. Create dynamic roles `research-readonly` (TTL `2m`, max `10m`) and `payments-writer` (TTL `5m`, max `30m`):

```sql
-- Creation statement (research-readonly)
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' IN ROLE research_readonly;

-- Creation statement (payments-writer)
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' IN ROLE payments_writer;

-- Revocation statement (both roles)
DROP ROLE IF EXISTS "{{name}}";
```

3. **Transit Engine:** Enable **Transit** at `transit` and create an `aes256-gcm96` key named `nexabank-pii`. Any plaintext account number encrypted through `transit/encrypt/nexabank-pii` returns `vault:v1:...` ciphertext while keeping the key locked inside Vault.

---

## 6. Day-2 Operations: Zero-Code Rotation (Vault Agent) & Incident Revocation

In production, secrets governance succeeds or fails on Day 2: *can you rotate a leaked token without restarting services, and can you cut off a compromised agent in seconds?*

![Day-2 Operations: Zero-Code Rotation (Vault Agent) & Revocation](images/vault_agent_rotation_and_revocation.jpg)

### Vault Agent Sidecar Rotation

Real enterprises always have legacy services—like `core-banking` in this lab—that contain **zero Vault SDK code**. **Vault Agent** solves this by running as a sidecar next to the service (`vault/agent.hcl`):
* It automatically authenticates via `auto_auth` (AppRole), renews its token, watches `kv/data/payments/core-banking`, and renders the latest secret to `/rendered/service-token.json`.
* When you save **KV version 2** (`cbs_svc_2026_q4_8c1f3e77a9`) in Vault, within ~10 seconds Vault Agent rewrites the file and `payment-agent` fetches version 2—**completing a zero-downtime secret rotation with zero code changes and zero restarts**.

### Three Levels of Revocation: Policy vs. Token vs. Secret ID

When responding to a security incident, choose the exact blast radius you need:

| Level | Vault Action | Effect | When to Use |
| :-: | :--- | :--- | :--- |
| **1. Policy Narrowing** | Edit HCL policy to remove a path | Immediately blocks that path for every token holding the policy. | Over-scoped agent permissions discovered during audit. |
| **2. Token Revocation** | `write auth/token/revoke-accessor accessor=<id>` | Kills the **current session token** immediately; healthy agent self-heals by re-logging in via AppRole. | A single short-lived token was leaked in logs or memory. |
| **3. Secret ID Destruction** | `write auth/approle/role/<role>/secret-id-accessor/destroy ...` + revoke token | **Permanently cuts off the agent** (`AppRole login FAILED`) until an orchestrator issues a brand-new `secret_id`. | Container compromised, prompt-injection breach, or retiring an agent. |

---

## 7. Production Secrets Governance Checklist

| Checkpoint | Classroom Lab Setting | Production Requirement |
| :--- | :--- | :--- |
| **1. TLS Everywhere** | `tls_disable = true` | Enforce end-to-end TLS (`tls_cert_file` / `tls_key_file`) on all Vault listeners and Agent connections. |
| **2. Memory Protection** | `disable_mlock = true` | Keep `mlock` enabled (`IPC_LOCK` capability) so decrypted keys never swap to disk. |
| **3. High Availability** | `storage "file"` (single node) | Use **Integrated Storage (Raft)** across 3–5 nodes for HA and automated snapshots. |
| **4. Auto-Unseal** | Manual Shamir unseal (3/2) | Configure Cloud KMS / HSM **auto-unseal** (`awskms`, `gcpckms`, `azurekeyvault`) with recovery key shares. |
| **5. One-Time Secret IDs** | `remove_secret_id_file_after_reading = false` | Set `true` (or prefer native **Kubernetes / SPIFFE JWT Auth**) so bootstrap credentials are consumed once. |
| **6. Root Token Hygiene** | Root token used in UI | Revoke the initial Root Token after bootstrap; use scoped admin policies + break-glass procedures. |
| **7. Dynamic First** | Dynamic Postgres + Static KV | Prefer dynamic leased credentials (DB, AWS, GCP, Azure) wherever supported; keep TTLs short. |
| **8. Audit Devices** | Activity panel in app | Enable Vault's native **Audit Devices** streaming every request/response (HMAC-hashed) to your SIEM. |

---

## 8. What's Next: Data Governance with OpenMetadata

We now control **who the human is (Keycloak)**, **which AI agent is calling (SPIFFE/SPIRE)**, **what resources they may access (OpenFGA)**, **which business rules govern their actions (OPA + Envoy)**, and **how their credentials are issued and encrypted (HashiCorp Vault)**.

Yet AI agents are only as trustworthy as the **data** they read, summarize, and act upon. Where did a table come from? Which columns contain PII? Who owns a dataset, and is its quality verified before an AI pipeline consumes it?

In **Article 06**, we explore unified data cataloging, automated PII classification, end-to-end data lineage, data quality testing, and ownership governance for enterprise AI pipelines:

👉 [**Article 06: Data Governance for AI with OpenMetadata — Cataloging, PII Classification, Data Quality, Lineage, and Data Products**](../06-data-governance-openmetadata/README.md)

---

## 9. Conclusion

Hardcoded `.env` files and shared database passwords turn every prompt injection or accidental commit into an organization-wide breach. By introducing **HashiCorp Vault** into your AI governance stack:

* **Static secrets** move out of code into an encrypted, versioned **KV v2** store behind strict **default-deny HCL policies**.
* **Dynamic database credentials** give each AI agent a unique, least-privilege PostgreSQL user that self-destructs automatically when its TTL expires.
* **Transit Encryption-as-a-Service** protects external customer PII while ensuring encryption keys never leave Vault.
* **Vault Agent** and **tiered revocation** make secret rotation effortless and incident containment instantaneous.

---

[**← Previous: Part 4 — Policy Governance (OPA + Envoy)**](../04-policy-governance-opa/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 6 — Data Governance (OpenMetadata) →**](../06-data-governance-openmetadata/README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, HashiCorp Vault, LangGraph multi-agent systems, and NexaBank reference implementations.*
