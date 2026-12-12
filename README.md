# Claude Job Apply Skill

**Stop typing the same answers into every job application.**

Tell Claude about yourself once. Then give it a job link, and it will:

1. tell you if the job is a good fit
2. pick the best of your resumes for it
3. write your answers (why this company, salary, start date and so on)
4. fill in the form for you, if you want, and **wait for your "yes"** before sending

It never makes things up. If it doesn't know something, it asks.

## Setup (10 minutes)

1. **Download:** click the green **Code** button, then **Download ZIP**, and unzip it.
2. **Your info:** copy `job-apply/profile/profile.md` to `profile.local.md` in the
   same folder, and fill in every `<FILL ME>`. Don't put passwords in it.
3. **Install:**
   - **Claude app or Claude.ai:** zip the `job-apply` folder and upload it under
     **Settings > Capabilities > Skills**.
   - **Claude Code:** `ln -s "$PWD/job-apply" ~/.claude/skills/job-apply`
4. **Resumes:** attach your resumes and say **"set up my resumes"**.

Need more help? See [SETUP.md](SETUP.md).

## What to say

| Say this | You get |
|---|---|
| "Help me apply to this job: *(link)*" | A fit check, the best resume, and your answers |
| "Apply with Aside: *(link)*" | The same, plus the form filled in for you |
| "Use my PM resume" | A switch to that resume, with the answers rewritten |
| "Review my resume for this job" | A score and the top fixes |
| "Acme rejected me" | An updated application log |
| "How are my resumes doing?" | Which resume gets the most replies |

## Good to know

- **Several resumes?** Claude picks the right one for each job and tells you why.
- **Hiring software:** it checks that the software companies use to screen resumes
  can read yours.
- **Form filling (optional, later):** needs the free [Aside](https://aside.com)
  browser and Claude Code. Set it up with [ASIDE-SETUP.md](ASIDE-SETUP.md) once the
  skill works. Nothing is sent without your "yes".
- **Privacy:** your profile and resumes stay on your computer and are never uploaded
  to GitHub.

## Author

Created by **Anh Lam** ([@Anhlam09](https://github.com/Anhlam09)), with contributions from [Brendan Dang](https://github.com/itsbrendandang).

## Credits

Parts are adapted from [ai-job-search](https://github.com/MadsLorentzen/ai-job-search)
and HackerRank's [hiring-agent](https://github.com/interviewstreet/hiring-agent) (both MIT).

MIT License
