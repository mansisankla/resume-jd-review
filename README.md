# resume-jd-review

Reviews a resume against one specific job description and returns a fit score, a requirement-by-requirement match table, the gaps that matter, rewritten bullets, and the keywords an ATS screens for. Use it before applying to a role, or when someone sends you a posting and asks "am I a fit for this?"

It is one `SKILL.md` file — frontmatter plus instructions, no code, no dependencies. Claude Code and Codex load a skill folder directly; for anything else you paste the same file in, so the behaviour does not change with the tool.

## What you get

Every run follows the same six-part structure, so results are comparable between candidates and between drafts:

1. **Verdict** — a score out of 100 and one of four bands (Strong fit / Worth applying / Stretch / Not a fit), with the single first fix.
2. **Requirement match** — every requirement from the JD, in the JD's own words, marked Met / Partial / Not evidenced, each with the resume line that proves it.
3. **Gaps that matter** — at most five, each with why the role cares and the cheapest honest fix.
4. **Rewritten bullets** — before/after pairs for the bullets sitting on the JD's must-haves.
5. **Keywords to add** — exact terms from the JD that are missing, priority order.
6. **Before you send** — a short checklist of things to verify or remove.

The rules that make it useful are the constraints: it never invents experience, it leaves missing numbers as `[X]` instead of guessing, and it must quote evidence for every "Met".

## Example run

A real input pair, and the review the skill produced from it without edits. The resume is messy on purpose — vague bullets, no metrics, a date contradiction, and personal details that should not be there. Names, contact details and employer names are swapped; the bullets, dates and gaps are the ones the skill actually worked on.

<details>
<summary><strong>Input 1 — resume (paste of what the candidate sent)</strong></summary>

```
PRIYA NAIR
Bengaluru, India | priya.nair@example.com | +91 98XXX XXXXX | linkedin.com/in/priyanair
Date of birth: 14 March 1997 | Marital status: Single

SUMMARY
Software engineer with 4 years of experience building web applications. Good team
player, quick learner, passionate about clean code.

EXPERIENCE

Software Engineer — Zeta Retail, Bengaluru (Jul 2022 – present)
- Worked on backend APIs for the order management system.
- Helped improve performance of the checkout service.
- Collaborated with the frontend team and QA on releases.
- Wrote unit tests for new features.

Junior Developer — Nexa Softech, Pune (Aug 2020 – Jun 2022)
- Built CRUD modules in Django for client projects.
- Fixed bugs reported by customers.
- Attended daily standups and sprint planning.

PROJECTS
Inventory Sync Tool (2023) — Script that syncs stock levels between two systems.
Used Python and cron.

SKILLS
Python, Django, JavaScript, React, MySQL, Git, Jira, HTML/CSS

EDUCATION
B.E. Computer Science, Savitribai Phule Pune University, 2020 — 7.6 CGPA
```

</details>

<details>
<summary><strong>Input 2 — job description</strong></summary>

```
Backend Engineer (Payments) — Fintech, Bengaluru (Hybrid)

About the role
You will own the services that move money: payment initiation, ledger writes, and
reconciliation. You will work closely with product and risk, and you will be on
call for the services you build.

What we are looking for
- 5+ years of professional backend engineering experience
- Strong Python, with production experience in FastAPI or Flask
- Solid PostgreSQL: schema design, indexing, query optimisation
- Experience designing and versioning REST APIs consumed by mobile and web clients
- Hands-on AWS experience (ECS or Lambda, S3, CloudWatch)
- Comfortable with Docker and CI/CD pipelines (GitHub Actions)
- Automated testing as a habit: pytest, integration tests, fixtures
- Payments, ledger, or reconciliation domain experience
- Event-driven systems: Kafka or similar
- Observability: structured logging, metrics, alerting

Nice to have
- Exposure to PCI-DSS or SOC 2 compliance work
- Terraform or other infrastructure as code

What you will do
- Design and ship payment APIs used by 3 client teams
- Own database performance for high-volume transaction tables
- Take part in a weekly on-call rotation
- Review code and mentor two junior engineers
```

</details>

### Output

> ### 1. Verdict
>
> **Fit: 40/100 — Stretch**
>
> The tenure bar is cleared: the dates add up to about six years of backend work, and the order-management service is adjacent to the payments domain this role owns. What holds the resume back is evidence — five of the ten must-haves (AWS, CI/CD, PostgreSQL, Kafka, observability) do not appear on the page at all, and no bullet carries a number. First fix: rewrite the two Zeta bullets with the concrete systems and figures, because right now the strongest work reads as "worked on" and "helped improve".
>
> ### 2. Requirement match
>
> | Requirement (JD wording) | Type | Verdict | Evidence from resume |
> |---|---|---|---|
> | 5+ years professional backend engineering | Must | Partial | Dates run Aug 2020 → present (~6 yrs), but the summary says "4 years of experience" — contradiction |
> | Strong Python, production experience in FastAPI or Flask | Must | Partial | "Python, Django"; "Built CRUD modules in Django" — Python is proven, the named frameworks are not |
> | Solid PostgreSQL: schema design, indexing, query optimisation | Must | Not evidenced | "MySQL" only; no database work described |
> | Designing and versioning REST APIs for mobile and web clients | Must | Partial | "Worked on backend APIs for the order management system" — no design, versioning, or clients named |
> | Hands-on AWS (ECS or Lambda, S3, CloudWatch) | Must | Not evidenced | No cloud platform mentioned anywhere |
> | Docker and CI/CD pipelines (GitHub Actions) | Must | Not evidenced | "Git, Jira" — no containers, no pipeline |
> | Automated testing as a habit: pytest, integration tests, fixtures | Must | Partial | "Wrote unit tests for new features" — unit only, framework unnamed |
> | Payments, ledger, or reconciliation domain | Must | Not evidenced | Retail order management only; no money movement, ledger, or reconciliation |
> | Event-driven systems: Kafka or similar | Must | Not evidenced | Inventory sync is a "script… and cron", not a broker |
> | Observability: structured logging, metrics, alerting | Must | Not evidenced | Absent |
> | Design and ship payment APIs for 3 client teams | Responsibility | Partial | Order-management APIs exist; multi-client ownership not stated |
> | Own database performance for high-volume tables | Responsibility | Partial | "Helped improve performance of the checkout service" — no cause or scale |
> | Weekly on-call rotation | Responsibility | Not evidenced | No on-call or incident work |
> | Review code and mentor two junior engineers | Responsibility | Not evidenced | "Collaborated with the frontend team and QA"; "Attended daily standups" |
> | PCI-DSS or SOC 2 exposure | Nice | Not evidenced | Absent |
> | Terraform or infrastructure as code | Nice | Not evidenced | Absent |
>
> ### 3. Gaps that matter
>
> 1. **No cloud, container, or pipeline evidence.** The JD screens on AWS plus Docker and GitHub Actions; a keyword filter will drop this resume before a person reads it. Cheapest honest fix: if Zeta deploys through a pipeline, name it in the API bullet ("shipped via GitHub Actions to AWS ECS"). If nothing was cloud-hosted, add the one project that was and label it as a project.
> 2. **No database proof beyond "MySQL".** This role owns transaction-table performance. Fix: one line under either job on schema or index work, with the query it made faster. If you have used PostgreSQL anywhere — including the Inventory Sync tool — name it there rather than in the skills list.
> 3. **The payments domain is missing, but the adjacency is real.** Fix: rewrite order management as what it actually is — order state, refunds, stock movements — the same shapes a ledger team handles. Do not call it payments.
> 4. **Every bullet is unquantified.** Fifteen words of "helped improve performance" is the difference between a screen and a rejection. Fix: rewrite bullets 1–3 with `[X]` placeholders filled from your own dashboards.
> 5. **No ownership or mentoring signal, which the JD asks for twice.** Fix: if you have reviewed others' code, led a release, or owned a service, say it once. "Collaborated" and "attended standups" read as junior.
>
> ### 4. Rewritten bullets
>
> **Before:** Worked on backend APIs for the order management system.
> **After:** Built and versioned [X] REST endpoints for the order-management service in Python/Django, handling [X] orders per day for [X] downstream teams.
>
> **Before:** Helped improve performance of the checkout service.
> **After:** Cut checkout API p95 latency from [X] ms to [X] ms by [the change you made — index, cache, or query rewrite], holding [X] requests per second.
>
> **Before:** Wrote unit tests for new features.
> **After:** Added automated tests across [X] order and refund modules, taking coverage from [X]% to [X]% and catching [X] release defects.
>
> *If the tests were not pytest, keep your own framework name — the JD says pytest, but a false claim is worse than a gap.*
>
> ### 5. Keywords to add
>
> AWS, Docker, CI/CD, GitHub Actions, PostgreSQL, FastAPI, Kafka, observability, structured logging, metrics, alerting, pytest, ledger, reconciliation, on-call, Terraform, PCI-DSS
>
> Only add the terms you can defend in an interview. AWS, Kafka, and PCI-DSS are the three that will be asked about first.
>
> ### 6. Before you send
>
> - [ ] Fix the years: the summary says 4, the dates say about 6 — the dates are a strength here
> - [ ] Remove "Date of birth" and "Marital status"
> - [ ] Replace every `[X]` with a real figure, or delete the sentence
> - [ ] Confirm the PostgreSQL line is true before adding it
> - [ ] Be ready for: "You have not worked on payments — why this role?"

Note what it caught that a summary would have missed: the summary says four years while the dates say six, and that contradiction sits exactly on the JD's "5+ years" line. Full copy: [`examples/01-backend-engineer/review-output.md`](examples/01-backend-engineer/review-output.md).

A second, opposite case — a career-adjacent move that scores well — is in [`examples/02-content-strategist`](examples/02-content-strategist): 60/100, with the gap named as domain and format rather than skill.

## How it was tested

Each case was run twice: once to draft the skill, then again in a fresh session with only `SKILL.md` and the two inputs, so what is in `examples/` is what the file produces on its own. What each run got wrong is listed with the edit it forced, because a fix that lives only in one output does not survive the next resume:

| Case | Score | What the run got wrong | What changed in `SKILL.md` |
|---|---|---|---|
| Backend engineer, payments (above) | 40/100 | First draft wrote "no payments experience" and stopped; it did not say what to do about it | Gaps must carry the *cheapest honest fix*, and the rewrite block became mandatory |
| Content strategist, B2B SaaS | 60/100 | Counted consumer campaign work as B2B content experience | Career-change rule added: transferable evidence is `Partial`, never `Met`, and the verdict must say the gap is domain |
| Both | — | Drafted a rewrite with a plausible-looking "40% faster" | Rule 4: missing numbers stay `[X]` and say "add your real figure" |
| Both | — | Opened with praise ("strong resume overall") | Rule 6: no flattery, no padding |

## Install

Pick the tool you already use.

**Claude Code**

```bash
mkdir -p ~/.claude/skills
cp -r resume-jd-review ~/.claude/skills/
```

Then call it with `/resume-jd-review` and paste the resume and JD. If this is your first skill, restart Claude Code once so it picks up the folder.

**Codex**

```bash
mkdir -p ~/.codex/skills
cp -r resume-jd-review ~/.codex/skills/
```

Call it with `$resume-jd-review`.

**ChatGPT**

Open Plugins → Skills, add a new skill, and paste the contents of `resume-jd-review/SKILL.md`. Call it with `@resume-jd-review`.

**Cursor, Copilot, or anything else**

Clone the repo and keep `resume-jd-review/SKILL.md` in the project, or paste it in as the first message. The format is the same; only the invocation differs.

## Repo layout

```
resume-jd-review/
  SKILL.md                  the whole skill: frontmatter plus instructions
examples/
  01-backend-engineer/      resume, JD, and the review it produced
  02-content-strategist/    a second case with a very different outcome
README.md
.gitignore
```

## Notes on the design

- The description in the frontmatter is what makes the tool reach for the skill unprompted, so it names the task the way people ask for it: "does my resume fit this job", "tailor my resume", "screen this against the JD".
- Scoring is weighted (must-haves 40%, experience depth 20%, impact evidence 15%, nice-to-haves 10%, ATS hygiene 15%) so the number is reproducible rather than a vibe.
- The "never invent" rules are the point. A review that flatters is worse than no review, because it sends someone into an interview they cannot defend.
