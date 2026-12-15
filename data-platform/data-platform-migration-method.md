---
id: data-platform-migration-method
scope: global
severity: warning
audience: all
schemaVersion: 1
---

# Data platform standards: Migration method

How an existing data platform is moved to a new one: what is inventoried, how each object is classified and scored, in which order the work is done, how old and new run side by side, and when the old platform is switched off. These are the rules for any migration of a data warehouse or its loading processes, whatever the source and target technology. How the result is proven equal is owned by `data-platform-reconciliation-testing`, the target's structure by `data-platform-layering-and-modelling`, and what an AI assistant may do in the work by `data-platform-agent-rules`; they are not repeated here.

Provisional: this document is a first version, not yet proven on a completed migration. A partner's or client's own standard takes precedence where one exists, and the difference is recorded as a decision (`deviations`).

## Migration philosophy

- **Migrate behaviour, not code.** The goal is the same answers on the new platform, not a line-by-line copy of the old packages and procedures. Code that exists only because of the old platform's limits is not carried over.
- **Nothing is migrated that nobody uses.** A table, report or load without a known consumer is a candidate for retirement, and the decision is recorded.
- **The old platform keeps running until the new one is proven.** The business never depends on work in progress, and the migration can stop at any point without impact.
- **Measure before estimating.** The plan for the whole migration is based on the inventory and on hours measured on real flows, not on a guess per object.
- **The people who know the business logic validate it.** A translation is correct when the owner of the logic says the specification is right and the reconciliation agrees, not when the code compiles.

## Preparation

- **The source code is exported to the repository first.** Packages, procedures, views, functions, table definitions and job schedules are exported as files, so analysis and translation work on files and never on a live system.
- **The export is repeatable.** It is a script in the repository, with the date and source of each export recorded, so a later export shows what changed on the old platform during the migration.
- **The old platform is frozen for change where possible.** Where it cannot be, every change made to it after the export is listed and applied to the new platform before cut-over.
- **A manual baseline is recorded.** Before the first flow is migrated, the hours a comparable flow takes by hand are recorded, so a claimed gain is a measurement.

## Inventory

- **Every object is in the inventory.** One row per package, procedure, view, function, table, job and report, with its owner, its source systems, its consumers and when it last ran or was last read.
- **Dependencies are mapped in both directions.** For each object the inventory names what it reads and what reads it, so the impact of moving or retiring it is known.
- **Each loading process is classified by purpose.**

  | Class | Meaning | Goes to |
  |---|---|---|
  | Analytics | Feeds reporting or analysis | The new data platform |
  | Operational sync | Moves data between operational systems | An API or messaging solution (`integration`), never the data platform |
  | Retire | No consumer, or replaced by another object | Nowhere; switched off with a recorded decision |

- **A mixed process is split.** A package that both feeds reporting and syncs systems is split into its two purposes before it is planned, and each part follows its own class.
- **Incompatible constructs are flagged per object.** Statements, data types and features the target does not support are listed with the object, so the translation effort is visible before it starts.
- **Each object gets a complexity score.** The score is built from countable facts (lines, joins, dependencies, incompatible constructs, embedded business rules), with the same formula for every object, and the formula is in the repository.
- **The inventory is generated, then corrected by people.** What can be derived from the exported code is derived by script; ownership, consumers and purpose are confirmed by the people who run the platform.

## Order of work

- **A flow is migrated end to end.** A unit of work is one business flow from source to report, not one technical layer across all flows, so each unit can be reconciled and handed over on its own.
- **The first flow is real and representative.** It is chosen to exercise the common patterns (an on-premises source, an API source, history, business rules), not for being the simplest.
- **Flows are grouped into waves by dependency.** A flow is planned after the flows it reads from, and flows that share dimensions are planned together.
- **Each flow has a written specification first.** The specification states in plain language what the flow does, its sources, its rules and its outputs, and the owner of the logic confirms it before translation starts.
- **The estimate is renewed after every wave.** Measured hours per complexity score replace the assumed ones, and the plan for the remaining waves is updated.

## Running side by side

- **Old and new run in parallel on the same input.** The new flow reads the same sources as the old one, for a period long enough to cover the flow's cycle, such as a month-end.
- **The new platform only reads from the sources.** It never writes to a source system or to the old platform during the migration.
- **Consumers stay on the old platform until sign-off.** A report or extract is moved to the new platform only after its flow has passed reconciliation (`data-platform-reconciliation-testing`) and the owner has accepted it.

## Cut-over and retirement

- **Cut-over is per flow and reversible.** The switch of a consumer to the new platform has a recorded way back, and the old flow stays available until the agreed fallback period ends.
- **Cut-over has an owner and a date.** The person who decides is named before the flow is built, and the decision is recorded with the reconciliation evidence it rests on.
- **The old flow is switched off, then removed.** It is first disabled for the fallback period and removed only after that period passes without a fallback.
- **Retirement is checked against the inventory.** The old platform is decommissioned when every inventory row is migrated, moved to another solution, or retired with a decision.

## Review and ownership

- **Owners:** the vault owners maintain this document.
- **A deviation from a rule here needs a recorded decision** (`deviations`), not an edit of this document.
