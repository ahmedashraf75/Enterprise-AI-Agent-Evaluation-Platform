# Product Launch Strategy & Rollout Playbook

> **Confluence Page:** `PROD-AIEVAL / Go-To-Market & Rollout Plan` | **Launch Lead:** Product Owner

---

## 12. Product Launch Strategy

Because our platform governs **mission-critical Customer Support, HR, and IT operations**, a "big bang" rollout risked overwhelming QA analysts with false-positive alerts or disrupting live ticketing workflows. As Product Owner, I executed a **4-Phase Risk-Mitigated Rollout**:

```mermaid
flowchart LR
    P1[Phase 1: Shadow Mode<br/>Weeks 1-2<br/>Zero UI/Ops Impact] --> P2[Phase 2: Support + HR Pilot<br/>Weeks 3-4<br/>6 QA Analysts + Calibration]
    P2 --> P3[Phase 3: Full GA + IT Agent<br/>Weeks 5-6<br/>100% Coverage + Power BI]
    P3 --> P4[Phase 4: CI/CD Gating<br/>Weeks 7-8<br/>Shift-Left Merge Protection]
```

### Phase Breakdown & Exit Gates

| Phase | Scope & Audience | Enablement & Change Management | Exit Criteria to Advance |
| :--- | :--- | :--- | :--- |
| **Phase 1: Dark Launch / Shadow Mode (2 Weeks)** | Ingest 100% of Support & HR traces silently; run Azure OpenAI judge in background. | • Daily PO calibration sync with AI Eng & QA Lead.<br>• No alerts sent to ops teams yet. | • Ingestion latency `< 60s` for 99.9% traces.<br>• Judge agreement **$\kappa \ge 0.85$** on 450-case Golden Set.<br>• Zero PII redaction failures. |
| **Phase 2: Controlled Pilot (2 Weeks)** | Enable HITL Triage Queue & Trace Inspector for **4 QA Analysts** (Support & HR). | • 60-min hands-on workshop using **Figma** interactive guide.<br>• Embedded 1-click *"Report Bad Judge Score"* feedback button.<br>• Daily 15-min standup with QA Ops Lead. | • Median audit time drops `< 5 min`.<br>• False-positive queue rate `< 12%`.<br>• SUS Usability Score `>= 80`. |
| **Phase 3: General Availability (2 Weeks)** | Onboard **IT Ticket Agent** + all 6 QA analysts; launch **Power BI Executive Scorecard** to VP Ops, CFO, CISO, and Directors. | • Confluence Quick-Start Playbook + 3-min Loom walkthroughs.<br>• Weekly *"Top 5 Failing KB Articles"* digest sent to HR/Support/IT Content Owners. | • Evaluation coverage **$\ge 95\%$** across all 3 domains.<br>• All ops directors actively using Power BI weekly. |
| **Phase 4: CI/CD Regression Gate Activation (Weeks 7–8)** | Enforce automated pre-release quality gates on prompt & RAG PRs in GitHub Actions. | • Engineering lunch-and-learn.<br>• Documented emergency 4-min hotfix bypass lane for P0 incidents. | • 100% of production prompt changes pass Golden Dataset check before merge. |

### Rollback & Contingency Plan
- **Feature Flags:** `auto_pass_routing` and `ci_hard_block` were gated behind environment flags. If judge drift exceeded 5% against human blind audits, I could toggle `auto_pass_routing = false` within 60 seconds and revert to stratified sampling without halting production AI agents.
