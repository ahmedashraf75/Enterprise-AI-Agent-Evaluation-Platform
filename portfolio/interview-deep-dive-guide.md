# Product Owner Interview Deep-Dive Guide (15–20 Min Walkthrough)

---

## 1. 18-Minute Structured Interview Presentation Script

| Time | Section | What to Emphasize (PO Mindset, Not Coding) |
| :--- | :--- | :--- |
| **0:00–2:30** | **Business Problem & Context** | Frame the scale (`71.5k` monthly chats across Support, HR, IT), the `2.5%` QA blind spot, `11.4%` hallucination rate, and `$38.4k/mo` unattributed Azure OpenAI spend. |
| **2:30–5:30** | **Discovery & Insights** | Highlight shadowing QA analysts (`12 hours`) and discovering **42% of their time was wasted hunting down KB docs**—not evaluating AI quality. Explain the 4-dimension quality taxonomy. |
| **5:30–8:30** | **Strategy & RICE Prioritization** | Walk through why you sequenced **Automated Judge + HITL Triage** *before* the Power BI Executive Dashboard (avoiding garbage-in/garbage-out), and why you rejected self-hosted judge fine-tuning (`0.40` RICE). |
| **8:30–12:00** | **UX, Engineering Alignment & Trade-Offs** | Discuss the **Figma** 50/50 split-screen inspector, **Blind Calibration Mode** (catching 14% automation bias), the **$\kappa \ge 0.85$** judge release gate, and the **Two-Tier CI/CD Gate** compromise with Engineering & Compliance. |
| **12:00–15:30** | **Launch, A/B Tests & Power BI** | Explain Shadow Mode -> Pilot -> GA rollout. Share the **Grounded Citation Prompt A/B test (-34.2% hallucinations)** and **Hybrid GPT-4o-mini IT Router (-33.9% cost)**. |
| **15:30–18:00** | **Outcomes & Reflection** | Land on `-32%` hallucinations, `+25%` resolution, `-40%` QA effort, `98.4%` coverage, `>$1.03M` impact—plus the surprise finding that **46% of failures were Stale KB articles**. |

---

## 2. Tough PO Interview Questions & STAR Answers

### Q1: *"How did you validate that the Azure OpenAI judge wasn't hallucinating its own evaluations?"*
- **Answer:** As PO, I treated the evaluator itself as a product with a strict release gate. Before enabling auto-pass routing, I partnered with our QA Lead to build a **450-case Golden Calibration Dataset** dual-labeled by humans. We refused to turn on auto-pass until the LLM judge achieved **Cohen's Kappa $\kappa \ge 0.85$** against human ground truth (it hit `0.88` on v2.3). Post-launch, we kept a **3% blind random audit** running continuously so any judge drift triggers a Power BI alert below `0.82`.

### Q2: *"Tell me about a time stakeholders disagreed on scope or priorities."*
- **Answer:** Two major moments: First, the VP of Ops wanted the **Power BI dashboard** in Sprint 1, but our telemetry only covered 2.5% of chats. I showed leadership that visualizing 2.5% would create false confidence and aligned them on sequencing automated scoring + triage first while delivering a clickable Figma Power BI mockup to satisfy execs in Week 3. Second, Engineering opposed CI/CD merge blockers while Compliance demanded them—so I brokered a **Two-Tier Gate** (35-min full suite for standard PRs, 4-min critical safety smoke lane for P0 hotfixes).

### Q3: *"As a Product Owner, how did you collaborate with engineers without micromanaging implementation?"*
- **Answer:** I owned the **what, why, and acceptance thresholds**, while Engineering owned the **how**. I wrote Gherkin acceptance criteria, defined the **PostgreSQL KPI data contracts** (exact numerator/denominator rules so Finance and Ops agreed), and time-boxed 2-day technical spikes when token cost or latency was uncertain. That clarity eliminated mid-sprint rework.

### Q4: *"What did you learn post-launch that changed your roadmap?"*
- **Answer:** Our structured 4-tag root cause taxonomy revealed that **46% of hallucinations came from Stale KB articles**, not model behavior. Instead of spending engineering sprints over-tuning prompts, I pivoted part of our Q3 workflow to automate a weekly *"Top Failing KB Articles"* digest routed directly to HR and Support knowledge managers—which drove our fastest accuracy jump.
