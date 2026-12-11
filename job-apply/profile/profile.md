# My Application Profile

Fill this in once. Replace every `<FILL ME>`. Delete lines you don't want to
answer: Claude will ask instead of guessing. Never put passwords, SSNs or bank
details here.

Private copy: save your filled-in version as `profile.local.md` in this folder.
The skill reads it first, and it is gitignored, so a public fork stays clean.

## Basics
- Legal first name: <FILL ME>
- Legal last name: <FILL ME>
- Preferred name: <FILL ME>
- Email: <FILL ME>
- Phone: <FILL ME>
- Street address: <FILL ME>
- City / State / ZIP / Country: <FILL ME>
- LinkedIn: <FILL ME>
- GitHub / portfolio: <FILL ME>
- Pronouns: <FILL ME or delete>

## Resumes (one base resume per track; Claude picks the best match for each posting)
Keep one block per base resume. Claude compares each posting with the `Use for` and
`Keywords` lines, picks the closest resume, tells you which one and why, checks how
an ATS reads it, and uploads it. Say "use my PM resume" at any point to switch.

- Resume folder: <optional: a folder for the file names below (default: profile/resumes/ in this skill)>
- Ask me before using a resume when no block matches the role? Yes

### Resume: SWE
- File: <FILL ME: file name in the resume folder, or an absolute path, e.g. swe.pdf>
- Use for: <FILL ME: role titles, e.g. software engineer, backend, full-stack, platform>
- Keywords: <optional: skills this version stresses, e.g. Python, distributed systems, AWS>
- Framing: <optional: how this version words things, e.g. "title at Acme: Software Engineer; leads with backend scale">
- Default: Yes
- Overrides (optional; used instead of the general answers below when this resume is picked):
  - Current / most recent title: <optional>
  - Years of relevant experience: <optional>
  - Why this kind of role: <optional>
  - Cover letter file: <optional>

### Resume: PM
- File: <FILL ME or delete this block, e.g. pm.pdf>
- Use for: <FILL ME: e.g. product manager, technical PM, product owner>
- Keywords: <optional: e.g. roadmaps, discovery, B2B SaaS, analytics>
- Framing: <optional: e.g. "title at Acme: Technical Product Lead; leads with shipped features and metrics">
- Default: No
- Overrides (optional):
  - Current / most recent title: <optional>
  - Years of relevant experience: <optional>
  - Why this kind of role: <optional>
  - Cover letter file: <optional>

<!-- Copy a block to add another resume (e.g. "### Resume: Data science"). Delete
blocks you don't use. One block with Default: Yes is enough to start.
Framing matters when versions disagree (a different title, a different lead result):
form answers always follow the resume that gets uploaded. -->

## Tailored resumes (optional: copies made for one company)
A tailored copy for the posting's company beats the base resumes.
- Tailored resume folder: <optional: folder of PDFs named with the company, e.g. ~/cv/tailored (resume_acme_ml_engineer.pdf)>
- Tracker CSV: <optional: a CSV with company, role and cv_file columns, e.g. ai-job-search's job_search_tracker.csv>

## Uploads
- Cover letter file (optional, used when the picked resume has none): <optional>
- Upload a cover letter when it's optional? <FILL ME: Yes / No>

## Work authorization
- Authorized to work in: <FILL ME (e.g. USA, citizen)>
- Require visa sponsorship now or in the future? <FILL ME: Yes / No>
- Willing to take a drug test / background check? <FILL ME: Yes / No>
- Criminal record / convictions? <FILL ME: Yes / No / Prefer not to say>
- Bound by a non-compete, NDA or prior-employer agreement? <FILL ME: Yes / No>

## Availability
- Notice period: <FILL ME (e.g. 2 weeks, immediate)>
- Earliest start date: <FILL ME>
- Open to: <FILL ME: remote / hybrid / onsite / relocation (where)>

## Compensation
- Desired base salary (number, for numeric fields): <FILL ME>
- Desired salary (free-text fields): <FILL ME (e.g. "$150k-$170k base, flexible on structure")>

## Targets (used by the fit check)
- Target roles: <FILL ME (e.g. ML engineer, backend engineer)>
- Target level: <FILL ME (e.g. mid-level, 2-5 years)>
- Languages I work in: <FILL ME (e.g. English native, Spanish professional)>
- Deal-breakers: <FILL ME (e.g. base below $X, outside the Bay Area, no remote)>

## Experience summary (optional if you attach a resume)
- Total years of experience: <FILL ME>
- Current / most recent title: <FILL ME>
- Core skills: <FILL ME>

## Education quick-reference
- Highest degree / school / major / graduation date: <FILL ME>
- GPA (only used if a form asks): <FILL ME or delete>

## Standard answers (optional, reused across applications)
- How did you hear about us? <FILL ME (default: "Company careers page")>
- Why are you looking for a new role? <FILL ME>
- Greatest strength: <FILL ME>
- A weakness you're working on: <FILL ME>

## Voluntary self-identification (EEO)
Optional and never affects hiring. "Decline to self-identify" is always valid.
- Veteran status: <FILL ME>
- Race / ethnicity: <FILL ME>
- Hispanic or Latino: <FILL ME>
- Gender: <FILL ME>
- Disability status: <FILL ME>
- Sexual orientation / transgender (some forms ask): <FILL ME>

## Form preferences
- Tick marketing / talent-community opt-ins? No
- Tone: Write my answers to sound: <FILL ME (e.g. "direct, warm, no corporate buzzwords")>
