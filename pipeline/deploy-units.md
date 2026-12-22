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

## One pull request per phase

- **A deploy unit is the work that goes to an environment in one deployment.** For planned work that is one phase, whose waves are built locally, each reviewed and fixed before the next. For other work it is one fix or one change.
- **A deploy unit has one pull request.** Its review fixes, its configuration (settings, identifiers an owner supplies) and the fixes to its own tests are commits on that pull request, made before it merges. They are not pull requests of their own.
- **The full local check runs once per pull request,** right before the push, not after every wave.
- **The pull request of a phase is opened only after the owner's local UAT passed.** Until then the phase stays on its local branch, with no push and no pull request in between. When the phase is complete, the owner tests it locally (user acceptance test, UAT). After that UAT passes, the main branch is brought in, the full local check runs, the branch is pushed and the pull request is opened, in that order.
- **A UAT step that needs a deployed environment does not hold the pull request back.** It is tested on tst, before the merge where possible.
- **Local UAT does not replace acceptance.** It decides when the pull request opens. Acceptance by the business on a deployed environment, before production, stays as `testing-strategy` describes.
- **A change found after the merge joins the next pull request.** That is the open one, or the one the phase being built locally will get. A separate pull request is opened only when there is neither, or when the change cannot wait: a production incident, a security fix, or a red main branch that blocks other work.
- **A pull request stays reviewable.** When a deploy unit would pass the size the team reviews well (about 150 files), the unit is cut smaller in the plan. It is never split after the build into several pull requests that each deploy.

## Deploy the pull request to tst before the merge

- **The pull request head is deployed to tst before it merges.** The delivery workflow is started by hand for that pull request, and runs the same deploy, end-to-end and security scan stages as a merge. The first environment is tst here; with another first environment, that is the one.
- **Only a pull request that can merge cleanly qualifies.** It is open, in this repository (not a fork), targets the main branch, and its branch contains the head of the main branch. A branch that is behind is updated first, so the tested code is not older than the schema the environment already has.
- **The pull request merges only when that run is green.** The pull request checks are green before the run starts.
- **Delivery runs of the environment never overlap or replace each other.** No merge and no start by hand while another delivery run of the environment is running or waiting: a waiting run is cancelled by a newer one.
- **The run after the merge does not repeat the work.** When the merged commit has the same source tree as the build the environment runs from a green run, it waits for nothing and deploys and tests nothing again. In every other case it deploys as before.
- **A pull request that will not merge puts the environment back.** A run started by hand on the main branch deploys main again. The migrations the pull request applied stay on the environment's database, so they are backward compatible like every migration.

## A merge is a deployment

- **Count the deployments before merging.** A merge to the main branch runs the delivery pipeline of the environment. Before a pull request merges, list what would still need a deployment after it, and put on this pull request what can go on it.
- **Owner steps are known at the start.** A step only the owner can do (applying an identity, storing a secret, granting a permission) is listed when the deploy unit starts, with what it yields. A value it yields that the code needs, such as an object identifier, goes on the unit's pull request.
- **Two deployments of one environment never overlap.** A pull request does not merge while a delivery run of the environment is still deploying or testing.

## Tests that need a deployed environment

- **A test that runs only against a deployed environment has a counterpart that runs before the merge.** The counterpart sends the same requests, with the same request shape and roles, in the pull request pipeline and the local check, and asserts the status and error code the deployed test expects. The deploy before the merge is then a confirmation, not the first test.
- **A new deployed-only test is planned with its counterpart.** A plan that adds or changes such a test names the counterpart in the same plan. Without it the plan is incomplete.
- **A deployed-only test that fails on its first run is a planning defect.** Record which counterpart was missing, and add it with the fix.

## Asking the owner

- **One question per phase pull request.** What needs the owner's decision for a unit (opening the pull request, the deploy to tst before the merge, merging on green, a known exception of a gate) is asked once, together, before the pull request is opened. A question the owner answered is not asked again for the same unit.
- **A gate that asks the same question every time is repaired.** When a gate needs the same exception on every run, the cause is fixed or the exception is recorded once with an end date. It is not asked for per change.
