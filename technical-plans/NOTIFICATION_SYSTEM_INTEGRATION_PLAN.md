# Notification System Integration Plan

## Overview
Integrate the existing notification module from `/modules/app-clients/notification/` into the main system architecture using the established patterns.

## Current State Analysis

### Existing Notification Module Structure
```
modules/app-clients/notification/
├── channels/           # Email, SMS, App notification channels
├── services/          # Queue, Storage, Push services
├── interfaces/        # Core interfaces and contracts
├── processors/        # BullMQ job processors
├── queue/            # Queue management
├── gateways/         # WebSocket gateway
└── templates/        # Notification templates
```

### Key Components Found
- **NotificationClient**: Main service interface
- **NotificationQueueService**: BullMQ-based queue management
- **NotificationStorageService**: Persistence layer
- **PushNotificationService**: Push notification handling
- **NotificationGateway**: Real-time WebSocket notifications
- **Multiple Channels**: Email, SMS, App notifications

## Integration Action Plan

### Phase 1: Core Package Integration (Priority: High)

#### 1.1 Create Core Notification Package
```bash
# Location: system-monorepo/packages/notifications/
├── src/
│   ├── interfaces/
│   │   ├── notification.interface.ts
│   │   ├── channel.interface.ts
│   │   └── queue.interface.ts
│   ├── services/
│   │   ├── notification.service.ts
│   │   ├── notification-queue.service.ts
│   │   └── notification-storage.service.ts
│   ├── channels/
│   │   ├── email.channel.ts
│   │   ├── sms.channel.ts
│   │   └── push.channel.ts
│   ├── dto/
│   │   ├── create-notification.dto.ts
│   │   ├── notification-response.dto.ts
│   │   └── send-notification.dto.ts
│   ├── enums/
│   │   ├── notification-type.enum.ts
│   │   └── notification-status.enum.ts
│   └── notifications.module.ts
```

#### 1.2 Update Prisma Schema
```prisma
model Notification {
  id          String            @id @default(cuid())
  userId      String?
  email       String?
  phone       String?
  type        NotificationType
  channel     NotificationChannel
  title       String
  body        String            @db.Text
  metadata    Json?
  status      NotificationStatus @default(PENDING)
  sentAt      DateTime?
  readAt      DateTime?
  createdAt   DateTime          @default(now())
  updatedAt   DateTime          @updatedAt
  
  user User? @relation(fields: [userId], references: [id], onDelete: SetNull)
  
  @@index([userId, status])
  @@index([email, status])
  @@index([type, status])
  @@map("notifications")
}

model NotificationTemplate {
  id          String   @id @default(cuid())
  type        String   @unique
  channel     String
  title       String
  body        String   @db.Text
  variables   Json?    // Template variables
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  @@map("notification_templates")
}

enum NotificationType {
  LOGIN_ALERT
  PASSWORD_CHANGED
  ACCOUNT_LOCKED
  SECURITY_ALERT
  SYSTEM_MAINTENANCE
  WELCOME
  VERIFICATION
}

enum NotificationChannel {
  EMAIL
  SMS
  PUSH
  IN_APP
}

enum NotificationStatus {
  PENDING
  SENT
  DELIVERED
  READ
  FAILED
}
```

#### 1.3 Core Service Implementation
```typescript
// packages/notifications/src/services/notification.service.ts
@Injectable()
export class NotificationService {
  constructor(
    private prisma: PrismaService,
    private queueService: NotificationQueueService,
    private channels: Map<NotificationChannel, INotificationChannel>
  ) {}

  async send(data: SendNotificationDto): Promise<Result<Notification>>
  async sendBulk(notifications: SendNotificationDto[]): Promise<Result<Notification[]>>
  async getByUser(userId: string, filters?: NotificationFilters): Promise<Result<Notification[]>>
  async markAsRead(notificationId: string, userId: string): Promise<Result<boolean>>
  async getTemplates(type?: NotificationType): Promise<Result<NotificationTemplate[]>>
}
```

### Phase 2: Integration with Existing System (Priority: High)

#### 2.1 Add to Core Module Exports
```typescript
// packages/core/src/index.ts
export * from '../notifications/src/services/notification.service';
export * from '../notifications/src/dto';
export * from '../notifications/src/enums';
export * from '../notifications/src/interfaces';
```

#### 2.2 Update App Module
```typescript
// services/api/src/app.module.ts
imports: [
  // ... existing modules
  NotificationsModule.forRoot({
    redis: {
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT),
    },
    channels: {
      email: { provider: 'smtp', config: {...} },
      sms: { provider: 'twilio', config: {...} },
      push: { provider: 'fcm', config: {...} }
    }
  }),
]
```

#### 2.3 Create Notification Controller
```typescript
// services/api/src/notifications/notifications.controller.ts
@Controller('notifications')
@Auth()
export class NotificationsController {
  @Get()
  async getUserNotifications(@CurrentUser() user: AuthUser) {}
  
  @Post(':id/read')
  async markAsRead(@Param('id') id: string, @CurrentUser() user: AuthUser) {}
  
  @Post('send')
  @Roles('admin')
  async sendNotification(@Body() data: SendNotificationDto) {}
}
```

### Phase 3: Integration with Action Limits (Priority: Medium)

#### 3.1 Action Limit Notifications
```typescript
// Integrate with ActionLimitsService
async recordAttempt(action: string, context: Record<string, any>): Promise<Result<boolean>> {
  // ... existing logic
  
  if (attempts.length > limit.maxAttempts) {
    // Send security notification
    await this.notificationService.send({
      userId: context.userId,
      email: context.email,
      type: NotificationType.SECURITY_ALERT,
      channel: NotificationChannel.EMAIL,
      title: 'Security Alert: Account Temporarily Locked',
      body: `Your account has been temporarily locked due to multiple failed ${action} attempts.`,
      metadata: { action, attempts: attempts.length, blockedUntil: blockUntil }
    });
  }
}
```

#### 3.2 Authentication Event Notifications
```typescript
// services/api/src/auth/auth.service.ts
async login(loginDto: LoginRequestDto): Promise<Result<LoginResponseDto>> {
  const result = await this.performLogin(loginDto);
  
  if (result.isSuccess) {
    // Send login notification
    await this.notificationService.send({
      userId: result.value.user.id,
      email: result.value.user.email,
      type: NotificationType.LOGIN_ALERT,
      channel: NotificationChannel.EMAIL,
      title: 'New Login Detected',
      body: 'A new login was detected on your account.',
      metadata: { ip: loginDto.ip, userAgent: loginDto.userAgent }
    });
  }
  
  return result;
}
```

### Phase 4: Advanced Features (Priority: Low)

#### 4.1 Real-time Notifications
```typescript
// WebSocket gateway for real-time notifications
@WebSocketGateway({ cors: true })
export class NotificationGateway {
  @SubscribeMessage('join_notifications')
  handleJoinRoom(@MessageBody() data: { userId: string }) {}
  
  async sendRealTimeNotification(userId: string, notification: Notification) {
    this.server.to(`user_${userId}`).emit('notification', notification);
  }
}
```

#### 4.2 Notification Preferences
```prisma
model NotificationPreference {
  id        String   @id @default(cuid())
  userId    String
  type      NotificationType
  channels  Json     // Array of enabled channels
  enabled   Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@unique([userId, type])
  @@map("notification_preferences")
}
```

## Implementation Steps

### Step 1: Setup Core Package (Day 1)
1. Create `packages/notifications` directory
2. Copy and adapt existing notification interfaces
3. Implement core NotificationService with Prisma integration
4. Create basic DTOs and enums

### Step 2: Database Migration (Day 1)
1. Add notification tables to Prisma schema
2. Generate and run migration
3. Seed default notification templates

### Step 3: Service Integration (Day 2)
1. Integrate NotificationService with existing services
2. Add notification triggers to AuthService and ActionLimitsService
3. Create notification controller and routes

### Step 4: Queue Integration (Day 2)
1. Setup BullMQ for notification processing
2. Implement email, SMS, and push notification channels
3. Add retry logic and error handling

### Step 5: Testing & Documentation (Day 3)
1. Write unit tests for notification services
2. Create integration tests
3. Update API documentation
4. Create user documentation

## Configuration Requirements

### Environment Variables
```env
# Notification Settings
NOTIFICATION_QUEUE_REDIS_URL=redis://localhost:6379
NOTIFICATION_DEFAULT_FROM_EMAIL=noreply@yourapp.com
NOTIFICATION_DEFAULT_FROM_NAME=Your App

# Email Provider (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# SMS Provider (Twilio)
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_FROM_NUMBER=+1234567890

# Push Notifications (FCM)
FCM_SERVER_KEY=your-fcm-server-key
FCM_PROJECT_ID=your-firebase-project-id
```

## Success Metrics
- [ ] Notification service integrated with core system
- [ ] Action limit violations trigger security notifications
- [ ] Login events send email notifications
- [ ] Queue processing handles 1000+ notifications/minute
- [ ] Real-time notifications work via WebSocket
- [ ] Email delivery rate > 95%
- [ ] SMS delivery rate > 98%
- [ ] Notification preferences system functional

## Risk Mitigation
1. **Queue Failures**: Implement dead letter queues and retry mechanisms
2. **Email Delivery**: Use multiple SMTP providers with fallback
3. **Rate Limiting**: Implement notification rate limits per user
4. **Performance**: Use database indexing and caching for notification queries
5. **Security**: Validate all notification content and sanitize user data