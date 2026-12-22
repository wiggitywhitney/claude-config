---
paths: ["**/*scheduler*", "**/*cloud-scheduler*", "**/*workflow-dispatch*", "**/*dispatch*.sh", "**/*.workflow.yaml", "**/workflow.yaml", "**/workflow.yml", "**/*cloud-workflows*"]
---

# Cloud Scheduler and Cloud Workflows Gotchas

What bites when a Cloud Scheduler job needs to call an external API with a secret (verified 2026-12-16).

## Don't put a secret in a Scheduler header

- **Custom headers are stored unprotected in the job spec.** No Secret Manager reference exists for `httpTarget.headers`. Anyone with `roles/viewer` can read an `Authorization: Bearer ...` value, and `gcloud scheduler jobs describe` prints it. `--oauth-*`/`--oidc-*` mint Google tokens only and override any `Authorization` header, so they can't carry a third-party token.
- **Instead, have Scheduler start a Cloud Workflows execution** with `--oauth-service-account-email` (URI `https://workflowexecutions.googleapis.com/v1/projects/P/locations/L/workflows/W/executions`, `Content-Type: application/json`). The workflow reads the secret with `googleapis.secretmanager.v1.projects.secrets.versions.accessString` and calls the external API with `http.post`. Nothing secret is stored outside Secret Manager. Free tier: 5,000 internal + 2,000 external steps/month per billing account.
- **Never pass a secret as a gcloud flag**: gcloud writes every command's flags to `~/.config/gcloud/logs`.
- **Scheduler doesn't see failures inside the workflow.** Its attempt succeeds once the execution is created, so its status and retries cover only that request. Check `gcloud workflows executions list` or alert on failed executions, and handle retries inside the workflow.

## Cloud Workflows secret hygiene

- **Call logging prints `accessString` secrets in plain text.** Deploy with `--call-log-level=log-none` (the gcloud default `none` only defers to another level, it doesn't disable logging) and send `"callLogLevel": "LOG_NONE"` in each execution request.
- **Detailed execution history records variable values**, so the secret would be visible in step entries. Deploy with `--execution-history-level=execution-history-basic`.
- **`http.post` raises `HttpError` for status >= 400.** Catch it and re-raise a message with only the status code, so the execution's error record carries no request or response details.
- A map `body` is JSON-encoded automatically; the response is `{body, code, headers}`.

## Cloud Scheduler basics

- **Paused jobs are billed.** Delete to stop charges. Free tier is 3 jobs per **billing account**, $0.10/job/31 days after; executions aren't billed, so one multi-time cron (`17 13,17,21 * * *`) is one job.
- **Body defaults to `Content-Type: application/octet-stream`.** JSON targets need `--headers=Content-Type=application/json` on create; `update http` uses `--update-headers` instead.
- **Retries default to 0.** `--max-retry-attempts` is 0–5. `attemptDeadline` for HTTP targets defaults to 3m, range 15s–30m.
- **`--location` defaults to the App Engine app's region** and can't be changed later. Pass it explicitly.
- **Time zone defaults to UTC.** Use a tz name (`America/Chicago`) to follow DST.
- **Enable the APIs first** (`cloudscheduler.googleapis.com`, `workflows.googleapis.com`, `workflowexecutions.googleapis.com`, `secretmanager.googleapis.com`), or gcloud prompts interactively and scripts hang or fail.

## Secret Manager billing

- **Disabled secret versions are billed like enabled ones** ($0.06/version/month past 6 free per billing account). Only destroying a version stops the charge, and destroy is irreversible.

## Calling GitHub `workflow_dispatch`

- Fine-grained PAT needs **Actions: write** (Contents: write is for `repository_dispatch`).
- **The success response depends on the API version.** With `X-GitHub-Api-Version: 2026-03-10` it is always 200 with `workflow_run_id`. With `2022-11-28` it is 204 with an empty body, unless the request body sets `return_run_details: true`, which returns 200 with the run details.
- Dispatch runs start within seconds; `schedule` runs have been created hours late or dropped since Aug 2026.
- To find a dispatched run's intended slot, read the run's `created_at` (`gh api repos/O/R/actions/runs/$GITHUB_RUN_ID --jq .created_at`, needs `actions: read`), not the step's clock, so a queued or re-run run keeps its slot. `created_at` is when the dispatch arrived, so a late or retried dispatch can fall outside its slot: fail on an unexpected hour, or pass the slot as a `workflow_dispatch` input. A single multi-time cron sends the same body every time, so passing the slot needs one job per slot.
