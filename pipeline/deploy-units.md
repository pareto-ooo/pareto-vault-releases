---
id: deploy-units
scope: scoped
severity: warning
audience: all
applies-to:
  - "**/*"
schemaVersion: 1
---

# Pipeline standards: Deploy units

How work is batched into pull requests when a merge to the main branch deploys.

## One pull request per deploy unit

- **A deploy unit is the work that goes to an environment in one deployment.** For planned work that is one wave of a phase, or one phase when it has no waves. For other work it is one fix or one change.
- **A deploy unit has one pull request.** Its review fixes, its configuration (settings, identifiers an owner supplies) and the fixes to its own tests are commits on that pull request, made before it merges. They are not pull requests of their own.
- **A change found after the merge joins the next open pull request.** A separate pull request is opened only when nothing is open, or when the change cannot wait: a production incident, a security fix, or a red main branch that blocks other work.
- **A pull request stays reviewable.** When a deploy unit would pass the size the team reviews well (about 150 files), the unit is cut smaller in the plan. It is never split after the build into several pull requests that each deploy.

## A merge is a deployment

- **Count the deployments before merging.** A merge to the main branch runs the delivery pipeline of the environment. Before a pull request merges, list what would still need a deployment after it, and put on this pull request what can go on it.
- **Owner steps are known at the start.** A step only the owner can do (applying an identity, storing a secret, granting a permission) is listed when the deploy unit starts, with what it yields. A value it yields that the code needs, such as an object identifier, goes on the unit's pull request.
- **Two deployments of one environment never overlap.** A pull request does not merge while the delivery run of the previous merge is still deploying or testing that environment.

## Tests that need a deployed environment

- **A test that runs only against a deployed environment has a counterpart that runs before the merge.** The counterpart sends the same requests, with the same request shape and roles, in the pull request pipeline, and asserts the status and error code the deployed test expects. The first run against the environment is then a confirmation, not the first test.
- **A new deployed-only test is planned with its counterpart.** A plan that adds or changes such a test names the counterpart in the same plan. Without it the plan is incomplete.
- **A deployed-only test that fails on its first run is a planning defect.** Record which counterpart was missing, and add it with the fix.

## Asking the owner

- **One question per deploy unit.** What needs the owner's decision for a unit (opening the pull request, merging on green, a known exception of a gate) is asked once, together, before the pull request is opened. A question the owner answered is not asked again for the same unit.
- **A gate that asks the same question every time is repaired.** When a gate needs the same exception on every run, the cause is fixed or the exception is recorded once with an end date. It is not asked for per change.
