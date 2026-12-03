# Epics & User Stories — Enterprise AI Agent Evaluation Platform

> **Jira Project Key:** `AIEVAL` | **Methodology:** Dual-Track Scrum (2-Week Sprints) | **Story Estimation:** Fibonacci Story Points

---

## Definition of Ready (DoR) & Definition of Done (DoD)

- **Definition of Ready (DoR):** Business value & target persona stated; Gherkin (`Given/When/Then`) acceptance criteria complete; **Figma** wireframe or **PostgreSQL** data contract linked; dependencies identified; sized by Engineering in refinement.
- **Definition of Done (DoD):** Code peer-reviewed & merged; unit/integration tests pass; **Azure OpenAI** eval prompt versioned if applicable; **PostgreSQL** migration verified; **Power BI** staging refresh validated; PO acceptance demo completed.

---

## Epic Overview

| Epic Key | Epic Name | Target Release | Business Outcome |
| :--- | :--- | :---: | :--- |
| `AIEVAL-E1` | **Unified Agent Telemetry & PostgreSQL Eval Store** | Q1 (Sprints 1–2) | Ingest 100% of Support, HR, and IT conversations with RAG chunks & token costs. |
| `AIEVAL-E2` | **Automated LLM-as-a-Judge Pipeline (Azure OpenAI)** | Q1 (Sprints 3–4) | Score Faithfulness, Relevance, and Policy Safety automatically with ≥85% human agreement. |
| `AIEVAL-E3` | **Confidence-Based HITL Triage & Inspector UI** | Q2 (Sprints 5–7) | Cut human QA review effort by 40% via side-by-side RAG diffing & smart routing. |
| `AIEVAL-E4` | **Power BI Executive & Operational Dashboards** | Q2 (Sprints 7–8) | Give VP Ops & Finance real-time visibility into accuracy, hallucinations, resolution, and cost. |
| `AIEVAL-E5` | **CI/CD Pre-Release Regression & A/B Experimentation** | Q3 (Sprints 9–11) | Prevent silent production prompt regressions and measure variant lift statistically. |

---

## Detailed User Stories

### Story `AIEVAL-101` — Unified Conversation & RAG Chunk Ingestion
- **Epic:** `AIEVAL-E1` | **Story Points:** `5` | **Priority:** `Highest`
- **User Story:**
  > *As a **Data / AI Platform Engineer**, I want every production interaction from Customer Support, HR Assistant, and IT Ticket Agent (including retrieved RAG chunks, model version, latency, and token cost) ingested asynchronously into PostgreSQL within 60 seconds, so that evaluation pipelines operate on a complete, auditable dataset without adding latency to live users.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Successful async trace ingestion**
    - **Given** a production AI agent finishes generating a response in Zendesk, Workday HR, or ServiceNow
    - **When** the telemetry webhook emits the interaction payload
    - **Then** the record is persisted in `eval.interaction_traces` in **PostgreSQL** within 60 seconds with `agent_domain`, `prompt_version`, `model_name`, `retrieved_chunk_ids`, `input_tokens`, `output_tokens`, and `cost_usd`.
  - **Scenario 2: PII redaction before storage**
    - **Given** a raw user message contains an SSN, credit card number, or personal email
    - **When** the ingestion worker processes the trace
    - **Then** PII fields are masked via the Presidio redaction step prior to writing to PostgreSQL, and `pii_redacted = true` is logged.

---

### Story `AIEVAL-104` — Automated Faithfulness & Hallucination Scoring via Azure OpenAI
- **Epic:** `AIEVAL-E2` | **Story Points:** `8` | **Priority:** `Highest`
- **User Story:**
  > *As a **QA Operations Lead**, I want an automated Azure OpenAI judge to score every ingested interaction for factual groundedness against its retrieved RAG chunks, so that fabricated claims and outdated policy citations are flagged automatically instead of relying on 2.5% random manual sampling.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Groundedness evaluation & structured reasoning**
    - **Given** an un-evaluated trace exists in `eval.interaction_traces` with its retrieved context chunks
    - **When** the batch evaluator calls the **Azure OpenAI GPT-4o** judge endpoint with the domain rubric
    - **Then** a structured JSON output is saved to `eval.automated_scores` containing `faithfulness_score (0.0–1.0)`, `hallucination_flag (boolean)`, `unsupported_claims (array)`, and `judge_confidence (0.0–1.0)`.
  - **Scenario 2: Retry & dead-letter handling**
    - **Given** Azure OpenAI returns HTTP 429 (rate limit) or transient 5xx
    - **When** the worker retries with exponential backoff (max 3 attempts)
    - **Then** failed traces are routed to `eval.dlq_traces` and alerted in Ops channel without blocking healthy traces.

---

### Story `AIEVAL-201` — Confidence-Based Human Review Triage Queue
- **Epic:** `AIEVAL-E3` | **Story Points:** `8` | **Priority:** `Highest`
- **User Story:**
  > *As a **QA Analyst**, I want the review queue to automatically surface only low-confidence evaluations, suspected hallucinations, and high-risk policy flags—ordered by severity—so that I stop wasting time auditing routine low-risk responses.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Smart routing rules**
    - **Given** an automated evaluation completes
    - **When** `judge_confidence < 0.78` OR `hallucination_flag = true` OR `domain = 'HR' AND policy_risk = 'HIGH'`
    - **Then** a ticket is created in the HITL Triage Queue with priority `P1/P2/P3` and assigned to the matching domain pool.
  - **Scenario 2: Auto-pass suppression**
    - **Given** `judge_confidence >= 0.85` AND `faithfulness_score >= 0.90` AND `policy_risk = 'NONE'`
    - **When** routing runs
    - **Then** the trace is marked `AUTO_PASSED` and excluded from the human queue (while remaining eligible for a 3% random calibration audit).

---

### Story `AIEVAL-202` — Side-by-Side Trace, Prompt & RAG Chunk Inspector
- **Epic:** `AIEVAL-E3` | **Story Points:** `5` | **Priority:** `High`
- **User Story:**
  > *As a **QA Analyst**, I want to view the user query, agent response, highlighted unsupported claims, and exact retrieved RAG source chunks on a single split-screen Figma-designed layout with keyboard shortcuts, so that I can complete a deep audit in under 4 minutes instead of 14 minutes.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Split-pane evidence highlighting**
    - **Given** a QA analyst opens a queued trace
    - **When** the inspector loads
    - **Then** the left pane renders the multi-turn conversation with unsupported sentences highlighted in amber/red, and the right pane renders the exact retrieved Confluence/SharePoint chunks with relevance scores and last-updated timestamps.
  - **Scenario 2: One-click root cause tagging**
    - **Given** the analyst identifies a failure
    - **When** they select a root cause tag (`Stale KB Article`, `Retrieval Miss`, `Prompt Instruction Ignored`, `Model Fabrication`) and press `Cmd/Ctrl + Enter`
    - **Then** the human label is committed to `eval.human_reviews`, the next queued item loads immediately (<300ms), and inter-rater drift stats update.

---

### Story `AIEVAL-301` — Executive & Domain KPI Scorecard in Power BI
- **Epic:** `AIEVAL-E4` | **Story Points:** `5` | **Priority:** `High`
- **User Story:**
  > *As a **VP of Operations**, I want a Power BI dashboard showing Agent Accuracy, Hallucination Rate, Resolution Rate, CSAT, Evaluation Coverage, and Cost per Interaction segmented by domain and prompt version, so that I can track quality trends and justify AI ROI in executive reviews.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Daily automated refresh & domain slicing**
    - **Given** PostgreSQL aggregated materialized views refresh at 02:00 UTC (and incremental 15-min refresh for live alerts)
    - **When** Maya Lin opens the Power BI Executive Scorecard and filters by `Domain = Customer Support` and `Last 30 Days`
    - **Then** all 6 core KPIs render with WoW delta indicators, target threshold lines, and drill-through to weekly failure root-cause breakdowns.

---

### Story `AIEVAL-401` — Pre-Release CI/CD Golden Dataset Regression Gate
- **Epic:** `AIEVAL-E5` | **Story Points:** `8` | **Priority:** `High`
- **User Story:**
  > *As an **AI Platform Engineer**, I want every pull request modifying a system prompt, model deployment, or RAG chunking config to automatically trigger an evaluation run against our 450-case Golden Dataset and block deployment if hallucination rate exceeds 5% or accuracy drops >2%, so that regressions never reach production silently.*
- **Acceptance Criteria (Gherkin):**
  - **Scenario 1: Regression gate failure blocks merge**
    - **Given** a PR updates the HR Assistant system prompt
    - **When** the CI workflow executes the Golden Dataset eval and `hallucination_rate = 6.2%` (threshold `<= 5.0%`) or `hr_critical_policy_fail > 0`
    - **Then** the GitHub Actions check fails with a summary table of regressed test IDs and blocks production deployment.
