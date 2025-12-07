# 🏗️ CXUP CRM - ENHANCED DATABASE ARCHITECTURE
## PHASE 3: COMMUNICATION HUB (ENTERPRISE-LEVEL)

> **100x Enhanced | Omnichannel | Email Integration | Real-time Messaging**

---

## 📋 PHASE 3 OVERVIEW

### Core Deliverables
✅ **Email Integration** - Gmail, Outlook, Office365  
✅ **Email Tracking** - Opens, clicks, replies  
✅ **Email Templates** - Reusable content  
✅ **Email Sequences** - Automated campaigns  
✅ **WhatsApp Enhanced** - Business messaging  
✅ **SMS Integration** - Text messaging  
✅ **Call Logging** - Phone call tracking  
✅ **Meeting Scheduler** - Calendar integration

---

## 🎯 ENTITY 1: EMAIL ACCOUNT (New)

### Purpose
Connect external email accounts for sync and tracking.

### Schema

```prisma
model EmailAccount {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  email           String
  provider        EmailProviderEnum
  
  accessToken     String   @db.Text
  refreshToken    String?  @db.Text
  tokenExpiresAt  DateTime?
  
  smtpHost        String?
  smtpPort        Int?
  smtpUsername    String?
  smtpPassword    String?
  
  imapHost        String?
  imapPort        Int?
  
  userId          Int
  user            User @relation(fields: [userId], references: [id])

  isActive        Boolean @default(true)
  isPrimary       Boolean @default(false)
  lastSyncAt      DateTime?
  syncStatus      SyncStatusEnum @default(PENDING)
  syncError       String?  @db.Text
  
  syncEnabled     Boolean @default(true)
  syncFrequency   Int @default(15)
  
  emails          Email[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, email])
  @@index([userId, isActive])
  @@map("CXUP_EMAIL_ACCOUNTS")
}

enum EmailProviderEnum {
  GMAIL
  OUTLOOK
  OFFICE365
  SMTP
  IMAP
}

enum SyncStatusEnum {
  PENDING
  SYNCING
  SYNCED
  ERROR
  PAUSED
}
```

---

## 🎯 ENTITY 2: EMAIL (New)

### Purpose
Store and track all email communications.

### Schema

```prisma
model Email {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  emailAccountId  Int
  emailAccount    EmailAccount @relation(fields: [emailAccountId], references: [id])
  
  messageId       String   @unique
  threadId        String?
  inReplyTo       String?
  references      String[]
  
  subject         String
  body            String   @db.Text
  bodyHtml        String?  @db.Text
  snippet         String?
  
  from            String
  to              String[]
  cc              String[]
  bcc             String[]
  replyTo         String?
  
  direction       EmailDirectionEnum
  status          EmailStatusEnum @default(SENT)
  
  sentAt          DateTime
  receivedAt      DateTime?
  openedAt        DateTime?
  clickedAt       DateTime?
  
  isRead          Boolean @default(false)
  isStarred       Boolean @default(false)
  isImportant     Boolean @default(false)
  
  hasAttachments  Boolean @default(false)
  attachmentCount Int @default(0)
  attachments     EmailAttachment[]
  
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  
  activityId      Int?
  activity        Activity? @relation(fields: [activityId], references: [id])
  
  templateId      Int?
  template        EmailTemplate? @relation(fields: [templateId], references: [id])
  
  sequenceStepId  Int?
  sequenceStep    EmailSequenceStep? @relation(fields: [sequenceStepId], references: [id])
  
  openCount       Int @default(0)
  clickCount      Int @default(0)
  replyCount      Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@index([companyId, threadId])
  @@index([emailAccountId, sentAt])
  @@index([contactId])
  @@index([dealId])
  @@index([threadId])
  @@map("CXUP_EMAILS")
}

model EmailAttachment {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  emailId         Int
  email           Email @relation(fields: [emailId], references: [id], onDelete: Cascade)
  
  filename        String
  contentType     String
  size            Int
  contentId       String?
  
  fileId          Int?
  file            File? @relation(fields: [fileId], references: [id])
  
  createdAt       DateTime @default(now())

  @@index([emailId])
  @@map("CXUP_EMAIL_ATTACHMENTS")
}

enum EmailDirectionEnum {
  INBOUND
  OUTBOUND
}

enum EmailStatusEnum {
  DRAFT
  SCHEDULED
  SENDING
  SENT
  DELIVERED
  OPENED
  CLICKED
  REPLIED
  BOUNCED
  FAILED
}
```

---

## 🎯 ENTITY 3: EMAIL TEMPLATE (New)

### Purpose
Reusable email templates with variables.

### Schema

```prisma
model EmailTemplate {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  subject         String
  body            String   @db.Text
  bodyHtml        String?  @db.Text
  
  category        String?
  
  variables       String[]
  
  isActive        Boolean @default(true)
  isShared        Boolean @default(false)
  
  userId          Int
  user            User @relation(fields: [userId], references: [id])
  
  usageCount      Int @default(0)
  
  emails          Email[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive])
  @@index([userId])
  @@map("CXUP_EMAIL_TEMPLATES")
}
```

---

## 🎯 ENTITY 4: EMAIL SEQUENCE (New)

### Purpose
Automated email drip campaigns.

### Schema

```prisma
model EmailSequence {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  
  isActive        Boolean @default(true)
  
  steps           EmailSequenceStep[]
  enrollments     EmailSequenceEnrollment[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive])
  @@map("CXUP_EMAIL_SEQUENCES")
}

model EmailSequenceStep {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  sequenceId      Int
  sequence        EmailSequence @relation(fields: [sequenceId], references: [id], onDelete: Cascade)
  
  order           Int
  delayDays       Int @default(0)
  delayHours      Int @default(0)
  
  templateId      Int
  template        EmailTemplate @relation(fields: [templateId], references: [id])
  
  emails          Email[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([sequenceId, order])
  @@index([sequenceId])
  @@map("CXUP_EMAIL_SEQUENCE_STEPS")
}

model EmailSequenceEnrollment {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  sequenceId      Int
  sequence        EmailSequence @relation(fields: [sequenceId], references: [id], onDelete: Cascade)
  
  contactId       Int
  contact         Contact @relation(fields: [contactId], references: [id])
  
  status          SequenceStatusEnum @default(ACTIVE)
  currentStep     Int @default(0)
  
  enrolledAt      DateTime @default(now())
  completedAt     DateTime?
  pausedAt        DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([sequenceId, contactId])
  @@index([contactId, status])
  @@map("CXUP_EMAIL_SEQUENCE_ENROLLMENTS")
}

enum SequenceStatusEnum {
  ACTIVE
  PAUSED
  COMPLETED
  CANCELLED
}
```

---

## 🎯 ENTITY 5: WHATSAPP ENHANCED (Enhanced)

### Schema

```prisma
model WhatsappAccount {
  id             Int      @id @default(autoincrement())
  pubkey         String   @unique @default(uuid())
  companyId      Int      @unique
  company        Company  @relation(fields: [companyId], references: [id])
  
  metaVersion    String
  phoneNumberId  String   @unique
  businessPhone  String
  accessToken    String   @db.Text
  
  displayName    String?
  about          String?
  profilePicUrl  String?
  
  isVerified     Boolean @default(false)
  status         WhatsappStatusEnum @default(ACTIVE)
  
  messagingLimit Int @default(1000)
  qualityRating  String?
  
  webhookUrl     String?
  webhookSecret  String?
  
  templates      WhatsappTemplate[]
  
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  deletedAt      DateTime? @db.Timestamp()

  @@index([companyId])
  @@map("CXUP_WHATSAPP_ACCOUNTS")
}

model WhatsappTemplate {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  accountId       Int
  account         WhatsappAccount @relation(fields: [accountId], references: [id])
  
  name            String
  language        String
  category        WhatsappTemplateCategoryEnum
  
  status          WhatsappTemplateStatusEnum
  
  headerType      String?
  headerText      String?
  bodyText        String   @db.Text
  footerText      String?
  
  buttons         Json?    @db.JsonB
  
  externalId      String?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([accountId, name, language])
  @@index([accountId, status])
  @@map("CXUP_WHATSAPP_TEMPLATES")
}

enum WhatsappStatusEnum {
  ACTIVE
  INACTIVE
  SUSPENDED
  BANNED
}

enum WhatsappTemplateCategoryEnum {
  MARKETING
  UTILITY
  AUTHENTICATION
}

enum WhatsappTemplateStatusEnum {
  PENDING
  APPROVED
  REJECTED
  DISABLED
}
```

---

## 🎯 ENTITY 6: SMS (New)

### Schema

```prisma
model SmsAccount {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  provider        SmsProviderEnum
  phoneNumber     String
  
  accountSid      String?
  authToken       String?  @db.Text
  apiKey          String?  @db.Text
  
  isActive        Boolean @default(true)
  
  messages        SmsMessage[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, phoneNumber])
  @@index([companyId, isActive])
  @@map("CXUP_SMS_ACCOUNTS")
}

model SmsMessage {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  accountId       Int
  account         SmsAccount @relation(fields: [accountId], references: [id])
  
  from            String
  to              String
  body            String   @db.Text
  
  direction       SmsDirectionEnum
  status          SmsStatusEnum
  
  externalId      String?
  errorCode       String?
  errorMessage    String?
  
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  
  sentAt          DateTime?
  deliveredAt     DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, status])
  @@index([contactId])
  @@map("CXUP_SMS_MESSAGES")
}

enum SmsProviderEnum {
  TWILIO
  VONAGE
  AWS_SNS
  OTHER
}

enum SmsDirectionEnum {
  INBOUND
  OUTBOUND
}

enum SmsStatusEnum {
  QUEUED
  SENDING
  SENT
  DELIVERED
  FAILED
  RECEIVED
}
```

---

## 🎯 ENTITY 7: CALL LOG (New)

### Schema

```prisma
model CallLog {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  from            String
  to              String
  direction       CallDirectionEnum
  
  duration        Int?
  status          CallStatusEnum
  result          CallResultEnum?
  
  recordingUrl    String?
  transcription   String?  @db.Text
  
  notes           String?  @db.Text
  
  userId          Int
  user            User @relation(fields: [userId], references: [id])
  
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  
  activityId      Int?
  activity        Activity? @relation(fields: [activityId], references: [id])
  
  startedAt       DateTime
  endedAt         DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, userId])
  @@index([contactId])
  @@index([startedAt])
  @@map("CXUP_CALL_LOGS")
}

enum CallDirectionEnum {
  INBOUND
  OUTBOUND
}

enum CallStatusEnum {
  INITIATED
  RINGING
  IN_PROGRESS
  COMPLETED
  BUSY
  NO_ANSWER
  FAILED
  CANCELLED
}
```

---

## 📊 PHASE 3 METRICS

```
┌──────────────────────┬─────────────────────────┐
│ Email Open Rate      │ Opened / Sent           │
│ Email Click Rate     │ Clicked / Sent          │
│ Email Reply Rate     │ Replied / Sent          │
│ Response Time        │ AVG(reply - sent)       │
│ Sequence Completion  │ Completed / Enrolled    │
│ SMS Delivery Rate    │ Delivered / Sent        │
│ Call Connect Rate    │ Connected / Attempted   │
│ Avg Call Duration    │ AVG(duration)           │
└──────────────────────┴─────────────────────────┘
```

**Document Version**: 2.0 | **Phase**: 3 of 3 | **Status**: Enhanced ✅
