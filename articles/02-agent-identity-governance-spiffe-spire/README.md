# Agent Identity Governance with SPIFFE & SPIRE: Cryptographic Identity, Attestation, and mTLS for Multi-Agent AI Systems

*Part 2 of the Enterprise AI Governance Series: solving the multi-agent authentication problem, mastering SPIFFE Trust Domains and short-lived SVIDs, isolating logical agents into workloads, and stopping agent impersonation hands-on with LangGraph, Docker, and Mutual TLS.*

![Agent Identity Governance with SPIFFE & SPIRE](images/cover_agent_identity_spiffe_spire.jpg)

> **📚 Enterprise AI Governance Series (Part 2 of 9):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · **02. Agent Identity (SPIFFE/SPIRE)** *(You are here)* · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · [06. Data Governance (OpenMetadata)](../06-data-governance-openmetadata/README.md) · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · [09. Runtime & Cost Governance](../09-agent-runtime-governance/README.md)
>
> **Series Context:** In [**Part 1**](../01-ai-and-identity-governance/README.md), we established why natural language prompt rules fail as security boundaries and built **Human Identity Governance** with Keycloak. Now we tackle the other half of the identity equation: **cryptographically verifying the AI agents and workloads themselves**.

---

## Table of Contents
1. [Identity vs. Authorization: Drawing the Line Clearly](#1-identity-vs-authorization-drawing-the-line-clearly)
2. [The Problem SPIRE Solves in Multi-Agent AI Systems](#2-the-problem-spire-solves-in-multi-agent-ai-systems)
3. [SPIFFE & SPIRE: The Rulebook and The Runtime](#3-spiffe--spire-the-rulebook-and-the-runtime)
4. [Trust Domains, SPIFFE IDs, and Short-Lived SVIDs](#4-trust-domains-spiffe-ids-and-short-lived-svids)
5. [How SPIFFE & SPIRE Work: The 7-Step Attestation Lifecycle](#5-how-spiffe--spire-work-the-7-step-attestation-lifecycle)
   - [Why Attestation Happens at Two Levels](#why-attestation-happens-at-two-levels)
   - [How This Maps to Kubernetes](#how-this-maps-to-kubernetes)
6. [Workload Identity vs. Logical Agent Identity](#6-workload-identity-vs-logical-agent-identity)
7. [Hands-On Lab: Stopping Agent Impersonation with LangGraph, SPIRE, and Mutual TLS](#7-hands-on-lab-stopping-agent-impersonation-with-langgraph-spire-and-mutual-tls)
   - [Prerequisites & Architecture](#prerequisites--architecture)
   - [SPIRE Server & Agent Configuration](#spire-server--agent-configuration)
   - [Phase 1: Running in Insecure Mode (Why Self-Declared Names Fail)](#phase-1-running-in-insecure-mode-why-self-declared-names-fail)
   - [Phase 2: Enabling SPIRE Attestation & Mutual TLS (mTLS)](#phase-2-enabling-spire-attestation--mutual-tls-mtls)
   - [Testing the Attacker: Spoofed vs. Honest Requests](#testing-the-attacker-spoofed-vs-honest-requests)
8. [Production Hardening Checklist for Agent Identity](#8-production-hardening-checklist-for-agent-identity)
9. [What's Next: Authorization Governance with OpenFGA](#9-whats-next-authorization-governance-with-openfga)
10. [Conclusion](#10-conclusion)

---

## 1. Identity vs. Authorization: Drawing the Line Clearly

Before writing a single line of configuration, we need to establish a strict architectural boundary that trips up many engineering teams:

| Security Concern | Core Question | What It Does | Primary Tooling |
| :--- | :--- | :--- | :--- |
| **Authentication (Identity)** | *"Which workload or agent is making this request?"* | Cryptographically verifies *who* or *what* is connecting. | **SPIFFE / SPIRE** (for workloads & agents), **Keycloak** (for humans) |
| **Authorization (Permissions)** | *"What is this workload or agent allowed to do?"* | Evaluates policies to allow or deny access to APIs, tools, and data. | **OpenFGA**, **OPA**, **Cedar** |

**SPIFFE and SPIRE focus squarely on the first question: Identification and Authentication.**

Knowing *which* agent is calling an API does not automatically define what that agent is allowed to do. However, **reliable authorization is impossible without reliable authentication**. If a service cannot cryptographically trust the caller's identity, any access control rule built on top of it is theater.

---

## 2. The Problem SPIRE Solves in Multi-Agent AI Systems

Modern enterprise AI applications rarely consist of a single LLM call. Instead, a human prompt enters an orchestration layer that coordinates multiple specialized agents interacting with internal databases and external APIs.

Consider a production banking AI platform with four specialized agents:
* **Customer Support Agent:** Answers general account inquiries and FAQs.
* **Fraud Analysis Agent:** Inspects transaction anomalies and flags suspicious patterns.
* **Payment Agent:** Initiates money transfers via the internal **Payment Gateway API**.
* **Refund Agent:** Processes chargebacks and reversals via the **Refund API**.

![The Core Governance Problem in Multi-Agent AI Systems](images/multi_agent_identity_problem.jpg)

### The Core Governance Gap

When all of these agents communicate over an internal network, a critical security question emerges:

> **When a request hits the Payment API, how does the API *cryptographically know* that the caller is genuinely the Payment Agent—and not a compromised Customer Support Agent, a misconfigured script, or an attacker on the network?**

Without verifiable workload identity, teams typically fall into one of two dangerous traps:

1. **Self-Declared Names:** Passing `"agent_name": "payment-agent"` in an HTTP header or JSON payload. Any caller on the network can type `"payment-agent"` and impersonate it.
2. **Static Shared Secrets:** Baking long-lived API keys (`PAYMENT_API_KEY="sk_live_..."`) or database passwords into environment variables. If a container is compromised via prompt injection, a vulnerable dependency, or a container escape, the attacker steals the static secret and can replay it indefinitely from anywhere.

Without cryptographic agent identification, organizations cannot:
* **Enforce least-privilege boundaries** (ensuring only the Payment Agent can reach the Payment API while denying the Customer Support Agent).
* **Prevent lateral movement** when a low-privilege agent is compromised.
* **Produce trustworthy audit trails** that prove *which* agent actually triggered a financial transaction during an incident investigation.

---

## 3. SPIFFE & SPIRE: The Rulebook and The Runtime

To solve machine and agent identity at scale without static secrets, the Cloud Native Computing Foundation (CNCF) graduated two tightly coupled projects: **SPIFFE** and **SPIRE**.

![SPIFFE vs. SPIRE: The Rulebook and The Runtime](images/spiffe_vs_spire_architecture.jpg)

* **SPIFFE** (*Secure Production Identity Framework for Everyone*) is the **specification (the rulebook)**. It defines a universal standard for how software workloads are named (**SPIFFE IDs**), how those identities are cryptographically proven (**SVIDs**), how workloads fetch their identities (**the Workload API**), and how services verify peers (**Trust Bundles**).
* **SPIRE** (*SPIFFE Runtime Environment*) is the **production-ready implementation (the engine)** that brings those rules to life. It verifies nodes and workloads at runtime, mints cryptographic credentials, and automatically rotates them before they expire.

> **Not Just for AI:** While SPIFFE and SPIRE are an ideal fit for autonomous multi-agent systems, they are general-purpose workload identity standards widely used across Kubernetes clusters, cloud VMs, bare-metal servers, and traditional microservice architectures.

### Key Terminology at a Glance

| Term | Role in the Architecture |
| :--- | :--- |
| **SPIRE Server** | The central identity authority. Manages the trust domain, root signing keys, workload registration entries, and SVID issuance. |
| **SPIRE Agent** | A lightweight daemon running on every host/node where workloads run. It attests local workloads and serves them identities over a local Unix domain socket. |
| **Trust Domain** | The cryptographic security boundary (namespace) under which identities are issued and trusted. |
| **SPIFFE ID** | The stable, human-readable URI naming a workload (e.g., `spiffe://bank.internal/agent/payment`). |
| **SVID** | *SPIFFE Verifiable Identity Document* — the short-lived cryptographic credential (X.509 certificate or JWT) that proves a workload owns its SPIFFE ID. |
| **Node Attestation** | Verification performed by the **SPIRE Server** to prove that a physical/virtual node and its SPIRE Agent can be trusted. |
| **Workload Attestation** | Verification performed by the **SPIRE Agent** against the OS kernel or container runtime to prove a specific running process qualifies for a registered SPIFFE ID. |

---

## 4. Trust Domains, SPIFFE IDs, and Short-Lived SVIDs

Every workload identity in SPIFFE follows a standardized URI structure:

```text
spiffe://<trust-domain>/<workload-path>
```

For example: `spiffe://bank.internal/agent/payment`

![SPIFFE ID Anatomy & Trust Domain Security Boundaries](images/trust_domain_and_spiffe_id.jpg)

### Trust Domains as Hard Security Boundaries

A **Trust Domain** acts as an isolated cryptographic perimeter backed by its own root Certificate Authority (CA).

* Within `bank.internal`, the Payment Agent (`spiffe://bank.internal/agent/payment`), Fraud Agent (`spiffe://bank.internal/agent/fraud`), and Ledger Database (`spiffe://bank.internal/service/ledger-db`) share a common trust bundle and can cryptographically verify one another.
* Even if another organization (or a separate staging environment) defines an identical workload path—such as `spiffe://shop.internal/agent/payment`—its credentials are signed by a completely different root CA. By default, workloads in one trust domain **cannot** authenticate to workloads in another unless explicit trust-domain federation is configured.

### Why Short-Lived SVIDs Matter

SPIFFE deliberately separates the **lasting identifier** from the **temporary proof**:

* **The SPIFFE ID remains constant** (`spiffe://bank.internal/agent/payment`). Authorization policies and audit dashboards reference this stable URI.
* **The SVID is short-lived** (typically valid for minutes to a few hours) and is **automatically rotated** in the background by the local SPIRE Agent.

If an attacker manages to exfiltrate an agent's X.509-SVID from memory, the stolen credential expires rapidly on its own—eliminating the "forever-valid leaked API key" nightmare without requiring any human operator to manually rotate secrets across services.

---

## 5. How SPIFFE & SPIRE Work: The 7-Step Attestation Lifecycle

How does an AI agent obtain a cryptographic identity without ever holding a bootstrap password or static API key? Through a structured 7-step attestation pipeline:

![How SPIFFE & SPIRE Manage Workload Identities](images/spiffe_spire_attestation_flow.jpg)

| Step | Stage | What Happens Under the Hood |
| :-: | :--- | :--- |
| **1** | **Deploy the SPIRE Server** | Deployed first as the central trust authority. It initializes the trust domain (e.g., `bank.internal`), manages signing keys, and stores registration policies. |
| **2** | **Deploy SPIRE Agents to Nodes** | A SPIRE Agent is deployed onto every machine or cluster node where workloads run (in Kubernetes, as a `DaemonSet` on every worker node). |
| **3** | **Node Attestation** | When a SPIRE Agent connects, the SPIRE Server verifies the underlying node and agent using platform-rooted evidence (AWS/GCP/Azure instance identity documents, Kubernetes service account tokens, TPM hardware chips, or one-time join tokens). Only verified nodes become **Trusted Nodes**. |
| **4** | **Register Workload Identities** | Operators define **Registration Entries** on the SPIRE Server mapping measurable runtime properties (**selectors**) to SPIFFE IDs—for example: *IF `k8s:ns:ai-agents` AND `k8s:sa:payment-agent`, THEN issue `spiffe://bank.internal/agent/payment`*. |
| **5** | **Workload Starts & Calls Workload API** | The AI agent container starts up and connects to the local SPIRE Agent over a Unix domain socket (`/run/spire/sockets/agent.sock`). **It sends zero credentials.** |
| **6** | **Workload Attestation** | The SPIRE Agent queries the local OS kernel and container runtime (Linux PID, UID/GID, cgroups, Kubernetes Pod/Namespace/ServiceAccount) to verify *what* process is actually calling the socket, then checks those attributes against the server's registration entries. |
| **7** | **Issue & Rotate SVID** | If the workload matches a registration entry, the SPIRE Agent delivers a short-lived **X.509-SVID** (certificate + private key + trust bundle). The agent automatically renews and rotates it before expiration. |

### Why Attestation Happens at Two Levels

SPIRE refuses to trust either the host or the workload in isolation:
* **Node Attestation** answers: *"Is this machine and its SPIRE Agent genuinely part of our trusted infrastructure?"*
* **Workload Attestation** answers: *"Is this specific process running on that trusted node actually the Payment Agent—and not a rogue script running on the same server?"*

Combining both layers ensures that neither a rogue machine nor an unauthorized process on a legitimate machine can mint a valid SVID.

### How This Maps to Kubernetes

In a production Kubernetes cluster, this architecture integrates natively:
* The **SPIRE Server** runs as a `StatefulSet` in a dedicated `spire` namespace.
* **SPIRE Agents** run as a `DaemonSet` across every worker node, mounting the Workload API socket into agent Pods via a CSI driver.
* Registration entries use Kubernetes selectors (`k8s:ns`, `k8s:sa`, `k8s:pod-label`, `k8s:container-image`) instead of informal environment variables or IP addresses—giving every AI agent Pod a verifiable cryptographic identity even as Pods scale up, reschedule, and change IP addresses dynamically.

---

## 6. Workload Identity vs. Logical Agent Identity

There is one architectural nuance that every AI engineer must understand before deploying SPIRE:

> **A workload is a running software execution unit—such as an OS process, a Docker container, or a Kubernetes Pod. SPIRE natively assigns identities to *workloads*, NOT automatically to every logical AI agent living inside the same application process.**

![Workload Identity vs. Logical Agent Identity](images/workload_vs_logical_agent_identity.jpg)

### The Multi-Agent Single-Container Trap

Imagine a Python application built with LangGraph, CrewAI, or AutoGen that contains three logical agents inside a single container:
1. A **Search Agent**
2. A **Research Agent**
3. A **Writing Agent**

Because all three agents execute inside the **same Python process and container**, they share the exact same OS Process ID, Unix UID, and Kubernetes ServiceAccount. When SPIRE attests that container, it issues **one shared SVID** (e.g., `spiffe://ai.internal/workload/multi-agent-app`).

Downstream APIs and audit logs therefore **cannot distinguish** whether the Search Agent, the Research Agent, or the Writing Agent made a specific request.

### The Architectural Solution: Isolate by Privilege Boundary

When you split those agents into **separate containers or Kubernetes Pods**, each container becomes an independent workload that receives its own dedicated SPIFFE ID:
* `spiffe://ai.internal/agent/search`
* `spiffe://ai.internal/agent/research`
* `spiffe://ai.internal/agent/writing`

**Key Takeaway:** *How you decompose your multi-agent system into workloads directly determines the granularity of your cryptographic identity governance.* As a best practice, isolate agents with different tool access or privilege levels (especially agents touching payments, production databases, or external write APIs) into dedicated workloads with their own SPIFFE IDs.

---

## 7. Hands-On Lab: Stopping Agent Impersonation with LangGraph, SPIRE, and Mutual TLS

To see every concept above in action—from kernel-level attestation to stopping a live impersonation attack—we will walk through the open-source reference implementation:

👉 **Reference Repository:** [data-guru0/SPIFEE-SPIRE-Agent-Identity-Governance](https://github.com/data-guru0/SPIFEE-SPIRE-Agent-Identity-Governance.git)

![Hands-On Lab: Stopping Agent Impersonation with SPIFFE/SPIRE & mTLS](images/hands_on_mtls_demo_architecture.jpg)

### Prerequisites & Architecture

You only need two things to run this entire lab locally:
1. **Docker Desktop** (running locally to orchestrate the agent containers and SPIRE components).
2. **A free Groq API key** placed in a `.env` file (`GROQ_API_KEY=...`) so the API key is never hardcoded into source code.

> **Important Distinction (and How Part 5 Eliminates `.env` Completely):** The Groq API key powers LLM reasoning inside the LangGraph agents (`orchestrator` and `research-agent`), whereas SPIFFE and SPIRE exclusively handle **workload identity and mTLS** between internal services. Keeping `GROQ_API_KEY` in a local `.env` file is convenient for this Part 2 classroom lab—in [**Part 5 (HashiCorp Vault)**](../05-secrets-governance-hashicorp-vault/README.md), we eliminate `.env` API keys altogether so agents fetch every external secret dynamically from Vault using their verified identity!

#### One Container Image, Four Distinct Workloads

One of the cleverest design choices in this repository's `docker-compose.yml` is that **all four application containers are built from the exact same Docker image (`spiffe-demo-app`)**. Identity does not come from code or environment variables—it comes purely from the Linux kernel reporting each container's **Unix UID** to the local SPIRE Agent:

| Service Container | Unix UID | Assigned SPIFFE ID | Role in the Lab |
| :--- | :---: | :--- | :--- |
| `orchestrator` | `1001` | `spiffe://ai-governance.demo/agent/orchestrator` | 3-node **LangGraph** workflow (`plan -> research -> answer`) that delegates research tasks. |
| `research-agent` | `1002` | `spiffe://ai-governance.demo/agent/research` | Legitimate worker agent. Accepts tasks *only* from `orchestrator`, queries `search-tool`, and summarizes via Groq. |
| `search-tool` | `1003` | `spiffe://ai-governance.demo/service/search-tool` | Protected internal knowledge service holding AI governance documents. |
| `fake-agent` | `1004` | `spiffe://ai-governance.demo/agent/fake` | An attacker workload running on the same host that attempts to impersonate `research-agent`. |

Clone the repository and configure your environment:

```bash
git clone https://github.com/data-guru0/SPIFEE-SPIRE-Agent-Identity-Governance.git
cd SPIFEE-SPIRE-Agent-Identity-Governance
cp .env.example .env
# Edit .env and add your GROQ_API_KEY
```

---

### SPIRE Server & Agent Configuration

Before launching SPIRE, inspect the two configuration files in `spire/`.

**1. SPIRE Server (`spire/server.conf`):**
Defines the bind address (`0.0.0.0:8081`), the trust domain (`ai-governance.demo`), logging verbosity (`INFO`), SVID lifetimes, and the `join_token` Node Attestor:

```hcl
server {
  bind_address = "0.0.0.0"
  bind_port = "8081"
  trust_domain = "ai-governance.demo"
  data_dir = "/opt/spire/data/server"
  log_level = "INFO"
  ca_ttl = "168h"
  default_x509_svid_ttl = "24h"
}

plugins {
  DataStore "sql" {
    plugin_data {
      database_type = "sqlite3"
      connection_string = "/opt/spire/data/server/datastore.sqlite3"
    }
  }
  NodeAttestor "join_token" {
    plugin_data {}
  }
  KeyManager "disk" {
    plugin_data {
      keys_path = "/opt/spire/data/server/keys.json"
    }
  }
}
```

**2. SPIRE Agent (`spire/agent.conf`):**
Connects to `spire-server:8081`, exposes the Workload API at `/run/spire/sockets/agent.sock`, and enables the `unix` Workload Attestor so the agent asks the Linux kernel for the calling process's UID:

```hcl
agent {
  data_dir = "/opt/spire/data/agent"
  log_level = "INFO"
  server_address = "spire-server"
  server_port = "8081"
  trust_domain = "ai-governance.demo"
  socket_path = "/run/spire/sockets/agent.sock"
  insecure_bootstrap = true
}

plugins {
  NodeAttestor "join_token" {
    plugin_data {}
  }
  KeyManager "memory" {
    plugin_data {}
  }
  WorkloadAttestor "unix" {
    plugin_data {}
  }
}
```

> **Teaching Note on `insecure_bootstrap = true`:** In this local classroom lab, `insecure_bootstrap` lets the SPIRE Agent bootstrap its initial trust bundle without pre-distributing the server's root CA file. **Never use `insecure_bootstrap = true` in production**—always supply a verified `trust_bundle_path`.

---

### Phase 1: Running in Insecure Mode (Why Self-Declared Names Fail)

First, start the agent services *without* SPIRE. Both `search-tool` (`:8080`) and `research-agent` (`:9080`) open plain HTTP listeners:

```bash
docker compose up -d --build search-tool research-agent
```

Run the legitimate LangGraph `orchestrator` in insecure mode:

```bash
docker compose run --rm orchestrator --insecure "Why do AI agents need verifiable identities?"
```

Everything works: `orchestrator` plans a query, calls `research-agent` over HTTP `:9080`, which calls `search-tool` over HTTP `:8080` with `{"agent_name": "research-agent"}`.

Now unleash the **`fake-agent`** in insecure mode:

```bash
docker compose run --rm fake-agent --insecure
```

**What happens?** Look at `app/search_tool.py` in Phase 1:

```python
ALLOWED_NAMES = {"research-agent"}

# On the insecure HTTP endpoint, peer_id is None:
if claimed not in ALLOWED_NAMES:
    return deny(f"name '{claimed}' not in allowlist")
return 200, {"results": search(body.get("query", ""))}
```

Because `fake-agent` simply puts `"agent_name": "research-agent"` in its JSON body, **`search-tool` accepts the request (`200 OK`) and hands over protected documents!** Self-declared names provide zero security.

---

### Phase 2: Enabling SPIRE Attestation & Mutual TLS (mTLS)

Now let's bring up SPIRE and register all four workloads using the helper script `spire_setup.py`:

```bash
# 1. Start SPIRE Server, generate a one-time join token, and attest the SPIRE Agent (Node Attestation)
python spire_setup.py start

# 2. Register selectors mapping each container's Linux UID -> its SPIFFE ID
python spire_setup.py register

# 3. Inspect the attested node and all registration entries
python spire_setup.py show
```

Notice two crucial details in `docker-compose.yml` and `spire_setup.py`:
* **`pid: host`** on `spire-agent` allows the SPIRE Agent to see workload processes across containers on the host so the kernel can attest their real UIDs.
* Each registration entry binds a kernel-verified selector (`-selector unix:uid:1002`) to a specific SPIFFE ID (`-spiffeID spiffe://ai-governance.demo/agent/research`).

#### How Mutual TLS (mTLS) Closes the Loop

As soon as the workloads are registered, `app/common.py` automatically:
1. Calls `spire-agent api fetch x509 -socketPath /run/spire/sockets/agent.sock -write /tmp/svid` with **zero passwords or API keys**.
2. Receives the workload's **X.509-SVID** (`svid.0.pem`), private key (`svid.0.key`), and trust bundle (`bundle.0.pem`).
3. **Shuts down the plain HTTP listener (`:8080` / `:9080`)** — because leaving an unauthenticated port open alongside mTLS would let attackers simply bypass identity checks!
4. Opens a strict **Mutual TLS (mTLS)** listener (`:8443` / `:9443`) where **both client and server present their SVIDs** and verify each other's SPIFFE ID from the certificate's **URI Subject Alternative Name (SAN)**:

```python
def peer_spiffe_id(sock):
    """Extract the cryptographically verified SPIFFE ID from the peer's X.509 certificate."""
    san = sock.getpeercert().get("subjectAltName", ())
    return next((v for k, v in san if k == "URI"), None)
```

Now run the legitimate LangGraph `orchestrator` over mTLS (no `--insecure` flag):

```bash
docker compose run --rm orchestrator "Why do AI agents need verifiable identities?"
```

In the logs (`docker compose logs -f search-tool research-agent`), you will see every hop mutually verified:
1. `orchestrator` verifies the server really is `spiffe://ai-governance.demo/agent/research`, and `research-agent` verifies the caller really is `spiffe://ai-governance.demo/agent/orchestrator`.
2. `research-agent` verifies the server really is `spiffe://ai-governance.demo/service/search-tool`, and `search-tool` verifies the caller really is `spiffe://ai-governance.demo/agent/research`.

---

### Testing the Attacker: Spoofed vs. Honest Requests

Now let's test **`fake-agent`** against the mTLS-protected `search-tool` in two ways:

#### Attack 1: Impersonation (Spoofing `research-agent`)

```bash
docker compose run --rm fake-agent
```

`fake-agent` fetches its own SVID from SPIRE—because its container runs as UID `1004`, SPIRE refuses to give it the Research Agent's identity and only issues `spiffe://ai-governance.demo/agent/fake`. When `fake-agent` sends `{"agent_name": "research-agent"}` over mTLS, `search-tool` compares the claimed name against the cryptographically verified `peer_id` from the TLS handshake:

* **Claimed:** `research-agent`
* **Verified SPIFFE ID:** `spiffe://ai-governance.demo/agent/fake`
* **Result:** **`403 DENIED`** — *Identity verification/mapping FAILED!*

#### Attack 2: Being Honest (`--honest`)

What if `fake-agent` stops lying and honestly claims `"agent_name": "fake-agent"`?

```bash
docker compose run --rm fake-agent --honest
```

* **Step 1 — Authentication (SPIFFE/SPIRE):** Passes! The claimed name (`fake-agent`) matches the verified SVID (`spiffe://ai-governance.demo/agent/fake`).
* **Step 2 — Authorization (Policy Check):** **`403 DENIED`** — *Policy: `spiffe://ai-governance.demo/agent/fake` is not allowed to use the Search Tool!*

This single experiment makes the boundary between **Authentication** and **Authorization** crystal clear: SPIRE cryptographically proved *who* `fake-agent` is, and the policy layer used that verified identity to deny access.

When finished, clean up the lab containers and volumes:

```bash
python spire_setup.py reset
```

---

## 8. Production Hardening Checklist for Agent Identity

Before moving from a local Docker lab to a production Kubernetes or cloud deployment, harden your SPIFFE/SPIRE architecture against this checklist:

| Checkpoint | Lab Setting | Production Requirement |
| :--- | :--- | :--- |
| **1. Node Attestor** | `join_token` (manual one-time token) | Use platform-rooted attestors: `k8s_psat`, `aws_iid`, `gcp_iit`, `azure_msi`, or hardware TPM. |
| **2. Agent Bootstrap** | `insecure_bootstrap = true` | Disable `insecure_bootstrap`; distribute the verified root CA bundle via `trust_bundle_path`. |
| **3. SVID Lifetime** | `default_x509_svid_ttl = "24h"` | Tighten SVID TTLs to **15–60 minutes** (or shorter for high-risk financial/data agents) with automatic rotation. |
| **4. Workload Isolation** | Separate Docker containers by UID | Run distinct privilege-tier agents in separate Kubernetes Pods with dedicated `ServiceAccount`s and `k8s` selectors. |
| **5. Zero Plaintext Fallback** | Insecure port shut down after SVID fetch | Never open unauthenticated HTTP ports in production; enforce mTLS from startup (fail closed if SPIRE is unreachable). |
| **6. Trust Domain Segmentation** | Single `ai-governance.demo` domain | Separate `dev`, `staging`, and `prod` into distinct trust domains so staging agents can never authenticate to production APIs. |
| **7. Cryptographic Audit Logs** | Console logs | Stream the verified `peer_spiffe_id` (never self-declared names) to an immutable SIEM / WORM audit pipeline. |
| **8. Externalized Authorization** | 1-line Python allowlist (`ALLOWED_IDS`) | Replace hardcoded allowlists with a dedicated, fine-grained authorization engine (see Section 9). |

---

## 9. What's Next: Authorization Governance with OpenFGA

Look closely at line 20 of `app/search_tool.py` in our hands-on lab:

```python
# One-line allowlist on purpose; OpenFGA / OPA / Cedar replace this later in the series.
ALLOWED_IDS = {ID["research"]}
```

That single line works for a 4-container demo—but it breaks down immediately in a real enterprise:
* What if you have **50 AI agents** and **200 internal tools, databases, and document repositories**?
* What if the Research Agent is allowed to read *Finance Q3 Reports* **only when acting on behalf of a human user in the Finance group**?
* What if a document's owner revokes access to a folder, and every agent working on that folder must lose access **instantly** without redeploying code?

Hardcoding `ALLOWED_IDS` inside every microservice becomes unmaintainable. You need a dedicated **Authorization Governance** layer.

### Continue the Series — Article 03: Fine-Grained Authorization with OpenFGA

Ready to replace hardcoded allowlists with fine-grained, Relationship-Based Access Control (ReBAC)? Read the next article in the series:

👉 [**Article 03: Authorization Governance with OpenFGA — Relationship-Based Access Control (ReBAC) for Humans and AI Agents**](../03-authorization-governance-openfga/README.md)

* **Authentication + Authorization Together:** SPIFFE/SPIRE proves *which* agent is calling (`spiffe://bank.internal/agent/research`), Keycloak proves *which* human initiated the request, and **OpenFGA** checks *both* before granting access.
* **Relationship Tuples & Exclusions:** Modeling `(subject, relation, object)` tuples, Maker-Checker Separation of Duties (`but not`), and runtime transaction caps (`with within_limit`).
* **Day-2 Governance:** Auditing via `list-users`/`list-objects`, catching orphaned JML access, emergency kill switches, and testing authorization models like code (`fga model test`).

---

## 10. Conclusion

Autonomous AI agents cannot be governed on the honor system. Self-declared agent names can be spoofed in one line of JSON, and static API keys turn a single prompt injection or container breach into a permanent security compromise.

By adopting **SPIFFE and SPIRE** for Agent Identity Governance, you establish a rock-solid zero-trust foundation:
* **SPIFFE** gives every workload a universal identity format (`SPIFFE ID`) and cryptographic proof (`SVID`).
* **SPIRE** verifies both the host (**Node Attestation**) and the running process (**Workload Attestation**) before issuing and automatically rotating short-lived credentials.
* **Isolating agents into dedicated workloads** ensures downstream APIs and audit logs know *exactly* which agent acted.
* **Mutual TLS (mTLS)** guarantees that neither spoofed agents nor rogue services can impersonate trusted components.

With **Human Identity (Keycloak)** and **Agent Identity (SPIFFE/SPIRE)** cryptographically established, every downstream governance layer in this series now has an unforgeable identity foundation:
* [**Part 3 (OpenFGA)**](../03-authorization-governance-openfga/README.md) binds `user:<human>` + `agent:<spiffe-workload>` to specific cases and documents.
* [**Part 4 (OPA + Envoy)**](../04-policy-governance-opa/README.md) maps each attested agent identity into a central AI Agent Inventory with tool allowlists and risk rules.
* [**Part 5 (HashiCorp Vault)**](../05-secrets-governance-hashicorp-vault/README.md) issues each agent its own least-privilege API keys and 2-minute PostgreSQL leases.

---

[**← Previous: Part 1 — Human Identity Governance (Keycloak)**](../01-ai-and-identity-governance/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 3 — Authorization Governance (OpenFGA) →**](../03-authorization-governance-openfga/README.md)

*Written by Lokesh Repaka. Built with insights from enterprise AI governance architectures, SPIFFE/SPIRE zero-trust workload identity, and LangGraph multi-agent systems.*
