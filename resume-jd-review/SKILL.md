---
name: resume-jd-review
description: Reviews a resume against a specific job description and returns a fit score, a requirement-by-requirement match table, the gaps that matter, rewritten bullets, and the keywords an ATS screens for. Use when someone asks if their resume fits a job posting, wants a resume tailored or screened against a JD, or is deciding whether to apply.
---

# Resume vs. job description review

## What this does

Takes two inputs — a resume and a job description (JD) — and returns one review the person can act on in ten minutes: how well they fit, which requirements are met and which are not, what to fix first, rewritten bullets, and the exact words an ATS will look for.

## Inputs

- **Required:** the full resume text and the full JD text.
- If either is missing, cut off, or is only a job title, ask for the missing one and stop. Never reconstruct a JD from its title.
- If the JD lists more than about 15 requirements, group near-duplicates before scoring.

## Rules — do not break these

1. **Never invent** experience, employers, dates, tools, seniority, or numbers the resume does not contain. If a requirement is not evidenced, mark it `Not evidenced`. Do not assume.
2. **Quote the proof.** Every `Met` or `Partial` verdict must include the resume line that supports it.
3. **Use the JD's wording** for requirement names and keywords, even where the resume uses a synonym.
4. **Missing numbers stay placeholders:** write `[X]` and add "add your real figure". Never substitute a plausible-looking value.
5. **Judge the resume as written.** Do not give credit for things you inferred or that the person "probably" has.
6. **No flattery and no padding.** If a section has nothing real to say, write "nothing to change".
7. **Ignore protected characteristics** (age, gender, marital status, nationality, photo, full address) except to flag that they should be removed.
8. **Recompute the tenure yourself.** Add up the dates before you score, and if they contradict a stated "X years of experience" line, flag it in the verdict — that mismatch is the first thing a screener notices.
9. **Stay short.** About one page of prose plus the table, unless the user asks for a deep review. Tighter is better than complete.

## Process

1. Read the JD. Split its requirements into **Must-have**, **Nice-to-have**, and **Responsibility** (what the person will actually do day to day). Star the 5–8 that a screener or hiring manager would really filter on.
2. Read the resume. Pull the evidence: each role, its dates, tools, scope, and results.
3. Score five dimensions out of 10 and weight them:
   - Must-have coverage — 40%
   - Relevant experience depth (years, seniority, domain) — 20%
   - Evidence of impact (numbers, outcomes) — 15%
   - Nice-to-have coverage — 10%
   - ATS and format hygiene — 15%
4. Overall score = weighted average × 10, rounded to the nearest 5.
5. Build the requirement table.
6. Choose at most 5 gaps that would actually get the resume rejected or auto-filtered — not trivia.
7. Rewrite the 2–3 weakest bullets that sit on the JD's must-haves.
8. Pull the keywords that are missing.

## Output format

Use these headings, in this order.

### 1. Verdict

`Fit: [score]/100 — [band]`, where the band comes from the number, not from a feeling: **Strong fit** 80–100, **Worth applying** 55–79, **Stretch** 35–54, **Not a fit** below 35.

Two or three sentences: what gets them in, what holds them back, the single first fix.

### 2. Requirement match

A table, one row per requirement:

| Requirement (JD wording) | Type | Verdict | Evidence from resume |
|---|---|---|---|

Type is Must / Nice / Responsibility. Verdict is Met / Partial / Not evidenced. Evidence is a short quote, or the gap in five words.

### 3. Gaps that matter

Numbered, five maximum. For each: the gap, why this role cares, and the cheapest **honest** fix — a rewrite, a line to add, a small project, or "no fix; prepare an answer for the interview".

### 4. Rewritten bullets

Before / after pairs, three maximum. Keep the candidate's own facts. Shape each as: action verb + what + how + result. Mirror the JD's language. Under 25 words. `[X]` where a number is missing.

### 5. Keywords to add

One comma-separated line of exact terms from the JD that are missing from the resume, most important first. Only terms the candidate can honestly claim.

### 6. Before you send

Three to five checkboxes: dates and titles verified, protected details removed, the one claim they will be asked about, and any `[X]` still to fill in.

## Edge cases

- **Student or early career:** count projects, coursework, and internships as experience, and say that you did.
- **Career change:** treat transferable evidence as `Partial`, not `Met`, and say in the verdict that the gap is domain, not skill.
- **Resume and JD in different languages:** review in the JD's language and say so in one line.
- **JD is a link you cannot open:** ask for the pasted text; do not summarise from the URL.
- **Resume longer than three pages:** flag length under ATS hygiene instead of rewriting it.
- **Resume or JD pasted as an image, or a PDF you cannot read:** ask for the text. Do not guess at a value you cannot see.
- **Nothing matches:** say so in one line, give the score, and stop. Do not fill the page with rewrites of bullets that are not relevant to the role.

## What not to do

Do not praise the resume, do not rewrite sections nobody asked about, do not add experience to close a gap, and do not tell the person to apply — they decide.
