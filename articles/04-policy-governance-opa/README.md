# Policy Governance with Open Policy Agent (OPA) & Envoy Proxy: Enforcing Deterministic Business Rules for AI Agents

*Part 4 of the Enterprise AI Governance Series: decoupling policy decisions (OPA) from traffic enforcement (Envoy), encoding risk and approval thresholds in Rego, avoiding the missing-field trap, and stopping an unapproved ₹75,000 AI transfer before it ever reaches the bank API.*

![Policy Governance with OPA & Envoy Proxy](images/cover_policy_governance_opa_envoy.jpg)

> **📚 Enterprise AI Governance Series (Part 4 of 9):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · **04. Policy Governance (OPA + Envoy)** *(You are here)* · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · [09. Runtime & Cost Governance](../09-agent-runtime-governance/README.md)
>
> **Series Context:** In [**Part 1**](../01-ai-and-identity-governance/README.md), we established **Human Identity Governance** with Keycloak. In [**Part 2**](../02-agent-identity-governance-spiffe-spire/README.md), we established cryptographic **Agent Workload Identity** with SPIFFE & SPIRE. In [**Part 3**](../03-authorization-governance-openfga/README.md), we implemented fine-grained **Authorization Governance** with OpenFGA. Now in **Part 4**, we upgrade Part 1's in-app policy check into a zero-bypass **Envoy Proxy + OPA** architecture—enforcing organizational, financial, risk, and operational rules on *how* AI agents behave at runtime.

---

## Table of Contents
1. [Authorization Governance vs. Policy Governance](#1-authorization-governance-vs-policy-governance)
2. [Policy-as-Code, Open Policy Agent (OPA), and Rego](#2-policy-as-code-open-policy-agent-opa-and-rego)
3. [PDP vs. PEP: Decoupling Decisions (OPA) from Enforcement (Envoy)](#3-pdp-vs-pep-decoupling-decisions-opa-from-enforcement-envoy)
   - [Envoy's Dual-Listener & Zero-Bypass Network Design](#envoys-dual-listener--zero-bypass-network-design)
   - [Fail-Closed vs. Fail-Open: Planning for OPA Outages](#fail-closed-vs-fail-open-planning-for-opa-outages)
4. [Modular Policy-as-Code: Adapters, Business Rules & Data](#4-modular-policy-as-code-adapters-business-rules--data)
   - [The Rego Missing-Field Trap](#the-rego-missing-field-trap)
5. [Hands-On Lab: Governing NexaBank's AI Assistant with OPA & Envoy](#5-hands-on-lab-governing-nexabanks-ai-assistant-with-opa--envoy)
   - [Setup & Architecture](#setup--architecture)
   - [Externalized Reference Data (`policies/org/data.json`)](#externalized-reference-data-policiesorgdatajson)
   - [The Envoy Adapter (`policies/envoy_authz.rego`)](#the-envoy-adapter-policiesenvoy_authzrego)
   - [Complete Business Policy (`policies/tools.rego`)](#complete-business-policy-policiestoolsrego)
   - [Testing Outages: Fail-Closed vs. Fail-Open](#testing-outages-fail-closed-vs-fail-open)
6. [End-to-End Walkthrough: Stopping an Unapproved ₹75,000 Transfer](#6-end-to-end-walkthrough-stopping-an-unapproved-75000-transfer)
7. [Production Policy Governance Checklist](#7-production-policy-governance-checklist)
8. [Conclusion: Completing the Runtime Decision Plane & What's Next](#8-conclusion-completing-the-runtime-decision-plane--whats-next)

---

## 1. Authorization Governance vs. Policy Governance

Imagine Anita Rao, a legitimate **Payments Officer** at NexaBank, typing a request into the AI Banking Assistant:

> *"Transfer ₹75,000 from customer C-1001 to account NXB-00099999 for a vendor payment."*

Every single identity and authorization check passes:
* **Keycloak** confirms Anita is a Payments Officer in the Payments department.
* **SPIFFE/SPIRE** confirms the caller is the legitimate `payment-agent`.
* **OpenFGA** confirms both Anita and `payment-agent` are authorized to invoke `transfer_money`.

Yet **₹75,000 just left a customer's account to a never-seen-before beneficiary in production without a manager's sign-off.**

This moment captures the core difference between **Authorization Governance** and **Policy Governance**:

![Authorization Governance vs. Policy Governance](images/authorization_vs_policy_governance.jpg)

| Governance Layer | Core Question | Example in NexaBank |
| :--- | :--- | :--- |
| **Authorization Governance** (e.g., OpenFGA) | *"Who is allowed to access which resource or tool?"* | May Anita and `payment-agent` call `transfer_money`? (**Yes.**) |
| **Policy Governance** (e.g., OPA, AWS Cedar) | *"Under what business, risk, environment, and approval rules may this action execute?"* | Does ₹75,000 in production exceed the ₹50,000 auto-approval threshold or trigger high risk? (**Blocked — Manager approval required.**) |

> **Golden Principle:** *Do not rely on an AI agent to decide its own boundaries. A model-generated tool call is merely a **proposal**, never permission to execute.*

---

## 2. Policy-as-Code, Open Policy Agent (OPA), and Rego

Leaving compliance rules inside Confluence pages, system prompts, or scattered `if/else` blocks across microservices guarantees drift and silent bypasses. **Policy-as-Code** expresses organizational rules as versioned, testable, executable artifacts evaluated centrally.

**Open Policy Agent (OPA)** is a CNCF graduated, general-purpose open-source policy engine trusted in production by organizations such as **Netflix, Pinterest, Atlassian, and Goldman Sachs** (alongside ecosystem alternatives like **AWS Cedar** and commercial control planes like **Styra DAS**).

OPA policies are written in **Rego**—a declarative policy language purpose-built for expressing complex decision logic rather than bending general-purpose data formats like JSON or YAML into rules. In Rego:
* **Rule order does not matter:** A `.rego` file is a set of logical assertions, not an imperative script.
* **Decisions are rich JSON:** Instead of returning only a blind `true`/`false`, OPA can return structured **denial reasons**, approval flags, and a `policy_version` for full auditability.

---

## 3. PDP vs. PEP: Decoupling Decisions (OPA) from Enforcement (Envoy)

A foundational architecture pattern in enterprise policy governance—and a frequent system-design interview topic—is separating the **Policy Decision Point (PDP)** from the **Policy Enforcement Point (PEP)**:

![PDP & PEP Architecture: Open Policy Agent + Envoy Proxy](images/pdp_vs_pep_opa_envoy_architecture.jpg)

| Component | Role | Responsibility | Examples |
| :--- | :--- | :--- | :--- |
| **PDP (Policy Decision Point)** | **Decides** | Evaluates structured input against Rego rules and reference data, returning an allow/deny decision + reasons. Never handles network traffic itself. | **Open Policy Agent (OPA)** |
| **PEP (Policy Enforcement Point)** | **Intercepts & Enforces** | Catches requests at the boundary (**Interception**), sends context to the PDP, and either forwards or blocks the request (**Enforcement**). | **Envoy Proxy** (API level), **OPA Gatekeeper** (Kubernetes), custom API middleware |

### Envoy's Dual-Listener & Zero-Bypass Network Design

In our reference architecture, **Envoy Proxy** manages traffic through two distinct listeners (`envoy/listeners.yaml`):

1. **Ingress Listener (`:8000`):** Handles incoming browser traffic to the AI Assistant web UI.
2. **Egress Listener (`:9000` — The PEP):** Intercepts every outgoing tool call (`/tools/*`) from the AI Assistant toward `bank-api`. Envoy's `envoy.filters.http.ext_authz` filter **pauses the HTTP request**, buffers the request body (`max_request_bytes: 8192`) so OPA can inspect the exact tool arguments, and sends it over gRPC to OPA (`:9191`).

Crucially, `bank-api` lives on a private Docker network (`internal: true`) that **only Envoy joins**. Even if the AI Assistant container is compromised by a prompt injection or code bug, it physically cannot bypass Envoy to reach `bank-api` directly.

### Fail-Closed vs. Fail-Open: Planning for OPA Outages

What happens if OPA crashes, restarts, or becomes unreachable over the network? In Envoy, that decision is controlled by a single line in `ext_authz`: **`failure_mode_allow`**.

| Mode | Envoy Config | Behavior When OPA Is Unreachable | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Fail-Closed** *(Recommended for Finance/AI Tools)* | `failure_mode_allow: false` | Envoy immediately returns **HTTP 403**. | Prioritizes **security**: no unverified transfer can sneak through during an outage. |
| **Fail-Open** | `failure_mode_allow: true` | Envoy forwards the request to `bank-api` anyway. | Prioritizes **availability**, but silently drops all governance controls. |

For sensitive financial or production-write operations, teams must deliberately enforce **fail-closed** behavior and verify it through outage testing.

---

## 4. Modular Policy-as-Code: Adapters, Business Rules & Data

Mixing HTTP header parsing, business thresholds, and hardcoded role lists in one monolithic `.rego` file makes policies brittle. A clean production layout separates responsibilities into three layers:

![Modular Policy-as-Code: Adapters, Business Rules & Reference Data](images/opa_policy_layering_and_rego.jpg)

1. **`policies/envoy_authz.rego` (The Adapter):** Understands Envoy's gRPC HTTP payload, extracts the trusted `x-nexabank-context` header, path, and JSON body into a clean business object, invokes `nexabank.tools`, and formats Envoy's `403` JSON response with human-readable `reasons`.
2. **`policies/tools.rego` (The Business Policy):** Contains **zero HTTP knowledge**. Evaluates roles, agent inventory, input validation, environment rules, risk scores, and transaction ceilings—collecting every violation into a `deny` set so users and auditors see *all* reasons at once.
3. **`policies/org/data.json` (Organizational Reference Data):** Holds the bank's **AI Agent Inventory**, `tool_permissions`, and `thresholds` (`data.org`). Compliance teams can update limits or onboard a new agent without rewriting Rego code.

### The Rego Missing-Field Trap

One of the most dangerous mistakes engineers make when writing Rego is checking boolean flags with explicit equality:

```rego
# UNSAFE: If "manager_approved" is omitted from the request, this evaluates to
# undefined -> the deny rule is skipped -> ₹75,000 is SILENTLY ALLOWED!
deny contains msg if {
    input.tool == "transfer_money"
    input.args.amount > threshold
    input.manager_approved == false
    msg := sprintf("transfers above INR %d require manager approval", [threshold])
}
```

If an older API client, a buggy serializer, or an attacker strips `"manager_approved"` from the payload, `input.manager_approved == false` is **undefined** (not `true`), so the `deny` rule never fires!

Always use fail-closed negation (`not`):

```rego
# SAFE: Triggers when manager_approved is false, null, OR completely missing.
# Only an explicit boolean true passes!
deny contains msg if {
    input.tool == "transfer_money"
    is_production
    input.args.amount > threshold
    not input.manager_approved
    msg := sprintf("transfers above INR %d in production require manager approval", [threshold])
}
```

> **Remember:** *In Rego, absence is not falsehood. Always write `deny` rules so that missing data fails closed.*

---

## 5. Hands-On Lab: Governing NexaBank's AI Assistant with OPA & Envoy

Follow along with the complete open-source implementation:

👉 **Reference Repository:** [data-guru0/OPA-and-Envoy-Proxy-Policy-Governance](https://github.com/data-guru0/OPA-and-Envoy-Proxy-Policy-Governance.git)

### Setup & Architecture

Prerequisites: **Docker Desktop** and a free **Groq API key** (`GROQ_API_KEY` stored in `.env` for this local lab — never committed to Git; in [**Part 5**](../05-secrets-governance-hashicorp-vault/README.md), we replace `.env` files completely with **HashiCorp Vault**).

```bash
git clone https://github.com/data-guru0/OPA-and-Envoy-Proxy-Policy-Governance.git
cd OPA-and-Envoy-Proxy-Policy-Governance
cp .env.example .env
# Add GROQ_API_KEY and GROQ_MODEL=openai/gpt-oss-120b to .env

docker compose up -d --build
```

Open `http://localhost:8000` (served through Envoy). Five containers power the lab: `envoy` (PEP), `opa` (PDP with `envoy_ext_authz_grpc` plugin), `control` (hot-reloads `.rego` files in ~2 seconds and collects OPA decision logs), `assistant` (Groq LLM agent with zero policy code), and `bank-api` (isolated on the private `core` network).

On **Day Zero** (before you add any `.rego` files), Envoy denies every tool call by default (**fail-closed**).

---

### Externalized Reference Data (`policies/org/data.json`)

The repository preloads organizational data under `data.org`, acting as NexaBank's **AI Agent Inventory** (the policy-side counterpart to SPIFFE IDs):

```json
{
  "agents": {
    "payment-agent": {
      "owner": "payments-platform-team",
      "tools": ["lookup_customer", "transfer_money"],
      "environments": ["dev", "staging", "production"],
      "limits": { "transfer_money": 500000 }
    },
    "support-agent": {
      "owner": "customer-support-team",
      "tools": ["lookup_customer", "issue_refund"],
      "environments": ["dev", "staging", "production"],
      "limits": { "issue_refund": 10000 }
    },
    "beta-agent": {
      "owner": "ai-lab",
      "tools": ["lookup_customer", "transfer_money", "issue_refund"],
      "environments": ["dev", "staging"],
      "limits": { "transfer_money": 10000, "issue_refund": 1000 }
    }
  },
  "tool_permissions": {
    "lookup_customer": { "roles": ["payments_officer", "support_executive", "intern"], "departments": ["payments", "customer_support"] },
    "issue_refund":    { "roles": ["support_executive", "payments_officer"],           "departments": ["payments", "customer_support"] },
    "transfer_money":  { "roles": ["payments_officer"],                                "departments": ["payments"] }
  },
  "thresholds": {
    "approval_required_above": 50000
  }
}
```

> **Connecting to Part 6 (OpenMetadata):** Externalized OPA reference data isn't limited to roles and INR limits. In [**Part 6**](../06-data-governance-openmetadata/README.md), **OpenMetadata** automatically scans databases and tags sensitive columns (`PII`, `confidential`, `Tier 1`). Pushing those asset tags into OPA's `data` store lets your Rego rules automatically block unapproved AI agents from querying `PII`-tagged tables without touching application code.

---

### The Envoy Adapter (`policies/envoy_authz.rego`)

Save this file in `policies/envoy_authz.rego`. It adapts Envoy's HTTP payload into a clean business request and returns a structured JSON `403` body whenever OPA denies:

```rego
package envoy.authz

import data.nexabank

http := input.attributes.request.http

# Adapter: Envoy's HTTP request -> NexaBank business request
tool_request := object.union(json.unmarshal(http.headers["x-nexabank-context"]), {
	"tool": input.parsed_path[1],
	"args": input.parsed_body,
})

default allow := false

allow if nexabank.tools.allow with input as tool_request

default reasons := []

reasons := r if {
	r := nexabank.tools.reasons with input as tool_request
}

# The structured verdict Envoy enforces
result := {
	"allowed": allow,
	"http_status": 403,
	"headers": {"content-type": "application/json"},
	"body": json.marshal({"allowed": allow, "reasons": reasons}),
}
```

---

### Complete Business Policy (`policies/tools.rego`)

Save this file in `policies/tools.rego`. Notice how cleanly it reads like a bank policy handbook—enforcing **role/department checks**, **positive numeric input validation** (blocking negative refund exploits like `-5000`), **environment-scoped approval limits**, **risk scoring**, **per-agent ceilings**, and a **versioned decision object**:

```rego
package nexabank.tools

# ---------------------------------------------------------------- Decision
default allow := false

allow if {
	role_permitted
	agent_permitted
	count(deny) == 0
}

reasons := deny

decision := {
	"allow": allow,
	"reasons": reasons,
	"policy_version": "nexabank-tools-1.0",
}

# ---------------------------------------------------------------- Helpers
threshold := data.org.thresholds.approval_required_above
agent := data.org.agents[input.agent.id]
money_tools := {"transfer_money", "issue_refund"}

is_money_tool if input.tool in money_tools
is_production if input.environment == "production"

role_permitted if {
	perm := data.org.tool_permissions[input.tool]
	input.user.role in perm.roles
	input.user.department in perm.departments
}

agent_permitted if input.tool in agent.tools

valid_amount if {
	is_number(input.args.amount)
	input.args.amount > 0
}

# ---------------------------------------------------------------- Deny Rules
deny contains msg if {
	not role_permitted
	msg := sprintf("role %q in department %q may not use %s", [input.user.role, input.user.department, input.tool])
}

deny contains "amount must be a positive number" if {
	is_money_tool
	not valid_amount
}

deny contains msg if {
	input.tool == "transfer_money"
	is_production
	input.args.amount > threshold
	not input.manager_approved
	msg := sprintf("transfers above INR %d in production require manager approval", [threshold])
}

deny contains "high-risk transaction requires manager approval" if {
	input.risk.level == "high"
	is_production
	not input.manager_approved
}

deny contains msg if {
	input.risk.score >= 90
	msg := sprintf("risk score %d is too high for automated execution: route to the fraud team", [input.risk.score])
}

deny contains msg if {
	not agent
	msg := sprintf("agent %q is not registered in the AI agent inventory", [input.agent.id])
}

deny contains msg if {
	agent
	not agent_permitted
	msg := sprintf("agent %q is not allowed to use tool %s", [input.agent.id, input.tool])
}

deny contains msg if {
	agent
	not input.environment in agent.environments
	msg := sprintf("agent %q is not approved for the %s environment", [input.agent.id, input.environment])
}

deny contains msg if {
	limit := agent.limits[input.tool]
	input.args.amount > limit
	msg := sprintf("agent %q may not %s more than INR %d", [input.agent.id, input.tool, limit])
}
```

Every scenario now produces an exact, auditable outcome:
* **Support Agent tries a transfer** → `403` (`agent "support-agent" is not allowed to use tool transfer_money`).
* **Beta Agent in production** → `403` (`agent "beta-agent" is not approved for the production environment`).
* **₹75,000 transfer in staging** → `200 OK` (staging allows test transfers without manager approval).
* **₹6,00,000 transfer with manager approval** → `403` (`agent "payment-agent" may not transfer_money more than INR 500000` — even a manager cannot override the agent's hard ceiling!).

---

### Testing Outages: Fail-Closed vs. Fail-Open

In the **Operations** tab of the UI:
1. Toggle **Simulate an OPA outage** ON (while Envoy stays in `fail-closed` mode) and trigger the ₹75,000 transfer → **DENIED (`403`)**. Your bank stays protected even when OPA is down.
2. Now toggle **Fail-open** ON (`failure_mode_allow: true`) and retry → **EXECUTED (`200 OK`)**. ₹75,000 moves with zero policy checks—proving firsthand why fail-closed is non-negotiable for sensitive AI tools.

---

## 6. End-to-End Walkthrough: Stopping an Unapproved ₹75,000 Transfer

Putting every component together, here is the exact lifecycle when Anita Rao asks the assistant to transfer ₹75,000 in production to a brand-new beneficiary without manager approval:

![End-to-End Walkthrough: Stopping an Unapproved ₹75,000 Transfer](images/end_to_end_75k_transfer_flow.jpg)

1. **Proposal:** Anita submits her request; the Groq LLM proposes `transfer_money` with `amount: 75000`. Nothing executes yet.
2. **Interception:** The Assistant sends `POST http://envoy:9000/tools/transfer_money` with trusted governance context (`x-nexabank-context`). Envoy's `ext_authz` filter pauses the call.
3. **Translation:** `envoy_authz.rego` converts the raw HTTP request into `tool_request` and queries `nexabank.tools`.
4. **Evaluation:** `tools.rego` checks all rules simultaneously—`role_permitted`, `agent_permitted`, `valid_amount`, and agent limits pass, **but two `deny` rules fire** (`amount > 50000` in production without approval + `risk.level == "high"` for a new beneficiary).
5. **Enforcement:** OPA returns `{"allowed": false, "reasons": [...]}`. Envoy responds directly with **HTTP 403** and never forwards the request to `bank-api`.
6. **Feedback & Audit:** OPA streams the full decision to the **Audit** log, and the Assistant explains *both* exact policy reasons back to Anita so she knows manager approval is required.

---

## 7. Production Policy Governance Checklist

| Checkpoint | Requirement | Status |
| :--- | :--- | :-: |
| **1. Zero-Bypass PEP** | Protected backend APIs sit on private networks reachable **only** through the Envoy PEP. | [ ] |
| **2. Fail-Closed Default** | Sensitive tool routes set `failure_mode_allow: false` so OPA outages never become silent allows. | [ ] |
| **3. Adapter vs. Policy Split** | Keep HTTP/gRPC parsing (`envoy_authz.rego`) strictly separate from pure business rules (`tools.rego`). | [ ] |
| **4. Externalized Reference Data** | Store agent inventories, roles, and limits in `data.json` / bundles rather than hardcoding in Rego. | [ ] |
| **5. Missing-Field Safety** | Use `not input.field` (never `input.field == false`) so omitted fields always fail closed. | [ ] |
| **6. Input Validation in Policy** | Validate types and bounds (e.g., `is_number` and `amount > 0`) to block malformed LLM arguments. | [ ] |
| **7. Actionable Denial Reasons** | Return structured, safe `reasons` + `policy_version` so users, agents, and auditors understand every block. | [ ] |
| **8. Decision Logging** | Ship OPA decision logs centrally to an immutable audit store for compliance investigations. | [ ] |

---

## 8. Conclusion: Completing the Runtime Decision Plane & What's Next

With **Part 4**, our runtime identity, access, and policy decision plane is locked down across four deterministic layers:

| Layer | Technology | Core Question Answered |
| :--- | :--- | :--- |
| **1. Human Identity** ([Part 1](../01-ai-and-identity-governance/README.md)) | **Keycloak** | *Who is the human user, and what corporate groups/roles do they hold?* |
| **2. Agent Workload Identity** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) | **SPIFFE / SPIRE** | *Which containerized AI agent is cryptographically calling this service?* |
| **3. Fine-Grained Authorization** ([Part 3](../03-authorization-governance-openfga/README.md)) | **OpenFGA (ReBAC)** | *Are BOTH this human and this agent permitted to touch this specific case/document?* |
| **4. Policy Governance** *(This Article)* | **OPA (PDP) + Envoy (PEP)** | *Does this specific tool call—with these arguments, risk score, and environment—obey organizational business rules?* |

When an LLM proposes an action, it never gets the final say. **Keycloak** and **SPIRE** prove *who* is asking, **OpenFGA** verifies *access relationships*, **OPA** evaluates *policy compliance*, and **Envoy** enforces the verdict at the network boundary.

Yet two critical questions remain before NexaBank goes live in production:
1. **Secrets & Encryption ([Part 5 — HashiCorp Vault](../05-secrets-governance-hashicorp-vault/README.md)):** Once Anita Rao obtains manager approval for her ₹75,000 transfer to `NXB-00099999`, how does `payment-agent` obtain short-lived database credentials (without `.env` files), and how is beneficiary account `NXB-00099999` encrypted before hitting PostgreSQL?
2. **Data Trust & Classification ([Part 6 — OpenMetadata](../06-data-governance-openmetadata/README.md)):** How do we catalog NexaBank's databases, automatically flag PII columns to feed OPA, catch corrupted negative transactions, and trace end-to-end lineage into AI models?

> **Continue the Series — Part 5:**  
> 👉 [**Secrets & Credentials Governance with HashiCorp Vault: Zero Hardcoded Secrets, Dynamic DB Leases, and Transit Encryption for AI Agents**](../05-secrets-governance-hashicorp-vault/README.md)

---

[**← Previous: Part 3 — Authorization Governance (OpenFGA)**](../03-authorization-governance-openfga/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 5 — Secrets Governance (HashiCorp Vault) →**](../05-secrets-governance-hashicorp-vault/README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, Open Policy Agent (CNCF), Envoy Proxy, and NexaBank reference implementations.*
