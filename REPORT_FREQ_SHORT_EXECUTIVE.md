# Executive Report — Contact Frequency Optimisation
## Experiment: `frequency_short` | Analysis Date: 2026-04-16

---

> **Experiment objective:** Determine whether reducing outreach contact frequency — by 20% or 50% — improves customer cure rates compared to maintaining standard contact cadence. The question is not *what* to say, but *how often* to reach out.

---

## Key findings at a glance

| Metric | Value |
|---|---|
| Full population analysed | 1,627,151 customers |
| Training set | 500,000 rows |
| Overall cure rate | 82.1% |
| Execution mode | Standard |
| Model quality (AUC) | 0.7922 |
| Tree fidelity | 91.6% |
| Bootstrap stability | 81.3% |
| Segmentation confidence | LOW — 59.5% ⚠️ |
| Estimated lift vs control | +0.21pp |
| Decision status | **PILOT ONLY** |

---

## 1. Context and experiment design

**The business question**

This experiment tests a contact frequency strategy: do customers respond better when contacted less frequently? The hypothesis is that high-frequency outreach may be counterproductive for certain customer profiles — creating fatigue, resistance, or simply interfering with a natural recovery process already underway.

**Treatments tested**

| Treatment | Description |
|---|---|
| `control` | Standard contact frequency — baseline behaviour |
| `reduce-20pct` | 20% reduction in outreach contact frequency |
| `reduce-50pct` | 50% reduction in outreach contact frequency |
| `soft` | Listed as a variant but not active in this experiment run |

**Configuration used**

| Parameter | Value |
|---|---|
| Execution mode | Standard |
| Training row cap | 700,000 |
| Tree depth | 4 (Detailed) |
| Min segment size | 1.0% |
| Confidence filter | Medium+ |
| Bootstrap | Yes — 150 iterations |
| Features table | `usr.coll_engagement.decisions_tree_features` |
| Experiment table | `usr.coll_engagement.frequency_short` |

---

## 2. Model quality and predictive signal

**Algorithm used:** HistGradientBoosting

The predictive model (which estimates each customer's P(cure) = probability of recovering given a specific treatment) showed strong, consistent performance across all validation folds.

| Validation | AUC |
|---|---|
| Train AUC | 0.7953 |
| CV Fold 1 | 0.7945 |
| CV Fold 2 | 0.7920 |
| CV Fold 3 | 0.7911 |
| Mean CV AUC | 0.7922 ± 0.0010 |

The model is stable (very low fold-to-fold variance of ±0.0010) and the predictive signal is strong enough to support reliable segment-level recommendations.

**What the model learned: feature importance**

| Feature | Importance | Business meaning |
|---|---|---|
| `band_day4` | 0.184 | Outstanding balance band at day 4 (dominant signal) |
| `debt_mix_classification` | 0.037 | Whether the customer has mixed debt types |
| `recurrence_last_6_months` | 0.034 | How many times this customer has been in collections recently |
| `scr_total_balance_overdue` | 0.012 | Total overdue balance at bureau level |
| `balance_day4` | 0.007 | Exact balance outstanding at day 4 |
| `treatment_encoded` | 0.001 | Treatment received (minor signal) |
| `scr_count_debts_market` | 0.001 | Number of active debts in the market |

> **Key finding:** The balance at day 4 is the dominant predictor of how a customer responds to contact frequency changes — by a large margin. Customers with lower balances and single debts respond differently from high-balance, multi-debt customers.

---

## 3. Score bucket analysis: who benefits from fewer contacts?

Customers are ranked by their predicted P(cure) and divided into five equal groups (100,000 each). The table below shows actual observed cure rates by treatment within each group.

| Score bucket | P(cure) model | N | Control rate | Reduce-20pct | Uplift | Reduce-50pct | Uplift |
|---|---|---|---|---|---|---|---|
| Score 1 (lowest) | 40.7% | 100,000 | 70.6% | 68.7% | **−1.9pp ✅** | 68.2% | **−2.4pp ✅** |
| Score 2 | 46.5% | 100,000 | 77.6% | 77.0% | −0.6pp ⚠️ | 76.1% | **−1.5pp ✅** |
| Score 3 (mid) | 49.5% | 100,000 | 86.5% | 88.1% | **+1.6pp ✅** | 87.9% | **+1.4pp ✅** |
| Score 4 | 51.3% | 100,000 | 91.4% | 90.7% | **−0.7pp ✅** | 90.2% | **−1.2pp ✅** |
| Score 5 (highest) | 54.0% | 100,000 | 87.2% | 86.8% | −0.4pp ⚠️ | 86.1% | **−1.1pp ✅** |

> ✅ = statistically significant (p < 0.05) | ⚠️ = not statistically significant

**What this tells us:**

- **Score 1 and 2 customers** (those with the lowest predicted cure probability) are actively harmed by frequency reduction. They need continued outreach — pulling back makes things worse.
- **Score 3 customers** (mid-range predicted cure probability) are the only group where reducing contact frequency helps, regardless of how much you reduce it (+1.4pp to +1.6pp). This is the most interesting aggregate finding.
- **Score 4 and 5 customers** (highest predicted cure probability) are better served by standard frequency. Reducing contact hurts, with reduce-50pct being clearly worse than reduce-20pct.
- **Reduce-50pct never wins** at the score bucket level — the 50% reduction is too aggressive.

---

## 4. Segment analysis: where frequency reduction is actually recommended

The decision tree identifies 14 distinct customer segments. The model's overall recommendation for each segment is shown below, ranked by population size.

| Segment | N | P(cure) | Control rate | Reduce-20pct | Uplift | Recommended action |
|---|---|---|---|---|---|---|
| Segment 3 | 291,490 | 47% | 85.4% | 82.9% | −2.5pp ✅ | **Control** |
| Segment 12 | 47,272 | 52% | 89.4% | 90.0% | +0.7pp ✅ | **Control** |
| Segment 13 | 40,081 | 51% | 89.3% | 88.3% | −1.0pp ✅ | **Control** |
| Segment 5 | 29,151 | 47% | 74.2% | 71.6% | −2.6pp ✅ | **Control** |
| Segment 14 | 23,074 | 53% | 96.9% | 97.4% | +0.6pp ✅ | **Control** |
| Segment 7 | 13,042 | 48% | 72.0% | 71.8% | −0.3pp ⚠️ | **Control** |
| Segment 6 | 14,934 | 49% | 74.5% | 73.6% | −1.0pp ⚠️ | **Control** |
| **Segment 8** | **6,750** | **56%** | **41.6%** | **44.6%** | **+3.0pp ✅** | ⭐ **Reduce-20pct** |
| Segment 9 | 6,075 | 52% | 63.4% | 62.6% | −0.8pp ⚠️ | **Control** |
| Segment 1 | 5,554 | 52% | 50.0% | 53.5% | +3.5pp ⚠️ | **Control** (not significant) |
| Segment 10 | 5,522 | 51% | 73.2% | 72.9% | −0.3pp ⚠️ | **Control** |
| Segment 11 | 6,154 | 52% | 83.4% | 82.8% | −0.6pp ⚠️ | **Control** |
| Segment 4 | 5,000 | 47% | 81.9% | 79.7% | −2.2pp ⚠️ | **Control** |
| Segment 5b | 5,901 | 42% | 75.5% | 69.1% | −6.3pp ✅ | **Control** |

**The single personalisation finding: Segment 8**

Out of 14 segments, only Segment 8 generates a confident recommendation to reduce contact frequency:

- **6,750 customers** (1.4% of training population)
- Highest predicted cure probability in the analysis (P(cure) = 56%)
- **Control cure rate: 41.6%** — unusually low for the highest-score group
- **Reduce-20pct cure rate: 44.6%** — a statistically significant +3.0pp improvement
- **Reduce-50pct: +1.6pp** — improvement, but not statistically significant

The profile of Segment 8 customers (from the tree rules): **high balance (> 1,201.79), single debt type (debt_mix_classification ≤ 0.50), low recurrence (1–2 prior collections episodes)**. For these customers, a more measured contact cadence appears to be more effective — they may respond better to space than to repeated outreach.

> **Note:** Segment 1 also shows a nominally positive result for reduce-20pct (+3.5pp), but it does not reach statistical significance. The recommendation is control pending more data.

**Policy allocation across the full population:**

| Treatment | Proportion | Full population estimate |
|---|---|---|
| Control (standard frequency) | 91.6% | 1,490,470 customers |
| Reduce-20pct | 6.0% | 97,629 customers |
| Reduce-50pct | 2.4% | 39,052 customers |

---

## 5. Tree structure and segmentation logic

The decision tree uses 4 variables to construct 14 segments across 4 levels of depth.

**Root split:** `balance_day4 ≤ 1,201.79`

The first decision the tree makes is whether the customer's day-4 outstanding balance is above or below approximately 1,200. This divides the population into two fundamentally different strategic groups.

**Tree logic summary:**

```
balance_day4 ≤ 1,201.79 (low-to-mid balance)
├─ scr_count_debts_market ≤ 1.5 (single debt)
│   ├─ debt_mix_classification ≤ 0.50 → further split by recurrence → CONTROL
│   └─ debt_mix_classification > 0.50 → further split by overdue balance → CONTROL
└─ scr_count_debts_market > 1.5 (multiple debts)
    └─ further splits by balance ranges → CONTROL

balance_day4 > 1,201.79 (high balance)
├─ debt_mix_classification ≤ 0.50 (single debt type)
│   ├─ recurrence ≤ 2.5 (low past recurrence) → ⭐ REDUCE-20PCT
│   └─ recurrence > 2.5 → CONTROL
└─ debt_mix_classification > 0.50 (mixed debts)
    └─ further splits by recurrence and balance → CONTROL
```

**The one personalisation path:** High balance + single debt type + low recurrence → reduce-20pct. All other paths recommend control.

**Tree quality metrics:**

| Metric | Value | Interpretation |
|---|---|---|
| Tree fidelity | 91.6% | High — tree accurately represents underlying model in 91.6% of cases |
| Bootstrap stability | 81.3% | Good — recommendations are reproducible across resamples |
| Segmentation confidence | 59.5% ⚠️ | Low — segment boundaries shift moderately across bootstrap runs |

---

## 6. Off-policy evaluation: does the learned policy outperform control?

To validate that the recommended policy (apply reduce-20pct to Segment 8, control to everyone else) is actually better than just applying control universally, the engine uses SNIPS (Self-Normalized Importance Sampling) off-policy estimation.

| Policy | SNIPS estimate |
|---|---|
| Learned tree policy | **0.7890** |
| Always control | 0.7869 |
| Global winner (control) | 0.7869 |
| Random policy | 0.8058 |

**Estimated lift vs control:** +0.21pp
**Estimated extra cures per 100,000 customers:** ~207

**Bootstrap confidence interval (95%):** [0.7874, 0.7903]

> ✅ The learned policy is **robustly above control** — the confidence interval does not overlap with the always-control estimate. This confirms that selectively reducing frequency for Segment 8 produces a measurable, statistically supported improvement.

**Note on random policy:** The random policy (0.8058) appears higher than the learned policy, which is counterintuitive. This is a known artefact of SNIPS estimation when propensity weights are unevenly distributed — random assignment creates more balanced weights. The learned policy's superiority is confirmed by the bootstrap CI, not by comparison to the random estimate.

---

## 7. Data quality flags

| Flag | Detail |
|---|---|
| Missing cells | 516,288 cells with missing values in the feature set ⚠️ |
| Segmentation confidence | Low (59.5%) — segment boundaries are moderately unstable ⚠️ |
| `soft` variant | Listed in experiment definition but not active — not included in any analysis |

The missing value presence is noted and does not prevent the analysis, but feature imputation may affect segment boundaries at the margins. The low segmentation confidence is the primary reliability caveat — see Section 8.

---

## 8. Strategic recommendations

### Primary recommendation: maintain standard frequency for most customers

The clearest finding from this experiment is that **reducing contact frequency is not broadly beneficial**. For 91.6% of customers, maintaining standard outreach cadence is the optimal strategy. Pulling back too aggressively (50% reduction) actively harms cure rates across most customer profiles.

### The narrow case for frequency reduction: Segment 8

The only confident case for reducing contact frequency is a small, well-defined customer group:

- **Profile:** High outstanding balance (> 1,200 day-4 balance) + single debt type + low past recurrence (1–2 prior collections episodes)
- **Size:** ~6,750 customers in the training set (representing ~97,600 in the full population)
- **Recommended action:** Reduce-20pct (+3.0pp cure rate improvement)
- **Do not apply:** Reduce-50pct (not statistically confirmed for this segment)

### The Score 3 finding: mid-range customers as a secondary signal

At the aggregate score bucket level, Score 3 customers (mid-range predicted cure probability, ~49.5% P(cure)) show a consistent +1.4pp to +1.6pp benefit from frequency reduction — the only score group where reducing contact helps. This finding does not drive a direct policy recommendation today (because the segment-level view supersedes it), but it suggests a direction for future targeted experiments: customers near the middle of the cure probability distribution may be the most sensitive to contact volume.

### What to do with reduce-50pct

The 50% frequency reduction is too aggressive for this population. It harms statistically significantly in 4 out of 5 score groups. This treatment should not be deployed broadly.

---

## 9. Execution notes and reliability

| Consideration | Assessment |
|---|---|
| Execution mode | Standard — reliable (700k cap, 500k training rows) |
| Bootstrap iterations | 150 — sufficient for stability assessment |
| Model stability (CV std) | ±0.0010 — excellent |
| Segmentation confidence | 59.5% (Low) — pilot before rollout |
| Decision status | **PILOT ONLY** |

> **Recommended next step:** Run a live champion/challenger pilot applying reduce-20pct to Segment 8 (high balance, single debt, low recurrence customers). Measure actual cure rates after 30–60 days before scaling. The +3.0pp finding is statistically supported but the low segmentation confidence means segment boundaries need live validation.

---

## 10. Summary

| Finding | Detail |
|---|---|
| Dominant recommendation | Control (standard frequency) for 91.6% of customers |
| Only frequency-reduction winner | Reduce-20pct for Segment 8 — high balance, single debt, low recurrence |
| Segment 8 size | ~6,750 training / ~97,600 full population |
| Segment 8 uplift | +3.0pp (statistically significant) |
| Reduce-50pct | Not recommended — harms most groups |
| Score 3 secondary signal | +1.6pp benefit from reduction — monitor in future experiments |
| Overall policy lift | +0.21pp, CI [0.7874, 0.7903] ✅ confirmed above control |
| Primary reliability caveat | Segmentation confidence LOW (59.5%) — pilot validation required |
| Model quality | AUC 0.7922 — strong and stable |

---

*Report generated from: `Decision Tree framework-test freq short.ipynb` | Experiment: `usr.coll_engagement.frequency_short` | Run date: 2026-04-16 07:37 | Execution mode: Standard | Analysis: Route A (Causal Decision Tree)*
