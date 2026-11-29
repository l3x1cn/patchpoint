# Test Report: patchpoint-final

## Summary
- Total: 27 | Pass: 27 | Fail: 0 | Skip: 0 | Need info: 0
- Baseline before the fixes of this delivery: Total: 27 | Pass: 23 | Fail: 4 (BE-05, BE-06, OPS-05, OPS-15) | Skip: 0 | Need info: 0
- Probes: Confirmed 9 | Not confirmed 0 | Partially confirmed 0
- Plan: docs/testing/plans/2026-11-27-patchpoint-final-test-plan.md (32 scenarios: FE-01..06, BE-01..08, OPS-01..18; remark matrix R1.1..R3.10)
- Plan provenance: hand-written; executed by hand (curl, sqlite3, openssl, docker, gh, Chromium through a throw-away CDP driver), not by the `/qa:run` engine, so there is no loop-state file and no `responses/` directory
- Date: 2026-11-27 (baseline gates, development API, browser and stack runs) and 2026-11-28 (FE-06 re-run, resilience, repository, Ansible, fixes, re-test, CI)
- Duration: about 2 h 37 min of active time in two sessions, 23:40–01:01 (81 min) and about 08:10–09:26 (76 min, from the machine boot at 08:09), within 9 h 46 min of wall clock from the plan commit (2026-11-27 23:40) to the CI record commit (2026-11-28 09:26); the overnight gap (01:01 to about 08:10, with a machine reboot between 01:54 and 08:09) is not counted in the active time. The first session ran the baseline, the second ran the fix tasks, the re-test and the CI run
- Accounts: registered 260 (deleted 0, left 260, manual 0); every account was created in a database or volume that was deleted after the tests (throw-away `$RUN` databases of the development instances and the `patchpoint-final` stack volume removed with `docker compose down -v`). The count comes from the registration steps in the evidence: 90 in the baseline of the development API, 4 in the browser and stack run, 40 in the load run, 126 in the re-test. Seeded demo accounts and accounts created by the unit tests and by `make stack-smoke` are not counted.

The counts above are for scenarios of kind `contract`, after the fixes where a scenario was repeated; the four baseline failures are repeated in the baseline line. Scenarios OPS-08, OPS-11, OPS-14 and OPS-16 are of mixed kind: their heading in Detailed Results carries the contract verdict, the evidence line also states the probe verdict, the contract verdict is counted on the `Total` line and the probe verdict on the `Probes` line (9 probe verdicts: BE-07, BE-08, OPS-07, OPS-08, OPS-11, OPS-12, OPS-13, OPS-14, OPS-16). For repeated scenarios the heading carries the verdict after the fixes and the evidence line also states the baseline verdict.

Evidence directory: `docs/testing/evidence/2026-11-27-patchpoint-final/`; file names below are relative to it.

## Issues Found

### [CRITICAL] QA-001: Login and registration return 500 and stall the API while an external SQLite read transaction is open

**Status:** ✅ Fixed (2026-11-28)

**ID:** QA-001
**Location:** `backend/app/database.py:158` (baseline tree `8f35498`: `conn.commit()` in `transaction`)
**Category:** Testing

**Problem:**
- Expected: The login returns 401 in < 1.0 s (backend/app/routers/auth.py:139). Every health request returns 200 in < 1.0 s (backend/app/routers/health.py:10). The registration returns 201 in < 1.0 s (backend/app/routers/auth.py:45). The API log has no `internal_error` (backend/app/main.py:26).
- Actual: with an external reader holding `BEGIN` + `SELECT` on a database in `journal_mode` `delete`, the wrong-password login returned 500 after 5.01 s and the registration returned 500 after 5.04 s; every health request stalled (4.51 s at t=1.5 down to 0.50 s at t=5.5); 3 `internal_error` lines (`DatabaseError`, `sql` `COMMIT`) and 3 `sqlite3.OperationalError: database is locked`, raised by `conn.commit()` in `transaction`. Control without the reader: 401 in 0.039 s.
- Refutation: re-verified: yes (run twice, with the login in the foreground and in the background: 500 after 5.01 s and 5.009 s); env: instance dev; evidence: `be-dev-api.txt`

**Impact:**
Any process that reads the database file for longer than the busy timeout (a backup, a sqlite3 session, a report) makes the commit wait on the event-loop thread, turns login and registration into 500 responses and delays every other request.

**Remediation:**
Fixed by commit `b4f78c2` `fix(backend): enable SQLite WAL so external readers do not block API writes`. After the fix `PRAGMA journal_mode` reads `wal`, the longest request in the same scenario took 0.042 s and the log has no `internal_error` (`retest.txt`, `## BE-05`).

**Scenario:** BE-05 — API write during an external SQLite read transaction
**Response:** `500` with `detail="Internal server error"` (login and registration)

### [HIGH] QA-002: `WEB_CONCURRENCY=4` starts four uvicorn worker processes, so the single-process guarantee behind the login lockout is not enforced

**Status:** ✅ Fixed (2026-11-28)

**ID:** QA-002
**Location:** `Makefile:22` (baseline tree `8f35498`: `uvicorn app.main:app … --no-proxy-headers`, no `--workers`)
**Category:** Testing

**Problem:**
- Expected: Exactly 1 server process (Makefile:22). 5×401 and 15×429 (backend/app/routers/auth.py:94, backend/app/routers/auth.py:139). The count is 5 (backend/app/routers/auth.py:108). 40×201, with no status ≥ 500 or `000` (backend/app/routers/auth.py:45).
- Actual: the `workers` instance (`WEB_CONCURRENCY=4`) logged one `Started parent process` and 4 `Started server process` lines (the parent has `multiprocessing` spawn children in `ps`). The functional expectations held: 5×401 + 15×429, `login_failures` count 5, 40×201 with none ≥ 500; three more rounds of 20 parallel guesses gave the same 5×401 + 15×429 and count 5, so the race between the count read and the failure write was not observed.
- Refutation: re-verified: yes (the process count was read from the log and from `ps`, and the 4 `Started server process` lines were counted again at the end of the run); env: instance workers; evidence: `be-dev-api.txt`

**Impact:**
Severity HIGH under the plan's rule "a lost guarantee": no 5xx or crash occurred and the lockout counts were correct in every observed wave, but the process-count guarantee that the lockout logic relies on (one event loop interleaving the count read at `auth.py:94` and the failure write at `auth.py:108`) was not enforced. [INFERENCE: with several processes the limit of 5 guesses can be exceeded without any error; the plan names this race as a known risk and the runs did not observe it.]

**Remediation:**
Fixed by commit `054bab4` `fix: pin the API to one uvicorn worker regardless of WEB_CONCURRENCY`. After the fix the `workers` instance logs 1 `Started server process`, has no child process, and the wave of 20 wrong logins still gives 5×401 + 15×429 with count 5 (`retest.txt`, `## BE-06`).

**Scenario:** BE-06 — Several processes (`WEB_CONCURRENCY=4`) versus the lockout
**Response:** `5×401 "Invalid username or password"` and `15×429 "Too many failed login attempts. Try again later."` (functional expectations held; the failure is the process count)

### [CRITICAL] QA-003: 40 parallel logins get the API process OOM-killed

**Status:** ✅ Fixed (2026-11-28)

**ID:** QA-003
**Location:** `backend/app/security.py:11` (baseline tree `8f35498`: `PasswordHasher()` defaults, 64 MiB per hash)
**Category:** Testing

**Problem:**
- Expected: 40×201 for the registrations (backend/app/routers/auth.py:45). 40×200 for the logins, with no `000` and no status ≥ 500 (backend/app/routers/auth.py:87, backend/app/routers/auth.py:127). `false <RC0> running` (compose.yaml:20, compose.yaml:44). The highest sampled memory is < 1GiB (compose.yaml:44; `mem_limit: 1g`).
- Actual: registrations 40×201; of 40 parallel logins 12 returned 200 and 28 returned `000`; `false 1 running` (`RestartCount` 0 → 1). Docker recorded an `oom` event and a `die` event with exit code 137, and the kernel logged `Memory cgroup out of memory: Killed process … (uvicorn) … anon-rss:1042024kB`. The sampled `MemUsage` maximum (406.5 MiB, 8 samples about 2 s apart) missed the peak. `restart: unless-stopped` started the API again and no data was lost.
- Refutation: re-verified: no (single run, not repeated); env: stack `patchpoint-final`; evidence: `ops-resilience-data.txt`

**Impact:**
A burst of parallel logins kills the API process, so in-flight requests fail with connection errors and the service is unavailable until the restart policy brings it back.

**Remediation:**
Fixed by commit `b27c49f` `fix(backend): bound concurrent Argon2 hashing below the API memory limit`. After the fix the same scenario on a fresh stack gives 40×201 and 40×200, `false 0 running`, no `oom` or `die` event, `memory.peak` 319.1 MiB against `memory.max` 1 GiB (`retest.txt`, `## OPS-05`). Login latency under 20–40 simultaneous hashes is higher than before because at most 4 Argon2 hashes run at a time.

**Scenario:** OPS-05 — Parallel logins versus the API memory limit

### [LOW] QA-004: Documentation states the repository is private and the GHCR publication unchecked

**Status:** ✅ Fixed (2026-11-28)

**ID:** QA-004
**Location:** `.github/workflows/ci.yml:14` (baseline tree `8f35498`; the same disagreement is in `docs/faza-3-ops/README.md:319` and `:328`)
**Category:** Testing

**Problem:**
- Expected: `gh repo view --json visibility` agrees with the comment at `.github/workflows/ci.yml:13-15` (.github/workflows/ci.yml:14). docs/faza-3-ops/README.md `:319` and `:328` agree with run 44694936930 (docs/faza-3-ops/README.md:319, docs/faza-3-ops/README.md:328). The publish job's conclusion comes from `gh run view 44694936930 --json jobs`.
- Actual: `gh repo view` prints `PUBLIC`, but `.github/workflows/ci.yml:14` says the repository is private; `docs/faza-3-ops/README.md:319` and `:328` say the GHCR publication was not checked (possible only after the merge to `main`), while run 44694936930 on `main` ran `publish` with `success` and logged two `digest: sha256:…` lines. The other three checks agreed.
- Refutation: re-verified: yes (the visibility `PUBLIC` was read twice, in OPS-11 step 4 and in OPS-15, and the publish job of the same run is corroborated by the two digest lines recorded in OPS-14); env: target repository and GitHub; evidence: `ops-repo.txt`

**Impact:**
Readers are told something untrue about the repository visibility and about what was verified on GHCR.

**Remediation:**
Fixed by commit `8fd2c1c` `docs: correct repository visibility and GHCR status and add the tested restore procedure`: the comment in `ci.yml` no longer mentions the visibility, and §13 of `docs/faza-3-ops/README.md` cites run 44694936930 (`publish` `success`) and states that the deployment by digest was not checked on a server. The five OPS-15 checks after the fix are recorded in the block "OPS-15 re-check after `8fd2c1c`" under the table in `## Before and after fixes`.

**Scenario:** OPS-15 — Documentation consistency

## Detailed Results

### Pass: FE-01: Sign-up and sign-in through the proxy
`results-stack.md` / `fe-stack.md` `## FE-01`: sign-up „Konto utworzone — możesz się zalogować”; edge a) „Username is already taken”; edge b) „Value error, Password must not contain the username”; user bar „Zalogowano: QA Final Owner (pracownik)” and `document.cookie` empty.
### Pass: FE-02: Employee ticket through the UI
`results-stack.md` / `fe-stack.md` `## FE-02`: „Zgłoszenie wysłane” with badge „Otwarte”; detail `#4 Drukarka nie drukuje e39a69` without `#status-select` and `#assign-button`; „Komentarz dodany”; edge a) `<script>` title → „Request blocked by the proxy”, no row, no dialog, form kept; edge b) search → exactly 1 row.
### Pass: FE-03: Agent handles the ticket
`results-stack.md` / `fe-stack.md` `## FE-03`: user bar „Zalogowano: Piotr Serwisant (agent Helpdesk)”; „Zgłoszenie przypisane do Ciebie”; „Status zmieniony” ×3, final badge „Zamknięte”; edge a) „Invalid status transition: closed -> open”; edge b) 4 rows.
### Pass: FE-04: Session ended outside the UI
`results-stack.md` / `fe-stack.md` `## FE-04`: logout through `fetch` → 200, „Filtruj” → auth view with „Sesja wygasła lub została zakończona — zaloguj się ponownie.”; edge a) reload → auth view; edge b) „Wylogowano”, then `/api/auth/me` → 401.
### Pass: FE-05: CSP enforced by the proxy header
`results-stack.md` / `fe-stack.md` `## FE-05`: `window.__cspProbe` undefined; violated directives `script-src-elem`, `connect-src`, `script-src`; `fetchError` `TypeError`; `evalError` `EvalError` when `eval` runs in a page-owned task (the CDP evaluation context is a harness exemption, see `fe-stack.md`); edges a) and b) hold.
### Pass: FE-06: Login rate limit and lockout in the UI (last FE scenario)
`results-stack.md` / `fe-stack.md` `## FE-06` (re-run in review round 1 on a fresh stack): 7 submits in 1.74 s gave 401×5, then the API 429 and the proxy 429 text, never „Błąd serwera”; edge a) correct password at once → proxy 429 text; edge b) after 65 s „Too many failed login attempts. Try again later.”
### Pass: BE-01: API version in OpenAPI
`results-baseline-dev-api.md`, `be-dev-api.txt` `## BE-01`: `docs` instance `/openapi.json` 200 with `info.version` `0.3.0`, `/docs` 200 `text/html`; edge a) `dev` `/openapi.json` 404; edge b) `backend/pyproject.toml:3` `version = "0.3.0"`.
### Pass: BE-02: Parallel sign-up and sign-in
After fixes Pass, baseline Pass (`results-retest.md`, `retest.txt` `## BE-02`; baseline `be-dev-api.txt` `## BE-02`): 20×200 + 20×201, then 40×201, `users` 43, `tickets` 43, no `internal_error`; edge a) 20×401. Latency rose after the fixes (p50 0.216 → 0.425 s) because at most 4 Argon2 hashes run at a time.
### Pass: BE-03: Parallel wrong passwords versus the lockout
After fixes Pass, baseline Pass (`results-retest.md`, `retest.txt` `## BE-03`; baseline `be-dev-api.txt` `## BE-03`): 5×401 and 15×429 with `Retry-After: 900`, `login_failures` count 5; edge a) 429; edge b) `p01` login 200.
### Pass: BE-04: Parallel conflicting status changes
`results-baseline-dev-api.md`, `be-dev-api.txt` `## BE-04`: per ticket one 200 and one 400 "Invalid status transition: …" (10×200, 10×400), the agent's `GET` shows the 200 status on all 10; edge a) 400 "Nothing to update"; edge b) 403 "Helpdesk agent role required".
### Pass: BE-05: API write during an external SQLite read transaction
After fixes Pass, baseline Fail — see QA-001 (`results-retest.md`, `retest.txt` `## BE-05`; baseline `be-dev-api.txt` `## BE-05`): `journal_mode` `wal`, login 401 in 0.037 s, five health requests 200 in ≤ 0.0022 s, registration 201 in 0.038 s, no `internal_error`; fixed by `b4f78c2`.
### Pass: BE-06: Several processes (`WEB_CONCURRENCY=4`) versus the lockout
After fixes Pass, baseline Fail — see QA-002 (`results-retest.md`, `retest.txt` `## BE-06`; baseline `be-dev-api.txt` `## BE-06`): 1 `Started server process`, no child process, 5×401 + 15×429, count 5, 40×201; fixed by `054bab4`.
### Confirmed: BE-07: No account-management API
`results-baseline-dev-api.md`, `be-dev-api.txt` `## BE-07`: all 8 account-management requests return 404 `{"detail":"Not Found"}`; edge a) registration with `"role": "agent"` → 422 `extra_forbidden`, 0 users created; edge b) the only agent is `helpdesk`.
### Confirmed: BE-08: Logout ends only the current session
`results-baseline-dev-api.md`, `be-dev-api.txt` `## BE-08`: 2 sessions → logout with A 200 → me(A) 401, me(B) 200 → 1 session left; edge a) logout without a cookie 200.
### Pass: OPS-01: Baseline gates
After fixes Pass, baseline Pass (`results-baseline-dev-api.md`, `ops-01-gates.txt`; re-run in `results-retest.md`, `retest.txt` `## OPS-01`): all 13 commands exit 0; baseline `145 passed` and 28 `[OK]`, after fixes `148 passed` (TOTAL 98%), 0 Semgrep findings, 29 `[OK]`; the +3 tests and the +1 smoke check come from Tasks 7–9.
### Pass: OPS-02: Container hardening of the running stack
`results-stack.md`, `ops-stack.txt` `## OPS-02`: api `10001:10001`, read-only rootfs, `CapDrop ["ALL"]`, `no-new-privileges:true`, limits 1073741824 / 1000000000 / 256, only the `backend` network, no published port; proxy uid 101, same cap and security options, 268435456 / 500000000 / 128, ports 127.0.0.1:28080 and 28443; `backend` network `Internal` true.
### Pass: OPS-03: TLS protocols and ciphers
`results-stack.md`, `ops-stack.txt` `## OPS-03`: TLS 1.3 and TLS 1.2 with ECDHE-ECDSA-AES128-GCM-SHA256 complete with `Verify return code: 0 (ok)`; TLS 1.2 with ECDHE-ECDSA-AES128-SHA and TLS 1.1 fail (exit 1); curl without `--cacert` exits 60.
### Pass: OPS-04: Security events in the logs
`results-stack.md`, `ops-stack.txt` `## OPS-04`: statuses of steps 1–15 as expected; all expected API events present, `client_ip` `172.20.0.1` on every request event (not `10.253.0.10`); proxy log has rule ids 942100 and 941100/941110/941160/941390 and 4 `limiting requests` warnings; no secret in either log. Observation for R3.10: step 13 (foreign `Origin`) left no log line in either log.
### Pass: OPS-05: Parallel logins versus the API memory limit
After fixes Pass, baseline Fail — see QA-003 (`results-retest.md`, `retest.txt` `## OPS-05`; baseline `ops-resilience-data.txt` `## OPS-05`): 40×201 and 40×200, `false 0 running`, `memory.peak` 319.1 MiB, no `oom` or `die` event; edge a) (baseline) 12 parallel wrong logins through the proxy gave 5×401 and 7×429, no 502 or 504; fixed by `b27c49f`.
### Pass: OPS-06: API restart after the process exits
`results-resilience-data.md`, `ops-resilience-data.txt` `## OPS-06`: after SIGTERM to PID 1 the polls gave one 502 (0.0033 s), 200 again from 2.2 s, slowest request 0.0145 s; API `RestartCount` 1 → 2, proxy unchanged; ticket count after a new agent login 3 = N0.
### Confirmed: OPS-07: Hung proxy
`results-resilience-data.md`, `ops-resilience-data.txt` `## OPS-07`: the 12 nginx workers stopped (state `T`), health status `unhealthy` between t=95 s and t=110 s, `RestartCount` 0 and `Status` `running` until the manual restart (t=276 s), all 19 curl calls exit 28, `/api/health` 200 within 11 s of `docker compose restart proxy`.
### Pass: OPS-08: Container egress
`results-resilience-data.md`, `ops-resilience-data.txt` `## OPS-08`: contract Pass (the API connection fails: `OSError: [Errno 101] Network is unreachable`, exit 1); probe Confirmed (host control 204, proxy 204).
### Pass: OPS-09: SQLite backup per §10
After fixes Pass, baseline Pass (`results-retest.md`, `retest.txt` `## OPS-09`; baseline `ops-resilience-data.txt` `## OPS-09`): three §10 commands exit 0, `PRAGMA integrity_check` `ok`, backup and live counts equal (`users|43 tickets|4 comments|2`), the backup holds the marker ticket, `/data/backup.db` is gone; after the fix the backup's `journal_mode` is `delete` while the live database is `wal`.
### Pass: OPS-10: Restore drill and data persistence
After fixes Pass, baseline Pass (`results-retest.md`, `retest.txt` `## OPS-10`; baseline `ops-resilience-data.txt` `## OPS-10`): counts unchanged after `down`/`up` and `.m01` login 200; after the restore the stack is healthy, counts equal the backup (43/4/2), `PRAGMA integrity_check` `ok`, the marker ticket made after the backup is gone and `.m02` login 200; after the fix the restored live file is `wal` again.
### Pass: OPS-11: Secrets in the git history
`results-repo.md`, `ops-repo.txt` `## OPS-11`, `gitleaks.json`: contract Pass (`git log --all` for the secret paths is empty); probe Confirmed (no `gitleaks` or `trufflehog` in `ci.yml` or `scripts/scan.sh`); a one-off gitleaks scan of 47 commits found 2 findings, both `false positive` (the MD5 of a well-known test string used as an input that the verifier must reject, in `backend/tests/test_database.py` and in the Faza 2 plan), no true positive and no rotation needed.
### Confirmed: OPS-12: IaC scan of compose, Dockerfiles, Ansible and workflows
`results-repo.md`, `ops-repo.txt` `## OPS-12`, `kics-summary.txt`: no `kics` or `checkov` in `ci.yml`; a one-off KICS scan reports CRITICAL 0, HIGH 0, MEDIUM 2, LOW 1, INFO 1, all false positives (the `HEALTHCHECK` is defined in the images), no new defect.
### Confirmed: OPS-13: Semgrep without network
`results-repo.md`, `ops-repo.txt` `## OPS-13`: with `--network none` the scan exits 2 and no report is written; the error names the failed download of `https://semgrep.dev/c/p/python`.
### Pass: OPS-14: Supply chain, static checks
`results-repo.md`, `ops-repo.txt` `## OPS-14`: contract Pass (all 5 `^FROM` lines and all 4 `*_IMAGE` lines carry `@sha256:`, all 13 `uses:` end with `@<40 hex> # v…`, `.trivyignore` has no content line); probes Confirmed (no `schedule:`, no `sbom|syft|cosign|attest` in `ci.yml`; the anonymous GHCR token request returned HTTP 401; the publish job of run 44694936930 logged two `digest: sha256:…` lines).
### Pass: OPS-15: Documentation consistency
After fixes Pass, baseline Fail — see QA-004 (baseline `results-repo.md`, `ops-repo.txt` `## OPS-15`): not part of `results-retest.md`; the five checks were run again read-only on 2026-11-28 (head `3e9a725`) and are recorded in the block "OPS-15 re-check after `8fd2c1c`" under the table in `## Before and after fixes`: `gh repo view` `PUBLIC` and `ci.yml:13-16` no longer calls the repository private; `docs/faza-3-ops/README.md` §13 cites run 44694936930 (`publish` `success` per `gh run view`); both Faza 3 QA files are tracked; `dowody/ci.md` mentions 44694936930; `git check-ignore -q docs/testing/reports/x.md` exits 1; fixed by `8fd2c1c`.
### Pass: OPS-16: Ansible, static checks
`results-repo.md`, `ops-repo.txt` `## OPS-16`: contract Pass (both renders and both `nft -c` exit 0, `example.conf` has the `198.51.100.0/24` rule and no `ip6 saddr`, the certificate has `DNS:helpdesk.example.com`, `critical` `CA:FALSE` and `TLS Web Server Authentication`); probes Confirmed (`defaults.conf` opens port 22 to `0.0.0.0/0` and `::/0`, documented in §4; no `fail2ban`, `sshguard` or `crowdsec` in `deploy/`, `README.md` or `docs/faza-3-ops/README.md`).
### Pass: OPS-17: Ansible roles `base` and `docker` on a systemd container
`results-ansible.md`, `ops-17-ansible.txt`: checks a)–j) all Pass on the first target (run 1 `ok=19 changed=15 unreachable=0 failed=0`, run 2 `ok=15 changed=0 failed=0`); handler `Przeładuj konfigurację systemd` before `Przeładuj nftables`, `ExecStop` `ignore_errors=yes`, 14 Docker chains kept after `systemctl restart nftables`; not repeated, because Task 10 had no trigger.
### Pass: OPS-18: CI on GitHub
`ci.txt`: run 46125192717 (event `pull_request`, head `476475d`, draft PR #14) concluded `success`; `quality`, `semgrep`, `trivy-fs`, `ansible`, `scripts` and `build` `success`; `publish` `skipped`.

## Before and after fixes

Source: `results-retest.md` (head `8fd2c1c`, run suffix `d1b129`). Task 10 (Ansible role fixes) was skipped: OPS-17 passed all checks a)–j), so there was no role defect.

| ID | Baseline | After fixes | Fix commit | Evidence |
|---|---|---|---|---|
| OPS-01 | Pass (145 passed, 28 `[OK]`) | Pass (148 passed, 29 `[OK]`) | none (gate; the +3 tests and +1 smoke check come from Tasks 7–9) | `retest.txt`, `## OPS-01` |
| BE-02 | Pass | Pass | none (always repeated) | `retest.txt`, `## BE-02` |
| BE-03 | Pass | Pass | none (always repeated) | `retest.txt`, `## BE-03` |
| BE-05 (QA-001) | Fail | Pass | `b4f78c2` `fix(backend): enable SQLite WAL so external readers do not block API writes` | `retest.txt`, `## BE-05` |
| BE-06 (QA-002) | Fail | Pass | `054bab4` `fix: pin the API to one uvicorn worker regardless of WEB_CONCURRENCY` | `retest.txt`, `## BE-06` |
| OPS-05 (QA-003) | Fail | Pass | `b27c49f` `fix(backend): bound concurrent Argon2 hashing below the API memory limit` | `retest.txt`, `## OPS-05` |
| OPS-09 | Pass | Pass | `b4f78c2` (the §10 backup command now sets `PRAGMA journal_mode = DELETE`, `8fd2c1c`) | `retest.txt`, `## OPS-09` |
| OPS-10 | Pass | Pass | `b4f78c2` (restore commands in §10, `8fd2c1c`) | `retest.txt`, `## OPS-10` |
| OPS-15 (QA-004) | Fail | Pass (re-checked when this report was written; not in `results-retest.md`) | `8fd2c1c` `docs: correct repository visibility and GHCR status and add the tested restore procedure` | the OPS-15 re-check block below this table |
| OPS-17 | Pass | not repeated (Task 10 skipped) | none | `ops-17-ansible.txt`, `results-ansible.md` |

OPS-15 re-check after `8fd2c1c` (2026-11-28, head `3e9a725`, read-only, not part of `results-retest.md`; §13 of `docs/faza-3-ops/README.md` starts at line 322, line 213 belongs to an earlier section):

```
$ gh repo view --json visibility --jq .visibility
PUBLIC
[exit code: 0]

$ grep -c prywatne .github/workflows/ci.yml
0
[exit code: 1]

$ grep -n -o -E '.{0,50}44694936930.{0,40}' docs/faza-3-ops/README.md
213:eż zakończył się `success`. Po scaleniu przebieg `44694936930` na `main` miał `success` we wszystkich
331:tools inspect` w `publish` zadziałał w przebiegu `44694936930` na `main` (job `publish` `success`, [`
340:- Publikację w GHCR sprawdził przebieg `44694936930` z 2026-11-20; obrazy z poprawek testów
[exit code: 0]

$ grep -c -F -e 'zostanie sprawdzona dopiero po scaleniu' -e 'nie zostały sprawdzone na GHCR' docs/faza-3-ops/README.md
0
[exit code: 1]

$ gh run view 44694936930 --json jobs --jq '.jobs[] | select(.name == "publish") | {name, conclusion}'
{"conclusion":"success","name":"publish"}
[exit code: 0]

$ git ls-files docs/testing/plans/2026-11-27-patchpoint-phase-3-ops-test-plan.md docs/testing/reports/2026-11-27-patchpoint-phase-3-ops-report.md
docs/testing/plans/2026-11-27-patchpoint-phase-3-ops-test-plan.md
docs/testing/reports/2026-11-27-patchpoint-phase-3-ops-report.md
[exit code: 0]

$ grep -n 44694936930 docs/faza-3-ops/dowody/ci.md
64:Ostatni przebieg na `main` dla stanu kodu z dostarczonej Fazy 3 (`gh run view 44694936930 --json headSha,jobs`):
68:| Przebieg | https://github.com/l3x1cn/patchpoint/actions/runs/44694936930 |
[exit code: 0]

$ git check-ignore -q docs/testing/reports/x.md; echo $?
1
```

## Review remark verification

Remark titles are quoted from the "Macierz uwag" of the test plan. Fix commit subjects: `fix(backend): enable SQLite WAL so external readers do not block API writes` (`b4f78c2`), `fix(backend): bound concurrent Argon2 hashing below the API memory limit` (`b27c49f`), `fix: pin the API to one uvicorn worker regardless of WEB_CONCURRENCY` (`054bab4`), `docs: correct repository visibility and GHCR status and add the tested restore procedure` (`8fd2c1c`).

| ID | Uwaga | Scenarios | Result | Action |
|---|---|---|---|---|
| R1.1 | Przejrzysty proces w trzech fazach, dokumentacja | none (process documentation) | not tested | no action |
| R1.2 | Poprawki aplikacji: Argon2id, SHA-256 tokenów, SQL z ESCAPE, `extra="forbid"`, Origin i nagłówki, logi JSON, 22 PoC | OPS-01, OPS-04, FE-01–FE-05, BE-07 | Pass (OPS-01 with 22 `[NAPRAWIONE]` PoC in the smoke run, OPS-04, FE-01–FE-05); BE-07 Confirmed: the registration payload cannot set a role (422 `extra_forbidden`, 0 users created) | no action |
| R1.3 | Hardening kontenerów i sieci, WAF, limit żądań | OPS-01, OPS-02, OPS-03, OPS-06, OPS-08, FE-02, FE-06 | Pass (container options, TLS, API restart in about 2 s, API without egress, WAF 403 in the UI, rate limit 429 in the UI) | no action |
| R1.4 | Potok CI/CD z bramkami i tym samym artefaktem | OPS-14, OPS-18 | Pass (digest-pinned images and actions; CI run 46125192717 `success`, `publish` `skipped`) | no action |
| R2.1 | Certyfikat tymczasowy roli Ansible bez CA:FALSE i SAN | OPS-16 | Pass (`DNS:helpdesk.example.com`, `critical` `CA:FALSE`, `TLS Web Server Authentication`) | no action |
| R2.2 | Kolejność handlerów w roli `base` | OPS-17 | Pass (`Przeładuj konfigurację systemd` before `Przeładuj nftables`) | no action |
| R2.3 | `ExecStop` bez prefiksu `-` | OPS-17 | Pass (`ExecStop` runs `nft delete table inet patchpoint_host` with `ignore_errors=yes`; stop exits 0, `Result=success`) | no action |
| R2.4 | Brak dokumentacji QA Fazy 3 | OPS-15 | Pass (the Faza 3 plan and report are tracked) | no action |
| R2.5 | Wersja backendu 0.2.0 i opis „Faza 2” | BE-01 | Pass (`info.version` `0.3.0`, `pyproject.toml` `0.3.0`) | no action |
| R2.6 | Dowody CI sprzed późniejszych zmian | OPS-15, OPS-18 | Baseline Fail (QA-004: visibility and GHCR status in the docs), then Pass; OPS-18 Pass on `476475d` (run 46125192717) | fixed in `docs: correct repository visibility and GHCR status and add the tested restore procedure`; `docs: re-test after the final fixes and refresh phase 3 evidence`; `docs: record the CI run of the final test branch` |
| R2.7 | Błąd składni Semgrepa, ShellCheck i actionlint poza CI | OPS-01, OPS-18 | Pass (Semgrep 0 findings and 0 errors, ShellCheck, actionlint and ansible-lint clean locally and in CI) | no action |
| R3.1 | SBOM i podpisywanie obrazów | OPS-14 | Confirmed: no `sbom`, `syft`, `cosign` or `attest` in `ci.yml` | development item, not implemented by decision |
| R3.2 | Determinizm reguł SAST | OPS-13 | Confirmed: without network the scan exits 2 on the download of `p/python` | development item, not implemented by decision |
| R3.3 | Sekrety w historii gita i skany cykliczne | OPS-11, OPS-14 | Confirmed: no history scan and no `schedule:` in CI; a one-off gitleaks scan found 2 false positives and no leak | development item, not implemented by decision |
| R3.4 | Skanowanie IaC (compose, Ansible) | OPS-12 | Confirmed: no `kics` or `checkov` in CI; a one-off KICS scan found 0 HIGH and 2 MEDIUM false positives | development item, not implemented by decision |
| R3.5 | Automatyczne podnoszenie proxy przy DoS | OPS-07 | Confirmed: the hung proxy turns `unhealthy` but is not restarted (`RestartCount` 0, curl exit 28 until the manual restart) | development item, not implemented by decision |
| R3.6 | Egress proxy | OPS-08 | Confirmed: the proxy reaches the Internet (204); the API does not | development item, not implemented by decision |
| R3.7 | Ochrona SSH i kopie zapasowe | OPS-09, OPS-10, OPS-16, OPS-17 | Backup and restore Pass; SSH is open to the Internet by default and no brute-force limiter exists (OPS-16 Confirmed); role checks Pass | restore procedure: fixed in `docs: correct repository visibility and GHCR status and add the tested restore procedure`; SSH limiter: development item, not implemented by decision |
| R3.8 | Współbieżność w SQLite | BE-02–BE-06, OPS-05 | Baseline Fail in BE-05 (QA-001), BE-06 (QA-002) and OPS-05 (QA-003); BE-02, BE-03 and BE-04 Pass at baseline; BE-02, BE-03, BE-05, BE-06 and OPS-05 Pass after the fixes (BE-04 not repeated) | fixed in `fix(backend): enable SQLite WAL so external readers do not block API writes`; `fix: pin the API to one uvicorn worker regardless of WEB_CONCURRENCY`; `fix(backend): bound concurrent Argon2 hashing below the API memory limit` |
| R3.9 | Zarządzanie kontami i hasłami (IAM) | BE-07, BE-08 | Confirmed: no account-management routes (all 404), logout ends only the current session | development item, not implemented by decision |
| R3.10 | Obserwowalność i SIEM | OPS-04 | Pass; observation: a foreign `Origin` (step 13) leaves no log line, `OriginCheckMiddleware` logs nothing and the stack ships no logs off the host | development item, not implemented by decision |

## Not covered

- VPS: issuing the Let's Encrypt certificate (role `letsencrypt`) — needs a public host with a domain and reachable port 80.
- Logging in to GHCR and deploying by digest (role `patchpoint`) — needs a server and a GHCR token with package read access.
- DAST and load tests beyond the probes OPS-05 and BE-02 — no load generator (hey, wrk, ab) is installed, and the single-host stack is not a load-test target.

## Deviations

- Browser tool (disclosed deviation): the OMP `browser` tool was not available to the implementer, so FE-01 – FE-06 ran in Chromium 157.0.8103.79 through a throw-away CDP driver with real input events; FE-05's `eval` step needed a timer-callback variant (`fe-stack.md`). The verdict labels stand.
- QA engine (disclosed deviation): `/qa:run` was not used, because ports 8080 and 8443 are occupied by the user's kind cluster and stack. The scenarios were run by hand on other ports (development instances 18100–18102, stack `patchpoint-final` on 28080 and 28443) and the report follows `qa:report-format`.
- Task 10 (Ansible role fixes) was skipped: OPS-17 passed all checks, so there is no after-fix run of OPS-17.
