# Resume review (recruiter-screen simulation)

Score the resume the way a technical screener (human or AI) would, then turn the
score into concrete edits. The rubric, fairness rules, link rules and GitHub checks
are adapted from HackerRank's
[interviewstreet/hiring-agent](https://github.com/interviewstreet/hiring-agent) (MIT),
an AI resume screener. Its intern rubric is generalized here to other levels.

Run it when the user asks for a resume review, before an application when the fit
check shows gaps, or to choose between resume variants for a posting.

## 0. Inputs

- **Resume text.** For a PDF, use `pdftotext -layout <file> -` (or read the file).
  Score the text a parser actually extracts: if a section comes out garbled,
  that is finding #1, because an ATS sees the same mess.
- **Target.** A specific posting, or a role profile from the table in step 2.
- **Links.** Every URL on the resume (GitHub, portfolio, demos, papers, LinkedIn).
- **GitHub data**, if the resume links a GitHub profile. See step 3.

## 1. Fairness rules (non-negotiable)

Scores must **never** depend on name, gender, age, nationality or other
demographics, school name, GPA, or city or location. Evaluate only technical
skills, project complexity and impact, open-source involvement, work and
production experience, technical communication, and demonstrated AI fluency.
(Location and eligibility are handled separately by `fit-check.md`, not here.)

## 2. Categories and weights

Five categories plus bonuses minus deductions. Pick the weight profile that matches
the target, or derive weights from the posting (weight what it actually asks for)
and say which you used.

| Category | Intern / new grad (hiring-agent default) | Early-career SWE (1-4 yrs) | ML / applied AI | Forward-deployed / solutions |
|---|---|---|---|---|
| Open source | 35 | 15 | 15 | 10 |
| Self projects | 30 | 20 | 20 | 15 |
| Production experience | 25 | 40 | 30 | 40 |
| Technical skills | 10 | 15 | 15 | 15 |
| AI fluency | 10 | 10 | 20 | 20 |

Bonus: max +20. Total = categories + bonus - deductions, reported as `n / (100+20)`.

### Open source
- **High:** contributions to *other people's* popular projects (1000+ stars),
  GSoC-type programs, maintainer roles.
- **Medium:** contributions to smaller external projects, an active GitHub with
  merged PRs elsewhere.
- **Low (cap 10/35, or the proportional cap in other profiles):** only personal
  repos. **Personal repos are not open-source contribution.** Hacktoberfest alone
  counts as minimal.

### Self projects
- **High:** real users or adoption, non-trivial architecture, hard problems solved.
- **Medium:** moderate complexity, multiple features, good docs.
- **Low (cap at half if every project is tutorial-tier):** todo, calculator,
  weather, basic CRUD, recipe, or notes apps, basic sentiment analysis with stock
  libraries, classroom assignments.
- **Links:** no link at all is -30 to 50% on that project. A broken link is -20 to
  30%. A working live demo is +10 to 20%.

### Production experience
Internships, jobs and volunteer engineering on real systems: scope, ownership,
scale, outcomes with numbers. Extra credit for founder, co-founder or
first-10-to-20-engineer roles. For non-intern profiles, also weigh level signals:
who owned what, team size, and production responsibility (on-call, deploys,
customers).

### Technical skills
Breadth *shown in work and projects*, not the length of the skills list. A skill
that appears only in the skills line counts for little.

### AI fluency
Score **demonstrated** use, not keywords:
- **High:** built or shipped a substantive AI or ML system with real decisions
  (model choice, context or retrieval design, data prep, cost and latency
  tradeoffs), **plus evaluation and reliability** (test sets, metrics,
  hallucination checks, guardrails, fallbacks, monitoring, human review), plus
  users or impact.
- **Medium:** a working AI feature beyond a thin wrapper, with limited evaluation
  or production evidence. Or a repeatable AI-assisted dev workflow with
  verification.
- **Low:** AI tools listed, a tutorial chatbot, notebook demos, or "uses Copilot"
  with no stated workflow or verification.
- Traditional ML and computer vision count when the resume shows decisions about
  data, modeling, evaluation or deployment.

### Bonus (max +20, each only with evidence on the resume)
Founder or co-founder +3 to 5 (not a solo side project) · early-stage engineer
(first 10-20) +2 to 3 · GSoC +5 or a similar selective open-source program +3 ·
portfolio site +2 · LinkedIn on the resume +1 · quality technical blog or
publications +1 to 3 · top placement in a recognized competition or hackathon +1 to 4.

### Deductions
Only tutorial-tier projects -2 to 5 · each extra simple project -1 to 3 · generic
project names ("Todo App") -1 · each project with no link -3 to 5 · GitHub-only link
with no demo, where a demo is feasible, -2 to 3 · broken link -1 to 2.

## 3. Verify, don't trust

- **Links:** open each URL (plain fetch, or Aside for login-walled pages) and record
  `ok / broken / private / redirects`. Broken links are the cheapest fix.
- **GitHub** (if a profile is linked and `gh` is available):
  ```bash
  gh api "users/<user>" --jq '{public_repos,followers,created_at,blog}'
  gh api "users/<user>/repos?per_page=100&sort=pushed" \
    --jq '.[] | [.name,.fork,.stargazers_count,.pushed_at,.description] | @tsv'
  gh api "repos/<user>/<repo>/contributors" --jq '.[] | [.login,.contributions] | @tsv'
  gh search prs --author <user> --merged --limit 50 --json repository \
    --jq '[.[].repository.nameWithOwner] | unique | .[]'   # external contributions
  ```
  - A repo counts as the candidate's work only if they have **>=4 commits** in it.
    1 to 3 commits is minimal involvement.
  - A fork counts only when there are commits by the candidate in it.
  - Merged PRs in other owners' repos are the real open-source signal.
  - Mark repos whose README is missing or that haven't been pushed in 2+ years.
- If a resume claim conflicts with what you find (for example "led", but 2 commits
  in the repo), report it as a **credibility risk**. Don't rewrite the claim, ask
  the user.

## 4. Output

```markdown
## Resume review: <file> vs <posting or profile> - <total>/120
Weights: <profile name or "derived from posting">

| Category | Score | Evidence (quote or cite the resume line) |
|---|---|---|
| Open source | x / 15 | ... |
| Self projects | x / 20 | ... |
| Production | x / 40 | ... |
| Technical skills | x / 15 | ... |
| AI fluency | x / 10 | ... |
| Bonus | +x | founder +4 (...), LinkedIn +0 (missing), ... |
| Deductions | -x | ... |

**Key strengths (max 5):** ...
**Top fixes (max 5, highest score gain first):**
1. <fix> - <why, which category, about +n> - <exact suggested wording, built only from facts already on the resume or profile>
**Link check:** <url: ok/broken>, ...
**Credibility risks:** <claims a screener could poke holes in>
**ATS parse issues:** <garbled sections, columns, icons, header/footer text lost>
```

## Rules

- Every score cites evidence from the resume (or the GitHub/link check). No evidence
  means a low score, not a guess.
- Fixes may **reword, reorder, quantify with numbers already known, add a missing
  link, or cut**. They may never invent metrics, titles, users or skills. If a
  number would help but isn't known, write `[NEEDS INPUT: number]` and ask.
- Don't list "open source" as a strength when it's only personal repos.
- Comparing resumes (called from `resume-select.md` on a close call): score each
  against the same posting with the same weights, then recommend one for the upload.
- This score simulates a screen. It is not a prediction of the hiring outcome, so
  say so once.
