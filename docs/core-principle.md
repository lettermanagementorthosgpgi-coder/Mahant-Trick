# Core Principle: Trigger the Workflow, Let It Do Its Own Work

## The Mahant Trick principle

**Mahant Trick starts the downstream workflow. The downstream workflow then performs its own work using its existing code, queue, credentials, configuration, and publishing logic.**

The method is about workflow orchestration, not moving the downstream workflow's business logic into the upstream workflow.

In plain language:

1. A reliable upstream workflow runs.
2. GitHub Actions emits the selected upstream workflow event.
3. The downstream workflow listens with `workflow_run` and starts.
4. The downstream workflow checks its own queue and performs its normal tasks.

The upstream workflow does not need to perform the downstream platform's publishing work. It acts as the trigger source.

## Example: Facebook workflow triggering Instagram workflow

Suppose a Facebook scheduler is already running reliably on its intended five-minute cadence, while an Instagram scheduler's independent time trigger is unreliable.

A possible design is:

```yaml
name: Instagram Scheduler

on:
  workflow_run:
    workflows: ["Facebook Scheduler"] # exact top-level name of upstream workflow
    types: [in_progress]

jobs:
  publish-instagram:
    runs-on: ubuntu-latest
    steps:
      # Keep the Instagram scheduler's existing checkout,
      # queue processing, credentials, and publishing steps here.
      - run: echo "Instagram workflow started by its upstream workflow"
```

This is an illustrative pattern, not a record that this particular Facebook-to-Instagram chain has already been deployed or tested in production.

## Important implementation checks

- The upstream workflow must actually run on the desired cadence and be enabled.
- The `workflows` value must exactly match the upstream workflow's top-level `name:`.
- The downstream workflow must be available on the default branch for `workflow_run` triggering.
- Keep the downstream workflow's existing queue, secrets, permissions, and processing logic intact.
- `in_progress` starts the downstream workflow when the upstream run begins; `completed` waits for the upstream run to finish.
- If the downstream workflow must run only after upstream success, use `completed` and check `github.event.workflow_run.conclusion == 'success'`.
- Consider overlap, concurrency, duplicate processing, and whether every upstream run should trigger downstream work.
- A workflow event is a trigger, not a guarantee that the downstream job or external platform publication will succeed.
- GitHub's `workflow_run` event is the underlying GitHub feature. Mahant Trick is the named, documented practical method of using a reliable workflow as a trigger source for another workflow.

## What this method can and cannot do

**It can:** reduce dependence on a separate downstream schedule when a suitable upstream workflow already runs reliably; start downstream automation through a native GitHub Actions event; leave downstream processing in its own workflow.

**It cannot:** repair a broken upstream workflow, guarantee external API availability, bypass GitHub event restrictions, or automatically solve cross-repository triggering. Cross-repository designs need a separate supported dispatch/API mechanism.

## Attribution

The name and practical method are attributed in this project to Mahant Rajesh Kumar Tiwari “Ranjan”, developed in the Jyotirling Shivmath automation work. This attribution does not claim ownership of GitHub's underlying `workflow_run` feature or an independently verified worldwide first invention.
