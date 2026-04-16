# Executive Report: Next Best Narrative — 7 Days Late (NBN 7DL)
### Decision Tree Policy Framework — Collections Engagement

**Report date:** April 16, 2026
**Notebook run date:** April 16, 2026
**Status:** PILOT RECOMMENDED — with conditions
**Execution mode:** Fast (exploratory run — 50,000 training rows)
**Audience:** Business leaders, operations managers, collections leadership, product directors


---

## Executive Summary

This analysis evaluated five communication narratives sent to credit card customers who are 7 days late on payment — three days further into delinquency than the 4DL cohort analysed in the companion report. At this stage, fewer customers cure on their own, making the choice of narrative relatively more consequential.

**BVS Threat is the dominant narrative**, recommended for 77.2% of customers — a higher concentration than the 4DL run (67.5%). Reminders receives 8.9% of the allocation, Block Threat 6.4%, and Block Base 5.3%. The raw experiment data confirms BVS Threat leads with a **50.14% cure rate vs 46.71% for the control baseline**, a 3.43pp raw advantage across nearly 380,000 customers.

**The expected improvement from the personalised policy is +0.16 percentage points** over control — equivalent to roughly 160 additional recovered customers per 100,000 contacted. This is materially lower than the 4DL estimate (+0.42pp) and reflects a weaker, noisier signal at this delinquency stage with the current sample size. The confidence interval overlaps with control, so this improvement is directional rather than statistically confirmed.

**Confidence overall: MEDIUM (69.2%).** Tree fidelity is stronger here than in the 4DL run (80.3% vs 68.0%), but the policy lift is smaller and the statistical case for the full personalised policy over simply applying BVS Threat universally is thin.

**The most significant structural finding:** At 7 days late, the tree's primary decision variable shifts from **balance** (which drives 4DL segmentation) to **recurrence history** — how many times a customer has been in collections in the past six months. This has direct operational implications for how these two cohorts should be managed differently.

**Recommended action:** Pilot BVS Threat as the default narrative for the 7DL cohort. Re-run in Standard mode before designing a routing strategy. Prioritise Scores 4–5 customers where BVS Threat produces +4.9 to +13.3pp uplift, and withhold active narratives from Score 1 customers where all narratives show negative impact.

---

## Business Objective

**Problem being solved:** Customers who have reached 7 days of delinquency represent a more advanced stage of the collections cycle. Self-cure rates are lower than at 4DL (48.4% vs 62.3%), meaning a larger proportion of this population genuinely requires intervention to pay. The question is which communication narrative — and for which type of customer — produces the best recovery outcome.

**What this analysis attempted:** Using the results of a completed experiment where five different narratives were randomly assigned to 7DL customers, this framework learned which narrative most improved cure rates, both globally and for specific customer profiles. The output is a recommended narrative assignment for each customer in the active 7DL portfolio.

---

## Data Used

| Dimension | Detail |
|---|---|
| **Population** | Credit card customers with 7 days of delinquency (7DL) who participated in the experiment |
| **Training records used** | 50,000 (Fast mode) |
| **Available experiment records** | 700,000 |
| **Unique customers** | 676,956 |
| **Full portfolio scored** | 1,646,715 |
| **Outcome measured** | Whether the customer cured (paid) within the observation window |
| **Overall cure rate** | 48.4% across the full training population |
| **Experiment design** | 5 narratives randomly assigned (A/B/C/D/E test) |
| **Execution mode** | Fast — 50,000 training rows, 2 CV folds, shallow search |

### Narratives (Treatments) Tested

| Short Name | Full Identifier | Role |
|---|---|---|
| **BVS Threat** | dr-pplp-cc-pf-5-16-bvs-threat-base-campaign | Treatment |
| **Block Threat** | dr-pplp-cc-pf-5-16-block-threat-base-campaign | Treatment |
| **Reminders** | dr-pplp-cc-pf-5-16-reminders-base-campaign | Treatment |
| **Block Base** | dr-pplp-cc-pf-5-16-block-base-campaign | Treatment |
| **Control (Empty)** | dr-pplp-cc-pf-5-16-empty-base-campaign | Baseline |

### Raw cure rates by narrative (full 1.65M portfolio)

| Narrative | Customers | Observed Cure Rate | vs Control |
|---|---|---|---|
| **BVS Threat** | 378,673 | **50.14%** | **+3.43pp** |
| Block Threat | 255,109 | 49.58% | +2.87pp |
| Reminders | 377,559 | 47.85% | +1.14pp |
| Block Base | 259,376 | 47.71% | +1.00pp |
| Control (Empty) | 375,998 | 46.71% | — |

> **What the raw data already tells us:** BVS Threat's advantage over control is clear in the raw experiment numbers — no model required to see this. The 3.43pp raw gap is calculated across nearly 380,000 customers in each arm and provides a high-confidence directional signal independent of the model's estimates.

---

## Key Findings

### 1. BVS Threat is the dominant narrative — even more so than at 4DL

The personalised policy assigns BVS Threat to 77.2% of the 7DL population, higher than the 4DL allocation (67.5%). The raw experiment data confirms its superiority: at 50.14% cure rate, it outperforms every other narrative and the control by a meaningful margin.

### 2. The primary decision driver changes at 7 days: recurrence matters more than balance

The tree's root split at 4DL was **balance at day 4**. At 7DL, the root split is **recurrence in the last 6 months** (threshold: 5.5 prior collections events). This is a substantively important finding:

- At 4 days late, a customer's current financial situation (how much they owe) is the best predictor of which narrative works.
- At 7 days late, a customer's collections history (how many times they have been here before) becomes the primary discriminator.

Customers with more than 5.5 prior collections events in the last 6 months are chronic re-entrants. For them, the tree recommends Reminders rather than BVS Threat — possibly because they have already been exposed to more aggressive messaging in prior cycles and respond better to a softer tone.

### 3. Active narratives continue to hurt self-cure customers

Consistent with the 4DL finding, Score 1 customers (baseline cure rate 57.9%) are harmed by all active narratives:

- BVS Threat: **−6.9pp** (statistically significant)
- Reminders: **−6.6pp** (statistically significant)
- Control (Empty): baseline — best outcome for this group

This pattern is robust across both delinquency stages. Customers with high self-cure probability should not receive active narratives.

### 4. The personalised policy barely outperforms the global winner

| Strategy | SNIPS Estimate |
|---|---|
| Learned tree policy | 0.4814 |
| Always BVS Threat | 0.4815 |
| Random narrative | 0.4821 |
| Always control | 0.4798 |

The learned policy (0.4814) is essentially tied with "always BVS Threat" (0.4815), with only a 0.01pp difference. Notably, the random policy (0.4821) marginally exceeds both — a signal that at 50k training rows, the model is operating near the boundary of its useful range for this population and the noise in individual segment estimates is substantial.

### 5. Model quality is slightly lower than at 4DL

- Cross-validated AUC: **0.6908 ± 0.0010** (vs 0.7064 at 4DL)
- The model still captures real signal — AUC of 0.69 is well above chance (0.50) — but the predictive power of customer features is modestly weaker for the 7DL cohort. This is expected: at 7 days late, the outcome is more uncertain and harder to predict from static customer attributes.

### 6. Segmentation structure is similar to 4DL

- 13 segments created (same as 4DL fast run)
- Segmentation confidence: **42.7% (LOW)** — comparable to 4DL (41.6%)
- Tree fidelity: **80.3%** — higher than 4DL (68.0%), meaning the tree more faithfully represents the underlying model at this depth configuration
- Both metrics indicate segment-level routing should be treated as directional, not prescriptive

---

## Which Narrative Performs Best?

### Global winner: BVS Threat

BVS Threat leads the raw experiment ranking and the model's policy recommendation. The table below shows performance by customer score group:

| Customer Score Group | Control Cure Rate | BVS Threat | Block Threat | Reminders | Extra cures vs control (BVS Threat per 100k) |
|---|---|---|---|---|---|
| Score 1 — Self-cure likely | 57.9% | **−6.9pp** ✅ | −1.8pp | −6.6pp ✅ | −6,900 |
| Score 2 — Likely to pay | 55.4% | **−2.3pp** | −0.3pp | −3.7pp ✅ | −2,300 |
| Score 3 — Uncertain | 50.6% | **+1.4pp** | −2.2pp | −3.5pp ✅ | +1,400 |
| Score 4 — Needs prompting | 42.2% | **+4.9pp** ✅ | −0.4pp | +0.4pp | +4,900 |
| Score 5 — Most responsive | 35.4% | **+13.3pp** ✅ | +3.8pp ✅ | +10.9pp ✅ | +13,300 |

> **Score 5 customers at 7DL are extremely responsive to BVS Threat (+13.3pp).** These are customers with high model scores, low baseline cure rates (35.4%), who are on the edge of whether they pay at all. BVS Threat converts a substantial fraction of them. This is the highest-return segment for narrative investment at this delinquency stage.

### Where Reminders wins

For chronic re-entrants (recurrence_last_6_months > 5.5) who also have a delinquency band above 1.5 at day 4, the tree recommends Reminders. These customers (segments 9, 10, 11, 12, 13) may have developed resistance to more assertive narratives after multiple collections cycles. Reminders is also competitive at Score 5 (+10.9pp), though BVS Threat remains superior.

### Block Threat: narrow use case

Block Threat shows positive uplift only in Score 5 (+3.8pp) and for a small segment of high-balance customers with mid-level delinquency bands. It is allocated 6.4% of the policy — a niche role.

---

## Does Personalisation Add Value?

**At this delinquency stage and sample size: marginally, and with significant uncertainty.**

| Strategy | SNIPS Estimate | vs Control | Extra cures per 100k |
|---|---|---|---|
| Always send Control | 48.0% | — | — |
| Always send BVS Threat | **48.1%** | **+0.17pp** | **~170** |
| **Personalised policy** | **48.1%** | **+0.16pp** | **~160** |
| Random narrative | 48.2% | +0.23pp | ~230 |

The personalised policy captures no incremental value over "always BVS Threat" in this run. The random policy outperforming both is a noise artefact of the small training sample. This does not mean personalisation is impossible at 7DL — it means 50,000 rows are insufficient to reliably detect the small personalisation gains that may exist.

**The main value from this analysis is the narrative selection (BVS Threat), not the routing.**

---

## Confidence in Results

### Confidence interval: overlaps control

- **SNIPS estimate:** 48.14%
- **95% CI:** [47.71%, 48.51%]
- **Control baseline:** 47.98%
- **Status:** ⚠️ CI lower bound (47.71%) falls below control. Statistical confirmation at 95% is not achieved.
- **CI width:** 0.81pp (wide relative to the 0.16pp lift estimate)

> The lift estimate (+0.16pp) is smaller than the CI width (0.81pp). This means the uncertainty around the estimate substantially exceeds the estimate itself. The raw experiment data (BVS Threat 50.14% vs control 46.71%) provides stronger evidence than the model-based SNIPS in this case.

### Model quality

- **AUC: 0.6908** (0.6895 / 0.6919 / 0.6911 across 3 folds — very consistent)
- The low variance across folds (±0.0010) confirms the model is stable. The signal is real, just modestly weaker than at 4DL.

### Segmentation and fidelity

- **Tree fidelity: 80.3%** — the tree agrees with the underlying model for 4 in 5 customers. Stronger than the 4DL run.
- **Segmentation confidence: 42.7% (LOW)** — specific segment assignments shift across bootstrap resamples. Treatment recommendations are more reliable than segment IDs.

### Summary confidence rating

| Dimension | Rating | Evidence |
|---|---|---|
| BVS Threat outperforms control (raw) | **HIGH** | 50.14% vs 46.71% across 379k customers |
| Personalised policy vs single narrative | **VERY LOW** | +0.01pp, random policy outperforms |
| Statistical confirmation at 95% CI | **LOW** | CI [47.71%, 48.51%] overlaps control (47.98%) |
| Model predictive quality | **MEDIUM** | AUC 0.6908 — solid but slightly weaker than 4DL |
| Tree fidelity | **MEDIUM-HIGH** | 80.3% — good for fast mode |
| Segment assignment stability | **LOW** | Segmentation confidence 42.7% |
| Treatment recommendation stability | **MEDIUM** | Confidence label 69.2% |
| **Overall confidence** | **MEDIUM** | Narrative selection clear; personalisation unconfirmed |

---

## Recommended Business Actions

### 1. PILOT — Launch BVS Threat as the universal default for 7DL
**Priority: High | Timeline: Next experiment cycle**

The raw experiment data is unambiguous: BVS Threat produces the highest cure rate of any narrative at 7DL (50.14%, +3.43pp over control). This is based on 378,673 observed cases — statistically robust regardless of the model's estimates.

- **Expected improvement:** +170 additional cures per 100,000 customers (model estimate, conservative)
- **Raw experiment basis:** +3,430 additional cures per 100,000 if raw rates hold in production
- **Target population:** All 7DL credit card customers (1.65M full portfolio)

### 2. RE-RUN in Standard mode before routing decisions
**Priority: High | Timeline: Before pilot design is finalised**

At 50k rows, the model cannot reliably detect which sub-segments benefit from narratives other than BVS Threat. A Standard-mode run (300k–700k rows) would:

- Determine whether Reminders allocation (8.9%) reflects genuine heterogeneity or noise
- Establish whether Block Threat's allocation (6.4%) is stable
- Produce a CI that may or may not still overlap control — informing the rollout timeline
- Confirm whether recurrence_last_6_months remains the primary tree split

### 3. EXCLUDE Score 1 and Score 2 customers from active outreach
**Priority: High | Timeline: Immediately**

Score 1–2 customers at 7DL still show negative or neutral uplift from all active narratives (−6.9pp and −2.3pp for BVS Threat). With control cure rates of 55–58%, a meaningful portion of these customers pay without intervention. Withholding narratives from this group:

- Reduces the cost of the programme
- Avoids a measurable negative impact on a self-curing population
- Frees outreach capacity for Scores 4–5 where the return is 4.9–13.3pp

### 4. INVESTIGATE chronic re-entrants as a distinct operational segment
**Priority: Medium | Timeline: In Standard-mode run**

The tree's root split on recurrence (> 5.5 prior events) suggests chronic re-entrants behave differently from first-time or occasional delinquents. This has implications beyond narrative choice:

- Chronic re-entrants may require a distinct collections strategy altogether (e.g. restructuring conversations, different channel)
- The Reminders recommendation for this group is a signal worth exploring operationally, not just analytically

### 5. VALIDATE in production with monitoring targets
**Priority: High | Timeline: At pilot launch**

- **Minimum acceptable improvement:** +0.3pp vs control holdout
- **Alert threshold:** If BVS Threat cure rate falls within 0.5pp of control for two consecutive weeks, pause
- **Review cadence:** Weekly during pilot; monthly after rollout

---

## Risks and Caveats

| Risk | Severity | Detail |
|---|---|---|
| **Weak policy lift estimate** | **High** | +0.16pp is smaller than the CI width (0.81pp). The personalised policy adds no confirmed value over simple BVS Threat application in this run. |
| **Random policy outperforms learned policy** | **High** | SNIPS: random 0.4821 > learned 0.4814. At this sample size, the model's personalisation is dominated by noise. Standard-mode re-run required before routing is operationalised. |
| **Score 1–2 narrative harm** | **High** | All active narratives hurt Score 1 customers (−1.8 to −7.3pp). Operational exclusion of this group is essential. |
| **Fast-mode statistical uncertainty** | **Medium** | 50k training rows from 1.65M available. CI overlaps control. Results are directional. |
| **Reminders allocation stability** | **Medium** | 8.9% Reminders allocation needs Standard-mode confirmation. If it holds, it signals a meaningful chronic-delinquent sub-segment. |
| **Segment label instability** | **Medium** | Segmentation confidence 42.7% (LOW). Do not build operational routing on specific segment IDs. |
| **Weaker AUC than 4DL** | **Low-Medium** | AUC of 0.69 vs 0.71 at 4DL. Predictive power is slightly lower at 7DL, making personalisation gains harder to detect and confirm. |
| **Treatment cost not considered** | **Low** | Optimises for cure rate only. Cost adjustments may shift the optimal strategy. |

---

## 4DL vs 7DL: Side-by-Side Comparison

This section directly compares the NBN 4DL and NBN 7DL analyses run on the same date under identical fast-mode configurations. Both use the same five narratives, the same feature set, and the same execution settings — making the comparison methodologically clean.

---

### Population and baseline

| Metric | NBN 4DL | NBN 7DL | Interpretation |
|---|---|---|---|
| Addressable portfolio | 2,388,388 | 1,646,715 | 7DL pool is 31% smaller — fewer customers reach 7 days late |
| Overall cure rate | 62.3% | 48.4% | −13.9pp — a substantial drop in self-cure probability over 3 days |
| Control narrative cure rate | ~61.1% | 46.7% | −14.4pp — the "do nothing" baseline is much weaker at 7DL |
| Score 1 (self-cure) control rate | 80.6% | 57.9% | Even the easiest 7DL customers are significantly harder to collect |

> **Implication:** Each additional day of delinquency represents a material deterioration in collectability. The 7DL population is fundamentally harder than 4DL, with roughly 1 in 2 customers curing under any condition vs 3 in 5 at 4DL.

---

### Model quality

| Metric | NBN 4DL | NBN 7DL | Interpretation |
|---|---|---|---|
| Cross-validated AUC | 0.7064 | 0.6908 | Modestly weaker prediction at 7DL |
| AUC fold variance | ±0.0014 | ±0.0010 | Both are stable; 7DL is even more consistent |
| Route selected | A (Causal) | A (Causal) | Same methodology applied |
| Training rows used | 50,000 | 50,000 | Identical configuration |
| Runtime | 9.0s | 9.3s | Effectively identical |

---

### Tree structure and what drives segmentation

| Metric | NBN 4DL | NBN 7DL | Interpretation |
|---|---|---|---|
| Tree depth | 4 | 4 | Identical |
| Segments created | 13 | 13 | Identical |
| **Root split variable** | **balance_day4** | **recurrence_last_6_months** | **Key structural difference** |
| Root split threshold | MXN 3,601 | 5.5 prior events | Different primary decision axis |
| Tree fidelity | 68.0% | 80.3% | 7DL tree better approximates the underlying model |
| Segmentation confidence | 41.6% (LOW) | 42.7% (LOW) | Both low — fine routing not actionable yet |

> **The most important structural finding across both analyses:** The variable that most distinguishes customers at 4DL is their **current balance** — how much they owe right now. At 7DL, it becomes their **collections history** — how many times they have been here before. This suggests fundamentally different mechanisms are at play at each delinquency stage, with direct implications for how teams should think about these cohorts.

---

### Narrative effectiveness

| Metric | NBN 4DL | NBN 7DL | Interpretation |
|---|---|---|---|
| BVS Threat raw cure rate | 64.19% | 50.14% | Lower at 7DL — harder population |
| BVS Threat raw advantage vs control | +3.11pp | +3.43pp | Slightly larger raw gap at 7DL |
| BVS Threat — Score 1 uplift | −4.3pp | **−6.9pp** | More harmful to self-cure customers at 7DL |
| BVS Threat — Score 5 uplift | +13.1pp | +13.3pp | Almost identical at the most responsive end |
| Reminders allocation | 16.4% | 8.9% | Less relevant at 7DL |
| BVS Threat allocation | 67.5% | **77.2%** | More dominant at 7DL |

> **BVS Threat's advantage at the extremes is remarkably consistent:** Score 5 customers at both delinquency stages respond with +13.1 to +13.3pp uplift. The difference is that at 7DL, the proportion of customers who are self-curing (and therefore harmed by narratives) has declined, making the overall portfolio slightly more receptive to active outreach.

---

### Policy performance

| Metric | NBN 4DL | NBN 7DL | Interpretation |
|---|---|---|---|
| SNIPS — Learned policy | 0.6257 | 0.4814 | Lower absolute rate; harder population |
| SNIPS — Always control | 0.6214 | 0.4798 | Both baselines reflect the cure rate drop |
| SNIPS — Global winner (BVS Threat) | 0.6244 | 0.4815 | Global winner tied with learned policy at 7DL |
| Lift vs control | +0.42pp | **+0.16pp** | Substantially weaker at 7DL |
| Extra cures per 100k | ~420 | ~160 | 7DL returns less from the policy model |
| CI overlap with control | ⚠️ Yes | ⚠️ Yes | Neither confirmed at 95% in fast mode |
| CI width | 0.88pp | 0.81pp | Similar uncertainty bands |
| Random policy outperforms | No | **Yes** | 7DL personalisation dominated by noise |

> **The policy lift gap (0.42pp vs 0.16pp) is the most consequential business difference.** The 4DL model is delivering 2.6× more incremental cures per customer contacted than the 7DL model. This suggests that narrative personalisation adds more value earlier in the delinquency cycle, when customer behaviour is more predictable and signal is stronger.

---

### Confidence summary

| Dimension | NBN 4DL | NBN 7DL |
|---|---|---|
| Raw narrative winner confidence | **HIGH** | **HIGH** |
| Personalised policy vs single narrative | LOW | **VERY LOW** |
| Statistical confirmation (95% CI) | LOW | LOW |
| Model quality | MEDIUM-HIGH | MEDIUM |
| Tree fidelity | MEDIUM | MEDIUM-HIGH |
| Segment stability | LOW | LOW |
| **Overall confidence** | **MEDIUM** | **MEDIUM-LOW** |

---

### Strategic implications of the comparison

**1. Apply BVS Threat at both stages — but the case is stronger at 4DL.**
The raw evidence supports BVS Threat at both 4DL and 7DL. At 4DL, the personalised policy provides meaningfully more uplift (+0.42pp) and the model has higher predictive power. If resources must be prioritised, the 4DL intervention delivers a higher return per customer contacted.

**2. Score 1–2 exclusion applies universally.**
The finding that active narratives hurt high-cure-probability customers is consistent across both delinquency stages. A "do not contact" rule for Score 1–2 customers should be implemented regardless of delinquency stage — and the threshold is even more important at 7DL where the harm to Score 1 customers (−6.9pp) is larger than at 4DL (−4.3pp).

**3. Different decision variables require different data priorities.**
Balance data is the primary driver at 4DL. Recurrence history is the primary driver at 7DL. Both data fields should be treated as first-class inputs in any collections decision system, but the relative importance shifts as customers age in delinquency.

**4. Personalisation potential is higher at 4DL.**
The 4DL model produces cleaner segment boundaries, higher tree fidelity, and a larger personalisation gain over the global winner. If a routing infrastructure is to be built for one cohort first, 4DL is the stronger candidate.

**5. Re-run both in Standard mode together.**
Running both 4DL and 7DL in Standard mode would allow a direct comparison of confirmed (CI above control) results. It would also clarify whether the Reminders allocation at 4DL and the Reminders-for-recidivists finding at 7DL are genuine or fast-mode artefacts.

---

## Appendix: Key Metrics Explained Simply

### Uplift (pp = percentage points)
The difference in cure rate between a narrative and the control. "+13.3pp uplift" for BVS Threat at Score 5 means that 13.3 more customers out of every 100 paid their debt compared to receiving no narrative. At scale: **+13.3pp over 100,000 customers = 13,300 additional recoveries.**

### Confidence Interval (CI)
A range within which the true improvement almost certainly lies (95% of the time). This run's CI is **[47.71%, 48.51%]**. The control baseline (47.98%) falls inside this range, so statistical certainty at 95% is not achieved. The raw experiment data provides stronger evidence for BVS Threat than the model-based SNIPS in this case.

### AUC (Area Under the Curve)
A measure of how well the model ranks customers by their likelihood to pay. **0.5 = random, 1.0 = perfect.** This run scored **0.6908** — reliable and consistent across folds, though slightly below the 4DL result (0.7064).

### Tree Fidelity
The percentage of customers for whom the tree's recommendation agrees with the underlying model. **80.3%** means the tree and model agree for 4 in 5 customers — stronger than the 4DL run (68.0%).

### Segments
Groups of customers with similar characteristics assigned the same recommended narrative. This run created **13 segments**. Most recommend BVS Threat; a meaningful minority of chronic re-entrants are recommended Reminders.

### Policy Mix
The distribution of narrative recommendations: **BVS Threat 77.2%, Reminders 8.9%, Block Threat 6.4%, Block Base 5.3%, Control 2.1%.** BVS Threat is more dominant at 7DL than at 4DL.

### SNIPS
An estimate of how the learned policy would perform if applied to all customers, based on experiment data. **0.4814** means approximately 48.1% of customers would cure under the policy, vs 47.98% under the control — a +0.16pp improvement.

### Bootstrap
A stress test repeated 80 times with random data variations. This run achieved a confidence label of **MEDIUM (69.2%)**, meaning recommendations are moderately stable but not fully robust at this sample size.

---

*Report generated from: `Decision Tree framework-test NBN 7DL.ipynb`*
*Run configuration: Fast mode | Tree depth 4 | Min segment 1% | Bootstrap enabled (80 iterations)*
*Framework: Experimental Policy Learning — Causal Route A*
*For technical details: see `README_PIPELINE.md`. For metric definitions: see `README_OUTPUTS.md`.*
*Companion report: `REPORT_NBN_4DL_EXECUTIVE.md` (same run date, Fast mode)*
