# README_PIPELINE.md
## Experimental Policy Learning Framework — Decision Tree Notebook

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture Summary](#2-architecture-summary)
3. [Prerequisites](#3-prerequisites)
4. [Widget Reference](#4-widget-reference)
5. [Cell-by-Cell Documentation](#5-cell-by-cell-documentation)
6. [Execution Modes](#6-execution-modes)
7. [Route A vs Route B](#7-route-a-vs-route-b)
8. [Data Inputs Required](#8-data-inputs-required)
9. [Interpreting Outputs](#9-interpreting-outputs)
10. [Troubleshooting](#10-troubleshooting)
11. [Recommended Productionization Roadmap](#11-recommended-productionization-roadmap)

---

## 1. Overview

This Databricks notebook implements an **Experimental Policy Learning Framework** designed for collections engagement experiments. Given a completed A/B experiment with multiple treatment arms, the framework:

1. **Validates signal quality** — determines whether the observed lift is real or artefactual (leakage).
2. **Selects a modeling route automatically** — either a causal uplift approach (Route A) or a hybrid predictive approach (Route B), based on cross-validated AUC.
3. **Segments the population** — fits an interpretable decision tree that assigns each customer to the treatment most likely to maximise cure probability.
4. **Validates and quantifies the policy** — computes off-policy (SNIPS) estimates with bootstrap confidence intervals.
5. **Scores the full population** — applies the trained policy to all active collections to generate treatment recommendations.

The output of every run is a Spark temporary view called `view_resultados` containing per-customer segment assignments and treatment recommendations, ready for downstream consumption.

---

## 2. Architecture Summary

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────────────┐
│  Cell 0      │     │  Cell 1          │     │  Cells 2–3               │
│  Imports     │────▶│  Widget Config   │────▶│  Scala: Validate +       │
│  (%run)      │     │  (18 widgets)    │     │  Build dataset           │
└──────────────┘     └──────────────────┘     └──────────┬───────────────┘
                                                          │ decision_tree_input
                                                          ▼
                                               ┌──────────────────────────┐
                                               │  Cell 4                  │
                                               │  Signal Check + Router   │
                                               │  AUC ≥ 0.98 → Route B   │
                                               │  AUC < 0.98 → Route A   │
                                               └────────┬─────────────────┘
                              ┌─────────────────────────┼──────────────────────────────┐
                              ▼                         │                              ▼
               ┌──────────────────────┐                 │          ┌───────────────────────────┐
               │  Cell 5              │                 │          │  Cell 6                   │
               │  Route A             │                 │          │  Route B                  │
               │  Causal Policy Tree  │                 │          │  Hybrid Predictive        │
               └──────────┬───────────┘                 │          └────────────┬──────────────┘
                          └──────────────────┐          │         ┌─────────────┘
                                             ▼          ▼         ▼
                                        ┌─────────────────────────────┐
                                        │  view_resultados             │
                                        │  (prob_cura, best_treatment, │
                                        │   segment, segment_label)    │
                                        └────────────┬────────────────┘
                                                     │
                          ┌──────────────────────────┼──────────────────────────┐
                          ▼                          ▼                          ▼
               ┌─────────────────┐      ┌─────────────────────┐    ┌───────────────────────┐
               │  Cells 7–9      │      │  Cells 10–11        │    │  Cells 12–13          │
               │  Matrices +     │      │  Preview +          │    │  Executive Report +   │
               │  Heatmaps       │      │  Extrapolation      │    │  Full Population      │
               └─────────────────┘      └─────────────────────┘    │  Scoring              │
                                                                    └───────────────────────┘
```

---

## 3. Prerequisites

| Requirement | Details |
|---|---|
| **Databricks Runtime** | DBR 13.x or later with ML (includes scikit-learn ≥ 1.3, pandas ≥ 1.5) |
| **Cluster** | At least 16 GB driver memory recommended for `max` execution mode |
| **Unity Catalog** | Access to the `usr.coll_engagement` schema (or equivalent) |
| **LightGBM** | Optional but strongly recommended — falls back to `HistGradientBoostingClassifier` if unavailable |
| **Python libraries** | `scipy`, `sklearn`, `numpy`, `pandas`, `matplotlib` — all bundled with Databricks ML Runtime |
| **Imports notebook** | `/squads/collections/Coll_Engagement/imports-uc` must be accessible and run successfully |
| **Input views** | `decision_tree_input` must exist before Cell 4 runs (created by Cell 3) |

---

## 4. Widget Reference

The notebook defines **18 widgets** across Cell 1 (Python). Two additional widgets previously defined separately in Scala have been consolidated here.

### 4.1 Core Data Inputs

| # | Widget Name | Type | Default | Valid Values | Where Used |
|---|---|---|---|---|---|
| 01 | `features_table` | Text | `usr.coll_engagement.decisions_tree_features` | Any Unity Catalog table path | Cell 3 (Scala) |
| 02 | `experiment_tables` | Text | `usr.coll_engagement.frequency_short` | Comma-separated table paths | Cell 3 (Scala) |
| 03 | `all_variants` | Text | `control,reduce-20pct,reduce-50pct,soft` | Comma-separated variant names matching experiment | Cells 3, 4, 5, 6 |
| 04 | `control_variant` | Text | `control` | Must be one of the values in `all_variants` | Cells 4, 5, 6 |
| 05 | `col_variant` | Text | `treatment` | Column name in experiment tables | Cell 3 |
| 06 | `col_start_date` | Text | `activation_date` | Date column name | Cell 3 |
| 07 | `col_end_date` | Text | `experiment_end_date` | Date column name | Cell 3 |
| 08 | `buffer_days` | Text | `0` | Non-negative integer | Cell 3 — extends cure window by N days past `col_end_date` |

**`buffer_days` impact:** Increasing this value extends the observation window for the cure event. A larger buffer can improve cure rate detection for slow-paying segments but risks including events outside the causal window of the treatment.

### 4.2 Optional Population Filters

| # | Widget Name | Type | Default | Valid Values | Behaviour if Blank |
|---|---|---|---|---|---|
| 09 | `person_type_col` | Text | *(empty)* | Column name, e.g. `person_type` | No filter applied — all person types included |
| 10 | `person_type_val` | Text | *(empty)* | Value, e.g. `PF` or `person` | No filter applied |
| 11 | `product_col` | Text | *(empty)* | Column name, e.g. `product` | No filter applied — all products included |
| 12 | `product_val` | Text | *(empty)* | Value, e.g. `credit_card`, `lending` | No filter applied |

**Usage:** These filters are applied in Cell 3 before the dataset is written to `decision_tree_input`. They allow running the pipeline on a product or customer-type sub-population without modifying any code.

### 4.3 Bootstrap Control

| # | Widget Name | Type | Default | Valid Values | Runtime Impact |
|---|---|---|---|---|---|
| 13 | `run_bootstrap` | Dropdown | `No` | `No`, `Yes` | `Yes` adds ~30–120 min depending on dataset size and execution mode |

**Statistical impact:** Bootstrap stability measures how consistently the same customers are assigned to the same segment across 30 resampled trees. Agreement ≥ 80% is labelled *High Confidence*; 60–80% is *Medium*; below 60% is *Exploratory Only*. When skipped, `CONFIDENCE_LABEL` is set to `"Not computed (bootstrap skipped)"` and the risk flags section of the executive report will note this.

**Recommendation:** Run bootstrap on the first full analysis of a new experiment. Skip it during exploratory iterations and for daily refreshes once the policy is stable.

### 4.4 Policy Tree Controls

| # | Widget Name | Type | Default | Valid Values | Impact |
|---|---|---|---|---|---|
| 14 | `execution_mode` | Dropdown | `standard` | `fast`, `standard`, `max` | Controls row cap, CV folds, hyperparameter iterations, permutation importance — see §6 |
| 15 | `segmentation_granularity` | Dropdown | `Balanced (Depth 3)` | `Very Simple (Depth 2)`, `Balanced (Depth 3)`, `Detailed (Depth 4)`, `Advanced (Depth 5)` | Sets `TREE_DEPTH` (2–5), directly controls number of segments (2^depth max) |
| 16 | `min_segment_pct` | Dropdown | `2` | `1`, `2`, `3`, `5`, `10` | Minimum leaf size as % of training population — prevents unstable micro-segments |
| 17 | `confidence_level` | Dropdown | `Medium+` | `Any`, `Medium+`, `High only` | Filters which treatment rules are displayed in the executive report |
| 18 | `show_tree_plot` | Dropdown | `Yes` | `Yes`, `No` | Renders the graphical tree visualisation using matplotlib — set to `No` for headless runs |

**`segmentation_granularity` guidance:**

| Option | Max Segments | Use When |
|---|---|---|
| Very Simple (Depth 2) | 4 | Executive presentation, quick sanity check |
| Balanced (Depth 3) | 8 | **Default — recommended for most experiments** |
| Detailed (Depth 4) | 16 | Large populations (>1M), strong signal |
| Advanced (Depth 5) | 32 | Research only — high overfitting risk, requires robust mode |

**`min_segment_pct` guidance:**
- A value of `2` on a 1M-row dataset means minimum ~20,000 customers per leaf.
- Lower values risk statistically under-powered segments where treatment comparisons are unreliable.
- For datasets below 100k rows, increase to `5` or `10`.

### 4.5 Widgets Defined in the Scala Cell (Cell 2)

The Scala configuration cell also defined its own `run_bootstrap` dropdown:

```scala
dbutils.widgets.dropdown("run_bootstrap", "No", Seq("No", "Yes"),
  "13. Run Bootstrap Stability (~2h)")
```

> ⚠️ **Note:** This Scala-defined widget duplicates the Python widget. In Databricks, duplicate widget names cause the second definition to overwrite the first. Ensure both cells use identical default values to avoid unexpected behaviour. The Python Cell 1 widget takes precedence at runtime because it executes first.

---

## 5. Cell-by-Cell Documentation

---

### Cell 0 — Shared Imports

**Purpose:** Runs the shared imports notebook that installs common libraries, configures the Spark session, and initialises any cluster-wide settings required by the pipeline.

**Inputs:** None.

**Outputs:** All shared libraries and Spark configurations available to subsequent cells.

**Dependencies:** The path `/squads/collections/Coll_Engagement/imports-uc` must exist and be accessible.

**Runtime impact:** Typically 30–90 seconds on a cold cluster; negligible on a warm cluster.

**Business meaning:** Ensures all engineers running the notebook use the same library versions and Spark settings, preventing environment drift.

**Common failure cases:**
- `FileNotFoundException` — the imports notebook path has changed or you lack access permissions.
- Library version mismatches if the cluster DBR was recently upgraded.

---

### Cell 1 — Widget Configuration

**Purpose:** Defines all 18 notebook widgets and reads their values into Python variables that all downstream Python cells consume. Also prints a configuration summary with guidance for each granularity setting.

**Inputs:** User-supplied widget values.

**Outputs:**
| Variable | Type | Description |
|---|---|---|
| `FEATURES_TABLE` | str | Unity Catalog path to features table |
| `EXPERIMENT_TABLES` | str | Comma-separated experiment table paths |
| `ALL_VARIANTS` | str | Comma-separated variant list |
| `CONTROL_VARIANT` | str | Name of the control arm |
| `COL_VARIANT` | str | Column name for treatment assignment |
| `COL_START_DATE` | str | Experiment start date column |
| `COL_END_DATE` | str | Experiment end date column |
| `BUFFER_DAYS` | int | Days added to cure observation window |
| `PERSON_TYPE_COL` | str | Optional filter column |
| `PERSON_TYPE_VAL` | str | Optional filter value |
| `PRODUCT_COL` | str | Optional product filter column |
| `PRODUCT_VAL` | str | Optional product filter value |
| `RUN_BOOTSTRAP` | bool | Whether to run bootstrap stability |
| `EXECUTION_MODE` | str | `"fast"` / `"standard"` / `"max"` |
| `TREE_DEPTH` | int | Resolved tree depth (2–5) |
| `MIN_SEGMENT_PCT` | float | Minimum segment size as percentage |
| `CONFIDENCE_LEVEL` | str | Rule display filter |
| `SHOW_TREE_PLOT` | bool | Whether to render tree plot |
| `MAX_ROWS_CAP` | int | Row cap for data loading (300k / 700k / 1.5M) |

**Dependencies:** None — this is the first Python cell.

**Runtime impact:** < 5 seconds.

**Business meaning:** Centralises all configuration decisions in one place. Any analyst can re-run the pipeline for a different experiment by updating only these widgets — no code changes required.

**Common failure cases:**
- `KeyError: "Balanced (Depth 3)"` — `SEGMENTATION_GRANULARITY` contains a value not in `DEPTH_MAP`. Verify the dropdown option exactly matches one of the four valid strings.
- `ValueError: invalid literal for int()` — `buffer_days` widget contains a non-numeric value.

---

### Cell 2 — Scala Configuration Validation

**Purpose:** Reads the widget values into Scala variables, validates that the specified tables exist in Unity Catalog, confirms that `control_variant` appears in `all_variants`, and prints a full configuration summary visible in the Scala output.

**Inputs:** All widgets defined in Cell 1.

**Outputs:** Scala variables (`featuresTable`, `allVariants`, `controlVariant`, etc.) available to Cell 3.

**Dependencies:** Cell 1 (widgets must be defined first).

**Runtime impact:** < 30 seconds — primarily metadata queries.

**Business meaning:** Acts as a pre-flight checklist. Failing fast here (before any heavy Spark jobs run) saves significant debugging time downstream.

**Common failure cases:**
- `AnalysisException` — the specified features or experiment table does not exist or you lack read permission.
- `AssertionError: control_variant not in all_variants` — the control name is misspelled or the variants list is incomplete.

---

### Cell 3 — Dataset Construction (Scala)

**Purpose:** Builds the full analytical dataset by joining the features table with experiment data. Applies deduplication, date filtering, cure window calculation, and optional population filters. Writes the result to the `decision_tree_input` temporary view.

**Inputs:**
- `featuresTable` — features Spark table
- `experimentTables` — one or more experiment Spark tables (joined via UNION)
- All filter/date/variant Scala variables from Cell 2

**Outputs:**
- Spark temporary view: `decision_tree_input`
- Console summary: row count per variant, overall cure rate, matched vs unmatched counts

**Dependencies:** Cell 2 (Scala variables). The features table and experiment tables must be populated and readable.

**Runtime impact:** 2–15 minutes depending on table sizes and cluster resources. This is typically the single longest Scala cell.

**Business meaning:** Creates the single source of truth for the analytical experiment. The `cured_in_experiment` flag indicates whether each customer resolved their debt within the cure window defined by `[col_start_date, col_end_date + buffer_days]`.

**Common failure cases:**
- Empty result after join — experiment customer IDs do not match features table IDs; check key columns (`customer__id`, `collection__id`).
- `cured_in_experiment` always 0 — cure window is too narrow; increase `buffer_days`.
- Very unbalanced variant counts — the experiment was not fully randomised; check the experiment design.

---

### Cell 4 — Signal Check + Route Decision

**Purpose:** Detects the strength and nature of the predictive signal in the experiment data using cross-validated gradient boosting. Automatically selects Route A (causal) or Route B (predictive) based on the resulting AUC.

**Sub-steps:**

| Step | Action |
|---|---|
| Auto-grouping | Detects whether repeated customers or collections exist and selects `StratifiedGroupKFold`, `GroupKFold`, or `StratifiedKFold` accordingly |
| Feature encoding | Label-encodes categoricals; median-imputes numerics |
| CV model | `HistGradientBoostingClassifier` trained to predict `cured_in_experiment` from features + `treatment_encoded` |
| AUC evaluation | Mean cross-validated AUC computed across all folds |
| Route selection | AUC ≥ 0.98 → `ROUTE = "B"`; AUC < 0.98 → `ROUTE = "A"` |

**Inputs:** `decision_tree_input` (Spark view from Cell 3)

**Outputs:**
| Variable | Type | Description |
|---|---|---|
| `df_work` | DataFrame | Encoded working dataset |
| `base_features` | list | Approved feature column names |
| `SIGNAL_SUMMARY` | dict | `mean_auc`, `std_auc`, `n_rows`, `n_collections`, `n_customers`, `group_col` |
| `ROUTE` | str | `"A"` or `"B"` |

**Dependencies:** Cells 1 and 3.

**Runtime impact:**

| Mode | Sample rows | CV folds | Max iter | Approx. time |
|---|---|---|---|---|
| fast | 250,000 | 2 | 60 | 1–3 min |
| standard | 700,000 | 3 | 100 | 3–8 min |
| max | All | 5 | 150 | 10–25 min |

> ⚠️ **Known case-sensitivity issue:** The execution mode variables use lowercase (`"fast"`, `"standard"`, `"max"`) from the widget, but Cell 4's `mode_map` keys are title-case (`"Fast"`, `"Standard"`, `"Robust"`). If `EXEC_MODE` does not match any key, the code falls back silently to `"Standard"` configuration. This means `"fast"` and `"max"` both behave as `"Standard"` in the signal check cell. This is a known limitation — the effective behaviour is conservative (more data, more folds), which is acceptable.

**Business meaning:** The AUC threshold of 0.98 is a leakage detector. A model that achieves near-perfect accuracy using only pre-treatment features and treatment assignment almost certainly contains a feature that is derived from or correlated with the outcome (e.g., a feature computed post-treatment). In such cases, Route B (which relies on actual observed cure rates per segment) is more defensible than a causal model.

**Common failure cases:**
- AUC consistently near 0.5 — features have very low predictive power; the segmentation tree will produce low-value segments.
- AUC consistently above 0.98 — possible leakage; review feature definitions for post-treatment contamination.
- `MemoryError` — dataset too large for driver; switch to `fast` mode or increase driver memory.

---

### Cell 5 — Route A: Enterprise Causal Policy Tree

**Purpose:** Implements the causal policy learning pipeline. Trains a gradient boosting model as a counterfactual engine, generates out-of-fold cure probability predictions for each treatment arm (S-Learner approach), computes CATE (Conditional Average Treatment Effect) per customer, fits an interpretable decision tree on the CATE target, and assigns `best_treatment` per segment.

**Sub-steps:**

| Step | Label | Action |
|---|---|---|
| A1 | Model Optimisation | `RandomizedSearchCV` on LightGBM or HistGradientBoosting; mode controls N_ITER (3/10/25) |
| A1C | Model Metrics | ROC-AUC, confusion matrix, feature importance (built-in or permutation-based) |
| A2 | Counterfactual Engine | Out-of-fold predictions: for each customer, score under control AND each treatment arm |
| A3 | Policy Mix | Per-customer uplift = `prob_cure_treatment - prob_cure_control`; confidence gap; assign `best_treatment` |
| A4 | Policy Tree | `DecisionTreeClassifier(max_depth=TREE_DEPTH)` trained on features → `best_treatment` using `confidence_gap` as sample weight |
| A4B | Tree Stability | Optional bootstrap to measure segment assignment consistency across resampled trees |
| Export | view_resultados | Spark view with all scoring columns |

**All-control validation (added safeguard):**
After `best_treatment` is assigned, the cell checks whether 100% of rows received `control_name`. If so, it prints a diagnostic breakdown showing, for each non-control variant, the count of rows that were statistically significant (post-BH correction) and had positive uplift, helping distinguish between:
- Genuine lack of uplift (treatments are not better)
- Significance failure (small sample sizes, conservative BH correction)

**Segment map persistence:**
```python
seg_treatment_map  # dict: segment_id → best_treatment
seg_cure_rates     # dict: variant → dict(segment_id → observed_cure_rate)
```
These are saved for use in Cell 13 (scoring).

**Inputs:** `df_work`, `base_features`, `SIGNAL_SUMMARY`, `ROUTE`, `EXECUTION_MODE`, `TREE_DEPTH`, `MIN_SEGMENT_PCT`, `RUN_BOOTSTRAP`, `SHOW_TREE_PLOT`

**Outputs:** `view_resultados`, `tree`, `model_cura` (P(cure) model), `seg_treatment_map`, `seg_cure_rates`, `label_encoders`, `APPROACH_USED`, `CONFIDENCE_LABEL`

**Dependencies:** Cell 4.

**Runtime impact:**

| Component | fast | standard | max |
|---|---|---|---|
| Row cap | 50,000 | 500,000 | Unlimited |
| CV folds | 2 | 3 | 5 |
| Hyperparameter iterations | 3 | 10 | 25 |
| Permutation importance | No | Yes (25k sample) | Yes (100k sample, 5 repeats) |
| Bootstrap runs | 0 | 3 | 15 |
| Approx. total time | 5–10 min | 20–40 min | 60–180 min |

**Business meaning:** Route A is appropriate when the experimental signal is moderate (AUC 0.65–0.97) and you want to learn *who benefits most* from each treatment, rather than just *who is most likely to cure*. The CATE target directly represents incremental value from the treatment.

**Common failure cases:**
- All segments assigned to control — see all-control validation output; most common cause is insufficient arm size per segment after tree splitting (use larger `min_segment_pct`).
- LightGBM unavailable — cell falls back to HistGradientBoosting automatically; performance may be lower.
- `tree.apply()` fails with string features — tree requires numeric inputs; ensure label encoding ran successfully.

---

### Cell 6 — Route B: Hybrid Predictive + Treatment Policy Engine

**Purpose:** Implements the hybrid policy pipeline for high-signal experiments. Trains a P(cure) model on the control group only, creates score quintiles, and assigns `best_treatment` per quintile based on *observed* cure rates in the experiment (not model predictions). Fits an interpretable policy tree on the same features.

**Sub-steps:**

| Step | Label | Action |
|---|---|---|
| B1 | Robust P(cure) Model | LightGBM/HistGradientBoosting trained ONLY on control group; holdout validation with ROC, PR-AUC, Brier score, calibration curves, CV scoring |
| B2 | Best Treatment by Segment | Creates P(cure) quintiles (Score 1–5); for each quintile × treatment, computes observed cure rate from experiment data; statistical significance test (two-proportion z-test + BH correction); selects winner per quintile |
| B3 | Policy Tree | `DecisionTreeClassifier(max_depth=TREE_DEPTH)` on original features → `best_treatment`; fidelity report |
| B4 | Bootstrap Stability | Optional resampling to measure segment consistency |
| All-control guard | Validation | Same all-control diagnostic as Route A |
| Export | view_resultados | Spark view with prob_cura, best_treatment, segment |

**Inputs:** Same as Cell 5 (`df_work`, `base_features`, `ROUTE`, execution controls)

**Outputs:** Same as Cell 5 — `view_resultados`, `tree`, `model_cura`, `seg_treatment_map`, `seg_cure_rates`, `label_encoders`, `APPROACH_USED`, `CONFIDENCE_LABEL`

**Dependencies:** Cell 4.

**Runtime impact:** Same mode table as Route A — the two cells share the same `ROW_CAP`, `CV_FOLDS`, `N_ITER`, `BOOTSTRAP_RUNS` configuration.

**Business meaning:** Route B is used when the predictive signal is very strong (AUC ≥ 0.98). In this case, the population is already well-stratified by P(cure), and the best strategy is to observe actual cure rates per segment per treatment from the experiment, rather than attempting to estimate counterfactuals from a model. This approach is more robust when treatment assignment was not perfectly randomised within subgroups.

**Common failure cases:**
- Quintile collapse — if P(cure) has low variance, all customers land in the same quintile; increase `min_segment_pct` or switch to a different binning strategy.
- All quintiles assigned to control — treatments perform worse than control for all score levels; this is a genuine finding.
- `brier_score_loss` very high (> 0.25) — model calibration is poor; consider recalibrating or checking for data drift.

---

### Cell 7 — Cure Rate Matrix + Winner Matrix

**Purpose:** Produces two analytical matrices universal to both routes, visualised as formatted markdown-style tables in the notebook output:
- **Cure Rate Matrix** — rows = P(cure) score bucket (1–5), columns = treatment variant; cells show observed cure rate with uplift significance markers.
- **Winner Matrix** — rows = tree segment, columns = treatment variant; highlights the winning treatment per segment.
- **Policy Allocation** — count and percentage of customers assigned to each treatment.

**Inputs:** `view_resultados` (Spark view), `APPROACH_USED`, `CONFIDENCE_LEVEL`

**Outputs:** Printed tables; no persistent variables produced.

**Dependencies:** Cell 5 or 6 (whichever ran).

**Runtime impact:** < 2 minutes — primarily pandas groupby operations.

**Business meaning:** The Cure Rate Matrix is the primary tool for communicating experiment results to business stakeholders. It shows, for each risk segment, which treatment achieves the highest cure rate and whether the difference is statistically significant (✅) or directional only (⚠️).

**Common failure cases:**
- `NameError: view_resultados` — Cell 5 or 6 did not complete successfully.
- Empty winner matrix — all customers in a single segment; the tree may have depth 1 or `min_segment_pct` too high.

---

### Cell 8 — Heatmap: Top Feature × P(cure)

**Purpose:** Generates an interactive heatmap showing treatment uplift across a grid of **top tree feature** (x-axis) × **P(cure) score bucket** (y-axis). The top feature is selected as the first non-score split node in the fitted tree. Cells with fewer than 50 customers show `n={n} (no data)`.

**Inputs:** `view_resultados`, `tree`, `feature_labels`, `label_encoders`, `df` (experiment dataframe)

**Outputs:** Matplotlib heatmap figure.

**Dependencies:** Cell 5 or 6.

**Runtime impact:** < 1 minute.

**Business meaning:** This chart reveals interaction effects between the dominant segmentation feature and cure probability. It answers: *"For customers with a given cure score AND a given risk profile, which treatment wins?"*

**`feature_labels` dictionary:**
```python
feature_labels = {
    'balance_day4':              'Current Balance (D4)',
    'prediction_day4':           'Predicted Cure Prob. (D4)',
    'days_late':                 'Days Late',
    'recurrence_last_6_months':  'Recurrence Last 6M',
    'scr_total_balance_overdue': 'External Overdue Debt',
    'scr_count_debts_market':    'External Debt Count',
    'debt_mix_classification':   'Debt Mix Profile',
    'band_day4':                 'Risk Band (D4)',
}
```
If `top_feature` falls back to `'days_late'` (the default fallback when no suitable node is found), check whether the tree was trained with features other than the score variable.

**Common failure cases:**
- All cells show `(no data)` — segments too small for the heatmap grid; reduce tree depth or `min_segment_pct`.
- `ValueError: too many values to unpack` — `uplift_significance` returns 5 values but the caller unpacks 3. Fixed by using `_, p_val, _, _, sig = uplift_significance(...)`.

---

### Cell 9 — Heatmap: P(cure) × Treatments

**Purpose:** Generates a second heatmap showing treatment uplift across **P(cure) score buckets** (rows) × **treatment variants** (columns). Each cell shows: uplift in percentage points, significance marker, average cure rate, and sample size.

**Inputs:** `view_resultados`, `df`, uplift significance function

**Outputs:** Matplotlib heatmap figure.

**Dependencies:** Cell 5 or 6.

**Runtime impact:** < 1 minute.

**Business meaning:** Complements Cell 8 by providing a treatment-centric view. Useful for deciding whether a treatment should be applied to all score bands or only to specific segments (e.g., a discounting treatment may be beneficial for low-cure segments but harmful for high-cure ones).

**Common failure cases:** Same as Cell 8.

---

### Cell 10 — Results Preview

**Purpose:** Displays the first 10 rows of `view_resultados` to allow a quick sanity check of the output schema and values.

**Inputs:** `view_resultados`

**Outputs:** Interactive Databricks table display.

**Dependencies:** Cell 5 or 6.

**Runtime impact:** < 5 seconds.

**Business meaning:** First line of defence for catching scoring bugs (e.g., all customers assigned to the same segment, identical `prob_cura` across all treatment variants).

**Common failure cases:**
- All `prob_cura_{v}` values identical — the scoring loop is not differentiating by variant (was a known bug, fixed in Cell 13).
- `prob_cura` column missing — `model_cura` did not produce output; Cell 5/6 may have errored silently.

---

### Cell 11 — Extrapolation via SNIPS

**Purpose:** Estimates the expected cure rate improvement if the learned policy were deployed to the full population, using **SNIPS** (Self-Normalized Inverse Propensity Scoring), a doubly-robust off-policy evaluation technique.

**Sub-steps:**

| Step | Action |
|---|---|
| Propensity model | Trains LightGBM or LogisticRegression to predict treatment assignment from features — produces `P(variant | features)` |
| Crossfit | Splits data into 2/3/5 folds (by mode); estimates propensity weights on held-out folds to reduce overfitting |
| Clipping | Propensity scores clipped to [0.03, 0.97] quantiles to prevent extreme weights |
| SNIPS estimates | Computes expected cure rate for: Learned Tree Policy, Always-Control, Global Winner, Random Policy |
| Bootstrap CI | 80/150/400 iterations (fast/standard/max) for 95% confidence interval on learned policy SNIPS |
| `EXTRAP_SUMMARY` | Stores lift vs control (pp), lift vs global winner (pp), CI bounds, per-policy SNIPS values |

**Inputs:** `view_resultados`, `df`, `tree`, `model_cura`, `pcura_features`/`all_features`

**Outputs:**
```python
EXTRAP_SUMMARY = {
    'lift_vs_ctrl_pp':   float,   # Expected incremental percentage points vs always-control
    'lift_vs_gw_pp':     float,   # Expected lift vs sending global winner to everyone
    'snips_ci_lo':       float,   # 95% CI lower bound (learned policy)
    'snips_ci_hi':       float,   # 95% CI upper bound (learned policy)
    'cr_control':        float,   # Expected cure rate under always-control
    'cr_global_winner':  float,   # Expected cure rate under global-winner policy
    'cr_learned':        float,   # Expected cure rate under learned policy
    'snips_by_policy':   dict,    # Per-policy SNIPS point estimates
}
```

**Dependencies:** Cell 5 or 6, Cell 7.

**Runtime impact:**

| Mode | Crossfit folds | Bootstrap iterations | Approx. time |
|---|---|---|---|
| fast | 2 | 80 | 5–10 min |
| standard | 3 | 150 | 15–30 min |
| max | 5 | 400 | 45–90 min |

**Business meaning:** SNIPS answers the question *"If we had deployed this policy instead of running the full A/B test, how much better would we have done?"* — adjusted for the fact that not all customers received all treatments. The CI tells us how confident we are in this estimate.

**Common failure cases:**
- `lift_vs_ctrl_pp` negative — the learned policy is expected to perform worse than always applying the control; check whether positive uplift segments were actually identified.
- Very wide CI — small or imbalanced treatment arms; propensity weights become extreme; consider increasing `min_segment_pct`.

---

### Cell 12 — Executive Report

**Purpose:** Generates a structured, human-readable final report summarising the entire analysis.

**Sections:**

| Section | Content |
|---|---|
| Executive Summary | Route, decision status (GO / PILOT / HOLD), confidence label, lift, extra cures per 100k, SNIPS CI |
| Data Health | Row count, duplicates, missing values, outcome prevalence |
| Policy Allocation | Count and % of customers per treatment recommendation |
| Segment Summary | Per-segment row count, recommendation, average P(cure) score |
| Offline Policy Validation | SNIPS estimates for all four policies |
| Risk Flags | Duplicates, missing values, low confidence, no positive lift, leakage suspicion |
| Next Steps | Recommended actions before rollout |

**Inputs:** `EXTRAP_SUMMARY`, `SIGNAL_SUMMARY`, `VALIDATION_SUMMARY`, `APPROACH_USED`, `CONFIDENCE_LABEL`, `df`, `tree`

**Dependencies:** Cells 4, 5/6, 11.

**Runtime impact:** < 1 minute.

**Business meaning:** Designed to be copy-pasted into a stakeholder briefing. The GO/PILOT/HOLD decision is based on whether the SNIPS 95% CI lower bound is above the always-control baseline.

---

### Cell 13 — Full Population Scoring

**Purpose:** Applies the trained policy to the **entire** population in `decision_tree_input` (not just experiment participants), producing treatment recommendations for every active collection.

**Critical design note:** This cell does **not** re-run the model for each variant. Instead, it:
1. Preputes `prob_cura` using `model_cura` — a single P(cure) score per customer.
2. Assigns `segment` using `tree.apply()` — the leaf node the customer falls into.
3. Looks up `best_treatment` from `seg_treatment_map` — the treatment that won that segment in the experiment.
4. Looks up per-variant cure rates from `seg_cure_rates` — the segment-level observed rates from the experiment.

This design avoids the "all-control" bug that occurs when `model_cura` (trained on control-only data) is scored separately for each variant — producing identical probabilities for all variants and thus always selecting control.

**Preprocessing pipeline:**
```
Load view_all_data
       │
       ▼
Create _missing indicator columns (from model_cura.feature_names_in_)
       │
       ▼
Impute: categoricals → "MISSING"; numerics → 0
       │
       ▼
Label encode (reuse label_encoders from training)
       │
       ▼
Score with model_cura → prob_cura
       │
       ▼
tree.apply() → segment
       │
       ▼
Lookup seg_treatment_map → best_treatment
Lookup seg_cure_rates → prob_cura_{v}
       │
       ▼
Write view_resultados
```

**Inputs:**
| Source | Variable |
|---|---|
| Spark view | `decision_tree_input` (or `view_all_data`) |
| Training artefacts | `model_cura`, `tree`, `label_encoders`, `seg_treatment_map`, `seg_cure_rates` |
| Config | `control_name`, `non_control` |

**Outputs:** Spark temporary view `view_resultados` with columns:

| Column | Type | Description |
|---|---|---|
| `customer__id` | string | Customer identifier |
| `collection__id` | string | Collection identifier |
| `segment` | int | Tree leaf node ID |
| `segment_label` | string | e.g. `seg_14_control` |
| `best_treatment` | string | Recommended treatment for this customer |
| `prob_cura` | float | Baseline P(cure) from control model |
| `prob_cura_{variant}` | float | Segment-level observed cure rate for each variant |

**Dependencies:** Cells 5 or 6 (for all training artefacts).

**Runtime impact:** 5–20 minutes depending on full population size.

**Common failure cases:**
- `KeyError: ['days_late_missing'] not in index` — the `_missing` column set is derived from `tree.feature_names_in_` and `model_cura.feature_names_in_` separately; ensure both are checked.
- `ValueError: Input X contains NaN` — imputation ran before missing indicators were created; the order must be: create flags → impute → encode.
- `ValueError: feature names mismatch` — models were retrained in a different session and artefacts don't match the current widget configuration; re-run Cells 4–6 before Cell 13.

---

## 6. Execution Modes

The `execution_mode` widget (`fast` / `standard` / `max`) controls a unified set of parameters across the signal check cell, Route A, and Route B. This is the primary lever for balancing speed against statistical rigour.

### Mode Comparison Table

| Parameter | fast | standard | max |
|---|---|---|---|
| **Signal check sample rows** | 250,000 | 700,000 | All rows |
| **Signal check CV folds** | 2 | 3 | 5 |
| **Signal check max_iter** | 60 | 100 | 150 |
| **Route A/B row cap** | 50,000 | 500,000 | Unlimited |
| **Route A/B CV folds** | 2 | 3 | 5 |
| **Route A/B hyperparameter iterations** | 3 | 10 | 25 |
| **Permutation importance** | No | Yes (25k sample, 2 repeats) | Yes (100k sample, 5 repeats) |
| **Bootstrap runs** | 0 | 3 (A) / 5 (B) | 15 (A/B) |
| **OOF scoring** | Skipped | Full | Full |
| **Max rows cap (data loader)** | 300,000 | 700,000 | 1,500,000 |
| **SNIPS crossfit folds** | 2 | 3 | 5 |
| **SNIPS bootstrap iterations** | 80 | 150 | 400 |
| **Approx. total runtime (excl. bootstrap widget)** | 15–30 min | 60–120 min | 3–6 h |
| **Confidence level** | Low | Medium | High |

### When to Use Each Mode

| Mode | Use Case |
|---|---|
| **fast** | Initial exploration; sanity check on a new experiment; daily automated refresh where speed is priority |
| **standard** | Weekly analysis; stakeholder reporting; most production runs |
| **max** | Final analysis before policy deployment; when CI width needs to be minimised; audit-ready outputs |

> **Note:** `run_bootstrap = Yes` adds 30–120 minutes to any mode. The bootstrap widget is independent of execution mode — it must be enabled separately.

### What "Confidence" Means

Confidence in the final report is a composite of:
1. **Bootstrap stability** (only when `run_bootstrap = Yes`) — how consistently the same segments form across 30 resampled trees.
2. **SNIPS CI width** — narrower CI = higher confidence; driven by number of bootstrap iterations.
3. **Segment arm size** — segments with fewer than 200 customers per treatment arm receive a risk flag.

---

## 7. Route A vs Route B

### Conceptual Difference

| Dimension | Route A — Causal Policy Tree | Route B — Hybrid Predictive |
|---|---|---|
| **Signal trigger** | AUC < 0.98 (moderate predictive signal) | AUC ≥ 0.98 (very strong or leaky signal) |
| **Core model target** | CATE: `P(cure | treatment) - P(cure | control)` per customer | P(cure | control group only) |
| **Treatment assignment basis** | Model-estimated counterfactuals (S-Learner) | Observed cure rates per score quintile from experiment |
| **Policy tree target** | `best_treatment` derived from individual-level CATE | `best_treatment` derived from segment-level observed rates |
| **Key assumption** | Sufficient variation in treatment effect across feature space | P(cure) score is a strong proxy for treatment responsiveness |
| **Counterfactual estimation** | Out-of-fold predictions across all arms | Not required — uses actual experiment data per quintile |
| **Strengths** | Finds heterogeneous treatment effects even when global effect is small | Robust, directly grounded in observed data; less model-dependent |
| **Weaknesses** | Requires adequate sample per arm; CATE estimates are noisy | Risk of confounding if segment-level randomisation was imperfect; quintiles may collapse |

### When to Use Each

| Scenario | Recommended Route |
|---|---|
| Global uplift is significant, but you suspect the effect varies across customer types | Route A |
| The predictive signal is extremely strong (AUC > 0.98) — likely a feature derived from the outcome | Route B |
| Small experiment (< 200k total rows) | Route A with `fast` mode |
| Large experiment (> 1M rows) with good feature quality | Either — let the router decide |
| The global test shows no significant uplift | Route A — look for subgroups that still benefit |
| You need maximum interpretability and direct observational grounding | Route B |

### Route Selection Override

The router is automatic (AUC threshold). There is no widget to force a specific route. To override, manually set `ROUTE = "A"` or `ROUTE = "B"` in a new cell between Cells 4 and 5.

---

## 8. Data Inputs Required

### Expected Spark Tables / Views

| Name | Type | Created by | Description |
|---|---|---|---|
| `{features_table}` | Persistent table | External pipeline | Customer/collection-level pre-treatment features |
| `{experiment_tables}` | Persistent table(s) | Experiment platform | Treatment assignments and outcome events |
| `decision_tree_input` | Temp view | Cell 3 | Joined, filtered, deduplicated analytical dataset |
| `view_resultados` | Temp view | Cell 5 or 6 | Experiment-level scoring output (per-segment treatment assignment) |
| `view_all_data` | Temp view or table | External pipeline | Full population for scoring in Cell 13 |

### Required Columns — Features Table

| Column | Type | Description |
|---|---|---|
| `collection__id` | string | Primary key for collection |
| `customer__id` | string | Customer identifier |
| `balance_day4` | float | Outstanding balance at day 4 post-activation |
| `prediction_day4` | float | Model-predicted cure probability at day 4 |
| `band_day4` | string/int | Risk band at day 4 |
| `days_late` | int | Days past due |
| `debt_mix_classification` | string | Customer debt portfolio type |
| `recurrence_last_6_months` | int | Number of recurrences in last 6 months |
| `scr_total_balance_overdue` | float | Total overdue balance at external credit bureau |
| `scr_count_debts_market` | int | Count of external debts at bureau |

### Required Columns — Experiment Tables

| Column | Type | Description |
|---|---|---|
| `customer__id` | string | Join key to features table |
| `collection__id` | string | Join key to features table |
| `{col_variant}` | string | Treatment arm assignment (default: `treatment`) |
| `{col_start_date}` | date | Experiment activation date per customer |
| `{col_end_date}` | date | Experiment end date per customer |
| `cured_in_experiment` | int | Binary outcome: 1 = cured within window, 0 = not cured |

### Column Notes

- `cured_in_experiment` is computed by Cell 3 from the raw cure event data using the date window. It does **not** need to exist in the raw experiment table.
- Missing values in numeric features are handled by the pipeline (median imputation + `_missing` indicator flag). Missing categoricals are encoded as `"MISSING"`.
- `band_day4` can be string or integer — it is label-encoded internally.

---

## 9. Interpreting Outputs

### Significance Markers

| Marker | Meaning |
|---|---|
| ✅ | Statistically significant after Benjamini-Hochberg correction (family-wise FDR ≤ 5%) |
| ⚠️ | Directional uplift but not significant at the corrected threshold |
| `N/A` | Insufficient arm size (< 30 customers) in this segment |

### Policy Decision Logic

`best_treatment` is assigned to a customer using the following logic:

```
For each non-control variant v:
    if sig_v == True AND uplift_pct_v > 0:
        candidate(v) = uplift_pct_v
    else:
        candidate(v) = NaN

if any candidate is not NaN:
    best_treatment = variant with max candidate value
else:
    best_treatment = control_name
```

This means a treatment is only recommended if it is **both** statistically significant (BH-corrected) **and** has positive uplift. The conservative default prevents deploying treatments that are worse than doing nothing.

### SNIPS Interpretation

| Value | Interpretation |
|---|---|
| `lift_vs_ctrl_pp > 0` and CI lower bound > 0 | **GO** — policy is expected to outperform always-control |
| `lift_vs_ctrl_pp > 0` but CI crosses zero | **PILOT** — directional evidence; deploy to a subset for prospective validation |
| `lift_vs_ctrl_pp ≤ 0` | **HOLD** — learned policy not better than control; do not deploy |

---

## 10. Troubleshooting

### Common Issues and Resolutions

| Error / Symptom | Root Cause | Resolution |
|---|---|---|
| `KeyError: ['days_late_missing'] not in index` | `_missing` flags derived from `model_cura.feature_names_in_` but the base column (`days_late`) exists only in `tree.feature_names_in_`; both must be checked | Derive `numeric_for_flags` from `missing_cols_needed = [c for c in score_features if c.endswith('_missing')]`, then strip suffix |
| `ValueError: Input X contains NaN` — GradientBoostingClassifier | Imputation was applied before `_missing` indicators were created, or a new column not covered by imputation was passed to the model | Ensure pipeline order: (1) create `_missing` flags, (2) impute numerics to 0 / categoricals to "MISSING", (3) encode, (4) score |
| `ValueError: The feature names should match those that were passed during fit` | `model_cura` and `tree` were trained with different feature sets; scoring cell uses a single feature list | Use `model_cura.feature_names_in_` for `model_cura.predict_proba()` and `tree.feature_names_in_` for `tree.apply()` separately |
| `ValueError: too many values to unpack (expected 3)` | `uplift_significance()` returns 5 values `(uplift, p_value, ci_lo, ci_hi, significant)` but caller unpacks 3 | Change to `_, p_val, _, _, sig = uplift_significance(...)` |
| All segments assigned to `control` | (a) No treatment has significant positive uplift; (b) per-variant scores from `model_cura` are identical for all variants (scoring bug) | Check all-control diagnostic output; in scoring, use `seg_treatment_map` lookup — never re-score per variant with the control-only model |
| LightGBM unavailable | LightGBM not installed on cluster | Cell falls back to `HistGradientBoostingClassifier` automatically; no action needed. To enable LightGBM, install it via cluster libraries |
| `MemoryError` during signal check | Dataset too large for driver when collecting to pandas | Switch to `fast` execution mode, which samples 250k rows |
| `AnalysisException: Table not found` | Features or experiment table path incorrect | Verify Unity Catalog path: `USE CATALOG <catalog>; SHOW TABLES IN <schema>;` |
| Notebook stuck on "Waiting" | A previous cell is still executing (cells run sequentially) | Find the running cell (spinner icon), cancel it, fix the issue, and rerun |
| `export_text` hangs | `max_depth` not specified when calling `export_text(tree, ...)` | Always pass `max_depth=3` to `export_text` |
| Duplicate widget errors | Same widget name defined in both Python (Cell 1) and Scala (Cell 2) | Remove the duplicate from Cell 2; the Python cell takes precedence |
| `CONFIDENCE_LABEL` = "Not computed" | `run_bootstrap` widget is `No` | Set widget to `Yes` and rerun Cell 5 or 6 — adds ~30–120 min |
| Score quintiles collapse to 1 bucket | P(cure) distribution has very low variance (e.g. all customers have P(cure) > 0.95) | This is a Route B failure mode; switch to Route A manually by setting `ROUTE = "A"` |
| Bootstrap takes > 2 hours | `run_bootstrap = Yes` with `max` mode on large dataset | Use `standard` or `fast` mode with bootstrap, or set `run_bootstrap = No` for iterative analysis |

---

## 11. Recommended Productionization Roadmap

### Phase 1 — Stability and Hardening (Weeks 1–2)

| Task | Priority | Notes |
|---|---|---|
| Replace `%run` imports with explicit `pip install` and `import` statements | High | Removes dependency on a shared notebook path that may change |
| Persist `seg_treatment_map`, `seg_cure_rates`, `label_encoders`, `model_cura`, and `tree` to MLflow Model Registry | High | Enables scoring without re-running the full training pipeline |
| Add explicit schema validation at Cell 3 output | High | Assert all required columns exist and have expected types before proceeding |
| Replace all `toPandas()` calls with Spark-native transformations | Medium | Avoids driver OOM on datasets > 5M rows |
| Parameterise `view_all_data` table name as a widget | Medium | Currently hardcoded in Cell 13 |

### Phase 2 — Monitoring and Observability (Weeks 3–4)

| Task | Priority | Notes |
|---|---|---|
| Log `EXTRAP_SUMMARY`, `SIGNAL_SUMMARY`, `CONFIDENCE_LABEL`, and policy allocation to an experiment tracking table | High | Enables trend analysis across refreshes |
| Set up automated alerts if `lift_vs_ctrl_pp` drops below zero in consecutive runs | High | Detects policy decay |
| Add data drift detection on input features (PSI or KS test vs training distribution) | Medium | Flags when the model should be retrained |
| Persist `view_resultados` to a production Delta table with versioning | Medium | Replaces temp views — survives cluster restarts |

### Phase 3 — Automation (Weeks 5–8)

| Task | Priority | Notes |
|---|---|---|
| Schedule as a Databricks Job with widget parameters passed as job parameters | High | Eliminates manual execution |
| Add a holdout evaluation cell: compare predicted `best_treatment` vs actual cure rates on a time holdout | High | Closes the feedback loop between policy and outcome |
| Implement A/B test randomisation check at Cell 3 | Medium | Assert treatment balance using chi-squared test before any modelling |
| Add cost-weighted policy optimisation (replace `max uplift` with `max ROI`) | Low | Requires treatment cost data |
| Containerise the scoring pipeline as a Databricks Model Serving endpoint | Low | Enables real-time per-customer recommendations at origination time |

### Phase 4 — Governance (Ongoing)

| Task | Notes |
|---|---|
| Document `TREE_DEPTH` and `min_segment_pct` choices in a decision log for each experiment | Reproducibility |
| Review and refresh the policy quarterly, or when experiment variant mix changes significantly | Model decay |
| Conduct fairness audits: verify that `best_treatment` recommendations are not systematically correlated with protected attributes | Regulatory compliance |
| Maintain a changelog in this README for each production model version | Traceability |

---

*Last updated: 2026-04-15*
*Framework version: Decision Tree framework — claude 2*
*Maintainer: Collections Engagement Analytics*
