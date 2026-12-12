# ATS check: what the parser actually reads

An applicant tracking system reads the PDF's **text layer**, not the page you see. A
resume that looks fine can come out as glyph names, scrambled columns or missing
dates. Check the picked resume before uploading it. Adapted from `/apply` step 5d in
[ai-job-search](https://github.com/MadsLorentzen/ai-job-search).

## 1. Extract the text

```bash
pdftotext -layout -enc UTF-8 "<resume.pdf>" -
```

Keep `-enc UTF-8`: some builds default to Latin-1 and mangle correct non-ASCII text.
No `pdftotext`? Try pypdf (`pip install pypdf`), and pipe its output into the date
check below instead of `pdftotext`:
`python3 -c "import sys,pypdf; print('\n'.join(p.extract_text() for p in pypdf.PdfReader(sys.argv[1]).pages))" "<resume.pdf>"`.
If neither works, say the parse check was skipped and do the keyword check against
the file as you read it. A `.docx` or `.txt` resume skips step 2.

Use this extracted text for everything that counts what a resume "shows" (resume
pick, fit check, keyword table). Never count text that only exists in the rendered
page.

## 2. Parse checks (on the picked resume)

- **Text came out:** no `(cid:123)` markers, no `�`, no visible section missing.
- **Email and phone are plain text.** An icon or a link target alone is invisible to
  an ATS. Icon glyph names next to the real address are harmless.
- **Reading order:** section headings come out in the page's order, and lines from
  two columns are not interleaved.
- **Dates:** each role and degree has a start and an end. Ranges joined with an en
  dash or em dash (`2021–2024`, `Dec 2024 – Sep 2026`) are flagged: Workday has
  dropped such dates on import. A plain hyphen (`2021-2024`) is safe. Check with
  Python, which works the same on macOS, Linux and Windows (`grep -P` does not):

  ```bash
  pdftotext -enc UTF-8 "<resume.pdf>" - | python3 -c "import re,sys; [print(n, l.strip()) for n,l in enumerate(sys.stdin,1) if re.search(r'\d{4}\s*[\u2010-\u2015]\s*([A-Za-z]{3,9}\.?\s*)?(\d{4}|[Pp]resent|[Nn]ow|[Cc]urrent)', l)]"
  ```

  Any output line is a flagged range. On Windows use `python` if `python3` is missing.

A failure is a problem with the file, not something to fix in the form. Report it,
name the fix (Word or Google Docs: replace the dash in each date range with a plain
`-`; LaTeX: write `-` instead of `--`), and
let the user decide whether to fix it first or upload as is. Don't block.

## 3. Keyword table

Use the requirements list from SKILL.md step 2 (don't derive a second one). Match each against the extracted text:

| Status | Meaning | What to do |
|---|---|---|
| **covered** | The posting's term appears (or a trivial inflection) | nothing |
| **synonym only** | Same thing under another name ("K8s" vs "Kubernetes") | Use the posting's term in the form answers where it's true. Suggest it for the resume. |
| **missing, you have it** | The profile shows it, this resume never says it | Put it in the free-text answers with evidence. Suggest adding it to the resume. If another resume shows it, say so. |
| **missing, gap** | Not in the profile either | Leave it out. Never stuff keywords. The fit check's gaps cover it. |

A multi-word phrase reported missing can be an extraction artifact (extra spaces
around punctuation). Re-check before calling it missing.

## 4. Output (short)

```markdown
**ATS check (`pm.pdf`, pdftotext):** parse OK | dates: 2 ranges use an en dash (Workday may drop them)
| Keyword | Priority | Status | Note |
|---|---|---|---|
| SQL | required | covered | Experience, line 3 |
| A/B testing | required | missing, you have it | in profile: "ran pricing experiments"; SWE resume shows it |
| Kubernetes | preferred | missing, gap | |
```

Show only required items plus any preferred item that isn't covered. Keep the
extracted text in the conversation; never write it to a file in the repo.
