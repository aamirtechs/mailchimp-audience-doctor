# mailchimp-audience-doctor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/aamirtechs/mailchimp-audience-doctor/blob/main/LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/aamirtechs/mailchimp-audience-doctor/issues)

A zero-dependency Python CLI that audits a Mailchimp audience
CSV export offline. Mailchimp bills by contact count and will
happily keep a cleaned address, a VIP who unsubscribed, a
member-rating-1 subscriber from 2019, and a tag spelled two
ways splitting your segments, and nobody notices until the
plan tier jumps, a campaign lands in spam, or a segment sends
to half the people it should. Paid verification services check
mailboxes online. This tool does the offline half they skip:
status contradictions, consent proof, engagement rot, tag
hygiene and duplicates, before the next send or import.

It runs on your own machine, in CI, or inside an agency
script, with no account, no API key and no network. No list
data leaves the machine, which matters when the file is your
whole customer list.

## Install

Requires Python 3.9 or newer. No dependencies beyond the
standard library.

```bash
pip install mailchimp-audience-doctor
```

Or run it straight from the source checkout:

```bash
python3 mailchimp_audience_doctor.py samples/sample.csv
```

## Input

One contact per row. The only required column is the email
address. Optional columns the checks use when present:
first and last name, phone, birthday, email marketing status,
VIP, email type, language, member rating, opt-in date and
source, date added, last updated, last open and click dates,
and tags.

Header matching is case-insensitive and accepts the Mailchimp
export labels (`Email Address`, `First Name`,
`Email Marketing Status`, `Member Rating`, `Opt-in Date`,
`Opt-in Source`, `Date Added`, `Last Updated`, `Tags`) as
well as snake_case. An optional column that is absent entirely
switches its checks off instead of flagging every row.

Staleness is judged as of the newest date in the file by
default, so the same export always audits the same way.
`--as-of YYYY-MM-DD` overrides it, and the report always
prints which date and source it used.

## Usage

```bash
# Audit an audience export (exit 1 if any error is found)
python3 mailchimp_audience_doctor.py audience-export.csv

# CI gate: fail on warnings too
python3 mailchimp_audience_doctor.py export.csv --strict

# A 90 day stale window instead of the default 180
python3 mailchimp_audience_doctor.py export.csv --stale-days 90

# Write cleanup candidates for human review (sends nothing)
python3 mailchimp_audience_doctor.py export.csv --cleanup-out cleanup.csv

# Machine-readable findings for a fixing spreadsheet
python3 mailchimp_audience_doctor.py export.csv --format csv --out findings.csv
python3 mailchimp_audience_doctor.py export.csv --json
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `csv_file` | required | Mailchimp audience CSV path |
| `--format text\|json\|csv` | `text` | Report format; csv is one finding per row |
| `--json` | off | Shortcut for `--format json` |
| `--check` | off | CI gate: exit 1 when any error is found |
| `--strict` | off | Exit 1 on warnings as well as errors |
| `--fail-on error\|warning\|never` | `error` | Fail level; `--strict` and `--check` override it |
| `--stale-days DAYS` | `180` | Days with no update, open or click before a subscriber is stale; exactly this many counts |
| `--bulk-threshold N` | `10` | Same-day same-source contacts needed to flag a bulk import smell, when they are also at least 20 percent of the audience |
| `--as-of YYYY-MM-DD` | newest date in file | Judge staleness as of this date |
| `--cleanup-out FILE` | none | Write cleanup candidates (email, row, status, reasons) to this CSV; nothing is sent anywhere and subscribed VIPs are never included. `--suppress-out` is accepted as an alias |
| `--verbose` | off | Show every finding, not just examples |
| `--max-examples N` | `3` | Example findings per check code in text mode |
| `--out FILE` | stdout | Write the report to a file |

Exit codes: 0 clean at the fail level, 1 findings at or above
the fail level, 2 file or usage error (missing file, or no
email column, so the file is not a Mailchimp audience export).

## Example

Real output from the bundled messy sample
(`samples/sample.csv`, 24 contacts), first 45 lines:

```text
mailchimp-audience-doctor 1.0.0
Contacts: 24
Health score: 61/100
Errors: 5  Warnings: 22
As of: 2026-12-10 (newest date in file)  Stale window: 180 days  Bulk threshold: 10

Subscribed: 20  Mailable (unique): 17  VIP: 3
Role addresses: 1 (4.2 percent)  Disposable domains: 1  Free-mail addresses: 0 (0.0 percent)
With tags: 23  Average member rating: 3.4

Cleanup candidates: 11
Estimated mailable after cleaning: 10 (41.2 percent lower)
Subscribed VIPs are never cleanup candidates, however stale the record.

By status:
  archived: 1
  cleaned: 1
  non-subscribed: 1
  subscribed: 20
  unsubscribed: 1

By opt-in source:
  Import: 7
  Website form: 6
  Checkout: 6
  Landing page: 4

Top tags:
  newsletter: 9
  lead: 8
  customer: 7
  repeat-buyer: 1

Top domains:
  (none): 2
  delta.example.com: 2
  gamma.example.com: 2
  pi.example.com: 2
  acme.example.com: 1

Top fixes:
  not_mailable_contact x3
  bad_row x1
  cleaned_contact x1
  disposable_domain x1
```

Every finding then prints with its row, the contact, what is
wrong, and a fix hint. The sample exits 1. Its 11 cleanup
candidates are the invalid address, the gmial.com typo, the
exact duplicate, the missing email, the cleaned, unsubscribed
and archived contacts, the disposable domain, the stale
subscriber, the rating-1 subscriber and the test address.
Estimated mailable falls from 17 unique subscribed inboxes to
10 after cleaning, 41.2 percent lower, which is the number
that decides whether the next plan tier is real.

The other bundled samples:

* `samples/clean.csv`: 8 contacts, 0 errors, 0 warnings,
  health 100/100, exit 0. It covers a subscribed VIP, free-mail
  addresses (normal on a consumer list, counted but not
  flagged), international phone numbers and month-day
  birthdays.
* `samples/warnings-only.csv`: 8 contacts, 0 errors,
  13 warnings (a gmial.com typo, a disposable domain, a role
  address with no name and no tags, a stale subscriber, a
  rating-1 subscriber, a VIP with a rating of 2, a subscriber
  with no opt-in date or source, a tag case variant, a
  plain-text subscriber and an unknown language), health
  68/100, exit 0 by default and exit 1 with `--strict`.

## What it checks

Errors:

* `missing_email`: a contact with no address, which cannot be
  mailed and still sits in the audience.
* `invalid_email`: address syntax that cannot be a real
  mailbox (missing or doubled @, spaces, consecutive dots,
  implausible top level domain). Syntax only; this tool never
  claims a mailbox exists.
* `duplicate_email`: the same address again after case
  folding, so `CAROL@gamma.example.com` and
  `carol@gamma.example.com` are one person counted twice.
* `cleaned_contact`: status cleaned, meaning Mailchimp
  removed the address after hard bounces. Mailing it again,
  or re-importing it, is how sender reputation and accounts
  get hurt.
* `bad_row`: more cells than the header, the sign of an
  unquoted comma shifting the columns.

Warnings:

* `domain_typo`: an obvious typo of a common domain from a
  small built-in list, for example gmial.com, gmail.con and
  hotmial.com, with the likely correction named.
* `duplicate_plus_tag`: the same inbox once the plus tag is
  removed (`dave+shop@` and `dave@`). A warning, not an error,
  because plus addressing can be deliberate.
* `duplicate_phone`: the same phone number under a different
  email, with formatting and a US country code normalised
  away before comparing.
* `not_mailable_contact`: unsubscribed, non-subscribed or
  archived but still in the export, so exclude from campaigns
  and check whether they still count toward your plan.
* `missing_status`, `unknown_status`: no email marketing
  status, or a value that is not a Mailchimp status.
* `vip_not_mailable`: marked VIP but unsubscribed, archived,
  cleaned or non-subscribed, so VIP segments miss or mislead.
* `vip_low_rating`: marked VIP with a member rating of 1 or 2.
* `unknown_vip_value`: a VIP value that is not yes or no.
* `lowest_rating`: member rating 1 of 5, the lowest
  engagement band Mailchimp assigns.
* `invalid_rating`, `missing_rating`: a rating that is not a
  whole number from 1 to 5, or a subscribed contact with no
  rating at all.
* `missing_first_name`, `placeholder_first_name`,
  `name_is_email_local`: no name for personalisation, filler
  like Test or Unknown, or a name that is just the email local
  part with digits or dots, which reads as a mail merge
  accident in a greeting. A plain name matching the local part
  (Alice at alice@) is normal and never flagged.
* `missing_tags`, `duplicate_tag`, `too_many_tags`,
  `tag_case_variant`: an untagged subscriber that segments
  skip, the same tag twice on one contact, more than 10 tags,
  or a tag spelled with different case than the audience
  majority, which splits segments. Only the minority spelling
  is flagged, once per contact carrying it.
* `missing_language`, `unknown_language`: no language
  recorded, or a value that is not a recognised code or name.
  Region codes like en-GB and full names like English pass.
* `text_only_subscriber`, `unknown_email_type`: a plain-text
  preference that image-led campaigns ignore, or a format
  that is not html or text.
* `invalid_phone`: letters, fewer than 7 digits, or more
  than the 15 digit E.164 limit. International formats pass.
* `invalid_birthday`, `future_birthday`,
  `implausible_birthday`: a birthday that does not parse
  (month-day with no year is accepted, as Mailchimp exports
  it), is in the future, or implies an age over 120.
* `missing_optin_date`, `missing_optin_source`: subscribed
  with no consent date or source in the export, so consent
  cannot be proved from the file.
* `optin_before_added`, `dates_out_of_order`: a consent trail
  that reads backwards.
* `stale_subscriber`: subscribed but nothing updated, opened
  or clicked for at least `--stale-days` (default 180,
  exactly 180 counts). Non-subscribed contacts are skipped;
  they are already flagged.
* `role_address`: info, sales, support and similar local
  parts, with their share of the audience in the summary.
  Shared inboxes rarely engage and often complain.
* `disposable_domain`: a well known throwaway mailbox service
  from a small built-in list.
* `test_address`: example.com style domains and test local
  parts left in the live audience.
* `bulk_import_smell`: at least `--bulk-threshold` contacts
  (default 10) added on one day from one source and at least
  20 percent of the audience, the shape of a purchased or
  migrated list with no consent trail. One finding per block.
* `missing_date_added`, `invalid_date`, `future_date`: dates
  that stop staleness and tenure being judged.

The summary also prints subscribed, unique mailable and VIP
counts, role, disposable and free-mail shares, tagged count,
average member rating, by-status, by-source, top-tags and
top-domains breakdowns, and the cleanup estimate: cleanup
candidates and estimated mailable after cleaning. It is an
estimate from the export, not a Mailchimp invoice.

## Health score

```text
health = max(0, 100 - (100 * errors + 20 * warnings) // contacts)
```

One error per contact scores 0. A clean file scores 100. The
score is a triage number for comparing exports over time, not
a grade.

## Judgment calls

* A subscribed VIP is never a cleanup candidate, however stale
  the record. Archiving a VIP to tidy a report is worse than a
  stale row. The contact can still be flagged for a human
  check-in.
* Free-mail is counted, never flagged. On a consumer audience
  gmail.com is the norm, so the summary prints the free-mail
  share and leaves the judgment to you.
* Duplicates are reported three ways. Exact email after case
  folding is an error. Plus-tag and phone matches are
  warnings, because each can occasionally be legitimate and
  the merge decision is a human one.
* Tag case variants flag only the minority spelling. Flagging
  every contact carrying either spelling would bury the one
  row that needs renaming.
* Thresholds are inclusive: exactly 180 days silent is stale.
  It is configurable with `--stale-days`.
* Not-mailable contacts get their status finding, not a pile
  of silence findings. Staleness only judges subscribers.
* Unknown status, language and email type values are
  warnings, not errors. Exports from other tools carry custom
  values, so the tool asks you to confirm rather than assume.
* The typo, disposable and free-mail lists are small and
  built in, on purpose. They catch the obvious cases offline
  with no network and no blocklist feed to go stale. They do
  not replace mailbox verification for the rest.
* `--cleanup-out` writes a review file and sends nothing.
  Role addresses, plus-tag duplicates and missing-field
  warnings are not candidates, because all can be fixed in
  place. Invalid, mistyped, disposable, test, exact-duplicate,
  cleaned, unsubscribed, archived, stale and rating-1
  non-VIP contacts are.
* The as-of date defaults to the newest date in the file
  rather than today, so re-running last month's export next
  month gives the same answer. The report prints the date and
  where it came from, and `--as-of` overrides.
* Optional columns that are absent entirely switch their
  checks off: no tags column means no missing-tags findings,
  and likewise for rating, VIP, language, dates and source.

## Development

```bash
python3 -m unittest discover -s tests
```

121 tests, zero dependencies. Samples live in `samples/` and
are covered by the test suite, so the numbers in this README
cannot drift silently.

## License

MIT. Copyright (c) 2026 Amir Hussain.
