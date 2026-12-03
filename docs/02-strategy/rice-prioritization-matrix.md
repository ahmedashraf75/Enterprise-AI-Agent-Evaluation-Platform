# Feature Prioritization — RICE Framework

> **Confluence Page:** `PROD-AIEVAL / Prioritization & Scope Decisions` | **Framework:** RICE (`Reach × Impact × Confidence / Effort`)

---

## 7. Feature Prioritization Using RICE Framework

### Scoring Calibration Rules (Agreed with Engineering & Ops)
- **Reach (R):** Estimated users, evaluators, or interactions impacted per quarter (normalized on a `1–10` enterprise scale where `10` = all 71.5k monthly interactions / all 3 ops teams, `5` = single department or QA team, `2` = niche admin workflow).
- **Impact (I):** Direct contribution to North Star KPIs (Hallucination Reduction, Resolution Rate, QA Effort Reduction):
  - `3.0` = Massive | `2.0` = High | `1.0` = Medium | `0.5` = Low | `0.25` = Minimal
- **Confidence (C):** Evidence strength from discovery interviews, PostgreSQL telemetry, and technical spikes (`100%`, `80%`, `50%`).
- **Effort (E):** Total cross-functional person-weeks (Backend + Frontend + Data + QA).

$$
\text{RICE Score} = \frac{\text{Reach} \times \text{Impact} \times \text{Confidence}}{\text{Effort (person-weeks)}}
$$

---

### Prioritized Feature Matrix

| Rank | Feature / Initiative | Reach (1–10) | Impact (0.25–3) | Confidence (%) | Effort (Person-Wks) | RICE Score | Release Decision |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **Confidence-Based HITL Triage Queue** *(route only low-confidence / high-risk traces to humans)* | 9 | 3.0 | 90% | 3.0 | **8.10** | **MVP (Q1–Q2)** |
| **2** | **Automated LLM-as-a-Judge Pipeline (Azure OpenAI)** *(groundedness, relevance, policy safety)* | 10 | 3.0 | 85% | 4.0 | **6.38** | **MVP (Q1)** |
| **3** | **Side-by-Side Trace & RAG Chunk Inspector** *(eliminates manual KB tab-switching)* | 7 | 2.0 | 95% | 2.5 | **5.32** | **MVP (Q2)** |
| **4** | **Power BI Executive & Domain Scorecard** *(accuracy, hallucination, resolution, cost KPIs)* | 8 | 2.0 | 90% | 3.0 | **4.80** | **MVP (Q2)** |
| **5** | **Golden Dataset & CI/CD Regression Gate** *(blocks bad prompts before prod deploy)* | 9 | 3.0 | 80% | 5.0 | **4.32** | **V1.1 (Q3)** |
| **6** | **Real-Time Hallucination Spike Alerting** *(Slack/Teams threshold breach alerts)* | 8 | 2.0 | 85% | 3.5 | **3.89** | **V1.1 (Q3)** |
| **7** | **A/B Prompt & Model Comparison View** *(side-by-side variant statistical lift)* | 6 | 2.0 | 80% | 3.0 | **3.20** | **V1.1 (Q3)** |
| **8** | **Cost-per-Interaction & Model Routing Advisor** *(GPT-4o vs 4o-mini ROI analysis)* | 7 | 2.0 | 75% | 4.0 | **2.63** | **V1.2 (Q4)** |
| **9** | **SOC 2 / Compliance Audit Export Pack** *(signed immutable audit logs)* | 4 | 2.0 | 90% | 3.5 | **2.06** | **V1.2 (Q4)** |
| **10** | **Custom Self-Hosted Open-Source Judge Fine-Tuning** *(Llama-3-70B judge cluster)* | 8 | 1.0 | 50% | 10.0 | **0.40** | **Deferred / Rejected** |
| **11** | **Gamified Analyst Leaderboard & Badges** *(peer QA review points)* | 3 | 0.5 | 60% | 2.5 | **0.36** | **Rejected** |

---

### Key Product Owner Prioritization Calls (Interview Talking Points)

1. **Why HITL Triage Queue (#1) Beat Pure Dashboards (#4):**
   - *Stakeholder pressure:* Leadership initially asked for the Power BI dashboard first.
   - *PO Pushback:* Without automated scoring (#2) and confidence-based human triage (#1), a dashboard would only visualize 2.5% manual sample data—creating false confidence. Sequencing #2 -> #1 -> #4 solved both data integrity and QA capacity simultaneously.
2. **Why We Rejected Custom Fine-Tuned Judge Models (#10):**
   - Scored `0.40` due to massive infra effort (10 person-weeks GPU ops) and 50% confidence. Using **Azure OpenAI** structured evaluations shipped in 4 weeks with enterprise data-residency guarantees already covered under our Microsoft EA.
3. **Why We Dropped Gamified QA Leaderboards (#11):**
   - Discovery interviews showed QA analysts feared speed-based gamification would incentivize rubber-stamping complex HR/legal reviews. Instead, we prioritized **inter-annotator agreement (IAA) calibration**, protecting evaluation quality.
