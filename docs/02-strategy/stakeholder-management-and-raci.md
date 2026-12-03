# Stakeholder Management & Governance Model

> **Confluence Page:** `PROD-AIEVAL / Governance & RACI` | **Sponsor:** VP of Operations

---

## 10. Stakeholder Management

Launching an AI governance and evaluation platform across **Customer Support**, **HR Shared Services**, **IT Service Desk**, **AI Engineering**, and **Legal/Compliance** required active alignment across competing incentives.

### Stakeholder Power-Interest Matrix

| Quadrant | Stakeholders | Core Concern | Engagement Strategy |
| :--- | :--- | :--- | :--- |
| **High Power, High Interest (Manage Closely)** | • VP of Operations (Sponsor)<br>• Director of AI Platform Engineering<br>• QA Operations Lead<br>• CISO / Risk & Compliance Officer | • Measurable ROI & hallucination reduction<br>• Delivery velocity without CI/CD friction<br>• Analyst workload reduction<br>• Auditability & PII safety | Bi-weekly AI Quality Steering Committee; shared OKRs; early Figma prototype sign-offs. |
| **High Power, Low Interest (Keep Satisfied)** | • CFO / Finance Business Partner<br>• VP of People (HR)<br>• CIO (IT Service Desk) | • Azure OpenAI spend predictability<br>• Zero reputational risk from bad HR answers<br>• IT ticket deflection | Monthly 1-page Executive Impact Digest + self-serve **Power BI** executive view. |
| **Low Power, High Interest (Keep Informed)** | • 6 Domain QA Analysts<br>• Support Team Leads<br>• Prompt Engineers | • Intuitive review UI<br>• Clear rubric definitions<br>• Fast trace debugging | Weekly office hours, Slack `#ai-eval-feedback` channel, and co-design sessions in **Figma**. |
| **Low Power, Low Interest (Monitor)** | • External BPO Support Vendors<br>• General Employee Base | • Minimal disruption to Zendesk/ServiceNow workflows | Release notes & change-management announcements at GA. |

---

### Cross-Functional RACI Matrix

*(R = Responsible, A = Accountable, C = Consulted, I = Informed)*

| Key Product Activity | Product Owner | AI Platform Eng Lead | QA Ops Lead | Data / BI Engineer | Risk & Compliance | VP of Operations |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Product Vision, Roadmap & Backlog Priority | **A / R** | C | C | C | C | I |
| Evaluation Rubric & Quality Taxonomy | **A** | C | **R** | I | C | I |
| LLM-as-a-Judge Calibration & Prompt Design | C | **R** | **A** *(domain truth)* | I | I | I |
| PostgreSQL Schema & Telemetry Contracts | **A** *(requirements)* | C | I | **R** | C | I |
| Power BI KPI Definitions & Executive Reporting | **A / R** *(specs)* | I | C | **R** | I | C |
| CI/CD Production Quality Gate Thresholds | **R** | **A** | C | I | C | I |
| Go / No-Go Production Rollout Approval | **R** | C | C | I | C | **A** |

---

### Real-World Conflict Resolution Examples

#### Conflict 1: Engineering Velocity vs. Compliance Gating
- **The Tension:** AI Platform Engineering opposed a hard CI/CD deployment blocker in Q3, arguing it would slow prompt hotfixes from 15 minutes to 2 hours. Compliance demanded zero unvetted prompt pushes.
- **PO Resolution:** Designed a **Two-Tier Gate** in Jira & CI/CD:
  - *Standard Releases:* Must pass full 450-case golden regression suite (35 min async run).
  - *Emergency Hotfix Lane:* Runs a **50-case critical safety smoke suite (<4 minutes)** with mandatory async post-deploy audit within 24 hours and Compliance notification.
- **Outcome:** Both teams signed off; hotfix agility preserved without sacrificing safety.

#### Conflict 2: HR vs. Customer Support Rubric Disagreement
- **The Tension:** Customer Support accepted a 92% accuracy threshold for general product FAQs, whereas HR demanded 99.5% strictness on parental leave and termination policies.
- **PO Resolution:** Replaced a single global pass/fail score with **Domain-Weighted Policy Tiers** in the evaluation engine—allowing HR & Legal policies to carry a `Zero-Tolerance Critical Fail` flag while Support FAQ tone/completeness used a `1–5` weighted rubric.
