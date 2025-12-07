# 🏗️ CXUP CRM - ENHANCED DATABASE ARCHITECTURE
## PHASE 2: SALES PIPELINE (ENTERPRISE-LEVEL)

> **100x Enhanced | Deal Management | Pipeline Optimization | Revenue Tracking**

---

## 📋 PHASE 2 OVERVIEW

### Core Deliverables
✅ **Deal Management** - Complete opportunity tracking  
✅ **Pipeline Management** - Customizable sales stages  
✅ **Deal Products** - Line items with pricing  
✅ **Quote Management** - Professional proposals  
✅ **Deal Team** - Collaborative selling  
✅ **Stage History** - Pipeline analytics  
✅ **Forecasting** - Revenue predictions  
✅ **Win/Loss Analysis** - Performance insights

---

## 🎯 ENTITY 1: DEAL (Enhanced)

### Purpose
Sales opportunities with full lifecycle tracking and revenue management.

### Schema

```prisma
model Deal {
  id                Int      @id @default(autoincrement())
  pubkey            String   @unique @default(uuid())
  companyId         Int
  company           Company  @relation(fields: [companyId], references: [id])

  // Basic Info
  name              String
  description       String?  @db.Text
  dealNumber        String?  @unique
  
  // Financial
  value             Decimal  @db.Decimal(15, 2)
  currency          String   @default("USD")
  mrr               Decimal? @db.Decimal(15, 2)
  arr               Decimal? @db.Decimal(15, 2)
  tcv               Decimal? @db.Decimal(15, 2)  // Total Contract Value
  
  // Pipeline
  stage             DealStageEnum @default(LEAD)
  pipelineId        Int
  pipeline          Pipeline @relation(fields: [pipelineId], references: [id])
  probability       Int @default(10)
  priority          DealPriorityEnum @default(MEDIUM)
  
  // Dates
  expectedCloseDate DateTime?
  actualCloseDate   DateTime?
  firstContactDate  DateTime?
  lastActivityDate  DateTime?
  stageChangedAt    DateTime?
  
  // Relationships
  accountId         Int?
  account           Account? @relation(fields: [accountId], references: [id])
  contactId         Int
  contact           Contact @relation(fields: [contactId], references: [id])
  ownerId           Int
  owner             User @relation("DealOwner", fields: [ownerId], references: [id])
  
  // Team
  teamMembers       DealTeamMember[]
  
  // Loss/Win Analysis
  lostReason        String?
  lostReasonCategory LostReasonEnum?
  competitorName    String?
  winReason         String?
  
  // Source
  source            LeadSourceEnum?
  sourceDetails     String?
  
  // Contract
  contractValue     Decimal? @db.Decimal(15, 2)
  contractTerm      Int?
  contractStartDate DateTime?
  contractEndDate   DateTime?
  
  // Forecasting
  forecastCategory  ForecastCategoryEnum @default(PIPELINE)
  commitStatus      CommitStatusEnum @default(UNCOMMITTED)
  
  // Relations
  products          DealProduct[]
  activities        Activity[]
  quotes            Quote[]
  notes             Note[]
  tags              DealTag[]
  stageHistory      DealStageHistory[]
  customFieldValues DealCustomFieldValue[]
  
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  deletedAt         DateTime? @db.Timestamp()

  @@index([companyId, stage, ownerId])
  @@index([pipelineId, stage])
  @@index([ownerId, stage, expectedCloseDate])
  @@index([accountId])
  @@index([contactId])
  @@index([forecastCategory])
  @@map("CXUP_DEALS")
}

enum DealStageEnum {
  LEAD
  QUALIFIED
  MEETING_SCHEDULED
  NEEDS_ANALYSIS
  PROPOSAL
  NEGOTIATION
  CLOSED_WON
  CLOSED_LOST
}

enum DealPriorityEnum {
  LOW
  MEDIUM
  HIGH
  URGENT
}

enum LostReasonEnum {
  PRICE
  COMPETITOR
  NO_BUDGET
  NO_DECISION
  TIMING
  PRODUCT_FIT
  OTHER
}

enum ForecastCategoryEnum {
  PIPELINE
  BEST_CASE
  COMMIT
  CLOSED
  OMITTED
}

enum CommitStatusEnum {
  UNCOMMITTED
  COMMITTED
  CLOSED
}
```

---

## 🎯 ENTITY 2: PIPELINE (New)

### Purpose
Customizable sales pipelines with stages and probabilities.

### Schema

```prisma
model Pipeline {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  isDefault       Boolean  @default(false)
  isActive        Boolean  @default(true)
  
  stages          PipelineStage[]
  deals           Deal[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive])
  @@map("CXUP_PIPELINES")
}

model PipelineStage {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  pipelineId      Int
  pipeline        Pipeline @relation(fields: [pipelineId], references: [id], onDelete: Cascade)
  
  name            String
  probability     Int @default(0)
  order           Int
  color           String?
  
  type            StageTypeEnum @default(OPEN)
  
  autoRotDays     Int?
  requiredFields  String[]
  
  isActive        Boolean @default(true)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([pipelineId, order])
  @@index([pipelineId, isActive])
  @@map("CXUP_PIPELINE_STAGES")
}

enum StageTypeEnum {
  OPEN
  WON
  LOST
}
```

---

## 🎯 ENTITY 3: DEAL STAGE HISTORY (New)

### Schema

```prisma
model DealStageHistory {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  dealId          Int
  deal            Deal @relation(fields: [dealId], references: [id], onDelete: Cascade)
  
  fromStage       DealStageEnum?
  toStage         DealStageEnum
  
  fromProbability Int?
  toProbability   Int
  
  daysInStage     Int?
  
  userId          Int
  user            User @relation(fields: [userId], references: [id])
  
  notes           String?  @db.Text
  
  createdAt       DateTime @default(now())

  @@index([dealId, createdAt])
  @@map("CXUP_DEAL_STAGE_HISTORY")
}
```

---

## 🎯 ENTITY 4: DEAL TEAM MEMBER (New)

### Schema

```prisma
model DealTeamMember {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  dealId          Int
  deal            Deal @relation(fields: [dealId], references: [id], onDelete: Cascade)
  userId          Int
  user            User @relation(fields: [userId], references: [id])
  
  role            DealTeamRoleEnum @default(COLLABORATOR)
  accessLevel     DealAccessLevelEnum @default(READ)
  splitPercent    Decimal? @db.Decimal(5, 2)
  
  createdAt       DateTime @default(now())
  
  @@unique([dealId, userId])
  @@index([userId])
  @@map("CXUP_DEAL_TEAM_MEMBERS")
}

enum DealTeamRoleEnum {
  OWNER
  COLLABORATOR
  SALES_ENGINEER
  ACCOUNT_EXECUTIVE
  CLOSER
}

enum DealAccessLevelEnum {
  READ
  WRITE
  ADMIN
}
```

---

## 🎯 ENTITY 5: DEAL PRODUCT (Enhanced)

### Schema

```prisma
model DealProduct {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  dealId          Int
  deal            Deal @relation(fields: [dealId], references: [id], onDelete: Cascade)

  productId       Int?
  product         Product? @relation(fields: [productId], references: [id])
  serviceId       Int?
  service         Service? @relation(fields: [serviceId], references: [id])
  
  name            String
  description     String?  @db.Text
  sku             String?
  
  quantity        Int @default(1)
  unitPrice       Decimal @db.Decimal(12, 2)
  listPrice       Decimal? @db.Decimal(12, 2)
  discount        Decimal @default(0) @db.Decimal(12, 2)
  discountPercent Decimal? @db.Decimal(5, 2)
  tax             Decimal @default(0) @db.Decimal(12, 2)
  taxPercent      Decimal? @db.Decimal(5, 2)
  subtotal        Decimal @db.Decimal(12, 2)
  total           Decimal @db.Decimal(12, 2)
  
  isRecurring     Boolean @default(false)
  billingFrequency BillingFrequencyEnum?
  contractTerm    Int?
  
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([dealId])
  @@index([productId])
  @@index([serviceId])
  @@map("CXUP_DEAL_PRODUCTS")
}

enum BillingFrequencyEnum {
  MONTHLY
  QUARTERLY
  SEMI_ANNUALLY
  ANNUALLY
  ONE_TIME
}
```

---

## 🎯 ENTITY 6: QUOTE (New)

### Schema

```prisma
model Quote {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  quoteNumber     String   @unique
  title           String
  description     String?  @db.Text
  version         Int @default(1)
  
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  contactId       Int
  contact         Contact @relation(fields: [contactId], references: [id])
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  ownerId         Int
  owner           User @relation("QuoteOwner", fields: [ownerId], references: [id])
  
  status          QuoteStatusEnum @default(DRAFT)
  validUntil      DateTime
  sentAt          DateTime?
  viewedAt        DateTime?
  acceptedAt      DateTime?
  rejectedAt      DateTime?
  expiresAt       DateTime?
  
  subtotal        Decimal @db.Decimal(15, 2)
  tax             Decimal @default(0) @db.Decimal(15, 2)
  discount        Decimal @default(0) @db.Decimal(15, 2)
  shipping        Decimal @default(0) @db.Decimal(15, 2)
  total           Decimal @db.Decimal(15, 2)
  currency        String @default("USD")
  
  paymentTerms    String?  @db.Text
  deliveryTerms   String?  @db.Text
  notes           String?  @db.Text
  termsConditions String?  @db.Text
  
  signedBy        String?
  signedAt        DateTime?
  signatureUrl    String?
  ipAddress       String?
  
  items           QuoteItem[]
  
  viewCount       Int @default(0)
  lastViewedAt    DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@index([companyId, quoteNumber])
  @@index([dealId, status])
  @@index([ownerId, status])
  @@index([contactId])
  @@map("CXUP_QUOTES")
}

model QuoteItem {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  quoteId         Int
  quote           Quote @relation(fields: [quoteId], references: [id], onDelete: Cascade)

  productId       Int?
  product         Product? @relation(fields: [productId], references: [id])
  serviceId       Int?
  service         Service? @relation(fields: [serviceId], references: [id])
  
  name            String
  description     String?  @db.Text
  sku             String?
  
  quantity        Int @default(1)
  unitPrice       Decimal @db.Decimal(12, 2)
  listPrice       Decimal? @db.Decimal(12, 2)
  discount        Decimal @default(0) @db.Decimal(12, 2)
  discountPercent Decimal? @db.Decimal(5, 2)
  tax             Decimal @default(0) @db.Decimal(12, 2)
  taxPercent      Decimal? @db.Decimal(5, 2)
  subtotal        Decimal @db.Decimal(12, 2)
  total           Decimal @db.Decimal(12, 2)
  
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([quoteId])
  @@map("CXUP_QUOTE_ITEMS")
}

enum QuoteStatusEnum {
  DRAFT
  SENT
  VIEWED
  ACCEPTED
  REJECTED
  EXPIRED
  CANCELLED
}
```

---

## 📊 PHASE 2 METRICS

```
┌──────────────────────┬─────────────────────────┐
│ Pipeline Value       │ SUM(value) WHERE open   │
│ Win Rate             │ Won / (Won + Lost)      │
│ Avg Deal Size        │ AVG(value)              │
│ Sales Cycle          │ AVG(close - create)     │
│ Conversion Rate      │ By Stage                │
│ Forecast Accuracy    │ Predicted vs Actual     │
│ Quote Acceptance     │ Accepted / Sent         │
│ Revenue by Rep       │ SUM(value) GROUP BY     │
└──────────────────────┴─────────────────────────┘
```

**Document Version**: 2.0 | **Phase**: 2 of 3 | **Status**: Enhanced ✅
