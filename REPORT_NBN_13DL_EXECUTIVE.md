# Executive Report: Next Best Narrative — 13 Days Late (NBN 13DL)
### Decision Tree Policy Framework — Collections Engagement

**Report date:** April 16, 2026
**Notebook run date:** April 16, 2026
**Status:** PILOT RECOMMENDED — with very significant conditions
**Execution mode:** Fast (exploratory run — 50,000 training rows)
**Audience:** Business leaders, operations managers, collections leadership, product directors


---

## Executive Summary

This analysis evaluated four communication narratives for credit card customers who are 13 days late on payment — the deepest delinquency stage in the NBN series. At this point, only **21.2% of customers cure under any condition**, making this the most challenging population in the series and one where the expected return from any intervention is inherently modest.

**Block Base is the empirical winner**, with a raw cure rate of 22.76% vs 18.07% for the control (Empty) — a 4.69pp raw advantage across 478,536 customers, the largest arm in this experiment by far. BVS Threat (21.20%) and Reminders (19.17%) also outperform the control. Block Threat was not included in this experiment.

**The policy framework assigns 98.8% of customers to Block Base** — a near-total collapse of personalisation. The tree produced only 4 segments at depth 3 (versus 13–14 at prior stages), and all but one segment recommend Block Base. The sole exception is Segment 3 (827 customers) where BVS Threat shows a statistically significant **+9.0pp uplift**.

**The model-based lift estimate is +0.09pp** — barely above zero and within the noise of the confidence interval. The learned tree policy (0.2229) marginally outperforms always-control (0.2220), but the difference is not statistically confirmable at 95%. The policy is essentially equivalent to applying Block Base universally.

**A technical anomaly is present:** all feature importance scores are reported as 0.0, and the model engine fell back from LightGBM to HistGradientBoosting. This indicates the predictive signal at 13DL is at or near the boundary of what is reliably detectable with 50,000 training rows using this feature set.

**Confidence overall: MEDIUM (65.3%)** — the lowest in the series. Despite this, the framework's output is operationally simple and actionable: **apply Block Base universally to 13DL customers**, and investigate whether the Segment 3 BVS Threat opportunity holds at scale.

---

## Business Objective

**Problem being solved:** Customers reaching 13 days of delinquency represent the most advanced stage of early collections contact. With a baseline cure rate of 21.2%, roughly 4 in 5 customers will not cure regardless of the narrative sent. The business question is whether the right narrative can meaningfully shift the remaining recoverable fraction, and whether any sub-population exists for whom personalisation adds material value.

**What this analysis attempted:** Using the results of a completed experiment with four narratives randomly assigned to 13DL customers, the framework learned which narrative best improves recovery — both globally and by customer profile.

---

## Data Used

| Dimension | Detail |
|---|---|
| **Population** | Credit card customers with 13 days of delinquency (13DL) who participated in the experiment |
| **Training records used** | 50,000 (Fast mode) |
| **Available experiment records** | 700,000 |
| **Unique customers** | 689,721 |
| **Full portfolio scored** | 930,151 |
| **Outcome measured** | Whether the customer cured (paid) within the observation window |
| **Overall cure rate** | **21.2%** — the lowest in the 4DL/7DL/10DL/13DL series |
| **Experiment design** | **4 narratives** randomly assigned — Block Threat was not included |
| **Execution mode** | Fast — 50,000 training rows, 2 CV folds, shallow search |
| **Model engine** | HistGradientBoosting (LightGBM fallback — signal too weak) |

### Narratives (Treatments) Tested

| Short Name | Full Identifier | Role | In prior stages? |
|---|---|---|---|
| **Block Base** | dr-pplp-cc-pf-5-16-block-base-campaign | Treatment | Yes (4DL/7DL/10DL) |
| **BVS Threat** | dr-pplp-cc-pf-5-16-bvs-threat-base-campaign | Treatment | Yes (4DL/7DL/10DL) |
| **Reminders** | dr-pplp-cc-pf-5-16-reminders-base-campaign | Treatment | Yes (4DL/7DL/10DL) |
| **Control (Empty)** | dr-pplp-cc-pf-5-16-empty-base-campaign | Baseline | Yes (4DL/7DL/10DL) |
| ~~Block Threat~~ | ~~dr-pplp-cc-pf-5-16-block-threat-base-campaign~~ | ~~Not available~~ | Was 57% at 10DL |

> **The absence of Block Threat is operationally significant.** Block Threat was the recommended narrative for 57% of 10DL customers. Its absence from this experiment means we cannot directly test whether the strategy that works best at 10DL continues to outperform at 13DL. Any comparison between 10DL and 13DL narrative effectiveness must account for this.

### Raw cure rates by narrative (full 930k portfolio)

| Narrative | Customers | Observed Cure Rate | vs Control |
|---|---|---|---|
| **Block Base** | 478,536 | **22.76%** | **+4.69pp** |
| BVS Threat | 150,811 | 21.20% | +3.13pp |
| Reminders | 150,563 | 19.17% | +1.10pp |
| Control (Empty) | 150,241 | 18.07% | — |

> **Note on experiment design:** Block Base had more than 3× as many customers as BVS Threat, Reminders, or Control (~478k vs ~150k each). This asymmetric allocation provides a high-confidence estimate for Block Base's performance but may affect the balance of IPW-based estimates in the SNIPS evaluation.

---

## Key Findings

### 1. Block Base is the clear empirical winner — but the margin over BVS Threat is modest

Block Base leads the raw ranking with 22.76% vs 21.20% for BVS Threat — a gap of only 1.56pp. Both substantially outperform the control (18.07%). The model's near-total assignment of Block Base (98.8%) amplifies this marginal advantage into a universal recommendation, largely because no treatment showed consistent superiority over Block Base across the majority of customer profiles.

### 2. The policy has collapsed — personalisation is near-zero at 13DL

| Stage | Segments | Dominant narrative | Allocation |
|---|---|---|---|
| 4DL | 13 | BVS Threat | 67.5% |
| 7DL | 13 | BVS Threat | 77.2% |
| 10DL | 14 | Block Threat | 57.0% |
| **13DL** | **4** | **Block Base** | **98.8%** |

The tree at 13DL contains only 4 leaves and collapsed to depth 3 despite a depth-4 setting. The framework found insufficient evidence to justify splitting the population further — essentially concluding that Block Base is the best available option for almost everyone. This is not a failure of the framework; it is an honest result given the weak signal and the narrow gaps between narrative performance at this delinquency stage.

### 3. Feature importance is all zeros — a model signal warning

All seven feature importance scores returned 0.0. This occurred alongside the model engine falling back from LightGBM to HistGradientBoosting, which uses a different importance calculation. The practical interpretation: **the predictive model at 13DL was unable to reliably learn which customer features drive treatment response differences at 50,000 training rows.** The model made predictions, but could not attribute them to specific features in a meaningful way.

This does not invalidate the raw experiment findings (Block Base is still empirically best). It does invalidate any segment-level personalisation claims that rely on the model's learned feature weights.

### 4. The only confirmed personalisation opportunity: Segment 3 (827 customers)

Segment 3 is the single outlier in an otherwise uniform policy:

| Narrative | Cure Rate | vs Block Base |
|---|---|---|
| **BVS Threat** | **29.6%** | **+9.0pp** ✅ (p < 0.05) |
| Reminders | 25.6% | +4.9pp ⚠️ |
| Empty (control) | 17.8% | −2.8pp ⚠️ |
| Block Base (reference) | 20.6% | — |

The profile of Segment 3 customers (from the tree structure): single debt type (debt_mix_classification ≤ 0.50), high prior recurrence (> 4.5 prior collections events in the last 6 months), and high balance at day 4 (> MXN 1,150). These are chronic high-balance delinquents with a single credit product — a specific profile for whom the assertive BVS Threat messaging substantially outperforms the standard Block Base approach.

At 930,151 total portfolio customers, this segment likely represents a small but identifiable sub-population worth targeting distinctly.

### 5. All narratives underperform control for low-model-score customers

Consistent with every prior stage in the series, customers with high baseline cure probabilities (low model scores, Score 1–4) are harmed or unaffected by all active narratives compared to the control:

| Score Group | Control Rate | Block Base | BVS Threat | Reminders |
|---|---|---|---|---|
| Score 1 — Lowest model score | 19.8% | −5.0pp ✅ | −5.0pp ✅ | −4.5pp ✅ |
| Score 2 | 23.2% | −3.1pp ✅ | −3.1pp ✅ | −5.2pp ✅ |
| Score 3 | 23.7% | −2.1pp ⚠️ | −2.1pp ⚠️ | −4.4pp ✅ |
| Score 4 | 26.5% | −1.0pp ⚠️ | −1.0pp ⚠️ | −3.7pp ✅ |
| Score 5 — Highest model score | 21.3% | **+2.5pp** ✅ | **+2.5pp** ✅ | −2.0pp ⚠️ |

Only at Score 5 — the customers the model considers most responsive — do Block Base and BVS Threat produce positive uplift (+2.5pp each). At every other score level, the control (no narrative) is at least as good as any active treatment. **At 13DL, withholding narratives from Scores 1–4 is not just advisable — it is the highest-value action available.**

### 6. AUC continues to decline — the predictability floor is approaching

- AUC: **0.6787** (folds: 0.6796, 0.6790, 0.6774)
- This is the weakest AUC in the series (4DL: 0.7064 → 7DL: 0.6908 → 10DL: 0.6823 → 13DL: 0.6787)
- The decline is slowing (−0.0036 from 10DL to 13DL vs −0.0085 from 4DL to 7DL), suggesting the model may be approaching a floor around 0.67–0.68 for this feature set
- The fold variance is very tight (±0.0009), confirming model stability despite weak signal

---

## Which Narrative Performs Best?

### Global winner: Block Base (with BVS Threat as a close second)

Block Base leads the raw experiment at 22.76% cure rate. However, its 1.56pp advantage over BVS Threat (21.20%) is modest, and the policy of recommending Block Base to 98.8% of customers is essentially equivalent to applying it universally. There is no strong evidence that Block Base is categorically superior to BVS Threat for the general 13DL population — their raw rates and Score 5 uplifts (+2.5pp each) are identical.

The framework's preference for Block Base reflects the lack of clear evidence that any other narrative is better for the majority profile — not a confident endorsement of Block Base's superiority.

### Where BVS Threat wins

- **Segment 3** (high-recurrence, high-balance, single-debt customers): +9.0pp vs Block Base
- **Score 5** (highest model score): tied with Block Base at +2.5pp

### Reminders: weak globally, harmful for most

Reminders adds only 1.10pp over control globally and is statistically worse than Block Base at most score levels. It should not be applied broadly to 13DL customers. If it is to be used, it should be limited to specific sub-populations confirmed in a Standard-mode run.

---

## Does Personalisation Add Value?

**At 13DL: effectively no — with one narrow exception.**

| Strategy | SNIPS Estimate | vs Control | Extra cures per 100k |
|---|---|---|---|
| Random narrative | 20.26% | +0.19pp | ~190 |
| **Learned tree policy** | **22.29%** | **+0.09pp** | **~90** |
| Always control (Empty) | 22.20% | — | — |
| Always Block Base | 22.20% | equivalent | — |

> **The random policy (20.26%) scores lower than always-control (22.20%) at 13DL** — the opposite pattern from 10DL where random outperformed. This reflects different IPW dynamics rather than a meaningful signal reversal. All SNIPS estimates at this delinquency stage are within noise.

The learned policy marginally outperforms always-control by 0.09pp — roughly 90 additional cures per 100,000 customers. Given the CI overlap and model anomalies, this should not be interpreted as confirmed value. **The operational recommendation is simple: apply Block Base universally, target Score 5 customers specifically, and exclude Scores 1–4 from active outreach.**

---

## Confidence in Results

### Confidence interval: overlaps control

- **SNIPS estimate:** 22.29%
- **95% CI:** [21.90%, 22.61%]
- **Control baseline:** 22.20%
- **Status:** ⚠️ CI overlaps control
- **CI width:** 0.71pp (vs 0.09pp lift — the lift is ~8× smaller than the uncertainty)

### Feature importance anomaly

All feature importance scores returned 0.0. This is a technical flag that should be investigated in the Standard-mode run. Possible causes:
- HistGradientBoosting's importance calculation method returned zero for all features at this sample size and signal strength
- The model converged to near-uniform predictions, making feature attribution meaningless
- The signal at 13DL is genuinely too weak for this feature set to differentiate customers

None of these causes invalidate the raw experiment results, but all indicate that segment-level personalisation at 13DL requires confirmation.

### Summary confidence rating

| Dimension | Rating | Evidence |
|---|---|---|
| Block Base outperforms control (raw) | **HIGH** | 22.76% vs 18.07% across 478k customers |
| BVS Threat outperforms control (raw) | **MEDIUM-HIGH** | 21.20% vs 18.07% across 151k customers |
| Personalised routing vs single narrative | **VERY LOW** | +0.09pp, within CI noise |
| Statistical confirmation at 95% CI | **VERY LOW** | CI overlaps control |
| Model predictive quality | **MEDIUM** | AUC 0.6787, consistent folds |
| Feature importance reliability | **VERY LOW** | All zeros — model anomaly |
| Tree fidelity | **HIGH** (misleading) | 99.1% — high because policy is nearly uniform |
| Segment 3 BVS Threat opportunity | **MEDIUM** | +9.0pp significant, N=827 only |
| **Overall confidence** | **MEDIUM-LOW** | Narrative winner clear; personalisation unconfirmable |

> **On tree fidelity:** The 99.1% fidelity is paradoxically the highest in the series. It is not evidence of a well-fitted model — it reflects that when a policy assigns 98.8% of customers to the same treatment, any tree trivially agrees with itself. High fidelity in this context means the tree is simple enough to be perfectly legible, not that it is capturing meaningful complexity.

---

## Recommended Business Actions

### 1. ADOPT Block Base as the universal default for 13DL
**Priority: High | Timeline: Next campaign cycle**

The raw experiment data across 478,536 Block Base customers provides high-confidence support for this decision. The 4.69pp raw advantage over control is the largest gap in this experiment and is observed at scale.

- **Expected improvement (raw basis):** +4,690 additional cures per 100,000 customers
- **Target population:** All 13DL credit card customers (930k full portfolio)
- **Note:** BVS Threat (21.20%) is also a reasonable choice and may be tested alongside Block Base in a pilot

### 2. RE-RUN in Standard mode — essential for any personalisation decision
**Priority: Critical | Timeline: Before any segment-level routing**

At 13DL, the model showed feature importance of zero across all variables — a signal that 50,000 rows are insufficient to reliably learn treatment response heterogeneity at this delinquency stage. A Standard-mode run (300,000+ rows) is required to:

- Determine whether the feature importance anomaly persists or resolves
- Confirm whether any meaningful segments beyond Block Base exist
- Validate the Segment 3 (BVS Threat, +9.0pp) finding at scale
- Test whether Block Threat — available at 10DL but absent here — should be included in future 13DL experiments

### 3. INVESTIGATE Segment 3 as a priority personalisation target
**Priority: High | Timeline: In Standard-mode run and next experiment design**

Segment 3 (single-debt type, high recurrence > 4.5 events, balance > MXN 1,150) produced a **+9.0pp statistically significant uplift** from BVS Threat over Block Base. Despite the small sample (827 customers), this is the only meaningful personalisation finding in the 13DL analysis. Actions:

- Estimate this segment's size in the full 930k portfolio
- Include targeted BVS Threat for this profile in the next experiment design
- Validate whether this same profile exists and responds similarly at 10DL

### 4. STRICTLY exclude Scores 1–4 from active outreach
**Priority: Critical | Timeline: Immediately**

At 13DL, all active narratives produce negative or neutral uplift for Score 1–4 customers (covering 80% of the score distribution). The harm from Block Base at Score 1 (−5.0pp) is as large as we've seen at any stage. Withholding narratives from this group:

- Prevents measurable harm to high-cure-probability customers
- Concentrates the entire communications budget on Score 5 customers (+2.5pp)
- Reduces the number of contacts required by up to 80%

### 5. CONSIDER adding Block Threat to future 13DL experiments
**Priority: Medium | Timeline: Next experiment design cycle**

Block Threat was the dominant narrative at 10DL (57% allocation, raw rate of 36.24%). Its absence from the 13DL experiment means we cannot determine whether it would also lead at 13DL. Before concluding that Block Base is the permanent answer for this delinquency stage, the 13DL experiment should be re-designed to include Block Threat as a treatment arm.

---

## Risks and Caveats

| Risk | Severity | Detail |
|---|---|---|
| **Feature importance all zeros** | **Critical** | Model signal at 13DL is at or below detectable threshold with 50k rows. No feature-based personalisation can be trusted from this run. |
| **Block Threat not tested** | **High** | The narrative that dominated at 10DL was absent from this experiment. Block Base's leadership may not reflect the true optimal at 13DL if Block Threat were available. |
| **Near-zero personalisation value** | **High** | +0.09pp lift; 98.8% uniform policy. The framework confirms Block Base as the default but cannot identify reliable sub-populations beyond Segment 3. |
| **Asymmetric experiment arms** | **Medium** | Block Base had 478k customers vs ~150k for the others. This imbalance can bias IPW-based SNIPS estimates. |
| **Segment 3 sample size** | **Medium** | +9.0pp in 827 customers is statistically significant but represents a small sub-population. Confirm at scale before building targeting rules. |
| **Score 1–4 narrative harm** | **High** | All active narratives harm or are neutral for 80% of the score distribution. The "do not contact" rule is more valuable than any narrative choice for this majority. |
| **Model engine fallback** | **Medium** | HistGradientBoosting was used instead of LightGBM. Feature importance and model calibration may differ from prior stages. |
| **Very low cure rate** | **Medium** | At 21.2% overall, most 13DL customers will not cure regardless of narrative. The absolute impact of any intervention is inherently capped. |

---

## Complete NBN Series Comparison: 4DL vs 7DL vs 10DL vs 13DL

All four analyses were run on April 16, 2026 under identical fast-mode configurations (50,000 training rows, depth 4 target, min segment 1%, bootstrap with 80 iterations). The comparison is methodologically clean within this constraint.

---

### Population and cure rate trajectory

| Metric | 4DL | 7DL | 10DL | 13DL | Trend |
|---|---|---|---|---|---|
| Full portfolio (scored) | 2,388,388 | 1,646,715 | 1,236,980 | **930,151** | ↓ −61% from 4DL to 13DL |
| Overall cure rate | 62.3% | 48.4% | 34.6% | **21.2%** | ↓ ~14pp per stage |
| Control narrative cure rate | ~61.1% | 46.7% | 32.8% | **18.1%** | ↓ Consistent decline |
| Score 1 control cure rate | 80.6% | 57.9% | 38.8% | **19.8%** | ↓ Even resilient customers weakening |
| Score 5 control cure rate | 49.4% | 35.4% | 22.8% | **21.3%** | ↓ Bottom of recoverable range |

> **By 13DL, the gap between the most and least curable customers (Scores 1 and 5) has nearly closed**: 19.8% vs 21.3%. This compression reflects that by day 13, the population has filtered to customers where cure probability is uniformly low and increasingly driven by factors outside the model's reach.

---

### Model quality progression

| Metric | 4DL | 7DL | 10DL | 13DL | Trend |
|---|---|---|---|---|---|
| Cross-validated AUC | 0.7064 | 0.6908 | 0.6823 | **0.6787** | ↓ Declining, slowing |
| AUC decline vs prior stage | — | −0.0156 | −0.0085 | **−0.0036** | → Rate of decline is slowing |
| Model engine | LightGBM | LightGBM | LightGBM | **HistGBM** | ↓ Fallback at 13DL |
| Feature importance | Informative | Informative | Informative | **All zeros** | ↓ Signal below threshold |
| Route selected | A | A | A | **A** | → Consistent |

> **The AUC decline is slowing**, from −0.0156 (4DL→7DL) to −0.0036 (10DL→13DL). This suggests the model is approaching a predictability floor — not improving with more days, but also not deteriorating as rapidly. The floor appears to be around 0.67–0.68 for this feature set.

---

### Tree structure collapse

| Metric | 4DL | 7DL | 10DL | 13DL | Trend |
|---|---|---|---|---|---|
| Segments created | 13 | 13 | 14 | **4** | ↓ Collapses at 13DL |
| Actual tree depth | 4 | 4 | 4 | **3** | ↓ Below configured depth |
| Tree fidelity | 68.0% | 80.3% | 61.5% | **99.1%** | ↑ Misleading at 13DL |
| Segmentation confidence | 41.6% | 42.7% | 37.4% | **67.9%** | ↑ Also misleading — fewer segments to be wrong about |
| Dominant narrative allocation | 67.5% | 77.2% | 57.0% | **98.8%** | ↑ Increasingly uniform |

> **The 99.1% tree fidelity and 67.9% segmentation confidence at 13DL are not signs of strength — they reflect that the tree only has 4 leaves, making perfect replication trivial.** Fewer segments means fewer boundaries to shift across bootstrap resamples.

---

### Primary decision variable evolution

| Stage | Root split variable | Primary driver |
|---|---|---|
| **4DL** | balance_day4 | *Today's financial exposure* |
| **7DL** | recurrence_last_6_months | *Collections history* |
| **10DL** | debt_mix_classification | *Debt portfolio structure* |
| **13DL** | debt_mix_classification | *Same — structure persists* |

> **Debt mix type becomes the primary and persistent differentiator from 10DL onward.** At 10DL and 13DL, whether a customer has a single credit product or a complex multi-product portfolio is the first and most important question the tree asks. This convergence suggests the feature set has reached its discriminative ceiling — the same variable dominates at both stages because the other variables (balance, recurrence, credit bureau) no longer add meaningful discrimination once delinquency is this deep.

---

### Narrative dominance evolution

| Stage | Primary narrative | Allocation | Raw advantage vs control |
|---|---|---|---|
| **4DL** | BVS Threat | 67.5% | +3.11pp |
| **7DL** | BVS Threat | 77.2% | +3.43pp |
| **10DL** | Block Threat | 57.0% | +3.44pp |
| **13DL** | **Block Base** | **98.8%** | **+4.69pp** |

The narrative family shifts systematically as delinquency deepens — from aspirational threat (BVS), to direct blocking threat (Block Threat), to firm but non-threatening block message (Block Base). The escalation-then-de-escalation pattern in messaging tone may reflect that by 13 days, customers who respond to overt threats have already cured (or churned), and the remaining population responds better to a more matter-of-fact collections approach.

The raw advantage over control also grows from ~3.1pp to 4.69pp, though this is partly driven by the larger Block Base arm (478k vs ~150k for other narratives), which provides more statistical power and may inflate the point estimate slightly.

---

### Policy lift collapse

| Metric | 4DL | 7DL | 10DL | 13DL | Trend |
|---|---|---|---|---|---|
| SNIPS lift vs control | +0.42pp | +0.16pp | +0.00pp | **+0.09pp** | → Near zero across 10DL/13DL |
| Extra cures per 100k (model) | ~420 | ~160 | ~3 | **~90** | → Noise range |
| Raw winner vs control | +3.11pp | +3.43pp | +3.44pp | **+4.69pp** | → Stable/growing in raw |
| CI overlaps control | ⚠️ Yes | ⚠️ Yes | ⚠️ Yes | ⚠️ **Yes** | → All four unconfirmed at 95% |
| Personalisation vs global winner | +0.02pp | −0.01pp | +0.00pp | **+0.09pp** | → No consistent value |

> **The most durable finding across all four stages:** The raw narrative advantage over control is consistent (~3–5pp) at every delinquency stage, while the model-based personalisation lift is consistently near zero. **Selecting the right narrative family adds value; routing customers to different narratives based on their profile does not add confirmed value at 50,000 training rows.** This is the central message for operational teams: implement the right default narrative first, then invest in personalisation infrastructure only after Standard-mode runs confirm it adds value.

---

### Score 5 (most responsive customers) across stages

| Stage | Control cure rate | Best narrative | Uplift |
|---|---|---|---|
| **4DL** | 49.4% | BVS Threat | **+13.1pp** |
| **7DL** | 35.4% | BVS Threat | **+13.3pp** |
| **10DL** | 22.8% | Reminders | **+13.3pp** |
| **13DL** | 21.3% | Block Base / BVS Threat | **+2.5pp** |

> **The Score 5 uplift drops sharply at 13DL (+2.5pp vs +13.3pp at 10DL).** This is the clearest evidence that the population of responsive customers has nearly exhausted itself by day 13. Even the customers the model considers most likely to benefit from intervention show only modest improvement. The returns to narrative investment are substantially diminished at this stage.

---

### Four-stage strategic framework

| | 4DL | 7DL | 10DL | 13DL |
|---|---|---|---|---|
| **Default narrative** | BVS Threat | BVS Threat | Block Threat | Block Base |
| **Exclude from outreach** | Score 1–2 | Score 1–2 | Score 1–3 | **Score 1–4** |
| **Focus investment** | Scores 3–5 | Scores 3–5 | Scores 4–5 | **Score 5 only** |
| **Personalisation potential** | **High** | Medium | Low | **Very Low** |
| **Standard-mode priority** | Medium | Medium | High | **Critical** |
| **Portfolio size (approx.)** | 2.4M | 1.6M | 1.2M | **930k** |
| **Expected cures (raw, per 100k)** | ~3,100 | ~3,430 | ~3,440 | **~4,690** |

> **Reading the full strategy:** As delinquency deepens, the scope of active intervention should narrow — fewer customers receive narratives (progressively stricter score exclusions), the message becomes more matter-of-fact (BVS → Block Threat → Block Base), and the expected personalisation benefit diminishes. The raw per-customer lift from choosing the right narrative remains meaningful throughout the cycle, but the ability to personalise that choice reliably becomes progressively weaker.

---

## Appendix: Key Metrics Explained Simply

### Uplift (pp = percentage points)
The difference in cure rate between a narrative and the control. "+4.69pp" for Block Base means that 4.69 more customers out of every 100 paid their debt compared to the Empty (control) group. At scale: **+4.69pp over 100,000 customers = 4,690 additional recoveries.**

### Confidence Interval (CI)
A range within which the true improvement almost certainly lies (95% of the time). This run's CI is **[21.90%, 22.61%]**. The control baseline (22.20%) falls inside this range. Statistical certainty at 95% is not achieved from this run. The raw experiment data across 478,536 Block Base customers provides stronger evidence for the narrative choice than the model-based SNIPS.

### AUC (Area Under the Curve)
**0.6787** in this run — the weakest in the series and approaching the lower boundary of useful prediction. The model still ranks customers better than chance (0.50) but the signal is thin.

### Tree fidelity (99.1%) — what it really means here
The tree agrees with the underlying model for 99 out of 100 customers. At first glance this sounds excellent. In practice, it is because the policy is essentially uniform: when everyone gets the same recommendation (Block Base), the tree trivially agrees with itself almost always. This is not evidence of a sophisticated, accurate model.

### Feature importance (all zeros)
All customer variables returned an importance score of 0.0. This is a technical anomaly indicating the model engine at 13DL could not reliably attribute its predictions to any specific feature. The raw experiment results are unaffected, but any segment-level insights from this run are unreliable.

### Policy mix
The recommended allocation: **Block Base 98.8%, BVS Threat 1.2%, Reminders 0.0%, Control 0.0%.** This is the most concentrated policy in the series — operationally equivalent to a universal Block Base strategy.

### SNIPS
**0.2229** — the model's estimate of the policy cure rate if applied to all customers. Nearly identical to always-control (0.2220). At this delinquency stage, the model-based personalisation adds no detectable value over choosing Block Base universally.

---

*Report generated from: `Decision Tree framework-test NBN 13DL.ipynb`*
*Run configuration: Fast mode | Tree depth 4 (actual: 3) | Min segment 1% | Bootstrap enabled (80 iterations)*
*Framework: Experimental Policy Learning — Causal Route A | Engine: HistGradientBoosting (LightGBM fallback)*
*For technical details: see `README_PIPELINE.md`. For metric definitions: see `README_OUTPUTS.md`.*
*Companion reports: `REPORT_NBN_4DL_EXECUTIVE.md`, `REPORT_NBN_7DL_EXECUTIVE.md`, `REPORT_NBN_10DL_EXECUTIVE.md`*
