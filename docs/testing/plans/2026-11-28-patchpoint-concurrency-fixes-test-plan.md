# Test Plan: PatchPoint final-testing fixes — SQLite WAL, bounded Argon2, async dependencies and one uvicorn worker

## Setup

- BE-04 and BE-05 test the fixes only if the `stack` API runs an image built from this working tree (`--workers 1` CMD, WAL, the hashing bound, async dependencies): QA's bring-up builds the images (`make stack-up`) only when nothing answers on port 8080 and leaves an already running stack as it is (.av/config.toml:56-60).
- BE-01–BE-03 need the dev API that QA's bring-up starts with `make run` on a fresh `.av/run/patchpoint.db`; an API already answering on port 8000 keeps its own database, which the `patchpoint` store does not read (.av/config.toml:49-52) (.av/config.toml:80-93).

## Source
- Type: last 14 commits
- Base: main
- Range: `HEAD~14...HEAD` (`3d9b40a`..`ade4a41`)
- Working tree: uncommitted review fixes in `backend/app/dependencies.py`, `backend/app/security.py`, `backend/tests/test_auth_concurrency.py`, `scripts/stack_smoke.sh`, `docs/faza-3-ops/README.md` and `docs/reviews/2026-11-28-delivery-patchpoint-final-testing.md`; the plan tests the code as it is in the working tree
- Date: 2026-11-28
- Branch: delivery/patchpoint-final-testing
- Head: ade4a41ca6479c53b5598c6bcd7f6fce1ae154e5

## Changes Summary

The 14 commits hold the final tests of PatchPoint (test plan, hand-run evidence, report, code review) and three backend fixes for defects those tests confirmed. Thirteen commits carry `Delivery-Plan: docs/plans/2026-11-27-patchpoint-final-testing.md`; that path passed validation (repository-relative, no `..` segment, no symlinked component, a regular file inside the repository), and its Context, Tasks 7–9 and Verification steps 6–7 are this plan's specification. `ade4a41` (`docs: add review of delivery patchpoint-final-testing`) carries no trailer. No trailer was rejected.

| Commit | Delivery-Task-Title | Delivery plan task |
|---|---|---|
| `8f35498` | Plan testów końcowych i śledzenie raportów QA | Task 1 |
| `a8e0e83` | Bramki bazowe i testy deweloperskiego API | Task 2 |
| `8763c21` | Przeglądarka i stos w normalnej pracy | Task 3 |
| `cb1bf73` | Obciążenie, awarie i kopie zapasowe na stosie | Task 4 |
| `ed276c0` | Repozytorium, łańcuch dostaw i Ansible statycznie | Task 5 |
| `1862f00` | Ansible na kontenerze systemd | Task 6 |
| `b4f78c2` | SQLite w trybie WAL (B1) | Task 7 |
| `b27c49f` | Ograniczenie równoległego Argon2 (B2) | Task 8 |
| `054bab4` | Jeden worker uvicorn niezależnie od WEB_CONCURRENCY (B3) | Task 9 |
| `8fd2c1c` | Dokumentacja — widoczność repozytorium, GHCR i odtwarzanie (B5) | Task 11 |
| `476475d` | Testy po poprawkach i odświeżenie dowodów Fazy 3 | Task 12 |
| `3e9a725` | CI na gałęzi delivery i draft PR | Task 13 |
| `86ab545` | Raport końcowy | Task 14 |
| `ade4a41` | — (no trailer) | — |

Task 10 (Ansible roles) has no commit because its trigger did not occur (docs/testing/evidence/2026-11-27-patchpoint-final/results-retest.md:11). Only `b4f78c2`, `b27c49f` and `054bab4` change application code. The working tree adds the fix of review finding PERF-001 (docs/reviews/2026-11-28-delivery-patchpoint-final-testing.md:58-85): `get_settings` becomes `async def` (backend/app/dependencies.py:16), with the matching comment (backend/app/security.py:12-16), the test `test_health_stays_responsive_during_password_burst` (backend/tests/test_auth_concurrency.py:194-225) and a variable for the smoke container name in `scripts/stack_smoke.sh`.

Changed files by class:
- BE — `backend/app/database.py` (WAL in `init_db`, the 5 s busy timeout passed explicitly in `connect`), `backend/app/security.py` (at most four concurrent Argon2 hash/verify calls) and, in the working tree, `backend/app/dependencies.py` (`async def get_settings`).
- neither, with a runtime effect the plan checks — `backend/Dockerfile` (CMD `--workers 1`) and `Makefile` (`run` with `--workers 1`): container and tooling configuration that fixes the API's process model. BE-03 (dev API from `make run`) and BE-05 (stack API from the image) check the lockout guarantee that depends on it.
- neither — `backend/tests/test_database.py` and `backend/tests/test_auth_concurrency.py` (pytest), `scripts/stack_smoke.sh` (worker-count smoke check), `.github/workflows/ci.yml` (comment only), `.gitignore` (`/reports/`), `README.md` and 28 files under `docs/` (test plan, evidence, report, review, Phase 3 documentation).
- No FE or DESKTOP file changed, so the plan has no FE or DESKTOP scenarios.

Intended contract (docs/plans/2026-11-27-patchpoint-final-testing.md:905-973 and :1159-1165; review PERF-001):
- B1 / QA-001 (Task 7): the database runs in WAL mode, which is stored in the file, so a read transaction outside the API (backup, `sqlite3` shell, QA check) no longer blocks API commits. With a reader holding `BEGIN` + `SELECT`, a wrong-password login answers `401` in under 1 s and `PRAGMA journal_mode` reads `wal` (Verification step 6). Before, the commit waited the 5 s busy timeout on the event-loop thread, failed as `500` `{"detail": "Internal server error", "error_id": …}` and stalled every request meanwhile.
- B2 / QA-003 (Task 8): at most `PASSWORD_HASH_CONCURRENCY` = 4 Argon2 computations of 64 MiB run at once; further hash and verify calls wait in their own worker thread. Responses are unchanged: `201` sign-up, `200`/`401` login.
- PERF-001 (working tree): dependencies that do not hash are coroutines, so endpoints such as `/api/health` need no token of AnyIO's 40-token thread pool and keep answering while more than 40 password requests wait in it. FastAPI 0.163.1 awaits coroutine dependencies and runs sync ones in that pool (backend/.venv/lib/python3.14/site-packages/fastapi/dependencies/utils.py:760-768); the former sync `get_settings` therefore queued every database request behind the waiting hashes. The unit test asserts health under 0.5 s with a fake 0.2 s hasher and 60 logins.
- B3 / QA-002 (Task 9): the image and `make run` start one uvicorn process even when `WEB_CONCURRENCY` is set (Verification step 7), so the lockout check and the counted attempt cannot interleave across processes: 20 concurrent wrong passwords give exactly 5 × `401` `Invalid username or password` and 15 × `429` `Too many failed login attempts. Try again later.` with `Retry-After: 900`, and 5 rows in `login_failures`.
- Error paths the fixes leave unchanged: `409` `Username is already taken`; the proxy's own `429` `Too many requests, try again later` once more than six auth requests per client arrive at once.

State Checks read the SQLite store `patchpoint` with one-shot `sqlite3 -readonly` queries after the main request: BE-01's `journal_mode` check is the half of Verification step 6 the harness can observe, and a reader that holds its transaction open during the requests is listed under `## Out of harness scope`. The stack's database lives in the compose volume and has no store, so BE-04 and BE-05 assert HTTP only.

## Blockers / Findings

None found.

The changed code has no debug artefacts, `TODO`/`FIXME`/`HACK`/`DEBUG` markers, short-circuits or disabled guards, and each changed path can return its declared result: `PRAGMA journal_mode = WAL` runs on every start before the schema script (backend/app/database.py:281-287); `--workers 1` takes precedence over `WEB_CONCURRENCY` in the locked uvicorn 0.54.0, which reads the variable only when `--workers` is absent (backend/.venv/lib/python3.14/site-packages/uvicorn/config.py:358-359); every remaining dependency and route is `async def`, and only the three Argon2 calls use the thread pool (backend/app/routers/auth.py:48) (backend/app/routers/auth.py:117) (backend/app/routers/auth.py:127).

## Users
- walker: registered — employee whose failed login, sign-in and ticket are written to the WAL-mode database (BE-01); username `qa+$QA_TAG-walker@test.local`, full name `QA Walker $QA_TAG`, department `QA`
- walker2: registered — employee registered in BE-01's main flow, then registered again for the duplicate-username `409` (BE-01); username `qa+$QA_TAG-walker2@test.local`, full name `QA Walker2 $QA_TAG`, department `QA`
- burst: registered — employee registered during a burst of 120 password checks (BE-02); username `qa+$QA_TAG-burst@test.local`, full name `QA Burst $QA_TAG`, department `QA`
- locked: registered — employee locked by 20 concurrent wrong passwords on the dev API (BE-03); username `qa+$QA_TAG-locked@test.local`, full name `QA Locked $QA_TAG`, department `QA`
- stacker: registered — employee created through the proxy in the stack's database (BE-04); username `qa+$QA_TAG-stacker@test.local`, full name `QA Stacker $QA_TAG`, department `QA`
- jammed: registered — employee locked by six concurrent wrong passwords through the proxy (BE-05); username `qa+$QA_TAG-jammed@test.local`, full name `QA Jammed $QA_TAG`, department `QA`
- agent: existing — Helpdesk agent (role `agent`, `qa.users.agent`), the seeded demo agent of the dev API, used in BE-02 and BE-03. PatchPoint logs in by username, so `$QA_AGENT_EMAIL` holds it; qa-redact masks that value in BE output, so no scenario asserts the agent's username.

Anonymous requests send no credential: the health requests, and the logins of the never-registered usernames `qa+$QA_TAG-ghost<NNN>@test.local`, `qa+$QA_TAG-rush<NNN>@test.local` and `qa+$QA_TAG-dash<NNN>@test.local` (NNN = 001…120) in BE-02.

## Detected Tools
- Playwright MCP: available (OMP built-in browser)
- HTTP client: curl (httpie unavailable); jq and perl JSON::PP available
- Store clients: sqlite3 and psql available; mysql and redis-cli unavailable. State Checks use the SQLite store `patchpoint`.
- Desktop drivers: none

## BE Test Scenarios

BE-01–BE-03 run against the dev API (`backend`), BE-04 and BE-05 against the API behind the reverse proxy (`stack`). Every request sends `Content-Type: application/json`; "in under 1.0 s" refers to curl's `time_total`.

### BE-01: The dev API's database is in WAL mode, and its write paths commit
- **Area:** WAL switch in `init_db` (backend/app/database.py:283-286) under the API's write paths — login-failure record, registration, session, ticket
- **Target:** backend
- **Writes:** yes
- **Preconditions:** POST `/api/auth/register` `{"username": "qa+$QA_TAG-walker@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Walker $QA_TAG", "department": "QA"}` (`201`); record the account.
- **Steps:**
  1. Send the main request; record status, `detail` and `time_total`.
  2. GET `/api/health` five times in a row; record each status and `time_total`.
  3. POST `/api/auth/register` `{"username": "qa+$QA_TAG-walker2@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Walker2 $QA_TAG", "department": "QA"}`; record the account, its status and `time_total`.
- **Method:** POST /api/auth/login
- **Headers:** `Content-Type: application/json`
- **Payload:** `{"username": "qa+$QA_TAG-walker@test.local", "password": "Wrong-Password-12345"}`
- **Expected:** `401` `{"detail": "Invalid username or password"}` in under 1.0 s, with the attempt recorded before the password check (backend/app/routers/auth.py:104-108) (backend/app/routers/auth.py:127-139); each health request `200` `{"status": "ok"}` in under 1.0 s (backend/app/routers/health.py:10-14); the step-3 registration `201` with `role` `employee` in under 1.0 s (backend/app/routers/auth.py:45) (backend/app/routers/auth.py:57) (backend/app/routers/auth.py:83); none of them is `500` `{"detail": "Internal server error", …}` (backend/app/main.py:38-42)
- **State Check:** patchpoint: SELECT json_object('journal_mode', journal_mode) FROM pragma_journal_mode → {"journal_mode": "wal"}
- **State Check:** patchpoint: SELECT json_object('n', COUNT(*)) FROM login_failures WHERE username = 'qa+$QA_TAG-walker@test.local' → {"n": 1}
- **State Check:** patchpoint: SELECT json_object('n', COUNT(*)) FROM users WHERE username IN ('qa+$QA_TAG-walker@test.local', 'qa+$QA_TAG-walker2@test.local') AND role = 'employee' → {"n": 2}
- **Edge cases:**
  - The step-3 registration payload again: `409` `{"detail": "Username is already taken"}`, not `500` — the duplicate username fails the insert, which is rolled back (backend/app/routers/auth.py:59-65) (backend/app/database.py:165-167)
  - POST `/api/auth/login` `{"username": "qa+$QA_TAG-walker@test.local", "password": "$QA_NEW_PASSWORD"}` and retain the `session` cookie, then POST `/api/tickets` with that cookie and `{"title": "WAL $QA_TAG", "description": "Written to the WAL-mode database", "category": "other", "priority": "low"}`: the login `200` with `user.role` `employee` and a `set-cookie` header (value masked), since one failure is below the lockout of five (backend/app/routers/auth.py:141-154) (backend/app/config.py:25); then the ticket `201` with `status` `open` — the session insert, the session refresh and the ticket insert commit (backend/app/sessions.py:26-46) (backend/app/sessions.py:78-83) (backend/app/routers/tickets.py:104-130)

### BE-02: Endpoints that do not hash answer at once while 120 password checks queue
- **Area:** the four hashing slots (backend/app/security.py:12-20) and the coroutine dependencies `get_settings` and `get_db` (backend/app/dependencies.py:16-26) — `GET /api/health`, `GET /api/tickets` and `POST /api/auth/register` during a burst of `POST /api/auth/login`
- **Target:** backend
- **Writes:** yes
- **Preconditions:** none; the usernames `qa+$QA_TAG-ghost001@test.local` … `qa+$QA_TAG-ghost120@test.local` are never registered.
- **Steps:**
  1. Send 120 POST `/api/auth/login` requests concurrently, all started within about 0.5 s, with `{"username": "qa+$QA_TAG-ghost<NNN>@test.local", "password": "Wrong-Password-12345"}` for NNN = 001…120, each with `-m 60`; record each status, `detail` and `time_total`. More than 40 of them are then in flight, the token count of AnyIO's default thread limiter (backend/.venv/lib/python3.14/site-packages/anyio/_backends/_asyncio.py:3257).
  2. From t ≈ 0.5 s after the first login, send GET `/api/health` eight times, 0.2 s apart, each with `-m 10`; record each status and `time_total`.
  3. Wait until every login has answered.
- **Method:** GET /api/health
- **Expected:** every health sample `200` `{"status": "ok"}` in under 1.0 s, and every login `401` `{"detail": "Invalid username or password"}` with no `429`, no `5xx` and no timeout or connection error — health resolves only coroutine dependencies, so it needs no thread-pool token while the logins wait for one of the four hashing slots inside their worker threads (backend/app/dependencies.py:16-26) (backend/app/security.py:31-40)
- **State Check:** patchpoint: SELECT json_object('n', COUNT(*)) FROM login_failures WHERE username LIKE 'qa+$QA_TAG-ghost%' → {"n": 120}
- **Edge cases:**
  - A second burst like step 1 with `qa+$QA_TAG-rush<NNN>@test.local`; at t ≈ 0.5 s POST `/api/auth/register` `{"username": "qa+$QA_TAG-burst@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Burst $QA_TAG", "department": "QA"}` with `-m 60` and record the account: the registration `201` with `role` `employee` — its hash waits for a slot and then completes — and every burst login `401` (backend/app/routers/auth.py:45-48) (backend/app/security.py:26-28)
  - Before a third burst, POST `/api/auth/login` `{"username": "$QA_AGENT_EMAIL", "password": "$QA_AGENT_PASSWORD"}` (`200`) and retain the agent's `session` cookie; then a burst like step 1 with `qa+$QA_TAG-dash<NNN>@test.local`, and at t ≈ 0.5 s GET `/api/tickets` with the agent's cookie: `200` with a JSON array of at least 3 tickets in under 1.0 s — the session check and the ticket list run on the event loop without a pool token (backend/app/dependencies.py:32-49) (backend/app/routers/tickets.py:133-154)

### BE-03: Twenty concurrent wrong passwords stop at the lockout in the single `make run` process
- **Area:** `POST /api/auth/login` lockout (backend/app/routers/auth.py:94-108) in the one uvicorn process that `make run` starts with `--workers 1` (Makefile:22)
- **Target:** backend
- **Writes:** yes
- **Preconditions:** POST `/api/auth/register` `{"username": "qa+$QA_TAG-locked@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Locked $QA_TAG", "department": "QA"}` (`201`); record the account.
- **Steps:**
  1. Send the main request 20 times concurrently, all started within about 0.2 s; record each status, `detail` and `retry-after` header.
- **Method:** POST /api/auth/login
- **Headers:** `Content-Type: application/json`
- **Payload:** `{"username": "qa+$QA_TAG-locked@test.local", "password": "Wrong-Password-12345"}`
- **Expected:** exactly five `401` `{"detail": "Invalid username or password"}` and fifteen `429` `{"detail": "Too many failed login attempts. Try again later."}`, each `429` with the header `retry-after` `900`, and no other status — the lockout check and the counted attempt run with no `await` between them, so in one event loop concurrent guesses cannot pass the check together (backend/app/routers/auth.py:94-108) (backend/app/config.py:25-26)
- **State Check:** patchpoint: SELECT json_object('n', COUNT(*)) FROM login_failures WHERE username = 'qa+$QA_TAG-locked@test.local' → {"n": 5}
- **Edge cases:**
  - `{"username": "qa+$QA_TAG-locked@test.local", "password": "$QA_NEW_PASSWORD"}` (the correct password): `429` with the same body and `retry-after` `900` — the check runs before the password is verified (backend/app/routers/auth.py:94-102)
  - `{"username": "$QA_AGENT_EMAIL", "password": "$QA_AGENT_PASSWORD"}`: `200` with `user.role` `agent` — the lockout applies to one username only (backend/app/sessions.py:104-111)

### BE-04: Sign-up, sign-in and a ticket through the proxy on the rebuilt API image
- **Area:** the API container behind the proxy — image with `--workers 1`, SQLite in WAL mode on the `api-data` volume of the read-only container: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/tickets`, `GET /api/tickets`
- **Target:** stack
- **Writes:** yes
- **Preconditions:** none. Send every `/api/auth/*` request of this scenario at least 7 s after the previous one through the proxy: login and registration share one per-client limit of 10 per minute with a burst of 5 (deploy/proxy/templates/includes/patchpoint-app.conf.template:28-36) (deploy/proxy/Dockerfile:48-49).
- **Steps:**
  1. Send the main request; record the account.
  2. 7 s later, POST `/api/auth/login` `{"username": "qa+$QA_TAG-stacker@test.local", "password": "$QA_NEW_PASSWORD"}`; retain the `session` cookie.
  3. POST `/api/tickets` with that cookie and `{"title": "Stack WAL $QA_TAG", "description": "Written through the proxy", "category": "other", "priority": "low"}`.
- **Method:** POST /api/auth/register
- **Headers:** `Content-Type: application/json`
- **Payload:** `{"username": "qa+$QA_TAG-stacker@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Stacker $QA_TAG", "department": "QA"}`
- **Expected:** `201` with `role` `employee` (backend/app/routers/auth.py:45) (backend/app/routers/auth.py:57) (backend/app/routers/auth.py:83); then the login `200` with `user.role` `employee` and a `set-cookie` header (value masked) (backend/app/routers/auth.py:141-154); then the ticket `201` with `status` `open` and `title` `Stack WAL $QA_TAG` (backend/app/routers/tickets.py:104-130) — the container commits these writes to its WAL-mode database on the `api-data` volume (backend/app/database.py:283-287) (compose.yaml:31-39)
- **Edge cases:**
  - GET `/api/tickets` with the retained cookie: `200` with exactly one ticket, whose `title` is `Stack WAL $QA_TAG` and `status` `open` — an employee lists only their own tickets (backend/app/routers/tickets.py:47-57)
  - 7 s after the login, the main request again: `409` `{"detail": "Username is already taken"}` — the failed insert is rolled back (backend/app/routers/auth.py:59-65)

### BE-05: Six concurrent wrong passwords through the proxy stop at the lockout
- **Area:** `POST /api/auth/login` lockout in the single uvicorn process of the API image (backend/Dockerfile:44-46), reached through the proxy's auth limit
- **Target:** stack
- **Writes:** yes
- **Preconditions:** At least 7 s after the previous `/api/auth/*` request through the proxy, POST `/api/auth/register` `{"username": "qa+$QA_TAG-jammed@test.local", "password": "$QA_NEW_PASSWORD", "full_name": "QA Jammed $QA_TAG", "department": "QA"}` (`201`); record the account. Then send no `/api/auth/*` request through the proxy for 40 s, so that the shared limit admits six requests at once — one plus a burst of 5 with `nodelay` (deploy/proxy/templates/includes/patchpoint-app.conf.template:28-31) (deploy/proxy/Dockerfile:48-49).
- **Steps:**
  1. Send the main request 6 times concurrently; record each status, `detail` and `retry-after` header.
- **Method:** POST /api/auth/login
- **Headers:** `Content-Type: application/json`
- **Payload:** `{"username": "qa+$QA_TAG-jammed@test.local", "password": "Wrong-Password-12345"}`
- **Expected:** exactly five `401` `{"detail": "Invalid username or password"}` and one `429` `{"detail": "Too many failed login attempts. Try again later."}` with `retry-after` `900` — the API's lockout, which the proxy passes through unchanged, never a sixth `401` and not the proxy's `{"detail": "Too many requests, try again later"}`; the image starts one uvicorn process regardless of `WEB_CONCURRENCY`, so the lockout check and the counted attempt cannot interleave across processes (backend/Dockerfile:44-46) (backend/app/routers/auth.py:94-108)
- **Edge cases:**
  - 7 s later, `{"username": "qa+$QA_TAG-jammed@test.local", "password": "$QA_NEW_PASSWORD"}`: `429` with the API's lockout body and `retry-after` `900` (backend/app/routers/auth.py:94-102) (deploy/proxy/templates/includes/patchpoint-app.conf.template:6-11)
  - 7 s after that, the main request again: `429` with the API's lockout body, not `401` — the lock lasts the 15-minute window (backend/app/sessions.py:104-111) (backend/app/config.py:25-26)

## Out of harness scope
- One uvicorn process when `WEB_CONCURRENCY=4` is set, in the image (backend/Dockerfile:44-46) and in `make run` (Makefile:22) — the process count and the `Started server process` lines are visible only in the process table and the server log, and starting the API with other environment variables is service bring-up; `scripts/stack_smoke.sh` counts the processes with `docker top`.
- At most four concurrent Argon2 computations and the API container's memory below `mem_limit: 1g` (backend/app/security.py:12-20) (compose.yaml:44-45) — computations in progress and container memory are not HTTP or database surfaces, and through `stack` the proxy's auth limit lets at most six password requests reach the API at once; BE-02 checks the bound's effect on other endpoints on `backend`.
- The API container's `HEALTHCHECK` staying healthy during a password burst (backend/Dockerfile:40-41) — the container health status is visible only to `docker inspect`, and the proxy's auth limit keeps such a burst away from the stack API; BE-02 checks `GET /api/health` on `backend`.
- API writes (failure record, registration, session, ticket) answering in under 1 s while an outside `sqlite3` reader holds `BEGIN` + `SELECT` (backend/app/database.py:283-286) (backend/app/routers/auth.py:104-108) — a read transaction held open during HTTP requests needs a background store-client process, and BE testers run only HTTP requests and one-shot read-only State Checks; `test_login_is_not_blocked_by_an_external_read_transaction` asserts the login's `401` under such a reader (backend/tests/test_database.py:137-154).
- WAL mode of the stack's database in the `api-data` volume (backend/app/database.py:286) — no store is configured for that file and reading it needs `docker compose exec`; BE-04 covers its writes through the proxy.
- A commit waiting out the now explicit 5 s busy timeout (backend/app/database.py:14) (backend/app/database.py:119-125) — in WAL mode only another writer or a blocking checkpoint can hold a commit, and the harness runs read-only queries.
