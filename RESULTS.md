# Actual verification record (independent engineer review pending)

The reference, starter and alternate were copied into a fresh temporary workspace. All installation and unit test commands completed with exit 0. See environment-and-unit-tests.txt (Node 24.24.0, npm 11.21.3, Python 3.12.16, Chromium 158.0.8127.0, Linux x86_64). No application package download was required. Standard Playwright browser download was blocked; an isolated MIT-licensed package provided a compatible Chromium binary for actual browser tests. No browser binary or package is included.

| Check | Reference | Alternate |
|---|---:|---:|
| Function invocation tests (API Gateway-shaped, queue event) | 1/1 | 1/1 |
| Black-box HTTP, asynchronous state, concurrency, failure, persistence, regression | 13/13 | 13/13 |
| Actual Chromium browser workflow | 7/7 | 7/7 |

- Starter: baseline history function test 1/1; full behavioral verifier **2 passed / 11 failed**, exit 1, as intended. It starts but leaves new functionality to implement.
- Four deliberate flawed implementations: all 4 rejected by specified behavioral checks; complete original output is in mutations.txt. Not simply startup failures.
- Both correct implementations passed identical verifier and browser scripts. Local auto-completion was measured at 229 ms and 230 ms in the fresh-copy HTTP run; this is only a small local integration check, not a production performance SLA.
- reference-http-transcript.txt: real POST/GET and queue request/response JSON, including 202, repeat same ID, 409, 503, failed, retry, correct sum 23, duplicate queue no effect, 404 and 400; run with `node verifier/trace.mjs reference`.
- reference-ui.png and alternate-ui.png: actual browser screenshots after a transient failure and successful retry, with synthetic IDs/data only.
- Independent engineer review and final source authorization are **pending**. No external posting/submission or acceptance has taken place.

Commands (from root):
```sh
(cd starter && npm ci --offline --ignore-scripts --no-audit && npm test)
(cd reference && npm ci --offline --ignore-scripts --no-audit && npm test)
(cd alternate && npm ci --offline --ignore-scripts --no-audit && npm test)
node verifier/verify.mjs reference
node verifier/verify.mjs alternate
CHROMIUM_PATH=/path/to/chromium python verifier/ui_verify.py reference
CHROMIUM_PATH=/path/to/chromium python verifier/ui_verify.py alternate
node verifier/verify.mjs starter   # intentionally exits 1
node verifier/mutations.mjs reference
node verifier/trace.mjs reference
```
