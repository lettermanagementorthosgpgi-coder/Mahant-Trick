# Troubleshooting

If the downstream workflow does not start:

- Check the upstream workflow's exact top-level `name:`.
- Ensure the downstream workflow file is on the repository's default branch.
- Confirm GitHub Actions are enabled.
- Check that the upstream workflow actually started.
- Use a supported activity type such as `requested`, `in_progress`, or `completed`.
- Inspect branch filters, job-level `if:` conditions, permissions, and concurrency.
- Inspect the downstream run's `event` field. A `push` event is not proof of `workflow_run`.
- Avoid circular chains and duplicate processing.
- Review current GitHub documentation for security restrictions and default-branch behavior.

If consuming upstream artifacts, retrieve them by the intended run ID and validate contents before use. Never execute untrusted artifacts or expose privileged secrets to untrusted upstream code.
