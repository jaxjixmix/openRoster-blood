# OpenRoster — Blood rewrite (experimental)

This is a copy of the OpenRoster repository with its core roster/timesheet domain
logic **rewritten in [Blood](https://blood-lang.org)** (`blood-lang`, v0.0.26).

Everything else (Next.js web app, PocketBase hooks/migrations, docs) is the
original code, untouched — the Blood package is a parallel port of the pure
business rules so they can be compiled, tested and reasoned about on their own.

## What is ported

| Blood module | Ported from | Functions |
| --- | --- | --- |
| `blood/dates.blood` | `pb/pb_hooks/lib.js`, `web/src/lib/dates.ts` | `parse_date`, `format_date`, `add_days`, `weekday`, `week_start_date`, `week_key`, `minutes_of_day`, `round2`, `last_day_of_month` |
| `blood/timesheet.blood` | `pb/pb_hooks/lib.js` | `compute_timesheet_hours` (daily → weekly overtime split), `round_minutes`, `leave_days`, `availability_covers` |

Date math uses Howard Hinnant's civil-date algorithms (days-from-civil), so
`add_days`/`weekday` work without a date library.

## Run the Blood tests

```sh
export PATH="$HOME/.blood/bin:$PATH"
cd blood
blood test
blood check
```

11 tests, mirroring the original `tests/lib.test.cjs` expectations
(daily overtime before weekly overtime, weekly cap conversion, availability
windows incl. overnight shifts, leave-day weekday filtering).

## Still to port (the rest of the domain)

- `buildStub` (pay stub lines, tax/deduction rule application, employer taxes)
- `workedMinutesByDay` (punch pairing → daily worked minutes)
- `generatePayPeriods` (weekly / biweekly / semimonthly / monthly calendars)
- `rateOn` / `payLines` (rate history per day)
- `certificationError`, `shiftAssignmentError` (schedule validation)
- HTTP layer: `pkg/http` routes replacing the PocketBase `pb_hooks` endpoints
- Storage: `pkg/sql` + `sql.sqlite` replacing PocketBase collections
