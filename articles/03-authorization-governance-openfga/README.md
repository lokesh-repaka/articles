# Authorization Governance with OpenFGA: Relationship-Based Access Control (ReBAC) for Humans and AI Agents

*Part 3 of the Enterprise AI Governance Series: completing the Identity & Access triad—solving the Confused Deputy problem, enforcing Maker-Checker Separation of Duties, capping autonomous agent permissions, catching orphaned JML access, and testing authorization models like code.*

![Authorization Governance with OpenFGA](images/cover_authorization_governance_openfga.jpg)

> **📚 Enterprise AI Governance Series (Part 3 of 9):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · **03. Authorization (OpenFGA)** *(You are here)* · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · [09. Runtime & Cost Governance](../09-agent-runtime-governance/README.md)
>
> **Series Context:** In [**Part 1**](../01-ai-and-identity-governance/README.md), we established **Human Identity** with Keycloak. In [**Part 2**](../02-agent-identity-governance-spiffe-spire/README.md), we established cryptographic **Agent Workload Identity** with SPIFFE & SPIRE—and ended with a hardcoded 1-line `ALLOWED_IDS` Python set that breaks down at enterprise scale. Here in **Part 3**, we replace hardcoded allowlists with **OpenFGA** to answer: **which specific resources are this human AND this AI agent actually permitted to touch?**

---

## Table of Contents
1. [From Identity to Authorization Governance](#1-from-identity-to-authorization-governance)
2. [The NexaBank Scenario: 8 Findings That Blocked Go-Live](#2-the-nexabank-scenario-8-findings-that-blocked-go-live)
3. [How Identity Reaches Authorization: Keycloak + SPIRE → OpenFGA](#3-how-identity-reaches-authorization-keycloak--spire--openfga)
4. [OpenFGA Core Concepts: RBAC vs. ReBAC, Models, Tuples & Operators](#4-openfga-core-concepts-rbac-vs-rebac-models-tuples--operators)
   - [Separating Rules (Model) from Facts (Tuples)](#separating-rules-model-from-facts-tuples)
   - [Relation Building Blocks & Runtime Conditions](#relation-building-blocks--runtime-conditions)
   - [Check, BatchCheck, and Default Deny](#check-batchcheck-and-default-deny)
5. [Hands-On Lab: Governing NexaBank Fraud Ops with OpenFGA](#5-hands-on-lab-governing-nexabank-fraud-ops-with-openfga)
   - [Environment Setup & Creating the Store](#environment-setup--creating-the-store)
   - [Fixing Finding 1: Need-to-Know Case & Document Scoping](#fixing-finding-1-need-to-know-case--document-scoping)
   - [Fixing Findings 2 & 3: Maker-Checker SARs & Admin Isolation](#fixing-findings-2--3-maker-checker-sars--admin-isolation)
   - [Fixing Findings 4 & 5: Agent Least Privilege, Spend Limits & Dual Checks](#fixing-findings-4--5-agent-least-privilege-spend-limits--dual-checks)
6. [Day-2 Governance: Auditing, Orphaned Access, Kill Switches & Policy CI/CD](#6-day-2-governance-auditing-orphaned-access-kill-switches--policy-cicd)
   - [Finding 6: Single Source of Truth for Audits](#finding-6-single-source-of-truth-for-audits)
   - [Finding 7: Catching Orphaned Access & The Emergency Kill Switch](#finding-7-catching-orphaned-access--the-emergency-kill-switch)
   - [Finding 8: Versioning, Rollback & Automated Policy Testing](#finding-8-versioning-rollback--automated-policy-testing)
7. [Production Authorization Governance Checklist](#7-production-authorization-governance-checklist)
8. [What's Next: Policy Governance with Open Policy Agent (OPA)](#8-whats-next-policy-governance-with-open-policy-agent-opa)
9. [Conclusion](#9-conclusion)

---

## 1. From Identity to Authorization Governance

Knowing *who* is calling an API is necessary—but never sufficient. A system might cryptographically verify that a request came from `agent:research` on behalf of `user:rahul`, yet still have no principled way to decide whether they should be allowed to read `document:kyc-101`, approve `report:sar-1042`, or trigger a ₹5,000 payment.

That decision belongs to **Authorization Governance**:

| Governance Layer | Core Question | Example Tooling |
| :--- | :--- | :--- |
| **Identity Governance (Authentication)** | *"Who is the human, and which AI workload is calling?"* | **Keycloak** (Humans), **SPIFFE / SPIRE** (AI Agents) |
| **Authorization Governance (Access Control)** | *"Is this identity allowed to perform this action on this specific resource?"* | **OpenFGA** (Open-source CNCF), **Auth0 FGA** (Managed) |
| **Policy Governance (System Rules)** | *"Does this action obey broader organizational, safety, and compliance rules?"* | **Open Policy Agent (OPA)**, **Cedar** |

> **Authorization Governance is a specialized subset of Policy Governance.** While engines like OPA and Cedar handle general-purpose system rules, **OpenFGA**—a CNCF incubation project inspired by Google's Zanzibar authorization system and used in production by organizations like Docker and Grafana—is purpose-built for **Fine-Grained, Relationship-Based Access Control (ReBAC)**.

---

## 2. The NexaBank Scenario: 8 Findings That Blocked Go-Live

To make authorization governance concrete, consider **NexaBank**, whose fraud-detection team is overwhelmed by incoming fraud cases. Engineering builds an **AI Fraud Copilot** to summarize customer KYC documents, draft Suspicious Activity Reports (SARs), and automate routine refunds.

Two days before launch, **Risk & Compliance blocks go-live** with **8 critical access-control findings**. The copilot is technically functional—but in a regulated banking environment, *technically working* is nowhere near *governance-ready*.

![Why Risk & Compliance Blocked Go-Live: The 8 Access Findings](images/nexabank_eight_governance_findings.jpg)

| # | Pre-Launch Finding | Violated Principle | Why It Fails in Production |
| :-: | :--- | :--- | :--- |
| **F1** | Every investigator can open every customer file | **Least Privilege** | Job title (`investigator`) grants blanket access to unrelated cases instead of need-to-know scoping. |
| **F2** | Investigators can approve their own SARs | **Separation of Duties (SoD)** | One person can both draft and approve a regulatory filing without independent Maker-Checker oversight. |
| **F3** | Platform admins can read customer KYC files | **Least Privilege & Privacy** | Managing users and dashboards does not justify viewing sensitive customer records. |
| **F4** | All AI agents share one full-access service account | **Accountability & Least Privilege** | Logs cannot distinguish which agent acted, and a research agent inherits unlimited payment privileges. |
| **F5** | Copilot fetches data the requesting user cannot see | **Confused Deputy Prevention** | An unauthorized user asks the Copilot to summarize a restricted KYC file, bypassing their own restrictions. |
| **F6** | Nobody can answer *"Who can see this customer?"* | **Auditability** | Permissions are scattered across Keycloak roles, hardcoded `if/else` checks, and shared drives. |
| **F7** | Former/transferred employees retain access | **JML Lifecycle Management** | Removing a user from a team group leaves direct document ownership intact (**orphaned access**). |
| **F8** | Access rules change in prod without review or tests | **Change Management** | Untested policy edits risk silently leaking data or breaking legitimate workflows with no rollback path. |

---

## 3. How Identity Reaches Authorization: Keycloak + SPIRE → OpenFGA

When a human interacts with an AI agent, **two distinct identities** participate in every request. Treating the agent as an invisible extension of the user—or treating the agent's own privileges as sufficient—is what causes the **Confused Deputy Problem** (Finding 5).

![How Identity Reaches Authorization: Keycloak + SPIRE -> OpenFGA](images/identity_to_openfga_architecture.jpg)

Here is the end-to-end zero-trust flow when Rahul asks the AI Fraud Copilot to *"Summarize `kyc-101`"*:

1. **Human Authentication (Keycloak):** Rahul logs in via SSO and receives a signed JWT carrying his identity (`user:rahul`) and group memberships (`ai-team`).
2. **Agent Authentication (SPIRE + mTLS):** The Copilot container obtains a short-lived X.509-SVID (`spiffe://ai-governance.demo/agent/orchestrator`) from its local SPIRE Agent and connects to the Fraud Ops backend over **Mutual TLS (mTLS)**.
3. **Dual-Identity Propagation:** The Copilot forwards Rahul's verified JWT alongside its own mTLS certificate. The backend now cryptographically knows **both** `user:rahul` and `agent:orchestrator`.
4. **Dual Authorization Check (OpenFGA):** Before retrieving `document:kyc-101`, the backend asks OpenFGA two questions:
   * Is `user:rahul` allowed to `can_view` `document:kyc-101`?
   * Is `agent:orchestrator` allowed to `can_view` `document:kyc-101`?
5. **Enforce Intersection:** **Only if both checks return `true`** does the backend return the document to the LLM for summarization. If *either* identity is denied, the data is withheld immediately.

---

## 4. OpenFGA Core Concepts: RBAC vs. ReBAC, Models, Tuples & Operators

Traditional **Role-Based Access Control (RBAC)** is **coarse-grained**: *"Rahul has the `investigator` role, therefore Rahul can view KYC documents."* That works until you have two investigators—Rahul and Amit—working on completely different fraud cases (`FC-1042` vs. `FC-2077`) who must never see each other's customer files.

**Relationship-Based Access Control (ReBAC)** solves this by asking: ***"How is this specific identity connected to this specific resource?"***

### Separating Rules (Model) from Facts (Tuples)

Everything in OpenFGA lives inside an isolated container called a **Store** (e.g., `nexabank`). Inside a Store, OpenFGA strictly separates **schema/rules** from **concrete facts**:

![OpenFGA Architecture: Separating Rules (Model) from Facts (Tuples)](images/openfga_model_vs_tuples_graph.jpg)

* **Authorization Model (The Rulebook / Schema):** Written in a `.fga` file, it declares what entity types exist (`user`, `agent`, `group`, `case`, `document`, `report`, `tool`), what relationships can connect them, and how permissions are derived. It contains **zero** real user assignments.
* **Relationship Tuples (The Facts):** Concrete `(subject, relation, object)` statements—such as `user:rahul` is a `member` of `group:ai-team`, `group:ai-team` is the `team` on `case:FC-1042`, and `case:FC-1042` is the `parent` of `document:kyc-101`.

> **Rules Always Come Before Facts:** OpenFGA rejects any tuple whose entity type or relation is not first defined in the Authorization Model.

### Relation Building Blocks & Runtime Conditions

OpenFGA's modeling language gives you four expressive operators that encode complex enterprise governance cleanly in just a few lines:

![OpenFGA Relation Operators: Encoding Real Governance Rules](images/openfga_relation_operators.jpg)

| Building Block | Syntax | What It Does in NexaBank |
| :--- | :--- | :--- |
| **Direct Relation** | `define owner: [user]` | Records an explicit fact via a tuple (e.g., Rahul uploaded `stmt-101`). |
| **Computed Union** | `viewer or owner` | Derives permission automatically—owners can view without a duplicate `viewer` tuple. |
| **Tuple-to-Userset (Inheritance)** | `viewer from parent` | Lets permissions travel through parent objects (`team -> case -> document`). |
| **Exclusion (SoD)** | `reviewer but not preparer` | Enforces **Maker-Checker** Separation of Duties—blocks self-approval of SARs. |
| **Conditional Tuples** | `agent with within_limit` | Evaluates runtime context (`amount <= limit`) to cap AI agent financial transactions. |

### Check, BatchCheck, and Default Deny

* **`Check`:** Evaluates a single `(user, relation, object)` question (plus optional runtime context) and returns `{"allowed": true | false}`.
* **`BatchCheck`:** Evaluates multiple authorization checks in a single round-trip—ideal when an AI agent or dashboard needs to filter a list of candidate documents or tools at once.
* **Default Deny:** OpenFGA is **deny-by-default**. If no valid relationship path exists in the Store—such as a newly spun-up rogue agent or an investigator querying an unassigned VIP case—the answer is always `false`.

---

## 5. Hands-On Lab: Governing NexaBank Fraud Ops with OpenFGA

To see all 8 findings reproduced and fixed end-to-end, we will walk through the open-source companion repository:

👉 **Reference Repository:** [data-guru0/OpenFGA-Auhtorization-Governance](https://github.com/data-guru0/OpenFGA-Auhtorization-Governance.git)

### The Entities in the Lab

| Category | Entities in NexaBank | Purpose |
| :--- | :--- | :--- |
| **Human Users** (Keycloak) | `rahul` (`ai-team`), `amit` (`managers`, manages `ai-team`), `neha` (`ai-reviewers`), `sudhanshu` (`administrators`) | Distinct organizational roles and team boundaries. |
| **AI Agents** (SPIRE) | `agent:orchestrator` (Fraud Copilot), `agent:research`, `agent:payment`, `agent:fake` (Rogue Agent) | Distinct SPIFFE-attested workloads with separate duties. |
| **Fraud Cases & Files** | `case:FC-1042` (Card-not-present: `kyc-101`, `stmt-101`, `email-101`) & `case:FC-2077` (VIP high-value: `kyc-205`, `stmt-205`) | Two isolated investigations owned by different teams. |
| **Reports & Tools** | `report:sar-1042`, `report:sar-2077`, `tool:payment`, `dashboard:admin` | Regulated workflows requiring SoD, admin isolation, and spend caps. |

---

### Environment Setup & Creating the Store

Clone the repository, add your free `GROQ_API_KEY` to `.env`, and start the legacy stack (`keycloak`, `spire-server`, `spire-agent`, `fraud-ops`, and the 4 AI agent containers):

```bash
git clone https://github.com/data-guru0/OpenFGA-Auhtorization-Governance.git
cd OpenFGA-Auhtorization-Governance
cp .env.example .env
# Add GROQ_API_KEY to .env (keep AUTHZ_MODE=legacy initially to reproduce the 8 findings)

docker compose up -d --build
```

Once you have reproduced the legacy vulnerabilities in the Fraud Ops UI (`http://localhost:8000`), start **OpenFGA** (which runs PostgreSQL migrations automatically in detached mode) and create the `nexabank` Store:

```bash
# Start OpenFGA + PostgreSQL migrations in detached mode
docker compose --profile openfga up -d

# Create an isolated Store for NexaBank
docker compose run --rm fga store create --name nexabank
```

Copy the returned `id` into `FGA_STORE_ID` in `.env`. You can also inspect and visualize your live model graph at any time in the **OpenFGA Playground** (`https://play.fga.dev/sandbox/?fga_api_host=127.0.0.1%3A8090&fga_api_scheme=http`).

---

### Fixing Finding 1: Need-to-Know Case & Document Scoping

Instead of assigning individual users to every file, we assign **cases to teams (`group`)**, link **documents to their parent case**, and derive `can_view` via graph traversal—while keeping destructive `can_delete` strictly limited to the document `owner`:

```fga
model
  schema 1.1

type user
type agent

type group
  relations
    define manager: [user]
    define member: [user] or manager
    define assigned_agent: [agent]

type case
  relations
    define team: [group]
    define viewer: [user] or member from team or assigned_agent from team
    define can_view: viewer

type document
  relations
    define parent: [case]
    define owner: [user]
    define viewer: [user, agent] or owner or viewer from parent
    define can_view: viewer
    define can_delete: owner
```

Write the model, load the case/document tuples (`openfga/tuples-f1.yaml`), and verify both an **expected allow** and an **expected deny**:

```bash
docker compose run --rm fga model write --file model.fga
docker compose run --rm fga tuple write --file tuples-f1.yaml

# Expected ALLOW: Rahul is in ai-team -> assigned to FC-1042 -> parent of kyc-101
docker compose run --rm fga query check user:rahul can_view document:kyc-101

# Expected DENY: Rahul is NOT on the managers team for VIP case FC-2077
docker compose run --rm fga query check user:rahul can_view document:kyc-205
```

---

### Fixing Findings 2 & 3: Maker-Checker SARs & Admin Isolation

Next, we extend `model.fga` with three types: `workspace`, `dashboard`, and `report`. Notice two critical rules:
1. **`can_approve: reviewer but not preparer`** guarantees that even if a preparer belongs to the `ai-reviewers` group, they are **excluded** from approving their own SAR.
2. **`workspace:admin`** grants access to `dashboard:admin`, but has **zero path** to `document:viewer`—so Platform Admin `sudhanshu` can run the system without reading customer KYC files.

```fga
type workspace
  relations
    define admin: [user]

type dashboard
  relations
    define workspace: [workspace]
    define viewer: [user] or admin from workspace
    define can_view: viewer

type report
  relations
    define parent: [case]
    define preparer: [user]
    define reviewer: [user, group#member]
    define viewer: [user] or preparer or reviewer or viewer from parent
    define can_view: viewer
    define can_approve: reviewer but not preparer
```

Sync the new model version and write `openfga/tuples-f2.yaml`:

```bash
docker compose run --rm fga model write --file model.fga
docker compose run --rm fga tuple write --file tuples-f2.yaml
```

Now:
* `user:rahul` (`preparer` of `sar-1042`) -> `can_view: true`, **`can_approve: false`**.
* `user:neha` (member of `group:ai-reviewers`) -> **`can_approve: true`**.
* `user:sudhanshu` (`admin` of `workspace:nexabank`) -> `dashboard:admin` **`can_view: true`**, `document:kyc-101` **`can_view: false`**.

---

### Fixing Findings 4 & 5: Agent Least Privilege, Spend Limits & Dual Checks

Finally, we bring AI agents under the exact same least-privilege discipline—combining **SPIFFE/SPIRE identities** with **OpenFGA conditional tuples**:

```fga
type tool
  relations
    define executor: [user, group#member, agent, agent with within_limit]
    define can_execute: executor

condition within_limit(amount: int, limit: int) {
  amount <= limit
}
```

In `openfga/tuples-f3.yaml`:
* `agent:orchestrator` and `agent:research` are assigned *only* to `group:ai-team` (`assigned_agent`), so they can never view VIP case `FC-2077`.
* `agent:payment` is granted `executor` on `tool:payment` **only `with within_limit` (`limit: 1000`)**.
* `agent:fake` (rogue agent) has **no tuples** -> denied by default across every resource.

```bash
docker compose run --rm fga model write --file model.fga
docker compose run --rm fga tuple write --file tuples-f3.yaml

# Payment Agent within limit -> {"allowed": true}
docker compose run --rm fga query check agent:payment can_execute tool:payment --context '{"amount":500}'

# Payment Agent exceeding ₹1,000 cap -> {"allowed": false}
docker compose run --rm fga query check agent:payment can_execute tool:payment --context '{"amount":5000}'
```

Enable `AUTHZ_MODE=openfga`, `FGA_SYNC_KEYCLOAK_GROUPS=true`, and `FGA_ON_BEHALF_OF=true` in `.env`, then restart (`docker compose up -d`). When Neha now asks the Copilot to summarize `kyc-101`, OpenFGA checks **both** `agent:orchestrator` (`true`) and `user:neha` (`false`)—**blocking the Confused Deputy leak**. Even if a document contains a hidden **prompt injection** telling the Copilot to wire ₹5,000, OpenFGA's external authorization gate deterministically rejects the tool call regardless of what the LLM generates.

> **When to Use OpenFGA Conditions vs. OPA Policies (Part 4):**  
> OpenFGA's `condition within_limit` is ideal for **relationship-attached bounds** (*"this specific agent's grant on `tool:payment` is capped at ₹1,000"*). When decisions depend on **multi-signal business logic**—combining risk scores, new-beneficiary detection, deployment environment (`staging` vs. `production`), input payload validation, and network-level proxy enforcement—we pair OpenFGA with **Open Policy Agent (OPA) & Envoy Proxy** in [**Part 4**](../04-policy-governance-opa/README.md).

---

## 6. Day-2 Governance: Auditing, Orphaned Access, Kill Switches & Policy CI/CD

Writing an initial authorization model is only half the job. Enterprise governance requires continuous audit visibility, clean offboarding, emergency containment, and disciplined change management.

![Day-2 Operations: JML Offboarding, Kill Switch & Policy CI/CD](images/jml_orphaned_access_and_lifecycle.jpg)

### Finding 6: Single Source of Truth for Audits

When an auditor asks *"Who—human or AI—can view `document:kyc-101` right now?"*, OpenFGA answers directly from the live authorization graph using `list-users`:

```bash
# Every human who can view kyc-101
docker compose run --rm fga query list-users --object document:kyc-101 --relation can_view --user-filter user

# Every AI agent that can view kyc-101
docker compose run --rm fga query list-users --object document:kyc-101 --relation can_view --user-filter agent
```

Surfacing these queries in a live **Access Visibility Dashboard** turns painful quarterly audit scrambles into continuous, real-time compliance reporting.

---

### Finding 7: Catching Orphaned Access & The Emergency Kill Switch

Suppose Rahul leaves the AI Team and an administrator removes him from `AI-Team` in Keycloak. Is his access completely gone? **Not necessarily.**

Running `list-objects` exposes a classic enterprise blind spot—**orphaned access**:

```bash
docker compose run --rm fga query list-objects user:rahul can_view document
# Output still includes: document:stmt-101, document:email-101 !
```

**Why?** Because Rahul uploaded those files, so direct `owner` tuples (`user:rahul owner document:stmt-101`) still exist even after his team membership ended.

**The Leaver Verification Loop:**
1. Remove the departing employee from their Keycloak group.
2. Query OpenFGA with `list-objects` to detect any remaining direct tuples.
3. Revoke the direct tuples and transfer ownership to their manager (`user:amit`) for business continuity:
   ```bash
   docker compose run --rm fga tuple delete user:rahul owner document:stmt-101
   docker compose run --rm fga tuple delete user:rahul owner document:email-101
   docker compose run --rm fga tuple write user:amit owner document:stmt-101
   docker compose run --rm fga tuple write user:amit owner document:email-101
   ```
4. **Re-run `list-objects`** to prove Rahul's effective access is now `[]` (empty). In production, automate this loop via HR/Keycloak offboarding webhooks.

**The Emergency AI Agent Kill Switch:**
If an AI agent starts behaving erratically or suffers a prompt-injection incident in production, you don't need to redeploy containers to stop the bleeding. Deleting a single relationship tuple revokes its access across every case instantly:

```bash
docker compose run --rm fga tuple delete agent:orchestrator assigned_agent group:ai-team
```

---

### Finding 8: Versioning, Rollback & Automated Policy Testing

Authorization models must be treated with the exact same engineering rigor as production application code:

1. **Immutable Model Versions & Instant Rollback:** Every `fga model write` creates a brand-new immutable `authorization_model_id`—previous versions are never overwritten. List history with `fga model list` and roll back in seconds by pinning `FGA_MODEL_ID` to the last known-good version.
2. **Automated Regression Assertions (`openfga/tests.fga.yaml`):** Define both **expected allows** and **expected denies** for every compliance finding and run them in CI before any model change ships:

```bash
docker compose run --rm fga model test --tests tests.fga.yaml
```

For example, if an engineer accidentally edits `define can_delete: owner` to `define can_delete: viewer` in `model.fga`, the assertion below catches the regression immediately before it ever touches production:

```yaml
- name: F1 need-to-know - each team sees only its own cases
  check:
    - user: user:rahul
      object: document:kyc-101
      assertions: { can_view: true, can_delete: false }
```

---

## 7. Production Authorization Governance Checklist

| Checkpoint | Requirement | Status |
| :--- | :--- | :-: |
| **1. Dual-Identity Enforcement** | Every AI agent request validates **both** the Keycloak human identity and the SPIRE agent identity in OpenFGA. | [ ] |
| **2. Need-to-Know Scoping** | Data access derives from team/case/parent relationships rather than broad RBAC titles. | [ ] |
| **3. Maker-Checker SoD** | Sensitive approvals use `but not` exclusion rules so preparers can never approve their own work. | [ ] |
| **4. Admin Data Isolation** | Platform administration (`workspace:admin`) is strictly decoupled from customer PII/KYC read paths. | [ ] |
| **5. Conditional Agent Caps** | High-risk tools (payments, refunds, writes) enforce runtime context limits (`within_limit`) per agent. | [ ] |
| **6. Automated JML Cleanup** | Offboarding workflows audit `list-objects`, revoke direct tuples, and transfer document ownership automatically. | [ ] |
| **7. Tested Kill Switch** | Operations teams have a documented, tested tuple-revocation procedure to halt any rogue agent immediately. | [ ] |
| **8. Policy CI/CD Gate** | Every `model.fga` PR runs `fga model test` (positive + negative assertions) with pinned immutable `FGA_MODEL_ID`s for rollback. | [ ] |

---

## 8. What's Next: Policy Governance with Open Policy Agent (OPA)

With **Keycloak** (human identity), **SPIFFE/SPIRE** (agent workload identity), and **OpenFGA** (fine-grained relationship-based authorization), our system now knows *who* is acting and *which resources* they are connected to.

Yet real enterprises also enforce broader **organizational, compliance, and operational policies** that go beyond user-to-resource relationships—such as restricting which models can process PII, blocking destructive tool payloads, enforcing regional data-residency rules, or requiring time-window and approval gates across every microservice.

In **Article 04**, we dive deep into declarative **Policy-as-Code** using Open Policy Agent (OPA), Rego, and Envoy Proxy—showing how OPA complements OpenFGA to govern *how* AI agents behave, not just *what* they can touch:

👉 [**Article 04: Policy Governance with Open Policy Agent (OPA) & Envoy Proxy — Enforcing Deterministic Business Rules for AI Agents**](../04-policy-governance-opa/README.md)

---

## 9. Conclusion

Identity without authorization tells you *who* broke the rules; authorization without identity can't trust *who* is asking. By combining **Keycloak**, **SPIFFE/SPIRE**, and **OpenFGA**, NexaBank transformed an unshippable AI Fraud Copilot into a compliant, auditable, zero-trust platform:

* **ReBAC** replaced broad role grants with precise `user → group → case → document` relationships.
* **`but not` exclusions** enforced Maker-Checker Separation of Duties on regulatory SAR filings.
* **Dual-identity checks & runtime conditions** stopped the Confused Deputy problem and capped autonomous agent transactions.
* **Audit queries, JML verification, kill switches, and `fga model test`** turned authorization from fragile `if/else` spaghetti into versioned, testable, production-grade governance.

---

[**← Previous: Part 2 — Agent Identity Governance (SPIFFE/SPIRE)**](../02-agent-identity-governance-spiffe-spire/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 4 — Policy Governance (OPA + Envoy) →**](../04-policy-governance-opa/README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, OpenFGA (CNCF), Keycloak IAM, and SPIFFE/SPIRE zero-trust implementations.*
