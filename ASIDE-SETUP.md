# Let Claude fill in forms for you (Aside setup)

Once this is set up, you give Claude a job link and it fills in the application
in your browser. It **stops before Submit**, shows you everything it entered, and
only sends when you reply **yes**.

**Before you start:**
- The skill already works ([SETUP.md](SETUP.md)).
- You use **Claude Code** in the Terminal. This doesn't work in the Claude app or
  Claude.ai.
- You're on a **Mac**.

It takes about 10 minutes.

---

## Step 1: Install the Aside app

1. Download it from **<https://aside.com/download>**.
2. Drag it into your **Applications** folder.
3. Open it and sign in.

Keep Aside open whenever you want Claude to fill in forms.

## Step 2: Install the Aside command

Open **Terminal** and paste:

```bash
curl -fsSL https://releases.aside.com/install.sh | bash
```

Then check it worked:

```bash
aside --version
```

You should see a version number.
**Says `command not found`?** Paste this, then try again:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && exec zsh
```

## Step 3: Check the two can talk

With the Aside app open, paste:

```bash
aside account status
```

It should show your Aside account. If it says **`Aside isn't running`**, open
the Aside app and try again.

## Step 4: Sign in to job sites in Aside (once)

In the **Aside app**, sign in to:

- LinkedIn
- your email (for the verification codes job sites send)
- any job-site accounts you already have (for example Workday)

Claude never types passwords. Signing in now means it won't get stuck later.

## Step 5: Test it

```bash
aside repl "const p = await openTab('https://example.com'); console.log(await p.title())"
```

A tab should open in Aside, and Terminal should print **`Example Domain`**.
You're done.

---

## How to use it

Open Claude Code and say:

> Apply to this job with Aside: *(paste the application link)*

Here's what happens:

1. Claude checks the job is a fit and picks your best resume.
2. Aside fills in the form. **It stops before Submit.**
3. Claude shows you a table of everything it entered.
4. You reply **yes** to send, or tell it what to change.
5. It submits, saves the confirmation, and logs the application.

**Nothing is sent without your "yes".** If you change anything after saying yes,
it asks again.

**You do these yourself:** logging in, creating new accounts (Workday often asks),
and "I'm not a robot" checks. When Claude hits one, it hands you the tab in Aside.
Finish that step there, then tell Claude **"continue"**.

---

## Something not working?

| You see | Do this |
|---|---|
| `Aside isn't running on this machine` | Open the Aside app. |
| `command not found: aside` | Redo the `command not found` fix in Step 2. |
| `none of its profiles use account u1; they use u2` | Run `aside account use u2` (use the account it names). |
| `Aside requires sign-in for this account` | In Aside, sign in under **Settings > Account**. |
| `aside guide` is an unknown command | Run `aside update`. |
| Resume upload fails, or Aside asks for folder access | Click **Allow** for the folder with your resume. |
| Some fields changed after the resume uploaded | Normal: job sites auto-fill from your resume. Claude fixes them. Point out any it missed. |
| It seems stuck | Run `aside session list`, then `aside session stop <id>`. Nothing gets submitted. |

---

<details>
<summary><b>Extra settings (optional)</b></summary>

**Several browser profiles in Aside?** Pick the one you're signed in to job sites
with: run `aside host profiles`, then `aside account use u0:<profile-id>`.

**Claude Code permissions.** Leave `aside exec` and `aside repl` unapproved, so
Claude Code asks before each one. It's a second safety check. To skip prompts for
read-only commands only, add this to `.claude/settings.local.json`:

```json
{ "permissions": { "allow": [
  "Bash(aside --version)", "Bash(aside guide:*)", "Bash(aside session list:*)",
  "Bash(aside account status:*)"
] } }
```

**Privacy.**
- `aside settings analytics disable` turns off usage analytics.
- `aside settings save-sessions enable` shows Claude's runs in Aside's chat list,
  so you can look back at what happened.
- Your profile and application log stay on your computer and never go to GitHub.

**Aside on a different Mac.** On that Mac, turn on **Settings > Developers > Remote
control**. On this computer, run `aside login` and approve the code under
**Settings > Account > Devices**. Then run `aside host list` and
`aside host use <host>`.

**Keep it updated:** `aside update`.

</details>
