# AI-111-PS-185

**Canal Irrigation Warabandi Water-Rotation Allocation Engine**  
10 SECONDS capstone · Section 6BTCSDS · Python 3.10+ · Final submission 16 January 2027

This command-file engine will divide a canal outlet's 10,080 weekly minutes among farmers, account for outages and tail shortages, and reconcile seasonal deliveries against crop entitlements. It has no graphical interface.

## Week 1 · Design

- [Design PDF](docs/design.pdf) and [editable design](docs/design.md) cover BR-01 through BR-11, domain records, state transitions and worked examples.
- [Decision log](docs/decisions.md) tracks assumptions to check against the Week 2 files.
- [Acceptance tests](docs/test-plan.md) specify expected results before implementation.

The engine and executable tests are planned for the next phase. The examples here are team-designed checks. Official input files and reference outputs are pending.

## Team and proposed module ownership

Following the department's reassignment, S Gopika Anand joined Joseph John and V M Vignesh on AI-111. The team continues with PS-185. The original two-person workload has been redistributed across three members.

| Member | Modules | First implementation milestone |
| --- | --- | --- |
| Joseph John | Registry, command reader, validation | Load an outlet, farmers, sanctions and declarations |
| V M Vignesh | Weekly allocation, equity, outages and swaps | Print a balanced head-to-tail schedule |
| S Gopika Anand | Seasonal ledger, eligibility and statements | Compute crop entitlement and report a threshold crossing |

Each member owns tests for their modules and commits their own changes under their GitHub account. Review the proposed split and Python choice together before coding.

## Next integration check

Load one outlet and two farmers from a command file. Print the week, record a delivery, issue a statement and check eligibility for the next week. Compare the printed rows with the official examples when released.
