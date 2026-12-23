# Yuvaraj Krishnaraju

**Staff Engineer, Data Platform, Rakuten Rewards**

13+ years across full-stack development, cloud-native architecture and distributed systems. I own the Enrich Data Portal end to end: requirements from internal data science teams, architecture, and delivery of both the React/TypeScript frontend and the Flask/Spring Boot backends. I lead a team of 9 inside a 31-engineer tribe.

The portal is how data science and engineering teams orchestrate pipelines across Snowflake, Kafka, PostgreSQL and AWS. If a pipeline runs on the platform, it was configured, released and monitored through something I built.

---

## Scope of ownership

| Area | What I own | Stack |
|---|---|---|
| **Enrich Data Portal** (`rr-data-portal`) | Workflow builder, data governance, eventing, finance feeds, reporting hub, AI Studio, access control | React 18, TypeScript, Redux Toolkit, MUI, Tailwind |
| **Enrich Flow APIs** (`enrich-flow-apis`) | Backend behind the portal, plus the Spring Boot migration (`enrich-flow-springboot`) | Python, Flask, Java, Spring Boot, boto3, Snowflake |
| **Journey System** | Built from scratch: `rr-journey-management` (write side), `rr-journey-query` (read side), `rr-journey-delete` (GDPR erasure), `rr-journey-common` (shared contracts) | Java 25, Spring Boot 4, DynamoDB, Kafka outbox, OpenSearch |

The Journey System is a CQRS design sized for 19M writes a day, with privacy erasure wired into the Rakuten privacy center.

---

## By the numbers

Counted from GitHub and git history across the `rewards-enrich` org, June 2024 to December 2026. Nothing below is estimated.

| | |
|---|---|
| Commits | **4,000+** |
| Pull requests merged | **258** across 6 repos |
| Pull requests reviewed for other engineers | **90+** across 9 repos |
| Repositories contributed to | **11** |
| Active months | **30+** (June 2024 to December 2026) |

---

## Two eras, one trajectory

I split my history at **8 October 2025**, the first commit of AI tooling configuration (`CLAUDE.md`) in my repos. Everything before that date predates AI tooling in these repos.

### Before AI tooling (June 2024 to October 2025)

Built and hardened the portal by hand. 75 PRs merged and roughly 1,600 commits across two repos, with 18 active months on the portal alone.

The work in this period was foundations, not features for their own sake:

- **Access model.** Viewer role and role-based gating across the portal (PR #292, the largest single change of the period).
- **Build and runtime.** Webpack migration, browser caching and background sync, service worker and DLQ handling.
- **Platform capabilities.** S3 manager, secrets management, workflow creation from JSON schema, editable target tables.
- **Test safety net.** Workflow management coverage, a unit test campaign, and test automation for the eventing app. I built the net before I scaled output.
- **Release discipline.** Versioned release trains and hotfix handling for a tool other teams depend on daily.

### With AI tooling (October 2025 onward)

Same ownership, wider surface. 183 PRs merged and roughly 3,100 commits, including four new services in a language that was not part of the original stack.

- **Journey System shipped from zero** in four repos, Java 25 with virtual threads, DynamoDB single-table design, Kafka via the outbox pattern.
- **Reporting Hub** with Metric Catalog, approval workflow and GitHub-backed governance.
- **AI query optimization** for Snowflake workloads (cost trend plus SQL analysis) with persisted reports.
- **Data quality monitor**, KPI tree and business performance reporting.
- **Access Control** folded into one admin model with group admins and audit trail.
- **Flask to Spring Boot migration** of the Enrich Flow APIs targeting functional equivalence.
- **Engineering practice.** Spec-first delivery through Forge, with a 100% coverage and zero Sonar issue gate on changes.

```mermaid
xychart-beta
    title "Commits per quarter (portal + flow APIs)"
    x-axis ["24Q2","24Q3","24Q4","25Q1","25Q2","25Q3","25Q4","26Q1","26Q2","26Q3","26Q4"]
    y-axis "commits" 0 --> 950
    bar [103,265,166,184,222,607,198,639,505,887,669]
```

### What the comparison shows

| | Before | After |
|---|---|---|
| Repos shipped to | 2 | 6 |
| Languages in production | TypeScript, Python | TypeScript, Python, Java |
| Merged PRs per month | about 5 | about 13 |
| Net-new services built | 0 | 4 |

Merged PR throughput grew about 2.5x, and the scope moved from maintaining and extending one product to launching new services. Part of that is tooling. Part of it is that I took on the Journey System, which would have been a separate team's project two years ago. I use AI to compress the typing and the lookups, and I keep the decisions: architecture, trade-offs, review and the quality gates.

---

## How I work

- **Context before code.** Requirements, architecture and call-flow specs are written and reviewed before implementation. They live in the repo next to the code.
- **Quality gates are non-negotiable.** Full coverage and clean static analysis on every change, enforced in CI.
- **Review is part of the job.** 90+ reviews for other engineers, because a team of 9 only scales if the review bar does.
- **Privacy and compliance by design.** GDPR erasure, role-based access and audit trails are built in at the start, not retrofitted.

---

## Stack

`TypeScript` `React` `Redux Toolkit` `Python` `Flask` `Java 25` `Spring Boot 4` `Snowflake` `Kafka` `DynamoDB` `PostgreSQL` `OpenSearch` `AWS (Lambda, S3, EventBridge, EKS)` `Kubernetes / Argo` `Helm` `GitHub Actions` `Datadog`
