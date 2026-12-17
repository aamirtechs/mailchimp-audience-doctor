# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two audience exports

Description: Add a `--diff OLD.csv` flag that compares two
exports by normalised email and reports contacts added,
contacts removed, and contacts whose status, VIP flag, member
rating or tags changed since the old export. A quarterly list
clean then answers "who unsubscribed, who went stale, and what
did the cleanup actually remove" without a spreadsheet
VLOOKUP session. The normal audit of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the clean file
lists the added and removed emails; a status or rating change
on a shared email is reported with old and new values; JSON
gains a `diff` block; running without `--diff` is
byte-identical to today; tests cover added, removed, changed
and unchanged.

## 2. Extend the domain lists from a data file

Title: Load domain typo, disposable and free-mail lists from a data file

Description: The typo, disposable and free-mail domain lists
are small and built in on purpose, but contributors keep
finding new obvious cases, and some teams have house domains
they want treated as role or disposable. Move the lists into a
plain text data file shipped with the package, keep the
built-in defaults when the file is absent, and add a
`--domains-file` flag so a team can supply its own additions
without editing code. No network fetching: the file is local,
like everything else in this tool.

Difficulty: Easy

Acceptance criteria: a fixture with a custom typo domain in
the data file warns with the mapped correction; a missing data
file falls back to the built-in lists; the clean,
warnings-only and sample files report exactly as before;
README and CHANGELOG note the flag; tests cover the custom
file, the fallback and a malformed line.

## 3. Report hygiene by tag and by source

Title: Break stale, rating-1 and cleanup counts down by tag and opt-in source

Description: The summary counts contacts by status, source and
tag, and counts stale and rating-1 subscribers overall, but
not where they came from, so one bad import source or one dead
tag hides inside the total. Report per source and per top tag:
contacts, stale, rating 1, missing consent proof and cleanup
candidates, in the text and JSON reports. That is the table
that decides which signup form or import to fix first.

Difficulty: Easy

Acceptance criteria: a fixture with two sources reports the
exact per-source counts; files without the columns report
exactly as before; JSON gains `by_source_hygiene` and
`by_tag_hygiene` blocks only when the columns exist; tests
cover the two-source fixture and the absent columns.

## 4. Warn on segments the export cannot support

Title: Flag merge-field gaps that break common Mailchimp segments

Description: The audit flags missing first names, tags and
languages one contact at a time, but not the audience-level
consequence: a birthday automation with 40 percent of
subscribers missing a birthday, or a language segment built
on a field that is blank for a third of the list. Add an
audience-level warning when a present optional column is blank
for at least a quarter of subscribed contacts, naming the
column, the blank share and the segment or automation it
undermines.

Difficulty: Medium

Acceptance criteria: a fixture with a quarter of subscribers
missing birthdays warns once at audience level with the exact
share; a fully populated column stays quiet; the three bundled
samples report exactly as before unless a sample crosses the
threshold, in which case README numbers are updated in the
same change; tests cover the threshold boundary and the
absent-column case.
