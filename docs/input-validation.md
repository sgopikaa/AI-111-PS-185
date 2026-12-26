# Input commands, entity fields and validation

AI-111 / PS-185 / Week 1 design / Joseph John

Python 3.10+ / 26 December 2026

This document defines the planned registration, command-file and validation
work for the canal irrigation engine. It follows the team design in
[design.md](design.md) and the open policy questions in
[decisions.md](decisions.md). Official sample command files and reference
outputs have not been released.

> **Provisional format:** The command syntax below is proposed only. It must
> be compared with official sample files when they arrive. Provisional formats
> must not be treated as official Week 2/hidden-evaluation formats.

## 1. Module responsibilities

My modules cover the input and identity boundary before scheduling or billing:

- Register distributaries and outlets, with valid identifiers and units.
- Register farmers and retain their outlet, command area, chak order and
  watercourse distance.
- Register crop sanctions and crop declarations.
- Read exactly one command per line, in file order.
- Validate references, field types, ranges, dates and intervals.
- Reject malformed or duplicate events with an offending line number and
  reason.
- Preserve prior state when a command or complete file fails.
- Supply only validated records and events to scheduling and the seasonal
  ledger.
- Detect proposed corrections that invalidate dependent future schedules and
  feed the replay key to derived-module code.
- Own validation and file-level integration tests.

I do not calculate timetable shares, area charges, overdraw penalties or
entitlements. I validate the values needed by those modules and pass the
raw validated event or an explicit correction marker onward.

## 2. Outlet and farmer entity fields

All identifiers are trimmed strings and must be unique within their entity
type. Future official identifiers may add character restrictions; until then,
non-empty ASCII alphanumeric identifiers containing `_` or `-` are proposed.
The implementation will compare identifiers exactly after outer whitespace is
trimmed. A run will not be case-insensitive unless an official format says to
be.

### Outlet

| Field | Python type | Unit | Required rule |
| --- | --- | --- | --- |
| `outlet_id` | `str` | identifier | Non-empty, unique |
| `distributary_id` | `str` | identifier | Known distributary or accepted in an earlier command |
| `design_discharge` | `Decimal` | L/s | Finite and greater than zero |
| `position` | `str` enum | none | `head`, `middle` or `tail` |

The proposed in-memory outlet record is:

```python
@dataclass(frozen=True)
class Outlet:
    outlet_id: str
    distributary_id: str
    design_discharge_lps: Decimal
    position: str
```

Decimal is used so that discharge values are not changed by binary floating-point
arithmetic. A decimal value may be written as `100` or `100.5`.

### Farmer

| Field | Python type | Unit | Required rule |
| --- | --- | --- | --- |
| `farmer_id` | `str` | identifier | Non-empty, unique |
| `outlet_id` | `str` | identifier | Existing outlet |
| `command_area_ha` | `Decimal` | ha | Finite and greater than zero |
| `chak_order` | `int` | sequence | Positive |
| `watercourse_distance_m` | `Decimal` | m | Finite and greater than or equal to zero |

The proposed in-memory farmer record is:

```python
@dataclass(frozen=True)
class Farmer:
    farmer_id: str
    outlet_id: str
    command_area_ha: Decimal
    chak_order: int
    watercourse_distance_m: Decimal
```

Farmer IDs are unique across the engine. Chak order determines the head-to-tail
schedule before ties are resolved. A duplicate registration is rejected rather
than updated. A later correction command would need a separate, explicitly
approved syntax.

### Distributary

The existing design references distributary IDs. The proposed distributary
record contains only the identifier and may be created implicitly by the first
outlet command:

```python
@dataclass(frozen=True)
class Distributary:
    distributary_id: str
```

Official sample files may require an explicit `DISTRIBUTARY` command. That
possibility remains provisional until official syntax arrives.

## 3. Crop declaration and sanction validation

### Sanction

A sanction identifies a crop permitted for an outlet.

| Field | Python type | Unit | Rule |
| --- | --- | --- | --- |
| `outlet_id` | `str` | identifier | Existing outlet |
| `crop` | `str` enum | none | Known crop |
| `season` | `str` | season key | Existing season format, once agreed |

The syntax uses a single season field as a string until a season format is
confirmed. The proposed record is:

```python
@dataclass(frozen=True)
class Sanction:
    outlet_id: str
    crop: str
    season: str
```

Known crops follow the design: `paddy`, `sugarcane`, `ragi` and `groundnut`.
Crop names are lower-case identifiers. Unknown crops are not silently mapped.

### Declaration

| Field | Python type | Unit | Rule |
| --- | --- | --- | --- |
| `farmer_id` | `str` | identifier | Existing farmer |
| `season` | `str` | season key | Existing season format |
| `crop` | `str` enum | none | Known crop |
| `area_ha` | `Decimal` | ha | Finite and greater than zero |

The proposed record is:

```python
@dataclass(frozen=True)
class Declaration:
    farmer_id: str
    season: str
    crop: str
    area_ha: Decimal
```

Validation rules:

1. The farmer must exist.
2. The crop and season must be known.
3. Declared hectares must be positive.
4. The sum of declarations for the same farmer and season must not exceed the
   farmer's command area.
5. Re-declaration of the same `farmer_id`, `season` and `crop` is a duplicate
   unless an official correction format specifies an update.
6. A known crop without a sanction for the farmer's outlet is valid input but
   is marked unsanctioned. It is not rejected.
7. The seasonal ledger applies the unsanctioned treatment; the validator does
   not calculate the charge or entitlement.

For a known unsanctioned crop, the raw declaration is retained and
scheduling/billing receive `sanctioned=False`. The billing module then applies
the 3x area-charge rule and blocks outage carry-over. Mixed sanctioned and
unsanctioned declarations remain dispute records for policy confirmation.

## 4. Proposed command-file syntax

**Provisional format:** This section is a proposed command contract, not a
claim that official samples use these names or fields.

The file contains UTF-8 text, one record per line. A record uses a command name
in the first whitespace-separated field. Fields are whitespace-separated.
Blank lines and lines whose first non-whitespace character is `#` are ignored.
Inline comments are not accepted unless their official syntax is confirmed.
Identifiers and crop names contain no whitespace.

```text
COMMAND field1=value1 field2=value2
```

No JSON, CSV quoting or UI input is required. The exact key names and field
order await official sample files.

### Registration commands

```text
OUTLET outlet_id=D1-O1 distributary_id=D1 discharge_lps=100 position=head
FARMER farmer_id=D1-F1 outlet_id=D1-O1 area_ha=4.950 chak_order=2 distance_m=300
SANCTION outlet_id=D1-O1 crop=paddy season=2026-RABI
DECLARE farmer_id=D1-F1 season=2026-RABI crop=paddy area_ha=4.950
```

### Operation commands

```text
FLOW outlet_id=D1-O1 week=2027-01-24 average_lps=69
DELIVERY delivery_id=DEL-001 farmer_id=D1-F1 season=2026-RABI timestamp=2027-01-25T10:30:00 volume_m3=60
OUTAGE outlet_id=D1-O1 start=2027-01-25T09:40:00 end=2027-01-25T10:30:00
SWAP week=2027-01-24 outlet_id=D1-O1 farmer_a=D1-F1 farmer_b=D1-F2 consent_a=true consent_b=true
PAY payment_id=PAY-001 farmer_id=D1-F1 season=2026-RABI amount_rs=250.00 timestamp=2027-01-25T11:00:00
SCHEDULE outlet_id=D1-O1 week=2027-01-24
STATEMENT farmer_id=D1-F1 season=2026-RABI
```

Registration commands must appear before references are used. Operation events
may be later than registration and must be processed in file order unless the
command contract says otherwise. The week representation is provisional:
`YYYY-MM-DD` may denote the preview's first start date. Official week syntax
must be adopted before implementation.

## 5. Input validation rules and error handling

### Required validation

- UTF-8 decoding must succeed.
- A line must contain a recognized command and key/value fields.
- Every required field must appear exactly once.
- Unknown fields are rejected rather than ignored.
- Empty values are rejected.
- Integer fields accept only decimal digits, with no sign or exponent.
- Decimal fields accept a decimal point and must use finite values. Scientific
  notation is rejected in the proposed format.
- Boolean fields accept only `true` or `false` in lower case.
- Date/time values must parse as ISO 8601 `YYYY-MM-DDTHH:MM:SS` and must carry
  a timezone only if the official format defines it. The proposed in-project
  representation is timezone-naive local canal time.
- Date and time names must be validated before interval intersection.
- Intervals must use `[start, end)` semantics and require `end > start`.
- Negative deliveries, flows, areas and distances are rejected. Negative flow
  is rejected even though an average of zero is allowed.
- Chak order and week numbers must be positive or nonnegative as the field
  explicitly defines.
- Design discharge and command area must be greater than zero.
- The sum of a farmer's declarations for a season cannot exceed their holding.
- Duplicate IDs and duplicate event keys are rejected.
- Unknown outlets, farmers, crops and seasons are rejected.
- `FLOW` does not establish farmer delivery; only `DELIVERY` adds measured use.
- A flow reading is associated with exactly one outlet and week.
- `SCHEDULE` is an action, not a state-mutating raw registration event.
- A whole file remains unchanged if a later line fails unless the official
  system specifically defines partial import.

### Error format

Each rejected line uses this proposed shape:

```text
ERROR line=<n> command=<COMMAND> field=<field_or_-> reason=<reason>
```

Examples:

```text
ERROR line=18 command=FARMER field=area_ha reason=must be greater than zero
ERROR line=21 command=DELIVERY field=farmer_id reason=unknown farmer D1-F9
ERROR line=27 command=OUTAGE field=end reason=interval end must be after start
```

The parser collects a file-level result instead of raising only the first
Python exception. It returns all unique line failures in file order, the
validated prefix in memory, and a flag that no schedule or billing transaction
was committed. Line-numbered errors must never expose a stack trace to normal
command-file users.

### State and replay

Validation is a transaction boundary:

1. Parse and validate the complete command file.
2. Reject duplicate and unknown references before mutation.
3. Apply raw validated events once.
4. Pass a file/input version to scheduler and ledger.
5. Key derived schedules and statements by their outlet/week or farmer/season
   and input version.
6. On correction, invalidate dependent future derived records and rebuild from
   source events; do not double-charge or consume a pending skip twice.

The in-memory state is left unchanged after validation failure. A reprint of
valid input must produce identical results and not consume redemption or
suspension rights again.

## 6. Valid and invalid sample inputs

### Valid sample

```text
OUTLET outlet_id=D1-O1 distributary_id=D1 discharge_lps=100 position=middle
FARMER farmer_id=D1-F1 outlet_id=D1-O1 area_ha=1.000 chak_order=1 distance_m=0
FARMER farmer_id=D1-F2 outlet_id=D1-O1 area_ha=3.000 chak_order=2 distance_m=600
SANCTION outlet_id=D1-O1 crop=paddy season=2026-RABI
DECLARE farmer_id=D1-F1 season=2026-RABI crop=paddy area_ha=1.000
DECLARE farmer_id=D1-F2 season=2026-RABI crop=paddy area_ha=3.000
SCHEDULE outlet_id=D1-O1 week=2027-01-24
DELIVERY delivery_id=DEL-001 farmer_id=D1-F1 season=2026-RABI timestamp=2027-01-25T10:30:00 volume_m3=13200
STATEMENT farmer_id=D1-F1 season=2026-RABI
```

This is a valid command sequence in the proposed format. The schedule for 1
and 3 hectares is 2520 and 7560 minutes; the delivery equals the 110% threshold
entitlement for one hectare of tail paddy only if the outlet's tail factor is
applied by the billing module.

### Invalid sample

```text
OUTLET outlet_id=bad
FARMER farmer_id=F9 outlet_id=missing area_ha=-2 chak_order=0 distance_m=-1
DECLARE farmer_id=F9 season=2026-RABI crop=paddy area_ha=9
DELIVERY delivery_id=DEL-1 farmer_id=F9 season=2026-RABI timestamp=bad volume_m3=-60
OUTAGE outlet_id=D1-O1 start=2027-01-25T11:00:00 end=2027-01-25T10:00:00
```

The proposed parser reports at least:

- missing outlet fields and unknown position or distributary policy
- unknown outlet `missing`
- negative area and zero or invalid chak order
- negative distance
- unknown declaration farmer
- invalid timestamp
- negative volume
- reversed outage interval

The exact missing/discharge output depends on formalizing required fields in
the official format.

## 7. Validation test scenarios

These scenarios extend T20 and provide at least ten validation cases. Use fresh
state unless the sequence explicitly describes state across lines.

| ID | Input or action | Expected result |
| --- | --- | --- |
| V01 | Register valid outlet and farmer | Both records accepted once |
| V02 | Register the same outlet ID twice | Second rejected; original unchanged |
| V03 | Farmer references unknown outlet | Reject with line number and unknown-outlet reason |
| V04 | Negative or zero farmer area | Reject before state mutation |
| V05 | Negative watercourse distance or zero chak order | Reject with field-specific reason |
| V06 | Unknown outlet position or missing distributary | Reject position/distributary field |
| V07 | Reversed outage interval or equal start/end | Reject both; preserve prior outages |
| V08 | Negative delivery volume, negative flow or invalid timestamp | Reject each and do not update use or readings |
| V09 | Declaration area 3 ha for a farmer holding 2 ha | Reject total as exceeding command area |
| V10 | Known unsanctioned crop declaration | Accept raw declaration and mark unsanctioned, with no entitlement calculation here |
| V11 | Duplicate DELIVERY ID across lines | Reject duplicate event and preserve all delivery totals |
| V12 | Unknown sanction, declaration crop or season reference | Reject or mark as invalid under a formalized season rule |
| V13 | Malformed key/value line, duplicate key or unknown field | Reject line with command and offending field |
| V14 | Valid file followed by blank lines and comments | Ignore comments/blanks and preserve replay result |
| V15 | Valid file followed by one invalid line | Commit no state when whole-file transaction fails |
| V16 | Valid reprint twice | Identical rows/statements; no second charge or redemption |
| V17 | Swap missing one consent or same farmer twice | Reject atomically and consume no eligibility rights |
| V18 | Delivery in a different outlet/farmer context | Reject unknown or inconsistent reference under outlet rules |

Test implementation will use `unittest`, ISO-8601 strings, `Decimal` values,
and a fresh state per test unless testing replay or a multi-command sequence.

## 8. Integration with scheduling and billing

### Scheduling integration

The validator supplies:

- validated outlets and farmer records;
- eligible/ineligible state supplied by the ledger;
- declarations and sanction status;
- approved swaps and outage intervals;
- flow readings for equity checks;
- the input version used for replay.

It must not pre-allocate minutes or determine which farmer holds a turn.
Scheduling receives the sorted farmer set and saved exact area bases and
implements BR-01 through BR-05 and BR-08/BR-11.

Scheduling sends the following back to the shared state boundary:

- dated nominal turns;
- held farmer IDs;
- no-gap/adjacent and 10,080-minute validation status;
- outage loss and credits;
- pending tail-equity transfers;
- accepted/rejected swap outcomes.

Validation rejects malformed swap participants and intervals before scheduling.
Scheduling is responsible for whether an otherwise valid but barred or
suspended swap is rejected.

### Billing integration

The validator supplies declaration and measured `DELIVERY` events. It does not
subtract scheduled minutes or use a flow reading as delivery.

Billing consumes:

- declaration hectares and sanction status;
- season, crop and farmer identity;
- measured cubic metres with timestamps;
- payments;
- arrears and overdraw state.

Billing implements BR-06, BR-07, BR-09 and BR-10 and returns:

- entitlement;
- measured use;
- threshold excess;
- area charge;
- overdraw penalty;
- payment and balance;
- overdraw count and eligibility suspension/bar reasons.

The validator may reject an unknown season or crop, but open billing policies
remain in [decisions.md]. It must not guess a BR-09 rate conversion, breach
count beyond a clearly validated event, or the official treatment of mixed
unsanctioned holdings.

### Replay boundary

Every validated event and derived record uses a stable key:

```text
outlet + week + input_version
farmer + season + input_version
```

The raw event store is separate from computed schedules and statements.
Correcting an input event invalidates dependent future schedules and account
rows. Scheduling and billing rebuild from raw events and replace derived rows
by key; they do not append a second balance or consume an event twice.

Official command files may require a different parser or correction workflow.
That format is deliberately marked provisional here and must be resolved
before implementation against released samples.
