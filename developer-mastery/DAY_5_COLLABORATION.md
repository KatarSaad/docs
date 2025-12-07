# 🤝 DAY 5: COLLABORATION, COMMUNICATION & BEST PRACTICES

**Focus:** Work effectively in teams, ship quality code  
**Duration:** 8 hours  
**Outcome:** Complete software engineer ready to contribute

---

## 🎯 LEARNING OBJECTIVES

- ✅ Master Git workflow
- ✅ Conduct effective code reviews
- ✅ Write comprehensive tests
- ✅ Document code properly
- ✅ Deploy with confidence
- ✅ Mentor others

---

## 📚 SESSION 5.1: GIT WORKFLOW (90 min)

### Branch Strategy

```
main (production)
  ├── develop (integration)
  │   ├── feature/user-auth
  │   ├── feature/order-system
  │   └── bugfix/login-error
  └── hotfix/critical-bug
```

### Daily Workflow

**1. Start New Feature**
```bash
# Update develop
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/ticket-system

# Work on feature
# ... make changes ...

# Commit frequently
git add .
git commit -m "feat: add ticket creation"
```

**2. Keep Branch Updated**
```bash
# Rebase on develop regularly
git fetch origin
git rebase origin/develop

# Resolve conflicts if any
# ... fix conflicts ...
git add .
git rebase --continue
```

**3. Push and Create PR**
```bash
# Push to remote
git push origin feature/ticket-system

# Create PR on GitHub/GitLab
# - Clear title and description
# - Link to ticket/issue
# - Request reviewers
```

### Commit Message Convention

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**
```
feat(auth): add JWT authentication

Implement JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123

fix(order): prevent duplicate order creation

Add unique constraint on order number to prevent
race condition causing duplicate orders.

Fixes #456
```

**✅ Checkpoint:**
- [ ] Understand branch strategy
- [ ] Can create feature branch
- [ ] Write good commit messages
- [ ] Can rebase and resolve conflicts

---

## 📚 SESSION 5.2: CODE REVIEW (90 min)

### Review Checklist

**Functionality**
- [ ] Code does what it's supposed to
- [ ] Edge cases handled
- [ ] Error handling present
- [ ] No obvious bugs

**Design**
- [ ] Follows SOLID principles
- [ ] Appropriate design patterns
- [ ] No over-engineering
- [ ] Reusable where appropriate

**Complexity**
- [ ] Easy to understand
- [ ] Functions are small
- [ ] No deep nesting
- [ ] Clear variable names

**Tests**
- [ ] Tests included
- [ ] Tests pass
- [ ] Good coverage
- [ ] Tests are clear

**Documentation**
- [ ] Public APIs documented
- [ ] Complex logic explained
- [ ] README updated
- [ ] Breaking changes noted

### How to Review

**1. Understand Context**
- Read ticket/issue
- Understand requirements
- Check related code

**2. Review Code**
- Start with tests
- Read main logic
- Check edge cases
- Look for patterns

**3. Provide Feedback**
```
# Good feedback
"Consider extracting this logic into a separate function 
for better testability. Something like:

function validateOrder(order) {
  // validation logic
}

This would make it easier to test and reuse."

# Bad feedback
"This is wrong. Fix it."
```

**4. Approve or Request Changes**
- Approve if good to go
- Request changes if issues
- Comment if questions

### Receiving Feedback

**Do:**
- ✅ Thank reviewer
- ✅ Ask questions if unclear
- ✅ Make requested changes
- ✅ Learn from feedback

**Don't:**
- ❌ Take it personally
- ❌ Argue defensively
- ❌ Ignore feedback
- ❌ Make changes without understanding

**✅ Checkpoint:**
- [ ] Can review code effectively
- [ ] Provide constructive feedback
- [ ] Handle feedback professionally
- [ ] Understand review process

---

## 📚 SESSION 5.3: TESTING STRATEGIES (90 min)

### Test Pyramid

```
        /\
       /E2E\      Few, slow, expensive
      /------\
     /  INT   \   Some, medium speed
    /----------\
   /   UNIT     \ Many, fast, cheap
  /--------------\
```

### Unit Tests

**What:** Test single function/class in isolation  
**When:** Always  
**Coverage:** 80%+

```typescript
describe('OrderService', () => {
  let service: OrderService;
  let repo: jest.Mocked<OrderRepository>;

  beforeEach(() => {
    repo = {
      findById: jest.fn(),
      save: jest.fn(),
    } as any;

    service = new OrderService(repo);
  });

  describe('confirmOrder', () => {
    it('should confirm pending order', async () => {
      const order = Order.create('customer-1');
      order.addItem('product-1', 2, Money.create(10));
      repo.findById.mockResolvedValue(order);

      await service.confirmOrder('order-1');

      expect(order.status).toBe(OrderStatus.CONFIRMED);
      expect(repo.save).toHaveBeenCalledWith(order);
    });

    it('should throw if order not found', async () => {
      repo.findById.mockResolvedValue(null);

      await expect(service.confirmOrder('order-1'))
        .rejects.toThrow('Order not found');
    });

    it('should throw if order already confirmed', async () => {
      const order = Order.create('customer-1');
      order.confirm();
      repo.findById.mockResolvedValue(order);

      await expect(service.confirmOrder('order-1'))
        .rejects.toThrow('Order already confirmed');
    });
  });
});
```

### Integration Tests

**What:** Test multiple components together  
**When:** For critical flows  
**Coverage:** Key scenarios

```typescript
describe('OrderController (integration)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [OrderModule, DatabaseModule],
    }).compile();

    app = module.createNestApplication();
    await app.init();
  });

  it('should create and confirm order', async () => {
    // Create order
    const createResponse = await request(app.getHttpServer())
      .post('/orders')
      .send({
        customerId: 'customer-1',
        items: [
          { productId: 'product-1', quantity: 2, price: 10 }
        ]
      })
      .expect(201);

    const orderId = createResponse.body.orderId;

    // Confirm order
    await request(app.getHttpServer())
      .post(`/orders/${orderId}/confirm`)
      .expect(200);

    // Verify order confirmed
    const getResponse = await request(app.getHttpServer())
      .get(`/orders/${orderId}`)
      .expect(200);

    expect(getResponse.body.status).toBe('CONFIRMED');
  });
});
```

### E2E Tests

**What:** Test entire system from user perspective  
**When:** For critical user journeys  
**Coverage:** Happy paths

```typescript
describe('Order Flow (E2E)', () => {
  it('complete order flow', async () => {
    // 1. Register user
    const registerResponse = await request(app.getHttpServer())
      .post('/auth/register')
      .send({ email: 'test@test.com', password: 'Password123!' });

    const token = registerResponse.body.access_token;

    // 2. Create order
    const orderResponse = await request(app.getHttpServer())
      .post('/orders')
      .set('Authorization', `Bearer ${token}`)
      .send({ items: [{ productId: 'p1', quantity: 1, price: 10 }] });

    const orderId = orderResponse.body.orderId;

    // 3. Confirm order
    await request(app.getHttpServer())
      .post(`/orders/${orderId}/confirm`)
      .set('Authorization', `Bearer ${token}`)
      .expect(200);

    // 4. Verify order in list
    const listResponse = await request(app.getHttpServer())
      .get('/orders')
      .set('Authorization', `Bearer ${token}`);

    expect(listResponse.body.items).toHaveLength(1);
    expect(listResponse.body.items[0].status).toBe('CONFIRMED');
  });
});
```

**✅ Checkpoint:**
- [ ] Understand test types
- [ ] Can write unit tests
- [ ] Can write integration tests
- [ ] Can write E2E tests
- [ ] Tests are maintainable

---

## 📚 SESSION 5.4: DOCUMENTATION (60 min)

### What to Document

**1. README.md**
```markdown
# Order Service

Handles order creation, confirmation, and management.

## Installation
\`\`\`bash
pnpm install
\`\`\`

## Usage
\`\`\`typescript
import { OrderService } from '@creo/order';

const service = new OrderService(orderRepo);
await service.createOrder(customerId, items);
\`\`\`

## API
- `createOrder(customerId, items)` - Create new order
- `confirmOrder(orderId)` - Confirm pending order
- `cancelOrder(orderId)` - Cancel order

## Testing
\`\`\`bash
pnpm test
\`\`\`
```

**2. API Documentation (Swagger)**
```typescript
@ApiTags('orders')
@Controller('orders')
export class OrderController {
  @Post()
  @ApiOperation({ summary: 'Create new order' })
  @ApiResponse({ status: 201, description: 'Order created' })
  @ApiResponse({ status: 400, description: 'Invalid input' })
  async create(@Body() dto: CreateOrderDto) {
    return this.orderService.create(dto);
  }
}
```

**3. Code Comments**
```typescript
/**
 * Confirms a pending order.
 * 
 * Business rules:
 * - Order must exist
 * - Order must be in PENDING status
 * - Order must have at least one item
 * 
 * @param orderId - The order ID to confirm
 * @throws OrderNotFoundException if order not found
 * @throws InvalidOrderStateException if order not pending
 * @returns Confirmed order
 */
async confirmOrder(orderId: string): Promise<Order> {
  // Implementation
}
```

**4. Architecture Decision Records (ADR)**
```markdown
# ADR 001: Use CQRS for Order System

## Status
Accepted

## Context
Order system has complex read requirements (reports, analytics)
and simple write requirements (create, update, cancel).

## Decision
Implement CQRS pattern with separate read and write models.

## Consequences
Positive:
- Optimized queries for reports
- Simpler write model
- Better scalability

Negative:
- Eventual consistency
- More complex architecture
- Need to maintain two models
```

**✅ Checkpoint:**
- [ ] README is clear
- [ ] APIs documented
- [ ] Complex logic explained
- [ ] Decisions recorded

---

## 🎯 FINAL PROJECT: Complete Feature

### Requirements
Take everything you've learned and:

1. **Implement Feature**
   - Use DDD patterns
   - Apply CQRS
   - Add caching
   - Secure endpoints

2. **Write Tests**
   - Unit tests (80%+ coverage)
   - Integration tests
   - E2E test for main flow

3. **Document**
   - Update README
   - Add API docs
   - Comment complex logic
   - Write ADR if needed

4. **Submit PR**
   - Good commit messages
   - Clear PR description
   - Request reviews
   - Address feedback

### Acceptance Criteria
- [ ] Feature works end-to-end
- [ ] All tests passing
- [ ] 80%+ test coverage
- [ ] Documentation complete
- [ ] PR approved by 2 reviewers
- [ ] No merge conflicts
- [ ] CI/CD passing

---

## 🎓 CERTIFICATION

### Final Assessment

**Technical Quiz (30 min)**
- Architecture questions
- Design patterns
- Best practices
- Security

**Code Review (30 min)**
- Review sample PR
- Provide feedback
- Identify issues
- Suggest improvements

**Presentation (15 min)**
- Present your final project
- Explain design decisions
- Demo functionality
- Answer questions

### Certificate Levels

**Foundation Developer**
- Completed all 5 days
- Passed technical quiz (80%+)
- Submitted working project
- Participated in reviews

**Professional Developer**
- Foundation + 2 months experience
- Shipped 5 features
- Reviewed 20 PRs
- Mentored 1 developer

**Expert Engineer**
- Professional + 6 months
- Designed 2 packages
- Led 3 features
- Conducted 2 trainings

---

## 📝 PROGRAM RETROSPECTIVE

### What We Learned
- ✅ System architecture
- ✅ Core packages
- ✅ Domain-driven design
- ✅ Advanced patterns
- ✅ Collaboration practices

### Key Takeaways
1. **Architecture matters** - Good structure enables growth
2. **Domain is king** - Business logic in domain layer
3. **Test everything** - Tests enable confidence
4. **Review all code** - Reviews improve quality
5. **Document decisions** - Future you will thank you

### Next Steps
1. Apply learnings to real projects
2. Mentor new developers
3. Contribute to open source
4. Keep learning
5. Share knowledge

---

## 🚀 CONTINUOUS LEARNING

### Monthly Goals
- [ ] Read 1 technical book
- [ ] Complete 1 online course
- [ ] Contribute to 1 open source project
- [ ] Write 1 blog post
- [ ] Mentor 1 developer

### Quarterly Goals
- [ ] Master new technology
- [ ] Speak at meetup
- [ ] Lead major feature
- [ ] Improve system performance
- [ ] Conduct training

### Annual Goals
- [ ] Become expert in domain
- [ ] Speak at conference
- [ ] Contribute significantly to open source
- [ ] Mentor multiple developers
- [ ] Shape engineering culture

---

**Congratulations! You're now a CREO-certified developer!** 🎉

**Remember:** The journey doesn't end here. Keep learning, keep building, keep improving.

**Now go build something amazing!** 🚀
