# 📦 DAY 2: CORE PACKAGES & INTEGRATION

**Focus:** Master infrastructure packages that power every application  
**Duration:** 8 hours  
**Outcome:** Build complete authentication feature using core packages

---

## 🎯 LEARNING OBJECTIVES

By end of day, you will:
- ✅ Master @creo/infrastructure (Database/Prisma)
- ✅ Master @creo/redis (Caching)
- ✅ Master @creo/logging (Structured logging)
- ✅ Master @creo/security (Auth & RBAC)
- ✅ Build working authentication system
- ✅ Write comprehensive tests

---

## 📚 SESSION 2.1: DATABASE & PERSISTENCE (90 min)

### Concept: @creo/infrastructure Package

**What it does:**
- Wraps Prisma client
- Manages database connections
- Provides repository pattern
- Handles transactions

**Architecture:**
```
┌─────────────────────────────────────────┐
│      @creo/infrastructure               │
├─────────────────────────────────────────┤
│                                         │
│  PrismaService                          │
│  ├── getClient()                        │
│  ├── transaction()                      │
│  └── healthCheck()                      │
│                                         │
│  BaseRepository<T>                      │
│  ├── findById(id)                       │
│  ├── findMany(where)                    │
│  ├── create(data)                       │
│  ├── update(id, data)                   │
│  └── delete(id)                         │
│                                         │
└─────────────────────────────────────────┘
```

### Hands-on: Create User Repository

**Step 1: Define Prisma Schema**
```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String
  role      Role     @default(USER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum Role {
  USER
  ADMIN
  MODERATOR
}
```

**Step 2: Create Repository**
```typescript
// user.repository.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@creo/infrastructure';
import { User, Prisma } from '@prisma/client';

@Injectable()
export class UserRepository {
  constructor(private prisma: PrismaService) {}

  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { email } });
  }

  async create(data: Prisma.UserCreateInput): Promise<User> {
    return this.prisma.user.create({ data });
  }

  async update(id: string, data: Prisma.UserUpdateInput): Promise<User> {
    return this.prisma.user.update({ where: { id }, data });
  }

  async delete(id: string): Promise<User> {
    return this.prisma.user.delete({ where: { id } });
  }
}
```

**Step 3: Write Tests**
```typescript
// user.repository.spec.ts
describe('UserRepository', () => {
  let repository: UserRepository;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserRepository,
        {
          provide: PrismaService,
          useValue: {
            user: {
              findUnique: jest.fn(),
              create: jest.fn(),
              update: jest.fn(),
              delete: jest.fn(),
            },
          },
        },
      ],
    }).compile();

    repository = module.get(UserRepository);
    prisma = module.get(PrismaService);
  });

  it('should find user by email', async () => {
    const mockUser = { id: '1', email: 'test@test.com' };
    jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(mockUser as any);

    const result = await repository.findByEmail('test@test.com');
    expect(result).toEqual(mockUser);
  });
});
```

**✅ Checkpoint:**
- [ ] Schema defined
- [ ] Repository created
- [ ] Tests passing
- [ ] Can query database

---

## 📚 SESSION 2.2: CACHING WITH REDIS (90 min)

### Concept: @creo/redis Package

**What it does:**
- Redis client wrapper
- Caching utilities
- Session management
- Rate limiting support

**When to cache:**
- Expensive database queries
- External API responses
- Computed results
- Session data

**Cache Strategy:**
```
Request → Check Cache → Hit? Return : Query DB → Store in Cache → Return
```

### Hands-on: Add Caching to User Service

**Step 1: Use Redis Service**
```typescript
// user.service.ts
import { Injectable } from '@nestjs/common';
import { RedisService } from '@creo/redis';
import { UserRepository } from './user.repository';

@Injectable()
export class UserService {
  constructor(
    private userRepo: UserRepository,
    private redis: RedisService,
  ) {}

  async findById(id: string) {
    // Try cache first
    const cacheKey = `user:${id}`;
    const cached = await this.redis.get(cacheKey);
    
    if (cached) {
      return JSON.parse(cached);
    }

    // Cache miss - query database
    const user = await this.userRepo.findById(id);
    
    if (user) {
      // Store in cache for 1 hour
      await this.redis.set(cacheKey, JSON.stringify(user), 3600);
    }

    return user;
  }

  async update(id: string, data: any) {
    const user = await this.userRepo.update(id, data);
    
    // Invalidate cache
    await this.redis.del(`user:${id}`);
    
    return user;
  }
}
```

**Step 2: Test Caching**
```typescript
describe('UserService with Cache', () => {
  it('should return cached user', async () => {
    const mockUser = { id: '1', email: 'test@test.com' };
    jest.spyOn(redis, 'get').mockResolvedValue(JSON.stringify(mockUser));

    const result = await service.findById('1');
    
    expect(result).toEqual(mockUser);
    expect(userRepo.findById).not.toHaveBeenCalled(); // DB not hit
  });

  it('should cache user on miss', async () => {
    jest.spyOn(redis, 'get').mockResolvedValue(null);
    jest.spyOn(redis, 'set').mockResolvedValue('OK');
    jest.spyOn(userRepo, 'findById').mockResolvedValue(mockUser);

    await service.findById('1');
    
    expect(redis.set).toHaveBeenCalledWith(
      'user:1',
      JSON.stringify(mockUser),
      3600
    );
  });
});
```

**✅ Checkpoint:**
- [ ] Redis integrated
- [ ] Caching working
- [ ] Cache invalidation working
- [ ] Tests passing

---

## 📚 SESSION 2.3: STRUCTURED LOGGING (60 min)

### Concept: @creo/logging Package

**What it does:**
- Structured JSON logging
- Context enrichment
- Log levels
- Multiple transports

**Log Levels:**
```
ERROR   → Production issues
WARN    → Potential problems
INFO    → Important events
DEBUG   → Detailed information
VERBOSE → Everything
```

### Hands-on: Add Logging

```typescript
// user.service.ts
import { Logger } from '@creo/logging';

@Injectable()
export class UserService {
  private logger = new Logger(UserService.name);

  async create(data: CreateUserDto) {
    this.logger.log('Creating user', { email: data.email });

    try {
      const user = await this.userRepo.create(data);
      
      this.logger.log('User created successfully', { 
        userId: user.id,
        email: user.email 
      });
      
      return user;
    } catch (error) {
      this.logger.error('Failed to create user', {
        email: data.email,
        error: error.message,
      });
      throw error;
    }
  }
}
```

**✅ Checkpoint:**
- [ ] Logger integrated
- [ ] Logs structured
- [ ] Context included
- [ ] Errors logged

---

## 📚 SESSION 2.4: SECURITY & AUTHENTICATION (120 min)

### Concept: @creo/security Package

**What it provides:**
- JWT authentication
- Password hashing
- RBAC decorators
- Security guards

**Authentication Flow:**
```
Login → Validate Credentials → Generate JWT → Return Token
Request → Extract Token → Validate Token → Attach User → Allow/Deny
```

### Hands-on: Build Auth System

**Step 1: Auth Service**
```typescript
// auth.service.ts
import { Injectable } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { SecurityService } from '@creo/security';
import { UserService } from '../user/user.service';

@Injectable()
export class AuthService {
  constructor(
    private userService: UserService,
    private jwtService: JwtService,
    private security: SecurityService,
  ) {}

  async login(email: string, password: string) {
    // Find user
    const user = await this.userService.findByEmail(email);
    if (!user) {
      throw new UnauthorizedException('Invalid credentials');
    }

    // Verify password
    const valid = await this.security.comparePassword(password, user.password);
    if (!valid) {
      throw new UnauthorizedException('Invalid credentials');
    }

    // Generate token
    const payload = { sub: user.id, email: user.email, role: user.role };
    const token = this.jwtService.sign(payload);

    return { access_token: token, user };
  }

  async register(data: RegisterDto) {
    // Hash password
    const hashedPassword = await this.security.hashPassword(data.password);

    // Create user
    const user = await this.userService.create({
      ...data,
      password: hashedPassword,
    });

    return user;
  }
}
```

**Step 2: Auth Controller**
```typescript
// auth.controller.ts
import { Controller, Post, Body } from '@nestjs/common';
import { Public } from '@creo/security';
import { AuthService } from './auth.service';

@Controller('auth')
export class AuthController {
  constructor(private authService: AuthService) {}

  @Public()
  @Post('login')
  async login(@Body() dto: LoginDto) {
    return this.authService.login(dto.email, dto.password);
  }

  @Public()
  @Post('register')
  async register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }
}
```

**Step 3: Protected Routes**
```typescript
// user.controller.ts
import { Controller, Get, UseGuards } from '@nestjs/common';
import { JwtAuthGuard, Roles, CurrentUser } from '@creo/security';

@Controller('users')
@UseGuards(JwtAuthGuard)
export class UserController {
  @Get('profile')
  getProfile(@CurrentUser() user) {
    return user;
  }

  @Get('admin')
  @Roles('ADMIN')
  adminOnly() {
    return { message: 'Admin access granted' };
  }
}
```

**✅ Checkpoint:**
- [ ] Login working
- [ ] Register working
- [ ] JWT generated
- [ ] Protected routes working
- [ ] RBAC working

---

## 🎯 FINAL PROJECT: Complete Auth Feature

### Requirements
Build complete authentication system with:
1. User registration with validation
2. Login with JWT
3. Password hashing
4. Protected routes
5. Role-based access
6. Caching user data
7. Structured logging
8. Comprehensive tests

### Acceptance Criteria
- [ ] Can register new user
- [ ] Can login and get token
- [ ] Token validates correctly
- [ ] Protected routes work
- [ ] Admin routes restricted
- [ ] User data cached
- [ ] All actions logged
- [ ] 80%+ test coverage

### Submission
- [ ] Code pushed to branch
- [ ] PR created
- [ ] Tests passing
- [ ] Documentation updated

---

## 📝 DAY 2 RETROSPECTIVE

### What We Learned
- ✅ Database operations with Prisma
- ✅ Caching strategies with Redis
- ✅ Structured logging
- ✅ JWT authentication
- ✅ Role-based access control
- ✅ Integration testing

### Homework
1. Add refresh token functionality
2. Implement password reset
3. Add email verification
4. Write API documentation

### Tomorrow Preview
**Day 3: Domain-Driven Design**
- Aggregates and entities
- Value objects
- Domain events
- Business logic patterns

---

**Progress:** 40% Complete | **Next:** Domain Logic
