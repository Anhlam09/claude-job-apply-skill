# Picking the resume for a posting

The profile holds one base resume per track (for example SWE, FDE, PM), and you may
also have copies tailored to one company. Before writing answers or filling a form,
pick the resume that fits this posting best, say which one and why, and use it for
everything after: the answers, the framing, the overrides and the upload.

The order of precedence:

1. A resume the user pasted, attached or named.
2. A tailored copy made for this company (and role).
3. The best-matching base resume.

## 1. Load the resumes

Read every `### Resume: <name>` block in the profile's `## Resumes` section. Each has
`File`, `Use for`, and optionally `Keywords`, `Framing`, `Default` and `Overrides`.

- **Resolve paths.** An absolute `File` is used as is. A bare file name is looked up
  in `Resume folder`, or in `profile/resumes/` when that line is missing.
- **Check the files.** `ls` each path. A missing file is reported by name
  ("PM: pm.pdf not found") and that resume is skipped. Never fall back to another
  resume without saying so. A `.tex` or other source file is not uploadable: say so.
- **Old profiles.** A profile with only a `Resume file:` line has one resume, named
  after the file, used as the default.
- **Not set up yet.** Blocks whose `File` is still `<FILL ME...>` don't count. If no
  block is usable and no resume is attached, ask for one (attach or paste), and
  offer "set up my resumes" (below) so the next application doesn't ask.

## 2. The user's choice wins

A pasted or attached resume is used for this application only. A named one ("use my
PM resume") is matched loosely (`pm`, `PM resume`, `product` all match
`### Resume: PM`). If the name matches nothing, list the names and ask. Go to step 5.

## 3. Look for a tailored copy

Only when the profile has a `## Tailored resumes` section:

- **Folder.** In `Tailored resume folder`, look for PDFs whose file name contains the
  company name, lowercased, spaces and punctuation as `_` or `-` or dropped
  (`acme_corp`, `acmecorp`). Base resume files never count as tailored.
- **Tracker.** If `Tracker CSV` is set, find rows for this company and role
  (case-insensitive) and read the `cv_file` column. A `.tex` path means the `.pdf`
  next to it. Use it only if that PDF exists.
- **Role.** If the company has several tailored copies, prefer one whose file name or
  tracker row matches this role. If it's still ambiguous, list them and ask.
- **Track.** Work out which base resume the copy came from (the tracker's role type,
  the file name, or the resume's own headline) and use that block's `Framing`. If
  unclear, read the framing off the copy itself.

A tailored copy for the same company but a clearly different role (a PM copy for an
engineering posting) doesn't count. Mention it and move on.

If one is found, it is the pick: go to step 5 and show it, with the best base resume
as the runner-up.

## 4. Score the base resumes

Keep this quick. It is a sort, not a review.

1. **Extract the text** of each resume as in `reference/ats-check.md` step 1. Count
   only what the extracted text shows.
2. **Role match (the main signal).** Compare the posting's title and first paragraph
   with each resume's `Use for`. Same role family = strong ("Senior Backend Engineer"
   vs `software engineer, backend`). Adjacent = weak ("Solutions Engineer" vs
   `software engineer`). Nothing in common = none.
3. **Must-have coverage.** Count how many must-haves from the requirements list
   (SKILL.md step 2) each resume's text shows. `Keywords` only break ties; they never
   count as coverage.
4. **Rank** by role match, then coverage.

Decide:

- **Clear winner** (best role match and at least as much coverage as any other):
  pick it.
- **Close call** (same role match, within one must-have): check the track record in
  `reference/tracking.md`. If one resume has 5+ decided applications to similar roles
  and a clearly better response rate, prefer it and say why. Otherwise, for
  engineering, ML and forward-deployed tracks (or when the user wants the strongest
  option), run `reference/resume-review.md` on both with the same weights and pick
  the higher score. Its rubric is built for technical roles, so for other tracks
  (PM, design, operations...) show both with their coverage and ask the user.
- **No match:** use the `Default: Yes` resume. If the profile says
  `Ask me before using a resume when no block matches the role? Yes`, ask first, and
  mention that the fit check may flag the role.

## 5. Show the pick, then check it

One line before the answers:

```markdown
**Resume:** PM (`pm.pdf`). Matches "Product Manager, Growth", shows 6 of 8 must-haves. Next best: SWE, 4 of 8. Say "use SWE" to switch.
**Resume:** tailored `resume_acme_pm.pdf` (made for Acme, PM track). Next best: PM base. Say "use PM" to switch.
```

Add the track record when there is one: `FDE so far: 4 interviews from 10 decided.`
With only one resume, write `**Resume:** <name> (<file>)` and nothing more.

Then run `reference/ats-check.md` steps 2-4 on the picked file and show its short
output. A parse problem is reported, not blocking.

## 6. Use the picked resume everywhere

- **Answers.** The picked resume is "the resume" for the fit check, every free-text
  answer and every fact. Never mix in claims from another resume: the employer only
  sees the uploaded one. A must-have that another resume shows but this one doesn't
  can still go in an answer if the profile supports it (ats-check's "missing, you have
  it").
- **Framing.** Use the block's `Framing` line for anything the resume words its own
  way: your title at each company, what you lead with, which results it claims. If a
  form asks for your current title, give the one on this resume. Answers must never
  contradict the uploaded file.
- **Overrides.** Each line under `Overrides` replaces the general profile value for
  this application. A missing or `<FILL ME>` line falls back to the profile.
- **Uploads.** Upload the picked file, and its cover letter if it has one, otherwise
  the general `Cover letter file`.
- **Log.** Write the block name, or `tailored:<file name>`, in the `resume` column
  (`reference/tracking.md`).

## Switching later

When the user switches resumes after answers are written, redo steps 5 and 6 and
regenerate every answer that came from the resume: title, years of experience, "Why
this role?", achievements and any screening answer that cites experience. Show what
changed. If the form is already filled in Aside, re-upload the new file, re-check the
fields the site parsed from it, and treat it as a change after approval: any earlier
"yes" is spent.

## Setting up resumes

For "set up my resumes" with a folder (Claude Code) or several attached resumes
(any setup):

1. **Find them.** List the PDFs (and `.docx`) in the folder. Skip files whose name
   or content shows they were made for one company: list those separately and offer
   the folder as `Tailored resume folder`. Skip source files (`.tex`) and say a PDF
   is needed to upload.
2. **Read each one** (extract the text as in `reference/ats-check.md`) and draft a
   block:
   - **Name:** the track it targets (SWE, PM, Data science...), from its title and
     summary, not its file name.
   - **Use for:** 4-6 role titles that version fits, from its summary and the
     profile's `Target roles`.
   - **Keywords:** the skills it stresses, from its own skills section.
   - **Framing:** the title it gives the user at each recent employer when the
     versions differ, and what its summary leads with. Write only what the file says.
   - **Default:** `Yes` for the one closest to the profile's `Target roles`, `No` for
     the rest.
3. **Flag near-duplicates** (two files with the same track and nearly the same text)
   and ask which to keep. Run the date check from `ats-check.md` on each and mention
   any flags once.
4. **Show all the blocks** and ask the user to correct them. Then:
   - Claude Code: write them into `profile/profile.local.md` (create it from
     `profile.md` if missing), replacing the template's example blocks. Set
     `Resume folder` to the folder.
   - Claude.ai / desktop app: give the `## Resumes` section as text to paste into
     `profile/profile.local.md`, and tell the user to copy the PDFs into
     `job-apply/profile/resumes/`, then zip and upload the skill again.

## Adding or editing a resume

When the user says "add my data science resume at ~/cv/ds.pdf for data scientist
roles", draft one block as in step 2 above, with `Default: No`, show it and write it
on confirmation. Never change another block's `Default` without being asked.
