# Setup

Two parts: the **skill** (works on its own and gives you copy-paste answers) and
**Aside** (optional, lets Claude fill the form in your browser and submit when you
say yes). Allow about 10 minutes.

## Part 1: The skill

### 1. Get the files

```bash
git clone https://github.com/Anhlam09/claude-job-apply-skill
cd claude-job-apply-skill
```

(Or use the green **Code** button, then **Download ZIP**, and unzip it.)

### 2. Fill in your profile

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

### 3. Install the skill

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

### 4. Try it without a browser

> Help me apply to this job: <posting URL>. Use my job-apply profile.

You should get a fit check followed by labelled answers. Missing info shows up as
`[NEEDS INPUT: ...]`.

## Part 2: Aside (fill the form, submit on "yes")

[Aside](https://aside.com) is an AI browser. Claude controls it through the `aside`
CLI, and it runs in **your own** browser profile, so the sites you're signed in to
(LinkedIn, Workday, Greenhouse, the email that receives codes) just work.

You need **both** the app and the CLI. With only the CLI installed, every command
fails with `Aside isn't running on this machine`.

### 1. Install the app

Download it from <https://aside.com/download>, move it to `/Applications`, open it,
and sign in. Aside is macOS-first. On Linux or Windows, run it on a Mac and use
remote control (step 6).

### 2. Install the CLI

```bash
curl -fsSL https://releases.aside.com/install.sh | bash   # installs ~/.local/bin/aside
aside --version
```

If you get `command not found`:
`echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && exec zsh`.
Keep it current with `aside update`. Claude runs it when the CLI says a newer
version exists.

### 3. Check the CLI can reach the app

With Aside open:

```bash
aside account status   # the signed-in account
aside host profiles    # your browser profiles
aside skills list      # built-in site skills (LinkedIn, Gmail, ...)
aside guide            # the usage guide Claude reads before each run
```

If you have several browser profiles, set the one with your job-search logins as
the default: `aside account use u0:<profile-id>`.

### 4. Sign in to job sites in Aside, once, by hand

Open Aside and sign in to LinkedIn, any ATS accounts you already have (Workday
tenants, iCIMS, SmartRecruiters) and the email inbox that gets verification codes.
Claude never types passwords, creates accounts or solves CAPTCHAs. When it hits
one, it hands you the tab in Aside and waits. Signing in ahead of time means most
runs go straight through.

### 5. Smoke test

```bash
aside repl "const p = await openTab('https://example.com'); console.log(await p.title())"
```

It should print `Example Domain`, and a tab opens in Aside.

### 6. (Only if Aside runs on another machine)

On the Mac running Aside, turn on **Settings > Developers > Remote control**. Here,
run `aside login` and confirm the code under **Settings > Account > Devices**. Then
run `aside host list` and `aside host use <host>`.

### 7. Claude Code permissions (recommended)

Leave `aside exec` and `aside repl` **unapproved**, so Claude Code asks before each
call. That prompt is a second check on top of the skill's own "submit only on yes"
rule. To cut down on prompts, pre-approve only read-only commands in
`.claude/settings.local.json`:

```json
{ "permissions": { "allow": [
  "Bash(aside --version)", "Bash(aside guide:*)", "Bash(aside session list:*)",
  "Bash(aside account status:*)"
] } }
```

### Privacy settings (optional)

- CLI runs stay off Aside's chat list by default. `aside settings save-sessions enable`
  puts them on it, which is handy for reviewing what happened.
- `aside settings analytics disable` turns off usage analytics.
- Your application log (`job-apply/profile/applications.csv`) and your
  `profile.local.md` are gitignored.

## Using it

> Apply to this job with Aside: <application URL>

What happens:
1. A fit check (hard gates, then a score). It stops if you're ineligible.
2. Tailored answers for every field.
3. Aside fills the form and stops **before** Submit.
4. Claude re-reads the form, then shows you a table of every value, the uploads,
   the free-text answers, the questions it needs you to answer, and any
   "I certify" checkboxes.
5. You reply **yes**, or say what to change. Nothing is sent before your yes, and
   any change after your yes needs a fresh one.
6. It submits, confirms the confirmation page, saves it as a PDF, and logs the row.

## Troubleshooting

- **`Aside isn't running on this machine` / `LSCopyApplicationURLsForBundleIdentifier() failed`:**
  the app isn't installed or isn't open. See Part 2, step 1.
- **`none of its profiles use account u1; they use u2`:** the CLI's default account isn't the one the browser is signed in to. Run `aside account list`, then `aside account use u2` (the account that lists a profile).
- **`Warning: Aside requires sign-in for this account`:** `aside exec` still works if you've connected your own model provider in Aside. To use Aside's built-in models, sign in under **Settings > Account**.
- **`aside guide` is an unknown command:** your CLI is old. Run `aside update`.
- **It stopped at a login, CAPTCHA or 2FA code:** this is expected. Finish that step
  in the Aside tab, then tell Claude to continue.
- **Workday wants a new account:** create it yourself in Aside, then continue.
- **The resume upload fails or Aside asks for folder access:** approve access to the
  folder holding your resume. Aside's default Guard mode asks before reading files
  outside its workspace.
- **Fields got overwritten after the upload:** ATS resume parsing does this. Claude
  re-checks and fixes those fields before the review. Point out any it missed.
- **A run is stuck:** `aside session list`, then `aside session stop <id>`. The tab
  stays open and nothing is submitted.
