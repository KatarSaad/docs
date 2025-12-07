# 📚 CONCEPTS LIBRARY
## Core Software Engineering Concepts Explained Simply

---

## 🏗️ ARCHITECTURE PATTERNS

### Clean Architecture
**Simple:** Separate business logic from technical details  
**Why:** Easy to test, maintain, and change  
**Example:** Domain layer doesn't know about database

### Layered Architecture
**Simple:** Organize code in horizontal layers  
**Why:** Clear separation of concerns  
**Layers:** Presentation → Application → Domain → Infrastructure

### Microservices
**Simple:** Split system into small, independent services  
**Why:** Scale independently, deploy separately  
**Trade-off:** More complex, network overhead

### Monorepo
**Simple:** All code in one repository  
**Why:** Easy code sharing, atomic changes  
**Tool:** PNPM workspaces

---

## 🎯 DESIGN PATTERNS

### Dependency Injection
**Simple:** Pass dependencies instead of creating them  
**Why:** Loose coupling, easy testing  
**Example:** Constructor injection in NestJS

### Repository Pattern
**Simple:** Abstract data access behind interface  
**Why:** Decouple domain from database  
**Example:** IUserRepository interface

### Factory Pattern
**Simple:** Create objects without specifying exact class  
**Why:** Encapsulate creation logic  
**Example:** Order.create() method

### Strategy Pattern
**Simple:** Define family of algorithms, make them interchangeable  
**Why:** Flexible behavior selection  
**Example:** Different payment processors

### Observer Pattern
**Simple:** Notify multiple objects when something changes  
**Why:** Loose coupling between components  
**Example:** Domain events

---

## 💾 DATA PATTERNS

### Aggregate
**Simple:** Cluster of objects treated as one unit  
**Why:** Maintain consistency, enforce rules  
**Example:** Order with OrderItems

### Entity
**Simple:** Object with unique identity  
**Why:** Track over time  
**Example:** User, Order

### Value Object
**Simple:** Object defined by its values, no identity  
**Why:** Immutable, comparable  
**Example:** Money, Address

### Domain Event
**Simple:** Something that happened in domain  
**Why:** Decouple components, enable reactions  
**Example:** OrderConfirmed event

---

## 🔐 SECURITY CONCEPTS

### Authentication
**Simple:** Verify who you are  
**How:** Username/password, JWT token  
**Example:** Login endpoint

### Authorization
**Simple:** Verify what you can do  
**How:** Roles, permissions  
**Example:** Admin-only endpoints

### RBAC (Role-Based Access Control)
**Simple:** Assign permissions to roles  
**Why:** Easier to manage than per-user  
**Example:** Admin, User, Moderator roles

### JWT (JSON Web Token)
**Simple:** Self-contained token with claims  
**Why:** Stateless authentication  
**Parts:** Header.Payload.Signature

---

## 🚀 PERFORMANCE CONCEPTS

### Caching
**Simple:** Store frequently accessed data in memory  
**Why:** Faster than database  
**Tool:** Redis

### Indexing
**Simple:** Database structure for fast lookups  
**Why:** Speed up queries  
**Trade-off:** Slower writes

### Pagination
**Simple:** Split large results into pages  
**Why:** Better performance, UX  
**Example:** Page 1 of 10

### N+1 Query Problem
**Simple:** One query + N queries in loop  
**Why Bad:** Very slow  
**Solution:** Use joins or includes

---

## 🧪 TESTING CONCEPTS

### Unit Test
**Simple:** Test single function in isolation  
**Why:** Fast, focused  
**Example:** Test OrderService.create()

### Integration Test
**Simple:** Test multiple components together  
**Why:** Verify they work together  
**Example:** Test API endpoint with database

### E2E Test
**Simple:** Test entire system from user perspective  
**Why:** Verify complete flows  
**Example:** Register → Login → Create Order

### Test Coverage
**Simple:** Percentage of code tested  
**Target:** 80%+  
**Tool:** Jest coverage report

### Mocking
**Simple:** Replace real dependencies with fake ones  
**Why:** Isolate code under test  
**Example:** Mock database in unit test

---

## 📦 PACKAGE CONCEPTS

### Monorepo
**Simple:** Multiple packages in one repo  
**Why:** Easy sharing, atomic changes  
**Tool:** PNPM workspaces

### Package
**Simple:** Reusable module  
**Why:** Don't repeat yourself  
**Example:** @creo/security

### Dependency
**Simple:** Package your code needs  
**Types:** dependencies, devDependencies, peerDependencies  
**Tool:** package.json

### Semantic Versioning
**Simple:** MAJOR.MINOR.PATCH  
**Rules:** Breaking.Feature.Fix  
**Example:** 1.2.3

---

## 🔄 PROCESS CONCEPTS

### CI/CD
**Simple:** Automate build, test, deploy  
**Why:** Catch issues early, deploy faster  
**Tools:** GitHub Actions, GitLab CI

### Code Review
**Simple:** Peer review before merge  
**Why:** Quality, knowledge sharing  
**Process:** PR → Review → Approve → Merge

### Git Flow
**Simple:** Branching strategy  
**Branches:** main, develop, feature/*, hotfix/*  
**Why:** Organized development

### Agile
**Simple:** Iterative development  
**Practices:** Sprints, standups, retrospectives  
**Why:** Adapt to change

---

## 🎓 PRINCIPLES

### SOLID
**S**ingle Responsibility - One reason to change  
**O**pen/Closed - Open for extension, closed for modification  
**L**iskov Substitution - Subtypes must be substitutable  
**I**nterface Segregation - Many specific interfaces  
**D**ependency Inversion - Depend on abstractions

### DRY (Don't Repeat Yourself)
**Simple:** Don't duplicate code  
**Why:** Easier to maintain  
**How:** Extract to function/class

### KISS (Keep It Simple, Stupid)
**Simple:** Simplest solution that works  
**Why:** Easier to understand, maintain  
**How:** Avoid over-engineering

### YAGNI (You Aren't Gonna Need It)
**Simple:** Don't build what you don't need now  
**Why:** Waste of time, adds complexity  
**How:** Build for today, not tomorrow

---

## 📊 METRICS

### Code Coverage
**What:** % of code executed by tests  
**Target:** 80%+  
**Tool:** Jest --coverage

### Cyclomatic Complexity
**What:** Number of paths through code  
**Target:** <10 per function  
**Tool:** ESLint complexity rule

### Technical Debt
**What:** Cost of shortcuts taken  
**Why Track:** Prevent accumulation  
**How:** Regular refactoring

### Performance Metrics
**Response Time:** How long request takes  
**Throughput:** Requests per second  
**Error Rate:** % of failed requests  
**Uptime:** % of time system is available

---

## 🛠️ TOOLS

### TypeScript
**What:** JavaScript with types  
**Why:** Catch errors at compile time  
**Benefit:** Better IDE support

### NestJS
**What:** Node.js framework  
**Why:** Structure, DI, decorators  
**Inspired By:** Angular

### Prisma
**What:** Database ORM  
**Why:** Type-safe queries  
**Features:** Migrations, client generation

### Jest
**What:** Testing framework  
**Why:** Fast, easy, popular  
**Features:** Mocking, coverage, snapshots

### Docker
**What:** Containerization platform  
**Why:** Consistent environments  
**Use:** Development, deployment

---

## 💡 BEST PRACTICES

### Naming
- Use descriptive names
- Be consistent
- Avoid abbreviations
- Use domain language

### Functions
- Do one thing
- Keep small (<20 lines)
- Few parameters (<3)
- No side effects

### Comments
- Explain "why", not "what"
- Update with code
- Avoid obvious comments
- Use for complex logic

### Error Handling
- Fail fast
- Provide context
- Log errors
- Handle gracefully

### Testing
- Test behavior, not implementation
- One assertion per test
- Clear test names
- Arrange-Act-Assert pattern

---

**Use this as quick reference when learning or mentoring!**
