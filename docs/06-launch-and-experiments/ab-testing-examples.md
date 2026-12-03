# A/B Testing Examples & Experimentation Log

> **Confluence Space:** `PROD-AIEVAL / Experimentation` | **Statistical Standard:** Two-tailed $\alpha = 0.05$, Power $1-\beta = 0.80$

---

## 14. A/B Testing Examples

Once continuous evaluation coverage reached **98.4%**, the platform transformed from a passive QA monitor into an **experimentation engine**. Instead of guessing whether a prompt edit or UX tweak worked, we ran controlled A/B tests evaluated on real production traffic.

---

### Experiment 1: Strict Groundedness Citation Prompt vs. Standard System Prompt (Customer Support Agent)
- **Hypothesis:** Requiring the Customer Support agent to explicitly anchor every policy/refund statement to a retrieved KB chunk ID before generating its final user-facing reply (Chain-of-Verification) will reduce hallucinations by $\ge 25\%$ without hurting CSAT or latency $> 400\text{ ms}$.
- **Experiment Design:**
  - **Split:** 50/50 randomized user-session split (`n = 14,200` sessions per arm over 14 days).
  - **Control (A):** Standard Support System Prompt `v3.2`.
  - **Variant (B):** Grounded Citation Prompt `v3.3` with explicit *"If not stated in retrieved context, state clearly and offer Tier-2 transfer"* instruction.
- **Primary Metric:** Hallucination Rate | **Secondary:** Resolution Rate, CSAT | **Guardrail:** p95 Latency `< 3.5s`.
- **Results:**

| Metric | Control (A) `v3.2` | Variant (B) `v3.3` | Relative Lift | Statistical Significance |
| :--- | :---: | :---: | :---: | :--- |
| **Hallucination Rate** | `11.1%` | `7.3%` | **-34.2%** | $p < 0.0001$ (Significant) |
| **Resolution Rate** | `57.2%` | `66.8%` | **+16.8%** | $p < 0.001$ (Significant) |
| **Avg CSAT** | `3.74` | `4.19` | **+12.0%** | $p < 0.001$ (Significant) |
| **p95 Latency** | `2.41s` | `2.68s` | `+270ms` | Within `< 3.5s` guardrail |

- **PO Decision:** **Shipped Variant B (`v3.3`) to 100% production** and templated the same groundedness pattern for HR and IT agents.

---

### Experiment 2: HITL Confidence Threshold Calibration (`0.78` vs. `0.85` Auto-Pass Cut-Off)
- **Hypothesis:** Raising the auto-pass confidence threshold from `0.78` to `0.85` for HR & Billing will catch more subtle edge-case hallucinations, whereas keeping `0.78` for low-risk IT password resets will avoid flooding QA analysts.
- **Experiment Design:**
  - **Split:** Stratified 2-week evaluation across `18,000` scored traces.
  - **Control (A):** Global threshold `0.78` across all domains.
  - **Variant (B):** Risk-tiered thresholds (`0.85` for HR/Billing; `0.75` for IT L1 triage).
- **Results:**
  - Variant B increased critical HR/Billing defect capture rate from **84.0% to 96.5% (+12.5 pp)** while **keeping total human review queue volume flat (-2%)** because IT low-risk auto-passes offset stricter HR routing.
- **PO Decision:** **Adopted Risk-Tiered Thresholds** in Story `AIEVAL-201`.

---

### Experiment 3: GPT-4o-mini vs. GPT-4o Hybrid Intent Routing (IT Ticket Management Agent)
- **Hypothesis:** Routing routine Tier-1 IT intents (password reset, VPN setup, software request status) to **GPT-4o-mini** while keeping complex multi-system troubleshooting on **GPT-4o** will cut Cost per Interaction by $\ge 25\%$ with zero statistically significant drop in Resolution Rate.
- **Experiment Design:**
  - **Split:** 50/50 randomized split across `9,400` IT Ticket Agent sessions over 14 days.
- **Results:**

| Metric | Control (100% GPT-4o) | Variant (Hybrid Intent Router) | Delta | Decision |
| :--- | :---: | :---: | :---: | :--- |
| **Resolution Rate** | `71.4%` | `70.9%` | `-0.5 pp` ($p = 0.42$, Non-inferior) | Pass |
| **Hallucination Rate** | `6.8%` | `7.1%` | `+0.3 pp` ($p = 0.51$, Non-inferior) | Pass |
| **Cost per Interaction** | `$0.59` | `$0.39` | **-33.9%** ($p < 0.0001$) | **Shipped** |

- **PO Decision:** **Rolled out Hybrid Intent Routing to 100% of IT traffic**, saving **~$3,700/month** in Azure OpenAI spend alone.
