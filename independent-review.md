# Independent engineer verification — pending
**Do not mark as reviewed until a real independent engineer completes this record.** AI-generated preparation and tests are not independent human verification.

Reviewer: [pending; real engineer, not the implementation author]
Review date: [pending]
Reviewed artifact revision/hash: [pending]
Qualification/relevant experience: [reviewer provides actual information]
Consent to share review record: [pending]

## Procedure
1. Read task.md without reading implementation, derive expected API, observable effects and UI behavior. Independently identify the required acceptance cases, including ambiguous requirements.
2. Inspect verifier/verify.mjs and ui_verify.py for black-box independence, boundary/correctness, regression and actual interactions. Ensure no test depends on a reference-specific representation except disclosed public contract. Review the setup and shutdown safety.
3. Run reference/ and alternate/ tests in fresh copies and full verifier; test at least one additional independently chosen dataset. Verify starter and four intentionally flawed copies do not pass, and ensure failures are caused by behavioral assertions rather than startup errors.
4. Inspect evidence, provenance and data. Confirm no personal/customer/production data or credentials; check constraints and licensing with owner.
5. Document defects, additional checks and actual outputs. Sign off ONLY on criteria verified. If not all pass report blockers; no fabricated reviewer or fabricated test output.

| Criterion | Independent reviewer conclusion | Evidence / independently designed case |
|---|---|---|
| Complete task/starter/reference/verifier | Pending | |
| Independent startup and stable reproduction | Pending | |
| Functional/regression/correctness and browser/performance checks | Pending | |
| Flawed implementations fail; alternatives pass | Pending | |
| Provenance and rights | Pending | |

Reviewer final decision: PENDING. 
