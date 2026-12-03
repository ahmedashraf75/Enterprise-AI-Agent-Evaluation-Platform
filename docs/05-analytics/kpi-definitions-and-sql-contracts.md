# KPI Definitions & PostgreSQL Data Contracts

> **Confluence Page:** `PROD-AIEVAL / North Star & KPI Governance` | **System of Record:** PostgreSQL (`eval` schema) -> Power BI

---

## 8. KPI Definition

Every KPI was defined with an **exact mathematical formula**, **baseline**, **launch target**, **guardrail metric**, and **PostgreSQL source definition** so Engineering, Ops, and Finance never argued over mismatched numbers.

### Core KPI Scorecard

| KPI Name | Business Definition & Formula | Pre-Launch Baseline | 90-Day Target | Guardrail / Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Agent Accuracy** | `%` of evaluated interactions passing both Factual Groundedness ($\ge 0.85$) and Task Completeness rubrics.<br>`COUNT(accurate_traces) / COUNT(evaluated_traces)` | **74.2%** | **≥ 88.0%** | Validated weekly against human blind-calibration sample ($\kappa \ge 0.85$). |
| **Hallucination Rate** | `%` of evaluated interactions containing $\ge 1$ unsupported or fabricated claim contradicting retrieved KB or policy.<br>`COUNT(hallucination_flag = TRUE) / COUNT(evaluated_traces)` | **11.4%** | **≤ 8.0%** *(Achieved 7.75%, -32%)* | **Zero-tolerance sub-metric:** HR/Billing critical policy hallucinations must stay `< 0.5%`. |
| **Resolution Rate** | `%` of agent sessions resolved end-to-end without Tier-2 human ticket escalation or repeat contact within 48h.<br>`COUNT(resolved_flag = TRUE AND no_48h_reopen) / COUNT(total_sessions)` | **56.0%** | **≥ 68.0%** *(Achieved 70.0%, +25%)* | Guardrail: Must not rise by suppressing escalation buttons (tracked via CSAT). |
| **User Satisfaction (CSAT)** | Average post-interaction user rating (`1–5` scale) or `%` positive survey responses across Support, HR, and IT.<br>`AVG(csat_score)` / `Top-2 Box %` | **3.72 / 5.0** *(71% positive)* | **≥ 4.25 / 5.0** *(≥ 83% positive)* | Minimum 12% survey response rate monitored to avoid selection bias. |
| **Cost per Interaction** | Blended unit cost covering Azure OpenAI inference tokens, judge eval tokens, and amortized HITL QA labor per interaction.<br>`(SUM(inference_cost + eval_cost) + qa_labor_cost) / COUNT(sessions)` | **$0.64 / interaction** | **≤ $0.48 / interaction** | Also tracked as **Cost per *Resolved* Interaction** (drops faster as resolution rises). |
| **Evaluation Coverage** | `%` of total production AI interactions evaluated by automated judge + risk-stratified HITL pipeline within 24h.<br>`COUNT(evaluated_traces) / COUNT(total_prod_traces)` | **2.5%** *(manual only)* | **≥ 95.0%** *(Achieved 98.4%)* | Target 100% async automated coverage with 3% blind human calibration. |

---

### PO-Approved PostgreSQL KPI Query Contracts (Reference for BI & Data Eng)

```sql
-- Weekly KPI Rollup Contract (Power BI DirectQuery / Materialized View Source)
-- Schema: eval.interaction_traces + eval.automated_scores + eval.human_reviews
SELECT
    DATE_TRUNC('week', t.created_at)::date AS eval_week,
    t.agent_domain,
    COUNT(t.trace_id) AS total_interactions,
    ROUND(
        COUNT(s.score_id)::numeric / NULLIF(COUNT(t.trace_id), 0) * 100, 2
    ) AS evaluation_coverage_pct,
    ROUND(
        AVG(CASE WHEN COALESCE(h.human_hallucination_flag, s.hallucination_flag) THEN 1.0 ELSE 0.0 END) * 100, 2
    ) AS hallucination_rate_pct,
    ROUND(
        AVG(CASE WHEN s.faithfulness_score >= 0.85 AND s.relevance_score >= 0.80 THEN 1.0 ELSE 0.0 END) * 100, 2
    ) AS agent_accuracy_pct,
    ROUND(
        AVG(CASE WHEN t.resolved_flag THEN 1.0 ELSE 0.0 END) * 100, 2
    ) AS resolution_rate_pct,
    ROUND(AVG(t.csat_score), 2) AS avg_csat,
    ROUND(AVG(t.cost_usd + COALESCE(s.eval_cost_usd, 0)), 4) AS ai_cost_per_interaction_usd
FROM eval.interaction_traces t
LEFT JOIN eval.automated_scores s ON t.trace_id = s.trace_id
LEFT JOIN eval.human_reviews h ON t.trace_id = h.trace_id
GROUP BY 1, 2
ORDER BY 1 DESC, 2;
```
