# Engineering Collaboration & Technical Alignment Model

> **Confluence Page:** `PROD-AIEVAL / PO–Engineering Operating Agreement` | **Tools:** Jira, Confluence, Azure OpenAI, PostgreSQL, GitHub Actions

---

## 11. Engineering Collaboration

As a non-coding **Product Owner**, my role was not to dictate implementation syntax, but to bridge **business risk, user workflow reality, and technical feasibility**—writing unambiguous **data contracts, quality thresholds, and edge-case specifications** so AI Platform, Backend, Frontend, and BI engineers could build autonomously without rework.

### 1. Co-Designing the Azure OpenAI LLM-as-a-Judge Calibration Protocol
- **The Challenge:** Early engineering prototypes of GPT-4o judges had only **64% agreement** with human QA analysts—too noisy to trust for auto-passing interactions.
- **How I Collaborated:**
  - Partnered with the QA Ops Lead to curate **450 stratified golden traces** (150 Support, 150 HR, 150 IT) with clear edge-case rationales.
  - Co-wrote structured rubric definitions with AI Platform Engineering—separating *factual fabrication* from *incomplete answers* and introducing a **calibrated `judge_confidence` score**.
  - Set a clear **PO Release Gate**: Automated auto-pass routing (`AIEVAL-201`) remained disabled until Cohen's Kappa hit **$\kappa \ge 0.85$** across 3 consecutive calibration batches (achieved **$\kappa = 0.88$** on Prompt Judge v2.3).

### 2. PostgreSQL Data Contract Alignment (PO-Owned Requirements)
Instead of leaving database fields ambiguous, I authored a **PO Data Dictionary** in Confluence specifying every business entity needed for QA workflows and Power BI KPIs:

```mermaid
erDiagram
    INTERACTION_TRACES ||--o{ AUTOMATED_SCORES : "evaluated_by"
    INTERACTION_TRACES ||--o{ HUMAN_REVIEWS : "audited_by"
    EVAL_RUNS ||--o{ AUTOMATED_SCORES : "groups"
    INTERACTION_TRACES {
        uuid trace_id PK
        varchar agent_domain "support | hr | it"
        varchar prompt_version
        varchar model_name "gpt-4o | gpt-4o-mini"
        jsonb retrieved_chunks
        int input_tokens
        int output_tokens
        numeric cost_usd
        boolean resolved_flag
        smallint csat_score
        timestamp created_at
    }
    AUTOMATED_SCORES {
        uuid score_id PK
        uuid trace_id FK
        uuid eval_run_id FK
        numeric faithfulness_score
        numeric relevance_score
        boolean hallucination_flag
        varchar policy_risk "NONE | MED | HIGH"
        numeric judge_confidence
        varchar routing_decision "AUTO_PASS | HITL_QUEUE"
    }
    HUMAN_REVIEWS {
        uuid review_id PK
        uuid trace_id FK
        varchar reviewer_id
        boolean human_hallucination_flag
        varchar root_cause_tag
        int review_duration_sec
        timestamp reviewed_at
    }
```

### 3. Agile Delivery Cadence & Rituals
- **Twice-Weekly Backlog Refinement (Tue/Thu, 45 min):** Walked engineers through upcoming Jira stories (`AIEVAL-*`) 2 sprints ahead; resolved API payload or latency questions on the spot.
- **Technical Spike Boxing:** Whenever uncertainty was high (e.g., *"Can Azure OpenAI batch API process 70k monthly traces within budget?"*), I time-boxed a **2-day engineering spike** before committing implementation points to a sprint.
- **Joint Bug Triage SLA:**
  - `P0` (PII leak or telemetry pipeline down): Immediate hotfix, <4h resolution.
  - `P1` (Judge scoring drift >5% or triage queue blocked): Same-sprint priority.
  - `P2` (UI cosmetic / Power BI filter tweak): Next-sprint backlog.
- **Sprint Review Demos:** Every 2 weeks, QA Analysts and Ops Directors joined Sprint Review to test working software live—shortening feedback loops from weeks to hours.
