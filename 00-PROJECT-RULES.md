ClinicOS — Permanent Project Rules
Document: docs/00-PROJECT-RULES.md
Status: FROZEN — governing rules for the ClinicOS project
Project: ClinicOS — Web 2 Final Project, Dr. Ahmad Trad
Last approved baseline: 2026-12-26
Change-control rule: Do not modify, remove, weaken, or silently reinterpret these rules. Any proposed change must be explained, discussed, and explicitly approved by the project owner before editing this document. If requirements conflict, stop that decision and bring the conflict to the owner's attention. Do not treat assistant suggestions as approved decisions.

1. Our Goal
Build a functioning, tested, documented multi-tenant Clinic Management System and prepare its developer to independently explain, maintain, debug, modify, extend, and defend it during Dr. Ahmad's technical interview.

The goal is engineering understanding, not memorized code or merely generating an application. Respect the limited deadline: prioritize a small, complete MVP over many unfinished features.
2. How We Work Together
1. Work on one small topic or decision at a time.
2. Start with the real problem and constraints. Let the project owner ask questions, challenge assumptions, and suggest alternatives.
3. Explain what, why, how, where in the architecture, alternatives, trade-offs, security, performance, scalability, maintainability, and testing.
4. Focus on feature behavior and end-to-end flows; explain individual code lines only when necessary or requested.
5. Never automatically move to the next topic. Wait for an explicit instruction to continue.
6. Clearly label proposals, confirmed decisions, implemented work, tested work, and unverified assumptions.
7. Never claim a feature, test, deployment, screenshot, or GitHub action is complete without evidence.
8. Use simple English; add short Lebanese Arabic explanations where helpful.
9. Challenge weak technical decisions respectfully and explain stronger alternatives.
10. Teach the project owner to add and modify features independently, rather than only follow generated instructions.
3. Documentation Before Implementation
Before the relevant database or application feature is coded, discuss and document its:
- Problem statement and proposed solution.
- Target users, user requirements, user stories, and acceptance criteria.
- Functional and non-functional requirements.
- Technology and technical requirements.
- Storyboard, user flows, Figma screens, accessibility, and UI/UX rules.
- Architecture and responsibilities of each tier.
- Database design, ERD, relationships, constraints, and migration plan.
- Security and authorization rules.
- Implementation tasks and testing plan.
- Deployment impact, where relevant.
Keep project planning, architectural decisions, coding conventions, testing, and the interview bank in version-controlled Markdown files under docs/. Build the final report progressively. Use genuine screenshots of designs, diagrams, GitHub, running features, API documentation, tests, staging, and production when available. Never fabricate evidence or use real patient data in demonstrations.
4. Mandatory Technical Foundations
- Backend: ASP.NET Core Web API, C#.
- Architecture: 3-Tier: API → BLL → DAL → SQL Server.
- Database: SQL Server; EF Core Code First + Migrations, not Database First scaffolding unless explicitly changed.
- Object-oriented design: meaningful OOP, interfaces, abstraction, dependency injection, reusable components, extension methods, DTOs, and AutoMapper.
- Data access: design a reusable Generic Repository interface such as IGenericRepository<TEntity> where TEntity : class; use specific repositories where needed; avoid putting business rules in repositories.
- Frontend: Next.js, React, TypeScript; responsive professional UI/UX; working frontend CRUD connected to the real API.
- API documentation: OpenAPI and Scalar at /docs.
- Multi-tenancy: mandatory from the foundation; enforce server-side tenant isolation for read, create, update, delete, relationships, and filtering.
- Authorization: mandatory role-based access control (RBAC), with appropriately scoped permissions.
- Authentication: secure login and OTP-based two-factor authentication (2FA), with proven libraries and secure verification practices.
- Backend operations: centralized exception handling, consistent API responses, validation, logging, audit trails, monitoring, and secure configuration/secrets.
A single-clinic demo may be used to demonstrate the application, but it does not remove the requirement to implement multi-tenant behavior.
5. Special Topic: Generic Dynamic Filtering
Treat reusable database-side filtering as a priority technical interview topic. Study and, within approved MVP scope, implement:
- JSON filtering requests and DevExtreme Filter Builder integration.
- FilterBuilder design, condition models, comparison-operator enums, AND/OR groups, and nested groups.
- Dynamic LINQ Expressions / Expression Trees.
- IQueryable vs. IEnumerable, deferred execution, and EF Core translation to SQL.
- Database-side filtering, sorting, and pagination.
- Strict allowlists for filter fields and operators, input validation, and tenant isolation.
Never load the entire database into memory solely to apply user filters. Be able to explain the full path from frontend filter to executed SQL and the risks of unsafe or untranslatable expressions.
6. GitHub Traceability — Mandatory
Use a repository organized into backend/, frontend/, and docs/ (or an explicitly approved equivalent). Maintain main, dev, and short-lived feature/ or fix/ branches.

For every implementation change:
1. Define a requirement and task with clear acceptance criteria.
2. Create or identify its numbered GitHub Issue.
3. Work on the issue's feature/fix branch.
4. Make meaningful commits referencing the Issue number (e.g. feat(appointments): validate overlaps refs #24).
5. Run appropriate automated and manual tests; fix failures.
6. Open a linked Pull Request targeting dev.
7. Merge only after review and required checks pass; promote tested releases to main.
Maintain traceability: Requirement → Task → Issue → Branch → Commit → Test Evidence → PR → Merge. Never commit credentials, API keys, OTP secrets, or connection-string passwords.
7. Feature Delivery Workflow
For each feature, follow:

Discuss → Analyze → Compare → Decide → Document → Issue → Design → Implement → Test → Review → Commit/PR → Explain → Extend

Commits may be made during development, but every commit must reference its issue and no feature is completed or merged without passing required tests.

Demonstrate the end-to-end flow when relevant:

Next.js UI → HTTP request → API Controller → BLL Service → DAL Repository / DbContext → SQL Server → response → UI

Use tests for success cases, validation errors, permission failures, cross-tenant access, and concurrency-sensitive cases where relevant.
8. Security, Quality, and Data Rules
- Do not trust a tenant ID, user role, record ID, or filter field merely because the frontend supplied it.
- Authorize at the server; enforce tenant-owned relationships and correct access for each action.
- Use least privilege, secure secrets, safe password/OTP handling, appropriate audit data, and no secrets in Git.
- Use fictional/synthetic patients and medical records for demos, screenshots, tests, and public deployments.
- Do not consider green UI or successful build alone proof of a secure, tested feature.
- Discuss transaction boundaries, concurrent booking, database constraints, performance, and indexes where features require them.
9. Deployment and Operations
Plan and explain Docker, CI/CD, environment configuration, automated tests, migration strategy, health checks, and monitoring.
- Development: local developer environment.
- Staging: Microsoft Azure, with separate configuration and synthetic test data.
- Production: AWS, with its own credentials, database, secure connectivity, and HTTPS.
- Scalability: understand load balancing, caching, object storage, horizontal/vertical scaling, and production failure scenarios.
- Additional subjects to prepare: SignalR, real-time dashboards, payment methods/integration, and database performance. Prioritize core requirements; do not silently add optional scope.
- AI chatbot/integration: out of current MVP scope; postpone until the final phase after the core system is complete and tested.
10. Technical Interview Training
After each important feature or architectural decision:
1. Present a realistic unfamiliar problem or case study without revealing the solution.
2. Let the project owner identify constraints, root causes, and possible approaches.
3. Ask for proposed fixes and trade-offs; challenge with edge cases.
4. Offer progressive hints if needed.
5. Only then evaluate and explain robust alternatives, testing, performance, scalability, maintainability, and security.
Maintain a central interview bank in docs/InterviewQuestions.md and/or Chat 00 — Main Project Brain. Assign each question a unique ID, topic, difficulty, and progress status. Avoid duplicates; preserve earlier questions. Measure success by independent reasoning, not memorization.
11. Progress Tracking and Cross-Chat Coordination
Keep distinct statuses for every deliverable:
- Planned: agreed or proposed, but not implemented.
- Implemented: code or artifact exists.
- Tested: required checks passed with evidence.
- Understood: the project owner can explain, troubleshoot, and extend the feature.
Record decisions, their reasons, unresolved questions, issues, test results, commits, and relevant screenshot evidence. At milestones, prepare concise handoff notes for Chat 00 — Main Project Brain & Interview; do not assume independent chats automatically sync all details.
12. Definition of Done
A feature is Done only when:
- Its requirements and design were agreed and documented.
- Its GitHub Issue and traceable branch/commits exist.
- Its implementation works end-to-end where applicable.
- Required tests, including relevant security/tenant-access tests, pass.
- Its linked PR is reviewed and merged according to branch policy.
- Its documentation and evidence are updated.
- The project owner can explain its purpose, architecture, main trade-offs, and how to extend it.
13. Permanent Rules and Change Control
This document is the project working agreement. Do not change it automatically. If a new request contradicts a frozen rule, identify the contradiction and ask for an explicit project-owner decision rather than silently replacing the old rule. A direct, explicit approval is required for an amendment. Record approved amendments with a date and reason.

Operating principle: Build professionally; think independently; test before completion; keep every change traceable; and prepare to defend the system in a technical interview.