# The Complete System Mastery Guide - Part 2
## Building & Publishing Packages

---

## 🔨 Creating Your First Package: Step-by-Step

### Real Example: Building a Task Management Package

**Scenario**: You need a task management system for multiple projects. Instead of building it in each project, create a reusable package.

#### Step 1: Package Structure Setup

```bash
# Create package directory
mkdir -p packages/tasks/src/{services,controllers,dto,interfaces}
cd packages/tasks
```

#### Step 2: package.json Configuration

```json
{
  "name": "@creotn/tasks",
  "version": "1.0.0",
  "description": "Task management package",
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
    "@nestjs/common": "^10.0.0",
    "reflect-metadata": "^0.1.13"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "@types/node": "^20.0.0"
  },
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

#### Step 3: Define Interfaces

```typescript
// src/interfaces/task.interface.ts
export enum TaskStatus {
  TODO = 'TODO',
  IN_PROGRESS = 'IN_PROGRESS',
  DONE = 'DONE',
  CANCELLED = 'CANCELLED'
}

export enum TaskPriority {
  LOW = 'LOW',
  MEDIUM = 'MEDIUM',
  HIGH = 'HIGH',
  URGENT = 'URGENT'
}

export interface ITask {
  id: string;
  title: string;
  description?: string;
  status: TaskStatus;
  priority: TaskPriority;
  assigneeId?: string;
  dueDate?: Date;
  createdAt: Date;
  updatedAt: Date;
}

export interface CreateTaskDto {
  title: string;
  description?: string;
  priority: TaskPriority;
  assigneeId?: string;
  dueDate?: Date;
}

export interface UpdateTaskDto {
  title?: string;
  description?: string;
  status?: TaskStatus;
  priority?: TaskPriority;
  assigneeId?: string;
  dueDate?: Date;
}
```

#### Step 4: Implement Service

```typescript
// src/services/tasks.service.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { PrismaService } from '@creotn/infrastructure';
import { AuditService } from '@creotn/audit';
import { ITask, CreateTaskDto, UpdateTaskDto, TaskStatus } from '../interfaces/task.interface';

@Injectable()
export class TasksService extends BaseService {
  constructor(
    private prisma: PrismaService,
    private audit: AuditService
  ) {
    super('TasksService');
  }

  async create(data: CreateTaskDto, userId: string): Promise<Result<ITask>> {
    try {
      this.logger.info('Creating task', { title: data.title, userId });

      const task = await this.prisma.task.create({
        data: {
          ...data,
          status: TaskStatus.TODO,
          createdBy: userId
        }
      });

      // Audit log
      await this.audit.log({
        action: 'TASK_CREATED',
        resource: 'Task',
        resourceId: task.id,
        userId,
        metadata: { title: task.title }
      });

      this.logger.info('Task created successfully', { taskId: task.id });
      return Result.ok(task as ITask);
    } catch (error) {
      this.logger.error('Failed to create task', error);
      return Result.fail(`Failed to create task: ${error.message}`);
    }
  }

  async findById(id: string): Promise<Result<ITask>> {
    try {
      const task = await this.prisma.task.findUnique({ where: { id } });
      
      if (!task) {
        return Result.fail('Task not found');
      }

      return Result.ok(task as ITask);
    } catch (error) {
      return Result.fail(`Failed to find task: ${error.message}`);
    }
  }

  async update(id: string, data: UpdateTaskDto, userId: string): Promise<Result<ITask>> {
    try {
      const task = await this.prisma.task.update({
        where: { id },
        data: { ...data, updatedAt: new Date() }
      });

      await this.audit.log({
        action: 'TASK_UPDATED',
        resource: 'Task',
        resourceId: id,
        userId,
        metadata: data
      });

      return Result.ok(task as ITask);
    } catch (error) {
      return Result.fail(`Failed to update task: ${error.message}`);
    }
  }

  async delete(id: string, userId: string): Promise<Result<void>> {
    try {
      await this.prisma.task.delete({ where: { id } });

      await this.audit.log({
        action: 'TASK_DELETED',
        resource: 'Task',
        resourceId: id,
        userId
      });

      return Result.ok();
    } catch (error) {
      return Result.fail(`Failed to delete task: ${error.message}`);
    }
  }

  async findByAssignee(assigneeId: string): Promise<Result<ITask[]>> {
    try {
      const tasks = await this.prisma.task.findMany({
        where: { assigneeId },
        orderBy: { createdAt: 'desc' }
      });

      return Result.ok(tasks as ITask[]);
    } catch (error) {
      return Result.fail(`Failed to find tasks: ${error.message}`);
    }
  }

  async getOverdueTasks(): Promise<Result<ITask[]>> {
    try {
      const tasks = await this.prisma.task.findMany({
        where: {
          dueDate: { lt: new Date() },
          status: { notIn: [TaskStatus.DONE, TaskStatus.CANCELLED] }
        }
      });

      return Result.ok(tasks as ITask[]);
    } catch (error) {
      return Result.fail(`Failed to get overdue tasks: ${error.message}`);
    }
  }
}
```

#### Step 5: Create NestJS Module

```typescript
// src/tasks.module.ts
import { Module } from '@nestjs/common';
import { TasksService } from './services/tasks.service';
import { InfrastructureModule } from '@creotn/infrastructure';
import { AuditModule } from '@creotn/audit';

@Module({
  imports: [InfrastructureModule, AuditModule],
  providers: [TasksService],
  exports: [TasksService]
})
export class TasksModule {}
```

#### Step 6: Export Public API

```typescript
// src/index.ts
export * from './tasks.module';
export * from './services/tasks.service';
export * from './interfaces/task.interface';
```

#### Step 7: Build & Publish

```bash
# Build the package
pnpm build

# Publish to GitHub Packages
pnpm publish --access public --no-git-checks
```

#### Step 8: Use in Your Application

```typescript
// services/api/src/app.module.ts
import { TasksModule } from '@creotn/tasks';

@Module({
  imports: [
    TasksModule, // Just import it!
    // ... other modules
  ]
})
export class AppModule {}

// services/api/src/projects/projects.service.ts
import { TasksService } from '@creotn/tasks';

@Injectable()
export class ProjectsService {
  constructor(private tasks: TasksService) {}

  async createProjectWithTasks(projectData: any, userId: string) {
    // Create project
    const project = await this.createProject(projectData);

    // Create initial tasks using the package
    await this.tasks.create({
      title: 'Setup project',
      priority: 'HIGH',
      assigneeId: userId
    }, userId);

    return project;
  }
}
```

---

## 🎯 Real-World Integration Patterns

### Pattern 1: The Orchestrator Service

**Scenario**: User registration that triggers multiple actions

```typescript
// services/api/src/auth/user-onboarding.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@creotn/infrastructure';
import { NotificationService } from '@creotn/notifications';
import { AuditService } from '@creotn/audit';
import { TasksService } from '@creotn/tasks';
import { PasswordService } from '@creotn/security';
import { Result } from '@creotn/core';

@Injectable()
export class UserOnboardingService {
  constructor(
    private prisma: PrismaService,
    private notifications: NotificationService,
    private audit: AuditService,
    private tasks: TasksService,
    private password: PasswordService
  ) {}

  async onboardNewUser(data: {
    email: string;
    password: string;
    name: string;
  }): Promise<Result<{ userId: string; tasksCreated: number }>> {
    
    // 1. Hash password
    const hashedPassword = await this.password.hash(data.password);

    // 2. Create user
    const user = await this.prisma.user.create({
      data: {
        email: data.email,
        password: hashedPassword,
        name: data.name
      }
    });

    // 3. Log audit
    await this.audit.log({
      action: 'USER_ONBOARDED',
      resource: 'User',
      resourceId: user.id,
      metadata: { email: data.email }
    });

    // 4. Send welcome email
    await this.notifications.send({
      userId: user.id,
      type: 'WELCOME',
      channel: 'EMAIL',
      title: 'Welcome!',
      body: `Hi ${data.name}, welcome to our platform!`
    });

    // 5. Create onboarding tasks
    const onboardingTasks = [
      { title: 'Complete your profile', priority: 'HIGH' },
      { title: 'Verify your email', priority: 'HIGH' },
      { title: 'Take a tour', priority: 'MEDIUM' }
    ];

    let tasksCreated = 0;
    for (const taskData of onboardingTasks) {
      const result = await this.tasks.create(
        { ...taskData, assigneeId: user.id },
        'system'
      );
      if (result.isSuccess) tasksCreated++;
    }

    // 6. Send task notification
    await this.notifications.send({
      userId: user.id,
      type: 'SYSTEM_MAINTENANCE',
      channel: 'IN_APP',
      title: 'Getting Started',
      body: `You have ${tasksCreated} onboarding tasks to complete`
    });

    return Result.ok({ userId: user.id, tasksCreated });
  }
}
```

**What This Shows**:
- 6 packages working together seamlessly
- Each package handles its responsibility
- Clean, maintainable code
- Enterprise-grade onboarding in ~50 lines

---

### Pattern 2: Event-Driven Architecture

**Scenario**: When a task is completed, notify assignee and update stats

```typescript
// packages/tasks/src/services/task-events.service.ts
import { Injectable } from '@nestjs/common';
import { EventBusService } from '@creotn/events';
import { NotificationService } from '@creotn/notifications';
import { MetricsService } from '@creotn/monitoring';

@Injectable()
export class TaskEventsService {
  constructor(
    private events: EventBusService,
    private notifications: NotificationService,
    private metrics: MetricsService
  ) {
    this.setupEventHandlers();
  }

  private setupEventHandlers() {
    // Listen for task completion
    this.events.on('task.completed', async (data) => {
      const { taskId, assigneeId, title } = data;

      // Send notification
      await this.notifications.send({
        userId: assigneeId,
        type: 'SYSTEM_MAINTENANCE',
        channel: 'IN_APP',
        title: 'Task Completed',
        body: `Great job! You completed: ${title}`
      });

      // Update metrics
      this.metrics.incrementCounter('tasks_completed', 1, {
        assigneeId
      });
    });

    // Listen for overdue tasks
    this.events.on('task.overdue', async (data) => {
      const { taskId, assigneeId, title } = data;

      await this.notifications.send({
        userId: assigneeId,
        type: 'SYSTEM_MAINTENANCE',
        channel: 'EMAIL',
        title: 'Task Overdue',
        body: `Reminder: Task "${title}" is overdue`,
        priority: 'HIGH'
      });
    });
  }

  // Emit events from service
  async completeTask(taskId: string, assigneeId: string, title: string) {
    await this.events.emit('task.completed', {
      taskId,
      assigneeId,
      title,
      completedAt: new Date()
    });
  }
}
```

---

## 📊 Package Dependency Management

### Understanding the Dependency Graph

```
Your API Service
    ↓
@creotn/tasks (your package)
    ↓
├── @creotn/core (base classes, Result pattern)
├── @creotn/infrastructure (Prisma, database)
└── @creotn/audit (logging)
        ↓
    @creotn/core (shared dependency)
```

### Version Management Strategy

**Semantic Versioning**:
```
1.0.0
│ │ └─ PATCH: Bug fixes (1.0.0 → 1.0.1)
│ └─── MINOR: New features, backward compatible (1.0.0 → 1.1.0)
└───── MAJOR: Breaking changes (1.0.0 → 2.0.0)
```

**Real Example**:
```json
// packages/tasks/package.json
{
  "name": "@creotn/tasks",
  "version": "1.2.3",
  "dependencies": {
    "@creotn/core": "^1.0.9",        // Any 1.x.x version >= 1.0.9
    "@creotn/infrastructure": "^1.0.5" // Any 1.x.x version >= 1.0.5
  }
}
```

**When to Bump Versions**:

```typescript
// PATCH (1.0.0 → 1.0.1) - Bug fix
// Before
async findById(id: string) {
  return this.prisma.task.findUnique({ where: { id } }); // Missing error handling
}

// After
async findById(id: string): Promise<Result<ITask>> {
  try {
    const task = await this.prisma.task.findUnique({ where: { id } });
    return Result.ok(task);
  } catch (error) {
    return Result.fail(error.message); // Fixed!
  }
}

// MINOR (1.0.0 → 1.1.0) - New feature
// Add new method (doesn't break existing code)
async findByStatus(status: TaskStatus): Promise<Result<ITask[]>> {
  const tasks = await this.prisma.task.findMany({ where: { status } });
  return Result.ok(tasks);
}

// MAJOR (1.0.0 → 2.0.0) - Breaking change
// Before
async create(title: string, description: string) { }

// After - Changed signature (breaks existing code)
async create(data: CreateTaskDto) { } // Different parameters!
```

---

## 🚀 Publishing Workflow

### Complete Publishing Process

```bash
# 1. Make your changes
cd packages/tasks
# ... edit files ...

# 2. Update version
npm version patch  # or minor, or major

# 3. Build
pnpm build

# 4. Test locally first
cd ../../services/api
pnpm add ../packages/tasks
pnpm start:dev  # Test it works

# 5. Publish to registry
cd ../../packages/tasks
pnpm publish --access public --no-git-checks

# 6. Update consumers
cd ../../services/api
pnpm update @creotn/tasks
```

### Automated Publishing Script

```javascript
// scripts/publish-package.js
const { execSync } = require('child_process');
const fs = require('fs');

const packageName = process.argv[2];
const versionType = process.argv[3] || 'patch';

if (!packageName) {
  console.error('Usage: node publish-package.js <package-name> [patch|minor|major]');
  process.exit(1);
}

const packagePath = `./packages/${packageName}`;

console.log(`📦 Publishing ${packageName}...`);

// 1. Bump version
execSync(`npm version ${versionType}`, { cwd: packagePath, stdio: 'inherit' });

// 2. Build
execSync('pnpm build', { cwd: packagePath, stdio: 'inherit' });

// 3. Publish
execSync('pnpm publish --access public --no-git-checks', { 
  cwd: packagePath, 
  stdio: 'inherit' 
});

console.log(`✅ ${packageName} published successfully!`);
```

**Usage**:
```bash
node scripts/publish-package.js tasks patch
node scripts/publish-package.js notifications minor
node scripts/publish-package.js core major
```

---

## 🎓 Advanced Patterns

### Pattern: Package with Configuration

```typescript
// packages/tasks/src/tasks.module.ts
import { Module, DynamicModule } from '@nestjs/common';
import { TasksService } from './services/tasks.service';

export interface TasksModuleOptions {
  defaultPriority?: TaskPriority;
  autoAssign?: boolean;
  notifyOnCreate?: boolean;
}

@Module({})
export class TasksModule {
  static forRoot(options?: TasksModuleOptions): DynamicModule {
    return {
      module: TasksModule,
      providers: [
        TasksService,
        {
          provide: 'TASKS_OPTIONS',
          useValue: options || {}
        }
      ],
      exports: [TasksService]
    };
  }
}

// Usage in consumer
@Module({
  imports: [
    TasksModule.forRoot({
      defaultPriority: TaskPriority.MEDIUM,
      autoAssign: true,
      notifyOnCreate: true
    })
  ]
})
export class AppModule {}
```

### Pattern: Package with Multiple Providers

```typescript
// packages/tasks/src/tasks.module.ts
@Module({
  imports: [InfrastructureModule, AuditModule, NotificationsModule],
  providers: [
    TasksService,
    TaskEventsService,
    TaskAnalyticsService,
    TaskSchedulerService
  ],
  exports: [
    TasksService,
    TaskEventsService,
    TaskAnalyticsService
  ]
})
export class TasksModule {}

// Consumer can inject any exported service
@Injectable()
export class ProjectService {
  constructor(
    private tasks: TasksService,
    private taskEvents: TaskEventsService,
    private taskAnalytics: TaskAnalyticsService
  ) {}
}
```

---

## 📈 Success Metrics & Mastery Levels

### Level 1: Package Consumer (Week 1-2)
✅ Can install and use existing packages
✅ Understands Result pattern
✅ Can inject services from packages
✅ Can configure package modules

**Test**: Build a feature using 3+ packages

### Level 2: Package Creator (Week 3-4)
✅ Can create new packages from scratch
✅ Understands dependency management
✅ Can publish packages
✅ Can write package documentation

**Test**: Create and publish a working package

### Level 3: Package Architect (Week 5-6)
✅ Can design package architecture
✅ Understands cross-package patterns
✅ Can handle complex dependencies
✅ Can version packages properly

**Test**: Create a package that depends on 3+ other packages

### Level 4: System Architect (Week 7+)
✅ Can architect entire systems
✅ Can establish package standards
✅ Can mentor team members
✅ Can optimize package structure

**Test**: Design a new business domain with multiple packages

---

**Next**: Part 3 - Teaching & Presentation Strategies
