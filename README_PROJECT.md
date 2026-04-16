# Project Guide: Collections Strategy Recommendation Engine

> **Who this document is for:** Business leaders, product managers, collections analysts, and anyone who wants to understand what this system does, why it exists, and how it works — no programming knowledge required.

---

## What problem does this project solve?

When a customer has a past-due debt, the collections team can reach out in different ways: phone calls, messages, discounts, partial write-offs, etc. We call each of these approaches a **treatment** or **strategy**.

The classic problem is that **the same treatment does not work equally well for every customer.** A customer with a small balance and a good track record may respond well to a simple reminder, while another with a large balance and several months of delinquency may need a write-off offer to re-engage.

Until now, the decision of which strategy to apply to whom was made broadly — the same treatment for everyone, or manual segmentations based on simple criteria. **This project automates that decision using data.**

---

## What does the system do in plain terms?

Imagine you have just finished a collections experiment where you tested 3 or 4 different strategies with randomly assigned groups of customers (like an A/B test). The system:

1. **Analyses the experiment results** — how many customers "cured" (paid) in each group?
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
| **Feature / Characteristic** | A customer variable used by the model (e.g. days past due, debt balance) |
| **Widget** | A configurable system parameter, visible as a dropdown menu or text field in the notebook |
| **Notebook** | The interactive program where all the system code lives |
| **Databricks** | The cloud platform where the notebook runs |

---

*Document created for the Collections team — April 2026*
*For technical questions: see `README_PIPELINE.md`. To interpret results: see `README_OUTPUTS.md`.*
