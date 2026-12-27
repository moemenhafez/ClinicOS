Document: docs/01-Project-Overview.md
Version: 3.0 — Final Approved Overview
Approval Date: 2026-12-27
Project Type: Multi-Tenant Full-Stack Clinic Management System
Target Audience: Small and Medium-Sized Outpatient Clinics
Document Status: Approved for planning; implementation and testing not yet verified
1. Problem Statement
Medical clinics manage interconnected administrative and clinical operations, including patient registration, appointment scheduling, walk-in consultations, medical documentation, staff responsibilities, and billing.

When these processes rely on manual methods or disconnected systems, clinics may experience scheduling conflicts, duplicated information, operational delays, and difficulties coordinating patient care.

Additionally, managing sensitive medical information requires appropriate access controls and clear separation of responsibilities between clinic staff.

There is a need for an integrated clinic management platform that supports efficient daily operations while maintaining secure access to patient information and separation between independent clinics.
2. Proposed Solution
ClinicOS is a multi-tenant, full-stack clinic management platform designed primarily for small and medium-sized outpatient medical clinics.

The system aims to centralize administrative, clinical, and financial operations, including patient registration, doctor management, appointment scheduling, walk-in visits, basic medical consultations, patient visit history, invoicing, and payments.

Each clinic will operate in a logically isolated environment, with clinic-specific user accounts, role-based access control (RBAC), and OTP-based two-factor authentication to protect sensitive information.

ClinicOS will provide dedicated interfaces for Clinic Administrators, Doctors, and Receptionists, allowing each user to perform operations according to their authorized responsibilities.

The platform will be developed using ASP.NET Core Web API with three-tier architecture, Entity Framework Core Code First, SQL Server, and Next.js with React and TypeScript. Its architecture will support maintainability, testing, scalability, and future expansion.
3. Project Objectives
3.1 Main Objective
To design, develop, test, and deploy a secure, multi-tenant clinic management application that integrates the main administrative, clinical, and financial operations of small and medium-sized outpatient clinics.
3.2 Specific Objectives
1. Centralize Clinic Operations
   Provide a unified system for managing patients, doctors, staff, appointments, walk-in arrivals, and basic billing operations.
2. Support Medical Consultations
   Enable authorized doctors to create medical visits, document consultations, and access permitted patient visit history.
3. Implement Multi-Tenancy and Access Control
   Maintain logical separation between clinics, support clinic-specific user accounts, enforce role-based permissions, and implement OTP-based two-factor authentication.
4. Improve Workflow Organization
   Support patient check-in, appointment status management, doctor assignments, and the coordination of daily outpatient operations.
5. Develop a Maintainable Full-Stack Application
   Implement a responsive Next.js frontend and an ASP.NET Core backend using three-tier architecture, Entity Framework Core Code First, and SQL Server.
6. Ensure Quality, Security, and Deployment Readiness
   Implement automated tests, input validation, auditing, error handling, secure configuration, CI/CD, and deployment to the required staging and production environments.
3.3 Success Evaluation
Project success will be evaluated through functional demonstrations, authorization and tenant-isolation tests, verified database operations, frontend-backend integration, automated test results, and deployment evidence.

Detailed measurable acceptance criteria are defined in Section 7.

All objectives describe planned work and must be verified before being reported as completed.
4. Project Scope
4.1 Target Audience
ClinicOS is designed primarily for small and medium-sized outpatient medical clinics.
4.2 Included Features
The first release will include:
1. Clinic Onboarding: Secure creation of a clinic and its first Clinic Administrator by a separately authenticated Platform Administrator, using a protected provisioning workflow.
2. Clinic Management: Clinic configuration, staff accounts, clinic-scoped role assignments, and permissions.
3. Patient Management: Registration, search, updates, and patient information management.
4. Doctor Management: Doctor profiles, clinic assignments, and basic availability.
5. Appointment Management: Booking, rescheduling, cancellation, check-in, and concurrency-safe prevention of overlapping active appointments for the same doctor.
6. Walk-in Management: Receptionist-managed patient arrivals; authorized doctors initiate consultations without requiring a previous booking.
7. Medical Visits: Basic consultation notes, visit completion, authorized medical history, and traceable amendments to completed records.
8. Billing and Payments: Invoices, payments, payment status, controlled voiding, and traceable corrections.
9. Real-Time Dashboards (DASH-001): Role-specific statistics that update automatically after committed data changes, including changes made from another connected workstation, using SignalR.
10. System-Wide Auditing (AUDIT-001): Audits of all data-changing operations, security events, denied access, and reads of sensitive medical records, without copying private clinical content into general audit logs.
4.3 Mandatory Technical Requirements
- Multi-tenancy with backend-enforced tenant isolation and record-level authorization.
- Clinic-scoped RBAC, strict separation between administrative and clinical permissions, and safeguards against account impersonation.
- Separate staff accounts per clinic with globally unique Login IDs; reuse of an email across different clinics is permitted.
- A separate, tenantless Platform Administrator identity domain with mandatory 2FA.
- Clinic Admin-provisioned staff accounts, one-time activation, private permanent passwords, and mandatory OTP-based 2FA.
- ASP.NET Core Web API separated into API, BLL, and DAL layers.
- EF Core Code First with migrations and SQL Server.
- Next.js, React, TypeScript, and accessible responsive interfaces.
- Generic repositories, dependency injection, DTOs, AutoMapper, extension methods, and maintainable OOP design.
- Secure database-side dynamic filtering (including nested AND/OR conditions), sorting, pagination, and tenant-aware field/operator allowlists.
- Input validation, centralized exception handling, secure configuration, structured logging, monitoring, and health checks.
- Transaction and concurrency protections for appointments, financial records, and critical audit entries.
- Automated functional, integration, authorization, tenant-isolation, auditing, and real-time dashboard tests.
- GitHub Issues, feature branches, traceable commits, pull requests, and CI/CD checks.
- Docker; Azure staging and AWS production deployment, with separate secrets and configurations.
- Figma designs, ERD, architecture and requirements documentation, tested screenshots/evidence, and final report.
4.4 Excluded from the First Release
- Hospital inpatient, intensive-care, operating-room, and emergency-department systems.
- Advanced laboratory and radiology integrations.
- Insurance claims and external electronic prescription integrations.
- Advanced multi-branch administration.
- Complex SaaS subscription billing.
- AI chatbot and other AI integrations.
- Advanced analytics beyond the required operational dashboards.
4.5 Delivery Strategy and Scope Verification
The first implementation priority is one integrated, testable workflow:

Login and 2FA → Patient Registration/Selection → Appointment or Walk-in → Medical Visit → Invoice → Payment → Dashboard Update and Audit Verification.

Tenant isolation, authorization, and auditing must be present from the start of this workflow. Expand other features only after the core path works and has appropriate tests. No item is considered complete merely because it appears in the scope or UI.
5. Stakeholders, Roles, and Permissions
5.1 Platform Administrator — Separate Identity Domain
Platform Administrators are not clinic users. They authenticate through a separate platform-level identity and authorization boundary, have no TenantId, and must use 2FA.

Their responsibilities include creating or approving clinics, provisioning each clinic's first Clinic Administrator, and managing authorized platform operational settings. Provisioning must be protected; unrestricted public creation of clinics or platform administrators is not permitted.

Platform Administrators have no automatic access to clinic clinical notes or patient data, cannot impersonate clinic users, and cannot use platform status to bypass clinic authorization. Any exceptional infrastructure access must be separately controlled and audited.
5.2 Clinic Administrator
Clinic Administrators manage staff provisioning, administrative permissions, patient administration, appointments, billing, operational dashboards, and authorized clinic audit metadata only within their own tenant.

They cannot read clinical notes merely because they are admins. They must not be able to obtain clinical access by taking over a Doctor's identity, resetting the Doctor's authentication factors to credentials they control, altering recovery channels without independent verification, using a “login as” feature, or self-assigning clinical permissions. Administrative account management is not permission to become another user.
5.3 Doctor
An authorized Doctor can view appropriately assigned appointments and patients, see the assigned waiting queue, initiate and complete medical visits, write and amend clinical notes, and read permitted patient history.

Doctor-initiated consultation means starting a real clinical visit for a registered, appropriately assigned patient. It does not authorize the Doctor to bypass reception check-in/arrival rules, create arbitrary patients, access another clinic, or read another Doctor's patients without an applicable authorization rule.
5.4 Receptionist
Receptionists register patients, arrange and change appointments, record walk-in arrivals and check-in, manage the authorized waiting queue, and perform approved administrative billing activities. They cannot read or edit private clinical notes.
5.5 Role-by-Action Matrix
Action	Platform Admin	Clinic Admin	Doctor	Receptionist
Create clinic and first Clinic Admin	Yes	No	No	No
Manage clinic staff and administrative roles	No	Yes*	No	No
Grant clinical access or recover Doctor identity unilaterally	No	No	No	No
Register/update administrative patient details	No	Yes	No	Yes
Book, reschedule, or cancel appointments	No	Yes	No	Yes
Record walk-in arrival and check-in	No	Yes	No	Yes
View administrative appointment information	No	Yes	Assigned	Yes
Start or complete medical visit	No	No	Authorized	No
Read clinical notes or patient medical history	No	No	Authorized	No
Write or amend clinical notes	No	No	Authorized	No
Create invoices and record payments	No	Yes	No	Yes
View operational dashboards	Platform-only data	Yes	Authorized	Yes
View authorized audit metadata	Platform-only events	Restricted**	No	No
Impersonate another account	No	No	No	No
Clinic Admin powers exclude self-granting clinical access and account-takeover actions. Clinically privileged identity issuance and changes require independent identity verification and a separately authorized approval path; exact approvals and the small-clinic exception workflow will be specified in the security design.

Clinic audit visibility excludes clinical-note contents and is limited by sensitivity, purpose, and tenant authorization.

One clinic account may have multiple roles within that clinic. Roles never carry across tenants. A Doctor who is also a Clinic Admin remains subject to clinical patient-assignment rules and cannot use administrative privileges to broaden clinical access.

All permissions are enforced at the API and service/data-access boundaries, not only by hiding frontend controls.
6. Security, Integrity, Identity, and Auditing Policies
6.1 Identity Model and Provisioning
- Each clinic staff account is linked to exactly one tenant. The same person working for two clinics receives two independent accounts.
- A staff account has a globally unique Login ID; email addresses can recur across tenants. Login uses the Login ID, not an email alone.
- The Clinic Admin initiates staff provisioning and securely supplies a short-lived, one-time activation credential. This is not the Doctor's permanent password.
- A Doctor's initial activation requires independent verification of the intended Doctor through a channel or approval not controlled solely by the provisioning Clinic Admin. Merely knowing the admin-supplied temporary password must not grant access to clinical notes or allow an admin to enroll their own OTP factor as that Doctor.
- Before normal access, the account owner establishes a private password and enrolls in mandatory OTP 2FA.
- Clinic Admins cannot view permanent passwords, OTP secrets, recovery codes, or reset tokens. They may request recovery initiation but cannot complete another person's recovery or redirect it to themselves.
- The backend binds sessions to the authenticated account and its tenant; no client-supplied TenantId can independently establish authorization.
- Platform Administrators use a separate platform identity and login domain with no TenantId and mandatory 2FA. Their tokens are not accepted as clinic sessions.
The practical identity-verification, privileged-role approval, and exceptional small-clinic onboarding flows must be specified and tested before clinical access is enabled. The first release must not substitute an insecure admin-controlled shortcut.
6.2 OTP and Account Recovery Baseline
For the first release, use TOTP via an authenticator application as the planned second factor. The baseline design is:
- Six-digit codes rotating approximately every 30 seconds, with limited clock-drift tolerance.
- A maximum of five failed OTP verifications within a ten-minute window, followed by a temporary restriction and appropriate security logging.
- Independent factor enrollment and recovery material for each clinic account and every platform account.
- Secure one-time recovery codes with protected storage and single-use enforcement.
- Account-specific recovery using the Login ID and independent verification of the owner; a shared email address must never cause ambiguity about which account is being recovered.
- Generic error messages that avoid disclosing whether an account exists.
- Recovery, factor replacement, and privileged role grants cannot be completed solely by the affected clinic's administrator, including by modifying the recovery channel first.
- No passwords, OTP seeds/codes, recovery codes, tokens, or confidential medical-note contents in general logs.
Exact expiry and abuse-control parameters will be verified in the detailed security specification and tests; any change to these approved baseline requirements needs an explicit documented decision.
6.3 Tenant and Clinical Record Isolation
- Server-side authorization verifies identity, active tenant membership/account status, clinic-scoped permissions, and record-level clinical access.
- Queries, writes, foreign-key references, attachments, dashboard events, and audit access must respect tenant boundaries.
- EF Core tenant query filters are defense in depth, not a substitute for explicit authorization and write checks.
- Platform access does not override patient confidentiality.
- The frontend never determines authorization by changing a tenant parameter or hiding a button.
6.4 Scheduling Integrity and Concurrency
Overlapping active appointments for the same Doctor must be rejected. For half-open appointment intervals, the overlap rule is:

ExistingStart < NewEnd AND ExistingEnd > NewStart

The backend must validate appointment status, tenant, Doctor availability, and configured scheduling rules. The check and insert/update must be performed with a concurrency-safe database transaction/locking or equivalent strategy. Simultaneous conflicting requests must not both succeed.
6.5 Medical Record Integrity
- Hard deletion of medical visits and clinical notes is prohibited through normal application workflows.
- A completed visit is not silently overwritten; corrections use a traceable amendment referencing the original entry.
- Amendments record the author, UTC time, reason, and updated content while preserving the original history under clinical access restrictions.
- Medical record reads, permitted changes, and unauthorized read attempts are audited using minimal metadata, not copies of the note text.
6.6 Financial Record Integrity
- Issued invoices are not hard-deleted. Incorrect invoices are voided by an authorized action with a reason.
- Posted payments are not silently erased or overwritten; use traceable reversals or adjustments where needed.
- Financial operations use appropriate transactions and generate audit records consistent with the committed business change.
6.7 System-Wide Auditing (AUDIT-001)
ClinicOS must record, as applicable:
- All successful creates, updates, archives/deactivations, voids, status changes, and role/permission changes.
- Failed logins, failed OTP checks, authentication recovery and factor-change events.
- Denied access and cross-tenant access attempts.
- Successful and denied access to sensitive medical records.
- Critical platform and clinic configuration changes.
Audit entries include, when applicable, the actor/account, tenant or platform scope, UTC timestamp, operation, target entity and record ID, result, correlation/request ID, and relevant non-sensitive changed-field metadata. Attempts before authentication may not have a confirmed actor or tenant; record what is known without inventing identity.

Protect audit data against unauthorized modification and deletion, restrict who can view it, and never include passwords, OTP secrets, recovery tokens, or unnecessary private clinical details. Critical data changes and their audit entries must be persisted atomically where applicable. Security events that do not change business records still require suitable audit capture.
6.8 Live Dashboard Security (DASH-001)
- SignalR delivers tenant-scoped, role-appropriate update notifications after a successful database commit.
- Authorized clients refresh/reconcile statistics from the backend; never treat a SignalR group alone as proof of authorization.
- Disconnected clients reconnect and resynchronize.
- Dashboard metrics must not expose confidential clinical-note text.
7. Measurable Success Criteria
ID	Acceptance Criterion
AC-001	A tenant and its first Clinic Admin can be securely provisioned by an authenticated, 2FA-verified, tenantless Platform Administrator.
AC-002	Clinic staff activate accounts securely, replace temporary credentials, and complete mandatory 2FA; a Clinic Admin cannot use account provisioning or recovery to access a Doctor's account.
AC-003	100% of cross-tenant access attempts in the defined security test suite are rejected without disclosing another clinic's data.
AC-004	100% of tested unauthorized clinical-note reads and writes are denied, including attempts via Clinic Admin and Platform Admin credentials.
AC-005	In simultaneous conflicting booking tests, no two overlapping active bookings for the same Doctor both succeed.
AC-006	An authorized Doctor can complete scheduled and walk-in consultations; a receptionist cannot create or edit clinical notes.
AC-007	A completed medical visit can be amended while preserving the original documentation and amendment history.
AC-008	An issued invoice can be voided without physical deletion; adjustments remain traceable.
AC-009	Under defined healthy demonstration/test conditions, at least 95% of relevant dashboard changes become visible within three seconds of commit on connected clients, without manual refresh.
AC-010	100% of successful data-changing operations in the defined audit test suite produce the required audit metadata.
AC-011	Tested failed logins, OTP failures, authorization denials, and sensitive medical-record accesses produce appropriate security audit events without exposing secrets or note bodies.
AC-012	The critical patient-to-payment workflow passes its defined backend/frontend integration tests.
AC-013	Azure staging and AWS production deployments are independently demonstrated and verified with the required CI/CD evidence.
AC-014	An encrypted database backup is successfully restored in a controlled test environment.
AC-015	A Clinic Admin cannot impersonate a Doctor, change recovery factors to take over the account, or self-grant clinical permissions through any tested administrative API path.
AC-016	A Platform Admin cannot authenticate as a clinic user or access clinical notes via normal application endpoints; platform login requires 2FA.
All metrics apply to defined test cases and conditions, not an unsupported guarantee of zero defects in production. Preserve test reports, evidence, screenshots, and deployment results before marking criteria as passed.
8. Project Team and Responsibilities
Responsibility	Activities
Project lead / requirements	Scope, decisions, requirements, task tracking, acceptance criteria
Backend	API/BLL/DAL, business logic, authentication, authorization
Database	EF Core models, migrations, constraints, concurrency, performance
Frontend / UI/UX	Storyboard, Figma, responsive views, forms, dashboard integration
Testing / DevOps	Security/integration tests, Docker, CI/CD, deployments, monitoring
Documentation / presentation	Markdown, ERD, report, actual screenshots, interview preparation
One person may hold several project responsibilities. Specific personal assignments are not yet confirmed, and no work will be credited as completed without evidence.

All implementation must be traceable from requirement to GitHub Issue, feature branch, issue-linked commit, test, pull request, and merge.
9. Development Timeline and Priorities
Stage	Priority	Deliverable
Planning	Critical	Approved requirements, workflows, storyboard, Figma, architecture, ERD, test plan
Foundation	Critical	Repo setup, tenants/platform onboarding, authentication/2FA, RBAC, auditing
Core vertical slice	Critical	Patient → booking/walk-in → visit → invoice/payment with security built in
Live dashboard	High	SignalR updates with tenant-aware authorization and reconnect handling
Quality and deployment	Critical	Automated tests, Docker, CI/CD, Azure staging, AWS production
Final preparation	Critical	Evidence-based report, interview questions and scenario rehearsals
The approach is to finish one tested end-to-end workflow before broadening optional functionality. Multi-tenancy, 2FA, comprehensive auditing, real-time updates, and dual-cloud deployment are significant delivery risks, so optional features must not jeopardize the mandatory core.

Azure staging and AWS production remain required by the current project rules unless the user explicitly approves a change. Exact calendar dates and individual task ownership will be tracked in the implementation plan; they are not assumed here.
10. Backup, Privacy, and Data Protection
10.1 Privacy
- Enforce tenant isolation, least-privilege and clinical record-level access.
- Use HTTPS and protect credentials, tokens, recovery artifacts, and configuration secrets.
- Collect and retain only necessary data for the approved workflow.
- Keep clinical note content out of general logs, dashboards, and notification payloads.
- Define retention, authorized access, and disposal policies before any real-world use.
- Use fictional patient records only for the university demonstration.
- Applicable health privacy, consent, and legal requirements must be evaluated separately before production use with real patient information.
10.2 Backup and Recovery
- Take automated encrypted database backups and protect access to them.
- Store backups separately from the live database, with documented retention rules.
- Monitor backup failures and maintain a restoration procedure.
- Test restoration in a controlled environment; a successful backup job alone is insufficient proof of recoverability.
10.3 Reliability
Use health checks, centralized exception handling, structured logs, monitoring, graceful SignalR reconnection, and controlled recovery from failed or concurrent transactions.
11. Project Status and Change Control
This document is the final approved Project Overview and first-release scope, not evidence of a finished application.

Track every requirement separately as:
- Planned
- In Progress
- Implemented
- Tested
- Understood and Demonstrable
Detailed ERD, approval procedures, Figma design, task scheduling, security implementation mechanisms, and test plans will be developed in their dedicated documents. Their details must satisfy this overview and the permanent docs/00-PROJECT-RULES.md agreement.

No approved requirement or security boundary may be silently removed or weakened. Changes require the user's explicit approval.

Document status: Final Approved — Implementation Not Yet Verified.