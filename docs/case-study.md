# Case Study: Instagram Reels Scheduler → LinkedIn Shorts Queue Scheduler

## Project
Repository: `lettermanagementorthosgpgi-coder/jyotirling-shorts-review-dashboard`

The intended automation was to start LinkedIn processing automatically when the Instagram Reels Scheduler starts.

## Downstream configuration
```yaml
on:
  workflow_run:
    workflows: ["Instagram Reels Scheduler"]
    types: [in_progress]
```

The workflow name must exactly match the upstream workflow's top-level YAML `name:`.

## Verification standard
A downstream run starting a few seconds after an upstream run is not sufficient proof. Confirm:
1. The downstream Actions run has `event: workflow_run`.
2. Its event payload identifies the expected upstream workflow/run.
3. Its jobs complete with the intended conclusion.
4. It is not merely a push, schedule, or manual-dispatch run.

## Recorded project result
The project conversation recorded successful LinkedIn scheduler runs with event `workflow_run` following Instagram scheduler runs on 16 December 2026 (IST). Preserve the original Actions run links and run IDs alongside any public reproduction record.

This is a project case study, not a claim that GitHub's underlying event was invented by this project or that this single test guarantees identical behavior in every repository.


## Core principle: trigger only, preserve downstream work

Mahant Trick's role is to start the downstream workflow. Once started, that workflow performs its own work using its own existing code, queue, credentials, configuration, and publishing logic. The upstream workflow acts as a trigger source; it does not take over the downstream platform's processing.

### Illustrative Facebook → Instagram scenario

If a reliable Facebook scheduler is already running on the required cadence and an Instagram scheduler's independent time trigger is unreliable, the Facebook workflow could be used as the upstream trigger for the Instagram workflow through `workflow_run`. The Instagram workflow would still read its own queue and run its own publishing steps. This is an illustrative application; it is not recorded as a completed production test in this case study.

See [Core Principle](core-principle.md) for the event choices, YAML pattern, conditions, and limitations.
