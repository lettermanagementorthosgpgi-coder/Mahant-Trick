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
