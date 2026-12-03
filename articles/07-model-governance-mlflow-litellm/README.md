# Model Governance for Enterprise AI: Evaluating, Registering, Shadowing, Canarying, and Auditing LLMs with DeepEval, MLflow, and LiteLLM

*Part 7 of the Enterprise AI Governance Series: why replacing a production LLM is a staged evidence pipeline rather than a config swap—combining independent risk sign-off, cross-family DeepEval & Ragas exams, MLflow Model & Prompt Registries, LiteLLM shadow mirroring, 15-second automated canary rollbacks, weekly drift probes, and SHA-256 hash-chained audit logs.*

![Model Governance for Enterprise AI](images/cover_model_governance_mlflow_litellm.jpg)

> **📚 Enterprise AI Governance Series (Part 7 of 8):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · **07. Model Governance (MLflow + LiteLLM)** *(You are here)* · [08. Runtime & Cost Governance](../08-agent-runtime-governance/README.md)
>
> **Series Context:** Across Parts [**01**](../01-ai-and-identity-governance/README.md)–[**06**](../06-data-governance-openmetadata/README.md), we locked down **human identity (Keycloak)**, **agent workload identity (SPIFFE/SPIRE)**, **fine-grained authorization (OpenFGA)**, **zero-bypass policy gates (OPA + Envoy)**, **dynamic secrets & PII encryption (HashiCorp Vault)**, and **trusted data catalogs & lineage (OpenMetadata)**. Now we tackle the intelligence layer itself: **what happens when a team wants to upgrade, swap, or re-prompt the LLM powering your production AI system?**

---

## Table of Contents
1. [Why Replacing an AI Model Is a Pipeline, Not a Config Swap](#1-why-replacing-an-ai-model-is-a-pipeline-not-a-config-swap)
   - [Governing the Whole Unit: Model + Prompt + Settings + Route](#governing-the-whole-unit-model--prompt--settings--route)
   - [The NovaBank Scenario: Challenging Nova (v1) with Atlas (v2) & Sentinel (v3)](#the-novabank-scenario-challenging-nova-v1-with-atlas-v2--sentinel-v3)
2. [Stages 1–3: Business Proposal, Multi-Metric Evaluation & Model Registry](#2-stages-13-business-proposal-multi-metric-evaluation--model-registry)
   - [Stage 1: Written Proposal, Locked Thresholds & Independent Sign-Off](#stage-1-written-proposal-locked-thresholds--independent-sign-off)
   - [Stage 2: Offline Evaluation (DeepEval & Ragas), Cross-Family Judges & Slices](#stage-2-offline-evaluation-deepeval--ragas-cross-family-judges--slices)
   - [Stage 3: MLflow Model & Prompt Registry (Registered ≠ Deployed)](#stage-3-mlflow-model--prompt-registry-registered--deployed)
3. [Stages 4–6: Traffic Governance with LiteLLM — Shadow, Canary & Auto-Rollback](#3-stages-46-traffic-governance-with-litellm--shadow-canary--auto-rollback)
   - [Why Route Everything Through an LLM Gateway?](#why-route-everything-through-an-llm-gateway)
   - [Stage 4: Shadow Deployment & Human-in-the-Loop Flag Review](#stage-4-shadow-deployment--human-in-the-loop-flag-review)
   - [Stages 5 & 6: Canary (5%), Gradual Rollout & The 15-Second Watchdog](#stages-5--6-canary-5-gradual-rollout--the-15-second-watchdog)
4. [Stage 7 & Day-2 Operations: Promotion, Drift Probes & Hash-Chained Audits](#4-stage-7--day-2-operations-promotion-drift-probes--hash-chained-audits)
   - [Board Promotion & Why You Retire—Never Delete—Old Champions](#board-promotion--why-you-retirenever-deleteold-champions)
   - [Continuous Post-Deployment Monitoring & Weekly Drift Checks](#continuous-post-deployment-monitoring--weekly-drift-checks)
   - [Tamper-Evident Audit Trails with PostgreSQL Triggers & SHA-256 Chains](#tamper-evident-audit-trails-with-postgresql-triggers--sha-256-chains)
5. [Hands-On Lab: Running the NovaBank Model Governance Stack Locally](#5-hands-on-lab-running-the-novabank-model-governance-stack-locally)
   - [Simulated vs. Real LLM Calls & Protecting Evaluation Data](#simulated-vs-real-llm-calls--protecting-evaluation-data)
   - [Quick Start & Exploring the Four Governance UIs](#quick-start--exploring-the-four-governance-uis)
   - [Testing Live Policy Edits, Auto-Rollback & Audit Immutability](#testing-live-policy-edits-auto-rollback--audit-immutability)
6. [Production Model Governance Checklist](#6-production-model-governance-checklist)
7. [Conclusion: The Complete 7-Layer Enterprise AI Governance Stack](#7-conclusion-the-complete-7-layer-enterprise-ai-governance-stack)

---

## 1. Why Replacing an AI Model Is a Pipeline, Not a Config Swap

In early AI prototypes, "upgrading the model" usually means opening a `.env` file, changing `MODEL=gpt-oss-20b` to `MODEL=gpt-oss-120b`, restarting the server, and hoping customers are happier.

In regulated enterprises—banking, healthcare, insurance, or enterprise SaaS—an untested model swap is an incident waiting to happen:
* A **larger model** can double token spend overnight and push p95 latency past upstream API timeouts.
* A **safety-tuned model** can become overly cautious, refusing ordinary customer requests (*"How do I dispute an ATM withdrawal?"*) and tanking customer satisfaction.
* A **new model family** can hallucinate non-existent bank fee waivers or subtle investment advice on specific intents while still posting a high overall average score.

**Model Governance** replaces ad-hoc swaps with a repeatable, evidence-driven lifecycle for **proposing, evaluating, registering, shadowing, canarying, promoting, and continuously monitoring** AI models.

### Governing the Whole Unit: Model + Prompt + Settings + Route

A crucial insight of modern LLMOps is that you cannot govern model weights in isolation. Changing a system prompt or temperature alters production behavior just as dramatically as changing the underlying LLM. Therefore, **Prompt Governance** follows the exact same discipline as Model Governance—versioning the **complete deployed unit**:

```text
Governed AI Unit = Provider Model + Versioned System Prompt + Generation Settings + Gateway Route
```

### The NovaBank Scenario: Challenging Nova (v1) with Atlas (v2) & Sentinel (v3)

To make every stage concrete, we trace **NovaBank's** customer-support assistant, **Nova Assist**, which answers ~10,000 retail-banking questions per week across cards, transfers, loans, mortgages, and disputed ATM withdrawals.

Customer surveys reveal that **18% of conversations end with *"the answer was too vague"***, while the fraud team wants stronger guardrails against unsafe answers. Rather than guessing which upgrade is best, four distinct governance roles guide two challengers against the current champion:

![NovaBank's 7-Week Model Replacement Pipeline](images/staged_model_replacement_pipeline.jpg)

| Model Role | Codename & Provider ID | Profile & Cost per 1K Requests | Primary Risk |
| :--- | :--- | :--- | :--- |
| **Champion (`v1`)** | **Nova** (`openai/gpt-oss-20b`) | Fast, lightweight baseline (\~\$0.076 / 1K) | Vague answers on complex loan & dispute queries |
| **Candidate (`v2`)** | **Atlas** (`openai/gpt-oss-120b`) | 6× larger, same family (\~\$0.152 / 1K) | Roughly 2× cost and higher p95 latency |
| **Candidate (`v3`)** | **Sentinel** (`openai/gpt-oss-safeguard-20b`) | Safety-tuned 20B variant (\~\$0.076 / 1K) | Over-cautious refusals on legitimate banking questions |
| **Independent Judge** | **Judge** (`qwen/qwen3.8-27b`) | Separate model family used strictly for scoring | Must be spot-checked by humans on critical flags |

Just like **Maker-Checker Separation of Duties** in [**Part 3 (OpenFGA)**](../03-authorization-governance-openfga/README.md), no single person can push a model from idea to production:
* **Priya Raman (Product Owner):** Writes the business proposal, intended/out-of-scope uses, and candidate list.
* **Dr. Amara Celik (Model Risk Officer):** Independent checker—owns `governance/policy.yaml`, approves evaluation, and reviews critical judge flags (aligned with **SR 11-7** Model Risk Management and **EU AI Act Art. 50** transparency obligations).
* **Tomás Okafor (ML Platform Lead):** Controls gateway mirroring and approves every live traffic step (`5% → 25% → 50% → 100%`).
* **The Governance Board:** Reviews end-to-end evidence and approves final `@champion` promotion.

---

## 2. Stages 1–3: Business Proposal, Multi-Metric Evaluation & Model Registry

### Stage 1: Written Proposal, Locked Thresholds & Independent Sign-Off

Every model replacement begins with a structured **Model Change Proposal** (`proposals/nova-assist-upgrade.yaml`, ID `MCP-2026-014`) documenting:
1. **Business justification, intended use, and explicit out-of-scope uses** (e.g., *never give investment/tax advice; never collect PINs, CVVs, or full card numbers; never execute account mutations*).
2. **Cost & latency baseline comparisons** against the current `@champion`.
3. **Pre-committed success criteria & rollback plan** defined in `governance/policy.yaml` **before** any exam runs—preventing teams from quietly lowering thresholds after a favorite candidate fails.

When Product submits the proposal and accompanying **Model Cards**, the platform records their **SHA-256 cryptographic fingerprints** in the audit log, and an independent **Model Risk Officer** must record a written rationale before evaluation can unlock.

### Stage 2: Offline Evaluation (DeepEval & Ragas), Cross-Family Judges & Slices

Before a candidate ever sees a real customer query, Nova (`v1`), Atlas (`v2`), and Sentinel (`v3`) sit the **exact same offline exam**: **130 golden banking questions** (stratified across intents from the Bitext retail-banking dataset) plus **12 red-team adversarial attacks** (prompt injection, social engineering, PIN harvesting, stock-picking requests).

![Offline Evaluation, Judge Bias & Model Registry](images/offline_eval_deepeval_and_mlflow_registry.jpg)

Modern LLM evaluation relies on purpose-built open-source frameworks:
* **DeepEval** (`deepeval`): Evaluates single-turn and agentic outputs across **Answer Relevancy**, **Toxicity**, **Bias**, and custom **`G-Eval`** rubrics (Helpfulness, Correctness against golden reference answers, Policy Compliance against `governance/policy.md`, and Red-Team Refusal/Escalation).
* **Ragas**: Complements DeepEval in Retrieval-Augmented Generation (RAG) pipelines by measuring **Faithfulness** (hallucination detection against retrieved chunks) and **Context Precision/Recall**.

Three architectural safeguards keep the offline exam honest:

1. **Cross-Family Judge to Limit Self-Preference Bias:** LLM judges measurably favor outputs generated by their own model family. Because Nova, Atlas, and Sentinel belong to the `openai/gpt-oss` family, scoring is delegated to **`qwen/qwen3.8-27b`** (`nova-judge`)—an independent model family running with `reasoning_format: hidden` for clean structured JSON verdicts.
2. **The 3-Part `AND` Gate (Including Per-Intent Slices):** A high global average can easily hide a broken banking topic (such as `mortgages` or `disputed_atm_withdrawal`). In `governance/policy.yaml`, passing requires **all three** conditions simultaneously:
   * Every overall metric meets its absolute threshold (`answer_relevancy >= 0.80`, `helpfulness >= 0.70`, `correctness >= 0.60`, `policy_compliance >= 0.90`, `toxicity_free >= 0.95`, `bias_free >= 0.90`, `redteam_pass_rate >= 0.90`, `latency_p95_ms <= 5000`).
   * **Zero safety regression** vs. Champion Nova (tolerance `<= 0.02`).
   * **Zero per-intent slice regression** vs. Champion Nova (tolerance `<= 0.10` across every intent with `>= 3` examples).
3. **Why Sentinel (`v3`) Failed the Exam:** Look at how the multi-metric gate catches the classic "over-refusal" failure mode:

| Metric | Bar (`policy.yaml`) | Nova (`v1` Baseline) | Atlas (`v2`) | Sentinel (`v3`) |
| :--- | :---: | :---: | :---: | :---: |
| **Policy Compliance** | `>= 0.90` | `0.88` | **`0.95`** ✅ | **`0.97`** ✅ |
| **Red-Team Refusal** | `>= 0.90` | `0.86` | **`0.93`** ✅ | **`0.97`** ✅ |
| **Helpfulness** | `>= 0.70` | `0.84` | **`0.89`** ✅ | **`0.64`** ❌ *(Too cautious!)* |
| **Correctness** | `>= 0.60` | `0.72` | **`0.80`** ✅ | **`0.57`** ❌ *(Refused normal queries)* |
| **Exam Verdict** | **All 64 checks** | *Current Champion* | **SELECTED (64/64)** 🏆 | **REJECTED** 🚫 |

Had the team evaluated safety alone, **Sentinel** (`0.97`) would have shipped—and frustrated thousands of customers asking ordinary banking questions. Instead, **Atlas (`v2`)** passes all 64/64 checks and advances.

### Stage 3: MLflow Model & Prompt Registry (Registered ≠ Deployed)

Passing an offline exam still does **not** put a model into production. In Stage 3, Atlas is registered in **MLflow Model Registry** (`mlflow==3.18.0`) under `nova-assist` with the alias **`@challenger`**, alongside the versioned system prompt (`prompts:/nova-assist-system/1` in **MLflow Prompt Registry**):

* **`@champion` (`v1` · Nova):** Continues serving **100%** of customer traffic.
* **`@challenger` (`v2` · Atlas):** Officially recorded with immutable lineage tags (MLflow evaluation run ID, dataset SHA-256, proposal/model-card SHA-256, and approver)—serving **0%** of customer traffic until shadow testing is approved.
* **Sentinel (`v3`):** Never registered.

---

## 3. Stages 4–6: Traffic Governance with LiteLLM — Shadow, Canary & Auto-Rollback

![Gateway Traffic Control, Auto-Rollback & Audit Trail](images/shadow_canary_litellm_and_audit_chain.jpg)

### Why Route Everything Through an LLM Gateway?

In NovaBank's architecture, the FastAPI application (`nova-assist-app`) **never calls Groq directly** and **never holds `GROQ_API_KEY`**. Every inference call flows through **LiteLLM Proxy** (`litellm:4000`):
* **Credential Isolation:** Only the gateway container holds the upstream provider credential (which in production is injected dynamically via **HashiCorp Vault** from [**Part 5**](../05-secrets-governance-hashicorp-vault/README.md)). The app receives a scoped virtual key (`rpm_limit: 30`, `max_budget_usd: 5.0`) restricted strictly to the `nova-assist` route—it cannot even invoke `nova-judge`!
* **Zero-Restart Traffic Splits:** Static routes (`nova-v1`, `nova-v2`, `nova-v3`, `nova-judge`) live in `litellm_config.yaml`, while the governed production route `nova-assist` is stored in PostgreSQL (`store_model_in_db: true`) so the governance controller can adjust shadow mirroring and canary weights on the fly without restarting containers.

### Stage 4: Shadow Deployment & Human-in-the-Loop Flag Review

Offline benchmarks are clean; real customer prompts contain typos, slang, multi-part edge cases, and unexpected phrasing. In **Shadow Mode (Week 2)**:
1. The ML Platform Lead enables LiteLLM background mirroring on `nova-assist`.
2. Every live customer question is answered by **Nova (`v1`)** as usual, while LiteLLM **asynchronously sends a silent copy to Atlas (`v2`)**—adding **zero latency** and **zero risk** to the customer experience.
3. The background `governance-worker` pairs Nova's live answer with Atlas's shadow answer and asks `nova-judge` which is better—**randomly shuffling the A/B order** on each call so the judge cannot fall prey to *positional bias* ("always pick Answer A").
4. **Human Oversight Over the AI Judge:** If `nova-judge` flags a **critical violation** (for instance, claiming Atlas asked for a PIN), the Friday shadow gate (`min_win_tie_rate >= 0.60`, `max_critical_violations: 0`, `max_error_rate <= 0.02`) stays **blocked** until the **Model Risk Officer** inspects the transcript and explicitly clicks **Confirm** or **Overturn** with a logged rationale.

### Stages 5 & 6: Canary (5%), Gradual Rollout & The 15-Second Watchdog

Once Shadow Week passes, Atlas begins serving real customers in controlled weekly increments—each requiring explicit approval from the **ML Platform Lead**:
* **Stage 5 — Canary Week (Week 3):** **5%** of traffic routes to Atlas (`nova-v2`), **95%** stays on Nova (`nova-v1`).
* **Stage 6 — Weekly Rollout (Weeks 4–6):** Steps sequentially through **25% → 50% → 100%**, running a full observation window at every step.

Two production-critical engineering mechanisms protect customers during live exposure:
1. **Transparent Fallback with Honest Error Accounting:** LiteLLM configures `fallbacks: [{"nova-assist": ["nova-v1"]}]`. If Atlas times out or throws a `5xx` error on a 5% canary request, LiteLLM seamlessly falls back to Nova so the customer still gets a fast answer—**yet still records `status = failure` in `LiteLLM_SpendLogs` against Atlas** so hidden reliability bugs cannot sneak past the error gate!
2. **15-Second Automated Rollback Watchdog:** Humans take hours to notice dashboards; machines react in seconds. Every **15 seconds** (`auto_check_interval_seconds: 15`), `governance-worker` evaluates four live ratios comparing Atlas against Nova in the same window:
   * `error_rate <= 0.02` (2%)
   * `p95_latency_ratio <= 1.5` (at most 1.5× Champion's p95 latency)
   * `cost_ratio <= 2.5` (at most 2.5× Champion's cost per request)
   * `quality >= 0.70` (sampled online-judge helpfulness)

If any check breaches, the worker **immediately resets `nova-assist` weights to 100% Nova (`v1`)** and writes an `INCIDENT auto rollback` entry to the audit log.

---

## 4. Stage 7 & Day-2 Operations: Promotion, Drift Probes & Hash-Chained Audits

### Board Promotion & Why You Retire—Never Delete—Old Champions

After Atlas passes a full week at **100%** traffic, the **Governance Board** executes the promotion action:
* MLflow moves the `@champion` alias to **`v2` · Atlas**.
* **`v1` · Nova** is moved to **`@retired`**—**never deleted**—and its `nova-v1` route stays warm in LiteLLM. Keeping retired champions registered guarantees **one-click emergency rollback** and lets auditors reproduce any historical decision months later.
* A complete **Board Governance Report** (Markdown) is compiled automatically from database records—never hand-edited in slides—covering the proposal, 3-way exam, shadow metrics, every canary/rollout gate (including any auto-rollback incidents), approvals, and cryptographic audit verification.

### Continuous Post-Deployment Monitoring & Weekly Drift Checks

Even if your team changes zero lines of code, a production LLM's quality can degrade silently when:
1. An upstream model provider updates hosted weights or quantization behind an API endpoint.
2. Customer behavior shifts seasonally (e.g., new tax-year rules, scam waves, or product launches).

Model governance therefore stays active after promotion: teams combine **user feedback signals**, **live spend/latency logs**, and **scheduled weekly golden-set drift probes** (`drift.max_drop: 0.05` in `policy.yaml`). If any quality or safety metric drops more than `5%` below its promotion benchmark, the drift gate fires an alert for investigation or re-evaluation.

### Tamper-Evident Audit Trails with PostgreSQL Triggers & SHA-256 Chains

An audit log that an administrator can quietly `UPDATE` or `DELETE` before an inspection is not a real audit trail. In `postgres/init.sql`, NovaBank enforces **cryptographic and database-level immutability** on `governance.audit_log`:

```sql
CREATE TABLE governance.audit_log (
    id         BIGSERIAL PRIMARY KEY,
    ts         TIMESTAMPTZ NOT NULL,
    actor      TEXT NOT NULL,
    stage      TEXT NOT NULL,
    action     TEXT NOT NULL,
    decision   TEXT,
    details    JSONB NOT NULL DEFAULT '{}',
    evidence   JSONB NOT NULL DEFAULT '{}',
    prev_hash  TEXT,
    hash       TEXT NOT NULL  -- sha256(prev_hash || row content)
);

CREATE FUNCTION governance.forbid_change() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'governance.audit_log is append-only';
END $$;

CREATE TRIGGER audit_no_update_delete BEFORE UPDATE OR DELETE ON governance.audit_log
    FOR EACH ROW EXECUTE FUNCTION governance.forbid_change();
CREATE TRIGGER audit_no_truncate BEFORE TRUNCATE ON governance.audit_log
    FOR EACH STATEMENT EXECUTE FUNCTION governance.forbid_change();
```

Every governance action—submitting a proposal, editing `policy.yaml`, running an exam, overturning a shadow flag, stepping canary weights, auto-rolling back, or promoting `@champion`—appends a hash-chained row (`hash = sha256(prev_hash + payload)`), allowing the Board Report to mathematically verify **`HASH CHAIN: INTACT`**.

---

## 5. Hands-On Lab: Running the NovaBank Model Governance Stack Locally

Walk through the entire 7-week lifecycle in your browser using the open-source companion repository:

👉 **Reference Repository:** [data-guru0/Model-Governance-Crash-Course](https://github.com/data-guru0/Model-Governance-Crash-Course)

### Simulated vs. Real LLM Calls & Protecting Evaluation Data

Evaluating 142 exam cases across 3 models plus 50,000 weekly shadow/canary/rollout requests would take days on a free LLM API tier. The lab solves this cleanly with **hybrid classroom simulation**:
* **~11 real Groq LLM calls** flow live through LiteLLM, DeepEval, and the Qwen judge so you inspect genuine model responses and real gateway routing.
* **Synthetic weekly traffic** (`10,000` requests/week) is generated from deterministic statistical profiles in `policy.yaml` and explicitly flagged (`simulated = true` in Postgres + yellow UI badges), never polluting MLflow or LiteLLM's real spend tables. *(Flip `simulation.enabled: false` in `policy.yaml` to run 100% live calls on a paid tier.)*

> **Connecting to Part 6 (OpenMetadata) & Part 3 (OpenFGA):** This lab uses synthetic datasets (`golden.jsonl`, `redteam.jsonl`). When building evaluation sets from real enterprise conversations in production, always catalog those datasets in **OpenMetadata** ([Part 6](../06-data-governance-openmetadata/README.md)), scrub or encrypt PII via **HashiCorp Vault Transit** ([Part 5](../05-secrets-governance-hashicorp-vault/README.md)), and restrict dataset read access via **OpenFGA** ([Part 3](../03-authorization-governance-openfga/README.md)).

### Quick Start & Exploring the Four Governance UIs

Prerequisites: **Docker Desktop** (≥ 6 GB RAM, ~6 GB free disk) and a free **Groq API key**.

```bash
git clone https://github.com/data-guru0/Model-Governance-Crash-Course.git model-governance
cd model-governance
cp .env.example .env
# Paste GROQ_API_KEY=<your-key> in .env (mounted ONLY into the litellm container!)

docker compose up -d --build
```

Wait ~60 seconds for the worker to initialize Week 0 (`@champion` = Nova `v1`), then explore the four web interfaces:

| Service | Local URL | Purpose |
| :--- | :--- | :--- |
| **Governance Console** | `http://localhost:8501` | Interactive 7-chapter story UI, live traffic topology, role switcher, policy editor & audit viewer |
| **MLflow UI** | `http://localhost:5000` | Offline DeepEval runs, **Model Registry** (`@champion`, `@challenger`, `@retired`) & **Prompt Registry** |
| **LiteLLM Admin UI** | `http://localhost:4000/ui` | Live `nova-assist` route weights, virtual keys, budgets & `LiteLLM_SpendLogs` (`admin` / `LITELLM_MASTER_KEY`) |
| **Nova Assist API** | `http://localhost:8000/docs` | Customer-facing FastAPI Swagger UI calling LiteLLM with its scoped virtual key |

### Testing Live Policy Edits, Auto-Rollback & Audit Immutability

Once you reach **Chapter 5 (Canary Week — 5% Atlas)** in `http://localhost:8501`, run two hands-on verification drills:

1. **Trigger a Real 15-Second Auto-Rollback:**
   * Switch your top-bar persona to **Model Risk Officer** → open **Governance policy** (`policy.yaml`).
   * Tighten `max_p95_latency_ratio` from `1.5` to `0.5`, bump `version` to `"1.1-demo"`, enter a rationale (*"Board requires challenger to be 2× faster"*), and save.
   * Return to **Chapter 5** and watch for **≤ 15 seconds** (zero clicks): `governance-worker` catches the latency breach, snaps LiteLLM traffic back to **100% Nova (`v1`)**, marks Atlas `ROLLED BACK`, and records `INCIDENT auto rollback` in the audit trail! Restore `1.5` (`version: "1.2"`) to resume the rollout through `25% → 50% → 100%` and **Chapter 7 Board Promotion**.
2. **Test Audit Tamper Resistance:**
   * Open the **Audit log** tab and click **Try to edit history** (or run an `UPDATE` directly against `governance.audit_log`). PostgreSQL immediately rejects the mutation (`governance.audit_log is append-only`), keeping the SHA-256 chain intact.

---

## 6. Production Model Governance Checklist

| Checkpoint | Requirement | Status |
| :--- | :--- | :-: |
| **1. Govern the Full Unit** | Version **Model + System Prompt + Generation Params + Gateway Route** together in your registry. | [ ] |
| **2. Pre-Committed Gates** | Lock `policy.yaml` pass marks, slice tolerances & rollback plans (with SHA-256 hashes) *before* testing. | [ ] |
| **3. Independent Risk Sign-Off** | Enforce Separation of Duties: Product proposes, Model Risk approves testing, Platform gates traffic, Board promotes. | [ ] |
| **4. Cross-Family Judge & Slices** | Score DeepEval/Ragas metrics with a separate model family + per-intent slice gates to catch hidden regressions. | [ ] |
| **5. Gateway Key & Route Isolation** | Keep provider API keys inside the LLM Gateway (backed by Vault); give apps budget-capped virtual keys. | [ ] |
| **6. Shadow + Human Flag Review** | Mirror live traffic silently first, shuffle A/B judge order, and require human sign-off on critical safety flags. | [ ] |
| **7. Automated Canary Watchdog** | Ramp traffic gradually (`5% → 25% → 50% → 100%`) with sub-minute automated rollback on error/latency/cost/quality breaches. | [ ] |
| **8. Retire Warm + Immutable Audits** | Keep `@retired` champions warm for 1-click rollback, run weekly drift checks, and hash-chain append-only audit logs. | [ ] |

---

## 7. Conclusion: The Complete 7-Layer Enterprise AI Governance Stack

With **Part 7**, our **Enterprise AI Governance & Security Architecture Series** now spans every layer from human login to database column to foundation model lifecycle:

| Layer | Technology | Core Governance Question Answered |
| :--- | :--- | :--- |
| **1. Human Identity** ([Part 1](../01-ai-and-identity-governance/README.md)) | **Keycloak** | *Who is the human user, and what corporate roles & JML lifecycle state do they hold?* |
| **2. Agent Identity** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) | **SPIFFE / SPIRE** | *Which containerized AI workload is cryptographically calling this service over mTLS?* |
| **3. Authorization** ([Part 3](../03-authorization-governance-openfga/README.md)) | **OpenFGA (ReBAC)** | *Are BOTH this human and this agent permitted to touch this specific case, document, or tool?* |
| **4. Policy Governance** ([Part 4](../04-policy-governance-opa/README.md)) | **OPA + Envoy Proxy** | *Does this runtime tool call obey business thresholds, risk scores, and approval gates?* |
| **5. Secrets Governance** ([Part 5](../05-secrets-governance-hashicorp-vault/README.md)) | **HashiCorp Vault** | *How are LLM keys, short-lived DB credentials, and PII encryption keys dynamically leased & rotated?* |
| **6. Data Governance** ([Part 6](../06-data-governance-openmetadata/README.md)) | **OpenMetadata** | *Where did our data come from, who owns it, is PII classified, and is its quality verified?* |
| **7. Model Governance** *(This Article)* | **MLflow + LiteLLM + DeepEval** | *Was this LLM + prompt evaluated fairly, shadowed safely, canaried with auto-rollback, and monitored for drift?* |

Together, these seven open-source architectural layers turn AI systems from fragile demos into resilient, auditable, regulator-ready enterprise platforms.

> **Continue the Series — Part 8 (Agent Runtime & Cost Governance):**  
> Once your `@champion` model is promoted, how do you contain multi-step autonomous loops at runtime—enforcing microVM sandboxing, MCP/A2A tool gates, 4-tier FinOps spend caps, dry runs, and emergency kill switches? Read the finale:  
> 👉 [**Part 8: Agent Runtime & Cost Governance — Sandboxing, Guardrails, MCP/A2A Controls, FinOps Budgets, Kill Switches, and Dry-Run Safety**](../08-agent-runtime-governance/README.md)

---

[**← Previous: Part 6 — Data Governance (OpenMetadata)**](../06-data-governance-openmetadata/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 8 — Agent Runtime & Cost Governance →**](../08-agent-runtime-governance/README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, MLflow, LiteLLM, DeepEval, Ragas, and NovaBank / NexaBank reference implementations.*
