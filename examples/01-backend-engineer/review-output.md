# Review: Priya Nair — Backend Engineer (Payments)

### 1. Verdict

**Fit: 40/100 — Stretch**

The tenure bar is cleared: the dates add up to about six years of backend work, and the order-management service is adjacent to the payments domain this role owns. What holds the resume back is evidence — five of the ten must-haves (AWS, CI/CD, PostgreSQL, Kafka, observability) do not appear on the page at all, and no bullet carries a number. First fix: rewrite the two Zeta bullets with the concrete systems and figures, because right now the strongest work reads as "worked on" and "helped improve".

### 2. Requirement match

| Requirement (JD wording) | Type | Verdict | Evidence from resume |
|---|---|---|---|
| 5+ years professional backend engineering | Must | Partial | Dates run Aug 2020 → present (~6 yrs), but the summary says "4 years of experience" — contradiction |
| Strong Python, production experience in FastAPI or Flask | Must | Partial | "Python, Django"; "Built CRUD modules in Django" — Python is proven, the named frameworks are not |
| Solid PostgreSQL: schema design, indexing, query optimisation | Must | Not evidenced | "MySQL" only; no database work described |
| Designing and versioning REST APIs for mobile and web clients | Must | Partial | "Worked on backend APIs for the order management system" — no design, versioning, or clients named |
| Hands-on AWS (ECS or Lambda, S3, CloudWatch) | Must | Not evidenced | No cloud platform mentioned anywhere |
| Docker and CI/CD pipelines (GitHub Actions) | Must | Not evidenced | "Git, Jira" — no containers, no pipeline |
| Automated testing as a habit: pytest, integration tests, fixtures | Must | Partial | "Wrote unit tests for new features" — unit only, framework unnamed |
| Payments, ledger, or reconciliation domain | Must | Not evidenced | Retail order management only; no money movement, ledger, or reconciliation |
| Event-driven systems: Kafka or similar | Must | Not evidenced | Inventory sync is a "script… and cron", not a broker |
| Observability: structured logging, metrics, alerting | Must | Not evidenced | Absent |
| Design and ship payment APIs for 3 client teams | Responsibility | Partial | Order-management APIs exist; multi-client ownership not stated |
| Own database performance for high-volume tables | Responsibility | Partial | "Helped improve performance of the checkout service" — no cause or scale |
| Weekly on-call rotation | Responsibility | Not evidenced | No on-call or incident work |
| Review code and mentor two junior engineers | Responsibility | Not evidenced | "Collaborated with the frontend team and QA"; "Attended daily standups" |
| PCI-DSS or SOC 2 exposure | Nice | Not evidenced | Absent |
| Terraform or infrastructure as code | Nice | Not evidenced | Absent |

### 3. Gaps that matter

1. **No cloud, container, or pipeline evidence.** The JD screens on AWS plus Docker and GitHub Actions; a keyword filter will drop this resume before a person reads it. Cheapest honest fix: if Zeta deploys through a pipeline, name it in the API bullet ("shipped via GitHub Actions to AWS ECS"). If nothing was cloud-hosted, add the one project that was and label it as a project.
2. **No database proof beyond "MySQL".** This role owns transaction-table performance. Fix: one line under either job on schema or index work, with the query it made faster. If you have used PostgreSQL anywhere — including the Inventory Sync tool — name it there rather than in the skills list.
3. **The payments domain is missing, but the adjacency is real.** Fix: rewrite order management as what it actually is — order state, refunds, stock movements — the same shapes a ledger team handles. Do not call it payments.
4. **Every bullet is unquantified.** Fifteen words of "helped improve performance" is the difference between a screen and a rejection. Fix: rewrite bullets 1–3 with `[X]` placeholders filled from your own dashboards.
5. **No ownership or mentoring signal, which the JD asks for twice.** Fix: if you have reviewed others' code, led a release, or owned a service, say it once. "Collaborated" and "attended standups" read as junior.

### 4. Rewritten bullets

**Before:** Worked on backend APIs for the order management system.
**After:** Built and versioned [X] REST endpoints for the order-management service in Python/Django, handling [X] orders per day for [X] downstream teams.

**Before:** Helped improve performance of the checkout service.
**After:** Cut checkout API p95 latency from [X] ms to [X] ms by [the change you made — index, cache, or query rewrite], holding [X] requests per second.

**Before:** Wrote unit tests for new features.
**After:** Added automated tests across [X] order and refund modules, taking coverage from [X]% to [X]% and catching [X] release defects.

*If the tests were not pytest, keep your own framework name — the JD says pytest, but a false claim is worse than a gap.*

### 5. Keywords to add

AWS, Docker, CI/CD, GitHub Actions, PostgreSQL, FastAPI, Kafka, observability, structured logging, metrics, alerting, pytest, ledger, reconciliation, on-call, Terraform, PCI-DSS

Only add the terms you can defend in an interview. AWS, Kafka, and PCI-DSS are the three that will be asked about first.

### 6. Before you send

- [ ] Fix the years: the summary says 4, the dates say about 6 — the dates are a strength here
- [ ] Remove "Date of birth" and "Marital status"
- [ ] Replace every `[X]` with a real figure, or delete the sentence
- [ ] Confirm the PostgreSQL line is true before adding it
- [ ] Be ready for: "You have not worked on payments — why this role?"
