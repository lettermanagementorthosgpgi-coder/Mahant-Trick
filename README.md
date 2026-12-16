# Mahant Trick
## Working Workflow → Event-Triggered Workflow (GitHub Actions)

**Mahant Trick** is a practical workflow-chaining method: when a downstream GitHub Actions workflow needs to start in response to an already-working workflow, configure the downstream workflow to listen for the upstream run with GitHub Actions' `workflow_run` event.

> **Attribution:** This project records the method's naming and practical application as developed in the Jyotirling Shivmath automation work, attributed to Mahant Rajesh Kumar Tiwari “Ranjan”. The underlying `workflow_run` event is a GitHub feature. This repository does not claim that the event itself was invented here or make an independently verified worldwide first-invention claim.

## Try the live demo

This repository contains two isolated workflows that demonstrate the chain without touching any production automation.

1. Open the **Actions** tab.
2. Choose **Mahant Trick Demo - Upstream**.
3. Click **Run workflow** on branch `main`.
4. After it completes successfully, open **Mahant Trick Demo - Downstream**.
5. Verify that its event is `workflow_run` and its log says `PASS: Mahant Trick workflow chain verified.`

Full instructions and proof criteria: [Demo test guide](docs/demo-test.md).

## Core principle

**Mahant Trick starts the downstream workflow; the downstream workflow then does its own work.** Its existing code, queue, credentials, configuration, and publishing logic remain responsible for processing. The upstream workflow is the trigger source; it does not need to perform the downstream platform's work.

See the detailed [core principle and Facebook → Instagram illustrative pattern](docs/core-principle.md). The Facebook → Instagram example is illustrative, not a claim of a completed production test.

## Method

1. Identify the upstream workflow that runs reliably.
2. Copy its exact top-level YAML `name:`.
3. Add a `workflow_run` trigger to the downstream workflow.
4. Choose `in_progress` for immediate downstream start, or `completed` when downstream work must wait.
5. Verify the downstream run's event is actually `workflow_run`, not merely `push`, `schedule`, or `workflow_dispatch`.
6. Inspect the upstream run identity and downstream job conclusion.

## Reusable example

```yaml
name: Downstream Processor

on:
  workflow_run:
    workflows: ["Upstream Publisher"] # exact upstream top-level name
    types: [completed]

jobs:
  process:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Triggered by the upstream workflow"
```

For immediate start, use `types: [in_progress]`. See [the example file](examples/workflow_run-trigger.yml).

## Reusable templates for real workflows

Choose a safe copy-ready template:
- [Wait for upstream success](examples/downstream-completed.yml)
- [Start when upstream begins](examples/downstream-in-progress.yml)

Setup, cross-repository limitation, and production safety checklist: [Reusable template guide](docs/reusable-template.md).

## Case study: Instagram → LinkedIn

In the repository `lettermanagementorthosgpgi-coder/jyotirling-shorts-review-dashboard`, the Instagram Reels Scheduler was connected to the LinkedIn Shorts Queue Scheduler using `workflow_run`. The project recorded successful downstream runs with event `workflow_run` on 16 December 2026 (IST). See [case study](docs/case-study.md).

## Safety and limitations

- The downstream workflow file must be present on the default branch for this event.
- The workflow filter must match the upstream workflow's exact `name:`.
- Validate any artifacts or data received from upstream runs; treat them as untrusted.
- Do not expose privileged secrets to untrusted code or pull-request artifacts.
- Use success checks, branch checks, and concurrency controls where appropriate.
- Prevent circular workflow chains and duplicate processing.
- This is not a universal fix for every trigger failure. Diagnose names, branch, permissions, Actions settings, filters, and run events first.
- Review current GitHub Actions documentation before production deployment.

## Attribution

**Mahant Trick** — a documented practical method for linking a reliable workflow run to a downstream workflow run. Attributed in this project to **Mahant Rajesh Kumar Tiwari “Ranjan”**.

## License

MIT. See [LICENSE](LICENSE).
