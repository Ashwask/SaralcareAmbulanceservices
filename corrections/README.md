# Corrections + takedown log

This directory is the public record of every correction and takedown
request received about a record in this directory, and what we did about
it. Keeping the log open is part of the trust contract — anyone can
audit our responsiveness, see which providers contest their records, and
verify that takedowns are honoured.

## What gets logged

- **Corrections** — a provider, hospital, journalist, or member of the
  public reports that a field is wrong (phone number, fare, vehicle
  type, affiliation, address, etc.). We re-verify and update.
- **Takedowns** — a provider requests that their record be removed.
  Per `TAKEDOWN.md` we honour these within 48 hours of receipt.
- **Disputes** — a provider contests the record but does not request
  removal. We mark `status: disputed` and add their side to the file.

## Log format

One file per request, named `YYYY-MM-DD-<short-slug>.md`, with this
frontmatter:

```yaml
---
date_received: 'YYYY-MM-DD'
type: correction | takedown | dispute
record_type: provider | hospital | affiliation
record_id: <id from data/>
reporter_kind: provider | public | journalist | hospital | other
reporter_initials: XX           # never the full name
outcome: updated | removed | disputed-noted | rejected | pending
resolved_at: 'YYYY-MM-DD' | null
---
```

Followed by a short prose note describing what was reported, what we
did, and (for `rejected`) why.

## Channels

- Email `ashwinsk@saralcare.com` with subject `[CORRECTION]`,
  `[TAKEDOWN]`, or `[DISPUTE]`.
- Open a GitHub issue using the correction template.

We acknowledge within 48 hours and aim to resolve within 7 days
(takedowns within 48 hours).

## Current state

No requests received yet. As soon as the first one arrives, it gets
logged here.
