# CXUP — Full Requirements & Implementation Blueprint

> Consolidated, developer-ready requirements document with feature insights, flows, data model diagrams derived from:
> - CXUP-BACKEND/prisma/schema.prisma
> - technical-plans/SCHEMA_MASTER_COMPLETE.prisma

Last updated: auto-generated

---

## 0. Purpose
This document translates product-level requirements into a detailed implementation blueprint for developers and architects. It includes:
- Feature catalog with detailed acceptance criteria
- Actor and user journeys
- System flows (Mermaid diagrams) produced from the current Prisma schemas
- Data model excerpt diagrams for Phase 1..N using the provided schema files
- High-priority technical requirements, migration steps, and roadmap

Source schemas: `CXUP-BACKEND/prisma/schema.prisma`, `technical-plans/SCHEMA_MASTER_COMPLETE.prisma` (master plan covering all phases).

---

## 1. Executive Summary
CXUP is a multi-tenant CRM platform providing:
- Lead capture & lifecycle management
- Multi-channel messaging (WhatsApp, Email, SMS)
- Task & appointment scheduling
- Product/service catalog, quotes and sales pipeline
- Policy-based authorization (ABAC) + RBAC
- Enterprise features: action limits, audit logging, system & tenant settings

This doc organizes features into implementation slices with clear developer tasks and diagrams directly mapped from the Prisma schemas.

---

## 2. Actors & Roles
Primary personas:
- SUPERADMIN: Full platform control (multi-tenant operations)
- COMPANY OWNER / MANAGER: Tenant admin – manage users, billing, settings
- SALES_REP / MARKETER / SUPPORT_AGENT: Day-to-day users acting on leads, messages and tasks
- CUSTOMER: External contact/lead who receives communications
- SYSTEM / INTEGRATION: Third-party channels and webhooks (WhatsApp, Email providers)

Role mapping and permissions are enforced via CompanyUser linking + Policy engine (Policy, PolicyStatement, PolicyUser).

---

## 3. Features (detailed)
Each feature below includes a short description, acceptance criteria and implementation notes.

### 3.1 Multi-tenancy & Tenancy Isolation
- Description: Each company (tenant) is isolated by `companyId` on tenant-scoped entities.
- Acceptance:
  - All tenant APIs enforce companyId scoping in middleware or query filters.
  - Indexes exist for tenant lookups (e.g., `CXUP_LEADS(companyId, status)`).
- Implementation notes:
  - Use request context to resolve current company and apply to Prisma queries.
  - Add integration tests verifying cross-tenant data is inaccessible.

### 3.2 Authentication & Authorization
- Description: JWT-based auth with refresh tokens; RBAC for roles + ABAC via policy engine.
- Acceptance:
  - Login returns access token and refresh token; refresh endpoint rotates tokens.
  - Protected endpoints return 401 for invalid or missing tokens.
  - Policy evaluation layer supports statements (actions array + conditions JSON).
- Implementation notes:
  - Implement Guards: JWTGuard, RolesGuard, PoliciesGuard.
  - Ensure ActionLimit decorators guard sensitive endpoints (e.g., login).

### 3.3 Lead Management & Lifecycle
- Description: Capture leads, assign to reps, track status (NEW → CONTACTED → QUALIFIED → CONVERTED).
- Acceptance:
  - Leads track source (campaign/form), UTM information, rawPayload JSON.
  - Endpoints: create/list/assign/convert with validation and audit log entries.
- Implementation notes:
  - Ensure index on `(companyId, status)` and efficient assignee queries.
  - Provide bulk import endpoints and deduping strategies.

### 3.4 Messaging (Communication Hub)
- Description: Centralized messaging model to send/receive WhatsApp, Email, SMS with attachments.
- Acceptance:
  - Messages persist with channel/type/status, support file attachments, webhook-driven status updates.
  - Background queue sends messages with retries; status updates reconcile on webhooks.
- Implementation notes:
  - Message.fileId is unique (1:1 relation), attachments stored as File entities.
  - Create a MessageService that routes to channel-specific providers.

### 3.5 Task & Appointment Management
- Description: Create tasks, assign owners/assignees, set priorities, schedule appointments.
- Acceptance:
  - Reminders scheduled via queue; overdue escalation flows triggered.
  - Task indexes for (companyId, status) for query performance.

### 3.6 Catalog (Products & Services)
- Description: Product/service management with price, tax, categories.
- Acceptance:
  - Monetary fields use Decimal with specified precision.
  - Category hierarchy with parent-child relationships.

### 3.7 Sales Pipeline, Deals & Quotes (Phased)
- Description: Pipeline, stages, deal record, stage history, team members, deal line items and quoting.
- Acceptance:
  - Deal stage history, team splits and quotes must be auditable and link to Account/Contact/Deal.
  - Pipeline stage probabilities are used for forecasting.

### 3.8 Enterprise Features: Policies, Action Limits, Audit
- Description: Policy engine for ABAC, action rate limits, audit logging and system settings.
- Acceptance:
  - ActionLimit/ActionAttempt/ActionBlock evaluate and block abusive behaviors.
  - AuditLog + AuditLogValues record modifications for sensitive tables.

---

## 4. User Journeys & Flows

### 4.1 Lead Capture → Conversion
1. Lead captured (Form, Campaign, API) → stored with rawPayload, UTM
2. Auto-assignment (rules or round-robin) to Sales Rep
3. Sales Rep contacts lead (Message: WhatsApp/Email/SMS) → message persisted
4. Activities (calls, tasks, appointments) created
5. Lead moves through statuses; once converted -> Customer created (Account + Contact) and Deal created

### 4.2 Message Send / Receive (WhatsApp)
1. Outgoing message via MessageService -> enqueue send job
2. Worker sends via WhatsApp API; message persisted with external id
3. WhatsApp webhooks deliver incoming messages/status updates
4. Webhook handler verifies signature, upserts message, triggers notifications

### 4.3 Auth & Session
1. Client logs in -> validate credentials -> generate access and refresh tokens
2. Tokens stored in Redis for refresh token validation / blacklisting
3. Requests validated by JWT guard -> roles & policies checked -> action limits enforced

---

## 5. Data Model Overview
This section includes compact ER diagrams derived from the two source Prisma files. Use these diagrams for initial API contracts and PR reviews.

### 5.1 ER Diagram — Core (derived from CXUP-BACKEND/prisma/schema.prisma)
```mermaid
erDiagram
    Company ||--o{ CompanyUser : has
    Company ||--o{ Lead : owns
    Company ||--o{ Campaign : runs
    Company ||--o{ Task : manages
    Company ||--o{ Message : sends
    Company ||--|| Address : "has address"
    Company ||--|| Image : "has logo"

    User ||--o{ CompanyUser : "member of"
    User ||--o{ Task : "owns/assigned"
    User ||--o{ Appointment : owns
    User ||--o{ Message : sends

    Lead ||--o{ Task : generates
    Lead ||--o{ Appointment : schedules
    Lead ||--o{ Message : receives

    File ||--o{ Attachment : "m:n"
    Message }o--|| File : "optional file (1:1)"
```

Source: `CXUP-BACKEND/prisma/schema.prisma` (Phase 1-3 models: Company, User, Lead, Task, Message, File, Product, Service, Category, WhatsappAccount, EmailAccount, ActionLimit, AuditLog, Policy)

### 5.2 ER Diagram — Master (derived from technical-plans/SCHEMA_MASTER_COMPLETE.prisma)
This diagram covers the extended master schema: Accounts, Contacts, Deals, Pipelines, Email sequences, templates, Call logs, WhatsApp templates, Action limits + attempts, System settings.

```mermaid
erDiagram
    Account ||--o{ Contact : has
    Account ||--o{ Deal : owns
    Deal ||--o{ DealProduct : contains
    Deal ||--o{ DealTeamMember : teams

    Pipeline ||--o{ PipelineStage : contains
    Deal }o--|| Pipeline : "in pipeline"

    EmailAccount ||--o{ Email : sends
    Email ||--o{ EmailAttachment : has
    EmailSequence ||--o{ EmailSequenceStep : consists
    EmailSequenceEnrollment }o--|| EmailSequence : "enrollment"

    ActionLimit ||--o{ ActionAttempt : tracks
    ActionLimit ||--o{ ActionBlock : blocks

    Policy ||--o{ PolicyStatement : contains
    Policy }o--o{ User : applies

    AuditLog ||--o{ AuditLogValues : details
```

Source: `technical-plans/SCHEMA_MASTER_COMPLETE.prisma` (phases covering Accounts, Contacts, Pipelines, Quotes, Email sequences, templates, expanded comms hub, enterprise features)

---

## 6. API & Integration Contracts (key endpoints)
A minimal set of endpoints to implement initially (v1):

- Auth: /auth/register, /auth/login, /auth/refresh, /auth/logout
- Users: /users, /users/:id, /users/me
- Companies: /companies, /companies/:id
- Leads: /leads, /leads/:id, /leads/:id/assign, /leads/:id/convert
- Messages: /messages, /messages/send, /messages/whatsapp, /messages/email, /messages/sms
- Files: /files (upload), /files/:id
- Tasks: /tasks, /tasks/:id
- Appointments: /appointments, /appointments/:id
- Campaigns/LeadForms: /campaigns, /lead-forms
- Policies & Settings: /policies, /company-settings, /system-settings

Integration notes:
- Webhooks: /webhooks/whatsapp, /webhooks/email-provider
- Background tasks: job queue endpoints or admin hooks for replay

---

## 7. Non-Functional & Operational Requirements

### 7.1 Performance & Scalability
- API p95 < 200ms; heavy reads cached in Redis.
- Use read replicas for scaling read-heavy queries.
- Use Bull queue backed by Redis for async tasks and retries.

### 7.2 Security & Compliance
- Protect secrets and rotate JWT secret periodically.
- GDPR: soft-deletes via deletedAt and data retention processes.
- Audit: every sensitive write records AuditLog and AuditLogValues.
- Policy checks applied on every sensitive action (delete, export, mass-change).

### 7.3 Observability
- Prometheus metrics exposure (/metrics)
- Structured logging (Winston), distributed tracing (optional)
- Health endpoints for DB/Redis/Queue

---

## 8. Data Migration & Evolution Strategy
1. Phase-in approach: add nullable columns, deploy code to use them, backfill data, then add NOT NULL constraints.
2. Create idempotent migration scripts and job-runner tasks (via queue) for heavy transforms.
3. Maintain temporary mapping tables when renaming entities (e.g., Lead→Contact mapping during conversion rollout).
4. Instrument migrations with audit logs and metrics.

---

## 9. Prioritized Roadmap & Implementation Plan
Phase A (Core - 0..4 weeks):
- Auth & tenancy, core models (Company/User/Address/Image)
- Lead CRUD + basic Campaign/LeadForm
- Messaging persistence skeleton and file uploads
- Basic UI/API scaffolding + CI pipeline

Phase B (Comms & Tasks - 4..8 weeks):
- WhatsApp integration & webhook processing
- Email adapter and SMS adapter skeleton
- Task & appointment scheduling + reminders jobs
- Notification system

Phase C (Catalog & Sales - 8..14 weeks):
- Products/Services/Categories
- Pipeline/Deal/Quotes models & flows
- Deal team members and quoting engine

Phase D (Enterprise & Hardening - 14..22 weeks):
- Policies engine & ABAC statements
- Action limits & blockers
- Audit & compliance features
- Observability, backups, DR plan

---

## 10. Testing Strategy
- Unit tests: service logic & policy evaluation
- Integration tests: Prisma queries against test DB
- E2E: key user flows (auth, lead capture, message send + webhook)
- Contract tests: external provider interface mocks (WhatsApp, SMTP, Twilio)

CI pipeline: lint → unit → integration → build → docker image → run smoke tests → push registry → deploy staging → e2e -> manual approval → prod

---

## 11. Operational Playbook (Quick actions)
- Restart queue workers: `pm2 restart workers` or `docker-compose restart workers`
- Rebuild Prisma client after schema changes: `npx prisma generate`
- Run migrations safely: `npx prisma migrate deploy` in CI
- Seed test data: `npx prisma db seed`

---

## 12. Appendix: Important Schema Links
- Phase schema (source): `CXUP-BACKEND/prisma/schema.prisma` — core runtime schema used by backend
- Master plan: `technical-plans/SCHEMA_MASTER_COMPLETE.prisma` — enterprise schema and future phases

---

If you want, I will:
- generate a set of per-model API contract stubs (OpenAPI) from the schema
- create separate Mermaid files per-phase for inclusion in docs
- create migration templates for common large-schema changes

Which next step do you want me to perform? (OpenAPI stubs / per-phase mermaid files / migration scripts / other)
