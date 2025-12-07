# 🚀 DAY 4: ADVANCED PATTERNS & ENTERPRISE FEATURES

**Focus:** Scale systems, optimize performance, ensure security  
**Duration:** 8 hours  
**Outcome:** Production-ready, scalable, secure application

---

## 🎯 LEARNING OBJECTIVES

- ✅ Implement CQRS pattern
- ✅ Handle events asynchronously
- ✅ Optimize performance
- ✅ Scale horizontally
- ✅ Secure applications
- ✅ Monitor production

---

## 📚 SESSION 4.1: CQRS PATTERN (90 min)

### Concept: Command Query Responsibility Segregation

**Problem:** Same model for reads and writes is inefficient  
**Solution:** Separate models for commands (writes) and queries (reads)

**Benefits:**
- Optimize each side independently
- Scale reads and writes separately
- Simpler models
- Better performance

**Architecture:**
```
Command → Command Handler → Write Model → Event → Event Handler → Read Model
Query → Query Handler → Read Model → Response
```

### Hands-on: Implement CQRS

**Commands:**
```typescript
// create-order.command.ts
export class CreateOrderCommand {
  constructor(
    public readonly customerId: string,
    public readonly items: OrderItemDto[],
  ) {}
}

// create-order.handler.ts
@CommandHandler(CreateOrderCommand)
export class CreateOrderHandler implements ICommandHandler<CreateOrderCommand> {
  constructor(
    private orderRepo: OrderRepository,
    private eventBus: EventBus,
  ) {}

  async execute(command: CreateOrderCommand): Promise<string> {
    const order = Order.create(command.customerId);
    
    for (const item of command.items) {
      order.addItem(item.productId, item.quantity, Money.create(item.price));
    }

    await this.orderRepo.save(order);

    // Publish events
    for (const event of order.getEvents()) {
      await this.eventBus.publish(event);
    }

    return order.id.toString();
  }
}
```

**Queries:**
```typescript
// get-order.query.ts
export class GetOrderQuery {
  constructor(public readonly orderId: string) {}
}

// get-order.handler.ts
@QueryHandler(GetOrderQuery)
export class GetOrderHandler implements IQueryHandler<GetOrderQuery> {
  constructor(private prisma: PrismaService) {}

  async execute(query: GetOrderQuery): Promise<OrderDto> {
    // Query optimized read model
    const order = await this.prisma.order.findUnique({
      where: { id: query.orderId },
      include: {
        items: {
          include: { product: true }
        },
        customer: true,
      },
    });

    return this.toDto(order);
  }
}
```

**Controller:**
```typescript
@Controller('orders')
export class OrderController {
  constructor(
    private commandBus: CommandBus,
    private queryBus: QueryBus,
  ) {}

  @Post()
  async create(@Body() dto: CreateOrderDto) {
    const command = new CreateOrderCommand(dto.customerId, dto.items);
    const orderId = await this.commandBus.execute(command);
    return { orderId };
  }

  @Get(':id')
  async getById(@Param('id') id: string) {
    const query = new GetOrderQuery(id);
    return this.queryBus.execute(query);
  }
}
```

**✅ Checkpoint:**
- [ ] Commands modify state
- [ ] Queries read state
- [ ] Separate handlers
- [ ] Optimized for each use case

---

## 📚 SESSION 4.2: ASYNC PROCESSING & QUEUES (90 min)

### Concept: Background Jobs

**When to use:**
- Long-running tasks
- Email sending
- Report generation
- Data processing
- External API calls

### Hands-on: Add Queue Processing

```typescript
// email.processor.ts
@Processor('email')
export class EmailProcessor {
  private logger = new Logger(EmailProcessor.name);

  @Process('send-welcome')
  async sendWelcomeEmail(job: Job<{ email: string; name: string }>) {
    this.logger.log(`Sending welcome email to ${job.data.email}`);

    try {
      await this.emailService.send({
        to: job.data.email,
        subject: 'Welcome!',
        template: 'welcome',
        context: { name: job.data.name },
      });

      this.logger.log(`Welcome email sent to ${job.data.email}`);
    } catch (error) {
      this.logger.error(`Failed to send email: ${error.message}`);
      throw error; // Will retry
    }
  }
}

// user.service.ts
@Injectable()
export class UserService {
  constructor(
    @InjectQueue('email') private emailQueue: Queue,
  ) {}

  async register(data: RegisterDto) {
    const user = await this.userRepo.create(data);

    // Queue email (non-blocking)
    await this.emailQueue.add('send-welcome', {
      email: user.email,
      name: user.name,
    });

    return user;
  }
}
```

**✅ Checkpoint:**
- [ ] Queue configured
- [ ] Jobs processed asynchronously
- [ ] Retries on failure
- [ ] Monitoring in place

---

## 📚 SESSION 4.3: PERFORMANCE OPTIMIZATION (90 min)

### Techniques

**1. Database Optimization**
```typescript
// Bad: N+1 query
const users = await prisma.user.findMany();
for (const user of users) {
  user.orders = await prisma.order.findMany({ where: { userId: user.id } });
}

// Good: Single query with include
const users = await prisma.user.findMany({
  include: { orders: true }
});
```

**2. Caching**
```typescript
@Injectable()
export class ProductService {
  async getById(id: string) {
    const cacheKey = `product:${id}`;
    
    // Try cache
    const cached = await this.redis.get(cacheKey);
    if (cached) return JSON.parse(cached);

    // Query DB
    const product = await this.productRepo.findById(id);
    
    // Cache for 1 hour
    await this.redis.set(cacheKey, JSON.stringify(product), 3600);
    
    return product;
  }
}
```

**3. Pagination**
```typescript
@Get()
async findAll(@Query() query: PaginationDto) {
  const { page = 1, limit = 10 } = query;
  
  const [items, total] = await Promise.all([
    this.prisma.product.findMany({
      skip: (page - 1) * limit,
      take: limit,
    }),
    this.prisma.product.count(),
  ]);

  return {
    items,
    meta: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit),
    },
  };
}
```

**4. Indexing**
```prisma
model User {
  id    String @id
  email String @unique // Indexed
  name  String

  @@index([email, name]) // Composite index
}
```

**✅ Checkpoint:**
- [ ] No N+1 queries
- [ ] Caching implemented
- [ ] Pagination working
- [ ] Indexes created

---

## 📚 SESSION 4.4: SECURITY BEST PRACTICES (90 min)

### Essential Security

**1. Input Validation**
```typescript
export class CreateUserDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @MinLength(8)
  @Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
  password: string;

  @IsString()
  @MinLength(2)
  @MaxLength(50)
  name: string;
}
```

**2. SQL Injection Prevention**
```typescript
// Bad: String concatenation
const users = await prisma.$queryRaw(`SELECT * FROM users WHERE email = '${email}'`);

// Good: Parameterized query
const users = await prisma.$queryRaw`SELECT * FROM users WHERE email = ${email}`;
```

**3. Rate Limiting**
```typescript
@Controller('auth')
@UseGuards(ThrottlerGuard)
export class AuthController {
  @Throttle(5, 60) // 5 requests per 60 seconds
  @Post('login')
  async login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }
}
```

**4. CORS Configuration**
```typescript
app.enableCors({
  origin: process.env.ALLOWED_ORIGINS.split(','),
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
});
```

**5. Helmet (Security Headers)**
```typescript
app.use(helmet());
```

**✅ Checkpoint:**
- [ ] All inputs validated
- [ ] SQL injection prevented
- [ ] Rate limiting active
- [ ] CORS configured
- [ ] Security headers set

---

## 🎯 FINAL PROJECT: Production-Ready Feature

### Requirements
Take your Day 3 ticket system and make it production-ready:

1. **CQRS Implementation**
   - Commands for state changes
   - Queries for reads
   - Separate handlers

2. **Async Processing**
   - Email notifications via queue
   - Report generation in background

3. **Performance**
   - Cache frequently accessed data
   - Optimize database queries
   - Add pagination

4. **Security**
   - Validate all inputs
   - Rate limit endpoints
   - Add security headers

5. **Monitoring**
   - Log all operations
   - Track performance metrics
   - Set up alerts

### Acceptance Criteria
- [ ] CQRS pattern implemented
- [ ] Background jobs working
- [ ] Response time <100ms
- [ ] All inputs validated
- [ ] Rate limiting active
- [ ] Comprehensive logging
- [ ] 85%+ test coverage

---

## 📝 DAY 4 RETROSPECTIVE

### What We Learned
- ✅ CQRS for scalability
- ✅ Async processing with queues
- ✅ Performance optimization
- ✅ Security best practices
- ✅ Production monitoring

### Key Takeaways
1. **Separate reads and writes** - CQRS improves performance
2. **Use queues for long tasks** - Keep API responsive
3. **Cache aggressively** - But invalidate correctly
4. **Validate everything** - Never trust input
5. **Monitor production** - Know what's happening

### Homework
1. Profile your application
2. Identify bottlenecks
3. Add caching where needed
4. Review security checklist

### Tomorrow Preview
**Day 5: Collaboration & Best Practices**
- Git workflow
- Code review
- Testing strategies
- Documentation
- DevOps practices

---

**Progress:** 80% Complete | **Next:** Collaboration
