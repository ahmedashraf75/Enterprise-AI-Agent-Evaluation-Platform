# Product Roadmap — Enterprise AI Agent Evaluation Platform

> **Confluence Page:** `PROD-AIEVAL / Roadmap (FY26 Q1–Q4)` | **Horizon Model:** Now / Next / Later + Phased Release Gates

---

## 5. Product Roadmap

The roadmap was structured around **risk reduction first, automation second, and unit-economics optimization third**, enabling measurable business value within the first 8 weeks rather than waiting for a monolithic platform build.

```mermaid
gantt
    title Enterprise AI Agent Evaluation Platform — 4-Quarter Roadmap
    dateFormat  YYYY-MM-DD
    section Q1: Foundation & Ingestion
    Unified Trace Ingestion (Zendesk, HR, IT)   :done, q1a, 2026-01-05, 28d
    PostgreSQL Eval Schema & Golden Dataset V1  :done, q1b, 2026-01-19, 28d
    LLM-as-a-Judge Pipeline (Azure OpenAI)      :done, q1c, 2026-02-09, 35d
    section Q2: HITL & Executive Visibility
    HITL Triage Queue & Side-by-Side Inspector  :done, q2a, 2026-03-16, 35d
    Power BI Executive & Ops Scorecards         :done, q2b, 2026-04-06, 28d
    Shadow Mode & Pilot Rollout (Support + HR)  :done, q2c, 2026-04-27, 21d
    section Q3: CI/CD Gates & Scale
    Pre-Release CI/CD Regression Gate           :active, q3a, 2026-05-18, 35d
    IT Service Desk Full Onboarding             :active, q3b, 2026-06-08, 21d
    Automated Calibration & Drift Alerts        :q3c, 2026-06-22, 28d
    section Q4: Optimization & Governance
    Cost-per-Interaction Model Routing Insights :q4a, 2026-07-20, 35d
    SOC 2 / Compliance Audit Pack Export        :q4b, 2026-08-10, 28d
    Multi-Turn Agentic Tool-Call Evaluator      :q4c, 2026-09-01, 40d
```

---

### Quarter-by-Quarter Release Breakdown

| Phase | Theme | Key Deliverables | Exit Gate / Success Criteria |
| :--- | :--- | :--- | :--- |
| **Q1 (Now — MVP Core)** | **Visibility & Baseline** | • Unified telemetry connector for Support, HR, and IT agents<br>• **PostgreSQL** evaluation store (`traces`, `eval_runs`, `human_reviews`)<br>• **Azure OpenAI** LLM-as-a-Judge evaluator (Faithfulness, Relevance, Policy Safety)<br>• Golden Dataset v1 (450 curated cases: 150/domain) | Automated judge achieves **≥ 85% Cohen's Kappa agreement** with senior QA calibration set; evaluation coverage rises from 2.5% to 50% (sampled). |
| **Q2 (Next — Pilot & Launch)** | **HITL Efficiency & BI** | • **Figma**-designed Human Review Triage Queue (confidence-based routing)<br>• Side-by-side Prompt / Retrieved Chunks / Response Inspector<br>• **Power BI** Executive & Domain Dashboards<br>• Pilot launch with Support & HR QA teams | Reduce average QA review time per flagged ticket by **≥ 35%**; 100% async evaluation coverage across Support & HR. |
| **Q3 (Next — Quality Gates)** | **Shift-Left & Scale** | • CI/CD Pre-Deployment Regression Gate (blocks merges failing accuracy/hallucination thresholds)<br>• IT Ticket Management Agent full onboarding<br>• Real-time Slack/Teams Hallucination Spike Alerts<br>• Weekly A/B Prompt Experimentation Tracker | Zero unvalidated prompt regressions reaching production; **100% coverage** across all 3 enterprise agents. |
| **Q4 (Later — Optimization)** | **ROI & Governance** | • Token Cost vs. Resolution ROI Matrix (GPT-4o vs. GPT-4o-mini routing recommendations)<br>• Immutable Compliance Audit Trail PDF/CSV export for Risk & Legal<br>• Multi-turn Tool-Call Verification (ServiceNow & Workday API action checks) | Reduce blended cost per interaction by **≥ 18%** while maintaining CSAT ≥ 4.3/5. |

---

### Scope Trade-Offs Made by the Product Owner
- **Deferred Real-Time Synchronous Blocking to API Gateway:** Engineers proposed building synchronous inline guardrails inside the evaluation platform. As PO, I separated concerns—keeping <200ms PII/toxicity regex filters in the existing API gateway and scoping our platform to **async post-response scoring + pre-release gating** so we wouldn't add customer-facing latency.
- **Deferred Custom Fine-Tuned Judge Model to Q4+:** Rather than spending 10 weeks training a custom RoBERTa/Llama judge, we leveraged **Azure OpenAI GPT-4o** with structured JSON rubrics and few-shot calibration examples—cutting time-to-MVP by 2 months.
