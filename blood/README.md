# OpenRoster — Blood rewrite (experimental)

This is a copy of the OpenRoster repository with its roster/timesheet/payroll
domain logic **rewritten in [Blood](https://blood-lang.org)** (`blood-lang`, v0.0.26).

Everything else (Next.js web app, PocketBase hooks/migrations, docs) is the
original code, untouched — the Blood package is a parallel port of the pure
business rules so they can be compiled, tested and reasoned about on their own.

## What is ported

| Blood module | Ported from | Functions |
| --- | --- | --- |
| `blood/dates.blood` | `lib.js`, `web/src/lib/dates.ts` | `parse_date`, `format_date`, `add_days`, `weekday`, `week_start_date`, `week_key`, `minutes_of_day`, `round2`, `last_day_of_month`, `to_ms`, `overlaps` |
| `blood/timesheet.blood` | `lib.js` | `compute_timesheet_hours` (daily then weekly overtime), `round_minutes`, `leave_days`, `availability_covers`, `Window` |
| `blood/pay.blood` | `lib.js`, `web/src/lib/rates.ts` | `rate_on`, `pay_lines`, `usual_hours`, `build_stub` (stub lines, tax/deduction rules, employer taxes), `generate_pay_periods` (weekly/biweekly/semimonthly/monthly) |
| `blood/punches.blood` | `lib.js`, `web/src/lib/punches.ts` | `current_punches`, `worked_ms`, `worked_minutes`, `worked_minutes_by_day` (punch pairing, breaks, rounding, shift day attribution), `shift_date` |
| `blood/validation.blood` | `lib.js` | `certification_error`, `shift_assignment_error` (inactive/leave/availability/weekly cap), `distance_meters`, `paid_leave_by_day` |
| `blood/kiosk.blood` | `lib.js` | `pin_is_weak` (4-8 digits, repeats, runs, phone/date hints), `lock_seconds`, `lock_label`, `timestamp` (PocketBase date format) |

Date math uses Howard Hinnant's civil-date algorithms (days-from-civil), so
`add_days`/`weekday` work without a date library.

## HTTP + SQLite layer

`server.blood` runs the API on `pkg/http` with `sql.sqlite` storage — the Blood
stand-in for the PocketBase routes. One binary, no external services.

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd blood
blood build openroster.server.main -o ./openroster
./openroster            # listens on :8080, creates ./openroster.db (WAL)
```

Endpoints (JSON):

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/health` | `{ok, service}` |
| GET | `/api/openroster/employees` | list employees |
| POST | `/api/openroster/employees` | create: `{first_name, last_name, pay_rate, pay_type?, max_weekly_hours?}` |
| POST | `/api/openroster/clock` | punch: `{employee, kind: in\|out\|break_start\|break_end, punched_at, client_id?}` |
| GET | `/api/openroster/punches/{employee}` | punch list, oldest first |
| POST | `/api/openroster/timesheets/generate` | `{employee, start_date, end_date, daily_limit?, weekly_limit?, week_starts_on?}` → computes hours from punches (daily→weekly overtime), stores a draft timesheet, returns `{regular, overtime}` |
| GET | `/api/openroster/timesheets` | stored timesheets |

Modules:

| File | Purpose |
| --- | --- |
| `db.blood` | SQLite DDL (`companies`, `employees`, `punches`, `shifts`, `time_off_requests`, `pay_rates`, `payroll_rules`, `timesheets`) + idempotent `migrate()` |
| `store.blood` | typed queries (`sql.Row`) for employees, punches, timesheets |
| `server.blood` | `@derive(http.Api)` service `Roster`, `Roster.Live` layer over `sql.Db`, `main` (opens `openroster.db`, runs the migration, serves on `ANY_ADDR:8080`) |

`main` provides `std.sys.Host`, `sql.sqlite.Open("openroster.db", .{})`, `Roster.Live` and
`Roster.Http.App`. No auth yet — the PocketBase auth rules are not ported.

## Run the Blood tests

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd blood
blood test
blood check
```

30 tests mirror the original `tests/lib.test.cjs` expectations.

## Not ported yet

- Auth (users, roles, kiosk device auth) — the API endpoints are open.
- Remaining routes: swaps, pay periods generate, payroll preview/run, PTO, shifts, demand.
- Kiosk PIN hashing + pepper chain + lockout state (`std.crypto` in Blood is unaudited pre-alpha).
- Notifications/email and the Next.js UI.
