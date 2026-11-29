# Code Review: delivery/patchpoint-final-testing

Review scope: changes since 3d9b40a (37 files)

Review request: Changes on branch delivery/patchpoint-final-testing in 3d9b40a6c3e338f49eb11275e34a8477e3d89c36..HEAD (git diff 3d9b40a6c3e338f49eb11275e34a8477e3d89c36), delivered from docs/plans/2026-11-27-patchpoint-final-testing.md. Review only these changes.

## Summary

The branch holds the final tests of PatchPoint (plan, evidence, report with the verification of the instructor's remarks) and the fixes of the defects those tests confirmed: SQLite in WAL mode (QA-001), a bound on concurrent Argon2 hashing (QA-003), one uvicorn worker regardless of `WEB_CONCURRENCY` (QA-002) and three documentation corrections (QA-004, restore procedure, GHCR status). The code changes are small, follow the plan and are covered by tests; every gate passes (`make lint`, `typecheck`, `test` with 148 tests, Semgrep, Trivy, ShellCheck, actionlint, ansible-lint) and the CI run 46125192717 on the pull request is green.

The review found no CRITICAL and no HIGH issue. Five issue blocks remain: three MEDIUM and two LOW.

| Severity | Count |
|---|---|
| CRITICAL | 0 |
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 2 |

Scans that ran: trufflehog 3.99.9 and gitleaks (only false positives: KICS query UUIDs and the MD5 of the public test string `password123`), Semgrep 1.185.0 on the 37 changed files (0 findings), Bandit on the 4 changed Python files (test asserts only), pip-audit (0 vulnerabilities), Trivy 0.76.2 fs (0 vulnerabilities, misconfigurations or secrets), ShellCheck 0.11.0 on `scripts/stack_smoke.sh` (0 findings), actionlint (0 findings), ruff, ruff format and mypy strict (all clean). No secrets, cookies or passwords were found in the evidence files.

## Security

### [MEDIUM] SEC-001: The restore procedure stages the full user database in a predictable, world-readable /tmp directory
**Status:** ✅ Fixed (2026-11-28)

**ID:** SEC-001
**Location:** `docs/faza-3-ops/README.md:277`
**Category:** Security
**OWASP:** A01:2025
**CWE:** CWE-377
**Effort:** easy

**Problem:**
Lines 277-280, added in this scope, tell the operator to run `install -d -m 0755 /tmp/patchpoint-restore` and `install -m 0644 ./patchpoint-RRRR-MM-DD.db /tmp/patchpoint-restore/patchpoint.db`, bind-mount that directory into a one-off container, and `rm -rf` it afterwards. The copy holds the Argon2id hashes of every account, the session-token hashes and the ticket data. `/tmp` is world-listable and the path is fixed, so every local account can read the copy during the restore. If another local user creates the directory first, the operator (root, §7: only root uses Docker) still runs `install -d` without an error, the directory stays owned by that user, and the user can swap `patchpoint.db` before `docker compose run` copies it into the volume: an attacker-chosen agent account then exists in the restored database. The tested run (`retest.txt:776`, `results-resilience-data.md:72-75`) used `$RUN/restore` inside a 0700 `mktemp -d` directory, so the published block differs from what OPS-10 verified; the plan text (`docs/plans/2026-11-27-patchpoint-final-testing.md:1015-1018`) prescribed the fixed path. CVSS 3.1 `AV:L/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:N` = 6.0. Exposure is low on the reference host (a single sudo admin), which is already reflected in `AC:H` and `PR:L`.

**Impact:**
A local account on the VPS can read all password hashes offline or inject a database with an account of its choice during a restore.

**Remediation:**
Use a private directory created with `mktemp -d` (mode 0700 by default, readable by the container only through a group or by streaming), or stream the file into the one-off container so nothing is staged on the host. Re-run OPS-10 against the literal changed block.

```bash
# Before (README.md:277-281)
install -d -m 0755 /tmp/patchpoint-restore
install -m 0644 ./patchpoint-RRRR-MM-DD.db /tmp/patchpoint-restore/patchpoint.db
docker compose --project-directory /opt/patchpoint run --rm --no-deps -T -v /tmp/patchpoint-restore:/restore:ro --entrypoint python api -c "import shutil; shutil.copyfile('/restore/patchpoint.db', '/data/patchpoint.db')"
rm -rf /tmp/patchpoint-restore

# After: stream the file on stdin (INFERENCE: not run here)
docker compose --project-directory /opt/patchpoint run --rm --no-deps -T --entrypoint python api \
  -c "import shutil, sys; f = open('/data/patchpoint.db', 'xb'); shutil.copyfileobj(sys.stdin.buffer, f); f.close()" \
  < ./patchpoint-RRRR-MM-DD.db
```

## Performance

### [MEDIUM] PERF-001: Argon2 waiters hold threads of the shared AnyIO pool, so a burst of password requests stalls every endpoint
**Status:** ✅ Fixed (2026-11-28)

**ID:** PERF-001
**Location:** `backend/app/security.py:18`
**Category:** Performance
**Effort:** trivial

**Problem:**
`_hash_slots = threading.BoundedSemaphore(4)` (`security.py:18`) and `with _hash_slots:` (`security.py:25`, `:30`) make the 5th and later hashes wait inside their worker thread. The routers call them through `run_in_threadpool` (`backend/app/routers/auth.py:48,117,127`), so every waiter keeps one of the 40 tokens of AnyIO's default limiter. `get_settings` (`backend/app/dependencies.py:16`, not changed by this scope) is a sync `def` and FastAPI resolves it through the same pool; `get_db` depends on it and `/api/health` depends on `get_db` (`backend/app/routers/health.py:11`). With more than 40 password requests in flight, every request that uses the database queues behind the hashes. An in-process probe with a fake hasher sleeping 0.2 s and a health request sent 0.1 s into a burst of 60 logins measured 1.127 s for the health request with the current code, and 0.001 s with a dedicated `anyio.CapacityLimiter(4)` or with an async `get_settings`; the time of the whole burst is identical (3.06 s) in all three variants. The comment at `security.py:12-14` says the waiters wait "in their own worker thread, not in the event loop" and does not mention that they use up the shared pool. The change is a deliberate plan decision (`docs/plans/2026-11-27-patchpoint-final-testing.md:945-946` prescribes the semaphore and the comment) and it replaced an OOM kill (QA-003), so it is not a regression.

**Impact:**
A distributed burst of registrations or logins (the per-IP `limit_req` allows burst 5 per address, so about 8 addresses are enough) degrades the whole API, not only login. [INFERENCE] With real Argon2 on `cpus: 1.0` the queue can exceed the 5 s `HEALTHCHECK` timeout (`backend/Dockerfile:40`), which would mark the container unhealthy. The OPS-05 retest ran exactly 40 parallel logins (the pool size) and recorded no health latency (`docs/testing/evidence/2026-11-27-patchpoint-final/results-retest.md`); no test went above 40.

**Remediation:**
Smallest change: make `get_settings` async so endpoints that do not hash never need a pool token, and reword the comment. Better: bound the hashing with a dedicated `anyio.CapacityLimiter` created in the lifespan, so waiters wait in the event loop without holding a thread. Both options depart from the plan text, so the fix needs a decision; add a test that sends more than 40 calls through a slow fake hasher and asserts that `/api/health` answers in under 0.1 s, and re-run OPS-05 with more than 40 requests and a health sampler.

```python
# Before: backend/app/dependencies.py:16
def get_settings(request: Request) -> Settings:  # sync dependency -> run_in_threadpool on every request
    settings: Settings = request.app.state.settings
    return settings

# After
async def get_settings(request: Request) -> Settings:
    settings: Settings = request.app.state.settings
    return settings
```

## Documentation

### [MEDIUM] DOC-001: The CI/CD section omits the `scripts` job and says `build` waits for four jobs
**Status:** ✅ Fixed (2026-11-28)
**Decision:** A — In docs/faza-3-ops/README.md, inside the §8 mermaid block insert the line `trigger --> scripts["scripts: ShellCheck, actionlint"]` indented with two spaces directly after line 192 (`trigger --> ansible["ansible: ansible-lint, syntax-check"]`) and the line `scripts --> build` indented with two spaces directly after line 196 (`ansible --> build`); in the §8 jobs table insert the row ``| `scripts` | ShellCheck 0.11.0 (`make shellcheck`, śledzone skrypty `*.sh`), actionlint 1.7.7 (`make actionlint`, `.github/workflows/*.yml`), oba z obrazów przypiętych po digeście (`scripts/scan.sh`) | każda uwaga | — |`` directly after line 205 (the `ansible` row); and in line 206 replace `(po czterech powyższych)` with `(po pięciu powyższych)`, leaving every other line unchanged. [user, 2026-11-28]
**Verification-plan:** tool: Grep pattern="czterech powyższych" path=docs/faza-3-ops case=sensitive(default) gitignore=true(default) → (empty); tool: Grep pattern="^\| `[a-z-]+`" path=docs/faza-3-ops/README.md:199-215 case=sensitive(default) → exactly seven matched lines, 204-210, whose first cells are `quality`, `semgrep`, `trivy-fs`, `ansible`, `scripts`, `build`, `publish` in that order, the same job keys and order as .github/workflows/ci.yml:41, 62, 79, 96, 110, 122, 177; tool: Grep pattern="^  \w+ --> build" path=docs/faza-3-ops/README.md case=sensitive(default) → exactly five matched lines, 194-198, with source ids quality, semgrep, trivyfs, ansible, scripts, one for each entry of `needs` at .github/workflows/ci.yml:123; tool: Grep pattern="^  trigger --> " path=docs/faza-3-ops/README.md case=sensitive(default) → exactly four matched lines, 190-193, for semgrep, trivyfs, ansible and scripts; tool: Grep pattern="^\| `build` " path=docs/faza-3-ops/README.md case=sensitive(default) → exactly one matched line, 209, whose first cell is `build` (po pięciu powyższych); tool: Read path=docs/faza-3-ops/README.md:208 → the excerpt quoted from docs/faza-3-ops/README.md:208 is the `scripts` row naming ShellCheck 0.11.0 and actionlint 1.7.7, the tags pinned at scripts/scan.sh:22-23, with gate `każda uwaga` and artifacts `—` (soft)
**Decision-pin:** block=2de83c3f680ce32df1a89c28ecbc10d2c2f4db1d475b64ae140463b96c47ae7b | docs/faza-3-ops/README.md=aff4481902d5711c4e58e8da7067837e9ce92070:edit | scripts/scan.sh=fda831a0009edd188687451729247ee074f99c84:ref | .github/workflows/*.yml=unpinnable:ref | *.sh=unpinnable:ref
**Dispatch:** attempt 1 dispatched 2026-11-28
**Verification:** advisory — 5 Grep checks (old wording absent, job rows 204-210, edges into build 194-198, trigger edges 190-193, build row 209) and 1 soft Read of docs/faza-3-ops/README.md:208 (scripts row excerpt, matches scripts/scan.sh:22-23 versions)

**ID:** DOC-001
**Location:** `docs/faza-3-ops/README.md:189` (was: `docs/faza-3-ops/README.md:206`)
**Category:** Documentation
**Drift-class:** decision
**Fix-policy:** needs-decision

**Problem:**
The jobs table (`:200-207`) lists `quality`, `semgrep`, `trivy-fs`, `ansible`, `build` and `publish` and says `build` runs "po czterech powyższych"; the diagram (`:189-196`) links four jobs to `build`. `.github/workflows/ci.yml:110-123` has a fifth job, `scripts` (ShellCheck and actionlint, added in `0f8dbc8`, before this scope), and `build` has `needs: [quality, semgrep, trivy-fs, ansible, scripts]`. This scope edited the "Wynik" paragraph (`:213`) and the §12 CI point (`:318`), which now name `scripts` among six successful jobs, so §8 contradicts itself as delivered. Plan Task 13 step 6 asked only for a sentence in "Wynik" and records no decision to leave the table unchanged.

**Impact:**
Readers of the CI/CD deliverable do not see that the ShellCheck and actionlint gate must pass before images are built and published.

**Remediation:**
Add a `scripts` row (`make shellcheck`, `make actionlint`, images pinned by digest; gate: any finding fails the job), change "po czterech powyższych" to "po pięciu powyższych" and add `trigger --> scripts["scripts: ShellCheck, actionlint"]` and `scripts --> build` to the diagram. The wording of the new row is a judgment call.

### [LOW] DOC-002: The Phase 3 report says the evidence was collected with Docker 29.9.3
**Status:** ✅ Fixed (2026-11-28)

**ID:** DOC-002
**Location:** `docs/faza-3-ops/README.md:51`
**Category:** Documentation
**Drift-class:** mechanical
**Fix-policy:** auto

**Problem:**
Line 51 says "Docker 29.9.3, Compose 5.8.0 (tabela w dowody/README.md)". The table it cites says `29.10.0` (`docs/faza-3-ops/dowody/README.md:25`) and `retest.txt:3` records `Docker version 29.10.0` for the refresh that §12 announces (`:309`). The mismatch dates from `0f8dbc8`; this scope refreshed the evidence and the claims around it but not this line. Severity lowered from MEDIUM by the challenger: one stale minor-version string, with a pointer to the correct table.

**Impact:**
Anyone reproducing the gates reads the wrong local Docker version.

**Remediation:**
At `:51`, replace "Docker 29.9.3" with "Docker 29.10.0". Leave `docs/faza-3-ops/dowody/ci.md:128` ("Lokalny Docker 29.9.3"): it describes the 2026-11-19 BuildKit debugging.

## Maintainability

### [LOW] MAINT-001: The container name `patchpoint-smoke-workers` is repeated six times instead of kept in a variable
**Status:** ✅ Fixed (2026-11-28)

**ID:** MAINT-001
**Location:** `scripts/stack_smoke.sh:43`
**Category:** Maintainability
**Effort:** trivial

**Problem:**
The script names a container once in a variable: `API_CONTAINER` is defined at `:31` and used at `:42`, `:58`, `:122`, `:127` and `:162`. The check added in this scope writes the literal `patchpoint-smoke-workers` at `:43`, `:99`, `:101`, `:103`, `:108` and `:109`. If the name changes in only one place, `cleanup()` silently stops removing the container.

**Impact:**
A leftover container after a renamed or aborted smoke run.

**Remediation:**

```bash
# Before
docker rm -f patchpoint-smoke-workers >/dev/null 2>&1
docker run -d --name patchpoint-smoke-workers ...

# After (next to API_CONTAINER, line 31)
WORKERS_CONTAINER="patchpoint-smoke-workers"
docker rm -f "$WORKERS_CONTAINER" >/dev/null 2>&1
docker run -d --name "$WORKERS_CONTAINER" ...
```

## Verification Summary

**Method:** Cross-domain correlation and adversarial review (Cross-Verifier + Challenger)

| Metric | Count |
|--------|-------|
| Findings verified | 5 |
| False positives removed | 0 |
| Severity adjustments | 1 |
| Cross-analysis findings | 0 |

### Cross-Analysis (Security <-> Quality)

- No accepted findings from two different domains share a code path or a single fix, so no composite was built.
- Coverage gap: the claim at `docs/faza-3-ops/README.md:272` that OPS-10 verified the restore procedure covers exactly the part SEC-001 objects to (the tests replaced `/tmp/patchpoint-restore` with a path inside a 0700 `mktemp` directory); qualify it or align it when SEC-001 is fixed, and re-run OPS-10 against the literal block.
- Coverage gap: nobody measured whether the Argon2 queue in the shared pool breaks the health check on the real stack (OPS-05 ran exactly 40 requests and recorded no health latency); see PERF-001.
- Coverage gap: the documentation presents the Argon2 bound only as a memory fix (`README.md:304`, §13) and never mentions the latency cost (OPS-05 retest: 40 logins at p50 5.36 s, maximum 9.97 s); add one line to §13 once PERF-001 is decided.

### Challenged Findings

- DOC-002: severity lowered from MEDIUM to LOW (one stale minor-version string, the same sentence points to the table with the correct value, no code change involved).
- Threadpool starvation by the Argon2 semaphore: the security auditor rejected it as not caused by the diff; the quality auditor reported it as MEDIUM and the challenger confirmed it, because the changed lines move the waiting into the shared pool (before the change the process was OOM-killed first).

### Rejected by auditors (self-falsification)

- Dockerhub credential (trufflehog, unverified) — both matches are KICS query UUIDs inside docs.kics.io URLs.
- Generic API key (gitleaks) in evidence — the MD5 of the public test string `password123`.
- Bandit B105/B106/B101 in changed tests — test fixtures and pytest asserts.
- Result of `PRAGMA journal_mode = WAL` not checked — falling back needs `:memory:` or a VFS without shared memory; `test_database_uses_wal_journal_mode` covers it.
- 5 s busy timeout on the event-loop thread — the library default made explicit (plan Task 7).
- `/reports/` no longer ignores nested report directories — every writer uses the root `reports/`; deliberate (plan Task 1).
- Smoke workers container lacks cap-drop and no-new-privileges — throwaway container without ports or secrets.
- Privileged systemd test target with NOPASSWD sudo in the OPS-17 evidence — loopback-only, throwaway, key deleted.
- Host, user and email disclosed in evidence — no secrets; already in public commit metadata.
- Public repository exposes CI scan artifacts — comment-only change in `ci.yml`.
- Smoke readiness marker races the worker spawn — workers start within milliseconds, the loop polls once per second.
- `fetch_one` used for a side-effect PRAGMA — one occurrence, plan prescribes it.
- Stale `-wal` file left by the QA bring-up — SQLite deletes a WAL next to a zero-page database (reproduced).
- Single-process invariant enforced only at the entry points — deliberate plan decision, recorded in §13.
- Test patches the private `_password_hasher`; lower bound `2 <= max_seen` flaky; `ROLLBACK` in `finally` — plan-prescribed or no realistic failure.
- Smoke wait loop does not report its own timeout; Server command duplicated in Dockerfile and Makefile — pre-existing pattern, plan prescribes both.
- README `make run` row lacks `--workers 1`; Phase 2 PERF-001 text; final test plan anchors shifted; evidence README "Jak powstał"; README `docs/plans` description; Trivy fs lockfile mention; restore block versus plan; `ci.md` "ostatnim commicie 476475d"; WAL read-only claim; Phase 3 plan says the repository is private — frozen records, older than the scope or still true.

### Doctrine-gap candidates

- No standard for offloading CPU-bound work from async routes: shared default pool or a dedicated limiter, and whether non-blocking dependencies must be `async def`.
- Deployment-coupled values (`PASSWORD_HASH_CONCURRENCY` with `mem_limit: 1g` and `cpus: 1.0`; `--workers 1` with the lockout assumption) live only in comments, and no rule requires an automated check.
- No standard for the integrity or confidentiality of off-server SQLite backups (the restore trusts any supplied file).
- No gitleaks allowlist for known false positives: evidence that quotes a scanner match triggers the scanner again.
- QA test plans record `(path:line)` anchors without the commit they were resolved against.
- Frozen phase reports have no "superseded by" pointer (`docs/faza-2-sec/README.md:209` still describes hashing without a limit).

### Out of scope (scope check)

None.
