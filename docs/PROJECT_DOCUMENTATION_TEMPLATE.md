# 📚 CXUP CRM - Complete Project Documentation

> **Version:** 1.0.0 | **Last Updated:** 2025-01-08 | **Status:** Production Ready

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Requirements & Scope](#2-requirements--scope)
3. [System Architecture](#3-system-architecture)
4. [Database Design](#4-database-design)
5. [API Documentation](#5-api-documentation)
6. [Module Reference](#6-module-reference)
7. [Security & Authentication](#7-security--authentication)
8. [Deployment Guide](#8-deployment-guide)
9. [Testing Strategy](#9-testing-strategy)
10. [Monitoring & Observability](#10-monitoring--observability)

---

## 1. Executive Summary

### 1.1 Project Overview
**CXUP** is a multi-tenant CRM platform for managing leads, campaigns, appointments, and customer communications across multiple channels (WhatsApp, Email, SMS).

### 1.2 Key Features
- ✅ Multi-tenant architecture with company isolation
- ✅ Lead management with campaign tracking
- ✅ Multi-channel messaging (WhatsApp, Email, SMS)
- ✅ Task & appointment scheduling
- ✅ Product & service catalog
- ✅ Role-based access control (RBAC)
- ✅ Audit logging & compliance
- ✅ Action limits & rate limiting
- ✅ Feature flags & system settings

### 1.3 Tech Stack
```
Backend:     NestJS 10 + TypeScript
Database:    PostgreSQL + Prisma ORM
Cache:       Redis
Queue:       Bull (Redis-based)
Auth:        JWT + Passport
Messaging:   WhatsApp Business API, Twilio
Monitoring:  Prometheus + Winston
```

### 1.4 System Metrics
| Metric | Value |
|--------|-------|
| Database Tables | 40+ |
| API Endpoints | 150+ |
| Modules | 25+ |
| Supported Tenants | Unlimited |
| Max Concurrent Users | 10,000+ |

---

## 2. Requirements & Scope

### 2.1 Functional Requirements

#### FR-001: User Management
- User registration with email/phone verification
- Multi-role support (SUPERADMIN, ADMIN, USER, SUPPORT)
- Company-specific roles (OWNER, MANAGER, SALES_REP, etc.)
- Profile management with avatar upload

#### FR-002: Lead Management
- Lead capture from multiple sources (Facebook, Snapchat, Web forms)
- Lead assignment to sales reps
- Status tracking (NEW → CONTACTED → QUALIFIED → CONVERTED)
- UTM parameter tracking
- Lead-to-customer conversion

#### FR-003: Campaign Management
- Multi-platform campaign tracking
- Lead form integration
- Campaign performance analytics
- ROI calculation

#### FR-004: Communication
- WhatsApp Business API integration
- Email notifications
- SMS messaging
- Message history & threading
- File attachments

#### FR-005: Task & Appointment Management
- Task creation with priority levels
- Task assignment & tracking
- Appointment scheduling
- Calendar integration
- Reminders & notifications

#### FR-006: Product & Service Catalog
- Product management with pricing
- Service offerings with duration
- Category hierarchy
- Tax calculation
- Multi-currency support

### 2.2 Non-Functional Requirements

#### NFR-001: Performance
- API response time < 200ms (p95)
- Database query time < 50ms (p95)
- Support 10,000 concurrent users
- 99.9% uptime SLA

#### NFR-002: Security
- JWT-based authentication
- Role-based access control (RBAC)
- Policy-based authorization (ABAC)
- Data encryption at rest
- SQL injection prevention
- XSS protection
- Rate limiting

#### NFR-003: Scalability
- Horizontal scaling support
- Database connection pooling
- Redis caching layer
- Queue-based async processing
- Multi-tenant data isolation

#### NFR-004: Compliance
- GDPR compliance (soft deletes)
- Audit logging for all actions
- Data retention policies
- User consent management

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  (Web App, Mobile App, Third-party Integrations)            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway                             │
│  (Rate Limiting, Authentication, Request Validation)        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                          │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐  │
│  │  Users   │  Leads   │ Messages │  Tasks   │ Products │  │
│  │  Module  │  Module  │  Module  │  Module  │  Module  │  │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Core Services (@creotn/core)                 │  │
│  │  Cache | Events | Crypto | Validation | Utils       │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Infrastructure Layer                       │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐  │
│  │PostgreSQL│  Redis   │   Bull   │  S3/AWS  │  Email   │  │
│  │   (DB)   │ (Cache)  │ (Queue)  │ (Storage)│ (SMTP)   │  │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Module Architecture

```
src/
├── core/                    # Core infrastructure
│   ├── database/
│   ├── cache/
│   └── core.module.ts
├── common/                  # Shared utilities
│   ├── decorators/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── users/                   # User management
├── companies/               # Company/tenant management
├── leads/                   # Lead management
├── messages/                # Multi-channel messaging
├── tasks/                   # Task management
├── appointments/            # Appointment scheduling
├── products/                # Product catalog
├── services/                # Service catalog
├── authentication/          # Auth & authorization
├── policies/                # ABAC policies
└── app.module.ts
```

### 3.3 Data Flow

```
Request → Middleware → Guard → Interceptor → Controller → Service → Repository → Database
   ↓                                                                                    ↑
Response ← Transform ← Interceptor ← Exception Filter ← Service ← Repository ← Query ─┘
```

---

## 4. Database Design

### 4.1 Entity Relationship Diagram

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Company   │────────▶│ CompanyUser │◀────────│    User     │
│             │  1:N    │             │  N:1    │             │
└──────┬──────┘         └─────────────┘         └──────┬──────┘
       │                                                 │
       │ 1:N                                        1:N │
       ▼                                                 ▼
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│    Lead     │────────▶│   Message   │         │    Task     │
│             │  1:N    │             │         │             │
└──────┬──────┘         └─────────────┘         └─────────────┘
       │
       │ 1:N
       ▼
┌─────────────┐         ┌─────────────┐
│ Appointment │         │  Campaign   │
│             │         │             │
└─────────────┘         └─────────────┘
```

### 4.2 Core Tables

#### 4.2.1 Users & Authentication
- `CXUP_USERS` - User accounts
- `CXUP_ADDRESSES` - User/company addresses
- `CXUP_IMAGES` - Avatar/logo images
- `AWG_PASSWORD_RESETS` - Password reset tokens
- `AWG_ACTIVATION_TOKENS` - Email verification
- `AWG_OTP` - 2FA codes

#### 4.2.2 Multi-Tenancy
- `CXUP_COMPANIES` - Tenant companies
- `CXUP_COMPANY_USERS` - User-company relationships
- `CXUP_COMPANY_SETTINGS` - Tenant-specific settings

#### 4.2.3 Lead Management
- `CXUP_LEADS` - Lead records
- `CXUP_CAMPAIGNS` - Marketing campaigns
- `CXUP_LEAD_FORMS` - Lead capture forms

#### 4.2.4 Communication
- `CXUP_MESSAGES` - Multi-channel messages
- `CXUP_CONTACT_MESSAGES` - Contact form submissions
- `WhatsappAccount` - WhatsApp Business accounts
- `AWG_MAIL` - Email logs
- `AWG_SMS` - SMS logs

#### 4.2.5 Task Management
- `CXUP_TASKS` - Task records
- `CXUP_APPOINTMENTS` - Appointments
- `CXUP_NOTIFICATIONS` - User notifications
- `CXUP_EVENTS` - System events

#### 4.2.6 Catalog
- `CXUP_PRODUCTS` - Product catalog
- `CXUP_SERVICES` - Service offerings
- `CXUP_CATEGORIES` - Product/service categories

#### 4.2.7 Files & Attachments
- `CXUP_FILES` - File uploads
- `CXUP_ATTACHMENTS` - File-entity relationships

#### 4.2.8 Audit & Compliance
- `CXUP_AUDIT_LOGS` - Audit trail
- `CXUP_AUDIT_LOG_VALUES` - Field-level changes

#### 4.2.9 Enterprise Features
- `action_limits` - Rate limiting rules
- `action_attempts` - Rate limit tracking
- `action_blocks` - Blocked actions
- `system_settings` - Global settings
- `setting_history` - Setting changes

#### 4.2.10 Authorization
- `Policy` - ABAC policies
- `PolicyStatement` - Policy rules
- `PolicyUser` - User-policy links

### 4.3 Key Relationships

```sql
-- Multi-tenancy
Company 1:N CompanyUser N:1 User

-- Lead management
Company 1:N Lead N:1 Campaign
Lead 1:N Task
Lead 1:N Appointment
Lead 1:N Message

-- Communication
Company 1:1 WhatsappAccount
Company 1:N Message

-- Catalog
Company 1:N Product N:1 Category
Company 1:N Service N:1 Category

-- Authorization
Company 1:N Policy
Policy N:M User (via PolicyUser)
```

### 4.4 Indexing Strategy

```sql
-- Performance indexes
CREATE INDEX idx_leads_company_status ON CXUP_LEADS(companyId, status);
CREATE INDEX idx_messages_company ON CXUP_MESSAGES(companyId);
CREATE INDEX idx_tasks_company_status ON CXUP_TASKS(companyId, status);
CREATE INDEX idx_appointments_company_start ON CXUP_APPOINTMENTS(companyId, startAt);
CREATE INDEX idx_action_attempts_hash ON action_attempts(action, contextHash, createdAt);
```

---

## 5. API Documentation

### 5.1 API Structure

```
Base URL: http://localhost:8080/v1

Authentication: Bearer <JWT_TOKEN>
Content-Type: application/json
```

### 5.2 Core Endpoints

#### Authentication
```
POST   /auth/register          - Register new user
POST   /auth/login             - Login
POST   /auth/refresh           - Refresh token
POST   /auth/logout            - Logout
POST   /auth/forgot-password   - Request password reset
POST   /auth/reset-password    - Reset password
POST   /auth/verify-email      - Verify email
```

#### Users
```
GET    /users                  - List users
GET    /users/:id              - Get user
POST   /users                  - Create user
PATCH  /users/:id              - Update user
DELETE /users/:id              - Delete user
GET    /users/me               - Get current user
```

#### Companies
```
GET    /companies              - List companies
GET    /companies/:id          - Get company
POST   /companies              - Create company
PATCH  /companies/:id          - Update company
DELETE /companies/:id          - Delete company
```

#### Leads
```
GET    /leads                  - List leads
GET    /leads/:id              - Get lead
POST   /leads                  - Create lead
PATCH  /leads/:id              - Update lead
DELETE /leads/:id              - Delete lead
POST   /leads/:id/assign       - Assign lead
POST   /leads/:id/convert      - Convert to customer
```

#### Messages
```
GET    /messages               - List messages
GET    /messages/:id           - Get message
POST   /messages/send          - Send message
POST   /messages/whatsapp      - Send WhatsApp
POST   /messages/email         - Send email
POST   /messages/sms           - Send SMS
```

### 5.3 Response Format

```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "timestamp": "2025-01-08T12:00:00Z"
}
```

### 5.4 Error Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [...]
  },
  "timestamp": "2025-01-08T12:00:00Z"
}
```

---

## 6. Module Reference

### 6.1 Core Modules (@creotn/core)

| Module | Purpose | Key Services |
|--------|---------|--------------|
| CoreModule | Infrastructure | CacheService, EventBusService, CryptoService |
| CoreUtilsModule | Utilities | CronService, CsvService, EmailService |
| ActionLimitsModule | Rate limiting | ActionLimitsService, ActionLimitGuard |
| FeatureFlagsModule | Feature toggles | FeatureFlagsService, FeatureFlagGuard |
| SystemSettingsModule | Configuration | SystemSettingsService |

### 6.2 Business Modules

| Module | Purpose | Dependencies |
|--------|---------|--------------|
| UsersModule | User management | PrismaModule, CoreModule |
| CompaniesModule | Tenant management | PrismaModule, CoreModule |
| LeadsModule | Lead management | PrismaModule, CoreModule, MessagesModule |
| MessagesModule | Multi-channel messaging | PrismaModule, CoreModule, WhatsappModule |
| TasksModule | Task management | PrismaModule, CoreModule |
| AppointmentsModule | Scheduling | PrismaModule, CoreModule |
| ProductsModule | Product catalog | PrismaModule, CoreModule |
| ServicesModule | Service catalog | PrismaModule, CoreModule |

---

## 7. Security & Authentication

### 7.1 Authentication Flow

```
1. User submits credentials → POST /auth/login
2. Server validates credentials
3. Server generates JWT access token (30 days) + refresh token (40 days)
4. Client stores tokens
5. Client includes token in Authorization header
6. Server validates token on each request
7. Token expires → Client uses refresh token
```

### 7.2 Authorization Layers

#### Layer 1: Role-Based (RBAC)
```typescript
@Roles('ADMIN', 'MANAGER')
@UseGuards(RolesGuard)
async deleteUser() { ... }
```

#### Layer 2: Policy-Based (ABAC)
```typescript
@CheckPolicies((ability) => ability.can('delete', 'User'))
@UseGuards(PoliciesGuard)
async deleteUser() { ... }
```

#### Layer 3: Action Limits
```typescript
@ActionLimit('login_attempt', { maxAttempts: 5, windowMs: 900000 })
async login() { ... }
```

### 7.3 Security Best Practices

✅ Password hashing with bcrypt (cost: 10)  
✅ JWT secret rotation  
✅ HTTPS only in production  
✅ CORS configuration  
✅ Rate limiting on all endpoints  
✅ SQL injection prevention (Prisma ORM)  
✅ XSS protection (input sanitization)  
✅ CSRF protection  
✅ Helmet.js security headers  

---

## 8. Deployment Guide

### 8.1 Environment Variables

```env
# App
NODE_ENV=production
PORT=8080
APP_NAME=CXUP

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/cxup-db

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# JWT
JWT_SECRET=<your-secret>
JWT_EXPIRATION_TIME=2592000s

# Email
EMAIL_HOST=smtp.sendgrid.net
EMAIL_PORT=465
EMAIL_USERNAME=apikey
EMAIL_PASSWORD=<your-key>

# WhatsApp
META_PHONE_NUMBER_ID=<your-id>
META_ACCESS_TOKEN=<your-token>

# AWS S3
AWS_BUCKET_NAME=<your-bucket>
AWS_ACCESS_KEY_ID=<your-key>
AWS_SECRET_ACCESS_KEY=<your-secret>
```

### 8.2 Docker Deployment

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
RUN npm run build
EXPOSE 8080
CMD ["node", "dist/main"]
```

### 8.3 Database Migration

```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate deploy

# Seed database
npx prisma db seed
```

---

## 9. Testing Strategy

### 9.1 Test Pyramid

```
        /\
       /  \  E2E Tests (10%)
      /────\
     /      \  Integration Tests (30%)
    /────────\
   /          \  Unit Tests (60%)
  /────────────\
```

### 9.2 Test Commands

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Coverage
npm run test:cov
```

---

## 10. Monitoring & Observability

### 10.1 Metrics

- Request rate (req/s)
- Response time (p50, p95, p99)
- Error rate (%)
- Database query time
- Cache hit rate

### 10.2 Logging

```typescript
Logger.log('User created', { userId: 123 });
Logger.error('Database error', error.stack);
Logger.warn('High memory usage');
```

### 10.3 Health Checks

```
GET /health        - Application health
GET /health/db     - Database health
GET /health/redis  - Redis health
GET /metrics       - Prometheus metrics
```

---

## 📊 Appendix

### A. Database Schema Phases

**Phase 1:** Core (Users, Companies, Auth)  
**Phase 2:** Lead Management (Leads, Campaigns, Forms)  
**Phase 3:** Communication (Messages, WhatsApp, Email, SMS)  
**Phase 4:** Task Management (Tasks, Appointments, Notifications)  
**Phase 5:** Catalog (Products, Services, Categories)  
**Phase 6:** Enterprise (Action Limits, Feature Flags, Policies, Audit)  

### B. API Versioning

Current: `v1`  
Strategy: URL-based versioning (`/v1/`, `/v2/`)  

### C. Support

- Documentation: `/docs`
- API Reference: `/api/docs` (Swagger)
- Issues: GitHub Issues
- Email: support@cxup.com

---

**Document Version:** 1.0.0  
**Last Updated:** 2025-01-08  
**Maintained By:** Development Team
