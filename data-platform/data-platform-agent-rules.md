---
id: data-platform-agent-rules
scope: global
severity: warning
audience: all
schemaVersion: 1
---

# Data platform standards: AI assistants in data work

What an AI assistant may read, write and run when it helps build or migrate a data platform: which material it works on, which identities it uses, how its code reaches an environment, and how its results are checked. These are the rules for any assistant or agent used on data platform work. The general rules for AI assistants in development are owned by `compliance` and apply in full; this document adds what is specific to data work and repeats none of them. Models called from inside an application are owned by `ai-features`.

Provisional: this document is a first version, not yet proven on a completed migration. A partner's or client's own standard takes precedence where one exists, and the difference is recorded as a decision (`deviations`).

## Philosophy

- **An assistant needs the code and the structure, not the rows.** Translating and reviewing a data flow takes its code, its table definitions and aggregated results. It does not take the data itself.
- **The rights decide what an assistant can do, not the instructions.** An assistant is limited by the identity it runs under, so a wrong instruction cannot reach further than that identity.
- **An assistant proposes, a person decides.** Its output is a pull request like any other, reviewed and merged by a person who then owns it.
- **The people who own the platform operate the assistant.** They must be able to run, correct and maintain the instructions and skills themselves, or the knowledge leaves with the supplier.

## What an assistant works on

- **An assistant works on exported files in the repository** (`data-platform-migration-method`): packages, procedures, views and table definitions. It does not connect to the old platform or to any production system.
- **Table definitions are given without data.** Column names, types, keys and row counts are material; sample rows are not, unless they are synthetic.
- **Results reach an assistant aggregated.** A reconciliation or data quality run reports counts, sums and the names of differing columns (`data-platform-reconciliation-testing`). Rows with personal or confidential data are not shown to it.
- **A value needed to explain a difference is looked up by a person.** When an aggregated result is not enough, a person with access inspects the rows and gives the assistant the cause, not the data.
- **Column names and code comments are checked for personal data before export.** Where the old code itself holds personal data, such as names in a filter, it is removed or masked in the export.

## Identities and environments

| Identity | May | May not |
|---|---|---|
| Assistant, read | Read the platform's setup and the test environment; build and run freely in a sandbox workspace | Write to the test or any later environment; read secrets |
| Deployment | Apply reviewed code and infrastructure to an environment, from the pipeline | Run from a workstation; be used by an assistant directly |
| People | Work hands-on in the environments their role allows | Share their identity with an assistant |

- **An assistant has its own identity,** separate from the people who operate it and from the deployment identity, so the audit log shows what the assistant did.
- **A sandbox is the only place an assistant writes.** It is separate from every environment that holds real data, can be emptied at any time, and holds synthetic data or data cleared for it.
- **No identity used by an assistant has an administrator role** on the platform, the subscription or the directory, and an assistant never manages users, groups or role assignments (`compliance`).
- **All rights of an assistant end at the platform's own boundary:** its resource group or subscription and its workspaces. Nothing outside is reachable.
- **Partner and assistant access is removable.** It is granted through groups and identities that can be revoked in one step when the work ends.

## From proposal to environment

- **The only route into an environment is a reviewed pull request,** deployed by the pipeline. This holds for the assistant's code exactly as for a person's.
- **An assistant's change is reviewed twice.** An automated review by an assistant comes first and is recorded on the pull request; a person's review follows and decides.
- **The author of the logic checks the meaning.** Where a change carries business rules, the reviewer is the person who owns those rules or has their confirmation of the specification.
- **Generated code meets the same standards and tests** as any other code (`data-platform-reconciliation-testing`, `coding-standards-sql`).

## Instructions and skills

- **The project's standards are in the repository as the assistant's instructions.** Naming, layering and the partner's standards are written where the assistant reads them, so every operator gets the same behaviour.
- **Repeated work is a skill, not a prompt.** Inventory, translation and reconciliation are written as reusable, versioned skills in the repository, changed by pull request.
- **A skill states what it reads, what it writes and how its result is checked.** A skill whose result cannot be checked by a script or a person is not used for work that reaches an environment.
- **The owner of the platform owns the instructions and skills.** They live in the owner's repository and the owner's people can change them.

## Measuring the gain

- **The effect of an assistant is measured, not claimed.** Hours per object are recorded with and without the assistant, against the manual baseline (`data-platform-migration-method`).
- **Rework counts.** Time spent correcting an assistant's output and differences found in reconciliation are part of the measurement.

## Review and ownership

- **Owners:** the vault owners maintain this document.
- **A deviation from a rule here needs a recorded decision** (`deviations`), not an edit of this document.
