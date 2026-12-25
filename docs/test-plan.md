# Week 1 acceptance test plan

These are planned tests with synthetic inputs. Cases marked provisional depend on [open decisions](decisions.md). Each case starts with fresh state unless the row describes a sequence.

| ID | Rule | Setup and action | Expected result |
| --- | --- | --- | --- |
| T01 | BR-01 | 1 and 3 ha, zero distance | 2520 and 7560 minutes |
| T02 | BR-02 | Equal areas, distances 0 and 600 m | 20 minutes added and 10 deducted each, yielding 5030 and 5050 |
| T03 | BR-03 | 0.05, 4.95 and 15 ha at 0, 300 and 600 m | 30, 2496 and 7554 minutes under proposed rounding |
| T04 | BR-04 | First start 24 Jan 2027 18:00, register tail before head | Week two starts 1 Feb 2027 06:00, head first |
| T05 | BR-05 | Tail design 100 L/s, readings 69 then 69 | Next week each head on this distributary owes 1008 minutes, other distributaries unaffected. Final placement pending |
| T06 | BR-05 | Readings 69 then 70, or 69 then missing then 69 | No trigger in either sequence |
| T07 | BR-06 | One ha each on separate middle farms | Paddy 12000, sugarcane 10000 per season, ragi 4500 and groundnut 5000 cubic metres |
| T08 | BR-07 | One ha unsanctioned paddy loses 40 minutes | Rs 750 area charge, zero credit |
| T09 | BR-08 | Adjacent turns meet at 10:00. Outage 09:40 to 10:30 | Losses of 20 and 30 minutes respectively |
| T10 | BR-08 | Sanctioned 120-minute base, losses of 60 and 61 in separate runs | Both credit 60, second discards 1 |
| T11 | BR-08 | Compare 72 hours with 72 hours and 1 minute | Only the longer outage forces next-week rebuild |
| T12 | BR-09 | Tail paddy 1 ha, cumulative use 14520 cubic metres | Entitlement 13200, no penalty or suspension at equality |
| T13 | BR-09 | Continue T12 with 60 then 20 more cubic metres | Provisional penalties of 120 and 60 times the unit rate respectively. Skip next turn once |
| T14 | BR-10 | One sanctioned ha each of paddy, cane, ragi and groundnut | Area charges Rs 250, 500, 80 and 100 respectively |
| T15 | BR-10 | One unpaid season, then two, then full payment | Eligible, barred, eligible if no skip remains |
| T16 | BR-11 | Same outlet, both consent, then repeat with one participant | First swap succeeds with entitlements intact. Repeat fails |
| T17 | BR-11 | Suspended farmer requests swap with both consents | Reject without consuming suspension or changing either turn |
| T18 | BR-11 | Try different outlets, a barred farmer or one missing consent separately | Reject each request without changing the week |
| T19 | BR-03 | 337 eligible farmers | Report impossible minimum. Do not emit a partial schedule |
| T20 | Validation | Duplicate delivery ID, unknown farmer or negative area | Identify the offending line and preserve prior state |

For every feasible schedule verify exact adjacency, elapsed minutes per row, a minimum of 30, and 10,080 total minutes. Reprint twice and compare rows and account balances. Compare official files separately when available.
