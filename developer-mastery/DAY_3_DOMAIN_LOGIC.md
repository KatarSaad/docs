# 🏛️ DAY 3: DOMAIN-DRIVEN DESIGN & BUSINESS LOGIC

**Focus:** Model business domain correctly for maintainable systems  
**Duration:** 8 hours  
**Outcome:** Build complete domain module with DDD patterns

---

## 🎯 LEARNING OBJECTIVES

- ✅ Understand DDD principles
- ✅ Design aggregates correctly
- ✅ Implement entities and value objects
- ✅ Handle domain events
- ✅ Write business logic
- ✅ Test domain layer

---

## 📚 SESSION 3.1: DDD FUNDAMENTALS (60 min)

### Core Concepts

**1. Ubiquitous Language**
- Use business terms in code
- Same language everywhere
- Reduces translation errors

**2. Bounded Context**
- Clear boundaries between domains
- Each context has own model
- Prevents model pollution

**3. Aggregates**
- Cluster of related objects
- Single entry point (root)
- Consistency boundary

**4. Entities**
- Has unique identity
- Mutable
- Tracked over time

**5. Value Objects**
- No identity
- Immutable
- Compared by value

### Example: Order Domain

```
Order (Aggregate Root)
├── OrderId (Value Object)
├── CustomerId (Value Object)
├── OrderItems (Entities)
│   ├── ProductId
│   ├── Quantity
│   └── Price
├── ShippingAddress (Value Object)
├── OrderStatus (Value Object)
└── TotalAmount (Value Object)
```

---

## 📚 SESSION 3.2: AGGREGATES & ENTITIES (90 min)

### Hands-on: Build Order Aggregate

**Step 1: Value Objects**
```typescript
// order-id.vo.ts
export class OrderId {
  private constructor(private readonly value: string) {}

  static create(): OrderId {
    return new OrderId(uuid());
  }

  static from(value: string): OrderId {
    if (!value) throw new Error('OrderId cannot be empty');
    return new OrderId(value);
  }

  toString(): string {
    return this.value;
  }

  equals(other: OrderId): boolean {
    return this.value === other.value;
  }
}

// money.vo.ts
export class Money {
  private constructor(
    private readonly amount: number,
    private readonly currency: string
  ) {}

  static create(amount: number, currency = 'USD'): Money {
    if (amount < 0) throw new Error('Amount cannot be negative');
    return new Money(amount, currency);
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add different currencies');
    }
    return new Money(this.amount + other.amount, this.currency);
  }

  getAmount(): number {
    return this.amount;
  }
}
```

**Step 2: Entity**
```typescript
// order-item.entity.ts
export class OrderItem {
  constructor(
    private readonly id: string,
    private readonly productId: string,
    private quantity: number,
    private readonly price: Money,
  ) {}

  updateQuantity(newQuantity: number): void {
    if (newQuantity < 1) {
      throw new Error('Quantity must be at least 1');
    }
    this.quantity = newQuantity;
  }

  getTotal(): Money {
    return Money.create(this.price.getAmount() * this.quantity);
  }
}
```

**Step 3: Aggregate Root**
```typescript
// order.aggregate.ts
export class Order {
  private items: OrderItem[] = [];
  private status: OrderStatus;

  constructor(
    private readonly id: OrderId,
    private readonly customerId: string,
  ) {
    this.status = OrderStatus.PENDING;
  }

  addItem(productId: string, quantity: number, price: Money): void {
    // Business rule: Cannot add items to confirmed order
    if (this.status !== OrderStatus.PENDING) {
      throw new Error('Cannot modify confirmed order');
    }

    const item = new OrderItem(uuid(), productId, quantity, price);
    this.items.push(item);
  }

  removeItem(itemId: string): void {
    if (this.status !== OrderStatus.PENDING) {
      throw new Error('Cannot modify confirmed order');
    }

    this.items = this.items.filter(item => item.id !== itemId);
  }

  confirm(): void {
    // Business rule: Order must have items
    if (this.items.length === 0) {
      throw new Error('Cannot confirm empty order');
    }

    // Business rule: Order must be pending
    if (this.status !== OrderStatus.PENDING) {
      throw new Error('Order already confirmed');
    }

    this.status = OrderStatus.CONFIRMED;
  }

  getTotal(): Money {
    return this.items.reduce(
      (total, item) => total.add(item.getTotal()),
      Money.create(0)
    );
  }
}
```

**✅ Checkpoint:**
- [ ] Value objects immutable
- [ ] Entities have identity
- [ ] Aggregate enforces rules
- [ ] Business logic in domain

---

## 📚 SESSION 3.3: DOMAIN EVENTS (60 min)

### Concept: Domain Events

**What:** Things that happened in domain  
**Why:** Decouple aggregates, enable reactions  
**When:** After state change

### Hands-on: Add Events

```typescript
// order-confirmed.event.ts
export class OrderConfirmedEvent {
  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly total: number,
    public readonly occurredAt: Date,
  ) {}
}

// order.aggregate.ts (updated)
export class Order {
  private events: DomainEvent[] = [];

  confirm(): void {
    // ... validation logic ...

    this.status = OrderStatus.CONFIRMED;

    // Raise domain event
    this.events.push(
      new OrderConfirmedEvent(
        this.id.toString(),
        this.customerId,
        this.getTotal().getAmount(),
        new Date(),
      )
    );
  }

  getEvents(): DomainEvent[] {
    return [...this.events];
  }

  clearEvents(): void {
    this.events = [];
  }
}

// order.service.ts
@Injectable()
export class OrderService {
  constructor(
    private orderRepo: OrderRepository,
    private eventBus: EventBus,
  ) {}

  async confirmOrder(orderId: string): Promise<void> {
    const order = await this.orderRepo.findById(orderId);
    
    order.confirm();
    
    await this.orderRepo.save(order);
    
    // Publish events
    for (const event of order.getEvents()) {
      await this.eventBus.publish(event);
    }
    
    order.clearEvents();
  }
}
```

**✅ Checkpoint:**
- [ ] Events raised on state change
- [ ] Events published after save
- [ ] Events cleared after publish
- [ ] Handlers can react to events

---

## 📚 SESSION 3.4: REPOSITORY PATTERN (60 min)

### Concept: Repository

**What:** Abstraction over data access  
**Why:** Decouple domain from infrastructure  
**How:** Interface in domain, implementation in infrastructure

### Hands-on: Order Repository

```typescript
// order.repository.interface.ts (in domain layer)
export interface IOrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  findByCustomer(customerId: string): Promise<Order[]>;
  save(order: Order): Promise<void>;
  delete(id: OrderId): Promise<void>;
}

// order.repository.ts (in infrastructure layer)
@Injectable()
export class OrderRepository implements IOrderRepository {
  constructor(private prisma: PrismaService) {}

  async findById(id: OrderId): Promise<Order | null> {
    const data = await this.prisma.order.findUnique({
      where: { id: id.toString() },
      include: { items: true },
    });

    if (!data) return null;

    return this.toDomain(data);
  }

  async save(order: Order): Promise<void> {
    const data = this.toPersistence(order);
    
    await this.prisma.order.upsert({
      where: { id: data.id },
      create: data,
      update: data,
    });
  }

  private toDomain(data: any): Order {
    // Map database model to domain model
    const order = new Order(
      OrderId.from(data.id),
      data.customerId,
    );
    // ... map items, status, etc.
    return order;
  }

  private toPersistence(order: Order): any {
    // Map domain model to database model
    return {
      id: order.id.toString(),
      customerId: order.customerId,
      // ... map other fields
    };
  }
}
```

**✅ Checkpoint:**
- [ ] Interface in domain layer
- [ ] Implementation in infrastructure
- [ ] Mapping between models
- [ ] Domain stays pure

---

## 🎯 FINAL PROJECT: Build Ticket System

### Requirements
Build ticket management system with:
1. Ticket aggregate (title, description, status, priority)
2. Comment entity
3. Status value object (OPEN, IN_PROGRESS, CLOSED)
4. Priority value object (LOW, MEDIUM, HIGH)
5. Domain events (TicketCreated, TicketAssigned, TicketClosed)
6. Repository pattern
7. Business rules enforcement
8. Comprehensive tests

### Business Rules
- Ticket must have title and description
- Only open tickets can be assigned
- Only assigned tickets can be closed
- Comments can only be added to open/in-progress tickets
- Priority can only be changed by admin

### Acceptance Criteria
- [ ] All value objects immutable
- [ ] Aggregate enforces all rules
- [ ] Events raised on state changes
- [ ] Repository abstracts persistence
- [ ] 90%+ test coverage
- [ ] No business logic in infrastructure

---

## 📝 DAY 3 RETROSPECTIVE

### What We Learned
- ✅ DDD principles and patterns
- ✅ Aggregate design
- ✅ Value objects vs entities
- ✅ Domain events
- ✅ Repository pattern
- ✅ Business logic placement

### Key Takeaways
1. **Domain is king** - Business logic belongs in domain
2. **Aggregates protect invariants** - Enforce rules at boundary
3. **Value objects are powerful** - Use them liberally
4. **Events enable decoupling** - React to changes
5. **Repository abstracts data** - Domain stays pure

### Homework
1. Read "Domain-Driven Design" by Eric Evans
2. Refactor existing code to use DDD
3. Identify aggregates in your domain
4. Design value objects for common concepts

### Tomorrow Preview
**Day 4: Advanced Patterns**
- CQRS and event sourcing
- Microservices patterns
- Performance optimization
- Scalability strategies

---

**Progress:** 60% Complete | **Next:** Advanced Patterns
