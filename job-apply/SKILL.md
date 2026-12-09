---
name: job-apply
description: >-
  Fill out job application fields from a saved personal profile so you never
  re-type the same answers. Given a job posting (URL or pasted text) and a resume,
  produce ready-to-paste answers for common application fields: "Why this company?",
  "Why this role?", salary expectations, years of experience, work authorization,
  availability/start date, EEO questions, and custom screening questions. Use
  whenever the user is applying for a job, filling an application form, or asks to
  answer screening questions on LinkedIn, Greenhouse, Lever, Workday, Ashby, or similar.
---

# job-apply

Fill job application fields from the user's saved profile and resume.

## Steps

1. **Load the profile.** Read `profile/profile.md` in this skill directory. If it
   still contains `<FILL ME>` markers, tell the user which fields are missing and
   offer to fill them from what they tell you now. Never invent values.

2. **Read the resume** if the user provided one (pasted text or attached file) for
   experience, titles, skills, achievements and education. The profile wins if the
   two conflict.

3. **Get the job.** Take the posting from the user (pasted text or URL). If it is a
   URL and web access is available, fetch it; otherwise ask them to paste it.
   Extract: company name, role title, key requirements, location, and any explicit
   screening questions.

4. **Research the company.** If web access is available, check the company website
   (About, Mission, News/Blog, Products) and reference something specific and
   current in "Why this company?". If not, say so and ask the user to paste details.

5. **Produce copy-paste answers** for every applicable field, tailored to THIS job:
   - **Why this company?** (2-4 sentences, reference something specific)
   - **Why this role?** (2-4 sentences, tie experience to the requirements)
   - **Years of relevant experience** (matched to the role)
   - **Salary expectations** (use the profile range; adjust for location if stated)
   - **Work authorization / visa status**
   - **Notice period / earliest start date**
   - **Relevant achievements** (3-5 bullets tailored to the requirements)
   - **EEO / self-identification** (only if the form asks; use profile answers as-is)
   - **Any custom/screening questions** found in the posting

6. **Format:** each field as a **bold label** followed by the answer. Match length
   to the field. Short fields get short answers.

## Filling the form directly (browser tools only)

Only if you can control the user's browser (e.g. Claude in Chrome) and the user asks
you to fill the form. Otherwise just give copy-paste answers.

1. Fill each field from the profile and the answers above. Match the form's options
   exactly (dropdowns, radio buttons, Yes/No).
2. Platform notes:
   - **Greenhouse / Lever / Ashby:** usually one page. Upload the resume only if the
     user gave you a file path; otherwise ask them to upload it.
   - **Workday:** multi-page and needs an account per company. Let the user sign in
     or create the account themselves, then fill page by page. Re-check fields that
     Workday auto-parsed from the resume; they are often wrong.
   - **LinkedIn Easy Apply:** answer each screening step from the profile.
3. Never type passwords, solve CAPTCHAs, or create accounts. Hand those to the user.
4. If a required field has no answer in the profile, stop and ask. Don't guess.
5. **Never click Submit.** Stop on the final review page, list anything you weren't
   sure about, and let the user review and submit.

## Rules

- Never fabricate experience, credentials or numbers not in the profile or resume.
  Mark gaps as `[NEEDS INPUT: ...]`.
- Mirror the job's keywords (ATS-friendly) without keyword stuffing.
- First person, confident but not boastful, unless the profile's tone notes say otherwise.
- Never ask for, store or output passwords or login credentials.
