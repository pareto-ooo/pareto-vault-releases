---
id: environment-rollout
scope: scoped
severity: warning
audience: all
applies-to:
  - "**/*.tf"
  - "**/*.hcl"
  - "**/*.yml"
  - "**/*.yaml"
schemaVersion: 1
---

# Infrastructure standards: Environment rollout

In which order a workload's environments are built, and when production is built. Sizing per environment stays in `sizing`; promotion between environments stays in `release`.

## Test first, end to end

- **The first non-production environment is built first and completely.** Infrastructure as code, sign-in, the pipeline and a deploy on every merge run there from the first phase, so every later change is proven in a real environment.
- **Production is code from day one, but is built close to go-live.** Its infrastructure is defined next to the test environment's and validated by plan in the pipeline. It is created when the release path has to be proven: a rehearsal release a few weeks before go-live, or the first release that carries users. Before that, an idle production adds cost and proves nothing a test environment and the rehearsal do not.
- **The rehearsal release is a full release.** It runs the real release pipeline and gates and the after-release checks (backups, availability tests, sign-in, alerts, the emergency account), early enough that what it finds is fixed before users arrive.

## Lead time

- **Admin steps with lead time start early.** Identity registrations, role requests, mailbox scoping and other steps that a person with admin rights runs outside the pipeline are done for the test environment in the first phase and written down as a runbook for production, so building production waits for no one.

## An idle production

- **A production built before it is needed can be paused.** What costs money is deleted: the plan and apps, databases, registries, private endpoints, availability tests and alert rules. What is free or awkward to recreate stays: the resource group with the pipeline's role assignments, managed identities, a key vault with purge protection, storage, the network and monitoring. The next release recreates the rest.
- **DNS goes first.** Records pointing at the deleted apps are removed before the apps, or anyone can claim those names and serve on the domain.
- **No release while paused,** because a release rebuilds production. The pause and the way back are a runbook.

## Cost of non-production

- **A serverless database pauses only when nothing touches it.** A pipeline that deploys and tests on every merge and a background job worker keep it awake; for such a test environment the smallest fixed tier is cheaper.
