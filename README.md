# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations, GraphQL on Strawberry, and JWT login with roles (Labs 4-9, "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Copy .env.example to .env and set SECRET_KEY using:
# python -c "import secrets; print(secrets.token_hex(32))"
cp .env.example .env

python -m alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
python -m uvicorn main:app --reload
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Demo users (course passwords; a real project never publishes them):

| E-mail | Role | Password |
| --- | --- | --- |
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected). The `-` cell: the administrator has no student profile, so there is nobody to enroll "for yourself".

| Request | Anonymous | Student | Administrator |
| --- | --- | --- | --- |
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | - |
| `POST /enrollments`, for another | 401 | 403 | 201 |

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; not closed in this lab.

| Route or field | Verdict | How to close it |
| --- | --- | --- |
| `GET /` | by design: public health/welcome endpoint | no need to close it |
| `GET /courses` | by design: the catalog is open to everyone | no need to close it |
| `GET /courses/{id}` | by design: single course page is public | no need to close it |
| `POST /courses/{id}/like` | a hole: an anonymous caller inflates the counter | require `CurrentUser` and enforce one like per user |
| `POST /students` | a hole: anyone can create arbitrary student profiles | require `AdminUser` (or tie to registration flow) |
| `GET /students/{id}` | a hole: leaks a student's profile and e-mail to anyone | require `CurrentUser` + `can_access_student(user, student_id)` |
| `GET /students/{id}/enrollments` | a hole: leaks any student's course list to anyone | require `CurrentUser` + `can_access_student(user, student_id)` |
| `GET /stats/courses` | by design: public aggregate course statistics | no need to close it |
| GraphQL `courses` | by design: public course catalog | no need to close it |
| GraphQL `course` | by design: public course details | no need to close it |
| GraphQL `student` | a hole: exposes student records by id to anonymous callers | add `IsAuthenticated` and check `can_access_student` |
| GraphQL `enrollments` | a hole: returns all students' enrollments without a token | add `permission_classes=[IsAdmin]` |
| GraphQL `Course.enrollments` | a hole: lets anyone enumerate who is enrolled in a course | add `permission_classes=[IsAdmin]` |
| GraphQL `Student.enrollments` | a hole: leaks a student's enrollments to anyone | add `permission_classes=[IsSelfOrAdmin]` |
| GraphQL `enroll` | a hole: anonymous caller can enroll any student (bypasses REST check) | add `IsAuthenticated` and check `can_access_student` in resolver/service |
| GraphQL `likeCourse` | a hole: anonymous caller can inflate course likes | add `permission_classes=[IsAuthenticated]` and track likes per user |

## Threat table

| Where | What can break | How it is covered | How I checked |
| --- | --- | --- | --- |
| The login form | User enumeration via error message or timing; brute-force password guessing | `auth.py` returns the same 401 `"Incorrect email or password"` with `WWW-Authenticate: Bearer` and always verifies `DUMMY_HASH` when user is missing | `try_auth.py` (6 of 6); Experiment 2 (`try_timing.py`: 55.9 ms vs 56.2 ms with `DUMMY_HASH`, 3.9 ms vs 52.8 ms without it) |
| Passwords and the key | Password database leak; weak or hardcoded JWT signing key leaked in git | `security.py` uses Argon2id (`PasswordHash.recommended()`); `config.py` requires `secret_key` (`min_length=32`, no default); `.env` is in `.gitignore` | `check_users.py` (4 of 4); Experiment 1 (`Field required`, `at least 32 characters`, 51 ms hash, unique salts) |
| Token and role | Forged, expired, unsigned (`alg: none`), or edited tokens; stale admin role after demotion | `security.py` enforces `algorithms=["HS256"]`, `issuer`, `require=["exp","sub","iss"]`, `int(sub)`; `auth.py` loads `User` from DB on every request | Experiment 3 (`try_tokens.py`: 9 of 9; 3 of 9 when `verify_signature=False`); Experiment 4 (`200 -> 403 -> 200` on same token) |
| Permissions on objects | BOLA (enrolling another student), forgotten routes, reading private fields via alternate GraphQL paths | `main.py` checks `AdminUser` and `can_access_student`; `graphql_api.py` attaches `IsSelfOrAdmin` on nullable `Student.email`, `IsAdmin` on `students`, `IsAuthenticated` on `me`; scanners find remaining open spots | `try_access.py` (14 of 14); Experiment 5 (`13 of 14` without owner check); `try_graphql_access.py` (9 of 9); Experiment 6; `scan_routes.py` and `scan_graphql.py` |
| Cookie and Next.js | XSS stealing token from `localStorage`; CSRF; forged `session` cookie bypassing middleware | `lib/session.ts` sets `httpOnly`, `secure`, `sameSite: "lax"`, `path: "/"`, `maxAge: 900`; `proxy.ts` does quick redirect and `lib/dal.ts` `verifySession()` verifies token via `GET /me` | Manual browser check (DevTools flags + empty `document.cookie`); Experiment 7 (forged cookie rejected with 307 after API 401) |
| Logout and lifetime | Stolen JWT stays valid after user clicks "Log out" | Short 15-minute `exp` limits exposure; "Log out" deletes the browser `session` cookie so the browser loses access immediately | Experiment 8 (copied token still returns 200 on `GET /me` until `exp`) |

Deliberately not closed:

- **Limiting login attempts:** Currently there is no rate limit beyond Argon2id's ~55 ms per attempt. Keeping a counter in process memory breaks as soon as multiple server workers/processes run (each process has its own counter, multiplying allowed attempts by the worker count), so the counter should live in a shared store such as Redis (with TTL) or a database table. Limiting by a single e-mail address alone is dangerous because an attacker can intentionally fail logins for a victim's e-mail and lock them out (denial of service); a better design combines per-IP and per-(IP, e-mail) limits with progressive backoff.
- **The token after "Log out":** Clicking "Log out" guarantees that the session cookie is deleted from the user's browser and `/account` can no longer be opened there, but it does **not** guarantee that a previously stolen token stops working before its 15-minute `exp`. For this project I would pick a `token_version` counter on the `users` table (incremented on logout-all and checked against a `ver` claim): because `get_optional_user` already runs `db.get(User, user_id)` on every request, checking `user.token_version != version` adds zero extra database queries while allowing immediate revocation.

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
| --- | --- | --- | --- | --- |
| 1 | no key, a short key; two hashes of one password | `Field required`; `String should have at least 32 characters`; Argon2id took 51 ms, `h1 == h2` was `False` (`$argon2id$v=19$m=65536,t=3,p=4`) | `secret_key` has no default and `min_length=32`; Argon2id generates a fresh random salt per hash and is intentionally slow (unlike fast SHA-256) | Restored the 64-char `SECRET_KEY` in `.env` |
| 2 | login time with and without `DUMMY_HASH` | With `DUMMY_HASH`: unknown 55.9 ms vs known 56.2 ms. Without `DUMMY_HASH`: unknown 3.9 ms vs known 52.8 ms (13.5x faster) | Returning early when `user is None` skipped Argon2id verification, revealing which e-mails exist | Restored `auth.py` with `git restore auth.py` so `DUMMY_HASH` is always verified |
| 3 | nine forged tokens; signature check turned off | With check on: 9 of 9. With `verify_signature=False`: 3 of 9; `expired`, wrong key, wrong `iss`, `no exp`, `payload edited`, and `alg none` all returned 200 (the last two as `admin@example.com`) | Disabling signature verification also disabled `exp`/`iss` validation and let anyone forge `sub: "1"` | Restored `security.py` with `git restore security.py` (9 of 9 again) |
| 4 | the role changes in the database, the token is the same | Admin demoted to student: `200 -> 403 -> 200`; student promoted to admin: `403 -> 200 -> 403` using the exact same JWT | `get_optional_user` loads `User` from PostgreSQL on every request, so role comes from DB, not the token | Restored original roles in DB (`admin` and `student`) |
| 5 | the owner check in `POST /enrollments` removed | `try_access.py` dropped to 13 of 14: `POST /enrollments, for another` returned `201 (want 403)` | Without `can_access_student`, any logged-in student could enroll another student by passing their `studentId` (BOLA) | Restored `main.py` with `git restore main.py` (14 of 14 again) |
| 6 | the path closed, not the field; the closed field not nullable | (a) Opening `Student.email` dropped `try_graphql_access.py` to 7 of 9 (`student(2).email` and `enrollments -> student.email` leaked e-mails). (b) Removing `| None` dropped it to 7 of 9 (`?`) because denying `email` nulled the whole `student` / `data` | Closing only `Query.students` leaves alternate graph paths open; a non-nullable denied field bubbles `null` up to the nearest nullable parent. Protection sits on the **field of a type**, not on the **root query path** | Restored `graphql_api.py` with `email: str | None = strawberry.field(permission_classes=[IsSelfOrAdmin])` (9 of 9 again) |
| 7 | a forged cookie; protection only in `proxy.ts` | Without cookie: `307 -> /login` (no API log). With forged `session=forged.token.value`: `proxy.ts` passed it to the page, `verifySession()` called `GET /me` -> `401` -> `307 -> /login`. Removing `verifySession()` let the forged cookie open `/account` with `200` | `proxy.ts` only checks cookie presence for fast UX redirect; real verification happens in `verifySession()` | Restored `app/account/page.tsx` with `verifySession()` |
| 8 | the token after "Log out" | After clicking "Log out", the `session` cookie disappeared and `/account` redirected to `/login`, but calling `GET /me` with the copied token still returned `200` | JWT is stateless: deleting the cookie removes it from the browser, not from the server, so it stays valid up to 15 minutes (`exp`) | Documented guarantee vs non-guarantee; implemented server-side revocation (`token_version`) on the `lab9-extras` bonus branch |

## Decisions

- **Role read from the database on every request:** Reading `User` via `db.get(User, user_id)` on each authenticated request costs one extra primary-key `SELECT` per request (which is why `try_n_plus_1.py` increased from 3 to 4 SQL queries). In return, role changes and account deletions take effect immediately without waiting for the 15-minute token to expire, which is an easy trade-off for this API.
- **Nullable closed GraphQL field on the type, not the root query:** Hanging `IsSelfOrAdmin` directly on `Student.email` protects the field regardless of how a client reaches `Student` (`students`, `student(id)`, or `enrollments -> student`). Making `email` nullable (`str | None`) ensures that when access to one student's e-mail is denied, GraphQL replaces only that field with `null` and adds an error entry, instead of nulling the entire `student` object or the whole `data` payload.
- **Two-layer check in Next.js (`proxy.ts` + `verifySession()`):** `proxy.ts` runs before rendering and only checks whether a `session` cookie exists, giving unauthenticated visitors an instant redirect without hitting the API. Because any client can send a forged `session` cookie, `proxy.ts` alone is not security ? `verifySession()` sits next to the data in the Data Access Layer and validates the JWT signature, expiry, and database user against `GET /me`.

## Bonus

### Task 1: Closed by default (`APIRouter(dependencies=[Depends(get_current_user)])`)

- Added a temporary `/secret` route to a protected router (`APIRouter(dependencies=[Depends(get_current_user)])`): anonymous requests returned `401` (`WWW-Authenticate: Bearer`) and authenticated requests returned `200 {"ok": true}`, without writing any auth code inside the route handler itself.
- Routes to move into the protected router: `GET /me`, `GET /enrollments`, `POST /enrollments`, `POST /courses/{course_id}/like`, `POST /students`, `GET /students/{student_id}`, `GET /students/{student_id}/enrollments`.
- Routes that stay public outside the router: `GET /`, `GET /courses`, `GET /courses/{course_id}`, `GET /stats/courses`, `POST /auth/login`.

### Task 2: Hashes get old (`verify_and_update`)

- Replaced `verify` with `verify_and_update` in `auth.py`: Daniyar's weak hash (`$argon2id$v=19$m=1024,t=1,p=1$`) was automatically upgraded on login to the recommended parameters (`$argon2id$v=19$m=65536,t=3,p=4$`).
- Re-hashing happens at login because that is the only moment the server has the user's plain-text password.
- Inactive users who do not log in for years keep their old hashes in the database unless their accounts are deactivated or forced to reset passwords.

### Task 3: Log out on all devices (`token_version`)

- Added `users.token_version` (migration `0004`), embedded `ver` into the JWT, checked `user.token_version != version` in `get_optional_user`, and added `POST /auth/logout-all`.
- Verified: `/me` returned `200`, `POST /auth/logout-all` returned `204`, and the same token immediately returned `401` on `/me`; `try_tokens.py` passed `9 of 9 as expected`.
- Trade-off: revokes all tokens for the user immediately with zero extra DB queries, but cannot revoke a single device's token separately. In the frontend, the "Log out" Server Action would call `POST /auth/logout-all` before deleting the cookie.
