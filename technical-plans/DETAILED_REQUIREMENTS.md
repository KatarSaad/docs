# 📋 CXUP CRM - DETAILED REQUIREMENTS DOCUMENT
## COMPLETE FUNCTIONAL & TECHNICAL SPECIFICATIONS

> **Version**: 2.0 | **Status**: Production Ready | **Last Updated**: 2024

---

## 📑 TABLE OF CONTENTS

1. [Executive Summary](#executive-summary)
2. [System Overview](#system-overview)
3. [Functional Requirements](#functional-requirements)
4. [Technical Requirements](#technical-requirements)
5. [User Stories](#user-stories)
6. [API Specifications](#api-specifications)
7. [Data Models](#data-models)
8. [Security Requirements](#security-requirements)
9. [Performance Requirements](#performance-requirements)
10. [Integration Requirements](#integration-requirements)

---

## 🎯 EXECUTIVE SUMMARY

### Project Vision
Build an enterprise-grade B2B CRM platform that combines sales automation, customer engagement, and AI-powered insights to help businesses scale revenue operations efficiently.

### Business Objectives
- **Increase Sales Productivity** by 40% through automation
- **Improve Win Rates** by 25% with AI recommendations
- **Reduce Customer Churn** by 30% with predictive analytics
- **Accelerate Deal Velocity** by 35% with pipeline optimization

### Target Market
- **Primary**: B2B SaaS companies (10-500 employees)
- **Secondary**: Professional services, consulting firms
- **Tertiary**: E-commerce, retail businesses

### Success Metrics
```
┌──────────────────────────┬─────────────┬─────────────┐
│ Metric                   │ Target Y1   │ Target Y3   │
├──────────────────────────┼─────────────┼─────────────┤
│ Active Users             │ 10,000      │ 100,000     │
│ ARR                      │ $2.4M       │ $66M        │
│ Customer Retention       │ 85%         │ 95%         │
│ NPS Score                │ 50+         │ 70+         │
│ API Uptime               │ 99.9%       │ 99.95%      │
└──────────────────────────┴─────────────┴─────────────┘
```

---

## 🏗️ SYSTEM OVERVIEW

### Architecture Style
- **Pattern**: Microservices + Event-Driven
- **Backend**: NestJS (TypeScript)
- **Frontend**: React + TypeScript
- **Database**: PostgreSQL (primary), Redis (cache), Elasticsearch (search)
- **Deployment**: Kubernetes on AWS/GCP

### Core Modules
```
1. Contact Management      - Individual people tracking
2. Account Management      - B2B company management
3. Deal Pipeline           - Sales opportunity tracking
4. Activity Timeline       - Universal interaction log
5. Communication Hub       - Email, WhatsApp, SMS
6. Automation Engine       - Workflow & AI automation
7. Analytics & Reporting   - Business intelligence
8. Customization Platform  - Custom fields, objects, layouts
```

---

## 📋 FUNCTIONAL REQUIREMENTS

### FR-1: CONTACT MANAGEMENT

#### FR-1.1: Create Contact
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to create a new contact so that I can track my relationships.

**Acceptance Criteria**:
- ✅ Required fields: firstName, lastName
- ✅ Optional fields: email, phone, title, company
- ✅ Email validation (RFC 5322 compliant)
- ✅ Phone validation (E.164 format)
- ✅ Duplicate detection (by email within tenant)
- ✅ Auto-assign owner (current user)
- ✅ Auto-calculate lead score (initial: 0)
- ✅ Audit log entry created

**API Endpoint**:
```
POST /api/v1/contacts
Content-Type: application/json
Authorization: Bearer {token}

Request Body:
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "title": "VP of Sales",
  "accountId": "uuid-123",
  "source": "LINKEDIN"
}

Response: 201 Created
{
  "id": 123,
  "pubkey": "uuid-456",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "status": "ACTIVE",
  "lifecycleStage": "SUBSCRIBER",
  "leadScore": 0,
  "ownerId": 789,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**Business Rules**:
1. Email must be unique per company tenant
2. If email exists, return 409 Conflict
3. If account specified, must exist and belong to same tenant
4. Owner defaults to current user
5. Status defaults to ACTIVE
6. Lifecycle stage defaults to SUBSCRIBER

**Validation Rules**:
```typescript
{
  firstName: string (2-50 chars, letters only),
  lastName: string (2-50 chars, letters only),
  email: string (valid email format, max 100 chars),
  phone: string (E.164 format, optional),
  title: string (max 100 chars, optional),
  accountId: uuid (valid account, optional)
}
```

#### FR-1.2: List Contacts
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to view all my contacts so that I can manage my pipeline.

**Acceptance Criteria**:
- ✅ Pagination (default: 20 per page, max: 100)
- ✅ Search by name, email, phone
- ✅ Filter by status, lifecycle stage, owner
- ✅ Sort by any field (default: createdAt DESC)
- ✅ Include related data (account, owner)
- ✅ Response time < 200ms (p95)

**API Endpoint**:
```
GET /api/v1/contacts?skip=0&take=20&search=john&status=ACTIVE&sort=createdAt:desc

Response: 200 OK
{
  "data": [
    {
      "id": 123,
      "pubkey": "uuid-456",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "status": "ACTIVE",
      "leadScore": 75,
      "account": {
        "id": 789,
        "name": "Acme Corp"
      },
      "owner": {
        "id": 456,
        "firstName": "Jane",
        "lastName": "Smith"
      }
    }
  ],
  "meta": {
    "total": 150,
    "page": 1,
    "pageSize": 20,
    "totalPages": 8
  }
}
```

#### FR-1.3: Update Contact
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to update contact information so that I can keep records current.

**Acceptance Criteria**:
- ✅ Partial updates supported (PATCH)
- ✅ Optimistic locking (version check)
- ✅ Audit trail of changes
- ✅ Validation on all fields
- ✅ Event emitted for integrations

**API Endpoint**:
```
PATCH /api/v1/contacts/{pubkey}

Request Body:
{
  "title": "SVP of Sales",
  "phone": "+1987654321",
  "leadScore": 85
}

Response: 200 OK
{
  "id": 123,
  "pubkey": "uuid-456",
  "title": "SVP of Sales",
  "phone": "+1987654321",
  "leadScore": 85,
  "updatedAt": "2024-01-02T00:00:00Z"
}
```

#### FR-1.4: Delete Contact
**Priority**: P1 (High)  
**User Story**: As a sales rep, I want to delete contacts so that I can remove invalid records.

**Acceptance Criteria**:
- ✅ Soft delete (set deletedAt timestamp)
- ✅ Cascade to related records (notes, activities)
- ✅ Audit log entry
- ✅ Restore capability (within 30 days)
- ✅ Hard delete after 30 days (GDPR compliance)

**API Endpoint**:
```
DELETE /api/v1/contacts/{pubkey}

Response: 200 OK
{
  "message": "Contact deleted successfully",
  "deletedAt": "2024-01-03T00:00:00Z"
}
```

---

### FR-2: ACCOUNT MANAGEMENT

#### FR-2.1: Create Account
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to create a company account so that I can track B2B relationships.

**Acceptance Criteria**:
- ✅ Required fields: name
- ✅ Optional fields: website, industry, employees, revenue
- ✅ Duplicate detection (by name within tenant)
- ✅ Auto-extract domain from website
- ✅ Auto-assign territory based on location
- ✅ Health score initialized to 50

**API Endpoint**:
```
POST /api/v1/accounts

Request Body:
{
  "name": "Acme Corporation",
  "website": "https://acme.com",
  "industry": "Technology",
  "employees": 500,
  "annualRevenue": 50000000,
  "type": "PROSPECT",
  "billingCity": "San Francisco",
  "billingState": "CA",
  "billingCountry": "US"
}

Response: 201 Created
{
  "id": 789,
  "pubkey": "uuid-abc",
  "name": "Acme Corporation",
  "domain": "acme.com",
  "type": "PROSPECT",
  "status": "ACTIVE",
  "tier": "STANDARD",
  "healthScore": 50,
  "territoryId": 123,
  "ownerId": 456,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**Business Rules**:
1. Name must be unique per tenant
2. Website URL validation
3. Domain auto-extracted from website
4. Territory auto-assigned based on billing address
5. Health score starts at 50 (neutral)
6. Owner defaults to current user

#### FR-2.2: Account Hierarchy
**Priority**: P1 (High)  
**User Story**: As a sales rep, I want to link parent/child accounts so that I can track corporate structures.

**Acceptance Criteria**:
- ✅ Support parent-child relationships
- ✅ Max hierarchy depth: 5 levels
- ✅ Prevent circular references
- ✅ Cascade updates to children
- ✅ Aggregate metrics from children

**API Endpoint**:
```
PATCH /api/v1/accounts/{pubkey}

Request Body:
{
  "parentId": "uuid-parent"
}

Response: 200 OK
{
  "id": 789,
  "pubkey": "uuid-abc",
  "name": "Acme Subsidiary",
  "parentId": 456,
  "parent": {
    "id": 456,
    "name": "Acme Corporation"
  }
}
```

---

### FR-3: DEAL PIPELINE

#### FR-3.1: Create Deal
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to create a deal so that I can track sales opportunities.

**Acceptance Criteria**:
- ✅ Required fields: name, value, contactId
- ✅ Optional fields: accountId, expectedCloseDate
- ✅ Auto-generate deal number (DEAL-2024-001)
- ✅ Default stage: LEAD
- ✅ Default probability: 10%
- ✅ Auto-assign to default pipeline

**API Endpoint**:
```
POST /api/v1/deals

Request Body:
{
  "name": "Acme Enterprise License",
  "value": 50000,
  "currency": "USD",
  "contactId": "uuid-contact",
  "accountId": "uuid-account",
  "expectedCloseDate": "2024-12-31",
  "priority": "HIGH"
}

Response: 201 Created
{
  "id": 999,
  "pubkey": "uuid-deal",
  "dealNumber": "DEAL-2024-001",
  "name": "Acme Enterprise License",
  "value": 50000,
  "stage": "LEAD",
  "probability": 10,
  "pipelineId": 1,
  "ownerId": 456,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

#### FR-3.2: Move Deal Stage
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to move deals through stages so that I can track progress.

**Acceptance Criteria**:
- ✅ Validate stage transition rules
- ✅ Update probability automatically
- ✅ Record stage history
- ✅ Calculate days in previous stage
- ✅ Trigger automation workflows
- ✅ Send notifications to team

**API Endpoint**:
```
PATCH /api/v1/deals/{pubkey}/stage

Request Body:
{
  "stage": "PROPOSAL",
  "notes": "Sent proposal document"
}

Response: 200 OK
{
  "id": 999,
  "pubkey": "uuid-deal",
  "stage": "PROPOSAL",
  "probability": 50,
  "stageChangedAt": "2024-01-15T00:00:00Z",
  "daysInPreviousStage": 14
}
```

#### FR-3.3: Deal Forecasting
**Priority**: P1 (High)  
**User Story**: As a sales manager, I want to forecast revenue so that I can predict quarterly results.

**Acceptance Criteria**:
- ✅ Calculate weighted pipeline value
- ✅ Group by forecast category
- ✅ Filter by owner, territory, time period
- ✅ Show commit vs best case vs pipeline
- ✅ Compare to quota/target

**API Endpoint**:
```
GET /api/v1/deals/forecast?quarter=Q1&year=2024

Response: 200 OK
{
  "period": "Q1 2024",
  "pipeline": 5000000,
  "bestCase": 3500000,
  "commit": 2000000,
  "closed": 500000,
  "quota": 3000000,
  "attainment": 66.7,
  "deals": [
    {
      "name": "Acme Enterprise",
      "value": 50000,
      "probability": 75,
      "weightedValue": 37500,
      "forecastCategory": "COMMIT"
    }
  ]
}
```

---

### FR-4: ACTIVITY TRACKING

#### FR-4.1: Log Activity
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to log activities so that I can track customer interactions.

**Acceptance Criteria**:
- ✅ Support multiple activity types (call, email, meeting, task)
- ✅ Link to contact, account, deal, or lead
- ✅ Schedule future activities
- ✅ Set reminders
- ✅ Track completion status

**API Endpoint**:
```
POST /api/v1/activities

Request Body:
{
  "type": "CALL",
  "subject": "Discovery call with John",
  "description": "Discussed pain points and budget",
  "contactId": "uuid-contact",
  "dealId": "uuid-deal",
  "scheduledAt": "2024-01-10T14:00:00Z",
  "duration": 30,
  "status": "COMPLETED",
  "outcome": "Positive - moving to proposal stage",
  "callResult": "CONNECTED"
}

Response: 201 Created
{
  "id": 555,
  "pubkey": "uuid-activity",
  "type": "CALL",
  "subject": "Discovery call with John",
  "status": "COMPLETED",
  "completedAt": "2024-01-10T14:30:00Z",
  "userId": 456,
  "createdAt": "2024-01-10T14:00:00Z"
}
```

#### FR-4.2: Activity Timeline
**Priority**: P1 (High)  
**User Story**: As a sales rep, I want to see a timeline of all activities so that I can understand customer history.

**Acceptance Criteria**:
- ✅ Chronological order (newest first)
- ✅ Filter by type, status, date range
- ✅ Group by date (Today, Yesterday, This Week)
- ✅ Show related entity (contact, deal)
- ✅ Infinite scroll pagination

**API Endpoint**:
```
GET /api/v1/activities?contactId=uuid&type=CALL,EMAIL&startDate=2024-01-01

Response: 200 OK
{
  "data": [
    {
      "id": 555,
      "type": "CALL",
      "subject": "Discovery call",
      "status": "COMPLETED",
      "completedAt": "2024-01-10T14:30:00Z",
      "contact": {
        "id": 123,
        "name": "John Doe"
      },
      "user": {
        "id": 456,
        "name": "Jane Smith"
      }
    }
  ],
  "meta": {
    "total": 50,
    "hasMore": true
  }
}
```

---

### FR-5: COMMUNICATION HUB

#### FR-5.1: Email Integration
**Priority**: P0 (Critical)  
**User Story**: As a sales rep, I want to sync my email so that I can track all communications.

**Acceptance Criteria**:
- ✅ OAuth2 integration (Gmail, Outlook)
- ✅ Bi-directional sync
- ✅ Auto-link emails to contacts/deals
- ✅ Track opens and clicks
- ✅ Send emails from CRM

**API Endpoint**:
```
POST /api/v1/email-accounts

Request Body:
{
  "email": "sales@company.com",
  "provider": "GMAIL",
  "accessToken": "ya29.xxx",
  "refreshToken": "1//xxx"
}

Response: 201 Created
{
  "id": 111,
  "pubkey": "uuid-email-account",
  "email": "sales@company.com",
  "provider": "GMAIL",
  "isActive": true,
  "lastSyncAt": "2024-01-01T00:00:00Z"
}
```

#### FR-5.2: WhatsApp Integration
**Priority**: P1 (High)  
**User Story**: As a sales rep, I want to message customers via WhatsApp so that I can reach them on their preferred channel.

**Acceptance Criteria**:
- ✅ WhatsApp Business API integration
- ✅ Send/receive messages
- ✅ Template messages for compliance
- ✅ Media support (images, documents)
- ✅ Real-time delivery status

**API Endpoint**:
```
POST /api/v1/whatsapp/messages

Request Body:
{
  "to": "+1234567890",
  "type": "TEXT",
  "text": "Hi John, following up on our call...",
  "contactId": "uuid-contact"
}

Response: 201 Created
{
  "id": 777,
  "pubkey": "uuid-message",
  "status": "SENT",
  "messageRef": "wamid.xxx",
  "sentAt": "2024-01-01T00:00:00Z"
}
```

---

### FR-6: AUTOMATION ENGINE

#### FR-6.1: Workflow Automation
**Priority**: P1 (High)  
**User Story**: As a sales manager, I want to automate repetitive tasks so that my team can focus on selling.

**Acceptance Criteria**:
- ✅ Visual workflow builder
- ✅ Trigger types: record created/updated, field changed, time-based
- ✅ Conditions: if/then logic
- ✅ Actions: send email, create task, update field, webhook
- ✅ Execution logs

**API Endpoint**:
```
POST /api/v1/workflows

Request Body:
{
  "name": "New Lead Assignment",
  "triggerType": "RECORD_CREATED",
  "triggerEntity": "LEAD",
  "conditions": [
    {
      "field": "source",
      "operator": "EQUALS",
      "value": "WEBSITE"
    }
  ],
  "actions": [
    {
      "type": "ASSIGN_OWNER",
      "config": {
        "assignmentRule": "ROUND_ROBIN"
      }
    },
    {
      "type": "SEND_EMAIL",
      "config": {
        "templateId": "welcome-email"
      }
    }
  ]
}

Response: 201 Created
{
  "id": 888,
  "pubkey": "uuid-workflow",
  "name": "New Lead Assignment",
  "isActive": true,
  "executionCount": 0,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

#### FR-6.2: Lead Scoring
**Priority**: P1 (High)  
**User Story**: As a sales manager, I want to automatically score leads so that my team focuses on high-value prospects.

**Acceptance Criteria**:
- ✅ Configurable scoring criteria
- ✅ Demographic scoring (title, company size)
- ✅ Behavioral scoring (email opens, website visits)
- ✅ Real-time score updates
- ✅ Score history tracking

**API Endpoint**:
```
POST /api/v1/lead-scoring-models

Request Body:
{
  "name": "Enterprise Lead Scoring",
  "criteria": [
    {
      "category": "DEMOGRAPHIC",
      "field": "title",
      "operator": "CONTAINS",
      "value": "VP|Director|C-Level",
      "weight": 20
    },
    {
      "category": "BEHAVIORAL",
      "field": "emailOpens",
      "operator": "GREATER_THAN",
      "value": "3",
      "weight": 15
    }
  ],
  "hotThreshold": 80,
  "warmThreshold": 50
}

Response: 201 Created
{
  "id": 999,
  "pubkey": "uuid-scoring-model",
  "name": "Enterprise Lead Scoring",
  "isActive": true,
  "accuracy": null,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

---

## 🔒 SECURITY REQUIREMENTS

### SEC-1: Authentication
- ✅ JWT-based authentication
- ✅ OAuth2 for third-party integrations
- ✅ Multi-factor authentication (MFA)
- ✅ Session management (15min access token, 7-day refresh)
- ✅ Password requirements: 12+ chars, uppercase, lowercase, number, special

### SEC-2: Authorization
- ✅ Role-Based Access Control (RBAC)
- ✅ Attribute-Based Access Control (ABAC)
- ✅ Row-Level Security (RLS) by tenant
- ✅ Field-level permissions
- ✅ API key scopes

### SEC-3: Data Protection
- ✅ Encryption at rest (AES-256)
- ✅ Encryption in transit (TLS 1.3)
- ✅ PII masking in logs
- ✅ GDPR compliance (right to be forgotten)
- ✅ SOC 2 Type II compliance

---

## ⚡ PERFORMANCE REQUIREMENTS

### PERF-1: Response Times
```
┌─────────────────────┬──────────┬──────────┐
│ Operation           │ p95      │ p99      │
├─────────────────────┼──────────┼──────────┤
│ API Response        │ < 200ms  │ < 500ms  │
│ Database Query      │ < 50ms   │ < 100ms  │
│ Search Query        │ < 100ms  │ < 200ms  │
│ File Upload (10MB)  │ < 5s     │ < 10s    │
└─────────────────────┴──────────┴──────────┘
```

### PERF-2: Scalability
- ✅ Support 100,000+ concurrent users
- ✅ Handle 50,000+ requests/second
- ✅ Database: 10M+ records per table
- ✅ Horizontal scaling (auto-scale)
- ✅ Cache hit rate > 90%

### PERF-3: Availability
- ✅ Uptime: 99.95% SLA
- ✅ RTO (Recovery Time Objective): < 1 hour
- ✅ RPO (Recovery Point Objective): < 5 minutes
- ✅ Multi-AZ deployment
- ✅ Automated failover

---

## 🔌 INTEGRATION REQUIREMENTS

### INT-1: Email Providers
- ✅ Gmail (OAuth2)
- ✅ Outlook/Office365 (OAuth2)
- ✅ SMTP/IMAP (generic)

### INT-2: Communication Platforms
- ✅ WhatsApp Business API
- ✅ Twilio (SMS)
- ✅ Slack (notifications)
- ✅ Microsoft Teams (notifications)

### INT-3: Payment Gateways
- ✅ Stripe
- ✅ PayPal
- ✅ Square

### INT-4: Analytics
- ✅ Google Analytics
- ✅ Segment
- ✅ Mixpanel

---

**Document Version**: 2.0  
**Last Updated**: 2024  
**Status**: Complete ✅
