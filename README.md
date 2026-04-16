# Project Guide: Collections Strategy Recommendation Engine

> **Who this document is for:** Business leaders, product managers, collections analysts, and anyone who wants to understand what this system does, why it exists, and how it works — no programming knowledge required.

> You can find the original notebook [Here](https://nubank-e2-general.cloud.databricks.com/editor/notebooks/1005459551812857?o=2093534396923660). 

## What problem does this project solve?




---

## What does the system do in plain terms?

Imagine you have just finished a collections experiment where you tested 3 or 4 different strategies with randomly assigned groups of customers (like an A/B test). The system:

2. **Learns which customer characteristics predict the success of each strategy** — do customers with more days past due respond better to a 50% write-off? Do customers with a balance below $X respond better to a simple message?
3. **Builds clear, auditable rules** — "If the customer has more than 90 days past due AND a balance above $10,000, recommend Strategy A. Otherwise, recommend Strategy B."
4. **Applies those rules to the entire active portfolio** — for each customer who has a debt today, the system says: "for this customer, the best strategy is X."

The final output is a table with every customer and their recommended strategy, ready to be used in collections operations.

---

## The idea behind the models

### What is a "model" in this context?

A model is a program that learns patterns from historical data and uses them to make predictions about new customers. This project uses two types of models that work together.

---

### Model 1: The one that predicts whether a customer will pay

The first model learns to answer the question: **"How likely is it that this specific customer will pay their debt?"**

To learn this, it looks at thousands of past cases where we know what happened: customers with certain characteristics (days past due, debt amount, product type, credit history, etc.) who either paid or did not pay. The model detects patterns and learns, for example, that customers with few simultaneous debts and fewer days past due tend to pay more often.

We call the resulting probability **P(cure)** — the probability that the customer will "cure" (pay).

> **Example:** A customer with 30 days past due, a single debt, and a good history may have a P(cure) of 85%. Another with 180 days past due and multiple debts may have a P(cure) of 12%.

---

### Model 2: The decision tree (the "brain" of the system)

The second model, the **decision tree**, is the centrepiece of the project. Its job is to answer: **"For this type of customer, which strategy maximises the probability of payment?"**

A decision tree is exactly what its name suggests: a series of chained questions, like those an expert analyst would ask. For example:

```
Does the customer have more than 90 days past due?
├── YES → Does their balance exceed $15,000?
│          ├── YES → Recommendation: 50% write-off
│          └── NO  → Recommendation: 20% write-off
└── NO  → Does the customer have more than one simultaneous debt?
           ├── YES → Recommendation: Soft collections
           └── NO  → Recommendation: Control (no discount)
```

The great advantage of the tree is that its rules are **completely readable and explainable** — anyone can follow the logic and understand why the system recommended a specific strategy for a given customer.

---

### How does the tree learn which strategy is best?

The tree does not invent rules — it learns them from the experiment data. The process is:

1. **Groups similar customers** (by characteristics such as days past due, balance, debt type).
2. **For each group, compares cure rates** across the different strategies used in the experiment.
3. **Selects the strategy with the highest cure rate** in that group, with a statistical adjustment to ensure the difference is not coincidence.
4. **Repeats** until a tree with the user-defined depth is built.

---

### Route A vs Route B: two paths to the same destination?

The system has two "operating modes" that it selects automatically based on the quality of the experiment data:

| | Route A — Causal | Route B — Predictive |
|---|---|---|
| **When is it used?** | When the experiment has a clean signal (the normal case) | When the experiment has a very strong signal — which may indicate bias or data leakage |
| **What does it do?** | Directly calculates the *incremental effect* of each treatment (how much it improves over doing nothing) | Predicts the probability of payment including the treatment as an explanatory variable |
| **Advantage** | More causally rigorous | Can exploit more complex signals |
| **In plain language** | "How much *extra* does the customer pay thanks to this strategy?" | "How likely is the customer to pay if we apply this strategy?" |

> **For the business:** Both routes produce the same type of result — a strategy recommendation per customer. The difference is technical and the system handles it automatically.

---

## The customer characteristics the system uses

The system analyses multiple variables for each customer to make decisions. These are the main categories:

| Category | Example variables |
|---|---|
| **Delinquency age** | Days past due at the start of the experiment |
| **Balance** | Total debt balance |
| **Credit behaviour** | Number of simultaneous debts in the market, total balance in the credit system |
| **Payment history** | Whether the customer had paid in previous experiments, recurrence history |
| **Debt type** | Classification of the debt mix (credit card only, mixed products, etc.) |
| **Risk segment** | Days-past-due band at day four (band_day4) |
| **Baseline probability** | The P(cure) calculated by Model 1 |

---

## The parameters (widgets): how to configure the system

The system has **18 parameters** that the user can adjust before running it. Each group is explained here in business language:

---

### Group 1: What data are we working with?

These parameters tell the system where to source the experiment data from.

| Parameter | What it configures | Example |
|---|---|---|
| **Features table** | The database with each customer's variables | `usr.coll_engagement.decisions_tree_features` |
| **Experiment tables** | The database(s) containing the A/B test results | `usr.coll_engagement.frequency_short` |
| **All variants** | The names of each strategy tested in the experiment | `control, reduce-20pct, reduce-50pct, soft` |
| **Control variant** | The name of the control group (no special treatment) | `control` |
| **Treatment column** | The name of the column that indicates which strategy each customer received | `treatment` |
| **Start date** | Name of the column with the date the experiment began for each customer | `activation_date` |
| **End date** | Name of the column with the experiment close date | `experiment_end_date` |

---

### Special parameter: Extra observation days (`buffer_days`)

> **What does it do?** Extends the time window in which a customer is considered to have "cured". Default is 0 (only within the experiment period).

**Why does it matter?** Some customers pay with a delay — they may have arranged a payment at the end of the month and the experiment closed before they paid. Increasing this parameter allows those late payments to be captured.

**Risk:** If extended too far, payments that were not caused by the experiment strategy begin to be counted. It is recommended to test with 7, 14, or 30 days depending on the debt type.

---

### Group 2: Which customers does the analysis apply to?

These optional filters allow the analysis to be run for only a subset of customers without modifying any data.

| Parameter | What it does | Example use |
|---|---|---|
| **Person type column** | Filters by customer type | Individuals only (`PF`) |
| **Person type value** | The specific value to filter on | `PF`, `PM`, `person` |
| **Product column** | Filters by product type | Credit cards only |
| **Product value** | The specific value | `credit_card`, `lending` |

> **If left blank:** The analysis includes all customers and products in the experiment.

---

### Group 3: How detailed should the segmentation be?

These parameters control how many customer groups are created and how rigorous the analysis is.

---

#### Execution mode (`execution_mode`)

Controls the speed vs. precision trade-off of the analysis.

| Option | Approximate time | When to use it |
|---|---|---|
| **fast** | 10–20 minutes | Initial exploration, quick tests |
| **standard** | 30–60 minutes | Regular experiment analysis |
| **max** | 2–4 hours | Final analysis before implementing a policy |

> **Golden rule:** Use `fast` to understand the data, `standard` for regular analysis, and `max` only when you are about to make a business decision based on the results.

---

#### Segmentation granularity (`segmentation_granularity`)

Controls how many distinct customer groups the decision tree creates.

| Option | Maximum groups | When to use it |
|---|---|---|
| **Very Simple (Depth 2)** | 4 groups | Executive presentations, quick sanity checks |
| **Balanced (Depth 3)** | 8 groups | **Recommended for most experiments** |
| **Detailed (Depth 4)** | 16 groups | Large portfolios (>1 million customers) with strong signal |
| **Advanced (Depth 5)** | 32 groups | Research only — high overfitting risk |

> **What is overfitting?** When the model learns the historical data too well and starts making decisions based on noise rather than real patterns. It is like memorising the answers to an exam without understanding the subject — it works on that specific exam but fails on a different one.

---

#### Minimum segment size (`min_segment_pct`)

Defines the minimum percentage of customers that each group must contain to be considered valid.

| Value | Minimum customers (in a 1M portfolio) | Recommended use |
|---|---|---|
| 1% | 10,000 | Very large portfolios with very strong signal |
| **2% (default)** | **20,000** | **Recommended for most cases** |
| 3% | 30,000 | Mid-sized portfolios |
| 5% | 50,000 | Small portfolios (<300k customers) |
| 10% | 100,000 | Very small datasets or exploratory analysis |

> **Why does it matter?** A group of only 50 customers does not have enough statistical information to confidently say that one strategy is better than another. This parameter prevents the system from creating segments so small that their conclusions are unreliable.

---

#### Report confidence level (`confidence_level`)

Filters which recommendations appear in the final executive report.

| Option | What it shows | When to use it |
|---|---|---|
| **Any** | All recommendations, including uncertain ones | Exploration, research |
| **Medium+ (default)** | Only recommendations with medium or high confidence | Standard analysis |
| **High only** | Only recommendations with very high statistical certainty | Before implementing in production |

---

#### Show tree visualisation (`show_tree_plot`)

| Option | Effect |
|---|---|
| **Yes (default)** | Generates a visual image of the decision tree with all its branches and rules |
| **No** | Skips the image (useful when running automatically with no one watching) |

---

#### Stability bootstrap (`run_bootstrap`)

| Option | Additional time | What it measures |
|---|---|---|
| **No (default)** | 0 minutes | — |
| **Yes** | 30 minutes to 2 hours | How stable the segments are |

**What is bootstrap and why does it matter?**

The system repeats the analysis 30 times with random variations in the data to see whether the same customers always fall in the same group. If 90% of the time a customer is in "Group A — 50% write-off", that gives high confidence. If results vary widely, it means the segment is fragile and the recommendations should be treated with more caution.

| Result | Business interpretation |
|---|---|
| ≥ 80% consistency | High confidence — the policy can be implemented |
| 60–80% consistency | Medium confidence — implement with monitoring |
| < 60% consistency | Exploratory — do not implement yet, review the data |

> **Recommendation:** Run bootstrap the first time a new experiment is analysed. Skip it during exploratory iterations and daily refreshes once the policy is stable.

---

## Why three widgets determine the quality of your analysis

Three parameters — execution mode, minimum segment size, and segmentation granularity — have a disproportionate impact on whether the system produces results that are reliable enough to act on. Each one affects a different dimension of analytical rigour. Understanding what they do, and how they interact, is essential before interpreting any output from this system.

---

### Execution Mode: the single most important control

Of all 18 parameters, execution mode has the greatest influence on the statistical quality of the analysis. It controls how deeply the system searches for patterns, how many times it tests each conclusion, and how much data it uses. The difference between `fast` and `max` is not just speed — it is the difference between an exploratory sketch and an evidence-grade decision.

#### What changes between modes

| Dimension | Fast | Standard | Max |
|---|---|---|---|
| **Data used** | Up to 300,000 rows | Up to 700,000 rows | Up to 1,500,000 rows |
| **Hyperparameter tuning** | Shallow — few configurations tested | Moderate search | Deep — hundreds of configurations tested |
| **Cross-validation folds** | 2 folds | 3 folds | 5 folds |
| **Bootstrap iterations** | Fewer resamples | 30 resamples | 30+ resamples |
| **Approximate runtime** | 10–20 minutes | 30–60 minutes | 2–4 hours |
| **Statistical confidence** | Lower | Moderate | Highest |
| **Risk of false positives** | Higher | Moderate | Lower |
| **Risk of missing weak signals** | Higher | Moderate | Lower |

#### What this means in practice

**Fast mode** is useful for a first look at the data — understanding whether the experiment has any signal, which features seem relevant, and whether the population is what you expect. Results from fast mode should not be used to make operational decisions. Because fewer rows are used and fewer model configurations are tested, the system may identify a segment or strategy that appears to work but would not hold up under more rigorous scrutiny.

**Standard mode** is the recommended default for regular analysis. It balances rigour with a manageable runtime. Results from standard mode are appropriate for presenting to a business audience and for planning a pilot, as long as the limitations of medium confidence are acknowledged.

**Max mode** is appropriate when a business decision is about to be made based on the results — a full rollout, a significant investment in operational change, or a board-level recommendation. It uses the most data, runs the most thorough model search, and applies the most conservative statistical thresholds. Counterintuitively, max mode may produce *smaller measured uplift* than fast mode, or may recommend fewer segments. This is not a failure — it is the system being more honest. Fast mode can find patterns in noise; max mode is more likely to report only patterns that are genuinely real.

> **Important:** If max mode shows less uplift than fast mode, that is the system working correctly. It is filtering out signals that were not robust enough to survive stricter testing. A smaller but confirmed improvement is more valuable than a larger improvement that may not materialise in production.

---

### Minimum Segment Size: controlling the reliability of each group

This parameter defines the smallest group the system is allowed to create. A segment containing 50 customers cannot be used to draw reliable conclusions about which strategy works best for those customers — there simply are not enough observations to distinguish real patterns from coincidence. This widget prevents the system from building such segments.

#### What happens as you raise or lower it

**Higher values (5–10%)** force the system to create only large groups. This produces fewer segments, each with a substantial number of customers, yielding more statistically reliable conclusions. The trade-off is that the system cannot identify niche opportunities — smaller sub-groups that might benefit from a differentiated approach are absorbed into larger segments and treated the same as everyone else.

**Lower values (1–2%)** allow the system to create smaller groups, enabling finer-grained personalisation and the potential to discover that a specific type of customer responds unusually well or poorly to a particular strategy. The trade-off is that small segments carry more statistical noise, meaning the measured advantage of a strategy in that segment may not hold up in production.

#### Segment size reference by portfolio

| Min Segment % | Min customers (100k portfolio) | Min customers (1M portfolio) | When to use |
|---|---|---|---|
| 1% | 1,000 | 10,000 | Research, niche opportunity search |
| **2% (default)** | **2,000** | **20,000** | **Most standard analyses** |
| 3% | 3,000 | 30,000 | Mid-sized portfolios, conservative analysis |
| 5% | 5,000 | 50,000 | Small portfolios or executive-grade decisions |
| 10% | 10,000 | 100,000 | Very small datasets or maximum stability |

> **Example:** With a portfolio of 500,000 customers and a minimum segment of 2%, each group must contain at least 10,000 customers before the system will assign it a separate strategy recommendation. A sub-population of 8,000 customers that might prefer a different strategy will be merged with its nearest neighbours rather than treated separately.

A useful way to think about this parameter: **higher values produce fewer conclusions but each conclusion is more trustworthy; lower values produce more conclusions but each one requires more scrutiny before acting on it.**

---

### Segmentation Granularity: how many customer types do we create?

This parameter controls the depth of the decision tree — how many layers of questions the system asks before arriving at a recommendation. A shallow tree asks two or three questions and creates four to eight distinct customer groups. A deep tree asks five or six questions and can create up to 32 groups.

#### What changes at each level

**Low granularity (Depth 2 — up to 4 groups):**
The system identifies only the broadest distinctions between customers. Rules are simple and easy to explain: "high-balance customers get Strategy A; everyone else gets Strategy B." This is appropriate for executive presentations, rapid operational deployment, and cases where the experiment has a relatively small sample. The risk is underfitting — genuinely different sub-populations are grouped together and assigned the same strategy, potentially leaving uplift uncaptured.

**Medium granularity (Depth 3 — up to 8 groups):**
The recommended starting point for most experiments. The system can express meaningful complexity without becoming difficult to explain or govern. Most real-world experiments have sufficient data to support 6–8 stable segments, and the output remains legible to a non-technical audience.

**High granularity (Depth 4–5 — up to 16 or 32 groups):**
The system makes finer distinctions between customer sub-types. This can reveal that a very specific profile — for example, customers with high recurrence, low balance, and multiple simultaneous debts — responds dramatically differently to a particular strategy. The risks are overfitting, governance complexity, and operational difficulty: communicating and implementing 30 different customer routing rules requires significant infrastructure and ongoing maintenance.

#### Why more segments does not mean better results

It is natural to assume that a more detailed model produces a better policy. In practice, this is often not true. Each additional layer of depth:

- Requires more data to produce stable estimates at each leaf node
- Creates smaller segments with wider uncertainty around strategy comparisons
- Increases the risk that the system identifies a pattern specific to this experiment's data that will not generalise to the next quarter

A model with 32 segments that is 55% stable across bootstrap runs is operationally worse than a model with 8 segments that is 90% stable. The simpler model will produce more consistent recommendations in production. **Tree depth should be matched to the size and quality of the experiment data, not set to the maximum available.**

---

### Decision guide: choosing the right configuration

| Objective | Execution Mode | Min Segment | Granularity |
|---|---|---|---|
| Quick first look at the data | Fast | 1–2% | Low (Depth 2–3) |
| Balanced policy discovery | Standard | 2–3% | Medium (Depth 3) |
| Executive-grade robust decision | Max | 5% | Medium (Depth 3) |
| Niche opportunity search | Standard | 1% | High (Depth 4–5) |
| Small portfolio (<100k customers) | Standard | 5–10% | Low (Depth 2–3) |
| Large portfolio (>1M customers) | Max | 2% | Medium-High (Depth 3–4) |

---

### Robustness comes from the interaction of all factors, not any single widget

No single parameter guarantees a reliable analysis. Robustness emerges from multiple factors working together:

- **Execution mode** determines how thoroughly the system searches for patterns and how conservatively it filters them
- **Minimum segment size** determines how much evidence is required before a group receives its own strategy recommendation
- **Segmentation granularity** determines how much complexity the model is allowed to express
- **Data quality** determines whether the inputs contain enough clean, consistent information to support the conclusions drawn
- **Treatment balance** determines whether the experiment had enough customers in each arm to compare strategies with statistical power
- **Experiment design** determines whether the observed differences between strategies are genuinely causal or contaminated by selection effects

A rigorous execution mode cannot compensate for an experiment where 95% of customers were in the control group. High granularity cannot compensate for a portfolio of 20,000 customers where no segment can be adequately sized. The configuration choices in this system are levers for calibrating analytical rigour — but the quality of the underlying experiment is the foundation everything else rests on.

> **Before interpreting any output from this system, confirm that the experiment was well-designed, adequately powered, and that treatment groups were randomly assigned without contamination.**

---

## What happens if I configure something incorrectly?

The system has several built-in safeguards:

| Problem | What the system does |
|---|---|
| Tables do not exist or are not accessible | Fails immediately with a clear message before processing any data |
| Control name does not match any variant | Alerts and stops execution |
| All customers are assigned to control | Shows a detailed warning explaining why (how many customers had a positive effect per variant) |
| More than 90% of customers go to control | Alerts that there are very few treatment recommendations |

---

## The full flow in one picture

```
Experiment data (completed A/B test)
          │
          ▼
┌──────────────────────────────┐
│  STEP 1: Prepare the data    │
│  • Join customer features    │
│    with experiment results   │
│  • Apply selected filters    │
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│  STEP 2: Is there real       │
│  signal?                     │
│  The system verifies that    │
│  the experiment had a        │
│  statistically real effect   │
│  and selects the analysis    │
│  method                      │
└─────────────┬────────────────┘
              │
       ┌──────┴──────┐
       ▼             ▼
   Route A       Route B
   (Causal)   (Predictive)
       │             │
       └──────┬──────┘
              │
              ▼
┌──────────────────────────────┐
│  STEP 3: Build the tree      │
│  • Learns which variables    │
│    distinguish customers     │
│  • Creates homogeneous groups│
│  • Assigns the best strategy │
│    to each group             │
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│  STEP 4: Validate results    │
│  • How much does the policy  │
│    improve over random       │
│    treatment?                │
│  • How stable are the groups?│
│    (bootstrap)               │
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│  STEP 5: Apply to the entire │
│  active portfolio            │
│  → Each customer receives a  │
│    strategy recommendation   │
└──────────────────────────────┘
```

---

## Business frequently asked questions

**When should I run this system?**
After a collections experiment has ended and you have the results. The system needs to know who paid and who did not in each treatment group.

**Do I need "perfect" experiment results?**
No. The system includes statistical tests to detect whether differences between groups are real or coincidental. If the signal is very weak, it will say so in the report.

**What do I do with the output?**
The system output is a table (`view_resultados`) with each customer and their recommended strategy. This table can be connected directly to collections management tools or the CRM.

**Does the system replace the collections team's judgement?**
No. The system is a decision-support tool. The team can always review the tree rules, question them, and decide whether to implement them. The rules are completely transparent.

**How often should I run it?**
- Once after each new experiment.
- Periodically (monthly or quarterly) to refresh recommendations if the portfolio changes significantly.
- There is no point running it without new experiment data.

**What does it mean for a customer to be "in control"?**
That the best strategy for that customer, according to the experiment data, is to apply no special treatment — or that no strategy demonstrated a significantly better result than control for their profile.

**Can I run the analysis just for credit cards and then separately for loans?**
Yes. The product filters (`product_col` and `product_val`) are designed exactly for that purpose.

---

## Glossary of key terms

| Term | Plain-language definition |
|---|---|
| **Treatment / Variant** | A specific collections strategy (e.g. 20% write-off, reminder message) |
| **Control** | The group that receives no special strategy — the baseline for comparison |
| **Cure / P(cure)** | The probability that a customer will pay their debt |
| **Segment** | A group of customers with similar characteristics assigned the same recommended strategy |
| **Decision tree** | A series of chained questions that lead to a recommendation |
| **Uplift** | The increase in payment rate attributable to a specific strategy vs. the control |
| **AUC** | Model accuracy metric (0.5 = random, 1.0 = perfect) |
| **Bootstrap** | Repeating the analysis 30 times with variations to measure how stable the results are |
| **SNIPS** | Estimate of how much the cure rate would improve if the policy were applied to the entire portfolio |
| **BH / Benjamini-Hochberg** | Statistical method to avoid false positives when comparing many groups simultaneously |
| **Propensity** | The probability that a customer received a specific treatment (used in statistical corrections) |
| **Notebook** | The interactive program where all the system code lives |
| **Databricks** | The cloud platform where the notebook runs |

---

## Limitations, Methodological Boundaries, and Future Improvements

This framework is a strong practical first version. It produces actionable, data-driven strategy recommendations that are materially better than static one-size-fits-all treatment rules. At the same time, honest communication of its boundaries is essential for interpreting results correctly and planning the next stage of development. This section explains what the framework does not do, why that matters, and what a natural upgrade path looks like.

---

### 1. This is not a fully causal decision tree

Although the framework is built on experiment data and treatment outcomes, the decision tree produced at the end of the analysis is not a pure causal tree algorithm. The distinction is important.

**How the framework actually works:**

The system follows a two-stage process. First, a predictive model (such as LightGBM or a gradient boosting classifier) estimates treatment effects or cure probabilities for each customer. Second, a decision tree is trained on top of those model outputs — its job is to compress and simplify the model's recommendations into a set of human-readable rules. The tree is an *interpreter* of the model, not the primary learning engine.

**What this means in practice:**

Purpose-built causal methods — including Causal Trees, Uplift Trees, Causal Forests, and Policy Trees — are specifically designed to find the split points in the data that maximise differences in treatment response between groups. The tree in this framework does not optimise splits that way. Instead, it approximates the model's output as faithfully as possible given its depth constraints.

As a result:

- Tree splits may prioritise approximating the model's predictions rather than isolating the true drivers of treatment heterogeneity.
- Some causal nuance in the underlying treatment response surface can be lost when compressed into a shallow tree.
- Segment rules may be broader than the true optimal boundaries that a fully causal method would identify.

**Why this approach was still the right choice for a first version:**

- The rules produced are fully legible and explainable to a non-technical audience.
- Implementation was faster and required less specialist infrastructure than causal forest methods.
- Business-friendly segment definitions are easier to operationalise and govern.
- The framework provides a credible first policy prototype that can be validated and iterated on.

The gap between "approximate causal tree" and "pure causal tree" is real but should not be overstated. For most production use cases, the practical difference in cure rate lift between these approaches is small — especially in experiments with clean randomisation and moderate sample sizes.

---

### 2. The feature set was fixed in advance, not systematically optimised

The variables the models use to segment customers — balance, days past due, recurrence history, credit bureau data, debt type — were selected based on business judgement and data availability. No automated feature discovery process was run to identify which variables, across a broad candidate pool, would most explain differences in treatment response.

**Why this matters:**

The framework can only personalise recommendations based on what it can see. If the most important driver of whether a customer responds to a particular narrative is a variable that was not included — their channel engagement history, their payment recency pattern, or their prior response to a similar campaign — the model cannot detect it. Treatment dominance that appears global (e.g. "BVS Threat works for everyone") may partly reflect an insufficient set of covariates rather than a genuinely uniform treatment response across the portfolio.

**What could be included in a broader feature set:**

| Category | Examples |
|---|---|
| Behavioural history | Number of prior collections campaigns, response rates, channel preferences |
| Payment patterns | Minimum payment behaviour, partial payment history, payment timing relative to due date |
| Campaign recency and frequency | Days since last contact, number of contacts in the last 90 days |
| Customer lifecycle | Account age, tenure, product mix changes over time |
| Timing and macro signals | Day of week, month of year, payroll proximity, macroeconomic context |
| Prior experiment responses | Cure outcomes in previous A/B tests the same customer participated in |

Expanding the feature set is one of the highest-leverage improvements available for the next version of this framework.

---

### 3. The interpreter tree may not fully reflect the underlying model

Both Route A (Causal) and Route B (Predictive) use gradient boosting models capable of capturing complex, non-linear relationships and subtle interactions between variables. The final decision tree summarises those models in a format that is human-readable — but simplification always comes at a cost.

**The fidelity gap:**

A gradient boosting model with hundreds of trees and thousands of leaves can represent a customer's cure probability as a highly nuanced function of their characteristics. The decision tree with 8 or 16 leaves cannot reproduce that level of precision. The difference between what the underlying model "knows" and what the tree "says" is called the fidelity gap. Tree fidelity — typically reported as the percentage of customers for whom the tree agrees with the model's recommendation — is a key diagnostic metric. A fidelity below 70% should be treated as a warning sign that important nuance is being lost.

**Practical consequences:**

- If the tree is too shallow, customers with meaningfully different treatment responses may collapse into the same segment and receive the same recommendation.
- If the minimum segment size constraint is high, niche populations where a different treatment would produce substantially better results may disappear into the majority segment.
- The policy recommended by the tree will almost always underperform what the underlying model could achieve if applied directly — the question is whether the interpretability and operational simplicity of the tree is worth the performance trade-off for the specific use case.

This tension between interpretability and predictive precision is a fundamental challenge in applied machine learning policy work. It does not have a universal answer — the right balance depends on the operational context, the governance requirements, and the size of the performance gap.

---

### 4. Results are validated offline, not in production

The confidence metrics reported by the framework — cross-validated AUC, SNIPS off-policy estimates, bootstrap confidence intervals — are all computed using historical experiment data. They are the best available estimates of how the policy would perform if deployed, but they are not a substitute for live validation.

**What offline validation can and cannot confirm:**

| What offline validation confirms | What only live deployment can confirm |
|---|---|
| The policy outperforms control on historical data | The policy outperforms control in current conditions |
| The model captures real signal (AUC > 0.5) | The model generalises to customers not in the original experiment |
| Treatment recommendations are statistically stable | Recommendations remain stable as the portfolio and behaviour evolve |
| The expected improvement is not coincidence | The improvement holds at scale across operational complexity |

Conditions change. Customer behaviour shifts with seasons, economic cycles, and product changes. A policy calibrated on data from one quarter may need updating by the next. Offline metrics establish that the approach is sound — live piloting and monitoring establish that it continues to work.

---

### 5. Future improvements

The framework is explicitly designed to be extended. The following roadmap describes the most impactful areas for the next versions, grouped by layer.

#### Modelling layer

- **Causal Forests and Uplift Trees** — algorithms that directly optimise for treatment effect heterogeneity at each split, producing segments that are defined by their differential response to treatment rather than by approximation of a predictive model's output
- **Doubly Robust Learners** — estimators that combine propensity weighting and outcome modelling, providing more reliable treatment effect estimates when the experiment has moderate imbalance between arms
- **T-Learner, X-Learner, R-Learner** — meta-learner frameworks that estimate individual treatment effects more flexibly than the current approach, with different strengths depending on the signal strength and control/treatment sample ratio
- **Contextual Bandits** — an online learning approach that continuously updates treatment recommendations in real time based on observed outcomes, eliminating the need for periodic batch re-runs

#### Feature strategy

- **Automated feature discovery** — systematic evaluation of a large candidate feature pool against treatment response outcomes, rather than relying on pre-selected variables
- **SHAP-based feature expansion** — using Shapley values to identify which features most explain treatment response heterogeneity, then engineering additional features in those directions
- **Interaction mining** — explicitly searching for variable combinations (e.g. balance × recurrence) that are more predictive of treatment response than either variable alone
- **Temporal and behavioural features** — incorporating payment timing patterns, contact history, and campaign response sequences that unfold over time

#### Decision layer

- **Soft policy probabilities** — instead of a hard rule assigning every customer to a single treatment, a probability-weighted recommendation that reflects residual uncertainty in the segment assignment
- **Two-stage policy systems** — a first stage that identifies customers where personalisation clearly adds value, and a second stage that applies the full tree only to that sub-population, defaulting to the global winner for the rest
- **Tree and score hybrid** — applying the decision tree rules for operational routing while using the underlying model scores for fine-grained prioritisation within each segment

#### Validation and monitoring

- **Champion vs challenger live testing** — running the learned policy against the current operational baseline in a controlled pilot before full deployment
- **Monthly policy retraining** — refreshing the model on more recent data to account for portfolio composition changes and behavioural drift
- **Drift monitoring** — automated alerts when the distribution of key features (balance, days past due, recurrence) shifts significantly from the training population, signalling that a policy refresh may be needed
- **Fairness and equity checks** — evaluating whether treatment recommendations vary systematically across customer sub-groups in ways that may raise fairness concerns

---

### Closing statement

Despite the limitations described above, this framework is materially stronger than the alternative of applying the same strategy to every customer regardless of their profile. It transforms experiment results into an actionable, transparent, and statistically grounded policy — one that can be explained to a business audience, governed by an operations team, and improved iteratively over time. The boundaries described in this section are not weaknesses unique to this project; they are the natural boundaries of any first-generation policy learning system. Each one has a known upgrade path. The framework provides the foundation — the next versions can be built directly on top of it.

---

*Document created for the Engagement Debt Resolutions team — April 2026*
