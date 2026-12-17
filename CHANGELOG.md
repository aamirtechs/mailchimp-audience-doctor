# Changelog

## Unreleased

* Add hygiene breakdowns by opt-in source and top tag for contacts,
  stale subscribers, rating-1 subscribers, missing consent proof
  and cleanup candidates. JSON keys are emitted only when the
  corresponding optional CSV column exists; text reports show
  the same breakdowns.
* Add coverage for two sources, tag breakdowns and absent columns.


## 1.0.0 - 2026-12-17

Initial release.

* Offline audit of one Mailchimp audience CSV export, one
  contact per row. Only the email column is required; header
  matching is case-insensitive and accepts the Mailchimp export
  labels (Email Address, First Name, Email Marketing Status,
  Member Rating, Opt-in Date, Opt-in Source, Date Added, Last
  Updated, Tags) as well as snake_case. A file with no email
  column is rejected with exit 2. Absent optional columns
  switch their checks off.
* Staleness is judged as of the newest date in the file by
  default, printed in every report, with `--as-of` to
  override, so the same export always audits the same way.
* Errors: missing email, invalid email syntax, duplicate
  email after case folding, cleaned contacts still in the
  audience, rows with more cells than the header.
* Warnings: obvious domain typos from a small built-in list
  with the likely correction, same inbox after plus-tag
  stripping, duplicate phone under a different email,
  unsubscribed, non-subscribed and archived contacts still in
  the export, missing or unknown status, VIP on a
  not-mailable contact, VIP with a member rating of 1 or 2,
  unknown VIP values, rating 1 subscribers, invalid or
  missing member rating, missing, placeholder or
  email-local-part first names, missing, duplicated, excess
  or case-variant tags (minority spelling only), missing or
  unknown language, plain-text subscribers, unknown email
  type, invalid phone shape with international formats
  accepted, invalid, future or implausible birthdays with
  month-day accepted, subscribed contacts with no opt-in date
  or source, opt-in before date added, out-of-order dates,
  stale subscribers (nothing updated, opened or clicked for
  at least `--stale-days`, default 180), role addresses with
  their share of the audience, disposable domains, test
  addresses, bulk import smell (same-day same-source block),
  missing, invalid or future dates.
* Thresholds are inclusive: exactly 180 days silent counts
  as stale. Not-mailable contacts skip the silence checks. A
  subscribed VIP is never a cleanup candidate, however stale
  the record. Free-mail addresses are counted in the summary
  and never flagged.
* Report: contacts, health score (100 minus (100 times
  errors plus 20 times warnings) divided by contacts, floored
  at 0), as-of date and source, subscribed, unique mailable
  and VIP counts, role, disposable and free-mail shares,
  tagged count, average member rating, cleanup candidates and
  estimated mailable after cleaning, by-status, by-source,
  top-tags and top-domains breakdowns, top five fix codes,
  findings grouped by code with row, contact, message and fix
  hint.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--stale-days`, `--bulk-threshold`, `--as-of`,
  `--cleanup-out` with `--suppress-out` as an alias (writes
  cleanup candidates for human review, sends nothing,
  subscribed VIPs never included), `--verbose`,
  `--max-examples`, `--out`. Exit codes 0 clean at the fail
  level, 1 findings at or above it, 2 file or usage error.
* Samples: `samples/clean.csv` (8 contacts, health 100,
  exit 0), `samples/warnings-only.csv` (8 contacts, 0 errors,
  13 warnings, health 68, exit 0 by default and 1 with
  `--strict`), `samples/sample.csv` (24 contacts, 5 errors,
  22 warnings, health 61, exit 1, 11 cleanup candidates,
  estimated mailable falling from 17 to 10 after cleaning).
* Judgment calls: subscribed VIPs are never cleanup
  candidates; free-mail is counted, never flagged; duplicates
  are reported three ways (exact email is an error, plus-tag
  and phone are warnings); tag case variants flag only the
  minority spelling; unknown status, language and email type
  values warn rather than error; typo, disposable and
  free-mail lists are small and built in so nothing leaves
  the machine.
* Zero dependencies, Python 3.9 or newer. 121 tests.
