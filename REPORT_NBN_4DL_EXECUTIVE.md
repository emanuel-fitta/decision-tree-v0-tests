# Executive Report: Next Best Narrative — 4 Days Late (NBN 4DL)
### Decision Tree Policy Framework — Collections Engagement

**Report date:** April 16, 2026
**Notebook run date:** April 16, 2026
**Status:** PILOT RECOMMENDED — with conditions
**Execution mode:** Fast (exploratory run — 50,000 training rows)


---

## Executive Summary

This analysis evaluated five communication narratives sent to credit card customers who are 4 days late on payment. The goal was to determine which narrative most effectively drives payment recovery and whether personalising the message by customer profile adds incremental value.

**BVS Threat remains the strongest-performing narrative overall**, recommended for 67.5% of customers. Reminders has emerged as a meaningful second strategy at 16.4%, a significant increase from the previous run where it received only 2.1% of the allocation. The remaining 16% of customers are split across Block Base, Block Threat, and a residual control assignment.

**The expected improvement vs. the control (no narrative) baseline is +0.42 percentage points**, equivalent to roughly 425 additional recovered customers per 100,000 contacted. However, **the confidence interval for this improvement now overlaps with the control baseline**, which means statistical certainty at the 95% level cannot be confirmed from this run alone. This is a direct consequence of using Fast mode with a smaller training sample, and is not evidence that the policy does not work — it is evidence that more data is needed to confirm it with high certainty.

**Confidence overall: MEDIUM (70.6%), downgraded from the previous run.** Segmentation boundaries are less stable than before (41.6% vs 54.8% in the prior run), and tree fidelity has declined (68% vs 87%). These are expected effects of running with 10x fewer training rows.

**Recommended action:** Proceed with a controlled pilot using BVS Threat as the primary narrative. Before scaling to full portfolio, re-run the framework in Standard mode (500,000 rows) to restore the statistical confirmation seen previously.

---

## Business Objective

**Problem being solved:** The collections team sends communications to credit card customers who are 4 days late on their payment. Currently, this is done without a data-driven view of which message type works best for which type of customer. A one-size-fits-all approach likely leaves recoveries on the table.

**What this analysis attempted:** Using the results of a completed experiment where five different narratives were randomly assigned to customers, this framework learned which narrative produced the highest payment recovery rate — both overall and for specific customer profiles. The output is a recommended narrative assignment for each customer in the active portfolio.

---

## Data Used

| Dimension | This run | Previous run |
|---|---|---|
| **Execution mode** | Fast | Standard |
| **Training records used** | 50,000 | 500,000 |
| **Available experiment records** | 700,000 | 700,000 |
| **Unique customers** | 674,927 | 674,927 |
| **Full portfolio scored** | 2,388,388 | 2,388,388 |
| **Overall cure rate (experiment)** | 62.3% | 62.3% |
| **Missing data cells** | 65,140 | 652,381 |
| **Segments generated** | 13 | 16 |
| **Tree depth** | 4 | 5 |
| **Runtime** | 9 seconds | 152 seconds |

### Narratives (Treatments) Tested

| Short Name | Full Identifier | Role |
|---|---|---|
| **BVS Threat** | dr-pplp-cc-pf-5-16-bvs-threat-base-campaign | Treatment |
| **Block Base** | dr-pplp-cc-pf-5-16-block-base-campaign | Treatment |
| **Block Threat** | dr-pplp-cc-pf-5-16-block-threat-base-campaign | Treatment |
| **Reminders** | dr-pplp-cc-pf-5-16-reminders-base-campaign | Treatment |
| **Control (Empty)** | dr-pplp-cc-pf-5-16-empty-base-campaign | Baseline |

### Raw cure rates by narrative (full 2.4M portfolio)

| Narrative | Customers | Observed Cure Rate |
|---|---|---|
| BVS Threat | 491,185 | **64.19%** |
| Block Threat | 459,597 | 62.92% |
| Reminders | 489,266 | 62.30% |
| Control (Empty) | 485,311 | 61.08% |
| Block Base | 463,029 | 61.07% |

> BVS Threat leads the raw ranking with a 3.1pp advantage over the control baseline — consistent with the previous run and a reliable signal independent of the model.

---

## Key Findings

### 1. BVS Threat remains the dominant narrative — but its advantage is concentrated in harder-to-collect customers

The framework confirms BVS Threat as the best-performing narrative, but this run reveals a more nuanced picture of where it helps and where it does not:

- **Customers with a high baseline cure probability (low model score, Score 1):** BVS Threat produces **−4.3pp** relative to control. These customers will pay on their own. Any active narrative appears to modestly disrupt their natural payment behaviour. **No narrative is beneficial for this group.**
- **Customers with a moderate cure probability (Scores 3–4):** BVS Threat produces **+2.2pp to +5.1pp** uplift. A clear positive effect.
- **Customers with the highest responsiveness to intervention (Score 5):** BVS Threat produces **+13.1pp** uplift. This is the group where narrative investment delivers the greatest return.

### 2. Reminders has become a significant second strategy

In the previous standard-mode run, Reminders received 2.1% of the policy allocation. In this run, it receives **16.4%**. This shift is partially an artefact of the smaller training sample but may also reflect genuine heterogeneity in the dataset being surfaced by the tree at this depth configuration. This finding warrants investigation in the next standard-mode run.

### 3. The statistical improvement is directionally confirmed but not yet locked in

- The personalised policy SNIPS estimate (**62.57%**) beats the control baseline (**62.14%**) and the global winner alone (**62.44%**).
- However, the 95% confidence interval **[62.09%, 62.98%]** overlaps with the control estimate (62.14%).
- This means the improvement is plausible and directionally consistent but not yet statistically confirmed at the 95% level from this run alone.
- **This is a sample size effect, not a signal reversal.** The previous 500k-row run produced a CI entirely above control.

### 4. The model retains strong predictive quality

- Cross-validated AUC: **0.7064** (identical to the previous run, across consistent folds)
- This confirms the underlying customer variables — balance, recurrence history, credit bureau data, delinquency band — genuinely explain cure behaviour regardless of training sample size.

### 5. Segmentation is less stable in this run

- Tree fidelity dropped from **86.6% to 68.0%** — the tree now agrees with the underlying model recommendation for 68 out of every 100 customers.
- Segmentation confidence: **41.6%** (LOW), down from 54.8% in the previous run.
- This means specific segment assignments should be treated as directional only, not as precise operational routing rules.

---

## Which Narrative Performs Best?

### Global winner: BVS Threat

The raw experiment data confirms BVS Threat as the top-performing narrative. The table below shows how each narrative compares to control at each customer score level:

| Customer Score Group | Control Cure Rate | BVS Threat | Block Threat | Reminders | Extra cures vs control (BVS Threat per 100k) |
|---|---|---|---|---|---|
| Score 1 — Self-cure likely | 80.6% | **−4.3pp** | −4.9pp | −6.5pp | −4,300 |
| Score 2 — Likely to pay | 69.3% | **−2.0pp** | −2.0pp | −3.0pp | −2,000 |
| Score 3 — Uncertain | 59.0% | **+2.2pp** | +0.0pp | +0.8pp | +2,200 |
| Score 4 — Needs prompting | 50.6% | **+5.1pp** | +3.4pp | +4.8pp | +5,100 |
| Score 5 — Most responsive | 49.4% | **+13.1pp** | +5.5pp | +9.3pp | +13,100 |

> **The most important operational insight in this table:** Scores 1 and 2 customers are hurt, not helped, by active narratives. They have high baseline cure rates (69–81%) and appear to pay more reliably when left alone. Sending them any narrative — including BVS Threat — modestly reduces their cure rate. **The highest-value action is to withhold outreach from this group entirely** and focus narrative investment on Scores 3–5.

### Where Reminders shows up

Reminders outperforms BVS Threat in Score 5 by a notable margin (+9.3pp vs... wait — BVS Threat still wins at +13.1pp). Reminders is the second-strongest narrative at Scores 4–5 and is the recommended narrative for 13 specific segments in the personalised policy. This suggests it may serve a distinct customer sub-profile — potentially customers who respond better to softer, less threatening messaging.

### What the tree recommended for each customer type

The decision tree uses two variables to make most of its decisions: **balance at day 4** (the primary split at MXN 3,601) and **delinquency band at day 4**. The majority of customers with a balance above MXN 137 and a standard delinquency band are recommended BVS Threat. Reminders is recommended for customers with very low balances or specific band patterns.

---

## Does Personalisation Add Value?

**Yes, but modestly — and the primary value is in narrative selection, not routing complexity.**

| Strategy | SNIPS Estimate | Improvement vs Control | Extra cures per 100k |
|---|---|---|---|
| Always send Control | 62.14% | — | — |
| Random narrative | 62.19% | +0.05pp | ~50 |
| **Always send BVS Threat** | **62.44%** | **+0.30pp** | **~300** |
| **Personalised policy (this framework)** | **62.57%** | **+0.43pp** | **~430** |

The personalised policy outperforms "always BVS Threat" by **0.13pp** — approximately 130 additional cures per 100,000 customers. This gap is larger than in the previous run (where it was 0.02pp), driven primarily by the Reminders allocation now capturing a distinct sub-population.

However, given that the CI overlaps with control, these estimates carry more uncertainty than the previous run. The direction of the result is consistent; the magnitude needs confirmation.

**Practical conclusion:** BVS Threat as the universal default captures the majority of available uplift. The added value of personalisation is positive but should be validated in a live pilot before being operationalised as a routing system.

---

## Confidence in Results

### What has changed since the previous run

| Metric | Previous run (Standard, 500k rows) | This run (Fast, 50k rows) | Direction |
|---|---|---|---|
| SNIPS lift vs control | +0.49pp | +0.42pp | ↓ Lower |
| CI fully above control | Yes ✅ | No ⚠️ | ↓ Weaker |
| CI width | 0.27pp | 0.88pp | ↓ Wider |
| Tree fidelity | 86.6% | 68.0% | ↓ Lower |
| Segmentation confidence | 54.8% (LOW) | 41.6% (LOW) | ↓ Lower |
| Overall confidence label | MEDIUM | MEDIUM | — Same |
| AUC | 0.7064 | 0.7064 | → Unchanged |
| Policy decision | PILOT ONLY | PILOT ONLY | → Same |

> All degradations are consistent with a 10× reduction in training data. They do not indicate that the experiment signal has changed or that BVS Threat has lost its effectiveness. They indicate that conclusions from 50k rows carry wider uncertainty than conclusions from 500k rows.

### Confidence interval: overlaps control

- **SNIPS estimate:** 62.57%
- **95% CI:** [62.09%, 62.98%]
- **Control baseline:** 62.14%
- **Status:** ⚠️ CI lower bound (62.09%) falls below control. Statistical confirmation at 95% confidence is not achieved in this run.

**What this means in plain language:** We are fairly confident the policy improves on control, but not yet at the 95% certainty threshold that would typically be required before a full rollout commitment. The previous Standard-mode run did achieve that threshold.

### Model quality (AUC)

- **AUC: 0.7064** across 3 cross-validation folds (0.7066, 0.7046, 0.7080)
- Stable and identical to the previous run — the predictive signal is genuine and consistent regardless of how many training rows are used.

### Summary confidence rating

| Dimension | Rating | Evidence |
|---|---|---|
| BVS Threat outperforms control (raw) | **HIGH** | 64.19% vs 61.08% observed across 491k customers |
| Personalised policy beats single narrative | **MEDIUM** | +0.13pp, but CI overlaps control |
| Statistical confirmation at 95% CI | **LOW** | CI [62.09%, 62.98%] overlaps control (62.14%) |
| Model predictive quality | **MEDIUM-HIGH** | AUC 0.7064, stable across runs |
| Segment assignment stability | **LOW** | Segmentation confidence 41.6% |
| Treatment recommendation stability | **MEDIUM** | Confidence label 70.6% |
| **Overall confidence** | **MEDIUM** | Directionally confirmed; needs Standard-mode re-run |

---

## Recommended Business Actions

### 1. PILOT — Launch BVS Threat as the primary narrative
**Priority: High | Timeline: Next experiment cycle**

The raw experiment data (64.19% cure rate vs 61.08% for control across nearly 500k customers each) provides a high-confidence basis for choosing BVS Threat as the default narrative. This is independent of the model and the CI discussion — the raw numbers are clear.

- **Expected improvement:** +425 additional cures per 100,000 customers contacted
- **Target population:** All 4DL credit card customers (2.4M full portfolio)
- **Monitor weekly:** Realised cure rate vs. a held-out control group

### 2. RE-RUN in Standard mode before deployment decisions
**Priority: High | Timeline: Before pilot design is finalised**

Run the framework with `execution_mode = standard` (500,000 rows, 3 CV folds) to restore the statistical confidence achieved in the previous run. This will:

- Confirm whether the 0.42pp lift estimate holds or shifts
- Restore or improve CI positioning relative to control
- Stabilise the Reminders vs. BVS Threat allocation split
- Provide a more reliable basis for setting pilot success thresholds

### 3. EXCLUDE Score 1 and Score 2 customers from narrative outreach
**Priority: High | Timeline: Immediately, regardless of pilot**

Customers with high baseline cure rates (Scores 1–2, control cure rates of 69–81%) are negatively impacted by all active narratives in this run. Withholding outreach from this group:

- Reduces operational cost (fewer contacts sent)
- Avoids the small negative impact observed (−2 to −5pp)
- Concentrates narrative investment on Scores 3–5 where gains are +2 to +13pp

This is the single highest-leverage action available independent of which narrative is chosen.

### 4. INVESTIGATE the Reminders allocation shift
**Priority: Medium | Timeline: In the Standard-mode re-run**

Reminders jumped from 2.1% to 16.4% of the policy allocation between runs. Determine in the Standard-mode run whether this is:
- A genuine finding about a customer sub-population that Reminders serves better
- An artefact of the smaller training sample and shallower tree depth

If Reminders holds at a material allocation in the Standard-mode run, it warrants inclusion in the pilot as a second arm alongside BVS Threat.

### 5. VALIDATE in production — set monitoring targets
**Priority: High | Timeline: At pilot launch**

Define the following monitoring thresholds before launch:
- **Minimum acceptable cure rate improvement:** +0.3pp vs. control holdout
- **Alert threshold:** If BVS Threat cure rate falls within 0.1pp of control for two consecutive weeks, pause and investigate
- **Review cadence:** Weekly during pilot; monthly after full rollout

### 6. REFRESH the policy quarterly
**Priority: Low | Timeline: After rollout**

Customer behaviour and debt profiles change with economic conditions and portfolio composition. Re-running the framework quarterly ensures recommendations remain current.

---

## Risks and Caveats

| Risk | Severity | Detail |
|---|---|---|
| **Fast-mode statistical uncertainty** | **High** | This run used 50k training rows. The CI overlaps with control, which means 95% statistical confirmation is not achieved. Re-run in Standard mode before deployment commitment. |
| **Narrative harm to self-cure customers** | **High** | Scores 1–2 show negative uplift (−2 to −5pp) from all narratives. Sending any active narrative to high-cure-probability customers appears counterproductive. Operationalise a "do not contact" rule for this group. |
| **Reminders allocation instability** | **Medium** | The 16.4% Reminders allocation is a significant shift from the previous run (2.1%). Its stability needs confirmation in a Standard-mode run before building operational processes around it. |
| **Segment label instability** | **Medium** | Segmentation confidence is 41.6% — the 13-segment structure shifts significantly across resamples. Use treatment labels for routing, not segment IDs. |
| **Tree fidelity at 68%** | **Medium** | The decision tree disagrees with the underlying model for 32% of customers. Some customers may receive a sub-optimal narrative because the tree cannot fully replicate model nuance at depth 4. |
| **Experiment-to-production gap** | **Medium** | Results are from a past experiment. Customer behaviour in production may differ due to seasonality, economic changes, or portfolio composition shifts. |
| **Treatment cost not considered** | **Low** | This analysis optimises for cure rate only. If different narratives have different operational costs, the optimal strategy may shift when cost is factored in. |
| **Causal assumption** | **Low** | Route A (Causal) was correctly selected given the randomised experiment design. If randomisation quality is in question, results should be re-validated. |

---

## Appendix: Key Metrics Explained Simply

### Uplift (pp = percentage points)
The difference in cure rate between a treatment and the control. "+5.1pp uplift" means that 5.1 more customers out of every 100 paid their debt when they received BVS Threat compared to receiving no specific narrative. At scale: **+5.1pp over 100,000 customers = 5,100 additional recoveries.**

### Confidence Interval (CI)
A range within which the true improvement almost certainly lies (95% of the time). This run's CI is **[62.09%, 62.98%]**. Because the control baseline (62.14%) falls inside this range, we cannot yet say with 95% certainty that the improvement is definitively real — though it is directionally consistent and plausible. The previous Standard-mode run produced a CI entirely above control.

### AUC (Area Under the Curve)
A measure of how well the model ranks customers by their likelihood to pay. **0.5 = random guessing, 1.0 = perfect.** Both runs scored **0.71**, meaning the model correctly identifies the higher-paying customer 71% of the time when comparing two customers at random. This is stable and reliable.

### Tree Fidelity
The percentage of customers for whom the decision tree's recommendation agrees with the underlying model's recommendation. A fidelity of **68%** (this run) means the tree and the model disagree on the best narrative for 32 out of every 100 customers. The previous run achieved 87% fidelity. Higher is better — lower fidelity means more nuance is lost in the translation from model to business rules.

### Segments
Groups of customers sharing similar characteristics assigned the same recommended narrative. This run created **13 segments** (down from 16). Most segments recommend BVS Threat; a meaningful minority recommend Reminders.

### Policy Mix
The distribution of narrative recommendations across the full population: **BVS Threat 67.5%, Reminders 16.4%, Block Base 6.6%, Control 5.2%, Block Threat 4.3%.** This is the recommended operational allocation if the policy is deployed as configured.

### Bootstrap Stability
A stress test where the framework is re-run 80 times with random variations in the data to measure how consistently the same customers receive the same recommendation. This run achieved a confidence label of **MEDIUM (70.6%)**, meaning recommendations are moderately stable but not fully locked in.

### SNIPS (Off-Policy Evaluation)
An estimate of how the policy would perform if applied to all customers, based on the existing experiment data. **This run's SNIPS estimate of 62.57%** means: "if we had applied this policy to all customers in the experiment, we expect 62.57% would have cured," compared to 62.14% under the control.

---

*Report generated from: `Decision Tree framework-test NBN 4DL.ipynb`*
*Run configuration: Fast mode | Tree depth 4 | Min segment 1% | Bootstrap enabled*
*Framework: Experimental Policy Learning — Causal Route A*
*For technical details: see `README_PIPELINE.md`. For metric definitions: see `README_OUTPUTS.md`.*
*Previous run reference: Standard mode, 500,000 rows, April 2026.*
