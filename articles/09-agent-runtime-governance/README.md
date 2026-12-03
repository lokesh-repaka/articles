# Agent Runtime & Cost Governance: Sandboxing, Guardrails, MCP/A2A Controls, FinOps Budgets, Kill Switches, and Dry-Run Safety

*Part 9 of the Enterprise AI Governance Series: governing what autonomous AI agents actually do while running—combining microVM sandboxing, LLM gateways, multi-stage guardrails, IBM ContextForge MCP governance, A2A hop controls, AI Agent FinOps & cost circuit breakers, durable HITL checkpoints, memory hygiene, and pre-commit dry runs.*

![Agent Runtime & Cost Governance](images/cover_agent_runtime_governance.jpg)

> **📚 Enterprise AI Governance Series (Part 9 of 9 — Series Finale):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · **09. Agent Runtime & Cost Governance** *(You are here)*
>
> **Series Context:** Across Parts [**01**](../01-ai-and-identity-governance/README.md)–[**08**](../08-prompt-governance/README.md), we secured identities (**Keycloak**, **SPIFFE/SPIRE**), permissions (**OpenFGA**), network policy gates (**OPA + Envoy**), dynamic credentials (**HashiCorp Vault**), trusted datasets (**OpenMetadata**), and governed model & prompt rollouts (**MLflow + LiteLLM + DeepEval**). Now we close the loop on the live execution environment itself: **how do you contain, budget, supervise, and halt an autonomous multi-step AI agent *while it is actively running*?**

---

## Table of Contents
1. [What Is Agent Runtime Governance? (Securing the Live Loop)](#1-what-is-agent-runtime-governance-securing-the-live-loop)
2. [Isolation, Traffic & Content Controls: Sandboxing, Gateways & Guardrails](#2-isolation-traffic--content-controls-sandboxing-gateways--guardrails)
   - [Agent Sandboxing: Matching Isolation to Blast Radius](#agent-sandboxing-matching-isolation-to-blast-radius)
   - [LLM Gateways: The Unified Runtime Model Control Plane](#llm-gateways-the-unified-runtime-model-control-plane)
   - [Input, Tool-Call & Output Guardrails](#input-tool-call--output-guardrails)
3. [Tool & Multi-Agent Protocols: MCP Governance & A2A Interoperability](#3-tool--multi-agent-protocols-mcp-governance--a2a-interoperability)
   - [MCP Governance with IBM ContextForge](#mcp-governance-with-ibm-contextforge)
   - [The A2A Protocol & Cross-Framework Delegation Controls](#the-a2a-protocol--cross-framework-delegation-controls)
4. [Cost Governance & AI Agent FinOps: Stopping Runaway Loops & Denial-of-Wallet](#4-cost-governance--ai-agent-finops-stopping-runaway-loops--denial-of-wallet)
   - [Why Autonomous Agents Blow Up Cloud Bills](#why-autonomous-agents-blow-up-cloud-bills)
   - [The 4-Tier Spend & Token Budget Hierarchy](#the-4-tier-spend--token-budget-hierarchy)
   - [Cost-Aware Model Cascading, Prompt Caching & Context Compaction](#cost-aware-model-cascading-prompt-caching--context-compaction)
   - [Duplicate-Call Loop Breakers, Chargeback & Denial-of-Wallet Alerts](#duplicate-call-loop-breakers-chargeback--denial-of-wallet-alerts)
5. [Intervention, State & Custom Controls: Kill Switches, HITL, Limits, Memory & Dry Runs](#5-intervention-state--custom-controls-kill-switches-hitl-limits-memory--dry-runs)
   - [3-Tier Emergency Agent Kill Switches](#3-tier-emergency-agent-kill-switches)
   - [Human-in-the-Loop (HITL) Durable Checkpoints](#human-in-the-loop-hitl-durable-checkpoints)
   - [Runtime Resource Limits & Agent Memory Hygiene](#runtime-resource-limits--agent-memory-hygiene)
   - [Custom Domain Safeguards: Pre-Commit Dry Runs](#custom-domain-safeguards-pre-commit-dry-runs)
6. [Reference Implementation: A Governed Runtime Wrapper in Python](#6-reference-implementation-a-governed-runtime-wrapper-in-python)
7. [Right-Sizing Runtime Controls by Risk Tier & Production Checklist](#7-right-sizing-runtime-controls-by-risk-tier--production-checklist)
8. [Conclusion: The Complete 9-Layer Enterprise AI Governance Stack](#8-conclusion-the-complete-9-layer-enterprise-ai-governance-stack)

---

## 1. What Is Agent Runtime Governance? (Securing the Live Loop)

Traditional web services execute deterministic code paths: one HTTP request triggers a predictable query and returns one response. Autonomous AI agents behave fundamentally differently—they run **open-ended `Think → Act → Observe` loops**:
* They dynamically select external tools over the **Model Context Protocol (MCP)**.
* They delegate subtasks to peer agents built in completely different frameworks over the **Agent-to-Agent (A2A)** protocol.
* They generate and execute untrusted code, mutate long-term vector memory, and retry failed actions autonomously.

Because an agent's exact trajectory is decided *at runtime*, pre-deployment checks alone are never enough. Even a properly authenticated, authorized, and offline-tested agent can:
1. Hit a malformed API response and spin in a **40-turn retry storm**, burning \$200 of frontier LLM tokens in minutes.
2. Read an untrusted email or web page containing an **indirect prompt injection** that poisons its persistent memory store.
3. Escape a shared container filesystem when executing AI-generated Python or shell snippets.

**Agent Runtime Governance** is the defense-in-depth control plane applied *while an AI agent is actively executing*—bounding its compute sandbox, model traffic, content safety, external MCP/A2A calls, **real-time token/dollar spend**, memory state, human intervention points, and emergency stop mechanisms.

---

## 2. Isolation, Traffic & Content Controls: Sandboxing, Gateways & Guardrails

![Sandboxing, Gateways, Guardrails, MCP & A2A](images/sandboxing_gateways_guardrails_and_mcp.jpg)

### Agent Sandboxing: Matching Isolation to Blast Radius

Sandboxing isolates an agent's execution environment so a hallucinated shell command, buggy dependency, or prompt-injected payload cannot affect sibling agents or the host cluster (preventing the exact container-escape failure analyzed in [**Part 1**](../01-ai-and-identity-governance/README.md)).

Sandboxing is not identical for every project—choose the isolation tier proportional to what the agent executes:

| Isolation Tier | Tooling Examples | How It Isolates | Best Fit |
| :--- | :--- | :--- | :--- |
| **1. In-Process Runtime Kernel** | **Agent Governance Toolkit (AGT)** | Wraps `govern()` middleware around LangGraph, CrewAI, or OpenAI Agents SDK calls in `< 1ms` to enforce policy & budget checks before tool execution. | API-calling business agents without arbitrary code execution |
| **2. OS Containers & User-Space Kernels** | **Docker**, **gVisor** (`runsc`) | Isolates filesystems, cgroups, and network namespaces; **gVisor** intercepts Linux syscalls in user space so container exploits cannot reach the host kernel. | Multi-agent microservices running trusted internal tool code |
| **3. Ephemeral MicroVMs & Cloud Sandboxes** | **Firecracker**, **E2B**, **Daytona** | Boots hardware-virtualized microVMs in ~150ms with dedicated guest kernels, ephemeral disks, and default-deny network egress. | Coding agents, SQL/Python interpreters & untrusted user workloads |

### LLM Gateways: The Unified Runtime Model Control Plane

As we saw during canary rollouts in [**Part 7**](../07-model-governance-mlflow-litellm/README.md), no production agent should call OpenAI, Anthropic, Groq, or Bedrock directly from application code. Routing every inference call through an **LLM Gateway** (**LiteLLM**, **Bifrost**, **Portkey**, or **TensorZero**) establishes a single runtime choke point for:
* **Centralized Observability:** Logging full prompt/response traces, token counts, and p95 latency per agent.
* **Resilience & Routing:** Automatic retries, multi-provider fallbacks, and model cascading.
* **Rate & Spend Enforcement:** Enforcing `RPM` (requests/min), `TPM` (tokens/min), and virtual-key dollar budgets before traffic ever leaves your VPC.

### Input, Tool-Call & Output Guardrails

**Guardrails** inspect content flowing into and out of the agent loop in real time—using lightweight classifiers, regex/PII scanners, and programmable dialogue rails (**Guardrails AI**, **NVIDIA NeMo Guardrails**, **AWS Bedrock Guardrails**):
1. **Input Guardrails:** Intercept user messages and retrieved RAG/web chunks to block prompt injections, jailbreaks, and raw PII before the LLM sees them.
2. **Tool-Call Guardrails:** Validate structured JSON arguments against strict schemas and block dangerous patterns (`DROP TABLE`, `rm -rf`, external URLs) before tool execution.
3. **Output Guardrails:** Scan final responses to prevent hallucinated financial promises, toxic language, or leaked internal secrets.

> **Architectural Placement:** Attach *baseline organization-wide guardrails* (PII redaction, prompt-injection shields) directly inside your **LLM Gateway** so every team inherits them automatically, and layer *domain-specific schema validators* inside the application node itself. Remember: guardrails reduce probabilistic content risks, while **OPA + Envoy** ([Part 4](../04-policy-governance-opa/README.md)) enforces deterministic business authorization.

---

## 3. Tool & Multi-Agent Protocols: MCP Governance & A2A Interoperability

### MCP Governance with IBM ContextForge

The **Model Context Protocol (MCP)** standardizes how AI agents discover and invoke external tools, databases, and SaaS APIs. However, connecting agents directly to dozens of raw MCP servers introduces severe runtime risks: **unauthenticated MCP endpoints**, **tool-description poisoning** (malicious instructions hidden inside a tool's docstring), and **excessive tool access** (giving a Customer Support Agent visibility into `issue_wire_transfer`).

**IBM ContextForge (`mcp-context-forge`)** solves this by acting as a centralized **MCP Gateway, Registry, and Proxy** between AI agents and downstream MCP, REST, or gRPC services:
* **Scoped Tool Visibility:** Filters the `tools/list` catalog per agent identity so an agent *only sees and can invoke* the exact tools authorized for its role.
* **Centralized OAuth/JWT & Credential Brokering:** Authenticates callers and injects downstream service credentials (paired with **HashiCorp Vault** from [Part 5](../05-secrets-governance-hashicorp-vault/README.md)) so raw tokens never enter the agent runtime.
* **Unified Telemetry & Rate Limits:** Emits OpenTelemetry traces across every tool call for end-to-end auditability.

### The A2A Protocol & Cross-Framework Delegation Controls

In large enterprises, one team builds a fraud-triage agent in **LangGraph**, another builds a KYC research agent in **CrewAI**, and a third runs a custom Java/Python service. The **Agent-to-Agent (A2A) protocol** enables cross-framework interoperability via standardized `Agent Cards` (advertising capabilities) and structured task lifecycles.

When agents talk to other agents at runtime, govern three critical failure modes:
1. **Mutual Workload Authentication:** Require **SPIFFE/SPIRE mTLS** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) on every A2A call so rogue workloads cannot spoof trusted peer agents.
2. **Context & Scope Propagation:** Forward the originating human's identity token so Agent B cannot act as a **Confused Deputy** ([Part 3 — OpenFGA](../03-authorization-governance-openfga/README.md)) on behalf of Agent A.
3. **Delegation Hop Ceilings (`max_hops <= 3`):** Carry a decrementing hop counter in A2A request metadata so `Agent A → Agent B → Agent A` circular handoffs terminate deterministically instead of looping forever.

---

## 4. Cost Governance & AI Agent FinOps: Stopping Runaway Loops & Denial-of-Wallet

Cost governance is frequently treated as an afterthought—reduced to checking a monthly cloud invoice *after* the money is already gone. In autonomous agent architectures, **Cost Governance is a real-time runtime safety control**.

![Agent Cost Governance & FinOps at Runtime](images/agent_cost_governance_finops.jpg)

### Why Autonomous Agents Blow Up Cloud Bills

A traditional chatbot makes **1 LLM call** per user message. An autonomous agent solving a single customer ticket can quietly burn **50× to 200×** more tokens due to four compounding effects:

1. **Quadratic Context Growth (`O(N^2)`):** On Turn 1, the agent sends `2,000` tokens. By Turn 20, it re-sends the system prompt + all 19 previous reasoning steps + 19 verbose JSON tool payloads—turning one 20-step workflow into **200,000+ input tokens**.
2. **MCP Tool-Schema Bloat:** Attaching 50 unfiltered MCP tools injects `~12,000–18,000` schema tokens into *every single LLM turn* before the user even says hello.
3. **Silent Retry Loops:** When a downstream SQL or REST tool returns a `400` validation error, an unguarded LLM will happily "try slightly different JSON" 15 times in a row.
4. **A2A Subagent Fan-Out & Denial-of-Wallet:** If an orchestrator spawns 4 research subagents—or an attacker submits adversarial prompts crafted to trigger maximum reasoning tokens and tool loops (**Denial-of-Wallet**)—a single user session can rack up tens of dollars in minutes.

### The 4-Tier Spend & Token Budget Hierarchy

Production Cost Governance enforces hard financial ceilings across **four nested scopes** simultaneously:

| Budget Scope | Typical Production Ceiling | Where It Is Enforced | What Happens on Breach |
| :--- | :--- | :--- | :--- |
| **1. Per-LLM Call** | `max_tokens: 1024`, bounded reasoning effort | LLM Gateway / SDK call | Truncates runaway single-turn generation |
| **2. Per-Run / Task** | e.g., **\$0.25** max per support ticket (`max_run_usd`) | Agent Runtime Wrapper / AGT | Halts loop gracefully & returns partial summary or escalates to human |
| **3. Per-User / Tenant** | e.g., **\$5.00 / day** per customer or internal analyst | LLM Gateway (`end_user` budget) | Blocks single-user abuse & Denial-of-Wallet attacks (`HTTP 429`) |
| **4. Per-Agent / Team** | Soft alert at **70%**, hard cap at **100%** monthly budget | LLM Gateway Virtual Key (`LiteLLM` / `Portkey`) | Pages FinOps/Platform owner & switches non-critical tasks to cheaper fallback model |

For example, in **LiteLLM**, every agent workload receives its own budget-enforced virtual key with automatic webhook alerts:

```yaml
# Scoped virtual key provisioned for NexaBank's Support Agent
litellm_virtual_key:
  key_alias: "nexabank-support-agent-prod"
  models: ["nova-fast-20b", "atlas-frontier-120b"]
  rpm_limit: 60
  tpm_limit: 120000
  max_budget: 250.00          # Hard USD ceiling
  budget_duration: "30d"      # Resets monthly
  soft_budget: 175.00         # Fires Slack/PagerDuty alert at 70% spend
```

### Cost-Aware Model Cascading, Prompt Caching & Context Compaction

Hard caps prevent disasters; architectural FinOps cuts baseline unit costs by **60–85%** without sacrificing quality:

* **Cost-Aware Model Cascading:** Never burn a \$3.00–\$15.00/1M frontier model to classify user intent, extract dates, or format tool JSON. Route **~80%** of routine steps (triage, routing, schema extraction, guardrail checks) to fast small models (\~\$0.08/1M tokens) and escalate to your frontier model **only** when confidence is low or multi-hop reasoning is required.
* **Prefix / Prompt Caching + Scoped MCP Schemas:** Place static instructions and **ContextForge-filtered** MCP tool schemas at the static prefix of every prompt so provider prompt caches cut input token pricing by **50–90%**.
* **Semantic Caching (`Redis` / `Qdrant`):** Cache recurring policy/FAQ embeddings so identical customer questions resolve at **\$0.00** LLM spend and `< 20ms` latency.
* **Context Compaction:** Truncate or summarize large raw tool payloads (e.g., 50-row SQL results) after each step so historical context grows linearly rather than quadratically.

### Duplicate-Call Loop Breakers, Chargeback & Denial-of-Wallet Alerts

* **Semantic Loop Circuit Breakers:** Cap `recursion_limit` (e.g., `10` steps) *and* hash each `(tool_name, canonical_json_args)` pair. If an agent invokes the exact same failing call **3 times**, abort immediately instead of burning 7 more retries.
* **Identity-Tagged FinOps Attribution:** Propagate `user_id` (**Keycloak**), `agent_id` (**SPIFFE**), `department`, and `case_id` in every gateway call's metadata. Measure **true unit economics**—such as **\$0.04 per resolved fraud alert**—and wire an anomaly detector that triggers an automatic **Kill Switch** whenever `$/minute` exceeds `3×` the rolling hourly baseline.

---

## 5. Intervention, State & Custom Controls: Kill Switches, HITL, Limits, Memory & Dry Runs

![Kill Switches, HITL, Memory & Dry-Run Controls](images/hitl_killswitch_memory_and_dryrun.jpg)

### 3-Tier Emergency Agent Kill Switches

When an agent behaves unexpectedly in production, operators need deterministic stop mechanisms matched to the incident scope:
1. **Tier 1 — Single-Run Kill Switch:** Setting `kill:<run_id>` in Redis aborts one stuck or rogue task cleanly before its next graph step.
2. **Tier 2 — Agent Identity Quarantine:** Deleting the agent's `active` tuple in **OpenFGA** ([Part 3](../03-authorization-governance-openfga/README.md)) and revoking its **HashiCorp Vault** AppRole token ([Part 5](../05-secrets-governance-hashicorp-vault/README.md)) immediately strips one misbehaving agent species of all downstream access.
3. **Tier 3 — Fleet-Wide Traffic Freeze:** Disabling the virtual key or route at the **LLM Gateway** / **ContextForge MCP Gateway** halts all model and tool traffic instantaneously.

### Human-in-the-Loop (HITL) Durable Checkpoints

For high-stakes, irreversible operations—transfers above ₹50,000 ([Part 4](../04-policy-governance-opa/README.md)), account closures, regulatory filings, or production deployments—people must retain final authority. Modern orchestration frameworks (such as **LangGraph `interrupt()`** or durable workflow engines) serialize the agent's state to PostgreSQL/Redis, release compute resources completely while waiting minutes or hours for a human reviewer, and resume only after a signed approval arrives.

### Runtime Resource Limits & Agent Memory Hygiene

* **Infrastructure & Execution Quotas:** Enforce **Kubernetes `ResourceQuota` and `LimitRange`** policies (CPU, memory, ephemeral storage) alongside application-level wall-clock timeouts (`timeout_seconds <= 60`) and tool-call ceilings (`max_tool_calls <= 6`) so a single agent pod can never starve cluster neighbors.
* **Memory & Context Governance (`LangGraph Store`, `Redis`, `Qdrant`):**
  * **Strict Tenant Isolation:** Partition every vector collection and key-value namespace by `(tenant_id, user_id)` so Agent Memory never leaks context across customers.
  * **TTL Expiration:** Attach explicit retention TTLs to episodic memories and caches for privacy/GDPR compliance.
  * **Memory Poisoning Defense:** Never allow an agent to write raw, unverified instructions from external emails or web pages into persistent long-term memory as trusted "user preferences."

### Custom Domain Safeguards: Pre-Commit Dry Runs

Generic off-the-shelf tools cannot anticipate every domain-specific business invariant. One of the highest-leverage custom runtime patterns is **Mandatory Dry-Run Execution**:
* Before committing a payment, database update, or infrastructure change, the runtime forces a `dry_run=True` call (or SQL `EXPLAIN` / shadow transaction rolled back inside `BEGIN ... ROLLBACK`).
* The dry run returns the exact **blast radius** (e.g., `rows_affected`, `post_transfer_balance`, `fee_applied`). If `rows_affected > 1` on a single-customer update or `post_transfer_balance < 0`, the runtime aborts before a single real record changes!

---

## 6. Reference Implementation: A Governed Runtime Wrapper in Python

The snippet below demonstrates how **Kill Switches**, **Per-Run FinOps Spend Caps**, **Duplicate-Call Loop Breakers**, **Pre-Commit Dry Runs**, and **HITL Escalation** compose cleanly around any agent tool-execution loop:

```python
import hashlib
import json
import time
from dataclasses import dataclass, field


class RuntimeGovernanceError(Exception):
    """Raised when a deterministic runtime or cost guardrail trips."""


@dataclass
class AgentRunGovernor:
    run_id: str
    tenant_id: str
    agent_id: str
    max_run_usd: float = 0.25          # Hard FinOps ceiling per ticket ($0.25)
    max_steps: int = 10                # Hard ReAct step ceiling
    max_tool_calls: int = 6            # Hard MCP tool-call ceiling
    max_wall_seconds: float = 45.0     # Wall-clock execution timeout
    hitl_amount_threshold: float = 50000.0

    spent_usd: float = 0.0
    steps: int = 0
    tool_calls: int = 0
    started_at: float = field(default_factory=time.monotonic)
    call_fingerprints: dict[str, int] = field(default_factory=dict)

    def check_pre_step(self, redis_client) -> None:
        # 1. Tier-1 Redis Kill Switch (sub-millisecond check)
        if redis_client.exists(f"kill:run:{self.run_id}") or redis_client.exists(f"kill:agent:{self.agent_id}"):
            raise RuntimeGovernanceError(f"Kill switch active for {self.agent_id} / {self.run_id}")

        # 2. Wall-clock & recursion bounds
        if (time.monotonic() - self.started_at) > self.max_wall_seconds:
            raise RuntimeGovernanceError("Wall-clock runtime timeout exceeded")
        self.steps += 1
        if self.steps > self.max_steps:
            raise RuntimeGovernanceError(f"Exceeded max_steps ({self.max_steps})")

    def record_llm_cost(self, call_cost_usd: float) -> None:
        # 3. Real-time Per-Run FinOps Budget Circuit Breaker
        self.spent_usd += call_cost_usd
        if self.spent_usd > self.max_run_usd:
            raise RuntimeGovernanceError(
                f"Per-run FinOps budget exceeded: ${self.spent_usd:.4f} > ${self.max_run_usd:.2f}"
            )

    def guard_tool_call(self, tool_name: str, args: dict, mcp_gateway) -> dict:
        # 4. Tool-count & duplicate-loop circuit breaker
        self.tool_calls += 1
        if self.tool_calls > self.max_tool_calls:
            raise RuntimeGovernanceError(f"Exceeded max_tool_calls ({self.max_tool_calls})")

        canonical = f"{tool_name}:{json.dumps(args, sort_keys=True)}"
        fp = hashlib.sha256(canonical.encode()).hexdigest()[:16]
        self.call_fingerprints[fp] = self.call_fingerprints.get(fp, 0) + 1
        if self.call_fingerprints[fp] >= 3:
            raise RuntimeGovernanceError(f"Semantic loop detected: {tool_name} repeated 3x with identical args")

        # 5. Custom Dry-Run + HITL checkpoint for state-mutating financial tools
        if tool_name == "transfer_money":
            preview = mcp_gateway.invoke(tool_name, {**args, "dry_run": True})
            if preview["post_balance"] < 0 or preview["rows_affected"] != 1:
                raise RuntimeGovernanceError(f"Dry-run invariant failed: {preview}")
            if args.get("amount", 0) > self.hitl_amount_threshold and not args.get("human_approved"):
                return {"status": "INTERRUPT_FOR_HITL", "dry_run_preview": preview}

        return mcp_gateway.invoke(tool_name, args)
```

---

## 7. Right-Sizing Runtime Controls by Risk Tier & Production Checklist

Not every AI application needs Firecracker microVMs and manual human approvals on day one. Match your runtime governance stack to your project's actual risk tier:

| Runtime Control | Low Risk *(Internal Docs Q&A)* | Medium Risk *(Customer Support Bot)* | High Risk *(Autonomous Payments / Code Exec)* |
| :--- | :---: | :---: | :---: |
| **Sandboxing** | Standard Docker container | Docker + **AGT** middleware | **Firecracker / E2B / Daytona** microVM + egress lock |
| **LLM Gateway & Cost Caps** | Shared gateway + monthly cap | Per-user & **per-run \$0.25 cap** + caching | Full **4-tier FinOps caps** + model cascading + spike kill switch |
| **Guardrails** | Basic PII filter | **NeMo / Bedrock** input + output rails | Full 3-stage input, tool-schema & output rails |
| **MCP / A2A Governance** | Static read-only tools | **IBM ContextForge** role-filtered tools | **ContextForge** + SPIFFE mTLS + `max_hops <= 3` |
| **HITL & Dry Runs** | Not required (read-only) | Escalate edge cases / refunds | **Mandatory `dry_run=True`** + durable **HITL `interrupt()`** |

### Production Agent Runtime & Cost Governance Checklist

| Checkpoint | Requirement | Status |
| :--- | :--- | :-: |
| **1. Risk-Matched Sandbox** | Untrusted code or shell execution runs inside isolated microVMs (`Firecracker`, `E2B`, `Daytona`) or `gVisor`. | [ ] |
| **2. Gateway Choke Point** | 100% of LLM calls traverse a managed LLM Gateway (`LiteLLM`, `Bifrost`, `Portkey`) with scoped virtual keys. | [ ] |
| **3. Layered Guardrails** | Input, tool-argument, and output guardrails scan for prompt injection, PII leaks, and policy violations. | [ ] |
| **4. Governed MCP & A2A** | External tools pass through an MCP Gateway (`IBM ContextForge`); A2A calls enforce mTLS and `max_hops`. | [ ] |
| **5. 4-Tier FinOps Budgets** | Hard ceilings exist per-call (`max_tokens`), **per-run (\$)**, per-tenant, and per-agent monthly budget. | [ ] |
| **6. Cascading & Caching** | Routine subtasks route to small models; static prefixes and semantic caches flatten `O(N^2)` token costs. | [ ] |
| **7. Loop Circuit Breakers** | Runtime enforces `max_steps`, `max_tool_calls`, wall-clock timeouts, and 3× duplicate-call loop detection. | [ ] |
| **8. Tested Kill Switches** | Operators can halt a single run, quarantine an agent identity, or freeze gateway routes in seconds. | [ ] |
| **9. Memory Isolation & TTLs** | `LangGraph Store` / `Redis` / `Qdrant` namespaces isolate tenants, expire PII via TTL, and block memory poisoning. | [ ] |
| **10. Dry-Run + HITL Gates** | State-mutating tools verify invariants via `dry_run=True` and pause for human sign-off above risk thresholds. | [ ] |

---

## 8. Conclusion: The Complete 9-Layer Enterprise AI Governance Stack

With **Part 9**, our **Enterprise AI Governance & Security Architecture Series** forms a complete, production-ready reference architecture across every layer of modern agentic AI:

| Layer | Core Tooling | Core Governance Question Answered |
| :--- | :--- | :--- |
| **1. Human Identity** ([Part 1](../01-ai-and-identity-governance/README.md)) | **Keycloak** | *Who is the human user, and what corporate roles & JML lifecycle state do they hold?* |
| **2. Agent Identity** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) | **SPIFFE / SPIRE** | *Which containerized AI workload is cryptographically calling this service over mTLS?* |
| **3. Authorization** ([Part 3](../03-authorization-governance-openfga/README.md)) | **OpenFGA (ReBAC)** | *Are BOTH this human and this agent permitted to touch this specific case, document, or tool?* |
| **4. Policy Governance** ([Part 4](../04-policy-governance-opa/README.md)) | **OPA + Envoy Proxy** | *Does this runtime tool call obey business thresholds, risk scores, and approval gates?* |
| **5. Secrets Governance** ([Part 5](../05-secrets-governance-hashicorp-vault/README.md)) | **HashiCorp Vault** | *How are LLM keys, short-lived DB credentials, and PII encryption keys dynamically leased & rotated?* |
| **6. Data Governance** ([Part 6](../06-data-governance-openmetadata/README.md)) | **OpenMetadata** | *Where did our data come from, who owns it, is PII classified, and is its quality verified?* |
| **7. Model Governance** ([Part 7](../07-model-governance-mlflow-litellm/README.md)) | **MLflow + LiteLLM + DeepEval** | *Was this LLM evaluated fairly, shadowed safely, canaried with auto-rollback, and checked for drift?* |
| **8. Prompt Governance** ([Part 8](../08-prompt-governance/README.md)) | **MLflow Prompt Registry + CI** | *Was this system prompt PR-reviewed, CI-tested, registered immutably, and alias-ready for 1s rollback?* |
| **9. Runtime & Cost Governance** *(This Article)* | **E2B / ContextForge / NeMo / FinOps** | *Is the live agent loop sandboxed, guardrail-checked, MCP/A2A-scoped, budget-capped, dry-run verified, and kill-switchable?* |

When all nine layers work in concert, enterprises don't have to choose between moving fast with autonomous AI agents and staying secure, solvent, and compliant—governance becomes the highway that lets AI run safely at production speed.

---

[**← Previous: Part 8 — Prompt Governance**](../08-prompt-governance/README.md) · [**🏠 Series Index**](../../README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, Agent Governance Toolkit, IBM ContextForge, LiteLLM FinOps, and NexaBank / NovaBank reference implementations.*
