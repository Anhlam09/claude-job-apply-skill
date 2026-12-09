# Claude Job Apply Skill

A Claude skill that fills out job applications for you. Save your info once, then
give Claude a job posting (and your resume) and get ready-to-paste answers for
"Why this company?", "Why this role?", salary, work authorization, start date,
EEO questions and custom screening questions.

It never makes things up: anything missing is marked `[NEEDS INPUT: ...]`.

## Setup

1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. Open `job-apply/profile/profile.md` and replace every `<FILL ME>` with your info.
   Delete lines you don't want to answer. **Don't put passwords in it.**

## Install

**Claude.ai / Claude desktop app**
1. Zip the `job-apply` folder (the folder itself, so the zip contains `job-apply/SKILL.md`).
2. Go to **Settings → Capabilities → Skills** and upload the zip.
   (Skills must be available on your plan and enabled.)

**Claude Code**
```bash
cp -r job-apply ~/.claude/skills/
```

## Use

Start a chat and say something like:

> Help me apply to this job: <paste posting or URL>. Here's my resume: <paste or attach>.

## Auto-filling forms

With a browser tool like **Claude in Chrome**, open the application page and say:

> Fill this application using my job-apply profile.

Claude fills the fields and stops before Submit so you can review. You handle
logins, account creation (Workday) and CAPTCHAs. Whether skills load inside the
browser extension depends on your Claude setup; if it doesn't pick up the skill,
paste `job-application-prompt.md` (filled in) into the chat first.

## No skills support?

Use `job-application-prompt.md` instead: fill in the placeholders, paste the whole
file into any Claude chat (or a Project's instructions), then paste your resume and
the job posting.

## Privacy

Your filled-in profile has personal info. If you fork this repo, don't commit your
filled-in `profile.md` to a public repo.

## License

MIT
