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

## Run the Blood tests

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd blood
blood test
blood check
```

30 tests mirror the original `tests/lib.test.cjs` expectations.

## Not ported (needs a runtime, not pure logic)

- PocketBase storage + auth (§ `pb_hooks`): records, filters, migrations.
- HTTP routes (`pkg/http` equivalents of the 35 `/api/openroster/*` routes).
- Kiosk PIN hashing + pepper chain + lockout state (`std.crypto` in Blood is unaudited pre-alpha).
- Notification/email sending and the Next.js UI.
