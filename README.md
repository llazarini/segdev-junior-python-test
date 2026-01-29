# Segdev Jr. Dev Python Test

## Insurance Business Rules (Commission Calculation)

## Expected Deliverables

1. A Python script `main.py` that reads a CSV file with insurance policies and generates:

   - `result.csv` containing the original columns plus:
     - `commission`
     - `rule_reason`
     - `alerts`
   - A console summary showing:
     - total commission paid
     - number of processed records
     - number of invalid records
     - top 3 brokers by commission

2. A short `README.md` explaining:

   - how to run the script
   - assumptions made for ambiguous cases
   - key decisions (rule order, rounding, edge cases)

3. Please use _github_ to create a new repository and deliver the code.

> The candidate may use `pandas` or just the standard library (`csv`, `datetime`). No frameworks required.

---

## Business Context (Insurance)

Each row in the CSV represents a **policy issued by a broker**. Commission depends on:

- product type
- sales channel
- payment delay
- cancellation timing
- endorsements (policy changes)
- campaigns
- discounts

---

## Input CSV Structure

File name: `policies.csv`

Columns:

- `policy_id` (string)
- `broker_id` (string)
- `channel` (DIRECT | BROKER | AFFILIATE)
- `product` (AUTO | HOME | LIFE)
- `premium` (float) — gross policy premium
- `start_date` (YYYY-MM-DD) — policy start date
- `issue_date` (YYYY-MM-DD) — policy issue date
- `payment_date` (YYYY-MM-DD)
- `cancel_date` (YYYY-MM-DD or empty)
- `endorsement_type` (NONE | CORRECTION | UPGRADE)
- `discount_code` (string or empty)
- `campaign` (string or empty)

---

## Business Rules

### Rule 0 — Data Validation

A record is considered **invalid** if:

- `premium <= 0`
- any date has an invalid format
- `payment_date < issue_date`
- `start_date < issue_date`

If invalid:

- `commission = 0`
- `rule_reason = "INVALID"`
- `alerts` must list the detected problems  
  (example: `premium<=0; payment_before_issue`)

---

### Rule 1 — Base Commission Rate (applied to `premium`)

- AUTO: 8%
- HOME: 10%
- LIFE: 12%

---

### Rule 2 — Channel Multiplier

- DIRECT: x0.6  
  (direct sales usually pay lower commissions)
- BROKER: x1.0
- AFFILIATE: x0.8

---

### Rule 3 — Payment Delay (SLA)

If `payment_date` is **more than 15 days** after `issue_date`:

- apply a **25% penalty** on commission (multiply by `0.75`)

---

### Rule 4 — Cancellation

If `cancel_date` is present:

1. Cancellation **within 7 days** after `start_date`:

- commission = `0` (cooling-off / right-of-withdrawal period)

2. Cancellation **after 7 days**:

- commission becomes **negative**, equal to **40% of the original commission**
  - Example: original commission 100 → final commission `-40`

> Note: cancellation is evaluated **after** the base commission is calculated, since the original commission amount is required for the reversal.

---

### Rule 5 — Discount Code

If `discount_code` is not empty:

- If `premium < 200`: commission = `0`
- Otherwise: reduce commission by **10%** (multiply by `0.9`)

---

### Rule 6 — Endorsement (Policy Change)

`endorsement_type` rules:

- `CORRECTION`: reduce commission by **5%** (multiply by `0.95`)  
  Rationale: corrections usually indicate rework without additional revenue.

- `UPGRADE`: add a **fixed bonus of +20**  
  (only if the commission has not been zeroed by cancellation during the cooling-off period)

- `NONE`: no effect

---

### Rule 7 — Life Campaign Incentive

If `campaign == "LIFE_Q1_PUSH"` **and** `product == "LIFE"`:

- add **+30** to the final commission
- only if the commission was not zeroed due to invalid data or early cancellation

---

### Rounding

- Final `commission` must be rounded to **2 decimal places**.

---

## Recommended Rule Application Order

The candidate does not have to follow this strictly, but must justify any differences:

1. Validation (Rule 0)
2. Base commission (Rules 1 and 2)
3. Payment delay penalty (Rule 3)
4. Discount (Rule 5)
5. Endorsement (Rule 6)
6. Campaign bonus (Rule 7)
7. Cancellation / reversal (Rule 4)
8. Final rounding
