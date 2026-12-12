# Setup: the Claude skill

This sets up the skill on its own. It gives you a fit check, the best resume for each
job and copy-paste answers. Allow about 10 minutes.

Want Claude to also fill in forms in your browser? Do this first, then
[ASIDE-SETUP.md](ASIDE-SETUP.md) (optional).

## 1. Get the files

```bash
git clone https://github.com/Anhlam09/claude-job-apply-skill
cd claude-job-apply-skill
```

(Or use the green **Code** button, then **Download ZIP**, and unzip it.)

## 2. Fill in your profile

```bash
cp job-apply/profile/profile.md job-apply/profile/profile.local.md
```

Open `profile.local.md` and replace every `<FILL ME>`. The skill reads this file
first, and it is gitignored, so it never ends up in a public fork.

- **Resumes:** one `### Resume:` block per version (for example SWE and PM), each
  with its file, the roles it is for (`Use for`) and which one is the default. The
  easy way: after installing (step 3), say **"set up my resumes from <folder>"**, or
  attach your resumes and say **"set up my resumes"**. Claude drafts the blocks and
  you correct them. Put the files in `job-apply/profile/resumes/` (gitignored) or
  use absolute paths. On Claude.ai, the files **must** be in
  `job-apply/profile/resumes/` before you zip, because the skill can't see your
  computer's folders there.
  Claude picks the best match for each posting (and, with Aside, uploads it). Say "use my
  PM resume" to switch. Add `Framing` when versions word your title or results
  differently, and a `Tailored resumes` folder if you keep per-company copies.
- **ATS check:** it needs `pdftotext` (macOS `brew install poppler`, Debian/Ubuntu
  `apt install poppler-utils`, Windows `choco install poppler`) or `pip install pypdf`.
  Without either, the parse check is skipped.
- **Deal-breakers and Targets:** these drive the fit check, which runs before any
  answers are written.
- **Lines you'd rather not answer:** delete them. Claude asks when a form needs one
  of them, instead of guessing.
- **Never** put passwords, SSNs or bank details in the profile.

## 3. Install the skill

**Claude Code**
```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/job-apply" ~/.claude/skills/job-apply
```
Use the symlink, not `cp -r`: Claude writes your resume setup and the application
log into the skill's `profile/` folder, and copying the folder again would overwrite
them. (On Windows, copy the folder once and edit the installed copy from then on.)

**Codex / pi / other agents that read `~/.agents/skills`**
```bash
mkdir -p ~/.agents/skills && ln -s "$PWD/job-apply" ~/.agents/skills/job-apply
```

**Claude.ai / Claude desktop app**
Zip the `job-apply` folder itself (so the zip contains `job-apply/SKILL.md`) and
upload it under **Settings > Capabilities > Skills**. The zip includes your
`profile.local.md` and the resumes in `profile/resumes/`: upload it only to your own
account and don't share it. After changing your profile or resumes, zip and upload
again.

Setting up several resumes on Claude.ai:
1. Copy your resume PDFs into `job-apply/profile/resumes/`.
2. Zip and upload the skill, start a chat and say **"set up my resumes"**. Claude
   drafts the `## Resumes` section; paste it into `job-apply/profile/profile.local.md`.
3. Zip and upload again. From then on it picks a resume for each posting.

What works where:

| Feature | Claude Code / terminal agents | Claude.ai / desktop app |
|---|---|---|
| Fit check, answers, resume pick, resume review | yes | yes |
| ATS check of the PDF | yes (needs `pdftotext` or `pypdf`) | yes, when the sandbox has a PDF reader |
| Resumes at absolute paths, tailored-resume folder, tracker CSV | yes | no: put resumes in `profile/resumes/` or attach them |
| Application log and outcomes | yes (`profile/applications.csv`) | Claude gives you the CSV row to keep in your own sheet |
| Fill and submit with Aside | yes | no: copy-paste answers |

## 4. Try it

> Help me apply to this job: <posting URL>. Use my job-apply profile.

You should get a fit check followed by labelled answers. Missing info shows up as
`[NEEDS INPUT: ...]`.

That's it. You can stop here and paste the answers into forms yourself.

## Troubleshooting

- **Claude doesn't use the skill:** say "use my job-apply skill". On Claude.ai, check
  that the skill is turned on under **Settings > Capabilities > Skills**.
- **It asks for things already in your profile:** it reads `profile.local.md`. Check
  the file has that name and sits in `job-apply/profile/`. On Claude.ai, zip and
  upload the skill again after editing it.
- **"resume not found":** check the `File` line in your profile. On Claude.ai, the
  file must be in `job-apply/profile/resumes/` before you zip.
- **The ATS check was skipped:** install `pdftotext` or `pypdf` (see step 2).
