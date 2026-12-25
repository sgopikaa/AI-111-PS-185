# Decision log | 25 December 2026

The revised assignment places all three members on AI-111 for PS-185. Ownership is proposed in the [design](design.md). Record the date and source of each answer here before changing a policy.

## Week 1 choices

- **D01 / Python 3.10+**. The standard library covers calendar arithmetic, exact ratios and testing. Confirm the team has no earlier language commitment before implementation.
- **D02 / Units**. Keep L/s for flow, cubic metres for delivered volume, hectares for area and minutes for turns. A flow reading without duration cannot establish farmer use.
- **D03 / Replay**. Derive schedules and accounts from validated events. Use half-open intervals so the boundary between two farmers is never charged twice.

## Questions for the existing team email thread

1. **BR-05**. How should 1008 minutes per head be transferred while every outlet still prints 10,080 minutes? Are reserved slots or parallel delivery allowed? How are multiple tails weighted? Keep the transfer pending until answered.
2. **BR-04**. Does the 12-hour shift rotate within a fixed week or move the whole calendar window? Alternating clock offsets can leave gaps or overlaps between successive 168-hour windows. Treat weeks as independent previews until confirmed.
3. **BR-09**. What converts Rs/ha to a rate per cubic metre? For a single crop, provisionally divide the sanctioned area charge by entitlement. Confirm the rate for mixed crops, zero entitlement and unsanctioned crops. Never divide by zero.
4. **BR-09**. Does each distinct positive delivery increasing excess count as another breach? Provisionally use that definition, apply 3x from the second breach onward and issue one skip on the second. Confirm later suspension policy.
5. **BR-07/08**. Should an unsanctioned parcel remove all carry rights for a mixed holding? Who funds credits if donors reach 30? Provisionally withhold disputed credits for review. Confirm whether a skipped week defers redemption.
6. **BR-01/02/03/10/11**. Check eligible-area redistribution, fractional bharai, residual rounding, clearance of partial arrears and whether unequal swaps exchange whole slots against official examples.

## Week 2 verification

Joseph checks file syntax, units and rejection cases. Vignesh compares every row of the ten visible weeks. Gopika reconciles the twenty visible accounts. Record any mismatch with input IDs, expected and actual results, and the rule changed. Keep hidden evaluation data out of the repository.
