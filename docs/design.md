# Canal irrigation and warabandi

PS-185 / Week 1 design / AI-111 / 6BTCSDS / 25 December 2026

The engine answers two questions. When may a farmer draw water next? How much water has that farmer used and what do they owe this season? A turn grants time. Only a measured delivery adds water to the seasonal ledger.

## Scope and language

Python 3.10+ is the Week 1 design choice. Use datetime for calendar arithmetic, Fraction for proportional minutes, Decimal for quantities and money, and unittest for repeatable checks. One command file drives a run. No UI or network service is needed.

## Proposed module owners

### Joseph John / registry and commands

Parse records, validate identifiers and units, register outlets and farmers, and maintain sanctions and declarations. Pass validated events to the scheduler and ledger. Own rejection tests and file-level integration.

### V M Vignesh / scheduling and operations

Allocate minutes and produce dated rows. Maintain tail triggers, approved swaps, outage intersections and carry credits. Own schedule invariants and cross-week tests.

### S Gopika Anand / ledger and eligibility

Calculate seasonal entitlement, measured use, charges and penalties. Maintain unpaid seasons and one-turn suspensions. Supply eligibility to the scheduler and print statements. Own boundary and payment tests.

## First end-to-end run

Register an outlet and two farmers, declare crops, generate a week, record actual use and print a statement. Generate the following week from the updated eligibility records. The same input must produce identical output on replay.

# Domain records and commands

## Relationships and identity

### Distributary -> outlets -> farmers

A distributary ID groups outlets for equity. Each outlet stores a unique ID, distributary ID, positive design discharge in L/s and position (head, middle or tail). Each farmer has a unique ID, one outlet, positive command area in ha, chak order and nonnegative watercourse distance in m.

### Season -> declarations and accounts

A sanction identifies an outlet and permitted crop. A declaration links farmer, season, crop and positive hectares. Total declared hectares cannot exceed the holding. An account keyed by farmer and season stores entitlement, use, overdraw count, charges, payments and outstanding balance.

### Operating week -> turns and events

A turn records outlet, week, farmer, start, exclusive end and allocated minutes. An outage has a scope and start/end. A swap records week, two farmers and both consents. A credit records farmer, source turn, lost minutes, allowed minutes and redemption turn.

### Measurements and audit trail

Weekly outlet readings store average L/s for equity. Farmer deliveries store event ID, farmer, season, timestamp and cubic metres for billing. Retain raw events separately from computed rows so a reprint cannot consume a suspension or post a charge twice.

## Proposed command contract

Read one record per line in file order. Registration uses OUTLET, FARMER, SANCTION and DECLARE. Operations use FLOW, DELIVERY, OUTAGE, SWAP and PAY. SCHEDULE takes outlet and week. STATEMENT takes farmer and season. Exact file syntax awaits the official samples.

Reject duplicate IDs, unknown references, invalid dates, negative measurements and reversed intervals with a line number and reason. Leave state unchanged on failure. A known but unsanctioned crop is accepted and flagged for billing.

# How a week is allocated

## BR-01 / Area share

For eligible farmer i with area A_i and total eligible area A, keep base B_i = 10,080 x A_i / A. Retain the exact base for the outage cap. Check feasibility before allocation. More than 336 eligible farmers cannot all receive 30 minutes. Report an empty eligible set explicitly.

## BR-02 / Filling time (bharai)

Compute F_i = distance_i / 30 minutes, keeping partial minutes until rounding. Set adjusted time to B_i + F_i - (A_i / A) x sum(F). The added and deducted totals cancel. Applying this before the floor prevents a later filling deduction from breaking the minimum.

## BR-03 / Minimum and residual

Raise each short turn to 30. Deduct the deficit from donors in proportion to area. Freeze any donor that reaches 30 and redistribute the remaining deduction over the others. Round down to whole minutes and give the remaining minutes to the last farmer in sequence. Recheck the floor and total.

## BR-04 / Sequence and clock

Sort head to tail by chak order, then distance and farmer ID for ties. For zero-based week w, use the first start plus 7w days plus a rotating clock offset of (12w mod 24) hours pending confirmation. Add each duration to the previous end using calendar arithmetic. Adjacent rows share a boundary.

## Worked allocation / three holdings

In head-to-tail order take 0.05, 4.95 and 15 ha, with distances 0, 300 and 600 m. Base minutes are 25.2, 2494.8 and 7560. The 30 filling minutes produce 25.125, 2497.375 and 7557.5. The first farmer needs 4.875 minutes from the other two.

After proportional deductions the donors have about 2496.165 and 7553.835 minutes. The printed turns are 30, 2496 and 7554. Starting Monday at 06:00, the boundaries are Monday 06:30, Wednesday 00:06 and the next Monday 06:00.

# Equity and disruptions

## BR-05 / Tail equity

Multiply tail volume entitlement by 1.10. Separately compare each tail outlet's weekly measured flow with its own design. Two consecutive readings strictly below 70% trigger a 10% cut to all head outlets on that distributary next week. Transfer the freed time to tails once per distributary. Missing weeks cannot prove a streak.

Apply equity after filling and minimum allocation so the ordinary schedule is auditable. Protect the 30-minute floor and reconcile before publication. A 10% cut frees 1008 minutes per head. A direct transfer between one head and one tail produces 9072 and 11088 minutes, conflicting with the required 10,080 per outlet.

Keep a separate transfer record pending clarification. Never normalize the cut away or publish an unbalanced schedule as final. Confirm how to share credits across multiple tails and handle head turns already at the minimum.

## BR-08 / Outage recovery

After approved swaps, intersect each actual turn with the union of relevant outages. Lost minutes equal the positive part of min(ends) minus max(starts). Overlapping outages count once. Carry min(lost, half the original base) to that farmer's next turn if permitted. Discard the rest.

For an outage longer than 72 hours, rebuild the following week from current records, including eligibility and valid credits. Exactly 72 hours keeps the normal recovery path. Proposed funding for credits is a proportional deduction from other turns above 30. Report insufficient capacity for review.

## BR-11 / Consensual swaps

Require distinct eligible farmers on one outlet, both consents and no prior swap for either farmer that week. Reject barred or suspended participants before modifying turns. Exchange whole slots atomically. Keep volume entitlement attached to each farmer. Recheck eligibility if an event invalidates a future swap.

# Seasonal water and charges

## BR-06 / Duty and entitlement

One millimetre over one hectare is 10 cubic metres. For each declaration multiply seasonal duty in mm by hectares and by 10. Sum the results, then apply the tail factor once. Sugarcane's 2000 mm annual duty is divided between two seasons.

### Seasonal reference values

Paddy / 1200 mm / 12,000 cubic metres per ha / Rs 250 per ha

Sugarcane / 1000 mm / 10,000 cubic metres per ha / Rs 500 per ha

Ragi / 450 mm / 4500 cubic metres per ha / Rs 80 per ha

Groundnut / 500 mm / 5000 cubic metres per ha / Rs 100 per ha

## BR-07 / Unsanctioned crops

Charge three times the crop's area rate and deny outage carry-over. Keep the breach visible in the statement. For mixed holdings, calculate charges per crop and flag the credit decision for confirmation.

## BR-09 / Overdraw

Compare cumulative use with 1.10 x entitlement. Equality has no penalty. For each new delivery compute the increase in volume above the threshold. Charge only that increment at twice the water rate on the first breach and three times on the second. The second breach suspends the next turn. See the decision log for the proposed event and rate definitions.

## BR-10 / Charges and arrears

Sum seasonal hectares times the applicable rates. Track distinct unpaid seasons. Two or more cause a bar until payment clears the qualifying arrears. Keep payments separate from measured use. Round monetary totals to paise at statement time.

### Example / one hectare of sanctioned tail paddy

Entitlement is 13,200 cubic metres. A reading of 14,520 is exactly 110%. A further 60 cubic metres attracts the first penalty on 60 only. The area charge remains Rs 250. The statement separates that charge from any overdraw penalty.

# Eligibility and publication

## Farmer state diagram

```text
Eligible  -- second overdraw --> Suspended
Suspended -- skip next turn --> Eligible
Eligible or Suspended -- two unpaid seasons --> Barred
Barred -- arrears cleared, skip pending --> Suspended
Barred -- arrears cleared, no skip due --> Eligible
```

Store the arrears bar and pending skip independently. The bar takes precedence. A skipped opportunity is consumed only when an otherwise eligible turn is omitted from a committed schedule. A rejected swap or reprint consumes nothing. A new season resets its overdraw counter while unpaid balances persist.

## Publication sequence

### 1 / Snapshot

Validate events, compute eligibility and determine whether the previous two weekly readings trigger a transfer. Record the input version and schedule key.

### 2 / Allocate and reconcile

Compute shares, filling deductions and minimum turns. Apply equity and prior credits, then reconcile residual minutes and verify the minimum again. Place dated turns, apply valid swaps and calculate outage losses against the final holders.

### 3 / Print and audit

Print outlet and week followed by farmer ID, start, end and minutes. Require 10,080 minutes, no overlaps or gaps within the schedule, and no ineligible holder. Keep outage loss separate from nominal minutes. Flag unresolved transfers before final publication.

Print farmer and season, entitlement, measured use, excess, charge, penalty, payments, balance and eligibility with reasons. A revised input invalidates dependent future schedules. Rebuild from source events and replace derived entries by key.

## Verification

The companion test plan maps every rule to an observable result. Compare row order, timestamp boundaries, minute totals and statements against the released examples before accepting the file format and provisional policies.
