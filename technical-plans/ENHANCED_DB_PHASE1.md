# 🏗️ CXUP CRM - ENHANCED DATABASE ARCHITECTURE
## PHASE 1: FOUNDATION (ENTERPRISE-LEVEL)

> **100x Enhanced | Multi-tenant | Scalable | Production-Ready**

---

## 📋 PHASE 1 OVERVIEW

### Core Deliverables
✅ **Contact Management** - Full lifecycle tracking  
✅ **Account Management** - B2B company hierarchy  
✅ **Territory Management** - Geographic sales territories  
✅ **Activity Tracking** - Universal timeline system  
✅ **Note System** - Contextual annotations  
✅ **Tag System** - Flexible categorization  
✅ **Custom Fields** - Dynamic field extensions  
✅ **User & Company Setup** - Multi-tenant foundation

---

## 🎯 ENTITY 1: CONTACT (Enhanced)

### Purpose
Individual people you do business with. Core entity for B2B relationships.

### Schema

```prisma
model Contact {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  // Identity
  firstName       String
  lastName        String
  fullName        String?  // Computed: firstName + lastName
  email           String?
  phone           String?
  mobile          String?
  workPhone       String?
  
  // Professional
  title           String?  // Job Title: "VP of Sales"
  department      String?  // "Sales", "Marketing", "IT"
  role            String?  // "Decision Maker", "Influencer"
  
  // Social & Web
  linkedinUrl     String?
  twitterHandle   String?
  facebookUrl     String?
  website         String?
  
  // Preferences
  timezone        String?  @default("UTC")
  language        String?  @default("en")
  preferredChannel MessageChannelEnum @default(EMAIL)
  
  // Lifecycle & Scoring
  status          ContactStatusEnum @default(ACTIVE)
  lifecycleStage  LifecycleStageEnum @default(SUBSCRIBER)
  leadScore       Int @default(0)  // 0-100
  
  // Communication Preferences
  emailOptIn      Boolean @default(true)
  smsOptIn        Boolean @default(false)
  whatsappOptIn   Boolean @default(false)
  doNotCall       Boolean @default(false)
  doNotEmail      Boolean @default(false)
  
  // Relationships
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  ownerId         Int
  owner           User @relation("ContactOwner", fields: [ownerId], references: [id])
  
  // Source Tracking
  source          LeadSourceEnum @default(MANUAL)
  sourceDetails   String?
  referredBy      String?
  originalSource  String?
  
  // Engagement
  lastActivityAt  DateTime?
  lastContactedAt DateTime?
  lastEmailedAt   DateTime?
  lastCalledAt    DateTime?
  emailBounced    Boolean @default(false)
  
  // Relations
  deals           Deal[]
  activities      Activity[]
  notes           Note[]
  tags            ContactTag[]
  customFieldValues ContactCustomFieldValue[]
  emails          Email[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, email])
  @@index([companyId, status, lifecycleStage])
  @@index([companyId, leadScore])
  @@index([ownerId, status])
  @@index([accountId])
  @@index([lastActivityAt])
  @@map("CXUP_CONTACTS")
}
```

### Enums

```prisma
enum ContactStatusEnum {
  ACTIVE
  INACTIVE
  UNQUALIFIED
  CUSTOMER
  PARTNER
  ARCHIVED
}

enum LifecycleStageEnum {
  SUBSCRIBER
  LEAD
  MQL              // Marketing Qualified Lead
  SQL              // Sales Qualified Lead
  OPPORTUNITY
  CUSTOMER
  EVANGELIST
  OTHER
}

enum LeadSourceEnum {
  MANUAL
  WEBSITE
  REFERRAL
  LINKEDIN
  FACEBOOK
  GOOGLE
  EMAIL_CAMPAIGN
  WEBINAR
  TRADE_SHOW
  COLD_CALL
  PARTNER
  OTHER
}
```

### Business Rules

1. **Email Uniqueness**: One email per company tenant
2. **Lead Scoring**: Auto-calculated based on engagement
3. **Lifecycle Progression**: SUBSCRIBER → LEAD → MQL → SQL → OPPORTUNITY → CUSTOMER
4. **Owner Assignment**: Required for accountability
5. **Account Association**: Optional but recommended for B2B

### Key Metrics

```
┌─────────────────────┬──────────────────────────┐
│ Total Contacts      │ COUNT(*)                 │
│ Active Contacts     │ WHERE status = ACTIVE    │
│ Customers           │ WHERE status = CUSTOMER  │
│ Avg Lead Score      │ AVG(leadScore)           │
│ Conversion Rate     │ CUSTOMER / TOTAL         │
└─────────────────────┴──────────────────────────┘
```

---

## 🎯 ENTITY 2: ACCOUNT (New)

### Purpose
B2B companies/organizations. Parent entity for contacts and deals.

### Schema

```prisma
model Account {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  // Basic Info
  name            String
  legalName       String?
  website         String?
  domain          String?  // Extracted from website
  industry        String?
  subIndustry     String?
  description     String?  @db.Text
  
  // Size & Revenue
  employees       Int?
  employeeRange   EmployeeRangeEnum?
  annualRevenue   Decimal? @db.Decimal(15, 2)
  currency        String @default("USD")
  fiscalYearEnd   String?  // "12-31"
  
  // Classification
  type            AccountTypeEnum @default(PROSPECT)
  status          AccountStatusEnum @default(ACTIVE)
  tier            AccountTierEnum @default(STANDARD)
  rating          AccountRatingEnum?
  
  // Ownership & Territory
  ownerId         Int
  owner           User @relation("AccountOwner", fields: [ownerId], references: [id])
  territoryId     Int?
  territory       Territory? @relation(fields: [territoryId], references: [id])
  
  // Hierarchy
  parentId        Int?
  parent          Account? @relation("AccountHierarchy", fields: [parentId], references: [id])
  children        Account[] @relation("AccountHierarchy")
  
  // Address - Billing
  billingStreet   String?
  billingCity     String?
  billingState    String?
  billingCountry  String?
  billingZip      String?
  
  // Address - Shipping
  shippingStreet  String?
  shippingCity    String?
  shippingState   String?
  shippingCountry String?
  shippingZip     String?
  
  // Contact Info
  phone           String?
  fax             String?
  
  // Social & External
  linkedinUrl     String?
  facebookUrl     String?
  twitterHandle   String?
  externalId      String?
  
  // Health & Engagement
  healthScore     Int @default(50)  // 0-100
  lastActivityAt  DateTime?
  lastContactedAt DateTime?
  
  // Relations
  contacts        Contact[]
  deals           Deal[]
  activities      Activity[]
  notes           Note[]
  tags            AccountTag[]
  customFieldValues AccountCustomFieldValue[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, status, type])
  @@index([ownerId, status])
  @@index([territoryId])
  @@index([parentId])
  @@index([healthScore])
  @@map("CXUP_ACCOUNTS")
}
```

### Enums

```prisma
enum AccountTypeEnum {
  PROSPECT
  CUSTOMER
  PARTNER
  COMPETITOR
  VENDOR
  RESELLER
  INVESTOR
  OTHER
}

enum AccountStatusEnum {
  ACTIVE
  INACTIVE
  PENDING
  SUSPENDED
  CLOSED
}

enum AccountTierEnum {
  BRONZE
  SILVER
  GOLD
  PLATINUM
  ENTERPRISE
}

enum AccountRatingEnum {
  HOT
  WARM
  COLD
}

enum EmployeeRangeEnum {
  RANGE_1_10
  RANGE_11_50
  RANGE_51_200
  RANGE_201_500
  RANGE_501_1000
  RANGE_1001_5000
  RANGE_5001_10000
  RANGE_10000_PLUS
}
```

### Business Rules

1. **Name Uniqueness**: Per company tenant
2. **Hierarchy Depth**: Max 5 levels
3. **Health Score**: Auto-calculated from activities
4. **Territory Assignment**: Based on geographic rules
5. **Owner Required**: For accountability

---

## 🎯 ENTITY 3: TERRITORY (New)

### Purpose
Geographic sales territories for account and lead assignment.

### Schema

```prisma
model Territory {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  code            String?
  description     String?  @db.Text
  
  // Geographic Coverage
  countries       String[]
  states          String[]
  cities          String[]
  zipCodes        String[]
  regions         String[]
  
  // Assignment
  managerId       Int?
  manager         User? @relation("TerritoryManager", fields: [managerId], references: [id])
  members         TerritoryMember[]
  
  // Targets & Goals
  annualTarget    Decimal? @db.Decimal(15, 2)
  quarterlyTarget Decimal? @db.Decimal(15, 2)
  monthlyTarget   Decimal? @db.Decimal(15, 2)
  currency        String @default("USD")
  
  // Status
  isActive        Boolean @default(true)
  startDate       DateTime?
  endDate         DateTime?
  
  // Relations
  accounts        Account[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, code])
  @@index([companyId, isActive])
  @@index([managerId])
  @@map("CXUP_TERRITORIES")
}

model TerritoryMember {
  id            Int      @id @default(autoincrement())
  pubkey        String   @unique @default(uuid())
  territoryId   Int
  territory     Territory @relation(fields: [territoryId], references: [id], onDelete: Cascade)
  userId        Int
  user          User @relation(fields: [userId], references: [id])
  role          TerritoryRoleEnum @default(MEMBER)
  
  createdAt     DateTime @default(now())
  
  @@unique([territoryId, userId])
  @@map("CXUP_TERRITORY_MEMBERS")
}

enum TerritoryRoleEnum {
  MANAGER
  MEMBER
  VIEWER
}
```

---

## 🎯 ENTITY 4: ACTIVITY (Enhanced)

### Purpose
Universal timeline for all customer interactions.

### Schema

```prisma
model Activity {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  // Activity Details
  type            ActivityTypeEnum
  subject         String
  description     String?  @db.Text
  outcome         String?
  direction       ActivityDirectionEnum?
  
  // User
  userId          Int
  user            User @relation(fields: [userId], references: [id])
  
  // Polymorphic Relations
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  
  // Scheduling
  scheduledAt     DateTime?
  dueDate         DateTime?
  completedAt     DateTime?
  duration        Int?  // minutes
  
  // Status & Priority
  status          ActivityStatusEnum @default(PENDING)
  priority        TaskPriorityEnum @default(MEDIUM)
  
  // Reminders
  reminderAt      DateTime?
  reminderSent    Boolean @default(false)
  
  // Meeting Specific
  location        String?
  meetingUrl      String?
  attendees       String[]
  
  // Call Specific
  callDuration    Int?
  callRecordingUrl String?
  callNotes       String?  @db.Text
  callResult      CallResultEnum?
  
  // Email Specific
  emailSubject    String?
  emailThreadId   String?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@index([companyId, type, status])
  @@index([userId, status, dueDate])
  @@index([contactId, type])
  @@index([accountId, type])
  @@index([dealId, type])
  @@index([scheduledAt])
  @@map("CXUP_ACTIVITIES")
}

enum ActivityTypeEnum {
  CALL
  EMAIL
  MEETING
  TASK
  NOTE
  WHATSAPP
  SMS
  LINKEDIN
  DEMO
  PRESENTATION
}

enum ActivityDirectionEnum {
  INBOUND
  OUTBOUND
}

enum ActivityStatusEnum {
  PENDING
  IN_PROGRESS
  COMPLETED
  CANCELLED
  NO_SHOW
}

enum CallResultEnum {
  CONNECTED
  LEFT_VOICEMAIL
  NO_ANSWER
  BUSY
  WRONG_NUMBER
}
```

---

## 🎯 ENTITY 5: NOTE (Enhanced)

### Schema

```prisma
model Note {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  content         String   @db.Text
  isPinned        Boolean  @default(false)
  isPrivate       Boolean  @default(false)
  
  userId          Int
  user            User @relation(fields: [userId], references: [id])

  // Polymorphic
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  
  mentions        String[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@index([companyId, isPinned])
  @@index([userId])
  @@index([contactId])
  @@index([accountId])
  @@index([dealId])
  @@map("CXUP_NOTES")
}
```

---

## 🎯 ENTITY 6: TAG SYSTEM (New)

### Schema

```prisma
model Tag {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  name            String
  color           String?
  category        TagCategoryEnum?
  description     String?
  
  contactTags     ContactTag[]
  accountTags     AccountTag[]
  dealTags        DealTag[]
  leadTags        LeadTag[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, category])
  @@map("CXUP_TAGS")
}

model ContactTag {
  id          Int @id @default(autoincrement())
  contactId   Int
  contact     Contact @relation(fields: [contactId], references: [id], onDelete: Cascade)
  tagId       Int
  tag         Tag @relation(fields: [tagId], references: [id], onDelete: Cascade)
  createdAt   DateTime @default(now())
  
  @@unique([contactId, tagId])
  @@map("CXUP_CONTACT_TAGS")
}

model AccountTag {
  id          Int @id @default(autoincrement())
  accountId   Int
  account     Account @relation(fields: [accountId], references: [id], onDelete: Cascade)
  tagId       Int
  tag         Tag @relation(fields: [tagId], references: [id], onDelete: Cascade)
  createdAt   DateTime @default(now())
  
  @@unique([accountId, tagId])
  @@map("CXUP_ACCOUNT_TAGS")
}

enum TagCategoryEnum {
  INDUSTRY
  PRIORITY
  SOURCE
  STATUS
  CUSTOM
}
```

---

## 📊 PHASE 1 METRICS

```
┌──────────────────────┬─────────────────────────┐
│ Contacts Created     │ Daily/Weekly/Monthly    │
│ Accounts Created     │ Daily/Weekly/Monthly    │
│ Activities Logged    │ Per User/Per Day        │
│ Lead Score Avg       │ By Lifecycle Stage      │
│ Territory Coverage   │ Accounts per Territory  │
│ Data Quality Score   │ Complete Fields %       │
└──────────────────────┴─────────────────────────┘
```

**Document Version**: 2.0 | **Phase**: 1 of 3 | **Status**: Enhanced ✅
