# Picking the resume for a posting

The profile can hold several resumes, one per kind of role (SWE, PM, data science,
forward-deployed...). Before writing answers or filling a form, pick the one that
fits this posting best, say which one and why, and use it for everything after:
the answers, the overrides and the upload.

## 1. Load the resume list

Read every `### Resume: <name>` block in the profile's `## Resumes` section. Each has
`File`, `Use for`, optional `Keywords`, `Default` and optional `Overrides`.

- **Resolve paths.** An absolute `File` is used as is. A bare file name is looked up
  in `Resume folder`, or in `profile/resumes/` when that line is missing.
- **Check the files.** `ls` each path. A missing file is reported by name
  ("PM: pm.pdf not found") and that resume is skipped. Never fall back to another
  resume without saying so.
- **Old profiles.** A profile with only a `Resume file:` line has one resume, named
  after the file, used as the default.
- **Pasted or attached resume.** If the user gives a resume in the conversation, use
  that one for this application and skip the picking.

## 2. The user's choice wins

If the user names a resume ("use my PM resume", "apply with the SWE one"), use it.
Match the name loosely (`pm`, `PM resume`, `product` all match `### Resume: PM`). If
it matches none, list the names and ask. Skip to step 5.

## 3. Score each resume against the posting

Keep this quick. It is a sort, not a review.

1. **Role match (the main signal).** Compare the posting's title and its first
   paragraph with each resume's `Use for` list. Same role family = strong match
   ("Senior Backend Engineer" vs `software engineer, backend`). Adjacent family =
   weak match ("Solutions Engineer" vs `software engineer`). Nothing in common = no
   match.
2. **Must-have coverage.** Take the posting's must-have requirements (the list the
   fit check uses) and count how many each resume's text shows. Extract the text
   with `pdftotext -layout <file> -`, or read the file. Count only what the resume
   says, not what the person might know. `Keywords` lines help break ties but never
   count as coverage on their own.
3. **Rank** by role match first, then by must-have coverage.

## 4. Decide

- **Clear winner** (best role match, and it covers at least as many must-haves as
  any other): use it.
- **Close call** (two resumes with the same role match within one must-have of each
  other), or the user asked for the strongest option: run
  `reference/resume-review.md` on both against this posting with the same weights,
  and use the higher score.
- **No resume matches the role:** use the `Default: Yes` resume. If the profile says
  `Ask me before using a resume when no block matches the role? Yes`, ask first, and
  mention that the fit check may flag the role.

## 5. Tell the user, in one line, before the answers

```markdown
**Resume:** PM (`pm.pdf`). Matches "Product Manager, Growth" and shows 6 of 8 must-haves. Next best: SWE, 4 of 8. Say "use SWE" to switch.
```

With only one resume, write `**Resume:** <name> (<file>)` and nothing else.

## 6. Use the picked resume everywhere

- **Answers.** The picked resume is "the resume" for the fit check, every free-text
  answer and every fact check. Never mix in claims from another resume: the
  employer only sees the uploaded one, and the answers must not contradict it.
- **Overrides.** Each line under the picked resume's `Overrides` replaces the general
  profile value for this application (title, years of relevant experience, "Why this
  kind of role", cover letter). A line that is missing or still `<FILL ME>` falls
  back to the general profile.
- **Uploads.** Upload the picked resume's file, and its cover letter if it has one,
  otherwise the general `Cover letter file`.
- **Log.** Write the resume's name in the `resume` column of
  `profile/applications.csv`.

## Switching later

When the user switches resumes after answers are written, re-run steps 5 and 6 and
regenerate every answer that came from the resume: years of experience, "Why this
role?", achievements and any screening answer that cites experience. Show what
changed. If the form is already filled in Aside, re-upload the new file, re-check the
fields the site parsed from it, and treat it as a change after approval: any earlier
"yes" is spent.

## Adding or editing a resume

When the user says "add my data science resume at ~/cv/ds.pdf for data scientist
roles", append a `### Resume: Data science` block to `profile/profile.local.md` with
`File`, `Use for`, and `Keywords` taken from the resume's own skills section, and set
`Default: No`. Show the block and confirm it. Never change another block's `Default`
without being asked.
