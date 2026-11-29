# Test Report: patchpoint-concurrency-fixes

## Summary
- Total: 5 | Pass: 5 | Fail: 0 | Skip: 0 | Need info: 0
- Plan: docs/testing/plans/2026-11-28-patchpoint-concurrency-fixes-test-plan.md
- Plan provenance: auto-generated
- Date: 2026-11-28
- Duration: 35s
- Accounts: registered 6 (deleted 0, left 6, manual 0)

## Issues Found

## Detailed Results

### Pass: BE-01: The dev API's database is in WAL mode, and its write paths commit
### Pass: BE-02: Endpoints that do not hash answer at once while 120 password checks queue
### Pass: BE-03: Twenty concurrent wrong passwords stop at the lockout in the single `make run` process
### Pass: BE-04: Sign-up, sign-in and a ticket through the proxy on the rebuilt API image
### Pass: BE-05: Six concurrent wrong passwords through the proxy stop at the lockout

## Loop History

| Iteration | Failing in | Now passing | Still failing | Warnings | Regressions | Dispatches |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
