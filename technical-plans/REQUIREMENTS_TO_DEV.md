# REQUIREMENTS -> DEV (CXUP Backend)

> Purpose: translate product-level requirements into developer-focused implementation tasks, priorities, and checklist for onboarding and delivery.

## Summary
This document extracts functional and non-functional requirements from the project spec and converts them into actionable developer tasks, environment setup, migration notes, and high-priority implementation items.

## 1. Priority Items (Must-first)
- Tenancy & security: enforce companyId isolation across all queries and APIs; add DB constraints and indexes. Critical for data protection and multi-tenant safety.
- Authentication & Authorization: JWT auth, refresh tokens, RBAC + ABAC (policy engine). Implement guards and policy evaluation early to protect endpoints.
- Messaging backbone: WhatsApp integration, message persistence, message-file link (1:1), background processing and status updates.
- Audit & Compliance: AuditLog + AuditLogValues table inserts on write operations; soft-delete (deletedAt) semantics across tenant data.
- Action limits: implement ActionLimit/ActionAttempt/ActionBlock and context hashing before public-facing auth endpoints to mitigate abuse.

## 2. Developer Setup & Essentials
- Env vars (required):
  - NODE_ENV, PORT, DATABASE_URL, REDIS_HOST, REDIS_PORT, JWT_SECRET, JWT_EXPIRATION_TIME
  - EMAIL_HOST, EMAIL_PORT, EMAIL_USERNAME, EMAIL_PASSWORD
  - META_PHONE_NUMBER_ID, META_ACCESS_TOKEN
  - AWS_BUCKET_NAME, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY
- Local commands:
  - npx prisma generate
  - npx prisma migrate dev (or npx prisma migrate deploy in CI)
  - npm run build
  - npm run start:dev
- Services required locally: Postgres, Redis. Use docker-compose to spin local dev stack.

## 3. Functional Requirements → Developer Tasks
### FR-001: User Management
- Implement registration/login flows with bcrypt password hashing and email/phone verification endpoints.
- Storage: CXUP_USERS, AWG_PASSWORD_RESETS, AWG_ACTIVATION_TOKENS, AWG_OTP.
- Tasks: auth controller, auth service, refresh token handling, token rotation, tests for invalid credential flows.

### FR-002: Lead Management
- Endpoints for create/list/update/assign/convert leads; capture UTM and raw JSON payloads.
- Implement indexes: (companyId, status) and optimized queries for assignee lookups.
- Migration: plan mapping leads → contacts/accounts for Phase 3 adoption (maintain both for transitional period).

### FR-003: Campaign Management
- CRUD for campaigns, lead-form linking; background jobs to fetch campaign performance.
- Ensure Campaign.companyId index exists.

### FR-004: Communication
- Central messaging service that routes to WhatsApp / Email / SMS.
- Implement Message entity with file relation (1:1 for messages with fileId unique).
- Webhook handlers for WhatsApp status updates must validate signatures and update Message.status.
- Enqueue delivery tasks to Bull for async sending and retries.

### FR-005: Task & Appointment Management
- CRUD endpoints, assignment flows, reminders (scheduled jobs), escalations on overdue.
- Implement Task indexes: (companyId, status), Appointment index (companyId, startAt).

### FR-006: Product & Service Catalog
- Product and Service schemas use Decimal fields (prices) with correct precision; add transactional updates for inventory/pricing changes if applicable.

## 4. Non-Functional Requirements → Implementation Notes
### Performance
- Add selective indexes (see index list below), use pagination and limit fields returned in list endpoints.
- Use Redis caching for frequently-read tenant settings and company profiles.

### Security
- Use helmet, CORS config, input validation (class-validator) for DTOs.
- Use Prisma parameterized queries and avoid raw SQL unless necessary.
- Secrets: store JWT_SECRET as env var, rotate and restrict access.

### Scalability
- Design stateless app servers; use Redis for sessions/cache, Bull + Redis for background jobs.
- Prepare DB horizontal scaling strategy and read replicas.

### Compliance
- Soft deletes using deletedAt; implement background data retention/archival jobs.
- Ensure audit logs capture actor, table, recordId, change values.

## 5. DB Index & Query Recommendations (High-Value)
- CXUP_LEADS: index(companyId, status)
- CXUP_MESSAGES: index(companyId)
- CXUP_TASKS: index(companyId, status)
- CXUP_APPOINTMENTS: index(companyId, startAt)
- action_attempts: index(action, contextHash, createdAt)
- Files: index(companyId)

## 6. Migration & Backwards-Compatible Strategy
1. Add non-breaking fields to tables (nullable). 2. Deploy new code that uses new fields but tolerates null. 3. Run data migration scripts (use job queues). 4. Add constraints and NOT NULL after data backfill. 5. Remove legacy columns once consumers are migrated.

## 7. Testing & Quality Gates
- Unit tests for service logic (JWT, hashing, policy eval).
- Integration tests for Prisma queries (using a test DB instance).
- E2E tests for core flows (auth, lead create/assign, message send/receive, webhook handling).
- CI: lint → unit tests → integration → build → docker image → e2e on staging.

## 8. Observability & Alerts
- Instrument Prometheus metrics: request rate, error rate, queue depth, DB latency, cache hit rate.
- Log with structured fields (userId, companyId, requestId). Use Winston/rotate.
- Health endpoints: /health, /health/db, /health/redis.

## 9. Dev Checklist Before Release (Minimal)
- [ ] Ensure companyId multi-tenant checks in middleware or per-query.
- [ ] Policy engine tests for ABAC rules.
- [ ] Device and integration tests for WhatsApp webhooks.
- [ ] Audit log enabled for write-sensitive endpoints.
- [ ] ActionLimit rules applied to auth endpoints.

## 10. Recommended Implementation Order
1. Core Auth & Tenancy (User, Company, CompanyUser, JWT)  
2. Messaging core (Message model + File relation + Webhooks)  
3. Lead management (Leads, Campaigns, Forms)  
4. Task & Appointments + Notifications  
5. Catalog (Products/Services/Categories)  
6. Policies, Action Limits, System Settings, Audit

---

_Last updated: auto-generated from PROJECT_DOCUMENTATION_TEMPLATE.md on creation._
