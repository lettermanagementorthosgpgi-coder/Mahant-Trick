# Reusable Mahant Trick templates

Use these templates when a downstream GitHub Actions workflow must start because an existing upstream workflow has started or completed.

## Choose the trigger timing

- **Wait until upstream finishes:** copy [downstream-completed.yml](../examples/downstream-completed.yml). This is the safer default for tasks that need the upstream result. It runs only when the upstream conclusion is `success` and the branch is `main`.
- **Start as soon as upstream starts:** copy [downstream-in-progress.yml](../examples/downstream-in-progress.yml). The downstream task may run while the upstream task is still working. Do not assume upstream outputs or artifacts are ready.

## Setup

1. In the upstream workflow file, note its exact top-level `name:` value. For example: `name: Instagram Reels Scheduler`.
2. In the downstream workflow file, replace `Upstream Publisher` in `workflows: [...] ` with that exact name. Matching is by workflow name, not the YAML filename.
3. Replace `main` with the intended upstream branch if it is different.
4. Copy the selected example into the downstream repository's `.github/workflows/` directory.
5. Ensure the downstream workflow file is on the downstream repository's default branch.
6. Commit the file, then run the upstream workflow normally.
7. Open Actions and inspect the downstream run. Its event must say `workflow_run`. A manual or push run does not prove the chain.

## Important cross-repository note

The `workflow_run` trigger listens for a named workflow in the **same repository**. If upstream and downstream are in different repositories, this template alone will not connect them. Use a carefully permissioned GitHub API dispatch or another explicit cross-repository mechanism instead.

## Production safety checklist

- Keep the exact upstream workflow name and branch filter correct.
- Start with the completed/success template unless there is a real need to start early.
- Do not execute scripts, binaries, or other untrusted content downloaded from upstream artifacts in a privileged downstream workflow.
- Treat artifacts and upstream-controlled values as untrusted input; validate them before use.
- Give the downstream workflow only the permissions it needs. Add permissions deliberately if a later step requires them.
- Avoid exposing secrets to untrusted pull-request code or artifacts.
- Prevent loops: do not make the downstream workflow trigger the upstream workflow again.
- Check for duplicate processing and add a concurrency/idempotency guard where the real task requires one.
- A failed direct trigger is not automatically fixed by `workflow_run`; first diagnose the event, exact workflow name, default branch, Actions settings, and permissions.

## Adaptation

Replace the placeholder `Run downstream task` step with the real action. Preserve the event verification and success/branch checks. If the downstream task needs upstream artifacts, add a separately reviewed artifact-download step and validate the files before consuming them.
