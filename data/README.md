# Data

The raw workbook used in this project — `telepass_data.xlsx` — was supplied by the module (SMM768, Bayes Business School) for assessment purposes and is **not redistributed in this repository**. Uploads of course-provided case data are usually not permitted, so the file is excluded here (see `.gitignore`).

## What the notebook expects

Place the workbook at:

```
data/telepass_data.xlsx
```

with two sheets:

### 1. `Insurance Quotes` — 36,173 rows × 40 columns

One row per quotation. Main fields (after cleaning, in the notebook's naming):

| Group | Columns |
|---|---|
| Keys | `client_id`, `quotation_id`, `broker_id` |
| Customer | `birth_date`, `gender`, `driving_type` (age band), `county` |
| Vehicle | `car_brand`, `car_model`, `registration_date`, `car_immatriculation_date` |
| Telepass subscriptions | `base_type`, `base_subscription_date`, `pay_subscription_date`, `premium_subscription_date`, `pay_cancellation_date`, `premium_cancellation_date` |
| Quote | `quotation_date`, `insurance_expiration_date`, `operating_system` |
| Price | `price_full`, `price_sale`, `discount_percent` |
| Coverage options (price or flag) | `roadside_assistance`, `driver_injury`, `basic_coverage`, `legal_protection`, `waive_right_compensation`, `uninsured_vehicles`, `protected_bonus`, `windows`, `natural_events`, `theft_fire`, `kasko`, `license_revoked`, `collision`, `vandalism`, `key_loss` |
| Outcome | `issued` → renamed **`policy_purchased`** (0/1), `purchase_details`, `guarantees_purchased`, `guarantees_available` |

### 2. `Transactions` — 49,707 rows × 6 columns

One row per TelepassPay transaction: customer reference, service type, amount, and transaction date. These are aggregated per customer in the notebook (total spend, monthly spend, active months, number of distinct services) and joined to quotes on `client_id`.

### Merged analysis set

**23,069 rows × 45 columns** (40 numeric, 5 categorical) after the join and cleaning — target rate 28.93% purchased.

## If you want to reproduce the analysis

Any structurally similar quote-conversion dataset will run the same pipeline: one quote-level table with a binary purchase outcome and a coverage/options block, plus an optional transaction table for engagement features. The pipeline is not tied to Telepass-specific values.

## Licence / ethics

The dataset describes insurance quotes for real Italian customers. Even in aggregate, treat it as personal data: no re-identification attempts, no redistribution, no public predictions about identifiable individuals.
