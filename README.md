# Telepass — What Actually Drives Insurance Quote Conversion?

**A conversion model on 23,069 car-insurance quotes, built to answer a strategy question: should Telepass expand its mobility ecosystem or become a direct insurer?**

MSc Business Analytics coursework (SMM768, Bayes Business School) — the analysis, modelling and write-up are mine; the raw dataset was provided for the assignment.

---

## TL;DR

- Quote **conversion is 28.9%** and the class is imbalanced (71.1% of quotes are declined).
- A **feedforward neural network** beat logistic regression on held-out data (**test ROC-AUC 0.733 vs 0.696**) — non-linearities matter, but only slightly.
- **More tuning did not help.** A deeper tuned network (batch norm, dropout, early stopping, searched learning rate) landed at 0.730 — statistically indistinguishable from the simple one. The signal in the data is capped.
- The features that carried signal were **ecosystem engagement** (total TelepassPay spend, subscription tenure, tier), not demographics or vehicle attributes — age, gender and car brand were flat across converters and non-converters.
- **Recommendation:** expand the TelepassPay ecosystem first; direct insurance is premature without risk-profile and claims data.

---

## The business problem

In September 2020 Telepass — Italy's tolling incumbent turned mobility platform — had to pick a direction:

| Option | Upside | Downside |
|---|---|---|
| **A. Expand TelepassPay** with more mobility services | engagement, retention, richer behavioural data | heavy investment, unclear prioritisation under COVID uncertainty |
| **B. Become a direct insurance provider** | higher margin per customer | capital + regulatory risk in a competitive market, with limited customer risk data |

The question I asked of the data: *is the existing quote data rich enough to price and target insurance directly?* Six hypotheses were framed up front (H1–H6 in the notebook), covering TelepassPay engagement, mobility patterns, premium guarantees, and a COVID-era distribution shift.

## Data

| Table | Rows | Columns | Contents |
|---|---|---|---|
| Insurance Quotes | 36,173 | 40 | quote-level: car, driver, county, broker, premium, coverage options, purchase outcome |
| Transactions | 49,707 | 6 | TelepassPay service usage, spend, dates |
| **Analysis-ready (merged)** | **23,069** | **45** | quotes joined to per-customer transaction aggregates |

- **Target:** `policy_purchased` — 6,674 bought (28.93%) vs 16,395 did not.
- **Not redistributable:** the workbook is course-provided, so it is **not** in this repo (see [`data/README.md`](data/README.md)). The notebook runs if you drop the file in `data/`.

## Method

1. **Cleaning (two tables).** Date parsing including the `12/31/9998` sentinel used for "no cancellation", category typing for broker/OS, column renaming, string normalisation on `car_brand` (76 raw labels → 21 canonical brands) and `car_model`, county codes remapped after administrative mergers (FO/OT/CI → FC/SS/SU), non-negativity checks, duplicate check (none), and deliberate **non-removal of outliers** (they were a material share of real high-value quotes).
2. **Missing-value strategy, per column type.** Effectively-empty columns dropped (`pay_cancellation_date` 99.9% missing); the 13 add-on coverage columns imputed as `0` (missing = not offered); `gender` and `operating_system` given an explicit `-1` level; `county` and `car_brand` an explicit `UNK` level; tenure fields given a `-1` "never subscribed" sentinel rather than a median; `age` / `car_age` group-median imputed (by driving-type band and brand) with a global fallback.
3. **Feature engineering.** Tenure days (base/premium/pay), days-to-expiry, `car_age`, `age`, discount/extra-cost ratios, `num_options` / `num_purchased_options`, `num_services`, per-customer spend aggregates from Transactions, and coverage-inclusion flags.
4. **EDA.** Target balance, monthly conversion trend, customer profiles, quote pricing and extra-cost structure, coverage acceptance rates, ecosystem engagement — 8 of those plots are in [`figures/`](figures).
5. **Modelling.** Stratified train/validation/test split, target encoding for county, log-transformed spend features, one-hot encoding, scaling — **73 model inputs**. Two model families:
   - Logistic regression, with a grid over `C` and `class_weight` (best: `C=3`, `balanced`).
   - Feedforward nets in Keras: a simple 73→64→32 baseline, a searched variant (architecture, batch norm, dropout, learning rate, early stopping on `val_auc`), and a deeper final variant tuned by hand.
6. **Evaluation.** ROC-AUC on validation *and* test, classification report at 0.5 threshold, training curves, ROC comparison.

## Results

| Model | Test ROC-AUC | Test accuracy |
|---|---|---|
| Logistic regression | 0.696 | 0.627 |
| **Initial neural net (64→32)** | **0.733** | 0.613 |
| Tuned neural net (KerasTuner) | 0.730 | 0.629 |
| Final net (manual tuning) | 0.730 | 0.611 |

Train AUC of the final net was 0.792 against 0.713 validation — the tuning improved *stability*, not *performance*.

![ROC comparison](figures/07_roc_comparison.png)

**Why the ceiling matters more than the score.** Held-out AUC plateaued around 0.73 regardless of architecture or regularisation. In plain terms: the available columns describe *who the customer is and what they were quoted*, not *what risk they represent*. That is enough to rank who is likely to convert, not enough to price insurance.

**What moved conversion**

| Signal | Evidence |
|---|---|
| TelepassPay spend | converters' total spend ~2× non-converters; monthly spend ~8.8 vs ~4.0 |
| Subscription tier / tenure | Premium and TelepassPay subscribers convert at higher rates; longer tenure → higher conversion |
| Price point | conversions cluster near ~€400 quotes; acceptance falls away around €470 (above the 2019 Italian average premium of €406) |
| Extra costs | non-converters show a much wider spread of "extra cost" over the headline price — complexity deters |
| Coverage options | *excluding* legal protection / driver injury lifts acceptance to ~44% / ~42%; heavy add-ons depress it |
| Demographics, car brand, county | flat — mass-market segments, not discriminative |

![Engagement vs conversion](figures/03_engagement_spend.png)

![Effect of coverage options](figures/04_option_acceptance.png)

**Data-quality finding:** monthly conversion climbed from 25.4% (Jan 2020) to 32.4% (Jun 2020), moving with Italy's lockdown calendar — a COVID-era distribution shift rather than a durable trend, which limits any model trained on 2020 to predict beyond it.

![Monthly conversion rate](figures/02_monthly_conversion.png)

## Recommendation

1. **Expand TelepassPay** (core priority) — it is both a revenue line and the data-acquisition engine.
2. **Strengthen the brokerage model** while remaining a broker: use the conversion model to prioritise outbound offers and simplify quote composition (fewer forced add-ons, cleaner headline pricing).
3. **Invest in data depth** — claims history, risk profile, telematics, cross-partner data.
4. **Revisit direct insurance only after 1–3**, and only with the regulatory picture (GDPR, IDD) resolved.

## Limitations

- **Data sufficiency, not modelling, is the binding constraint** — capped AUC despite extensive tuning.
- **No claims or risk data**, so pricing as a direct insurer is unsupported.
- **2020 only**, pandemic-distorted mobility, and a small sample for premium brands.
- **Class imbalance** handled with `class_weight`, but the operating threshold was left at 0.5; for a retention campaign a recall-oriented threshold would be chosen by cost-benefit.
- **Association, not causation** — engagement and conversion are plausibly jointly driven by customer intent.

## What I would do next

- Replace the random split with a **time-based split** to test generalisation across the COVID regime change.
- **Probability calibration** (isotonic / Platt) so predicted probabilities can feed expected-value targeting.
- **Threshold selection by business cost** (missed conversion vs wasted discount) instead of 0.5, plus lift/gain curves.


## Repository structure

```
telepass-insurance-conversion/
├── notebooks/
│   └── telepass_insurance_conversion.ipynb   # full analysis, outputs included
├── figures/                                  # key charts exported for this README
├── data/
│   └── README.md                             # data sources, schema, access notes
├── requirements.txt
└── README.md
```

## Running it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# place telepass_data.xlsx in data/ (sheets: "Insurance Quotes", "Transactions")
jupyter lab notebooks/telepass_insurance_conversion.ipynb
```

The EDA and logistic-regression sections run on pandas/scikit-learn alone; the neural-network sections need TensorFlow. Runtime is a few minutes on CPU.

## Credits

Group coursework (4-person team) for SMM768 *Digital Technologies & Business Transformation*, MSc Business Analytics, Bayes Business School (City, University of London). The dataset was provided by the module and is not redistributed here.

*Maintainer's note: add one line here stating your own contribution before publishing — e.g. "My contribution: data preparation, feature engineering, and the neural-network track."*
