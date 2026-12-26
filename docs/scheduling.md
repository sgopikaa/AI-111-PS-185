# Weekly water turns and outage recovery

AI-111 · PS-185 · Week 1 design · V M Vignesh

I own the weekly timetable, bharai, minimum turns, tail shortages, swaps,
outage credits and tests across weeks. This note expands the [team design](design.md).
The [decision log](decisions.md) governs provisional choices. All examples are synthetic.

## What counts as a valid week?

One outlet has 7 × 24 × 60 = **10,080 nominal minutes**. Every eligible farmer
gets one continuous turn of at least 30 whole minutes. Each row stores outlet,
week, holder, start, exclusive end and duration. The next row starts exactly
where the previous one ends. The last end is 168 hours after the first start.
An outage reduces usable time while the printed timetable retains its full length.

For the planned Python 3.10+ implementation, use Fraction for minute shares,
datetime for boundaries, Decimal for measured quantities and unittest for checks.
The following is design pseudocode only.

## Weekly procedure and order of adjustments

```text
PLAN(outlet, week, input version)
    Read validated events, eligibility, past flow readings and unused credits
    Form the eligible set and sort by chak order, distance, farmer ID
    If empty, report no eligible farmers and stop
    If count × 30 exceeds 10080, report infeasible and stop
    Save exact area bases for each farmer
    Add filling time and deduct the shared cost
    Restore the minimum by repeated proportional deductions
    Record any distributary transfer due and flag unresolved placement
    Apply approved, funded credits once to the next permitted turns
    Round down and assign the residual to the last scheduled farmer
    Build consecutive dated slots from the rotating start
    Validate swaps in event order and exchange approved slot holders
    Check holders, minimum, elapsed times, adjacency and total
    Merge relevant outage intervals and compute losses by final holder
    Derive future credits and mark long outages for next-week rebuild
    If checks fail, reject without changing state
    If policy blocks publication, return a flagged preview without consuming rights
    Otherwise save rows, omissions and credit changes together by schedule key
```

Eligibility fixes the area denominator. Saving the base first prevents later
adjustments from changing the outage cap. Bharai comes before the minimum
because a shared deduction could push a small turn below 30. Equity and
credits use the protected schedule to see what donors can spare. Rounding
once avoids accumulating errors. Sorting before rounding identifies the
residual recipient. Build the slots before exchanging them so the clock
boundaries stay fixed. Assess loss last so the farmer who held the affected
slot receives the credit.

## BR-01 and BR-02 · Area and bharai

Let A be total eligible command area in hectares and a be one farmer's area.
The proposed eligible-area rule gives share s = a / A and base B = 10080 × s.
At 30 metres per minute, filling a watercourse of d metres takes F = d / 30
minutes. Keep fractions. Across the outlet let T be the sum of all F values.

**Adjusted minutes = B + F − s × T.** Each farmer gets their own filling time
and pays an area share of everyone's filling time. Since the shares sum to
one, the total deduction is exactly T.

For equal areas and distances 0 and 600 m, both bases are 5040. Filling
takes 0 and 20 minutes. Each contributes 10, giving **5030 + 5050 = 10,080**.

## BR-03 · Guarantee and rounding

Raise every short turn to 30 and sum the increases as deficit D. In each
round, take a snapshot of donors above 30. For donor j, deduct the smaller of
its minutes above 30 and D × its area / total current donor area. Calculate
all deductions from the same D, then subtract their sum from D. Repeat with
remaining donors until D is zero. A donor at 30 leaves the pool. Stop and
report any unfunded deficit if the pool is empty.

After funded adjustments, require an exact sum of 10,080 before rounding.
Take each whole-minute floor. Under the proposed rule give 10080 minus the
sum of floors to the last farmer in sequence. This remainder must be smaller
than the farmer count. Never use rounding to hide a transfer imbalance.

### Worked week with a small holding

The total area is 20 ha and total bharai is 30 minutes. Rows follow chak order.

| Farmer | ha | m | Base | Filling | Shared cost | Adjusted | After minimum (approx.) | Printed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.05 | 0 | 25.2 | 0 | 0.075 | 25.125 | 30 | 30 |
| B | 4.95 | 300 | 2494.8 | 10 | 7.425 | 2497.375 | 2496.165 | 2496 |
| C | 15 | 600 | 7560 | 20 | 22.5 | 7557.5 | 7553.835 | 7554 |

A needs 4.875 minutes. B contributes 4.875 × 4.95 / 19.95 and C contributes
4.875 × 15 / 19.95. The floors sum to 10,079. C receives the final minute.
**30 + 2496 + 7554 = 10,080.**

## BR-04 · Sequence and rotation

Use ascending chak order from head to tail, breaking ties by shorter distance
then farmer ID. For the worked week starting Monday 06:00, A ends Monday
06:30, B ends Wednesday 00:06 and C ends the next Monday 06:00.

For zero-based week w, preview start = initial start + 7w days + (12w mod 24)
hours. From 24 Jan 2027 18:00 the next starts are 1 Feb 06:00 and 7 Feb
18:00. This leaves a 12-hour gap then a 12-hour overlap across windows.
Treat weeks as independent previews pending confirmation of fixed-window
rotation versus moving the whole window.

## BR-05 · Tail equity

The ledger multiplies tail volume entitlement by 1.10 once. Separately, for
each tail compare its average flow in each of the two immediately preceding
weeks against 70% of its own design flow. Both must be strictly below.
For design 100 L/s, 69 then 69 qualifies, 69 then 70 does not. A missing
week breaks the evidence. Never combine readings from different tails.

Group qualifying tails by distributary and target week. Record one transfer
per group, with 10% × 10080 = 1008 minutes due from each head on that
distributary. Multiple triggers must not multiply a head's cut. Middle
outlets and other distributaries are unaffected.

With one head and one tail, direct subtraction and addition yield 9072
and 11088. Their sum is correct for two outlets, but both fail individually.
Keep the transfer pending and block final publication for affected schedules.
Confirm reserved slots or parallel delivery, weighting across tails and
protection of head turns already at 30. Do not silently rescale the rows.

## BR-11 · Swap before measuring loss

Require two distinct eligible holders with turns on the same outlet in the
requested week, both consents and no earlier accepted swap that week for
either participant. Reject barred or suspended farmers. On failure change
nothing. On success exchange both holders atomically, mark both as used and
retain the original slots for audit. Whole-slot exchange for unequal turns
is provisional. Entitlements and saved bases stay with each farmer.
Revalidate future swaps after eligibility changes.

## BR-08 · Outages and carry-over

Use half-open intervals [start, end). Select outages covering this outlet
and merge overlapping intervals so each minute counts once. For each final
holder sum the following intersections in minutes over the merged intervals.

```text
loss per intersection = max(0, min(turn end, outage end) − max(turn start, outage start))
allowed credit        = min(total loss, original farmer base / 2)  if permitted
discarded minutes     = total loss − allowed credit                for settled cases
```

For turns meeting at 10:00, outages 09:40–10:10 and 10:00–10:30 merge to
09:40–10:30. The two losses are 20 and 30. After a swap the new first
holder loses 20. A farmer starting at 10:30 loses zero.

### Worked recovery across two weeks

With 1 and 83 ha, zero distance and no other adjustments, the bases are
120 and 9960. A sanctioned first farmer loses 61 minutes. The nominal
week remains **120 + 9960 = 10,080**, with 10,019 usable minutes. The cap
is 60, so 60 carry forward and 1 is discarded. With unchanged eligibility
and the proposed donor funding, the next week is **180 + 9900 = 10,080**.

Track farmer, source turn, loss, allowed credit and redemption turn. Redeem
once at the next permitted turn. Provisionally fund from other turns using
the area-weighted donor procedure above, protecting 30. Withhold disputed
credits for review if capacity is insufficient, the holding mixes sanctioned
and unsanctioned crops, or a skipped week makes redemption uncertain. A
wholly unsanctioned holding receives zero carry under BR-07.

Check the full outage duration before clipping it to individual turns.
Exactly 72 hours follows normal recovery. Above 4320 minutes rebuild the
following week from current records, eligibility and valid credits.

## Registration, billing and replay

- **Joseph John** supplies validated outlet and distributary IDs, position,
  design L/s, farmer IDs, hectares, chak order, distances, sanctions,
  declarations and dated commands. Reject invalid references or intervals
  with a line number and reason before changing state.
- **S Gopika Anand** supplies arrears bars, pending skips and sanction
  information for carry decisions. Two unpaid seasons bar a farmer. A bar
  takes precedence over a pending skip from a second overdraw. Report an
  otherwise eligible omission once on commitment. A preview, failed swap
  or reprint consumes nothing. Only measured DELIVERY events in cubic metres
  update use and charges. Neither scheduled minutes nor FLOW establishes use.
- **Scheduler** returns dated rows, eligibility omissions, swap history,
  transfer status and credit records. Keep raw events separate. Key results
  by outlet and week with an input version. On correction invalidate dependent
  future weeks and replace derived records on replay.

### Decisions still open

Alongside the provisional rules above, confirm eligible-area redistribution,
fractional bharai, residual placement and partial arrears clearance. Billing
still needs the BR-09 rate conversion for single, mixed, zero-entitlement
and unsanctioned cases, the breach event definition and later suspensions.
Use the ledger's eligibility result without guessing those policies.
Confirm Python 3.10+ with the team and check command syntax against official
samples. In Week 2 compare every row of the ten visible weeks and log any
mismatch with input IDs, expected result, actual result and affected rule.

## Planned scheduling checks

These extend the [acceptance plan](test-plan.md). Use fresh state unless a
case spans events. Check every feasible week for unique eligible holders,
adjacency, elapsed durations, the 30-minute minimum and exactly 10,080 minutes.

| ID | Input or action | Expected observation |
| --- | --- | --- |
| S01 | 1 and 3 ha, zero distances | 2520 and 7560 |
| S02 | Equal areas, 0 and 600 m | 5030 and 5050 |
| S03 | Three holdings above | 30, 2496, 7554 including the residual |
| S04 | Minimum step alone, equal weights, 20, 31, 10029 | Second donor freezes at 30, final 30, 30, 10020 |
| S05 | 336 equal farms at zero distance, then try 337 | All 30 in first run, second rejected |
| S06 | No eligible farmers | Explicit empty result, no division |
| S07 | Reverse registration order, tied chak and distance | Farmer ID breaks tie |
| S08 | Start 24 Jan 2027 18:00 | Second preview begins 1 Feb 06:00 |
| S09 | Two tails each record 69 twice against 100 | One pending 1008 per head next week |
| S10 | 69 then 70, or 69 then missing then 69 against 100 | Neither triggers |
| S11 | Overlapping outages around 10:00 above | Losses 20 and 30, total 50 |
| S12 | Base 120, sanctioned, loss 60 then separately 61 | Both allow 60, discard 0 and 1 respectively |
| S13 | Outage 4320 versus 4321 minutes | Only second forces rebuild |
| S14 | Wholly unsanctioned farmer loses 40 | No credit |
| S15 | A and B consent, then B requests C in same week | First succeeds, second leaves slots unchanged |
| S16 | Same farmer, different outlets, missing consent, bar or skip in separate runs | Reject each, preserve state |
| S17 | Swap equal turns then outage in first slot | New first holder receives loss |
| S18 | Reprint redeemed recovery week twice | Same 180 and 9900, one redemption, unchanged billing |
| S19 | Bar and skip coexist, then clear arrears fully | Skip stays pending during bar and applies once on next otherwise eligible commitment |
