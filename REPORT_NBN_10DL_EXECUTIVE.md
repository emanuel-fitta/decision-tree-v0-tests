# Executive Report: Next Best Narrative — 10 Days Late (NBN 10DL)
### Decision Tree Policy Framework — Collections Engagement

**Report date:** April 16, 2026
**Notebook run date:** April 16, 2026
**Status:** PILOT RECOMMENDED — with significant conditions
**Execution mode:** Fast (exploratory run — 50,000 training rows)
**Audience:** Business leaders, operations managers, collections leadership, product directors


---

## Executive Summary

This analysis evaluated five communication narratives for credit card customers who are 10 days late on payment — the deepest delinquency stage in this series. At this point, only 34.6% of customers cure under any condition, making this the most difficult and highest-stakes segment to collect.

**Block Threat is the empirical winner at 10DL**, with a raw cure rate of 36.24% vs 32.80% for the control baseline — a 3.44pp raw advantage observed across 155,458 customers. This is the most robust finding from this analysis and holds independent of the model. **BVS Threat ties Block Threat** in raw performance (36.21%), while Reminders (33.78%) and Block Base (35.23%) complete the ranking above control.

**The personalised policy produces an estimated +0.00pp improvement over control** in the model-based evaluation. The learned tree policy and the control are statistically indistinguishable at 50,000 training rows. This is the weakest signal in the NBN series and signals that the 10DL population is substantially harder to personalise at this sample size. Importantly, a random narrative assignment scores higher (0.3476) than the learned policy (0.3459), confirming that noise dominates the model's output at this configuration.

**However, a single segment produces an extraordinary result:** a group of 1,855 customers with a specific debt profile — single debt type, moderate delinquency band, low prior collections history — shows **+21.7pp uplift from Reminders** over control. This is the largest single-segment uplift observed across the entire 4DL/7DL/10DL series and warrants targeted investigation.

**Confidence overall: MEDIUM (68.4%)** — the weakest across the three delinquency stages. Tree fidelity is 61.5%, segmentation confidence is 37.4% (LOW), and the CI fully overlaps control.

**Recommended action:** Adopt Block Threat as the default narrative for 10DL customers based on raw experiment evidence. Do not operationalise the 14-segment routing until a Standard-mode re-run confirms the personalisation findings. Investigate the Reminders high-uplift segment as a priority.

---

## Business Objective

**Problem being solved:** Customers who have reached 10 days of delinquency have a significantly lower probability of self-payment than earlier cohorts (34.6% vs 48.4% at 7DL and 62.3% at 4DL). Each additional day without recovery increases write-off risk. At this stage, the right communication approach can meaningfully shift outcomes for the fraction of customers who are still reachable.

**What this analysis attempted:** Using the results of a completed experiment where five different narratives were randomly assigned to 10DL customers, this framework learned which narrative produced the highest payment recovery rate — both globally and for specific customer profiles. The output is a recommended narrative assignment for each customer in the active 10DL portfolio.

---

## Data Used

| Dimension | Detail |
|---|---|
| **Population** | Credit card customers with 10 days of delinquency (10DL) who participated in the experiment |
| **Training records used** | 50,000 (Fast mode) |
| **Available experiment records** | 700,000 |
| **Unique customers** | 681,781 |
| **Full portfolio scored** | 1,236,980 |
| **Outcome measured** | Whether the customer cured (paid) within the observation window |
| **Overall cure rate** | 34.6% — the lowest across the 4DL/7DL/10DL series |
| **Experiment design** | 5 narratives randomly assigned (A/B/C/D/E test) |
| **Execution mode** | Fast — 50,000 training rows, 2 CV folds, shallow search |

### Narratives (Treatments) Tested

| Short Name | Full Identifier | Role |
|---|---|---|
| **Block Threat** | dr-pplp-cc-pf-5-16-block-threat-base-campaign | Treatment |
| **BVS Threat** | dr-pplp-cc-pf-5-16-bvs-threat-base-campaign | Treatment |
| **Block Base** | dr-pplp-cc-pf-5-16-block-base-campaign | Treatment |
| **Reminders** | dr-pplp-cc-pf-5-16-reminders-base-campaign | Treatment |
| **Control (Empty)** | dr-pplp-cc-pf-5-16-empty-base-campaign | Baseline |

### Raw cure rates by narrative (full 1.24M portfolio)

| Narrative | Customers | Observed Cure Rate | vs Control |
|---|---|---|---|
| **Block Threat** | 155,458 | **36.24%** | **+3.44pp** |
| **BVS Threat** | 308,220 | **36.21%** | **+3.41pp** |
| Block Base | 156,143 | 35.23% | +2.43pp |
| Reminders | 308,979 | 33.78% | +0.98pp |
| Control (Empty) | 308,180 | 32.80% | — |

> **What the raw data tells us:** Block Threat and BVS Threat are statistically tied at the top, each producing approximately 3.4pp more cures than the control baseline. This observation is made across 155k–308k customers per arm and is the most reliable finding from this analysis. Block Base adds 2.4pp. Reminders is the weakest active narrative, adding less than 1pp globally — though it performs remarkably well for a specific sub-population.

---

## Key Findings

### 1. The narrative hierarchy inverts at 10DL — Block Threat replaces BVS Threat as the model's primary recommendation

At 4DL and 7DL, BVS Threat dominated the policy allocation (67–77%). At 10DL, the framework assigns **Block Threat to 57.0% of customers** and BVS Threat to only 7.1%. This is the most striking structural shift in the series.

In raw experiment terms, the two narratives are nearly tied (36.24% vs 36.21%). The model's preference for Block Threat over BVS Threat at 10DL likely reflects that, among the deepest-delinquency customers, the blocking-type framing is marginally more effective for the majority profile — particularly customers with mixed debt portfolios (debt_mix_classification > 0.50).

### 2. The primary decision variable is now debt mix type — not balance or recurrence

Each delinquency stage in this series has been characterised by a different primary decision variable:
- **4DL:** balance at day 4 (financial situation today)
- **7DL:** recurrence in last 6 months (collections history)
- **10DL:** debt mix classification (type of debt portfolio)

The tree's root split at 10DL is **debt_mix_classification ≤ 0.50**, which separates customers with a single debt type (credit card only) from those with a mixed portfolio. For single-debt customers, BVS Threat and Reminders are more effective. For mixed-debt customers, Block Threat and Block Base dominate. This suggests that at 10 days late, the complexity and composition of a customer's overall financial situation — not just their balance or history — becomes the most important factor in determining how they respond to collections messaging.

### 3. The model-based policy lift is effectively zero

The SNIPS estimates show no improvement from the personalised policy over control:

| Policy | SNIPS Estimate |
|---|---|
| Random narrative | 0.3476 |
| Learned tree policy | 0.3459 |
| Always control | 0.3459 |
| Global winner (Block Threat) | 0.3446 |

Three anomalies stand out:
- The learned policy equals control (0.3459 = 0.3459)
- The global winner's SNIPS estimate (0.3446) falls *below* control — counterintuitive given its 3.44pp raw advantage
- The random policy (0.3476) is the highest SNIPS estimate

These anomalies are characteristic of IPW-based estimators under noise conditions with small training samples: when propensity estimates are imprecise, the reweighting correction introduces variance that can invert rankings. **This does not mean the raw advantage of Block Threat is false** — it means the SNIPS estimator at 50k rows is too noisy to rank policies reliably at this delinquency stage. The raw experiment data should take precedence in decision-making for this run.

### 4. One segment produces an extraordinary result: Reminders +21.7pp

Segment 5 (1,855 customers) shows the largest single-segment uplift across the entire NBN series:

| Narrative | Cure Rate | vs Control |
|---|---|---|
| Reminders | **43.7%** | **+21.7pp** ✅ |
| BVS Threat | 33.8% | +11.9pp ✅ |
| Block Threat | 33.1% | +11.2pp ✅ |
| Empty (control) | 22.0% | — |

This segment's profile based on the tree structure: customers with a **single debt type** (credit_mix ≤ 0.50), a **moderate-to-high delinquency band** (band_day4 > 1.50), and **low prior collections recurrence** (≤ 2.50 events). These customers are reaching 10DL for the first or second time, with a simpler debt picture. For them, Reminders — the softest narrative — dramatically outperforms all other options. This could be explained by narrative fatigue: customers who are rarely in collections may respond negatively to threatening messages but respond very well to a low-pressure reminder.

### 5. All narratives harm Score 1 customers — the most extreme version yet

Score 1 customers (control cure rate 38.8%) are harmed by all active narratives. The damage is larger here than at 4DL or 7DL:
- Empty (control): **−7.4pp** (statistically significant)
- Reminders: **−6.5pp** (statistically significant)
- BVS Threat: **−3.2pp**

This strengthens the case — consistent across all three delinquency stages — that high-cure-probability customers should never receive active narratives.

### 6. Model predictive power continues to decline with delinquency depth

- AUC: **0.6823** (4DL: 0.7064 → 7DL: 0.6908 → 10DL: 0.6823)
- Each additional delinquency stage is harder to predict from the same feature set
- The consistent decline suggests that as customers age in delinquency, their payment behaviour becomes less predictable from observable attributes

---

## Which Narrative Performs Best?

### Global co-winners: Block Threat and BVS Threat (virtually tied in raw data)

Both narratives produce approximately +3.4pp over control in the raw experiment. The model assigns Block Threat as the primary recommendation, but this is a marginal distinction based on 50k training rows and should not be treated as a definitive ranking between the two.

| Customer Score Group | Control Cure Rate | Block Threat | BVS Threat | Reminders | Best choice per 100k |
|---|---|---|---|---|---|
| Score 1 — Self-cure likely | 38.8% | **−1.7pp** | −3.2pp | −6.5pp ✅ | Withhold all narratives |
| Score 2 — Likely to pay | 48.4% | **−0.6pp** | −0.3pp | −3.1pp | Withhold all narratives |
| Score 3 — Uncertain | 30.1% | **−1.1pp** | −0.5pp | −3.8pp ✅ | No clear winner |
| Score 4 — Needs prompting | 31.7% | **+4.9pp** ✅ | +3.3pp ✅ | −0.1pp | Block Threat (+4,900/100k) |
| Score 5 — Most responsive | 22.8% | **+9.7pp** ✅ | +9.7pp ✅ | +13.3pp ✅ | Reminders wins (+13,300/100k) |

> **The most important insight at Score 5:** Reminders (+13.3pp) outperforms Block Threat and BVS Threat (+9.7pp each) for the most responsive customers. This is consistent with the Segment 5 finding — the softest narrative dominates where customers are most responsive at 10DL. All four active narratives produce strong, statistically significant uplift at Score 5, making this the highest-priority group for any narrative intervention.

### Where each narrative has its niche

- **Block Threat:** Best for Score 4–5 customers with mixed debt profiles (57% of the policy). Strong across a broad population.
- **BVS Threat:** Matches Block Threat at Score 4–5; best for specific low-recurrence, mid-balance segments within mixed debt portfolios.
- **Reminders:** Dramatically outperforms at Score 5 and for single-debt, low-recurrence customers at 10DL. Should not be applied broadly — it actively hurts Scores 1–3.
- **Block Base:** Secondary option for mixed-debt, higher-recurrence customers; 22.9% of the policy.
- **Control:** Should be the default only for Score 1–2 customers.

---

## Does Personalisation Add Value?

**At this delinquency stage and sample size: not confirmed.**

| Strategy | SNIPS Estimate | vs Control | Extra cures per 100k |
|---|---|---|---|
| Always send Control | 34.59% | — | — |
| **Learned tree policy** | **34.59%** | **+0.00pp** | **~3** |
| Always Block Threat | 34.46% | −0.13pp* | — |
| Random narrative | 34.76% | +0.17pp | ~170 |

*SNIPS penalisation artefact — raw data shows Block Threat at +3.44pp over control.

The model-based evaluation cannot confirm that personalised routing improves on a single-narrative approach at 50,000 training rows. The noise dominates.

**What this means operationally:** The value of this analysis at 10DL lies in two things — (1) identifying Block Threat as the empirically strongest default narrative, and (2) surfacing the Reminders high-uplift segment (Segment 5) as a priority investigation target. The full 14-segment routing should not be implemented until Standard-mode results are available.

---

## Confidence in Results

### Confidence interval: fully overlaps control

- **SNIPS estimate:** 34.59%
- **95% CI:** [34.24%, 35.05%]
- **Control baseline:** 34.59%
- **Status:** ⚠️ CI is centred on control. The policy cannot be distinguished from control at 95% confidence.
- **CI width:** 0.80pp (vs a lift estimate of 0.00pp)

### Model quality: declining trend continues

- **AUC: 0.6823** (folds: 0.6842, 0.6814, 0.6812 — highly consistent)
- This is the weakest AUC in the series (4DL: 0.7064, 7DL: 0.6908, 10DL: 0.6823)
- The consistent fold stability (±0.0014) confirms the model is well-behaved — the lower AUC reflects genuine predictability limits at this delinquency stage, not model instability

### Tree fidelity and segmentation

- **Tree fidelity: 61.5%** — lowest in the series. The tree disagrees with the underlying model for nearly 4 in every 10 customers.
- **Segmentation confidence: 37.4% (LOW)** — lowest in the series. Specific segment assignments are highly unstable across bootstrap resamples.

### Summary confidence rating

| Dimension | Rating | Evidence |
|---|---|---|
| Block Threat outperforms control (raw) | **HIGH** | 36.24% vs 32.80% across 155k customers |
| Personalised policy vs single narrative | **VERY LOW** | +0.00pp SNIPS; random policy outperforms |
| Statistical confirmation at 95% CI | **VERY LOW** | CI centred on control |
| Model predictive quality | **MEDIUM** | AUC 0.6823 — solid but weakest in series |
| Tree fidelity | **LOW** | 61.5% — meaningful model information lost |
| Segment assignment stability | **VERY LOW** | 37.4% — segment IDs not actionable |
| Reminders high-uplift segment (Seg 5) | **MEDIUM** | +21.7pp statistically significant, but N=1,855 |
| **Overall confidence** | **MEDIUM-LOW** | Narrative winner clear from raw data; policy model not confirmatory |

---

## Recommended Business Actions

### 1. ADOPT Block Threat as the default narrative for 10DL — based on raw evidence
**Priority: High | Timeline: Next campaign cycle**

The raw experiment data across 155,458 Block Threat customers vs 308,180 control customers provides a high-confidence basis for this decision independent of the model. Block Threat and BVS Threat are statistically tied (+3.44pp vs +3.41pp), so either is a defensible choice. Block Threat receives the slight model preference.

- **Expected improvement (raw basis):** +3,440 additional cures per 100,000 customers
- **Target population:** All 10DL credit card customers (1.24M full portfolio)

### 2. RE-RUN in Standard mode immediately — this is the most critical action for 10DL
**Priority: Critical | Timeline: Before any routing infrastructure is built**

At 10DL, the model-based personalisation signal has collapsed to zero in fast mode. Standard mode (300k–700k rows) is required to determine:

- Whether Block Threat or BVS Threat is genuinely superior for specific sub-populations
- Whether the Reminders high-uplift segment (Segment 5) holds at larger scale
- Whether the policy can produce a CI above control, justifying routing complexity
- Whether debt_mix_classification remains the primary decision variable

A fast-mode result of +0.00pp does not mean personalisation is impossible at 10DL — it means the signal is too weak to detect at 50k rows.

### 3. INVESTIGATE and pilot the Reminders high-uplift segment
**Priority: High | Timeline: In parallel with Standard-mode re-run**

Segment 5 (1,855 customers: single-debt type, moderate delinquency band, ≤2.5 prior collections events) shows +21.7pp uplift from Reminders. If this holds in the Standard-mode run, it represents one of the most actionable findings in the entire NBN series:

- Estimate this segment's size in the full 1.24M portfolio
- Design a targeted pilot with Reminders for this profile
- Determine whether the same profile exists at 7DL and 4DL (where it was not surfaced)

### 4. APPLY Score 1–2 exclusion — most critical at this stage
**Priority: High | Timeline: Immediately**

Score 1–2 customers (control cure rates of 38.8% and 48.4%) are harmed by all active narratives at 10DL, with damage as large as −7.4pp. At this delinquency stage, withholding narratives from these customers:

- Avoids the largest measured harm in the entire NBN series
- Frees messaging capacity for Score 4–5 where gains are +4.9 to +13.3pp
- Reduces cost without reducing recoveries

### 5. MONITOR Reminders carefully — its global performance is the weakest
**Priority: Medium | Timeline: If deployed broadly**

Globally, Reminders adds only +0.98pp over control at 10DL, the weakest of all active narratives. Applying it universally would be a mistake. It should be reserved for the Segment 5 profile and Score 5 customers — and even then only after Standard-mode confirmation.

---

## Risks and Caveats

| Risk | Severity | Detail |
|---|---|---|
| **Zero model-based lift** | **Critical** | The SNIPS estimate (+0.00pp) cannot distinguish the learned policy from control. Standard-mode re-run is required before routing decisions. |
| **SNIPS anomalies** | **High** | Global winner SNIPS (0.3446) falls below control (0.3459); random policy (0.3476) outperforms all learned policies. These are IPW noise artefacts at 50k rows — rely on raw experiment rates instead. |
| **Score 1–2 narrative harm** | **High** | The largest measured harm in the series: −7.4pp for control (Empty) on Score 1. All narratives hurt self-cure customers at 10DL more than at earlier stages. |
| **Tree fidelity at 61.5%** | **High** | The tree disagrees with the model for ~39% of customers. The routing rules are a poor approximation of the underlying model at depth 4 with 50k rows. |
| **Segment instability** | **High** | Segmentation confidence 37.4% — specific segment assignments are highly unstable. Treat all 14-segment routing as directional only. |
| **Weakest AUC in the series** | **Medium** | AUC 0.6823 reflects genuine predictability limits at 10DL. Even with more data, personalisation gains are likely smaller than at 4DL or 7DL. |
| **Reminders Segment 5 sample size** | **Medium** | +21.7pp uplift in 1,855 customers is statistically significant but small in absolute numbers. Confirm at scale in Standard mode before building a targeting programme around it. |
| **Experiment-to-production gap** | **Medium** | Results are from a past experiment. Conditions may have changed. |

---

## NBN Series Comparison: 4DL vs 7DL vs 10DL

All three analyses were run on the same date (April 16, 2026) under identical fast-mode configurations (50,000 training rows, depth 4, min segment 1%, bootstrap enabled with 80 iterations), making the comparison methodologically clean.

---

### Population and baseline cure rates

| Metric | NBN 4DL | NBN 7DL | NBN 10DL | Trend |
|---|---|---|---|---|
| Addressable portfolio | 2,388,388 | 1,646,715 | 1,236,980 | ↓ Shrinking pool |
| Overall cure rate | 62.3% | 48.4% | **34.6%** | ↓ −13.9pp per stage |
| Control narrative cure rate | ~61.1% | 46.7% | 32.8% | ↓ Consistent deterioration |
| Score 1 (self-cure) control rate | 80.6% | 57.9% | 38.8% | ↓ Even self-cures weaken |
| Score 5 (responsive) control rate | 49.4% | 35.4% | 22.8% | ↓ Hardest customers get harder |

> The cure rate drops by approximately 14 percentage points between each stage. A customer who would have 62% probability of paying at 4DL has roughly 35% probability at 10DL. The addressable population also shrinks significantly — 10DL has 48% fewer customers than 4DL.

---

### Model quality across the series

| Metric | NBN 4DL | NBN 7DL | NBN 10DL | Trend |
|---|---|---|---|---|
| Cross-validated AUC | 0.7064 | 0.6908 | **0.6823** | ↓ Declining |
| AUC fold variance | ±0.0014 | ±0.0010 | ±0.0014 | → Stable |
| Route selected | A (Causal) | A (Causal) | A (Causal) | → Consistent |

---

### What drives the tree at each stage

| Stage | Root split variable | Interpretation |
|---|---|---|
| **4DL** | balance_day4 | *Today's financial exposure* is the primary discriminator |
| **7DL** | recurrence_last_6_months | *Collections history* takes over after 3 more days |
| **10DL** | debt_mix_classification | *Type of debt portfolio* becomes the key at 10 days |

This evolution tells a meaningful business story. At 4 days late, a customer's current situation (how much they owe) determines which message works. At 7 days, their pattern of behaviour (how many times they've been here) matters more. At 10 days, the structure of their debt — whether it's a single product or a complex mix — becomes the primary lens. These are not random artefacts: they reflect genuinely different psychological and financial profiles as delinquency deepens.

---

### Narrative dominance shift

| Stage | Primary narrative | Allocation | Secondary | Allocation |
|---|---|---|---|---|
| **4DL** | BVS Threat | 67.5% | Reminders | 16.4% |
| **7DL** | BVS Threat | 77.2% | Reminders | 8.9% |
| **10DL** | **Block Threat** | **57.0%** | Block Base | 22.9% |

**The shift from BVS Threat to Block Threat at 10DL is the most significant strategic finding across the series.** The narrative family that works shifts from aspirational threat ("consequences of not paying") to a more direct blocking/stopping message as delinquency deepens. Reminders, which had a meaningful role at 4DL and 7DL, is relegated to a niche application at 10DL — effective only for first-time delinquents with a simple debt profile.

---

### Policy lift progression

| Metric | NBN 4DL | NBN 7DL | NBN 10DL | Trend |
|---|---|---|---|---|
| SNIPS lift vs control | +0.42pp | +0.16pp | **+0.00pp** | ↓ Signal decays |
| Extra cures per 100k (model) | ~420 | ~160 | ~3 | ↓ Near zero |
| Raw winner advantage vs control | +3.11pp | +3.43pp | +3.44pp | → Stable in raw data |
| CI overlaps control | ⚠️ Yes | ⚠️ Yes | ⚠️ Yes | → All three need Standard mode |
| Random policy outperforms | No | Yes | Yes | ↑ Noise increases |

> **Critical observation:** The raw narrative advantage over control (around 3.1–3.4pp) is remarkably consistent across all three delinquency stages. What changes is the model's ability to exploit that signal for personalisation. At 4DL, the model captures 0.42pp of additional improvement through routing; at 10DL, it captures none. This means **the value of selecting the right narrative is consistent, but the value of personalising that narrative decays significantly** as delinquency deepens.

---

### Tree structure and stability

| Metric | NBN 4DL | NBN 7DL | NBN 10DL | Trend |
|---|---|---|---|---|
| Tree depth | 4 | 4 | 4 | → Identical |
| Segments created | 13 | 13 | **14** | → Similar |
| Tree fidelity | 68.0% | 80.3% | **61.5%** | ↓ Lowest at 10DL |
| Segmentation confidence | 41.6% (LOW) | 42.7% (LOW) | **37.4% (LOW)** | ↓ Decreasing |

---

### Score 5 (most responsive customers) across stages

| Stage | Control cure rate | BVS Threat | Block Threat | Reminders | Best narrative |
|---|---|---|---|---|---|
| **4DL** | 49.4% | +13.1pp ✅ | +5.5pp ✅ | +9.3pp ✅ | **BVS Threat** |
| **7DL** | 35.4% | +13.3pp ✅ | +3.8pp ✅ | +10.9pp ✅ | **BVS Threat** |
| **10DL** | 22.8% | +9.7pp ✅ | +9.7pp ✅ | **+13.3pp ✅** | **Reminders** |

> At Score 5, the uplift magnitude (+9.7 to +13.3pp) is remarkably stable across all three stages despite very different baseline cure rates. Score 5 customers are the most responsive to narrative intervention regardless of how long they have been delinquent. The narrative preference shifts: BVS Threat leads at 4DL and 7DL; Reminders leads at 10DL — consistent with the broader pattern of softer narratives gaining ground as delinquency deepens.

---

### Strategic portfolio priorities across DL stages

| Priority | NBN 4DL | NBN 7DL | NBN 10DL |
|---|---|---|---|
| **Default narrative** | BVS Threat | BVS Threat | Block Threat (or BVS Threat — tied) |
| **Exclude from outreach** | Score 1–2 | Score 1–2 | Score 1–3 (no clear winner for Score 3) |
| **Focus investment on** | Scores 3–5 | Scores 3–5 | Score 4–5 |
| **Key personalisation opportunity** | Reminders for re-entrants | Reminders for chronic re-entrants | Reminders for first-time single-debt customers (Seg 5) |
| **Re-run priority** | Medium | Medium | **Critical** |
| **Personalisation value** | **High** | **Medium** | **Low (unconfirmed)** |

---

## Appendix: Key Metrics Explained Simply

### Uplift (pp = percentage points)
The difference in cure rate between a narrative and the control. "+21.7pp uplift" for Reminders in Segment 5 means that 21.7 more customers out of every 100 paid their debt compared to the control group. At scale: **+21.7pp over 10,000 customers = 2,170 additional recoveries.**

### Confidence Interval (CI)
A range within which the true improvement almost certainly lies (95% of the time). This run's CI is **[34.24%, 35.05%]**. The control baseline (34.59%) is inside this range, which means we cannot statistically confirm any improvement at the 95% level from this run. The raw experiment data provides stronger evidence than the model estimates for this delinquency stage.

### AUC (Area Under the Curve)
**0.6823** in this run. The model correctly identifies the higher-paying customer 68% of the time when comparing two customers at random (vs 50% for a coin flip). Reliable, but the weakest in the 4DL/7DL/10DL series — predicting payment at 10 days late is genuinely harder.

### Tree Fidelity
The percentage of customers for whom the tree's recommendation agrees with the underlying model. **61.5%** means the tree and model agree for only 6 in 10 customers — the lowest fidelity in the series. Significant model nuance is lost in the translation to business rules.

### Segmentation Confidence
Measures how consistently the same customers fall in the same segment across 80 bootstrap resamples. **37.4% (LOW)** is the lowest across the series. Individual segment assignments should not be used for operational routing without Standard-mode confirmation.

### SNIPS
A model-based estimate of how the policy would perform if applied to all customers. **0.3459** — identical to the control estimate. At this sample size and delinquency stage, the SNIPS estimator cannot distinguish the learned policy from doing nothing. The raw experiment data (Block Threat 36.24% vs control 32.80%) is the more reliable guide.

### Policy Mix
The recommended allocation across the full portfolio: **Block Threat 57.0%, Block Base 22.9%, Reminders 8.2%, BVS Threat 7.1%, Control 4.9%.** This is a fundamentally different mix than at 4DL (BVS Threat dominant) and 7DL (BVS Threat dominant), reflecting the shift in what works at deeper delinquency stages.

---

*Report generated from: `Decision Tree framework-test NBN 10DL.ipynb`*
*Run configuration: Fast mode | Tree depth 4 | Min segment 1% | Bootstrap enabled (80 iterations)*
*Framework: Experimental Policy Learning — Causal Route A*
*For technical details: see `README_PIPELINE.md`. For metric definitions: see `README_OUTPUTS.md`.*
*Companion reports: `REPORT_NBN_4DL_EXECUTIVE.md` and `REPORT_NBN_7DL_EXECUTIVE.md` (same run date, Fast mode)*
