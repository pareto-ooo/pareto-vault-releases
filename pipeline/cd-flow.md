---
id: cd-flow
scope: scoped
severity: warning
audience: all
applies-to:
  - "**/*.yml"
  - "**/*.yaml"
schemaVersion: 1
---

# Pipeline standards: Fast continuous delivery

How a CD run from a merge to a verified first environment stays short without dropping a gate. These rules come on top of `github-actions`, `quality-gates` and `release`; they never remove a check those require.

## Start early, guard the deploy

- **The build starts at the push to `main`.** The image build does not wait for the pull request checks to run again on `main`. A guard job waits for those checks next to the build, and every deploy job needs the guard. An image may reach the first registry before the guard passes; it is never deployed without it.
- **Build steps that do not need each other run at the same time.** Images build in parallel, and the image build does not wait for an infrastructure apply unless it needs that apply's output.

## Deploy what changed, compared with what runs

- **Change detection compares with the commit the environment runs,** not with the previous push. A run that finds no deployable change since that commit skips the deploy and its tests. This way a skipped run can never leave a code change undeployed, and a docs-only merge finishes in about a minute.
- **A release tags a commit the first environment actually ran.** When runs are skipped, the release checks that the tagged commit is the one the environment runs and its tests passed, and names that commit when it is not.
- **An infrastructure apply runs only when infrastructure changed** since the last successful apply. Changes to pipeline files or scripts alone do not trigger it.
- **Quick merges share one run.** A new merge replaces a queued run of the same environment (never one in progress), so several merges in a row are deployed and tested once, on the newest commit. The commits in between are not releasable; the release tags the last one.

## Size the checks to the environment

- **Tests after a deploy run in parallel only as far as the environment carries the load.** End-to-end tests and a dynamic security scan may run side by side; the number of parallel test workers follows the capacity of the test environment, not the runner. More workers on a small plan turn timeouts into flaky tests and failures.
- **Flaky counts are watched.** A rise in tests that pass only on retry after a pipeline change is treated as a failure of that change, and the change is reverted or the parallelism lowered.

## Measure

- **Run times are measured before and after a pipeline change,** per job, as a median over recent runs, and the change records both. A speed change is accepted on the measured result, not on the estimate.

## Who may deploy

- **Federated credentials name the person who starts the run.** The OIDC subject is customised to carry the immutable repository and owner ids and the actor id, and each production credential names one person allowed to release or roll back. A credential without the actor is removed once the actor-bound ones are proven by a real run.
