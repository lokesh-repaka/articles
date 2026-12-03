# Data Governance for AI with OpenMetadata: Cataloging, PII Classification, Data Quality, Lineage, and Data Products

*Part 6 of the Enterprise AI Governance Series: turning scattered, untrusted databases into a searchable, classified, quality-tested, lineage-tracked foundation for enterprise AI pipelines—with a hands-on NexaBank walkthrough across Customer, Transaction, and Analytics databases.*

![Data Governance for AI with OpenMetadata](images/cover_data_governance_openmetadata.jpg)

> **📚 Enterprise AI Governance Series (Part 6 of 9):**  
> [01. Human Identity (Keycloak)](../01-ai-and-identity-governance/README.md) · [02. Agent Identity (SPIFFE/SPIRE)](../02-agent-identity-governance-spiffe-spire/README.md) · [03. Authorization (OpenFGA)](../03-authorization-governance-openfga/README.md) · [04. Policy Governance (OPA + Envoy)](../04-policy-governance-opa/README.md) · [05. Secrets Governance (Vault)](../05-secrets-governance-hashicorp-vault/README.md) · **06. Data Governance (OpenMetadata)** *(You are here)* · [07. Model Governance (MLflow + LiteLLM)](../07-model-governance-mlflow-litellm/README.md) · [08. Prompt Governance](../08-prompt-governance/README.md) · [09. Runtime & Cost Governance](../09-agent-runtime-governance/README.md)
>
> **Series Context:** Across Parts [**01**](../01-ai-and-identity-governance/README.md)–[**05**](../05-secrets-governance-hashicorp-vault/README.md), we secured **human identity (Keycloak)**, **agent workload identity (SPIFFE/SPIRE)**, **fine-grained authorization (OpenFGA)**, **policy enforcement (OPA + Envoy)**, and **secrets governance (HashiCorp Vault)**. Yet even the best-secured AI agent will hallucinate, misclassify risk, or leak PII if it consumes undocumented, unverified, or corrupted tables. Here in **Part 6**, we govern the **data foundation itself** using **OpenMetadata**—before governing the **LLM & prompt replacement lifecycle** in [**Part 7**](../07-model-governance-mlflow-litellm/README.md).

---

## Table of Contents
1. [Life Without Data Governance: Why Fragmented Databases Break AI](#1-life-without-data-governance-why-fragmented-databases-break-ai)
2. [Connecting Databases, The 5 Ingestion Agents, Catalog & FQN](#2-connecting-databases-the-5-ingestion-agents-catalog--fqn)
   - [Services vs. Connectors & Schema Exclusions](#services-vs-connectors--schema-exclusions)
   - [The 5 Automated Ingestion Agents](#the-5-automated-ingestion-agents)
   - [Data Catalog, Data Discovery & Fully Qualified Names (FQN)](#data-catalog-data-discovery--fully-qualified-names-fqn)
3. [Descriptions, Business Glossaries, Tags & Policy Integration](#3-descriptions-business-glossaries-tags--policy-integration)
   - [Descriptions vs. Business Glossaries](#descriptions-vs-business-glossaries)
   - [Tier Tags, Custom Classifications & Feeding OPA](#tier-tags-custom-classifications--feeding-opa)
4. [Automated PII Scanning, Data Profiling, Quality Tests & Lineage](#4-automated-pii-scanning-data-profiling-quality-tests--lineage)
   - [Auto-Classification, Profiling & Observability](#auto-classification-profiling--observability)
   - [Data Quality Tests & Incident Management](#data-quality-tests--incident-management)
   - [End-to-End Data Lineage](#end-to-end-data-lineage)
5. [Data Domains, Data Products, Ownership & Layered Access Control](#5-data-domains-data-products-ownership--layered-access-control)
   - [Data Domains & Data Products (The Shopping Mall Analogy)](#data-domains--data-products-the-shopping-mall-analogy)
   - [Users, Teams, Groups, Bots & Asset Ownership](#users-teams-groups-bots--asset-ownership)
   - [OpenMetadata Policies vs. Underlying Database Security](#openmetadata-policies-vs-underlying-database-security)
   - [Usage Percentiles, Collaboration & Scheduled Governance](#usage-percentiles-collaboration--scheduled-governance)
6. [Hands-On Lab: Governing NexaBank's Three Databases with OpenMetadata](#6-hands-on-lab-governing-nexabanks-three-databases-with-openmetadata)
7. [Production Data Governance Checklist for AI Systems](#7-production-data-governance-checklist-for-ai-systems)
8. [Conclusion: The Complete 6-Layer Enterprise AI Governance Stack](#8-conclusion-the-complete-6-layer-enterprise-ai-governance-stack)
   - [Putting It All Together: Life of a Single Governed AI Request](#putting-it-all-together-life-of-a-single-governed-ai-request)

---

## 1. Life Without Data Governance: Why Fragmented Databases Break AI

Consider three people working across NexaBank's data ecosystem:
* **Priya Sharma (Data Platform Team):** Manages database infrastructure and pipelines.
* **Maria Lopez (Customer Data Team):** Owns customer records and data quality.
* **David Shen (Risk Analytics Team):** Builds fraud models and risk reports.

Without a centralized data governance platform, answering a simple executive question like *"What does our customer schema look like, and which tables contain PII?"* becomes a slow manual scramble: find the right database, hunt down server hosts and credentials, log into each database individually (e.g., via Adminer), inspect tables by hand, and repeat the exact same work for every new request.

Worse still for AI systems: when a fraud model or AI copilot pulls from uncataloged tables, nobody knows whether a column contains raw national IDs, whether negative transaction amounts are silently corrupting training features, or which team owns the broken pipeline.

**OpenMetadata** solves this by creating a single, open-source, unified metadata platform—backed internally by **PostgreSQL** (application & metadata store), **Elasticsearch** (instant search & indexing), and **Airflow** (scheduled ingestion workflows).

---

## 2. Connecting Databases, The 5 Ingestion Agents, Catalog & FQN

![OpenMetadata Ingestion, Catalog & Discovery](images/openmetadata_ingestion_and_catalog.jpg)

### Services vs. Connectors & Schema Exclusions

OpenMetadata separates *what* you catalog from *how* you connect to it:
* **Service:** The specific database or data source being cataloged (e.g., `customers_db`, `transactions_db`, `analytics_db`). Even when all three run PostgreSQL, each is registered as its own Service.
* **Connector:** The integration plugin OpenMetadata uses to talk to that technology. OpenMetadata ships with **90+ connectors** (PostgreSQL, Snowflake, MySQL, BigQuery, SQLite, Kafka, dbt, and more).

When adding a database service:
1. Connect using a dedicated **read-only ingestion account** (`om_reader`).
2. Configure **schema exclusions** (such as `information_schema` or unused system schemas) so the catalog stays clean and focused.
3. Always run **Test Connection** to verify network reachability and credentials before scheduling ingestion.

### The 5 Automated Ingestion Agents

Rather than asking engineers to document tables manually, OpenMetadata automates metadata collection using five specialized agents (orchestrated via Airflow on daily, weekly, or monthly schedules):

| Agent | Metadata Type | What It Collects |
| :--- | :--- | :--- |
| **Metadata Agent** | Technical | Database schemas, tables, column names, and data types. |
| **Usage Agent** | Operational | Query frequency and relative usage percentiles across tables. |
| **Lineage Agent** | Technical | Upstream and downstream relationships showing how data flows across assets. |
| **Profiler Agent** | Operational | Row counts, column counts, min/max values, null percentages, and duplicates. |
| **Auto-Classification Agent** | Governance / Sensitivity | Automatically scans column names and sample data to flag potential **PII**. |

### Data Catalog, Data Discovery & Fully Qualified Names (FQN)

* **Data Catalog vs. Data Discovery (The Restaurant Analogy):** A **Data Catalog** is the restaurant *menu*—a centralized overview of every database, schema, table, and column available. **Data Discovery** is finding the exact dish you need on that menu without walking into the kitchen (logging into raw databases).
* **Fully Qualified Name (FQN):** Every cataloged asset receives a unique hierarchical address from service down to individual column:

```text
Service → Database → Schema → Table → Column
Example: customers_db.public.customers.national_id
```

FQNs eliminate ambiguity across teams, automated quality tests, and downstream policy engines.

---

## 3. Descriptions, Business Glossaries, Tags & Policy Integration

![Glossaries, PII Tagging, Quality Tests & Lineage](images/classification_quality_and_lineage.jpg)

### Descriptions vs. Business Glossaries

Both descriptions and glossaries clarify what data means, but they solve different problems:

* **Descriptions** document one specific table or column (e.g., explaining what `card_number` stores). However, if three teams independently write descriptions for similar columns, definitions quickly diverge.
* **Business Glossaries** centralize **shared, reusable business terms**—complete with standardized definitions, synonyms, linked data assets, and a **review & approval workflow** so changes to critical terms are vetted before taking effect across the organization.

In practice, use both together: give each column a concise asset-specific description *and* link it to its approved Glossary term.

### Tier Tags, Custom Classifications & Feeding OPA

**Tags** attach structured governance labels to tables and columns:
* **Tier Tags (`Tier 1` → `Tier 5`):** Communicate business criticality, where **Tier 1** marks mission-critical assets and **Tier 5** marks low-priority data.
* **Custom Classification Tags:** Reflect your organization's handling levels—such as `public`, `internal`, `confidential`, or `PII`.

> **Bridging Data Governance to Policy Governance (OPA):** Tags do **not** enforce security by themselves—they supply critical **classification context** to your policy layer. When a Fraud AI Agent requests access to a table, **OpenMetadata** supplies the asset's tags (`PII`, `Tier 1`, `confidential`), and **Open Policy Agent (OPA)** evaluates those tags against organizational rules to allow or deny the query!

---

## 4. Automated PII Scanning, Data Profiling, Quality Tests & Lineage

### Auto-Classification, Profiling & Observability

Manually tagging PII across hundreds of tables does not scale. OpenMetadata's **Auto-Classification Agent** scans databases and flags columns likely containing sensitive data (names, mobile numbers, emails, birth dates, national IDs) as a starting point for human governance review.

Meanwhile, the **Profiler Agent** powers **Data Observability** by tracking row counts, null counts, duplicates, and min/max ranges. In NexaBank's synthetic datasets, profiling immediately surfaces deliberate anomalies—such as **missing customer emails**, **duplicate customer records**, **negative transaction amounts**, and **invalid currency values**—before they silently poison an AI model.

### Data Quality Tests & Incident Management

Profiling spots anomalies; **Data Quality Tests** turn expectations into repeatable assertions (for example, asserting that transaction amounts fall within a valid positive range or that critical columns have zero nulls).

When a quality test fails, OpenMetadata automatically opens an **Incident** that can be assigned directly to the responsible team member (such as Maria Lopez on the Customer Data team) for investigation and resolution—creating clear accountability from detection to fix.

### End-to-End Data Lineage

**Data Lineage** visualizes where data comes from, how it transforms, and which downstream reports or AI features depend on it. Reading an OpenMetadata lineage graph left-to-right:
* **Left (Upstream):** Source tables feeding the dataset (`stg_customer` + `stg_transaction`).
* **Center (Selected Asset):** The table under inspection (`marts.risk_score`).
* **Right (Downstream):** Consumers that break if the schema or quality degrades (`risk_reports` and `marts.fraud_training_features`).

Before modifying any source schema—or when investigating why a fraud model's predictions drifted—lineage gives engineers instant root-cause and impact visibility.

---

## 5. Data Domains, Data Products, Ownership & Layered Access Control

![Domains, Data Products, Access & Collaboration](images/domains_products_access_and_collaboration.jpg)

### Data Domains & Data Products (The Shopping Mall Analogy)

When a new fraud analyst joins NexaBank, browsing hundreds of raw tables is overwhelming. OpenMetadata organizes assets into two consumer-friendly layers:
* **Data Domain** *(the shopping mall department, e.g., Bakery or Risk)*: A broad organizational boundary grouping related data assets. Domains can be **Source-aligned** (by origin system), **Consumer-aligned** (by business need—ideal for analytics and AI teams), or **Aggregate** (spanning multiple areas).
* **Data Product** *(the curated item inside that department, e.g., Fraud Model Training)*: A purpose-built bundle containing *only* the curated tables needed for one specific business or ML use case.

### Users, Teams, Groups, Bots & Asset Ownership

OpenMetadata distinguishes three identity types—**Admins** (full platform control), **Users** (human team members), and **Bots** (non-human identities for automated ingestion/integrations)—and organizes people into a clear hierarchy:
* **Business Units, Divisions, and Departments** model your corporate org chart.
* **Groups** are the actual leaf containers that hold users (e.g., `Data Platform`, `Customer Data`, `Risk Analytics`).
* **Asset Ownership** binds every database, table, and Data Product to an accountable team so everyone knows *who* maintains the data and resolves incidents.

### OpenMetadata Policies vs. Underlying Database Security

> **Critical Security Boundary:** OpenMetadata roles and policies (such as giving an intern read-only access while allowing a manager to delete metadata) control access **inside the OpenMetadata UI only**. Restricting a table in OpenMetadata does **not** prevent a user from querying that table directly in PostgreSQL!

Always enforce **layered security**: use OpenMetadata policies for catalog governance, and protect the underlying databases with **PostgreSQL Row-Level Security (RLS)**, database grants, **OpenFGA**, and **HashiCorp Vault dynamic credentials**.

### Usage Percentiles, Collaboration & Scheduled Governance

Data governance is ultimately a **social practice**. Beyond technical controls, OpenMetadata brings teams together through:
* **Usage Percentiles:** Running the Usage Agent against busy databases (like `analytics_db`) reveals relative table popularity—for instance, showing a table at the **33rd percentile** of query activity compared to peer tables.
* **Activity Feeds, Announcements & Tasks:** Posting maintenance announcements, starting threaded conversations on specific tables, reacting to updates, and assigning governance tasks/workflows.
* **Automated Schedules:** Scheduling metadata, profiler, usage, and auto-classification agents **daily, weekly, or monthly** so governance stays current automatically.

---

## 6. Hands-On Lab: Governing NexaBank's Three Databases with OpenMetadata

Run the complete local lab from the companion repository:

👉 **Reference Repository:** [data-guru0/OpenMetadata-for-Data-Governance](https://github.com/data-guru0/OpenMetadata-for-Data-Governance)

### Prerequisites & The Three Course Databases

* **Docker Desktop** running with **≥ 8 GB RAM**, **4 CPUs**, and **~15 GB free disk space**.
* Starting the stack automatically seeds three realistic PostgreSQL databases containing intentional quality defects for hands-on discovery:

| Database Service | Host / Port | Contents | Intentional Quality Issues |
| :--- | :--- | :--- | :--- |
| **`customers_db`** | `nexabank-customers-db:5432` (host `5433`) | ~2,000 synthetic customers (name, mobile, email, DOB, national ID) | Missing emails, duplicate customer records |
| **`transactions_db`** | `nexabank-transactions-db:5432` (host `5434`) | ~3,000 bank accounts & ~45,000 transactions | Negative transaction amounts, invalid currency codes |
| **`analytics_db`** | `nexabank-analytics-db:5432` (host `5435`) | Staging copies (`stg_*`) + marts (`risk_scores`, `fraud_training_features` — 45,045 rows) | Downstream dependency chain for lineage & usage percentiles |

### Quick Start

```bash
git clone https://github.com/data-guru0/OpenMetadata-for-Data-Governance.git
cd OpenMetadata-for-Data-Governance

# Start OpenMetadata 2.0.5, Airflow, Elasticsearch, Adminer & the 3 NexaBank Postgres DBs
docker compose up -d --build
```

Once migrations complete, open:
* **Adminer (`http://localhost:8081`):** Experience "life without governance" by logging into each database separately.
* **OpenMetadata UI (`http://localhost:8585`, `admin@open-metadata.org` / `admin`):**
  1. Add `customers_db`, `transactions_db`, and `analytics_db` as three PostgreSQL services using `om_reader` / `om_reader_pw`, excluding `information_schema`, and test each connection.
  2. Run the **Metadata**, **Profiler**, **Auto-Classification**, **Lineage**, and **Usage** agents (via Airflow at `http://localhost:8082`).
  3. Create the **Data Platform**, **Customer Data**, and **Risk Analytics** teams, add Priya, Maria, and David, and assign asset ownership.
  4. Define **Glossary terms**, apply **Tier 1–5** and **custom classification tags**, write **Data Quality tests** (catching negative transaction amounts and logging an assignable Incident), inspect the **`risk_score` lineage graph**, and package curated fraud tables into a **Consumer-Aligned Data Product**.

---

## 7. Production Data Governance Checklist for AI Systems

| Checkpoint | Requirement | Status |
| :--- | :--- | :-: |
| **1. Read-Only Ingestion** | Connect OpenMetadata using a dedicated least-privilege read-only user (`om_reader`) with schema exclusions. | [ ] |
| **2. Automated Schedules** | Schedule Metadata, Profiler, Usage, Lineage, and Auto-Classification agents (daily/weekly) via Airflow. | [ ] |
| **3. Mandatory Ownership** | Every Tier 1/Tier 2 table and AI training dataset has an assigned owning Group/Team. | [ ] |
| **4. Approved Business Glossary** | Shared financial & AI terms are governed via Glossary review/approval workflows rather than ad-hoc column notes. | [ ] |
| **5. PII Tagging → OPA Gate** | Auto-classified PII columns are human-verified and fed as live context into OPA policies gating AI agent access. | [ ] |
| **6. Quality Gates & Incidents** | Automated range/null/uniqueness tests guard ML feature tables, routing failures directly to assigned owners. | [ ] |
| **7. End-to-End Lineage** | Every AI training dataset and RAG source traces cleanly back to upstream source tables for impact analysis. | [ ] |
| **8. Layered DB Security** | OpenMetadata UI policies are paired with real database RLS, grants, OpenFGA, and Vault dynamic credentials. | [ ] |

---

## 8. Conclusion: The Complete 6-Layer Enterprise AI Governance Stack

With **Part 6**, we have completed an end-to-end, defense-in-depth blueprint for **Enterprise AI Governance** across NexaBank:

| Layer | Technology | Core Governance Question Answered |
| :--- | :--- | :--- |
| **1. Human Identity** ([Part 1](../01-ai-and-identity-governance/README.md)) | **Keycloak** | *Who is the human user, and what corporate groups/roles do they hold?* |
| **2. Agent Identity** ([Part 2](../02-agent-identity-governance-spiffe-spire/README.md)) | **SPIFFE / SPIRE** | *Which containerized AI agent is cryptographically calling this service?* |
| **3. Authorization** ([Part 3](../03-authorization-governance-openfga/README.md)) | **OpenFGA (ReBAC)** | *Are BOTH this human and this agent permitted to touch this specific resource?* |
| **4. Policy Governance** ([Part 4](../04-policy-governance-opa/README.md)) | **OPA + Envoy Proxy** | *Does this specific tool call obey business limits, risk thresholds, and approval rules?* |
| **5. Secrets Governance** ([Part 5](../05-secrets-governance-hashicorp-vault/README.md)) | **HashiCorp Vault** | *How are API keys, dynamic DB leases, and PII encryption keys securely issued & rotated?* |
| **6. Data Governance** *(This Article)* | **OpenMetadata** | *Where did this data come from, who owns it, is it PII-classified, and is its quality trustworthy for AI?* |

### Putting It All Together: Life of a Single Governed AI Request

To see how tightly these six open-source pillars interlock, trace what happens when **Anita Rao** asks NexaBank's AI Copilot to investigate a flagged account and execute an approved vendor transfer:

1. **Trusted Data Foundation ([OpenMetadata — Part 6](README.md)):** Before any agent runs, OpenMetadata has already cataloged `customers_db`, `transactions_db`, and `analytics_db`, verified positive transaction quality assertions, traced lineage into `marts.risk_score`, and tagged `customers.national_id` and beneficiary accounts as `PII` / `Tier 1`.
2. **Human Authentication ([Keycloak — Part 1](../01-ai-and-identity-governance/README.md)):** Anita signs in via OIDC; Keycloak issues a short-lived JWT proving she holds `payments_officer` in the `payments` department.
3. **Agent Workload Attestation ([SPIFFE & SPIRE — Part 2](../02-agent-identity-governance-spiffe-spire/README.md)):** When the orchestrator routes the task to `payment-agent`, SPIRE attests the container at the kernel level and issues a short-lived X.509/JWT-SVID (`spiffe://nexabank.internal/agent/payment`) for mTLS—blocking any rogue `fake-agent` impersonation.
4. **Dual Relationship Check ([OpenFGA — Part 3](../03-authorization-governance-openfga/README.md)):** OpenFGA verifies *both* `user:anita` and `agent:payment` hold active relationship paths to the target customer case and `tool:transfer_money` (preventing Confused Deputy escalation and enforcing Maker-Checker Separation of Duties).
5. **Zero-Bypass Policy Enforcement ([Envoy + OPA — Part 4](../04-policy-governance-opa/README.md)):** Envoy pauses the outgoing tool call on its egress listener and queries OPA over gRPC. OPA evaluates `tools.rego` against its AI Agent Inventory, OpenMetadata `PII`/`Tier 1` asset tags, risk score, environment, and manager-approval state—failing closed (`403`) on any violation.
6. **Just-in-Time Credentials & PII Encryption ([HashiCorp Vault — Part 5](../05-secrets-governance-hashicorp-vault/README.md)):** Once approved, `payment-agent` uses its Vault token to fetch the LLM/core-banking credentials, leases a 5-minute dynamic PostgreSQL role (`v-approle-payments-...`), and encrypts beneficiary account `NXB-00099999` through `transit/encrypt/nexabank-pii` (`vault:v1:...`) so raw PII and encryption keys never touch application storage.

When all six data, identity, policy, and secrets layers work together, autonomous AI agents stop being fragile prototypes held together by prompt instructions and `.env` files—and become auditable, compliant, production-grade enterprise systems.

> **Continue the Series — Part 7 (Model & Prompt Governance):**  
> Once your data, identities, policies, and secrets are governed, how do you safely upgrade or replace the underlying LLM itself without regressions, over-refusals, or latency/cost spikes? Read the next article:  
> 👉 [**Part 7: Model Governance for Enterprise AI — Evaluating, Registering, Shadowing, Canarying, and Auditing LLMs with DeepEval, MLflow, and LiteLLM**](../07-model-governance-mlflow-litellm/README.md)

---

[**← Previous: Part 5 — Secrets Governance (HashiCorp Vault)**](../05-secrets-governance-hashicorp-vault/README.md) · [**🏠 Series Index**](../../README.md) · [**Next: Part 7 — Model Governance (MLflow + LiteLLM) →**](../07-model-governance-mlflow-litellm/README.md)

*Written by Lokesh Repaka. Inspired by enterprise AI governance architectures, OpenMetadata, and NexaBank reference implementations.*
