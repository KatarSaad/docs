# 🏗️ CXUP CRM - Complete Database Architecture

> **Enterprise-Grade B2B CRM Database Design**  
> Multi-tenant | Scalable | Audit-Ready | Production-Optimized

---

## 📑 Table of Contents

1. [Core Architecture](#core-architecture)
2. [Entity Relationship Diagram](#entity-relationship-diagram)
3. [Core Entities](#core-entities)
4. [Supporting Entities](#supporting-entities)
5. [Advanced Features](#advanced-features)
6. [Implementation Roadmap](#implementation-roadmap)

---

## 🎯 Core Architecture

### Design Principles

```
┌─────────────────────────────────────────────────────────┐
│                    MULTI-TENANCY                        │
│  Every entity scoped to Company (companyId)             │
└─────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   SECURITY   │   │  AUDIT TRAIL │   │ SOFT DELETE  │
│  Row-Level   │   │  All Changes │   │  deletedAt   │
└──────────────┘   └──────────────┘   └──────────────┘
```

### Key Features

✅ **Multi-Tenant Isolation** - Complete data separation per company  
✅ **Soft Deletes** - Never lose data, always recoverable  
✅ **Audit Logging** - Track every change with user attribution  
✅ **UUID Public Keys** - Secure external references  
✅ **Polymorphic Relations** - Flexible entity linking  
✅ **Optimized Indexes** - Fast queries at scale

---

## 🗺️ Entity Relationship Diagram

### High-Level Overview

```
                    ┌──────────────┐
                    │   COMPANY    │ (Tenant Root)
                    │  Multi-Tenant│
                    └──────┬───────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   ACCOUNT    │   │   CONTACT    │   │     LEAD     │
│  (Company)   │   │   (Person)   │   │  (Prospect)  │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │                  │
       └──────────┬───────┴──────────────────┘
                  │
                  ▼
          ┌──────────────┐
          │     DEAL     │
          │ (Opportunity)│
          └──────┬───────┘
                 │
    ┌────────────┼────────────┬────────────┐
    ▼            ▼            ▼            ▼
┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│Activity│  │ Quote  │  │  Note  │  │  Task  │
└────────┘  └────────┘  └────────┘  └────────┘
```

### Detailed Relationship Map

```
ACCOUNT (1) ──────< (N) CONTACT
   │                      │
   │                      │
   └──────< (N) DEAL (N) >┘
              │
              ├──< (N) DEAL_PRODUCT
              ├──< (N) ACTIVITY
              ├──< (N) QUOTE
              ├──< (N) NOTE
              └──< (N) TAG

LEAD ──< (N) ACTIVITY
     ──< (N) TASK
     ──< (N) MESSAGE
```

---

## 📦 Core Entities

### 1. Contact (Primary Customer Entity)

**Purpose**: Individual people you do business with

```prisma
model Contact {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  // Identity
  firstName       String
  lastName        String
  email           String?
  phone           String?
  mobile          String?
  title           String?
  department      String?

  // Relationships
  accountId       Int?
  account         Account?
  ownerId         Int
  owner           User

  // Status & Lifecycle
  status          ContactStatusEnum @default(ACTIVE)
  lifecycleStage  LifecycleStageEnum @default(SUBSCRIBER)
  leadScore       Int @default(0)

  // Communication Preferences
  emailOptIn      Boolean @default(true)
  smsOptIn        Boolean @default(false)
  whatsappOptIn   Boolean @default(false)

  // Relations
  deals           Deal[]
  activities      Activity[]
  notes           Note[]
  tags            ContactTag[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime?

  @@unique([companyId, email])
  @@index([companyId, status, lifecycleStage])
}
```

**Lifecycle Stages**:

```
SUBSCRIBER → LEAD → MQL → SQL → OPPORTUNITY → CUSTOMER → EVANGELIST
```

**Status Values**:

- `ACTIVE` - Engaged contact
- `INACTIVE` - No recent engagement
- `UNQUALIFIED` - Not a fit
- `CUSTOMER` - Paying customer
- `PARTNER` - Business partner

---

### 2. Account (Company/Organization)

**Purpose**: Companies/organizations you do business with

```prisma
model Account {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  // Basic Info
  name            String
  website         String?
  industry        String?
  employees       Int?
  annualRevenue   Decimal?

  // Ownership
  ownerId         Int
  owner           User

  // Classification
  type            AccountTypeEnum @default(PROSPECT)
  status          AccountStatusEnum @default(ACTIVE)
  tier            AccountTierEnum @default(STANDARD)

  // Hierarchy
  parentId        Int?
  parent          Account?
  children        Account[]

  // Relations
  contacts        Contact[]
  deals           Deal[]
  activities      Activity[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime?

  @@index([companyId, name])
}
```

**Account Types**:

```
┌─────────────┬──────────────────────────────────┐
│ PROSPECT    │ Potential customer               │
│ CUSTOMER    │ Paying customer                  │
│ PARTNER     │ Business partner                 │
│ COMPETITOR  │ Market competitor                │
│ VENDOR      │ Service provider                 │
└─────────────┴──────────────────────────────────┘
```

**Account Tiers**:

```
BRONZE → SILVER → GOLD → PLATINUM → ENTERPRISE
```

---

### 3. Deal (Sales Opportunity)

**Purpose**: Track sales opportunities through pipeline

```prisma
model Deal {
  id                Int @id @default(autoincrement())
  pubkey            String @unique @default(uuid())
  companyId         Int

  // Basic Info
  name              String
  description       String?

  // Financial
  value             Decimal
  currency          String @default("USD")

  // Pipeline
  stage             DealStageEnum @default(LEAD)
  probability       Int @default(10) // 0-100%
  priority          DealPriorityEnum @default(MEDIUM)

  // Dates
  expectedCloseDate DateTime?
  actualCloseDate   DateTime?

  // Relationships
  accountId         Int?
  account           Account?
  contactId         Int
  contact           Contact
  ownerId           Int
  owner             User

  // Loss Analysis
  lostReason        String?
  competitorName    String?

  // Relations
  products          DealProduct[]
  activities        Activity[]
  quotes            Quote[]

  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  deletedAt         DateTime?

  @@index([companyId, stage, ownerId])
}
```

**Deal Pipeline**:

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│   LEAD   │──>│QUALIFIED │──>│ PROPOSAL │──>│NEGOTIATION│──>│CLOSED_WON│
│   10%    │   │   25%    │   │   50%    │   │   75%    │   │   100%   │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                                    │
                                                                    ▼
                                                            ┌──────────────┐
                                                            │ CLOSED_LOST  │
                                                            │      0%      │
                                                            └──────────────┘
```

**Priority Levels**:

- 🔴 `URGENT` - Immediate attention required
- 🟠 `HIGH` - High priority
- 🟡 `MEDIUM` - Normal priority
- 🟢 `LOW` - Low priority

---

### 4. Activity (Universal Timeline)

**Purpose**: Track all interactions and touchpoints

```prisma
model Activity {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  // Activity Details
  type            ActivityTypeEnum
  subject         String
  description     String?
  outcome         String?

  // User
  userId          Int
  user            User

  // Polymorphic Relations (link to any entity)
  dealId          Int?
  deal            Deal?
  contactId       Int?
  contact         Contact?
  accountId       Int?
  account         Account?
  leadId          Int?
  lead            Lead?

  // Scheduling
  scheduledAt     DateTime?
  dueDate         DateTime?
  completedAt     DateTime?
  duration        Int? // minutes

  // Status
  status          ActivityStatusEnum @default(PENDING)

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, type, status])
  @@index([userId, status])
}
```

**Activity Types**:

```
┌──────────────┬────────────────────────────────┐
│ CALL         │ Phone call                     │
│ EMAIL        │ Email communication            │
│ MEETING      │ In-person or virtual meeting   │
│ TASK         │ To-do item                     │
│ NOTE         │ General note                   │
│ WHATSAPP     │ WhatsApp message               │
│ SMS          │ Text message                   │
│ LINKEDIN     │ LinkedIn interaction           │
└──────────────┴────────────────────────────────┘
```

**Activity Timeline View**:

```
TODAY
├─ 09:00 AM - Call with John Doe (Completed)
├─ 11:30 AM - Meeting: Product Demo (In Progress)
└─ 03:00 PM - Follow-up Email (Pending)

YESTERDAY
├─ 02:00 PM - WhatsApp: Contract Discussion
└─ 04:30 PM - Note: Customer feedback received
```

---

### 5. Quote/Proposal

**Purpose**: Generate and track sales quotes

```prisma
model Quote {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  // Quote Details
  quoteNumber     String @unique
  title           String
  description     String?

  // Relationships
  dealId          Int?
  deal            Deal?
  contactId       Int
  contact         Contact
  accountId       Int?
  account         Account?
  ownerId         Int
  owner           User

  // Status & Dates
  status          QuoteStatusEnum @default(DRAFT)
  validUntil      DateTime
  sentAt          DateTime?
  viewedAt        DateTime?
  acceptedAt      DateTime?

  // Financial
  subtotal        Decimal
  tax             Decimal @default(0)
  discount        Decimal @default(0)
  total           Decimal
  currency        String @default("USD")

  // Terms
  paymentTerms    String?
  notes           String?

  // Line Items
  items           QuoteItem[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, quoteNumber])
}

model QuoteItem {
  id              Int @id @default(autoincrement())
  quoteId         Int
  quote           Quote

  productId       Int?
  product         Product?
  serviceId       Int?
  service         Service?

  description     String
  quantity        Int
  unitPrice       Decimal
  discount        Decimal @default(0)
  tax             Decimal @default(0)
  total           Decimal
}
```

**Quote Lifecycle**:

```
DRAFT → SENT → VIEWED → ACCEPTED
                  ↓
              REJECTED / EXPIRED
```

---

## 🔧 Supporting Entities

### 6. Note System

```prisma
model Note {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  content         String
  isPinned        Boolean @default(false)

  userId          Int
  user            User

  // Polymorphic
  dealId          Int?
  contactId       Int?
  accountId       Int?

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
}
```

### 7. Tag System

```prisma
model Tag {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  name            String
  color           String?
  category        String?

  contactTags     ContactTag[]
  accountTags     AccountTag[]
  dealTags        DealTag[]

  @@unique([companyId, name])
}
```

**Tag Categories**:

```
┌─────────────────┬──────────────────────────┐
│ INDUSTRY        │ Technology, Healthcare   │
│ PRIORITY        │ Hot, Warm, Cold          │
│ SOURCE          │ Referral, Inbound, Event │
│ CUSTOM          │ User-defined tags        │
└─────────────────┴──────────────────────────┘
```

### 8. Custom Fields

```prisma
model CustomField {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  entityType      CustomFieldEntityEnum
  fieldName       String
  fieldLabel      String
  fieldType       CustomFieldTypeEnum
  isRequired      Boolean @default(false)
  options         Json? // for dropdown/multi-select
  defaultValue    String?

  @@unique([companyId, entityType, fieldName])
}
```

**Field Types**:

- TEXT, NUMBER, DATE
- DROPDOWN, MULTI_SELECT
- CHECKBOX, TEXTAREA
- URL, EMAIL, PHONE

---

## 🚀 Advanced Features

### 9. Email Integration

```prisma
model EmailAccount {
  id              Int @id @default(autoincrement())
  pubkey          String @unique @default(uuid())
  companyId       Int

  email           String
  provider        EmailProviderEnum
  accessToken     String
  refreshToken    String?

  userId          Int
  user            User

  isActive        Boolean @default(true)
  lastSyncAt      DateTime?

  @@unique([companyId, email])
}
```

**Supported Providers**:

- Gmail
- Outlook
- Office365
- SMTP

### 10. Deal Products (Line Items)

```prisma
model DealProduct {
  id              Int @id @default(autoincrement())
  dealId          Int
  deal            Deal

  productId       Int?
  product         Product?
  serviceId       Int?
  service         Service?

  quantity        Int
  unitPrice       Decimal
  discount        Decimal @default(0)
  total           Decimal
}
```

---

## 📊 Complete Schema Visualization

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        COMPANY (Tenant)                      │
│                     Multi-Tenant Isolation                   │
└────────────────────────┬────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┬──────────────┐
         │               │               │              │
         ▼               ▼               ▼              ▼
    ┌────────┐      ┌────────┐     ┌────────┐    ┌────────┐
    │ USERS  │      │SETTINGS│     │PRODUCTS│    │SERVICES│
    └────────┘      └────────┘     └────────┘    └────────┘
         │
         ├─────────────────────────────────────────────┐
         │                                             │
         ▼                                             ▼
    ┌─────────────────┐                      ┌─────────────────┐
    │    ACCOUNTS     │                      │    CONTACTS     │
    │   (Companies)   │◄─────────────────────│    (People)     │
    └────────┬────────┘                      └────────┬────────┘
             │                                        │
             └────────────────┬───────────────────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │      DEALS      │
                     │  (Opportunities)│
                     └────────┬────────┘
                              │
              ┌───────────────┼───────────────┬──────────────┐
              │               │               │              │
              ▼               ▼               ▼              ▼
         ┌────────┐      ┌────────┐     ┌────────┐    ┌────────┐
         │ACTIVITY│      │ QUOTES │     │  NOTES │    │  TASKS │
         └────────┘      └────────┘     └────────┘    └────────┘
              │
              ├──────────────┬──────────────┬──────────────┐
              ▼              ▼              ▼              ▼
         ┌────────┐     ┌────────┐    ┌────────┐    ┌────────┐
         │  CALL  │     │  EMAIL │    │WHATSAPP│    │MEETING │
         └────────┘     └────────┘    └────────┘    └────────┘
```

---

## 🎯 Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)

```
✅ Contact Management
✅ Account Management
✅ Basic Activity Tracking
✅ User & Company Setup
```

### Phase 2: Sales Pipeline (Weeks 3-4)

```
✅ Deal Management
✅ Deal Stages & Pipeline
✅ Deal Products
✅ Basic Reporting
```

### Phase 3: Communication (Weeks 5-6)

```
✅ Activity Timeline
✅ Email Integration
✅ WhatsApp Integration
✅ Note System
```

### Phase 4: Advanced Features (Weeks 7-8)

```
✅ Quote Management
✅ Custom Fields
✅ Tag System
✅ Advanced Reporting
```

### Phase 5: Intelligence (Weeks 9-10)

```
✅ Lead Scoring
✅ Predictive Analytics
✅ Automation Rules
✅ AI Recommendations
```

---

## 📈 Key Metrics & KPIs

### Sales Metrics

```
┌──────────────────────┬─────────────────────────┐
│ Pipeline Value       │ Sum of all open deals   │
│ Win Rate             │ Won / (Won + Lost)      │
│ Average Deal Size    │ Total value / # deals   │
│ Sales Cycle Length   │ Avg days to close       │
│ Conversion Rate      │ Deals / Leads           │
└──────────────────────┴─────────────────────────┘
```

### Activity Metrics

```
┌──────────────────────┬─────────────────────────┐
│ Activities per Day   │ Total activities / days │
│ Response Time        │ Avg time to respond     │
│ Touch Points         │ Activities per deal     │
│ Engagement Score     │ Activity frequency      │
└──────────────────────┴─────────────────────────┘
```

---

## 🔐 Security & Performance

### Security Features

- ✅ Row-Level Security (RLS)
- ✅ Multi-tenant data isolation
- ✅ Encrypted sensitive fields
- ✅ Audit trail for all changes
- ✅ Role-based access control (RBAC)

### Performance Optimizations

- ✅ Strategic indexes on foreign keys
- ✅ Composite indexes for common queries
- ✅ Soft deletes for data recovery
- ✅ Pagination support
- ✅ Query result caching

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Status**: Production Ready ✅
