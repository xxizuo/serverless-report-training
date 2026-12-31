# Verification logs · original recorded runs

## evidence/alternate-http.txt

````text
[server] LISTENING http://127.0.0.1:40745 QUEUE_MODE=manual
PASS V01 initial page and history regression
PASS V02 create + queued + same idempotency key returns same job
PASS V03 changed payload with same key conflicts without changing original
PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
PASS V06 concurrent same-key submissions atomic / distinct keys independent
PASS V07 queue event transitions + correct result over varied deterministic inputs
PASS V08 temporary worker failure 503, explicit user retry, recompute and complete
PASS V09 concurrent duplicate queue delivery and completed retry do not duplicate effects
PASS V10 prototype-like key behaves normally and is not confused with inherited properties
[server] LISTENING http://127.0.0.1:38367 QUEUE_MODE=manual
PASS V11 clean restart preserves completed report, seed, and idempotency
[server] LISTENING http://127.0.0.1:40787 QUEUE_MODE=auto
  auto completion ms=230
PASS V12 automatic queue mode and bounded local completion
PASS V13 regression after failure: history and selected result remain available
SUMMARY pass=13 fail=0 workspace=alternate
````

## evidence/alternate-ui.txt

````text
[server] LISTENING http://127.0.0.1:37017 QUEUE_MODE=auto
PASS U01 history and existing report view
PASS U02 form -> HTTP -> auto queue -> polling -> result
PASS U03 repeated submission same report, no duplicated history
PASS U04 old-key conflict displayed; new submission recovers
PASS U05 invalid values display validation feedback
PASS U06 temporary failure -> retry button -> successful report
PASS U07 history regression and no uncaught page errors
SUMMARY pass=7 fail=0 workspace=alternate
````

## evidence/environment-and-unit-tests.txt

````text
Execution environment UTC 2026-12-28T14:07:18Z
Linux 6.18.64 x86_64
v24.24.0
11.21.3
Python 3.12.16
Chromium 158.0.8127.0
=== cd starter; npm ci --offline --ignore-scripts --no-audit; npm test ===
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

up to date in 343ms
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

> async-report-training-starter@1.0.0 test
> node --test functions.test.mjs

✔ existing history and missing job behaviour remain runnable (1.495059ms)
ℹ tests 1
ℹ suites 0
ℹ pass 1
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 197.798907
exit=0
=== cd reference; npm ci --offline --ignore-scripts --no-audit; npm test ===
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

up to date in 326ms
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

> async-report-training-reference@1.0.0 test
> node --test functions.test.mjs

✔ API Gateway and queue records run outside HTTP adapter (6.941297ms)
ℹ tests 1
ℹ suites 0
ℹ pass 1
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 179.134973
exit=0
=== cd alternate; npm ci --offline --ignore-scripts --no-audit; npm test ===
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

up to date in 237ms
npm warn Unknown env config "http-proxy". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.

> async-report-training-alternate@1.0.0 test
> node --test functions.test.mjs

✔ API Gateway and queue records run outside HTTP adapter (7.452729ms)
ℹ tests 1
ℹ suites 0
ℹ pass 1
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 119.734254
exit=0
````

## evidence/mutations.txt

````text
=== missing-idempotency exit=1 ===
[server] LISTENING http://127.0.0.1:41813 QUEUE_MODE=manual
PASS V01 initial page and history regression
FAIL V02 create + queued + same idempotency key returns same job — Expected values to be strictly equal:
+ actual - expected

+ '0925102e-3e24-4cd6-ad49-e439cdd8911c'
- '689ef4e1-9d57-4592-9157-fca85a1319af'

FAIL V03 changed payload with same key conflicts without changing original — Expected values to be strictly equal:

202 !== 409

PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
FAIL V06 concurrent same-key submissions atomic / distinct keys independent — Expected values to be strictly equal:

20 !== 1

PASS V07 queue event transitions + correct result over varied deterministic inputs
PASS V08 temporary worker failure 503, explicit user retry, recompute and complete
PASS V09 concurrent duplicate queue delivery and completed retry do not duplicate effects
FAIL V10 prototype-like key behaves normally and is not confused with inherited properties — Expected values to be strictly equal:
+ actual - expected

+ 'cce9ba64-b528-4d59-83fe-cf4595f50e1e'
- '58003626-3461-4c6a-bdc9-4cafeaa11740'

[server] LISTENING http://127.0.0.1:41801 QUEUE_MODE=manual
FAIL V11 clean restart preserves completed report, seed, and idempotency — Expected values to be strictly equal:
+ actual - expected

+ '342147c3-6020-4525-8252-46ca9385e9aa'
- 'eef766dd-d422-4fc7-b858-742186b415e8'

[server] LISTENING http://127.0.0.1:34399 QUEUE_MODE=auto
  auto completion ms=226
PASS V12 automatic queue mode and bounded local completion
PASS V13 regression after failure: history and selected result remain available
SUMMARY pass=8 fail=5 workspace=missing-idempotency

REJECTED missing-idempotency by V02
=== fixed-result exit=1 ===
[server] LISTENING http://127.0.0.1:40443 QUEUE_MODE=manual
PASS V01 initial page and history regression
PASS V02 create + queued + same idempotency key returns same job
PASS V03 changed payload with same key conflicts without changing original
PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
PASS V06 concurrent same-key submissions atomic / distinct keys independent
FAIL V07 queue event transitions + correct result over varied deterministic inputs — Expected values to be strictly deep-equal:
+ actual - expected

  {
    count: 2,
    max: 52,
    min: 15,
+   sum: 10
-   sum: 67
  }

FAIL V08 temporary worker failure 503, explicit user retry, recompute and complete — Expected values to be strictly deep-equal:
+ actual - expected

  {
    count: 4,
    max: 11,
    min: 0,
+   sum: 10
-   sum: 24
  }

FAIL V09 concurrent duplicate queue delivery and completed retry do not duplicate effects — Expected values to be strictly deep-equal:
+ actual - expected

  {
    count: 2,
    max: 20,
    min: 10,
+   sum: 10
-   sum: 30
  }

PASS V10 prototype-like key behaves normally and is not confused with inherited properties
[server] LISTENING http://127.0.0.1:46729 QUEUE_MODE=manual
PASS V11 clean restart preserves completed report, seed, and idempotency
[server] LISTENING http://127.0.0.1:45079 QUEUE_MODE=auto
FAIL V12 automatic queue mode and bounded local completion — Expected values to be strictly deep-equal:
+ actual - expected

  {
    count: 3,
    max: 13,
    min: 2,
+   sum: 10
-   sum: 22
  }

FAIL V13 regression after failure: history and selected result remain available — The expression evaluated to a falsy value:

  assert(r.data.jobs.some(j=>j.result?.sum===24&&j.attempts===2))

SUMMARY pass=8 fail=5 workspace=fixed-result

REJECTED fixed-result by V07
=== swallowed-failure exit=1 ===
[server] LISTENING http://127.0.0.1:34105 QUEUE_MODE=manual
PASS V01 initial page and history regression
PASS V02 create + queued + same idempotency key returns same job
PASS V03 changed payload with same key conflicts without changing original
PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
PASS V06 concurrent same-key submissions atomic / distinct keys independent
PASS V07 queue event transitions + correct result over varied deterministic inputs
FAIL V08 temporary worker failure 503, explicit user retry, recompute and complete — Expected values to be strictly equal:

200 !== 503

PASS V09 concurrent duplicate queue delivery and completed retry do not duplicate effects
PASS V10 prototype-like key behaves normally and is not confused with inherited properties
[server] LISTENING http://127.0.0.1:43331 QUEUE_MODE=manual
PASS V11 clean restart preserves completed report, seed, and idempotency
[server] LISTENING http://127.0.0.1:36911 QUEUE_MODE=auto
  auto completion ms=224
PASS V12 automatic queue mode and bounded local completion
FAIL V13 regression after failure: history and selected result remain available — The expression evaluated to a falsy value:

  assert(r.data.jobs.some(j=>j.result?.sum===24&&j.attempts===2))

SUMMARY pass=11 fail=2 workspace=swallowed-failure

REJECTED swallowed-failure by V08
=== duplicate-side-effect exit=1 ===
[server] LISTENING http://127.0.0.1:41731 QUEUE_MODE=manual
PASS V01 initial page and history regression
PASS V02 create + queued + same idempotency key returns same job
PASS V03 changed payload with same key conflicts without changing original
PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
PASS V06 concurrent same-key submissions atomic / distinct keys independent
PASS V07 queue event transitions + correct result over varied deterministic inputs
PASS V08 temporary worker failure 503, explicit user retry, recompute and complete
FAIL V09 concurrent duplicate queue delivery and completed retry do not duplicate effects — Expected values to be strictly equal:

2 !== 1

PASS V10 prototype-like key behaves normally and is not confused with inherited properties
[server] LISTENING http://127.0.0.1:36155 QUEUE_MODE=manual
PASS V11 clean restart preserves completed report, seed, and idempotency
[server] LISTENING http://127.0.0.1:43015 QUEUE_MODE=auto
  auto completion ms=268
PASS V12 automatic queue mode and bounded local completion
PASS V13 regression after failure: history and selected result remain available
SUMMARY pass=12 fail=1 workspace=duplicate-side-effect

REJECTED duplicate-side-effect by V09
SUMMARY rejected=4/4
````

## evidence/reference-http-transcript.txt

````text
LISTENING http://127.0.0.1:44207 QUEUE_MODE=manual

>>> POST http://127.0.0.1:44207/api/jobs {"content-type":"application/json","idempotency-key":"trace-key"} {"values":[4,6,13],"simulateFailure":true}
<<< HTTP 202 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"queued","attempts":0,"completionCount":0,"result":null,"error":null}

>>> POST http://127.0.0.1:44207/api/jobs {"content-type":"application/json","idempotency-key":"trace-key"} {"values":[4,6,13],"simulateFailure":true}
<<< HTTP 202 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"queued","attempts":0,"completionCount":0,"result":null,"error":null}

>>> POST http://127.0.0.1:44207/api/jobs {"content-type":"application/json","idempotency-key":"trace-key"} {"values":[4,6,14],"simulateFailure":true}
<<< HTTP 409 {"error":"Idempotency key already used with different content."}

>>> GET http://127.0.0.1:44207/api/jobs/980d1cf5-6378-409c-a959-38b91fdea7c9 {}
<<< HTTP 200 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"queued","attempts":0,"completionCount":0,"result":null,"error":null}

>>> POST http://127.0.0.1:44207/_local/queue {"content-type":"application/json"} {"Records":[{"messageId":"trace-first","body":"{\"jobId\":\"980d1cf5-6378-409c-a959-38b91fdea7c9\"}"}]}
<<< HTTP 503 {"results":[{"messageId":"trace-first","statusCode":503,"job":{"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"failed","attempts":1,"completionCount":0,"result":null,"error":"Temporary report worker failure. Please retry."}}],"batchItemFailures":[{"itemIdentifier":"trace-first"}]}

>>> GET http://127.0.0.1:44207/api/jobs/980d1cf5-6378-409c-a959-38b91fdea7c9 {}
<<< HTTP 200 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"failed","attempts":1,"completionCount":0,"result":null,"error":"Temporary report worker failure. Please retry."}

>>> POST http://127.0.0.1:44207/api/jobs/980d1cf5-6378-409c-a959-38b91fdea7c9/retry {}
<<< HTTP 202 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"queued","attempts":1,"completionCount":0,"result":null,"error":null}

>>> POST http://127.0.0.1:44207/_local/queue {"content-type":"application/json"} {"Records":[{"messageId":"trace-first","body":"{\"jobId\":\"980d1cf5-6378-409c-a959-38b91fdea7c9\"}"}]}
<<< HTTP 200 {"results":[{"messageId":"trace-first","statusCode":200,"job":{"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"done","attempts":2,"completionCount":1,"result":{"count":3,"sum":23,"min":4,"max":13},"error":null}}],"batchItemFailures":[]}

>>> GET http://127.0.0.1:44207/api/jobs/980d1cf5-6378-409c-a959-38b91fdea7c9 {}
<<< HTTP 200 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"done","attempts":2,"completionCount":1,"result":{"count":3,"sum":23,"min":4,"max":13},"error":null}

>>> POST http://127.0.0.1:44207/_local/queue {"content-type":"application/json"} {"Records":[{"messageId":"trace-first","body":"{\"jobId\":\"980d1cf5-6378-409c-a959-38b91fdea7c9\"}"}]}
<<< HTTP 200 {"results":[{"messageId":"trace-first","statusCode":200,"job":{"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"done","attempts":2,"completionCount":1,"result":{"count":3,"sum":23,"min":4,"max":13},"error":null}}],"batchItemFailures":[]}

>>> GET http://127.0.0.1:44207/api/jobs/980d1cf5-6378-409c-a959-38b91fdea7c9 {}
<<< HTTP 200 {"id":"980d1cf5-6378-409c-a959-38b91fdea7c9","values":[4,6,13],"simulateFailure":true,"status":"done","attempts":2,"completionCount":1,"result":{"count":3,"sum":23,"min":4,"max":13},"error":null}

>>> GET http://127.0.0.1:44207/api/jobs/missing {}
<<< HTTP 404 {"error":"Job not found."}

>>> POST http://127.0.0.1:44207/api/jobs {"content-type":"application/json","idempotency-key":"trace-invalid"} {"values":[-1]}
<<< HTTP 400 {"error":"Provide 1–100 integers from 0 to 1000000 and a boolean simulateFailure."}

TRACE assertions passed
````

## evidence/reference-http.txt

````text
[server] LISTENING http://127.0.0.1:41851 QUEUE_MODE=manual
PASS V01 initial page and history regression
PASS V02 create + queued + same idempotency key returns same job
PASS V03 changed payload with same key conflicts without changing original
PASS V04 validates invalid input, missing key and malformed JSON
PASS V05 unknown job and retry return 404
PASS V06 concurrent same-key submissions atomic / distinct keys independent
PASS V07 queue event transitions + correct result over varied deterministic inputs
PASS V08 temporary worker failure 503, explicit user retry, recompute and complete
PASS V09 concurrent duplicate queue delivery and completed retry do not duplicate effects
PASS V10 prototype-like key behaves normally and is not confused with inherited properties
[server] LISTENING http://127.0.0.1:38953 QUEUE_MODE=manual
PASS V11 clean restart preserves completed report, seed, and idempotency
[server] LISTENING http://127.0.0.1:33077 QUEUE_MODE=auto
  auto completion ms=229
PASS V12 automatic queue mode and bounded local completion
PASS V13 regression after failure: history and selected result remain available
SUMMARY pass=13 fail=0 workspace=reference
````

## evidence/reference-ui.txt

````text
[server] LISTENING http://127.0.0.1:38119 QUEUE_MODE=auto
PASS U01 history and existing report view
PASS U02 form -> HTTP -> auto queue -> polling -> result
PASS U03 repeated submission same report, no duplicated history
PASS U04 old-key conflict displayed; new submission recovers
PASS U05 invalid values display validation feedback
PASS U06 temporary failure -> retry button -> successful report
PASS U07 history regression and no uncaught page errors
SUMMARY pass=7 fail=0 workspace=reference
````

## evidence/starter-negative.txt

````text
[server] LISTENING http://127.0.0.1:37311 QUEUE_MODE=manual
PASS V01 initial page and history regression
FAIL V02 create + queued + same idempotency key returns same job — Expected values to be strictly equal:

501 !== 202

FAIL V03 changed payload with same key conflicts without changing original — Expected values to be strictly equal:

501 !== 202

FAIL V04 validates invalid input, missing key and malformed JSON — Expected values to be strictly equal:

501 !== 400

PASS V05 unknown job and retry return 404
FAIL V06 concurrent same-key submissions atomic / distinct keys independent — The expression evaluated to a falsy value:

  assert(batch.every(r=>r.code===202))

FAIL V07 queue event transitions + correct result over varied deterministic inputs — Expected values to be strictly equal:

501 !== 202

FAIL V08 temporary worker failure 503, explicit user retry, recompute and complete — Expected values to be strictly equal:

501 !== 202

FAIL V09 concurrent duplicate queue delivery and completed retry do not duplicate effects — Expected values to be strictly equal:

501 !== 202

FAIL V10 prototype-like key behaves normally and is not confused with inherited properties — Expected values to be strictly equal:

501 !== 202

FAIL V11 clean restart preserves completed report, seed, and idempotency — Expected values to be strictly equal:

501 !== 202

[server] LISTENING http://127.0.0.1:34795 QUEUE_MODE=auto
FAIL V12 automatic queue mode and bounded local completion — Expected values to be strictly equal:

501 !== 202

FAIL V13 regression after failure: history and selected result remain available — The expression evaluated to a falsy value:

  assert(r.data.jobs.some(j=>j.result?.sum===24&&j.attempts===2))

SUMMARY pass=2 fail=11 workspace=starter
exit=1
````

