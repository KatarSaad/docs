# Ultimate System Mastery Guide - Part 2
## Building, Publishing, and Teaching

---

## 🔨 Part 3: Building Mastery (Progressive Skill Development)

### Level 1: Package Consumer (Week 1)

**Goal:** Use existing packages confidently

**Exercise 1: Build User Profile Service**

```typescript
// services/api/src/users/user-profile.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@creotn/infrastructure';
import { NotificationService } from '@creotn/notifications';
import { AuditService } from '@creotn/audit';
import { FileStorageService } from '@creotn/file-storage';
import { Result } from '@creotn/core';

@Injectable()
export class UserProfileService {
  constructor(
    private prisma: PrismaService,
    private notifications: NotificationService,
    private audit: AuditService,
    private fileStorage: FileStorageService
  ) {}

  async updateProfile(userId: string, data: {
    name?: string;
    bio?: string;
    avatar?: Buffer;
  }): Promise<Result<any>> {
    
    let avatarUrl: string | undefined;

    // Upload avatar if provided
    if (data.avatar) {
      const uploadResult = await this.fileStorage.upload({
        file: data.avatar,
        path: `avatars/${userId}`,
        contentType: 'image/jpeg'
      });

      if (uploadResult.isFailure) {
        return Result.fail('Failed to upload avatar');
      }

      avatarUrl = uploadResult.value.url;
    }

    // Update database
    const user = await this.prisma.user.update({
      where: { id: userId },
      data: {
        name: data.name,
        bio: data.bio,
        avatarUrl
      }
    });

    // Send notification
    await this.notifications.send({
      userId,
      type: 'PROFILE_UPDATED',
      channel: 'IN_APP',
      title: 'Profile Updated',
      body: 'Your profile has been successfully updated'
    });

    // Audit log
    await this.audit.log({
      userId,
      action: 'PROFILE_UPDATED',
      resource: 'User',
      resourceId: userId,
      timestamp: new Date(),
      metadata: { fields: Object.keys(data) }
    });

    return Result.ok(user);
  }
}
```

**What You Learned:**
- Composing multiple packages
- File upload handling
- Notification integration
- Audit logging

**Time to Complete:** 30 minutes

---

### Level 2: Package Builder (Week 2)

**Goal:** Create your first reusable package

**Exercise 2: Build Comments Package**

**Step 1: Package Structure**

```bash
packages/comments/
├── src/
│   ├── services/
│   │   └── comments.service.ts
│   ├── interfaces/
│   │   └── comment.interface.ts
│   ├── dto/
│   │   └── comment.dto.ts
│   ├── comments.module.ts
│   └── index.ts
├── package.json
└── tsconfig.json
```

**Step 2: Define Interfaces**

```typescript
// packages/comments/src/interfaces/comment.interface.ts
export interface IComment {
  id: string;
  content: string;
  authorId: string;
  resourceType: string; // 'post', 'article', 'product'
  resourceId: string;
  parentId?: string; // For nested comments
  createdAt: Date;
  updatedAt: Date;
}

export interface CreateCommentDto {
  content: string;
  authorId: string;
  resourceType: string;
  resourceId: string;
  parentId?: string;
}

export interface UpdateCommentDto {
  content: string;
}
```

**Step 3: Implement Service**

```typescript
// packages/comments/src/services/comments.service.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { PrismaService } from '@creotn/infrastructure';
import { AuditService } from '@creotn/audit';
import { NotificationService } from '@creotn/notifications';
import { IComment, CreateCommentDto, UpdateCommentDto } from '../interfaces/comment.interface';

@Injectable()
export class CommentsService extends BaseService {
  constructor(
    private prisma: PrismaService,
    private audit: AuditService,
    private notifications: NotificationService
  ) {
    super('CommentsService');
  }

  async create(data: CreateCommentDto): Promise<Result<IComment>> {
    return this.executeWithLogging('create', async () => {
      const comment = await this.prisma.comment.create({ data });

      // Notify resource owner
      const resource = await this.getResourceOwner(data.resourceType, data.resourceId);
      if (resource) {
        await this.notifications.send({
          userId: resource.ownerId,
          type: 'NEW_COMMENT',
          channel: 'IN_APP',
          title: 'New Comment',
          body: `${data.authorId} commented on your ${data.resourceType}`
        });
      }

      // Audit log
      await this.audit.log({
        userId: data.authorId,
        action: 'COMMENT_CREATED',
        resource: 'Comment',
        resourceId: comment.id,
        timestamp: new Date()
      });

      return comment as IComment;
    }, { resourceType: data.resourceType, resourceId: data.resourceId });
  }

  async findByResource(resourceType: string, resourceId: string): Promise<Result<IComment[]>> {
    return this.executeWithLogging('findByResource', async () => {
      const comments = await this.prisma.comment.findMany({
        where: { resourceType, resourceId, parentId: null },
        include: {
          replies: true, // Nested comments
          author: { select: { id: true, name: true, avatarUrl: true } }
        },
        orderBy: { createdAt: 'desc' }
      });

      return comments as IComment[];
    }, { resourceType, resourceId });
  }

  async update(id: string, userId: string, data: UpdateCommentDto): Promise<Result<IComment>> {
    return this.executeWithLogging('update', async () => {
      // Verify ownership
      const existing = await this.prisma.comment.findUnique({ where: { id } });
      if (!existing) throw new Error('Comment not found');
      if (existing.authorId !== userId) throw new Error('Unauthorized');

      const comment = await this.prisma.comment.update({
        where: { id },
        data: { content: data.content, updatedAt: new Date() }
      });

      await this.audit.log({
        userId,
        action: 'COMMENT_UPDATED',
        resource: 'Comment',
        resourceId: id,
        timestamp: new Date()
      });

      return comment as IComment;
    }, { commentId: id });
  }

  async delete(id: string, userId: string): Promise<Result<void>> {
    return this.executeWithLogging('delete', async () => {
      const existing = await this.prisma.comment.findUnique({ where: { id } });
      if (!existing) throw new Error('Comment not found');
      if (existing.authorId !== userId) throw new Error('Unauthorized');

      await this.prisma.comment.delete({ where: { id } });

      await this.audit.log({
        userId,
        action: 'COMMENT_DELETED',
        resource: 'Comment',
        resourceId: id,
        timestamp: new Date()
      });
    }, { commentId: id });
  }

  private async getResourceOwner(resourceType: string, resourceId: string) {
    // Logic to find resource owner based on type
    return null; // Implement based on your schema
  }
}
```

**Step 4: Create Module**

```typescript
// packages/comments/src/comments.module.ts
import { Module } from '@nestjs/common';
import { CommentsService } from './services/comments.service';
import { InfrastructureModule } from '@creotn/infrastructure';
import { AuditModule } from '@creotn/audit';
import { NotificationsModule } from '@creotn/notifications';

@Module({
  imports: [InfrastructureModule, AuditModule, NotificationsModule],
  providers: [CommentsService],
  exports: [CommentsService]
})
export class CommentsModule {}
```

**Step 5: Export Public API**

```typescript
// packages/comments/src/index.ts
export * from './comments.module';
export * from './services/comments.service';
export * from './interfaces/comment.interface';
export * from './dto/comment.dto';
```

**Step 6: package.json**

```json
{
  "name": "@creotn/comments",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  },
  "dependencies": {
    "@creotn/core": "^1.0.9",
    "@creotn/infrastructure": "^1.0.5",
    "@creotn/audit": "^1.0.2",
    "@creotn/notifications": "^1.0.3",
    "@nestjs/common": "^10.0.0"
  },
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

**Step 7: Build & Publish**

```bash
cd packages/comments
pnpm build
pnpm publish --access public --no-git-checks
```

**Step 8: Use in Your API**

```typescript
// services/api/src/app.module.ts
import { CommentsModule } from '@creotn/comments';

@Module({
  imports: [CommentsModule, /* other modules */]
})
export class AppModule {}

// services/api/src/posts/posts.controller.ts
@Controller('posts')
export class PostsController {
  constructor(private comments: CommentsService) {}

  @Get(':id/comments')
  async getComments(@Param('id') postId: string) {
    const result = await this.comments.findByResource('post', postId);
    if (result.isFailure) throw new BadRequestException(result.error);
    return result.value;
  }

  @Post(':id/comments')
  async addComment(@Param('id') postId: string, @Body() dto: any, @User() user: any) {
    const result = await this.comments.create({
      content: dto.content,
      authorId: user.id,
      resourceType: 'post',
      resourceId: postId
    });
    if (result.isFailure) throw new BadRequestException(result.error);
    return result.value;
  }
}
```

**What You Built:**
- Reusable comments system for ANY resource
- Nested comments support
- Automatic notifications
- Audit logging
- Authorization checks

**Time to Complete:** 2 hours

---

### Level 3: System Architect (Week 3-4)

**Goal:** Design complex multi-package systems

**Exercise 3: Build E-Commerce Order System**

**Architecture:**

```
Order System
├── @creotn/orders (Core order logic)
├── @creotn/payments (Payment processing)
├── @creotn/inventory (Stock management)
├── @creotn/shipping (Shipping integration)
└── @creotn/order-orchestrator (Coordinates all packages)
```

**The Orchestrator Pattern:**

```typescript
// packages/order-orchestrator/src/services/order-orchestrator.service.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { OrdersService } from '@creotn/orders';
import { PaymentsService } from '@creotn/payments';
import { InventoryService } from '@creotn/inventory';
import { ShippingService } from '@creotn/shipping';
import { NotificationService } from '@creotn/notifications';
import { AuditService } from '@creotn/audit';

@Injectable()
export class OrderOrchestratorService extends BaseService {
  constructor(
    private orders: OrdersService,
    private payments: PaymentsService,
    private inventory: InventoryService,
    private shipping: ShippingService,
    private notifications: NotificationService,
    private audit: AuditService
  ) {
    super('OrderOrchestratorService');
  }

  async createOrder(data: {
    userId: string;
    items: Array<{ productId: string; quantity: number }>;
    shippingAddress: any;
    paymentMethod: string;
  }): Promise<Result<{ orderId: string; status: string }>> {
    
    return this.executeWithLogging('createOrder', async () => {
      // Step 1: Validate inventory
      const inventoryCheck = await this.inventory.checkAvailability(data.items);
      if (inventoryCheck.isFailure) {
        throw new Error('Items not available');
      }

      // Step 2: Reserve inventory
      const reservation = await this.inventory.reserve(data.items);
      if (reservation.isFailure) {
        throw new Error('Failed to reserve items');
      }

      try {
        // Step 3: Create order
        const orderResult = await this.orders.create({
          userId: data.userId,
          items: data.items,
          status: 'PENDING'
        });

        if (orderResult.isFailure) {
          await this.inventory.releaseReservation(reservation.value.id);
          throw new Error('Failed to create order');
        }

        const order = orderResult.value;

        // Step 4: Process payment
        const paymentResult = await this.payments.charge({
          orderId: order.id,
          amount: order.total,
          method: data.paymentMethod
        });

        if (paymentResult.isFailure) {
          await this.orders.cancel(order.id);
          await this.inventory.releaseReservation(reservation.value.id);
          throw new Error('Payment failed');
        }

        // Step 5: Confirm inventory
        await this.inventory.confirmReservation(reservation.value.id);

        // Step 6: Create shipping label
        const shippingResult = await this.shipping.createLabel({
          orderId: order.id,
          address: data.shippingAddress,
          items: data.items
        });

        // Step 7: Update order status
        await this.orders.updateStatus(order.id, 'CONFIRMED');

        // Step 8: Send notifications
        await this.notifications.send({
          userId: data.userId,
          type: 'ORDER_CONFIRMED',
          channel: 'EMAIL',
          title: 'Order Confirmed',
          body: `Your order #${order.id} has been confirmed`
        });

        // Step 9: Audit log
        await this.audit.log({
          userId: data.userId,
          action: 'ORDER_CREATED',
          resource: 'Order',
          resourceId: order.id,
          timestamp: new Date(),
          metadata: {
            total: order.total,
            itemCount: data.items.length
          }
        });

        return { orderId: order.id, status: 'CONFIRMED' };

      } catch (error) {
        // Rollback on any failure
        await this.inventory.releaseReservation(reservation.value.id);
        throw error;
      }
    }, { userId: data.userId, itemCount: data.items.length });
  }

  async cancelOrder(orderId: string, userId: string): Promise<Result<void>> {
    return this.executeWithLogging('cancelOrder', async () => {
      const order = await this.orders.findById(orderId);
      if (order.isFailure) throw new Error('Order not found');

      // Refund payment
      await this.payments.refund(orderId);

      // Return inventory
      await this.inventory.returnItems(order.value.items);

      // Cancel shipping
      await this.shipping.cancelLabel(orderId);

      // Update order
      await this.orders.updateStatus(orderId, 'CANCELLED');

      // Notify user
      await this.notifications.send({
        userId,
        type: 'ORDER_CANCELLED',
        channel: 'EMAIL',
        title: 'Order Cancelled',
        body: `Your order #${orderId} has been cancelled`
      });

      await this.audit.log({
        userId,
        action: 'ORDER_CANCELLED',
        resource: 'Order',
        resourceId: orderId,
        timestamp: new Date()
      });
    }, { orderId });
  }
}
```

**Key Patterns:**
- Orchestrator coordinates multiple packages
- Transaction-like behavior with rollback
- Each package has single responsibility
- Automatic error handling and logging

**Time to Complete:** 1 week

---

## 🎬 Part 4: Real-World Scenarios (Copy-Paste Solutions)

### Scenario 1: User Onboarding Flow

```typescript
// services/api/src/onboarding/onboarding.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@creotn/infrastructure';
import { PasswordService } from '@creotn/security';
import { NotificationService } from '@creotn/notifications';
import { AuditService } from '@creotn/audit';
import { QueueService } from '@creotn/queue';
import { Result } from '@creotn/core';

@Injectable()
export class OnboardingService {
  constructor(
    private prisma: PrismaService,
    private password: PasswordService,
    private notifications: NotificationService,
    private audit: AuditService,
    private queue: QueueService
  ) {}

  async onboardUser(data: {
    email: string;
    password: string;
    name: string;
  }): Promise<Result<{ userId: string }>> {
    
    // 1. Hash password
    const hashResult = await this.password.hash(data.password);
    if (hashResult.isFailure) return Result.fail('Password hashing failed');

    // 2. Create user
    const user = await this.prisma.user.create({
      data: {
        email: data.email,
        password: hashResult.value,
        name: data.name,
        isVerified: false
      }
    });

    // 3. Send welcome email
    await this.notifications.send({
      userId: user.id,
      email: user.email,
      type: 'WELCOME',
      channel: 'EMAIL',
      title: 'Welcome!',
      body: `Hi ${data.name}, welcome to our platform!`
    });

    // 4. Send verification email
    const verificationToken = this.password.generateRandom(32);
    await this.prisma.emailVerification.create({
      data: { userId: user.id, token: verificationToken }
    });

    await this.notifications.send({
      userId: user.id,
      email: user.email,
      type: 'EMAIL_VERIFICATION',
      channel: 'EMAIL',
      title: 'Verify Your Email',
      body: `Click here: https://app.com/verify/${verificationToken}`
    });

    // 5. Queue onboarding tasks
    await this.queue.add('send-onboarding-tips', {
      userId: user.id,
      delay: 3600000 // 1 hour
    });

    await this.queue.add('request-profile-completion', {
      userId: user.id,
      delay: 86400000 // 24 hours
    });

    // 6. Audit log
    await this.audit.log({
      userId: user.id,
      action: 'USER_ONBOARDED',
      resource: 'User',
      resourceId: user.id,
      timestamp: new Date()
    });

    return Result.ok({ userId: user.id });
  }
}
```

---

### Scenario 2: Real-Time Dashboard with Caching

```typescript
// services/api/src/dashboard/dashboard.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@creotn/infrastructure';
import { CacheService } from '@creotn/core';
import { MonitoringService } from '@creotn/monitoring';
import { Result } from '@creotn/core';

@Injectable()
export class DashboardService {
  constructor(
    private prisma: PrismaService,
    private cache: CacheService,
    private monitoring: MonitoringService
  ) {}

  async getDashboardStats(userId: string): Promise<Result<any>> {
    const cacheKey = `dashboard:${userId}`;

    // Try cache first
    const cached = await this.cache.get(cacheKey);
    if (cached.isSuccess && cached.value) {
      this.monitoring.incrementCounter('dashboard_cache_hit', 1);
      return Result.ok(cached.value);
    }

    this.monitoring.incrementCounter('dashboard_cache_miss', 1);

    // Fetch from database
    const [orders, revenue, customers] = await Promise.all([
      this.prisma.order.count({ where: { userId } }),
      this.prisma.order.aggregate({
        where: { userId },
        _sum: { total: true }
      }),
      this.prisma.customer.count({ where: { userId } })
    ]);

    const stats = {
      orders,
      revenue: revenue._sum.total || 0,
      customers,
      timestamp: new Date()
    };

    // Cache for 5 minutes
    await this.cache.set(cacheKey, stats, { ttl: 300 });

    return Result.ok(stats);
  }
}
```

---

### Scenario 3: File Upload with Progress Tracking

```typescript
// services/api/src/uploads/upload.service.ts
import { Injectable } from '@nestjs/common';
import { FileStorageService } from '@creotn/file-storage';
import { QueueService } from '@creotn/queue';
import { NotificationService } from '@creotn/notifications';
import { Result } from '@creotn/core';

@Injectable()
export class UploadService {
  constructor(
    private fileStorage: FileStorageService,
    private queue: QueueService,
    private notifications: NotificationService
  ) {}

  async uploadLargeFile(
    userId: string,
    file: Buffer,
    filename: string
  ): Promise<Result<{ uploadId: string }>> {
    
    const uploadId = `upload_${Date.now()}`;

    // Queue the upload for background processing
    await this.queue.add('process-upload', {
      uploadId,
      userId,
      filename,
      size: file.length
    });

    // Upload in chunks
    const chunkSize = 5 * 1024 * 1024; // 5MB chunks
    const totalChunks = Math.ceil(file.length / chunkSize);

    for (let i = 0; i < totalChunks; i++) {
      const start = i * chunkSize;
      const end = Math.min(start + chunkSize, file.length);
      const chunk = file.slice(start, end);

      await this.fileStorage.uploadChunk({
        uploadId,
        chunkIndex: i,
        chunk,
        totalChunks
      });

      // Update progress
      const progress = Math.round(((i + 1) / totalChunks) * 100);
      
      await this.notifications.send({
        userId,
        type: 'UPLOAD_PROGRESS',
        channel: 'IN_APP',
        title: 'Upload Progress',
        body: `${progress}% complete`,
        metadata: { uploadId, progress }
      });
    }

    // Finalize upload
    await this.fileStorage.finalizeUpload(uploadId);

    await this.notifications.send({
      userId,
      type: 'UPLOAD_COMPLETE',
      channel: 'IN_APP',
      title: 'Upload Complete',
      body: `${filename} uploaded successfully`
    });

    return Result.ok({ uploadId });
  }
}
```

---

