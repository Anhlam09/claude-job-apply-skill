# Claude Job Apply Skill

A Claude skill that fills out job applications for you. Save your info once, then
give Claude a job posting (and your resume). It checks your fit and writes
ready-to-paste answers for "Why this company?", "Why this role?", salary, work
authorization, start date, EEO questions and custom screening questions.

With the [Aside](https://aside.com) browser, it can also **fill the form in your own
signed-in browser**, show you every value it entered, and **submit only after you
reply "yes"**.

It never makes things up: anything missing is marked `[NEEDS INPUT: ...]`, or left
empty on the form and asked about.

**Full setup instructions, including Aside: [SETUP.md](SETUP.md).**

## Quick start

1. Clone or download this repo.
2. `cp job-apply/profile/profile.md job-apply/profile/profile.local.md`, then replace
   every `<FILL ME>` (`profile.local.md` is gitignored). **Don't put passwords in it.**
3. Install the skill: `cp -r job-apply ~/.claude/skills/` (Claude Code), or zip the
   `job-apply` folder and upload it under **Settings > Capabilities > Skills**
   (Claude.ai / desktop).

## Use

> Help me apply to this job: <paste posting or URL>. Here's my resume: <paste or attach>.

You get a short fit check (eligibility, sponsorship, location, deal-breakers, then a
score), followed by labelled copy-paste answers.

## Several resumes

Keep one resume per kind of role in your profile, for example SWE for engineering
and PM for product roles:

```markdown
### Resume: SWE
- File: swe.pdf
- Use for: software engineer, backend, full-stack
- Default: Yes

### Resume: PM
- File: pm.pdf
- Use for: product manager, technical PM
- Default: No
```

For each posting Claude picks the closest match, tells you which one and why
(**Resume:** PM, shows 6 of 8 must-haves; next best SWE, 4 of 8), writes the answers
from that resume only and uploads it. Say "use SWE" to switch: the answers that came
from the resume are rewritten.

- **Setup in one line.** Say "set up my resumes from ~/Documents/resumes" (or attach
  them): Claude reads each one and drafts the blocks for you to confirm.
- **Tailored copies first.** Point the profile at a folder of per-company resumes (or
  an [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) tracker) and a
  copy made for this company wins over the base resumes.
- **Framing.** When versions word things differently (your title, the result you
  lead with), the form answers follow the resume being uploaded.
- **ATS check.** Before uploading, it reads the PDF the way a parser does: contact
  details as text, reading order, date ranges Workday may drop, and a keyword table
  (covered / synonym only / missing but you have it / real gap).
- **Track record.** The log records which resume went out. Tell Claude what happened
  ("Acme rejected me", "recruiter call from Acme") and ask "how are my resumes
  doing?" to see responses and interviews per resume. Close calls use it as a
  tiebreaker.

## Resume review

> Review my resume for this role: <posting URL>  (or: "score my resume for early-career SWE")

You get a recruiter-style score (open source, projects, production, skills, AI
fluency, plus bonuses and deductions) with evidence for each line, a link and
GitHub check, ATS-parse problems, and the top fixes, written from facts already on
your resume. The rubric is
adapted from HackerRank's [hiring-agent](https://github.com/interviewstreet/hiring-agent).

## Fill and submit with Aside

Set up Aside first ([SETUP.md, Part 2](SETUP.md#part-2-aside-fill-the-form-submit-on-yes)), then:

> Apply to this job with Aside: <application URL>

1. Aside opens the form in your browser and fills it from your profile and the
   tailored answers. It stops **before** Submit.
2. Claude re-reads the form to check every field, then reports back with a table of
   values, the uploads, the free-text answers, the questions only you can answer,
   and any "I certify" checkboxes.
3. You reply **yes** to submit, or say what to change. Nothing is sent before your
   yes, and any change after it needs a new yes.
4. It submits, checks the confirmation page, saves it as a PDF and logs the
   application to `job-apply/profile/applications.csv`.

You handle logins, account creation (Workday) and CAPTCHAs: Claude hands you the tab
in Aside when it hits one. It never types passwords.

## What's in the skill

```
job-apply/
  SKILL.md                  workflow and rules
  profile/profile.md        template -> copy to profile.local.md
  reference/fit-check.md    hard gates + quick score before applying
  reference/form-fields.md  how to write free-text and character-limited answers
  reference/web-research.md fetching postings (Aside for login walls), company research, trust rules
  reference/aside.md        fill -> verify -> report -> submit-on-yes procedure
  reference/resume-select.md picks the best resume for a posting, switching
  reference/ats-check.md    what an ATS parser reads from the PDF, keyword coverage
  reference/tracking.md     application log, outcomes, per-resume track record
  reference/resume-review.md recruiter-screen resume scoring, link + GitHub checks, fixes
  profile/resumes/          put resume files here (gitignored)
```

## No skills support?

Use `job-application-prompt.md` instead: fill in the placeholders, paste the whole
file into any Claude chat (or a Project's instructions), then paste your resume and
the job posting.

## Privacy

Your filled-in profile has personal info. Keep it in `profile.local.md`, which is
gitignored. Aside runs in your real browser profile with your cookies. See SETUP.md
for its privacy settings.

## Credits

The fit check, form-field rules and web-research rules are adapted from
[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search) (MIT).
The resume-review rubric is adapted from
[interviewstreet/hiring-agent](https://github.com/interviewstreet/hiring-agent) (MIT, HackerRank).

## License

MIT
