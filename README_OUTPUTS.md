# README_OUTPUTS.md
## Experimental Policy Learning Framework — Output Interpretation Guide

**Audience:** Business stakeholders, analysts, and data scientists who need to read, interpret, and act on the outputs of the policy learning notebook.

---

## Table of Contents

1. [How to Read This Guide](#1-how-to-read-this-guide)
2. [Output: Signal AUC](#2-output-signal-auc)
3. [Output: Route Decision (A or B)](#3-output-route-decision-a-or-b)
4. [Output: Model Optimisation Metrics](#4-output-model-optimisation-metrics)
5. [Output: Feature Importance](#5-output-feature-importance)
6. [Output: Tree Rules](#6-output-tree-rules)
7. [Output: Segment IDs and Segment Labels](#7-output-segment-ids-and-segment-labels)
8. [Output: P(cure) Score Buckets](#8-output-pcure-score-buckets)
9. [Output: Cure Rate Matrix](#9-output-cure-rate-matrix)
10. [Output: Winner Matrix](#10-output-winner-matrix)
11. [Output: Policy Allocation](#11-output-policy-allocation)
12. [Output: Heatmap — Top Feature × P(cure)](#12-output-heatmap--top-feature--pcure)
13. [Output: Heatmap — P(cure) × Treatments](#13-output-heatmap--pcure--treatments)
14. [Output: Bootstrap Stability](#14-output-bootstrap-stability)
15. [Output: Extrapolation via SNIPS](#15-output-extrapolation-via-snips)
16. [Output: Bootstrap Confidence Interval (SNIPS)](#16-output-bootstrap-confidence-interval-snips)
17. [Output: Executive Final Report](#17-output-executive-final-report)
18. [Output: view_resultados — Scoring Table](#18-output-view_resultados--scoring-table)
19. [Interpreting Contradictory Signals](#19-interpreting-contradictory-signals)
20. [Business Translation: What Does +1pp Mean?](#20-business-translation-what-does-1pp-mean)
21. [Decision Framework](#21-decision-framework)
22. [Red Flags](#22-red-flags)
23. [Executive Summary Template](#23-executive-summary-template)

---

## 1. How to Read This Guide

Each section describes one output of the notebook. The structure is consistent:

- **What it means** — plain-language definition
- **Why it matters** — the business decision it informs
- **Good result example** — what a healthy output looks like
- **Bad result example** — warning signs
- **What decision to take** — action based on the output
- **Common mistakes in interpretation** — frequent misreadings to avoid

> **Key terms used throughout this guide:**
>
> | Term | Plain meaning |
> |---|---|
> | P(cure) | Probability that a customer will pay and resolve their debt |
> | Uplift / Uplift pp | The percentage-point improvement in cure rate from a treatment vs control |
> | Control | The baseline treatment — doing nothing extra, or the standard collection action |
> | Segment | A group of customers defined by the decision tree who share similar characteristics and receive the same treatment recommendation |
> | Significant | Statistically unlikely to be a random fluctuation (p-value passes Benjamini-Hochberg correction) |

---

## 2. Output: Signal AUC

**What it means:**

AUC (Area Under the ROC Curve) measures how well a machine learning model can distinguish between customers who will cure and those who will not, using their pre-experiment features and treatment assignment. It ranges from 0.5 (random guessing) to 1.0 (perfect prediction).

The signal check runs this model using **cross-validation** — training on one portion of the data and testing on another — to get an honest estimate that does not overfit.

**Why it matters:**

The AUC determines which analysis route the framework takes. If AUC is very high (≥ 0.98), it suggests the features are almost too good — possibly containing information that was created *after* treatment was assigned (data leakage). The framework switches to Route B to protect against this.

**Good result example:**
```
Signal AUC : 0.7842 ± 0.012
Route      : A (Causal)
```
An AUC of 0.78 means the model separates curers from non-curers well, but there is room for treatment effect personalisation. This is the ideal range for finding segments where specific treatments help.

**Bad result example:**
```
Signal AUC : 0.9931 ± 0.003
Route      : B (Predictive)
```
An AUC this high almost always means a pre-treatment feature is effectively revealing the outcome. Route B is selected, but the team should investigate which feature is causing leakage (e.g., a balance figure computed after the treatment was applied).

**What decision to take:**

| AUC Range | Interpretation | Action |
|---|---|---|
| 0.50 – 0.60 | Very weak signal | Review feature quality; experiment may be underpowered |
| 0.60 – 0.75 | Moderate signal | Route A; good candidate for treatment personalisation |
| 0.75 – 0.90 | Strong signal | Route A; well-powered experiment |
| 0.90 – 0.97 | Very strong signal | Route A; investigate top features for leakage before deploying |
| ≥ 0.98 | Leakage suspected | Route B; mandatory leakage audit before any model deployment |

**Common mistakes in interpretation:**
- Assuming higher AUC = better results. An AUC of 0.99 is a red flag, not a success.
- Comparing this AUC to an external model benchmark. This AUC includes `treatment_encoded` as a feature — its sole purpose is detecting signal/leakage, not building a deployment model.

---

## 3. Output: Route Decision (A or B)

**What it means:**

The framework automatically selects one of two analytical routes after the signal check:

| Route | Label | Trigger | What it does |
|---|---|---|---|
| **A** | Causal Policy Tree | AUC < 0.98 | Estimates individual-level treatment effects (CATE) and builds a policy tree on who benefits most from each treatment |
| **B** | Hybrid Predictive | AUC ≥ 0.98 | Scores each customer's cure probability, groups them into quintiles, and identifies the best treatment per quintile using observed experiment data |

**Why it matters:**

Route A looks for *who responds differently* to treatments — the statistical question is "does treatment X help more for customers with characteristic Y?" Route B looks at *who cures most* and assigns treatments based on segment-level observed rates from the experiment.

**Good result example:**
```
⏭️ ROUTER selected APPROACH A
Reason: Signal AUC 0.784 — moderate signal, causal estimation appropriate
```

**Bad result example:**
```
⏭️ ROUTER selected APPROACH B
Reason: Signal AUC 0.994 — high signal may indicate feature leakage
```
Route B is not inherently bad, but it triggers a mandatory review. The team should identify which feature drives the AUC above 0.98 before trusting results.

**What decision to take:**
Accept the automatic routing in most cases. Override to Route A manually only if you have confirmed that the high AUC is genuinely driven by strong pre-treatment features (e.g., a well-calibrated credit score) and not leakage.

**Common mistakes:**
- Believing Route B is "worse" than Route A. For experiments with high natural signal, Route B is more honest and defensible.
- Overriding the router without a documented rationale.

---

## 4. Output: Model Optimisation Metrics

**What it means:**

Before building the policy tree, the framework trains a gradient boosting model optimised via randomised hyperparameter search. After training, it reports:

- **ROC-AUC** — discrimination ability on a held-out test set
- **Confusion Matrix** — counts of true/false positives and negatives at the chosen threshold
- **Brier Score** (Route B only) — calibration quality; lower is better; 0 = perfect, 0.25 = uninformative
- **Calibration Curve** (Route B only) — shows whether predicted probabilities match observed cure rates

**Why it matters:**

The model's quality directly determines the quality of the P(cure) scores assigned to each customer. Poor calibration means the "High score" customers might not actually cure at the predicted rate.

**Good result example:**
```
[A1] MODEL OPTIMISATION
Engine         : LightGBM
Best AUC (CV)  : 0.8341
Test AUC       : 0.8289
Brier Score    : 0.0931
```
Test AUC close to CV AUC (small gap = low overfitting). Brier score well below 0.25.

**Bad result example:**
```
Best AUC (CV)  : 0.9102
Test AUC       : 0.7813
Brier Score    : 0.1874
```
Large CV-to-test gap (0.93 → 0.78) indicates overfitting. Results from this model should be treated as directional only.

**What decision to take:**
If CV-to-test AUC gap > 0.05, switch to `max` execution mode (more regularisation iterations) or reduce tree depth to limit overfitting. If Brier score > 0.20, re-examine feature quality and cure window definition.

**Common mistakes:**
- Fixating on CV AUC and ignoring test AUC — the test set is the honest number.
- Reporting model AUC to business as the "policy effectiveness". This is a model quality metric, not an experiment result.

---

## 5. Output: Feature Importance

**What it means:**

Shows which customer characteristics the model relies on most to predict cure probability. Two types are reported:

- **Built-in importance** — how often each feature is used in splits, weighted by gain (fast, may overstate categorical features)
- **Permutation importance** — how much the AUC drops when each feature is randomly shuffled (slower, but more reliable)

Example output:
```
Feature Importance (Permutation):
  prediction_day4              0.1843
  balance_day4                 0.0921
  days_late                    0.0612
  debt_mix_classification      0.0391
  recurrence_last_6_months     0.0284
  scr_total_balance_overdue    0.0172
  scr_count_debts_market       0.0088
```

**Why it matters:**

Features at the top of this list are the primary drivers of cure. They will also dominate the decision tree splits. This helps business users understand what differentiates customers who cure from those who do not.

**Good result:** Top features make intuitive business sense (balance, days late, prior cure score). No single feature dominates with > 80% of the importance (which would suggest leakage or redundancy).

**Bad result:** A feature like `experiment_end_date` or a column that encodes future information appears in the top 3.

**Common mistakes:**
- Assuming features not listed are useless. They may still contribute in combination.
- Using feature importance as a causal explanation. High importance means "useful for prediction", not "causes cure".

---

## 6. Output: Tree Rules

**What it means:**

The policy tree is printed as a human-readable text rule set. Each line is a decision node that splits the population into groups.

**How to read tree rules:**

```
|--- debt_mix_classification <= 0.50
|   |--- prediction_day4 <= 0.65
|   |   |--- class: reduce-20pct
|   |--- prediction_day4 > 0.65
|   |   |--- class: control
|--- debt_mix_classification > 0.50
|   |--- days_late <= 45.50
|   |   |--- class: reduce-50pct
|   |--- days_late > 45.50
|   |   |--- class: control
```

**Step-by-step interpretation:**

1. **Start at the top** — every customer enters at the first condition.
2. **Read the condition** — `debt_mix_classification <= 0.50` is a numeric comparison. Since `debt_mix_classification` is a categorical feature encoded as an integer (e.g., 0 = "single debt CC only", 1 = "multiple debts"), `<= 0.5` means the customer falls in the lowest-encoded category.
3. **Go left** (`<=`) or right (`>`) based on whether the condition is true or false.
4. **Reach a leaf** (`class: X`) — this is the recommended treatment for every customer who followed that path.

**Decoding encoded categoricals:**

Categorical features are label-encoded before tree training. The mapping is stored in `label_encoders`. Common values:

| `debt_mix_classification` raw value | Encoded integer |
|---|---|
| `single debt cc only` | 0 |
| `single debt lending only` | 1 |
| `multiple debts: cc + lending` | 2 |
| `multiple debts: lending only` | 3 |

So `debt_mix_classification <= 0.50` means: "customer has only a credit card debt (encoded as 0)."

**`band_day4` interpretation:**

`band_day4` is the risk band at day 4 (typically an ordinal scale where higher = riskier). `band_day4 <= 2.5` means bands 0, 1, or 2 — the lower-risk customers.

**Why it matters:**

The tree rules are the deployable policy. An operations team can implement these rules in any system — no model scoring required. They are the primary deliverable for business adoption.

**Good result example:**
```
Tree Rules:
|--- prediction_day4 <= 0.70
|   |--- days_late <= 45.00
|   |   |--- class: reduce-50pct
|   |--- days_late > 45.00
|   |   |--- class: control
|--- prediction_day4 > 0.70
|   |--- class: control

Policy Fidelity: 0.83
```
Three leaves. Clear logic: offer a 50% reduction to customers with moderate cure probability and short delinquency; leave others on standard contact. Fidelity of 0.83 means the tree correctly predicts the optimal treatment for 83% of customers.

**Bad result example:**
```
|--- prediction_day4 <= 0.49
|   |--- class: control
|--- prediction_day4 > 0.49
|   |--- class: control

Policy Fidelity: 0.61
```
All leaves recommend control. The tree found no reliable subgroup where a treatment is better.

**What decision to take:**
- Fidelity ≥ 0.75 → tree is capturing the policy well; deploy
- Fidelity 0.60–0.75 → review whether the underlying uplift is real; pilot cautiously
- Fidelity < 0.60 → the tree is a poor approximation of the optimal policy; consider increasing depth or reviewing the underlying data

**Common mistakes:**
- Reading `days_late <= 45.50` as "exactly 45 days late". It means "up to and including 45 days late". The `.50` is a floating-point midpoint between integers — it is not meaningful in itself.
- Treating the tree rules as if they have causal meaning. The tree describes *where the best treatment was observed*; it does not explain *why*.

---

## 7. Output: Segment IDs and Segment Labels

**What it means:**

Each leaf of the decision tree is a **segment**. Segments are identified by two representations:

| Field | Example | Meaning |
|---|---|---|
| `segment` | `14` | Internal node ID from the tree structure — an arbitrary integer assigned by scikit-learn |
| `segment_label` | `seg_14_control` | Human-readable label: segment ID + the most common recommended treatment in that segment |

The segment ID is **not** sequential and **does not imply ranking**. Segment 14 is not "better" or "larger" than Segment 3. The IDs are leaf node positions within the tree's internal structure.

**Why it matters:**

Segment labels allow operations teams to filter and route customers without understanding the tree internals. A customer with `segment_label = seg_10_reduce-20pct` should receive the 20% reduction offer.

**How to interpret the label:**

```
seg_10_reduce-20pct
 │    │    └── Recommended treatment for this segment
 │    └── Internal tree node ID (ignore the number itself)
 └── Constant prefix
```

**Good result:**
```
Segment distribution:
  seg_3_reduce-20pct   :  33,411 customers (2.1%)
  seg_6_reduce-20pct   :  55,577 customers (3.4%)
  seg_10_reduce-20pct  :  66,285 customers (4.1%)
  seg_13_reduce-20pct  :  57,881 customers (3.6%)
  seg_4_control        :  85,462 customers (5.3%)
  seg_7_control        : 265,764 customers (16.3%)
  seg_11_control       : 445,647 customers (27.4%)
  seg_14_control       : 617,124 customers (37.9%)
```
Multiple segments recommend treatments, with varying sizes. The largest segments are control (expected, as most customers may not benefit from a discount).

**Bad result:**
```
  seg_3_control   : 1,627,151 customers (100%)
```
All customers in one segment, all assigned to control. No differentiation achieved.

**Common mistakes:**
- Assuming higher segment IDs are better segments. The ID is arbitrary.
- Expecting segment IDs to be stable across runs. Re-running the notebook may produce different tree structures with different leaf IDs. The *rules* that define each segment are what matter — not the ID.

---

## 8. Output: P(cure) Score Buckets

**What it means:**

P(cure) is the model's estimate of the probability that a given customer will resolve their debt. The framework divides this continuous score into **5 buckets** for analysis:

| Bucket Label | P(cure) Range | Plain meaning |
|---|---|---|
| Very Low | 0–30% | High-risk customers — unlikely to cure without intervention |
| Low | 30–50% | Moderate-risk — curie is uncertain |
| Mid | 50–70% | Near the tipping point — treatment could make a material difference |
| High | 70–85% | Likely to cure — treatment may accelerate but is less critical |
| Very High | 85–100% | Almost certain to cure — intervention has limited incremental value |

The bin boundaries adapt automatically to the P(cure) distribution:
- If `max P(cure) > 0.85` → use the standard 5-bucket scheme above
- If `max P(cure) > 0.50` → use compressed buckets (Very Low 0–10%, Low 10–20%, etc.)
- Otherwise → use narrow buckets for low-cure populations

**Why it matters:**

Score buckets are the lens through which treatment effectiveness is measured. The critical insight of most experiments is that treatments do not help *all* customers equally — they tend to be most effective in a specific score range.

**Good result:** The "Mid" bucket (50–70%) shows the highest significant uplift. Treatments help customers who are on the fence — a discount tips uncertain payers into curing.

**Bad result:** No bucket shows significant uplift for any treatment. Either the treatments have no effect, or the sample is too small to detect effects.

**Common mistakes:**
- Treating P(cure) as a factual probability rather than a model estimate. A score of 0.72 does not mean "72% chance of curing" with precision — it means "we estimate cure is more likely than not, and comparable to other customers near 0.72."
- Assuming the Very High bucket does not need analysis. Even high-score customers may respond differently to treatments in terms of *speed* of cure.

---

## 9. Output: Cure Rate Matrix

**What it means:**

The Cure Rate Matrix is a table where:
- **Rows** = P(cure) score buckets (Very High → Very Low, top to bottom)
- **Columns** = Treatment variants (control, reduce-20pct, reduce-50pct, etc.)
- **Cells** = Observed cure rate for customers in that bucket who received that treatment, plus uplift vs control and significance marker

Example:
```
Score Bucket    | control  | reduce-20pct      | reduce-50pct
----------------|----------|-------------------|------------------
Very High 85%+  | 96.2%    | 95.6% (-0.6pp ✅) | 95.3% (-0.9pp ✅)
High 70-85%     | 85.5%    | 84.4% (-1.1pp ✅) | 83.8% (-1.7pp ✅)
Mid 50-70%      | 57.0%    | 58.8% (+1.8pp ✅) | 57.1% (+0.1pp ⚠️)
Low 30-50%      | 52.4%    | 50.4% (-2.0pp ✅) | 49.1% (-3.3pp ✅)
Very Low 0-30%  | 32.6%    | 34.4% (+1.8pp ✅) | 33.2% (+0.6pp ⚠️)
```

**Significance markers:**

| Marker | Meaning |
|---|---|
| ✅ | Statistically significant after Benjamini-Hochberg multiple-testing correction |
| ⚠️ | Directional (positive or negative) but not statistically significant |
| N/A | Fewer than 30 customers in this cell — too small to test |

**Why it matters:**

This is the most important output for business decision-making. It answers: *"For customers at each risk level, which treatment achieves the best outcome?"*

**How to read the example above:**

- `reduce-20pct` helps in the Mid and Very Low score bands (+1.8pp, ✅ both)
- Both treatments **hurt** in the High and Very High bands (significant negative uplift)
- The Low band also shows harm from both treatments
- **Conclusion:** Only customers scoring Mid or Very Low should receive `reduce-20pct`; everyone else gets control

**Good result:**
At least one score bucket shows statistically significant positive uplift for at least one non-control treatment. The pattern is coherent — uplift concentrates in a specific risk band.

**Bad result:**
```
Score Bucket    | control  | reduce-20pct  | reduce-50pct
----------------|----------|---------------|---------------
Very High       | 96.2%    | 96.2% (0.0pp) | 96.2% (0.0pp)
High            | 85.5%    | 85.5% (0.0pp) | 85.5% (0.0pp)
...
```
All cells identical across treatments — the treatments had no effect whatsoever, or the scoring cell has a bug (identical `prob_cura` across variants).

**What decision to take:**
- Any ✅ positive uplift → those segments are candidates for treatment deployment
- Only ⚠️ positive uplift → run more data; increase sample size before deploying
- All significant uplifts are negative → the treatments are harmful; halt treatment plans

**Common mistakes:**
- Focusing only on the biggest absolute cure rate. A segment with 95% control cure rate and 96% treatment cure rate (+1pp) may have less *value* than a segment with 45% control and 48% treatment (+3pp), because the absolute number of additional cures is much larger in the latter.
- Ignoring negative uplift in high-score buckets. If a discount hurts high-likelihood curers, deploying it broadly destroys value.

---

## 10. Output: Winner Matrix

**What it means:**

The Winner Matrix shows, for each **tree segment** (row) and each **treatment variant** (column), the observed cure rate, with the winning treatment highlighted.

Example:
```
Segment    | N        | Control Rate | reduce-20pct        | reduce-50pct       | Winner
-----------|----------|--------------|---------------------|--------------------|---------------
seg_3      | 33,411   | 32.6%        | +1.8pp ✅           | +0.6pp ⚠️          | reduce-20pct
seg_6      | 55,577   | 57.0%        | +1.8pp ✅           | +0.1pp ⚠️          | reduce-20pct
seg_10     | 66,285   | 71.8%        | +1.8pp ✅           | +0.9pp ⚠️          | reduce-20pct
seg_13     | 57,881   | 84.7%        | +0.9pp ✅           | +0.2pp ⚠️          | reduce-20pct
seg_4      | 85,462   | 52.4%        | -2.0pp ✅           | -3.3pp ✅          | control ★
seg_7      | 265,764  | 71.3%        | -1.3pp ✅           | -2.2pp ✅          | control ★
seg_11     | 445,647  | 85.5%        | -1.1pp ✅           | -1.7pp ✅          | control ★
seg_14     | 617,124  | 96.2%        | -0.6pp ✅           | -0.9pp ✅          | control ★
```

**Why it matters:**

The Cure Rate Matrix shows bucket-level results; the Winner Matrix shows *segment-level* results — directly corresponding to the tree leaves that will be deployed. This is the validation that the tree's recommendations are grounded in observed data.

**How to read it:**

- The `Control Rate` column is the baseline: the cure rate of customers in this segment who received the control treatment.
- Each treatment column shows the *difference* (uplift in pp) vs that control rate, with a significance marker.
- The `Winner` column shows the treatment with the highest statistically significant positive uplift. `control ★` means control was the best option — the treatments were either harmful or not significantly better.

**Good result:** Multiple segments with distinct winners. Some segments clearly benefit from `reduce-20pct`, others from `reduce-50pct`, and others stay on control. This shows the policy is genuinely personalised.

**Bad result:** All segments show `control ★` — no treatment variant outperforms doing nothing for any segment.

**Common mistakes:**
- Comparing uplift numbers across segments as if they are on equal footing. Segment 3 (32.6% control) has a much higher room for improvement than Segment 14 (96.2% control).
- Ignoring sample size (`N`). A +5pp uplift in a segment of 500 customers is much less reliable than a +1.5pp uplift in a segment of 50,000.

---

## 11. Output: Policy Allocation

**What it means:**

Shows how the population is distributed across treatment recommendations:

```
Policy Allocation:
  control       : 1,413,997 customers (86.9%)
  reduce-20pct  :   213,154 customers (13.1%)
  reduce-50pct  :         0 customers  (0.0%)
```

**Why it matters:**

This output has direct operational and financial implications. It tells the business:
1. How many customers will receive each treatment
2. Whether the policy is concentrated or distributed
3. The expected financial cost of deploying the policy (e.g., if `reduce-50pct` means forgoing 50% of outstanding balance)

**Good result:** The allocation is meaningful — a non-trivial fraction of customers (at least 5–10%) receives a non-control treatment, but the majority remain on control (the framework is selective, not blanket).

**Bad result 1:**
```
  control : 1,627,151 (100%)
```
No customer receives any treatment. The policy learned that control is always best.

**Bad result 2:**
```
  reduce-50pct : 1,627,151 (100%)
```
All customers receive the most aggressive treatment. This usually signals a bug or that the tree only has one leaf.

**What decision to take:**
Compare the allocation to operational capacity. If the team can only process 50,000 treatment contacts per week, a policy recommending 200,000 non-control treatments requires prioritisation.

**Common mistakes:**
- Assuming 0% allocation to a treatment means it was tested and found ineffective. It may mean the treatment was effective but only in segments that did not appear in the tree because of minimum segment size constraints.

---

## 12. Output: Heatmap — Top Feature × P(cure)

**What it means:**

A coloured grid where:
- **X-axis** = bins of the most influential non-score feature identified in the tree (e.g., `days_late` or `debt_mix_classification`)
- **Y-axis** = P(cure) score buckets (Very High → Very Low)
- **Colour** = magnitude of the best significant uplift (green = positive, red = negative, grey = not significant or insufficient data)
- **Cell text** = uplift values per treatment + significance marker + sample size

Example:
```
                  | 0-30d  | 30-65d | 65-120d | 120-180d | 180d+
------------------|--------|--------|---------|----------|-------
Very High (85%+)  |  grey  | -1.2pp | -0.9pp  |  grey    |  grey
High (70-85%)     | +1.1pp | +1.8pp |  grey   | -2.1pp   |  grey
Mid (50-70%)      | +2.3pp | +1.6pp | +0.9pp  |  grey    |  grey
Low (30-50%)      |  grey  | +1.4pp |  grey   |  grey    |  grey
Very Low (0-30%)  |  grey  |  grey  |  grey   |  grey    |  grey
```

**Why it matters:**

This chart reveals the *interaction* between cure probability and the most discriminating feature. It answers: *"For customers with moderate cure probability AND short delinquency, which treatment wins? What about long delinquency?"*

**How to read the colour scale:**
- **Dark green** = strong, significant positive uplift → this cell is a clear candidate for treatment deployment
- **Light green** = mild positive uplift
- **Red / dark red** = treatment is harmful in this cell; do not deploy treatment here
- **Grey / light** = not enough data or no significant effect

**Good result:** A clear diagonal or band pattern — e.g., positive uplift concentrated in the Mid-score / short-delinquency quadrant, with harm in the high-score quadrant.

**Bad result:** Entirely grey (no significant effects anywhere) or random noise with no coherent pattern.

**Common mistakes:**
- Cells marked `n={X} (no data)` with a small X mean the cell exists but had fewer than 50 customers — **do not deploy treatment decisions based on these cells.**
- Interpreting the X-axis as continuous rather than binned. A customer in `30-65d` bucket has between 30 and 65 days late — not exactly 47 days.

---

## 13. Output: Heatmap — P(cure) × Treatments

**What it means:**

A second heatmap where:
- **Y-axis** = P(cure) score buckets
- **X-axis** = treatment variants (one column per variant)
- **Cells** = uplift vs control, significance marker, average cure rate, and sample size for each combination

Example:
```
                   | reduce-20pct          | reduce-50pct
-------------------|------------------------|-------------------
Very High (85%+)   | -0.6pp ✅  ctrl=96.2% | -0.9pp ✅ n=617k
High (70-85%)      | -1.1pp ✅  ctrl=85.5% | -1.7pp ✅ n=446k
Mid (50-70%)       | +1.8pp ✅  ctrl=57.0% | +0.1pp ⚠️ n=56k
Low (30-50%)       | -2.0pp ✅  ctrl=52.4% | -3.3pp ✅ n=85k
Very Low (0-30%)   | +1.8pp ✅  ctrl=32.6% | +0.6pp ⚠️ n=33k
```

**Why it matters:**

This heatmap is the clearest visualisation of where each treatment wins or loses. It should be used in stakeholder presentations — it translates model outputs into plain business language.

**How to read the example:**

- `reduce-20pct` is beneficial (✅) in Mid and Very Low score bands — deploy it to these groups
- `reduce-50pct` is never significantly beneficial — no score band justifies its use over control or `reduce-20pct`
- Both treatments are **harmful** to High and Very High customers — these customers would cure anyway and the discount destroys margin without improving cure rate

**What decision to take:**
This chart directly informs treatment targeting rules. The deployment policy can be simplified to: *"Offer reduce-20pct to customers with P(cure) between 30% and 70%."*

**Common mistakes:**
- Looking only at which treatment achieves the highest absolute cure rate rather than the highest *uplift over control*.
- Ignoring that `Not sig.` (⚠️) cells may still drive the policy if no alternative shows significance.

---

## 14. Output: Bootstrap Stability

**What it means:**

Bootstrap stability measures how *consistently* the same customers are placed in the same segment when the decision tree is retrained on 30 different random samples of the data.

```
[A5] BOOTSTRAP STABILITY (N=30 resamples)
Average segment agreement across bootstrap samples: 87.3%
✅ High stability — tree structure is robust
Confidence label: High Confidence Tree
```

**Interpretation:**

| Agreement | Confidence Label | Meaning |
|---|---|---|
| ≥ 80% | High Confidence Tree | The tree structure is stable; deploy with confidence |
| 60–80% | Medium Confidence Tree | The tree is directional; run a prospective pilot before full deployment |
| < 60% | Low Confidence / Exploratory Only | The segments are fragile and likely to change with more data; do not deploy without further validation |

**Why it matters:**

A tree that changes dramatically with slight variations in the dataset is unreliable. If the segments are unstable, the treatment recommendations will also be unstable, and the business cannot trust that the policy will hold on new data.

**Good result:** Agreement ≥ 85% across 30 resamples.

**Bad result:** Agreement ≤ 55% — the tree structure changes fundamentally with different random samples.

**What decision to take:**

| Label | Deployment decision |
|---|---|
| High Confidence | Full deployment approved |
| Medium Confidence | Deploy as a 6-week prospective pilot to 20–30% of the eligible population |
| Low Confidence | Hold — increase sample size or simplify tree depth before deploying |

**Common mistakes:**
- Confusing bootstrap stability with model accuracy. Stability means the tree is *consistent*, not that the tree is *correct*.
- Skipping bootstrap for time savings and then being surprised when segment assignments shift after a monthly refresh.

---

## 15. Output: Extrapolation via SNIPS

**What it means:**

SNIPS (Self-Normalized Inverse Propensity Scoring) is an off-policy evaluation method. It estimates: *"If we had applied the learned policy to everyone from the start — instead of running a randomised experiment — what overall cure rate would we have achieved?"*

It adjusts for the fact that customers in the experiment received different treatments, using each customer's probability of having received their actual treatment (the propensity score) to reweight outcomes.

Example output:
```
[EXTRAPOLATION] Off-Policy Evaluation
Propensity Model: LightGBM (multiclass)

Population-weighted expected cure rates:
  Always-control policy  : 80.3%
  Global winner policy   : 82.1%
  Learned Tree Policy    : 83.6%
  Random policy          : 80.2%

Incremental lift:
  vs control             : +3.3 pp
  vs global winner       : +1.5 pp

SNIPS per policy:
  Learned Tree Policy    : 0.8362
  Always Control         : 0.8031
  Global Winner          : 0.8214
  Random Policy          : 0.8019
```

**Why it matters:**

The experiment tells us what happened to the customers who *were* treated. SNIPS tells us what *would* happen to all customers if the policy were deployed. This is the closest we can get to a prospective estimate without running another experiment.

**How to read the numbers:**

- `Learned Tree Policy: 0.8362` means: under the learned policy, the estimated population-level cure rate is 83.62%
- `vs control: +3.3 pp` means: the learned policy is expected to cure 3.3 percentage points more customers than doing nothing
- The learned policy outperforms both the "apply the single best treatment to everyone" (global winner) and the "assign randomly" baseline — both good signs

**Good result:** Learned policy SNIPS > Global winner SNIPS > Always-control SNIPS > Random SNIPS, with clear separation.

**Bad result:**
```
  Learned Tree Policy    : 0.8021
  Always Control         : 0.8031
  Global Winner          : 0.8041
  Random Policy          : 0.8019
```
The learned policy barely outperforms random and is beaten by always-control. The policy adds no value.

**Common mistakes:**
- Treating the SNIPS point estimate as a precise prediction. It is a statistical estimate with uncertainty (see §16 on confidence intervals).
- Comparing SNIPS values across different experiments or datasets. SNIPS is relative — it is only meaningful within a single analysis.

---

## 16. Output: Bootstrap Confidence Interval (SNIPS)

**What it means:**

The framework runs hundreds of bootstrap iterations on the SNIPS estimate to build a 95% confidence interval (CI) for the learned policy's expected cure rate.

```
Bootstrap 95% CI (learned policy SNIPS): [+1.8pp, +4.7pp] vs always-control
```

This means: *"We are 95% confident that the true incremental lift of this policy over always-control is between 1.8 and 4.7 percentage points."*

**When the CI is trustworthy:**

| Condition | CI is trustworthy |
|---|---|
| Large, balanced treatment arms (≥ 1,000 per arm per segment) | Yes |
| Propensity scores well-distributed (not extreme, close to the randomisation ratio) | Yes |
| `max` execution mode with 400 bootstrap iterations | Yes |
| High bootstrap stability (≥ 80% agreement) | Yes |

**When the CI is NOT trustworthy:**

| Condition | Issue |
|---|---|
| Some segments have < 30 customers per arm | Propensity weights become extreme; CI inflates |
| `fast` mode (only 80 bootstrap iterations) | CI is too wide to be reliable |
| Propensity model AUC ≈ 0.5 (random treatment assignment — good) but clipping was heavy | Weights were capped; CI underestimates uncertainty |
| Very imbalanced treatment arms (e.g., 90% control / 5% / 5%) | Minority arms have very high variance |

**Interpreting CI in practice:**

| CI result | Interpretation | Decision |
|---|---|---|
| Lower bound > 0 (e.g., [+1.8pp, +4.7pp]) | **Positive at 95% confidence** | GO — deploy |
| Straddles zero (e.g., [-0.3pp, +3.1pp]) | **Directional but uncertain** | PILOT — test prospectively |
| Entirely negative (e.g., [-3.2pp, -0.8pp]) | **Policy is harmful** | HOLD — do not deploy |
| Extremely wide (e.g., [-8pp, +14pp]) | **Uninformative** | Increase sample size before deciding |

**Good result example:**
```
Bootstrap 95% CI (400 iterations): [+2.1pp, +4.9pp]
```
Narrow, entirely positive. Strong evidence of value.

**Bad result example:**
```
Bootstrap 95% CI (80 iterations): [-5.2pp, +11.4pp]
```
16.6pp wide CI with uncertain direction. This is from `fast` mode — rerun with `max` mode before making a deployment decision.

**Common mistakes:**
- Reporting only the point estimate (`+3.3pp`) without the CI. Leadership needs to know the uncertainty range.
- Treating a 95% CI as a guarantee. There is still a 5% chance the true value lies outside the interval.

---

## 17. Output: Executive Final Report

**What it means:**

The final cell of the main analysis produces a structured, human-readable report. It is designed to be shared with leadership without additional formatting.

**Report sections and how to read each:**

### Executive Summary Section

```
══════════════════════════════════════════════════════════════════════════
  EXPERIMENTAL POLICY LEARNING FRAMEWORK — FINAL REPORT
  Generated: 2026-04-15 14:32
══════════════════════════════════════════════════════════════════════════

1. EXECUTIVE SUMMARY
══════════════════════════════════════════════════════════════════════════
  Route selected    : Causal Decision Tree (Route A)
  Decision          : ✅ GO — deploy learned policy
  Confidence level  : High Confidence Tree
  Expected lift     : +3.3 pp vs always-control
  Extra cures/100k  : +3,300 customers per 100,000 treated
  SNIPS 95% CI      : [+1.8pp, +4.7pp]
```

- **Decision** — GO / PILOT / HOLD based on CI bounds and confidence label
- **Extra cures/100k** — the most business-relevant number; translates percentage points to real customer impact
- **SNIPS 95% CI** — the uncertainty range; always read this alongside the point estimate

### Signal Diagnostics Section

```
  Signal diagnostics:
    • Global uplift significant : YES
    • HTE detected              : YES
    • Min arm size OK (≥200)    : YES
    • Overlap score             : 94.3%
```

- **Global uplift significant** — did any treatment outperform control overall (ignoring segments)?
- **HTE detected** — does the effect vary meaningfully across customer subgroups (the whole purpose of the policy tree)?
- **Min arm size OK** — all tree leaf segments have ≥ 200 customers per treatment arm (reliable estimates)
- **Overlap score** — percentage of customers where propensity scores are in a reliable range (target ≥ 70%)

### Risk Flags Section

```
7. RISK FLAGS & CAVEATS
══════════════════════════════════════════════════════════════════════════
  ⚠  Low bootstrap stability — segment rules may not generalise out-of-sample.
  ⚠  Some treatment arms have < 200 observations — estimates are unstable.
```

Risk flags are pre-computed warnings. Any flag with ⚠ should be reviewed before deploying. See §22 (Red Flags) for a complete reference.

**What decision to take:**
The report includes an explicit GO / PILOT / HOLD recommendation. Trust this recommendation, but always read the risk flags section before approving deployment.

---

## 18. Output: view_resultados — Scoring Table

**What it means:**

`view_resultados` is the final deliverable — a Spark table containing one row per customer-collection pair with the policy recommendation.

### Column Reference

| Column | Type | Example | Meaning |
|---|---|---|---|
| `customer__id` | string | `56a8d14a-b222-...` | Customer identifier |
| `collection__id` | string | `68dfc0f5-eadc-...` | Collection identifier (one customer may have multiple) |
| `segment` | int | `14` | Tree leaf node ID |
| `segment_label` | string | `seg_14_control` | Segment ID + recommended treatment |
| `best_treatment` | string | `control` | The treatment this customer should receive |
| `prob_cura` | float | `0.9357` | Baseline estimated cure probability (from P(cure) model on control) |
| `prob_cura_control` | float | `0.9615` | Segment-level observed cure rate for control arm (from experiment) |
| `prob_cura_reduce-20pct` | float | `0.9556` | Segment-level observed cure rate for this treatment |
| `prob_cura_reduce-50pct` | float | `0.9529` | Segment-level observed cure rate for this treatment |

**Important clarification on the `prob_cura_{variant}` columns:**

These columns contain the **segment-level average observed cure rates** from the experiment — they are the same for all customers within the same segment. They are **not** individual-level model predictions for each variant. This is by design: in Route A, the model does not score per variant (only control data was used for training). These values are pulled from `seg_cure_rates` which stores actual experimental cure rates by segment × treatment.

**Good output sanity check:**

```
customer__id  | segment | best_treatment | prob_cura | prob_cura_control | prob_cura_reduce-20pct
58626150      | 10      | reduce-20pct   | 0.6237    | 0.7176            | 0.7353
56a8d14a      | 14      | control        | 0.9357    | 0.9615            | 0.9556
```

- Different customers in different segments with different treatment recommendations ✅
- `prob_cura_reduce-20pct > prob_cura_control` for the `reduce-20pct` customer ✅
- `prob_cura_control > prob_cura_reduce-20pct` for the `control` customer ✅ (control wins in segment 14)

**Bad output — the "all control" bug:**
```
customer__id  | segment | best_treatment | prob_cura_control | prob_cura_reduce-20pct | prob_cura_reduce-50pct
56a8d14a      | 14      | control        | 0.9357            | 0.9357                 | 0.9357
58626150      | 10      | control        | 0.6237            | 0.6237                 | 0.6237
```
All `prob_cura_{v}` columns are identical. This is the scoring bug caused by applying the control-only model to each variant separately. All customers fall to control because `prob_cura_v > prob_cura_control` is never true. **This has been fixed in the current notebook version.**

**What decision to take:**
Before handing `view_resultados` to operations, always run these checks:
1. At least one non-control value in `best_treatment` (unless the GO/PILOT/HOLD is HOLD)
2. `prob_cura_control` ≠ `prob_cura_reduce-20pct` for customers where `best_treatment = reduce-20pct`
3. No null values in `segment` or `best_treatment`

---

## 19. Interpreting Contradictory Signals

Occasionally the outputs appear to contradict each other. This section explains the most common cases.

### Case 1: Negative Expected Lift but Positive SNIPS

```
Lift vs control    : -0.4 pp
SNIPS Learned      :  0.8347
SNIPS Always-ctrl  :  0.8031
```

**What's happening:** The "lift vs control" is computed from segment-level averages weighted by segment size. SNIPS uses individual-level propensity weights. If large segments happen to be dominated by control-assigned customers, the simple weighted average may understate performance. SNIPS is more statistically principled.

**What to trust:** SNIPS — especially if the CI lower bound is positive. The simple lift calculation can be misleading when treatment assignment is unequal across segments.

---

### Case 2: Significant Global Uplift but All Segments Show Control

```
Global uplift significant : YES (+2.1pp for reduce-20pct)
Policy Allocation         : control 100%
```

**What's happening:** The global uplift is real, but the tree could not identify a stable subgroup where the treatment is significantly better than control at the segment level. The BH correction penalises multiple tests — with many small segments, no individual segment passes the threshold.

**What to do:**
1. Reduce tree depth (fewer segments = fewer tests = less correction penalty)
2. Increase `min_segment_pct` to create larger, better-powered segments
3. Consider applying the treatment to the entire population (skip personalisation) if global uplift is significant and operational cost is acceptable

---

### Case 3: Random Policy Beats Learned Policy in SNIPS

```
SNIPS Learned     : 0.8010
SNIPS Random      : 0.8023
SNIPS Always-ctrl : 0.7980
```

**What's happening:** The learned policy performs only marginally better than random treatment assignment. This usually means:
- The treatment effects are very small and noisy
- The propensity model is poor (propensity scores too close to uniform)
- The policy tree is overfitting — the segments defined during training do not generalise

**What to do:** Do not deploy. Simplify the tree, increase data, or revisit the experiment design.

---

### Case 4: High Bootstrap Stability but Negative SNIPS Lift

```
Bootstrap Stability : 87% (High Confidence)
SNIPS Lift vs ctrl  : -1.2pp
```

**What's happening:** The tree structure is stable — the same segments form consistently. But the treatments in those segments do not outperform control. Stability is necessary but not sufficient for a positive policy.

**What to do:** HOLD. The experiment found stable segments, but treatment is not better than doing nothing in any of them.

---

### Case 5: Wide CI Crossing Zero Despite Large Sample

```
n = 1,600,000
SNIPS 95% CI : [-0.8pp, +6.2pp]
```

**What's happening:** Despite a large sample, the CI is wide because:
- Treatment arms are very imbalanced (90% control / 5% / 5%)
- Propensity weights are extreme in some segments — being clipped heavily
- The policy recommends a treatment only for a very small subgroup (low `n` in non-control segments)

**What to do:** Run in `max` mode (400 bootstrap iterations); review propensity score distribution; consider whether the targeting is too narrow to be reliably estimated.

---

## 20. Business Translation: What Does +1pp Mean?

Percentage-point uplifts are the core metric of this framework. Here is how to translate them into business impact.

### Formula

```
Additional cures = Population × Uplift (pp) / 100
```

### Worked Examples

| Population size | Uplift | Additional cures | At 3% revenue recovery | Net value (BRL) |
|---|---|---|---|---|
| 100,000 | +1.0 pp | 1,000 | × avg balance | depends on balance |
| 100,000 | +3.3 pp | 3,300 | × avg balance | depends on balance |
| 1,600,000 | +1.0 pp | 16,000 | × avg balance | depends on balance |
| 1,600,000 | +3.3 pp | 52,800 | × avg balance | depends on balance |

### Context for Different Segments

The same uplift has different value depending on which segment it applies to:

| Segment | Control cure rate | +3pp uplift means | Impact |
|---|---|---|---|
| Very High (96%) | 96% → 99% | Ceiling effect — only 4% headroom | Low incremental value |
| Mid (57%) | 57% → 60% | Meaningful shift in a large uncertain population | High incremental value |
| Very Low (33%) | 33% → 36% | Strong absolute lift in a hard-to-cure population | High incremental value, but smaller absolute numbers |

### Treatment Cost Must Be Subtracted

A discount treatment has a direct cost. Net value = Additional cures × Recovery amount − Treatment cost × Treated population.

Example:
- 50,000 customers receive `reduce-20pct` (20% discount on average R$2,000 balance = R$400 discount)
- +1.8pp uplift → 900 additional cures
- Additional revenue from cures: 900 × R$1,600 (post-discount recovered) = R$1,440,000
- Cost of discounts on customers who would have cured anyway: 50,000 × 0.80 (existing cure rate) × R$400 = R$16,000,000
- **Net result: likely negative** without precise modelling — this is why the cure rate matrix matters; deploy discounts only to segments where the lift justifies the cost

---

## 21. Decision Framework

Based on all outputs combined, use the following decision table:

### Decision Criteria

| Signal | GO | PILOT ONLY | HOLD |
|---|---|---|---|
| SNIPS 95% CI lower bound | > 0 | Crosses zero | < 0 entirely |
| Bootstrap confidence | High (≥80%) | Medium (60–80%) | Low (<60%) |
| At least one significant positive segment | Yes | Yes (borderline) | No |
| Global uplift test | Significant ✅ | Directional ⚠️ | Not significant ⚠️ |
| Policy beats always-control in SNIPS | Yes | Marginally | No |
| Policy beats random in SNIPS | Yes | Marginally | No |

### Decision Outcomes

---

#### ✅ GO — Deploy the Learned Policy

**Criteria met:**
- SNIPS CI lower bound > 0
- Bootstrap stability ≥ 80% (High Confidence)
- At least one segment with ✅ significant positive uplift
- Learned policy SNIPS > Global winner > Always-control

**Action:**
1. Use `view_resultados` to route customers to their recommended treatment
2. Monitor actual cure rates per segment weekly for the first 8 weeks
3. Refresh the model quarterly

---

#### ⚠️ PILOT ONLY — Deploy to a Subset for Prospective Validation

**Criteria met:**
- SNIPS CI crosses zero OR bootstrap is Medium confidence
- Directional positive uplift but not statistically confirmed at 95%
- Policy outperforms random but not always-control convincingly

**Action:**
1. Deploy the policy to 20–30% of eligible customers as a prospective A/B test
2. Hold 70–80% on control as the validation group
3. After 4–8 weeks, re-evaluate with prospective data
4. Do not scale before the prospective test confirms the result

---

#### 🚫 HOLD — Do Not Deploy

**Criteria met:**
- SNIPS CI entirely negative
- All segments assigned control (no treatment wins anywhere)
- Policy SNIPS ≤ always-control SNIPS
- Bootstrap stability Low (<60%)

**Action:**
1. Document findings — the experiment answered a question (treatments are not better)
2. Investigate whether a different treatment design would perform better
3. Review the experiment setup: treatment was applied correctly? Cure window appropriate?
4. Consider whether the effect is too small to detect with current sample size

---

## 22. Red Flags

The following patterns in the output should prompt review before any deployment decision.

---

| # | Red Flag | What you see | Root cause | What to do |
|---|---|---|---|---|
| 1 | **All customers assigned control** | `best_treatment = control` for 100% of rows | No treatment shows significant positive uplift in any segment; or scoring bug (identical prob_cura_v) | Check diagnostic output; verify prob_cura_control ≠ prob_cura_treatment in view_resultados |
| 2 | **Tiny uplift** | +0.1pp to +0.3pp, CI crosses zero | Effect is real but very small — possibly not worth the operational cost | Compute cost-adjusted ROI before deploying; the policy may not be economically justified |
| 3 | **Unstable CI** | CI width > 8pp, e.g. [-4pp, +12pp] | Small treatment arms, extreme propensity weights, or too few bootstrap iterations | Run in `max` mode; increase `min_segment_pct`; check propensity score distribution |
| 4 | **Random policy beats learned policy** | SNIPS Random > SNIPS Learned | Policy is not outperforming chance; tree is likely overfitting | HOLD; simplify tree depth; increase minimum segment size |
| 5 | **No treatment heterogeneity** | AUC for CATE prediction near 0.5 | The treatment effect is homogeneous — all customers respond identically to each treatment | Consider global (non-personalised) treatment deployment if global uplift is significant |
| 6 | **Bootstrap stability < 60%** | Agreement across resamples < 60% | Tree structure is fragile — small data changes produce very different segments | Increase sample size; reduce tree depth; do not deploy until stability improves |
| 7 | **Uplift sign reversal between heatmap and winner matrix** | Heatmap shows +2pp; winner matrix shows control | Different binning (heatmap uses score buckets; winner matrix uses tree segments) | Investigate which binning is better powered; trust the winner matrix for deployment |
| 8 | **Propensity model AUC too high** | Propensity AUC > 0.80 | Treatment assignment was correlated with customer features — randomisation was imperfect | SNIPS estimates are unreliable; consult experiment design before acting |
| 9 | **All `prob_cura_v` identical in view_resultados** | Same value in all prob_cura columns | Scoring bug: control-only model re-scored for all variants, producing identical outputs | Re-run scoring cell; ensure `seg_treatment_map` and `seg_cure_rates` are used instead |
| 10 | **Very high global cure rate (> 90%)** | Control cure rate near ceiling | The population being scored is primarily high-intent curers; marginal value of any treatment is low | Focus analysis on lower-score segments; consider whether the experiment population was appropriate |

---

## 23. Executive Summary Template

Use the following template when presenting results to leadership. Fill in the bracketed values from the final report output.

---

### [EXPERIMENT NAME] — Policy Learning Results
**Date:** [YYYY-MM-DD] | **Prepared by:** [Name] | **Confidence:** [High / Medium / Low]

---

#### What We Did

We analysed the [EXPERIMENT NAME] A/B experiment ([N] customers, [start date] to [end date]) to learn which customers benefit most from each treatment — and build a targeting rule that maximises cure rates while minimising unnecessary discounts.

**Treatments tested:**
- **Control:** [Description, e.g. Standard collection contact]
- **[Treatment 1]:** [Description, e.g. 20% balance reduction offer]
- **[Treatment 2]:** [Description, e.g. 50% balance reduction offer]

---

#### What We Found

| Metric | Value |
|---|---|
| Overall control cure rate | [XX.X%] |
| Best treatment overall | [Treatment name] |
| Best treatment global uplift | [+X.Xpp] |
| **Learned policy expected lift** | **[+X.Xpp] vs control** |
| 95% confidence interval | [+X.Xpp, +X.Xpp] |
| Customers benefiting from personalisation | [N] ([X%] of population) |
| Estimated additional cures per 100k | [N] |

---

#### How the Policy Works

The analysis identified **[N] customer segments** based on [top features, e.g. "predicted cure probability and days past due"]. The key finding:

> **[Treatment] should be offered only to customers with [description of winning segment, e.g. "cure probability between 50–70% and fewer than 65 days past due"].** For all other customers, the standard collection contact is at least as effective.

| Customer Group | Recommended Treatment | Expected Cure Rate | Uplift |
|---|---|---|---|
| [Segment description] | [Treatment] | [XX%] | [+X.Xpp ✅] |
| [Segment description] | Control | [XX%] | — |

---

#### Decision Recommendation

> **[✅ GO / ⚠️ PILOT ONLY / 🚫 HOLD]**

[One sentence justification, e.g.: "The 95% confidence interval for the policy lift is entirely above zero ([+1.8pp, +4.7pp]), bootstrap stability is High (87%), and the policy outperforms both always-control and global-winner baselines."]

**Recommended next step:** [e.g. Deploy to 100% of eligible population starting [date], with weekly monitoring of actual cure rates per segment for the first 8 weeks.]

---

#### Risk Flags

- [ ] [List any active risk flags from the report, or write "None identified."]

---

#### What We Are NOT Claiming

- This analysis does not guarantee future cure rates will exactly match the estimates.
- The policy should be refreshed quarterly or when the treatment offering changes.
- These results apply to the population matching the experiment criteria — extrapolation to other products or customer types requires additional analysis.

---

*Generated by the Experimental Policy Learning Framework — Decision Tree Notebook*
*For technical questions, contact: Collections Engagement Analytics*
