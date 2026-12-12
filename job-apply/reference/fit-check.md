# Quick fit check

Run this before writing answers or filling anything. It is a short version of the
evaluation framework in [ai-job-search](https://github.com/MadsLorentzen/ai-job-search)
(`04-job-evaluation.md`). The check is there to stop the user spending an application
on a role they can't take, or one that won't take them.

## 1. Hard gates (any FAIL = stop, quote the posting, ask before continuing)

| Gate | FAIL when |
|---|---|
| **Eligibility** | The posting requires a citizenship, permanent residency or security clearance the profile doesn't have. Silence is not permission: if the posting says nothing, mark it *unverified* and check the company's careers or FAQ page. |
| **Sponsorship** | The profile needs sponsorship and the posting says "no sponsorship" or "must be authorized without sponsorship". |
| **Language** | The role itself (not just the language of the ad) requires a language the profile doesn't list. |
| **Location** | The posting is onsite or hybrid somewhere the profile's `Open to` / relocation line rules out. |
| **Deal-breakers** | It hits anything in the profile's `Deal-breakers` line (for example a salary range entirely below the minimum). |

## 2. Score (0-100 each, one line of evidence each)

- **Skills:** items from the requirements list (SKILL.md step 2) that the picked resume's extracted text or the profile shows. Count the must-haves separately from the nice-to-haves.
- **Experience:** years and level asked vs. what the resume shows. Note when the role is a stretch (asks 5+ years more) or a step down.
- **Motivation:** how well the role matches the profile's `Target roles` and the "why are you looking" answer.

**Overall** = 0.4 skills + 0.4 experience + 0.2 motivation.

| Overall | Verdict |
|---|---|
| 80+ | Strong fit - apply |
| 65-79 | Good fit - apply, address the gaps in the answers |
| 50-64 | Moderate - the user decides; say what would have to be true |
| <50 | Weak - recommend skipping, but it's the user's call |

## 3. Output

```markdown
### Fit: <Role> at <Company> - <Verdict> (<overall>/100)
Gates: eligibility PASS | sponsorship PASS | language PASS | location PASS | deal-breakers PASS
- Skills <n>: <evidence>
- Experience <n>: <evidence>
- Motivation <n>: <evidence>
**Gaps to address in the answers:** <1-3 bullets>
```

Keep it to that. The user wants the answers, not an essay.
