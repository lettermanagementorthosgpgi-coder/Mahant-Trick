# Mahant Trick: live demo and verification

This repository includes two isolated demo workflows. They do not connect to or modify any production workflow.

## Run the demo

1. Open the repository's **Actions** tab.
2. Select **Mahant Trick Demo - Upstream**.
3. Click **Run workflow**, keep branch `main`, and start it.
4. Wait for the upstream run to finish successfully.
5. Open **Mahant Trick Demo - Downstream** in Actions.
6. Confirm a new run appears with event **workflow_run** and completes successfully.

The downstream workflow checks the upstream workflow name, successful conclusion, and `main` branch. Its log ends with:

`PASS: Mahant Trick workflow chain verified.`

## What counts as proof?

A push-triggered or manually dispatched downstream run is not proof of this technique. The downstream run must show:

- Event: `workflow_run`
- Workflow: `Mahant Trick Demo - Downstream`
- Upstream workflow: `Mahant Trick Demo - Upstream`
- Conclusion: success

## Why this demo waits for completion

The demo uses `types: [completed]` and only continues after a successful upstream run. For a real workflow that should start as soon as the upstream run begins, use `types: [in_progress]` instead, and adapt the downstream job's checks. Do not blindly use the demo's success-only condition with `in_progress`.

## Isolation and safety

- These are standalone demonstration workflows.
- They do not upload content, access social accounts, or use secrets.
- They do not change any existing Creator Studio, Shorts, Instagram, or LinkedIn workflow.
- The downstream workflow only reads GitHub event metadata and runs shell assertions.
