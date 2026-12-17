# Vitalis Kavhinga

**Software Engineer · Enterprise Systems**
Java · Spring Boot · PostgreSQL · Vue · TypeScript

I build business software: procurement, property and lease management, recruitment, and multi-tenant SaaS platforms. Most of my work automates processes that companies in Zimbabwe still run on paper, spreadsheets and WhatsApp: purchase requisitions, approvals, rent ledgers, hiring pipelines.

I care about the parts that make business systems trustworthy: tenant isolation enforced by the database, ledgers that are never edited in place, audit trails on every state change, and tests that run against a real PostgreSQL.

Based in Harare, Zimbabwe. Open to software engineering roles, on-site or remote.

## Stack

| Area | Tools |
|---|---|
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Data JPA, Flyway · also Laravel (PHP) and FastAPI (Python) |
| Frontend | Vue 3, React, Next.js, TypeScript, Tailwind CSS, Inertia.js |
| Data | PostgreSQL (row-level security, migrations, query design), Supabase |
| Testing | JUnit 5, Testcontainers, PHPUnit, pytest, Vitest |
| Delivery | Docker, Docker Compose, GitHub Actions, Linux VPS, Vercel |

## Featured work

**[procurement-workflow](https://github.com/veekays843/procurement-workflow)**: Spring Boot REST API for purchase requisitions, multi-level approvals and purchase orders. Layered architecture, PostgreSQL row-level security for multi-tenancy, audit trail, and integration tests against a real database.

**[engineering-case-studies](https://github.com/veekays843/engineering-case-studies)**: write-ups of the commercial products I have built, with architecture diagrams and the engineering decisions behind them. The products' source code is private.

| Case study | What it is | Stack |
|---|---|---|
| [Procurement OS](https://github.com/veekays843/engineering-case-studies/blob/main/procurement-os.md) | Procurement suite: requisitions, approvals, RFQs, vendor bids, purchase orders, three-way invoice matching | Java 21, Spring Boot, PostgreSQL, Keycloak, Next.js |
| [Property OS](https://github.com/veekays843/engineering-case-studies/blob/main/property-os.md) | Rent, levies and lease management for residential estates | Laravel, Vue 3, TypeScript |
| [Capped ATS](https://github.com/veekays843/engineering-case-studies/blob/main/capped-ats.md) | Applicant tracking with CV parsing and explainable candidate scoring | Next.js, TypeScript, PostgreSQL |
| [Capped (capstone)](https://github.com/veekays843/engineering-case-studies/blob/main/capped-capstone.md) | Diploma capstone: mobile job matching with skill-gap analysis | Flutter, Flask, PostgreSQL |

## How I work

- **Design first.** Architecture notes and decision records before code; requirements traced to modules.
- **Make the database guard the data.** Constraints, row-level security and append-only ledgers, not just application checks.
- **Test what matters.** Business rules get unit tests; persistence and tenant isolation get integration tests against PostgreSQL.
- **Use AI deliberately.** I use AI coding agents to move faster on my commercial products. I own the design, review every change and verify behaviour with tests. The code in my public repositories is code I can walk through line by line.

## Contact

<!-- Add your preferred contact, e.g. LinkedIn or a work email: -->
- GitHub: [@veekays843](https://github.com/veekays843)
