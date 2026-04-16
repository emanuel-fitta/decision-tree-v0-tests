# Prompt: Generate Executive Report from Decision Tree Notebook

Use this prompt to generate an executive report from any `Decision Tree framework-test *.ipynb` notebook. Replace `[NOTEBOOK PATH]` with the actual file path.

---

## Prompt

```
Read the Jupyter notebook at [NOTEBOOK PATH] and extract ALL outputs exactly as they appear — every number, table, metric, and printed text. Do not summarize, round, or omit any values.

Extract the following:
1. Notebook configuration: execution mode, experiment table name, variants, control variant, treatment column, tree depth, min segment size, confidence filter, bootstrap settings
2. Dataset: total rows, unique customers, training rows used, full population scored
3. Route selected (A or B) and reason
4. Predictive model: algorithm used, train AUC, CV AUC per fold, mean CV AUC, std, best hyperparameters, feature importance table (all features and scores)
5. Score bucket distribution (5 buckets): N per bucket, P(cure) per bucket, cure rate per treatment per bucket, uplift vs control, p-values
6. Segment winner table: all segments, N per segment, P(cure), cure rate per treatment, uplift, p-value, recommended treatment
7. Tree structure: depth, number of leaves, root split variable, complete tree rules if printed
8. Policy allocation: % and N per treatment
9. Bootstrap results: stability %, segmentation confidence %, number of iterations
10. Tree fidelity score
11. SNIPS off-policy evaluation: learned policy estimate, always-control estimate, global winner estimate, random policy estimate, lift, bootstrap CI (lower, upper, width, status)
12. Any warnings, anomalies, or flags printed (missing values, low confidence, fallback model, etc.)
13. Any summary or comparison tables printed at the end
14. Experiment identifier and report generation timestamp

After extracting all data, write an executive report following these exact specifications:

---

REPORT SPECIFICATIONS:

Audience: Non-technical business readers — operations managers, collections leadership, product directors. No statistical jargon without plain-language explanation. Every number must be exact and taken directly from the notebook output.

File name: REPORT_[EXPERIMENT_NAME]_EXECUTIVE.md

Tone: Direct, precise, business-oriented. Explain what the finding means for decisions, not just what the number is.

---

REQUIRED SECTIONS (in this order):

**Header**
- Title: Executive Report — [Experiment description]
- Subtitle: Experiment: `[table name]` | Analysis Date: [date from notebook]
- Opening blockquote: one sentence explaining what the experiment tests (the business question)

**Key findings at a glance**
A summary table with: full population analysed, training set, overall outcome rate, execution mode, AUC, tree fidelity, bootstrap stability, segmentation confidence, estimated lift vs control, decision status (PILOT ONLY / READY / NOT RECOMMENDED).

**Section 1: Context and experiment design**
- The business question in plain language
- Treatments tested: table with treatment name and description
- Configuration used: table with all widget parameters

**Section 2: Model quality and predictive signal**
- Algorithm used
- AUC table: train, each CV fold, mean CV AUC ± std
- Feature importance table with business-language explanation of each feature
- One-sentence interpretation of the dominant signal

**Section 3: Score bucket analysis**
- Full table: score bucket, P(cure), N, cure rate per treatment, uplift vs control, significance
- Bullet-point interpretation of what each score group tells us
- Highlight any score group where a non-control treatment wins

**Section 4: Segment analysis**
- Full segment winner table: all segments with N, P(cure), cure rates, uplift, significance, recommended treatment
- Highlight winning non-control segments with a dedicated sub-section explaining the customer profile and uplift
- Policy allocation table: treatment, proportion, estimated full-population N

**Section 5: Tree structure and segmentation logic**
- Root split variable and threshold
- Tree logic summary (text representation of the main decision paths)
- Table: tree fidelity, bootstrap stability, segmentation confidence — with one-sentence interpretation of each

**Section 6: Off-policy evaluation**
- SNIPS estimates table: all four policies (learned, always-control, global winner, random)
- Lift vs control and estimated extra outcomes per 100k
- Bootstrap CI with status (✅ above control / ⚠️ overlaps / ❌ below)
- If SNIPS anomalies are present (random > learned, global winner < control), explain them as IPW noise artefacts caused by small sample sizes — direct the reader to rely on raw experiment rates instead

**Section 7: Data quality flags**
- Table of all warnings and anomalies found in the notebook
- Plain-language explanation of each flag and its practical implication
- If any flags are critical (all-zero feature importance, model engine fallback, policy collapse, missing values), call them out explicitly

**Section 8: Strategic recommendations**
- One primary recommendation stated plainly in the first sentence
- Sub-section per actionable finding (one per non-control winning segment or treatment)
- Customer profile description for each recommendation (what kind of customer, what action, what expected uplift)
- Explicit statement of what NOT to do (treatments or segments where non-control causes harm)

**Section 9: Execution notes and reliability**
- Table: execution mode, bootstrap iterations, model CV std, segmentation confidence, decision status
- One-sentence recommendation for the next step before deployment (e.g., re-run in Standard/Max mode, run live pilot, expand bootstrap)

**Section 10: Summary**
- Compact table: finding → detail, covering dominant recommendation, winning segments, uplift, reliability caveats, model quality, next step

**Footer**
- Italicised line: notebook name, experiment table, run date/time, execution mode, route selected

---

FORMATTING RULES:
- Use markdown tables for all tabular data
- Use ✅ for statistically significant results (p < 0.05)
- Use ⚠️ for non-significant results or warnings
- Use ❌ for critical problems
- Use ⭐ to highlight the single most important finding per section
- Bold all recommended treatments in tables
- Every number in the report must match the notebook output exactly — no rounding beyond what the notebook shows
- If bootstrap was not run, omit bootstrap-specific metrics and note it explicitly
- If the model falls back to a different algorithm than expected, explain why in Section 7 and note implications
- If segmentation confidence is below 70%, label it LOW and flag it in the decision status
- If CI overlaps control, downgrade decision status to PILOT ONLY

---

ANOMALY HANDLING RULES:
- All-zero feature importance → explain that the fallback model does not produce split-based importance scores; this does not mean features are irrelevant
- Policy collapse (>90% single treatment, <5 segments) → explain as signal weakness, not a model failure; note that the tree defaulted to the population-level best action
- Tree fidelity >99% with policy collapse → explain as a misleading metric; high fidelity means the tree agrees with the model, but the model itself may have near-zero discrimination
- SNIPS random > learned → explain as propensity weight imbalance artefact; do not interpret as "random is better than learning"
- SNIPS learned < always-control → explain as noise at small sample sizes; rely on raw cure rate comparisons instead
- Low segmentation confidence (<70%) → flag as PILOT ONLY, recommend live validation before scaling

---

THINGS TO NEVER DO:
- Do not compare results to other experiments unless the notebook itself contains cross-experiment comparisons
- Do not invent or extrapolate numbers not found in the notebook output
- Do not use statistical jargon without an immediate plain-language translation
- Do not recommend deploying any treatment without acknowledging the decision status
- Do not omit any segment from the segment winner table, even if all segments recommend control
```

---

## Usage notes

- This prompt works for both narrative experiments (e.g., BVS Threat, Block Base) and operational experiments (e.g., frequency reduction, timing).
- For experiments with more or fewer than 3 treatments, the score bucket and segment tables adapt naturally — just apply the same column structure.
- If you need to compare this report to a prior run of the same experiment, append: *"Add a final comparison section titled 'Changes vs prior run' with a table of key metrics side by side and bullet-point interpretation of the most important differences."*
- If you need to compare across multiple experiments in a series, append: *"Add a cross-experiment comparison section after Section 10 covering [list the experiment names]. Use the same metrics as the Key findings table for each."*
