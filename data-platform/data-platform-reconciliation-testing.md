---
id: data-platform-reconciliation-testing
scope: global
severity: warning
audience: all
schemaVersion: 1
---

# Data platform standards: Reconciliation and testing

How a data flow is proven correct: the test levels a data platform has, how a migrated flow is compared with the one it replaces, what counts as an explained difference, and what evidence is kept. These are the rules for testing any data flow and for accepting any migrated one. The test levels for applications are owned by `testing-strategy`, the merge gates by `quality-gates`, and the migration steps around the comparison by `data-platform-migration-method`; they are not repeated here.

Provisional: this document is a first version, not yet proven on a completed migration. A partner's or client's own standard takes precedence where one exists, and the difference is recorded as a decision (`deviations`).

## Testing philosophy

- **Equal results are shown, not assumed.** A migrated flow is accepted on a comparison of its output with the old output, run on the same input.
- **Every difference has an explanation or a fix.** There is no tolerated unexplained difference, however small.
- **A check that does not run automatically is not a control.** Reconciliation and data quality checks are code in the repository and run in the pipeline or on a schedule.
- **Compare totals first, rows last.** Cheap checks on counts and sums find most faults; row-by-row comparison is used to locate a fault, not to prove its absence on every run.

## Test levels

| Level | Covers | Runs against | Blocks |
|-------|--------|--------------|--------|
| Unit | A transformation's logic on small, hand-made input | Memory or a local engine | The merge |
| Data quality | Keys unique and present, references resolve, values within their allowed set, freshness | Every load, in every environment | The load of the next layer |
| Reconciliation | New output against old output on the same input | The test environment, during the parallel run | Acceptance of the flow |
| Performance | The load fits its window at production volume | The test environment, with production-sized data | Cut-over |
| Acceptance | The owner of the logic accepts the flow on the reconciliation evidence | The test environment | Cut-over |

- **Transformation logic with business rules has unit tests.** Each rule has a case that passes and a case at its boundary, on input small enough to read.
- **Data quality checks stop the load.** A failed check on a layer stops the layers that read from it, raises an alert, and leaves the previous good data in place.

## Reconciliation

- **Old and new are compared on the same input and the same moment.** Both sides read the same source snapshot, or the comparison is limited to a closed period, so timing is not a cause of difference.
- **The comparison is defined per output table** before the flow is built: the business key, the measures, the grain and the period compared.
- **Checks run from coarse to fine.**

  | Step | Check | Finds |
  |---|---|---|
  | 1 | Row count per table and per period | Missing or duplicated rows |
  | 2 | Sum, minimum and maximum of each measure, count of distinct keys | Wrong calculations, wrong joins |
  | 3 | Count of null and empty values per column | Lost or defaulted values |
  | 4 | Checksum per row on the business key | Which rows differ |
  | 5 | Column-by-column comparison of the differing rows | Which column and why |

- **Both sides are normalised the same way before comparing.** Trimming, case, rounding, time zone and the representation of empty values are made equal by a stated rule, and the rule is part of the comparison's code.
- **Rounding has a stated tolerance per measure.** A tolerance is a number agreed with the owner of the logic and recorded; without one, values must be equal.
- **The comparison runs where the data is.** It runs as a script on the platform and reports aggregated results, so nobody needs a copy of the rows to judge it (`data-platform-agent-rules`).

## Explained differences

- **A difference is closed in one of three ways:** the new flow is fixed, the old flow is shown to be wrong and the owner accepts the new result, or the difference is intended and recorded.
- **Each explained difference is recorded** with the table, the column, the number of rows, the cause, who accepted it and when.
- **A fault found in the old platform is a decision, not a silent correction.** The owner decides whether the new platform reproduces the old result for comparability or corrects it, and consumers are told when figures change.
- **Explained differences are excluded by rule, not by hand.** An accepted difference becomes an explicit exclusion in the comparison's code, so later runs still fail on anything new.

## Performance

- **The load window is a requirement.** Each flow states when its data must be ready, and the performance test measures the full run against that at production volume.
- **Performance is measured on the capacity planned for production,** or the difference in capacity is stated with the result.

## Evidence

- **Each reconciliation run leaves a result in the repository or the pipeline:** the date, the input period, the checks run, the outcome per check and the list of explained differences.
- **Acceptance refers to a run.** The owner's acceptance of a flow names the reconciliation run it is based on.
- **The comparison stays in place until retirement.** It keeps running through the parallel period, so a later change that breaks equality is found before cut-over.

## Review and ownership

- **Owners:** the vault owners maintain this document.
- **A deviation from a rule here needs a recorded decision** (`deviations`), not an edit of this document.
