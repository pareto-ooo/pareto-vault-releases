---
id: data-platform-layering-and-modelling
scope: global
severity: warning
audience: all
schemaVersion: 1
---

# Data platform standards: Layering and modelling

Provisional: this is a local draft that has not been proven in a proof of concept. A partner's or client's own standard takes precedence where one exists, and the difference is recorded as a decision (`project-records`).

How data is layered, loaded and modelled inside a data platform. These are the ground truth rules for every table, load and model in the platform, whatever tool builds it. They name no product; what is specific to Microsoft Fabric is in `data-platform-fabric`, how SQL is written in `coding-standards-sql`, and how a migrated result is compared with the legacy system in `data-platform-reconciliation-testing`. They are not repeated here.

## Layering philosophy

- **Each layer has one job.** Bronze keeps what the source delivered, silver makes it clean and consistent, gold makes it usable for the business. A table that does two of these jobs belongs in two layers.
- **Data flows one way.** Source to bronze to silver to gold. A layer never reads from a layer after it.
- **Every load can be run again.** Running a load twice gives the same result as running it once, so a failure is repaired by a re-run and not by hand.
- **Everything after bronze can be rebuilt.** Silver and gold are derived from bronze by code in the repository. Only bronze holds data that exists nowhere else in the platform.
- **Logic lives in one place.** A business rule is written once, in the platform, and every report reads its result.

## Layers

| Layer | Holds | Allowed | Not allowed |
|-------|-------|---------|-------------|
| Bronze | Source data as delivered, with its load history | Adding load metadata columns; storing in the platform's table format | Cleaning, renaming, filtering, joining, business rules |
| Silver | Cleaned and conformed data, one table per business entity or source table | Type casting, deduplication, renaming to the naming rules, conforming codes through mapping tables, history tracking | Aggregation for a report, business calculations, reading from gold |
| Gold | Business logic and the models that reports and users consume | Dimensional models, business calculations, aggregates | Reading from bronze or from a source system; fixing data quality that belongs in silver |

- **A table is read only by its own layer and the next one.** Gold reads silver, silver reads bronze. A shortcut from gold to bronze skips the cleaning and is not allowed.
- **Reports and users read gold only.** Access to silver is for data engineers and analysts with a recorded need; bronze is for data engineers only.
- **A fourth layer is a decision.** A landing zone for files or a staging area inside a layer is allowed when the tool needs it. An extra business layer is recorded as a decision (`project-records`).

## Bronze

- **Source data is stored unchanged.** Column names, values and types are kept as the source delivers them, including values that are wrong. A type the platform cannot store is kept as text, and the conversion is recorded.
- **Bronze is append-only.** A delivered row is never updated or deleted by a load. Corrections arrive as new rows, so every earlier state can be shown.
- **Every bronze row carries load metadata.** At least the source system, the load run identifier and the load time in UTC, so a row can be traced to the run that brought it in.
- **Deletes in the source are captured, not applied.** A row that disappeared from the source is marked or recorded as deleted. How deletes are detected is decided per source and recorded.
- **Retention of bronze is a recorded decision per source.** It follows the retention rules for the data (`compliance`), not the available storage.

## Loads

- **Every load is idempotent.** It replaces or merges on a key or a load window, and never appends blindly outside bronze. A re-run after a failure needs no manual clean-up.
- **A load writes all of its target or nothing.** A failed load leaves the target table as it was before the run, through a transaction or by swapping in a complete result.
- **Full load is the default; incremental is a measured choice.** A table is loaded incrementally only when its full load does not fit the load window or costs too much, and the measurement is recorded.

| Load type | Used when | Needs |
|-----------|-----------|-------|
| Full | The table fits the load window | Nothing; deletes are detected by comparing |
| Incremental by watermark | The source has a reliable change column | A watermark per table and a way to detect deletes |
| Incremental by change feed | The source offers change data capture | The feed's own position, and a full reload path |

- **A watermark is stored in the run control tables, never in code.** It is only moved forward after the load has committed, so a failed run reads the same window again.
- **A watermark window overlaps.** The load reads from slightly before the last watermark and relies on the key to remove duplicates, because source clocks and late commits are not exact.
- **Every incremental table has a full reload path.** It is tested, and it gives the same result as the incremental loads did.
- **Loads take parameters, not edits.** The environment, the source and the load window come in as parameters, so the same code runs in every environment and for a backfill.

## History and keys

- **Whether history is kept is decided per entity and recorded.** The default is to keep it in silver, because history that was not kept cannot be rebuilt later.

| History | Behaviour | Used for |
|---------|-----------|----------|
| Overwrite (type 1) | The new value replaces the old one | Corrections, attributes whose past is not reported on |
| Versioned (type 2) | A new row per change, with valid-from, valid-to and a current flag | Attributes whose past must be reported as it was |

- **Validity periods are half-open and never overlap.** Valid-from is inclusive, valid-to is exclusive, and the current row has a fixed far-future end date instead of `NULL`.
- **The business key identifies a thing; the surrogate key identifies a row.** The business key comes from the source and is kept in every layer. The surrogate key is made by the platform and has no meaning.
- **A business key is unique together with its source system.** Two sources may use the same value for different things, so the source system is part of the key until the entities are conformed.
- **Gold joins on surrogate keys only.** A fact row points to the dimension row that was valid at the time of the fact.
- **A surrogate key is stable.** A re-run or a full reload gives the same row the same key, or the dependent tables are rebuilt in the same run.
- **Every dimension has an unknown member.** A fact whose key cannot be found points to the unknown member and is counted by a data quality check. Rows are never dropped by a join.

## Dimensional modelling in gold

- **Gold for reporting is a star schema.** Facts hold measurements at one declared grain, dimensions hold the descriptions. Snowflaked dimensions and wide report tables are exceptions with a recorded reason.
- **The grain of a fact is written down before it is built.** One sentence that says what one row is. Columns that do not fit the grain belong in another table.
- **Dimensions are conformed.** One customer, one product and one date dimension are shared by all facts, so numbers from different facts can be compared.
- **There is one date dimension,** generated by code, covering the full range of the data.
- **Measures are stored additive where possible.** Ratios and percentages are calculated from their additive parts in the semantic model, not stored.

## Naming

Names inside the platform are not covered by `naming`, which covers Azure resources only. These rules fill that gap and follow the naming rules of `coding-standards-sql`.

- **Names are `PascalCase` with letters and digits only,** in English, without abbreviations that are not common in the business. The same casing is used everywhere, because some engines compare names case-sensitively.
- **The layer is visible in the container, not in the table name.** Each layer has its own database, lakehouse or schema group, and a table name carries no `bronze_` or `tmp` prefix.
- **Schemas group by source in bronze and by subject area in silver and gold.**
- **Bronze tables keep the source's table name.** Silver tables are named after the entity in the singular (`Customer`). Gold tables are `Dim<Entity>` and `Fact<Process>`.

| Column | Name |
|--------|------|
| Surrogate key | `<Entity>Key` |
| Business key | `<Entity>Id` or the business's own term |
| Date, timestamp | `<Event>Date`, `<Event>DateTimeUtc` |
| Boolean | `Is<State>` or `Has<Thing>` |
| Validity | `ValidFrom`, `ValidTo`, `IsCurrent` |
| Load metadata | `SourceSystem`, `LoadRunId`, `LoadedAtUtc` |

- **A column keeps one name through silver and gold.** The same thing has the same name in every table, and a different name means a different thing.

## Data types and time zones

- **Silver and gold use the narrowest type that is correct.** Amounts are fixed-point decimals with a declared precision and scale, never floating point. Text has a declared length where the engine supports it.
- **Timestamps are stored in UTC.** The source's time zone is recorded per source, and local time is derived in gold or in the semantic model for the reports that need it.
- **A date without a time is stored as a date,** not as a timestamp at midnight.
- **`NULL` means unknown.** Empty strings and placeholder values such as `1900-01-01` or `-1` from the source are converted in silver, and the conversion is recorded per source.
- **Type mapping from the legacy system is recorded once per type** and applied the same way to every table.

## Business logic

- **A business rule is implemented once, in gold.** Reports, semantic models and exports read the result and do not calculate it again.
- **Semantic models hold measures, not transformations.** Aggregations and presentation logic belong in the model; cleaning, joining and classifying belong in the platform.
- **A translation uses a mapping table, not code.** Mapping tables are versioned in the repository or owned in a source system (`coding-standards-sql`).
- **Logic taken from the legacy system is traced.** Every migrated rule names the legacy object it came from, so a difference found in reconciliation can be followed back.

## Data quality

- **Every table has checks that run with its load.** At least: the key is unique and not empty, the row count is within its expected range, and every reference to another table resolves.

| Check fails on | Result |
|----------------|--------|
| Structure: key, schema, an empty load | The load stops and the target keeps its last good state |
| Content: a value outside its range, an unresolved reference | The row is loaded and flagged, the count is logged, and an alert is raised above the threshold |
| Freshness: the data is older than agreed | An alert is raised and the table shows its last load time |

- **Bad rows are never dropped silently.** They are loaded with a flag or written to a quarantine table, with the reason.
- **Thresholds are set per table and recorded.** A check without a threshold and an owner is not a control.
- **A check result is data.** It is stored in the run control tables, so quality over time can be reported.

## Run control, logging and alerting

- **Every run is recorded in run control tables.** Per run and per table: the run identifier, start and end time, status, rows read, written and rejected, the watermark used, and the error.
- **Loads are driven by metadata.** Which tables are loaded, how, and in what order is configuration in the repository, not a copy of the code per table.
- **A failed load alerts its owner.** The alert names the table, the run and the error, and goes to a channel that is watched (`observability`).
- **Dependent loads do not run on failed input.** A gold table is not rebuilt when a silver table it reads has failed; it keeps its last good state.
- **Logs hold no personal data and no secrets.** Row contents are not written to logs; keys and counts are.

## Documentation

- **Every table is documented where it is defined,** in the repository, next to its code.

| Field | Content |
|-------|---------|
| Owner | The business owner and the responsible team |
| Source | The source system and object, or the tables it is derived from |
| Refresh | Load type, schedule and expected freshness |
| Classification | The data classification, and whether it holds personal data (`compliance`) |
| Grain and key | What one row is and which columns identify it |

- **Gold columns have a description in business terms.** It is the text a report user sees.
- **Lineage can be followed from a gold column to its source.** Through the code and the table documentation, or through the platform's lineage where it has one.

## Personal data

- **Each layer holds less personal data than the one before.** A personal data column is only carried to the next layer when a recorded purpose needs it there.
- **Bronze holds personal data only when the source table cannot be loaded without it.** Columns that no purpose needs are left out at ingestion, and that choice is recorded per source.
- **Gold holds no direct identifiers by default.** Names, addresses and identification numbers are left out, replaced by a surrogate key, or masked.
- **Deletion requests can be carried out in every layer.** How a person's data is removed from append-only bronze is designed before the first personal data is loaded.
- **Non-production holds no production personal data** (`testing-strategy`, `compliance`). Reconciliation that needs production data outside production is a deviation (`deviations`).

## Review and ownership

- **Owners:** the project's lead data engineer maintains this document until it is promoted; after promotion the vault owners maintain it.
- **This document is reviewed after the proof of concept.** Every rule that did not hold is changed or removed before promotion.
