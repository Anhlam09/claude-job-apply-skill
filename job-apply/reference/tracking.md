# Application log, outcomes and resume track record

The log is `profile/applications.csv`, which is gitignored. It needs a setup that
can write files (Claude Code or another terminal agent). On Claude.ai or the
desktop app, show each row as a CSV line for the user to keep in their own sheet,
and ask them to paste the sheet when they report an outcome or want the track
record. The outcome tracking is adapted from `/outcome` in
[ai-job-search](https://github.com/MadsLorentzen/ai-job-search).

## The log

```text
date,company,role,url,resume,fit,channel,deadline,status,stage,status_date,notes
2026-12-11,Acme,ML Engineer,https://job-boards.greenhouse.io/acme/jobs/123,SWE,72,referral,2026-12-20,applied,applied,2026-12-11,submitted via Aside - confirmation 4821
```

| Column | Value |
|---|---|
| `date` | day the application went out (YYYY-MM-DD) |
| `resume` | the resume block's name (`SWE`, `PM`), or `tailored:<file>` for a per-company copy |
| `fit` | overall score from the fit check, blank if skipped |
| `channel` | `cold`, `referral`, `recruiter`, `warm intro` or `other`. Ask once if unknown, don't guess |
| `deadline` | the posting's closing date, blank if none |
| `status` | one of the statuses below |
| `stage` | furthest stage reached: `applied`, `screen`, `interview` or `offer`. Only moves forward, so a rejection after an interview keeps `interview` |
| `status_date` | day the status last changed |

No commas or quotes inside fields (use ` - ` or `;`).

**Older files.** If the header is missing columns, rewrite the header with the full
list and pad old rows with empty fields in the right positions. Never drop or reorder
an old value. Show the user the new header once.

**When to write a row:**
- After a submit through Aside (`aside.md` step 6).
- When the user says they submitted the copy-paste answers themselves ("done",
  "submitted it"): ask "Log it as applied with the <name> resume?" and write it on
  yes.

**Duplicates.** Before writing answers or filling, check for a row with the same
company and role (case-insensitive) or the same URL. If one exists, show its date and
status and ask before going on.

## Statuses

`applied` -> `screen` (recruiter call) -> `interview` (any technical, hiring-manager
or onsite round) -> `offer`. Ending states: `rejected`, `withdrawn`, `ghosted`.

`ghosted` is never set on its own. It is offered, see the stale sweep below.

## Recording an outcome

When the user reports news ("Acme rejected me", "got a recruiter call from Acme",
"onsite with Acme next week"):

1. Find the row (company, then role; if several match, list them and ask).
2. Update `status` and `status_date`, raise `stage` if this is further than before,
   and append a short dated note (`2026-12-18 recruiter screen booked`). Statuses
   only move forward, except that any state can go to `rejected` or `withdrawn`.
3. Confirm in one line: `Acme - ML Engineer: applied -> screen (SWE resume)`.

**Stale sweep** ("what's pending?", "clean up my applications"): list rows still
`applied` with no change for 21+ days, oldest first, and ask which to mark `ghosted`,
which to follow up on, and which to leave. Change nothing without an answer.

## Resume track record

On "how are my resumes doing?", and during a close call in `resume-select.md`:

```markdown
| Resume | Sent | Response (screen+) | Interview+ | Pending |
|---|---|---|---|---|
| FDE | 14 | 5 (36%) | 4 (29%) | 3 |
| SWE | 10 | 1 (10%) | 1 (10%) | 6 |
```

- **Sent** = rows with that resume. **Response** = `stage` is `screen` or further.
  **Interview+** = `stage` is `interview` or `offer`. **Pending** = status still
  `applied` and under 21 days old. An `applied` row older than 21 days counts as no
  response. Rows from older files without `stage`: take it from the status and the
  notes.
- Rates use only decided rows (sent minus pending), and the table says so.
- Fewer than 5 decided rows for a resume: show the counts without a percentage and
  say the sample is too small.
- Group `tailored:` rows under their track when the file name or notes make it
  clear, otherwise as "Tailored".
- Different resumes go to different kinds of roles. Say so once: the table compares
  how each did on its own roles, not which resume is better in general.
- Split by `channel` when asked. A referral outweighs most resume differences.
