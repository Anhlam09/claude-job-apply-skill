# Free-text form fields

Rules for the boxes a form asks you to type into. Adapted from
[ai-job-search](https://github.com/MadsLorentzen/ai-job-search) (`08-application-forms.md`).

**The rule that governs everything:** every claim must already be supported by the
profile or the resume. A form field is a place to *select* what is true and arrange
it for the question, not a place to add claims or inflate scope. The recruiter reads
the form next to the resume.

## Self-introduction / "Tell us about yourself" (usually 100-200 words)

1. What they are doing now
2. Their single strongest piece of evidence, with its number and scale
3. One line of trajectory, only if the path is genuinely interesting
4. What they want next, tied to this employer's actual work

Lead with the strongest evidence, not with chronology. Write a separate version per
role type. End on this employer. State the word count.

## "Why this company?" / "Why this role?" (2-4 sentences)

- Reference one specific, current, verified thing (a product, a launch, a paper, a
  customer), taken from the company's own site.
- Connect it to something the candidate has actually done.
- No "I've always admired...". No adjectives standing in for evidence.

## Hard character limits ("Why you, in 140 characters")

1. Pick the single most distinctive true thing: a number, an unusual combination, or
   a problem shape that matches the employer's own.
2. Draft 3-5 candidates from different angles.
3. **Count characters programmatically** (for example `python3 -c "print(len('''...'''))"`).
   Don't estimate. Over-limit text gets cut mid-word.
4. Show them all with their counts, recommend one, and say why.

## Structured project entries (name, role, dates, description)

- **Name:** describe the project ("Inventory forecasting platform"), not the employer.
- **Role:** the candidate's role *on that project*. Never upgrade it.
- **Dates:** the project's own dates, if known. Never invent them.
- **Description:** 100-150 words: what it did and for whom, the hardest problem and
  how it was solved, the outcome with its number. Add a ~60-word short version too.
- Where they contributed rather than owned, say so.

## Before handing over or filling

- [ ] Every claim traces to the profile or the resume
- [ ] Nothing contradicts the resume being uploaded
- [ ] Word and character counts measured, not estimated
- [ ] In-progress degrees or certifications described as in progress
