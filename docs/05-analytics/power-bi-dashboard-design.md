# Power BI Metrics Dashboard Design Specification

> **Power BI Workspace:** `Enterprise AI Governance` | **Report Name:** `AI Agent Quality & ROI Executive Suite` | **Refresh Cadence:** Daily 02:00 UTC + 15-min DirectQuery Alert Tile

---

## 13. Metrics Dashboard Design

Rather than dumping 30 raw charts into one cluttered Power BI tab, I designed **4 role-specific dashboard views** tailored to our personas—ensuring Maya Lin (VP Ops) sees ROI in 10 seconds while Priya Nair (AI Engineer) can drill down to a failing prompt version in two clicks.

### Dashboard Architecture (4 Pages)

```text
+-------------------------------------------------------------------------------------------------+
| PAGE 1: EXECUTIVE SCORECARD (Audience: VP Ops, CFO, CISO)                                       |
| Filters: [Date Range: Last 30D v] [Domain: All | Support | HR | IT] [Prompt Version: All v]     |
+--------------------+--------------------+--------------------+--------------------+-------------+
| Agent Accuracy     | Hallucination Rate | Resolution Rate    | Avg CSAT           | Cost/Interact|
| 89.4% (+15.2 pp)   | 7.75% (-32% vs BL) | 70.0% (+25% vs BL) | 4.31 / 5.0 (+0.59) | $0.45 (-30%) |
+--------------------+--------------------+--------------------+--------------------+-------------+
| [Trend Chart: Weekly Hallucination Rate vs. Resolution Rate (with Prompt Release Markers)]      |
| [Bar Chart: Cost per Resolved Interaction by Domain] | [Gauge: Evaluation Coverage = 98.4%]     |
+-------------------------------------------------------------------------------------------------+

+-------------------------------------------------------------------------------------------------+
| PAGE 2: DOMAIN QUALITY & ROOT-CAUSE PARETO (Audience: QA Ops Lead, Support/HR/IT Directors)     |
| - Hallucination Breakdown by Root Cause: Stale KB (46%) | Retrieval Miss (29%) | Prompt (17%)   |
| - Top 10 Failing Intents / KB Articles (ranked by escalation + hallucination volume)            |
| - HITL Queue SLA Monitor: Median Triage Wait Time (3.2h) & Weekly QA Hours Saved (96 hrs/mo)    |
+-------------------------------------------------------------------------------------------------+

+-------------------------------------------------------------------------------------------------+
| PAGE 3: ENGINEERING & PROMPT RELEASE DIAGNOSTICS (Audience: AI Platform Engineers)              |
| - Prompt Version Comparison Matrix (v3.2 vs v3.3 vs v3.4): Accuracy, Latency p95, Token Cost    |
| - LLM-as-a-Judge Calibration Health: Rolling Cohen's Kappa (0.88) & Disagreement Heatmap        |
| - Model Tier Economics: GPT-4o vs GPT-4o-mini Accuracy-to-Cost Pareto Frontier                  |
+-------------------------------------------------------------------------------------------------+

+-------------------------------------------------------------------------------------------------+
| PAGE 4: COMPLIANCE & AUDIT LOGS (Audience: Risk & Compliance Officer)                           |
| - Critical Policy Violations (HR / Billing Zero-Tolerance Log) — Target: <0.5% (Actual: 0.21%)  |
| - PII Redaction Verification Rate (100% masked) & Human Sign-Off Audit Trail                    |
+-------------------------------------------------------------------------------------------------+
```

---

### Key Power BI DAX Measures Specified by Product Owner

- **`Hallucination Rate %`:**
  ```dax
  Hallucination Rate % =
  DIVIDE(
      CALCULATE(COUNTROWS(FactEvaluations), FactEvaluations[FinalHallucinationFlag] = TRUE()),
      COUNTROWS(FactEvaluations),
      0
  )
  ```
- **`Hallucination Delta vs Baseline %`:**
  ```dax
  Hallucination Change vs Baseline =
  VAR BaselineRate = 0.114
  RETURN DIVIDE([Hallucination Rate %] - BaselineRate, BaselineRate, 0)
  ```
- **`QA Effort Hours Saved (Monthly)`:**
  ```dax
  QA Hours Saved =
  VAR BaselineMinutesPerTrace = 14.0
  VAR CurrentAvgMinutesPerReview = AVERAGE(FactHumanReviews[ReviewDurationSec]) / 60.0
  VAR BaselineMonthlyHours = 240.0
  VAR CurrentMonthlyHours = (COUNTROWS(FactHumanReviews) * CurrentAvgMinutesPerReview) / 60.0
  RETURN BaselineMonthlyHours - CurrentMonthlyHours
  ```

### Automated Alerting Thresholds Configured in Power BI Service
1. **Red Alert (PagerDuty / Teams `#ai-ops-alerts`):** Any domain's 4-hour rolling Hallucination Rate exceeds **9.5%** or any **HR Critical Policy Fail > 0**.
2. **Amber Warning (Slack `#ai-eval-qa`):** Judge-vs-Human calibration agreement drops below **82%** over a 7-day rolling window (triggers rubric recalibration).
