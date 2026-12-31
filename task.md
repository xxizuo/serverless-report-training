# Interface integration exercise — asynchronous report generation and retry

## Scenario
A fictional internal reporting workbench accepts small batches of nonnegative integers and generates aggregate results asynchronously. The existing page can read and display a sample historical report but the new report workflow is incomplete. Extend the supplied workspace: do not replace the workbench with a mock or use a third-party service.

This is a medium-difficulty full-stack Serverless integration exercise. A local Node adapter supplies API Gateway-style requests and queue events to independent function handlers; a single local process and file-backed store stand in for cloud services. No cloud credentials, subscriptions, database server or internet access are needed to run the exercise. All example values are synthetic.

## Starting state
Run `cd starter && npm ci --offline --ignore-scripts --no-audit && npm start` (Node.js 22 or newer; actual validation uses Node 24). Open http://127.0.0.1:4173 in a browser. History shows seed-001, total 16, and View works. New-report submission, processing, retries and status polling are deliberately unfinished. Baseline test `npm test` checks the existing read APIs.

### Round 1 — initial user story
As a report operator, I want to enter 1–100 numbers and submit an asynchronous job. I expect immediate HTTP acceptance, a stable job ID, visible status (queued/running/done), and a summary after processing. Invalid input must be refused without introducing jobs. Keep the existing history and View behavior.

### Round 2 — follow-up feedback
A double-click or ambiguous network retry created duplicate reports; a worker can also receive the same event repeatedly or temporarily fail. Introduce explicit idempotency keys, reject conflicting content, provide visible error feedback and a Retry action for failed jobs; it must use the existing job ID. Restart should retain completed reports and their idempotency keys. Preserve Round 1 behavior and history.

## API contract
All response bodies are JSON. Except where noted, errors contain a nonempty `error` message. Status values are `queued`, `running`, `done`, `failed`. Jobs expose fields `id, values, simulateFailure, status, attempts, completionCount, result, error`. IDs are unique strings; `result` is null until successful completion, then `{count,sum,min,max}`; `error` is null except for a failed attempt. `attempts` is the count of claims, and `completionCount` counts successful processing side effects (exactly 1 for completed jobs).

| Endpoint | Request | Response |
|---|---|---|
| POST /api/jobs | Header Idempotency-Key, JSON {values:[2,3,5],simulateFailure:false} | 202 with queued job; same key and equivalent validated payload returns identical job ID and current state; changed content gives 409 |
| GET /api/jobs | None | 200 {jobs:[...]} including seed-001 |
| GET /api/jobs/:id | None | 200 job or 404 missing |
| POST /api/jobs/:id/retry | None | 202 same job; failed transitions to queued, otherwise no duplicate scheduling/effects; 404 missing |

Keys are 1–100 ASCII letters, digits, underscores or hyphens. Values are 1–100 integers in [0,1,000,000]. simulateFailure is optional boolean defaulting false. Reject invalid values, keys and malformed JSON with 400. Extra keys are not business fields; only normalized values and failure flag determine idempotency. 
The worker receives a queue event `{Records:[{messageId:"m",body:"{\"jobId\":\"...\"}"}]}`. A queued job is claimed once; processing updates the summary and increments successful completion count once; duplicate deliveries do not process a running, failed or done job. When simulateFailure is true, the first attempt fails transiently; local queue endpoint returns 503 and record is listed in batchItemFailures. Explicit retry succeeds. Queue deliveries may arrive concurrently. For local verifier only, `QUEUE_MODE=manual` exposes POST /_local/queue for deterministic queue events; normal mode automatically enqueues and processes jobs and does not expose this endpoint. No real cloud deployment is intended. File-backed state is single-process; production distributed transactional consistency is outside the exercise.

## UI behavior
The provided HTML includes a report form, repeat-last-submit button, selected report detail, status/error and Retry controls, and history. Wire actual API requests; display current ID and status, poll until terminal, display correct result or failure, enable Retry only for failed job, refresh history. Enter invalid input and display feedback. Repeat a submitted key unchanged returns same Job ID; editing payload then clicking Repeat demonstrates 409. New submission with a new key creates another job. No hardcoded job IDs or totals. UI controls should remain usable and avoid stale polling overwriting a newer selection.

## Acceptance mapping
| Area | Verifier |
|---|---|
| Existing page/history and read routes | V01,V05,V13,U01,U07 |
| Create, validation, idempotency & conflict | V02–V06,V10,U02–U05 |
| Real queue event, varied input and correct results | V07,V12,U02 |
| Temporary failure, retry and duplicate consumption | V08,V09,U06 |
| Persistence and bounded local completion | V11,V12 |
| Multiple valid solutions | Same verifier against reference and alternate |
| Incomplete / fixed output / ignored failure / duplicate execution | mutation suite; starter must not pass full verifier |

## Deliverable and constraints
Submit modified workspace, a brief implementation note, and the exact verification commands/output. Verifier evaluates HTTP and browser-observable behavior, not internal implementation identities. Starter must remain runnable and original history should work before/after changes. Do not remove tests or implement behavior only for sample values. Source and rights manifest accompanies the package. An actual independent engineer must design or review the verifier and record their conclusions; automated self-tests are not a substitute.
