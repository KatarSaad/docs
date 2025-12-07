# ⚡ QUICK REFERENCE
## One-Line Guide to Developer Mastery Program

---

## 📚 TRAINING DAYS

| Day | Focus | Key Topics | Outcome |
|-----|-------|------------|---------|
| **1** | Foundation | Architecture, monorepo, packages | Create first package |
| **2** | Core Packages | Database, cache, logging, auth | Build auth system |
| **3** | Domain Logic | DDD, aggregates, events | Model business domain |
| **4** | Advanced | CQRS, queues, performance, security | Production-ready feature |
| **5** | Collaboration | Git, code review, testing, docs | Complete engineer |

---

## 🎯 CORE CONCEPTS (One-Liners)

### Architecture
- **Clean Architecture** - Separate business logic from technical details
- **Layered Architecture** - Organize code in horizontal layers
- **Microservices** - Split system into small, independent services
- **Monorepo** - All code in one repository for easy sharing

### Design Patterns
- **Dependency Injection** - Pass dependencies instead of creating them
- **Repository Pattern** - Abstract data access behind interface
- **Factory Pattern** - Encapsulate object creation logic
- **Strategy Pattern** - Make algorithms interchangeable
- **Observer Pattern** - Notify multiple objects when something changes

### Domain-Driven Design
- **Aggregate** - Cluster of objects treated as one unit
- **Entity** - Object with unique identity
- **Value Object** - Object defined by values, immutable
- **Domain Event** - Something that happened in domain
- **Bounded Context** - Clear boundaries between domains

### Security
- **Authentication** - Verify who you are (login)
- **Authorization** - Verify what you can do (permissions)
- **RBAC** - Assign permissions to roles
- **JWT** - Self-contained token for stateless auth

### Performance
- **Caching** - Store frequently accessed data in memory
- **Indexing** - Database structure for fast lookups
- **Pagination** - Split large results into pages
- **N+1 Problem** - Avoid queries in loops, use joins

### Testing
- **Unit Test** - Test single function in isolation
- **Integration Test** - Test multiple components together
- **E2E Test** - Test entire system from user perspective
- **Mocking** - Replace real dependencies with fakes

---

## 🛠️ ESSENTIAL COMMANDS

### Git
```bash
git checkout -b feature/name    # Create feature branch
git add .                       # Stage changes
git commit -m "feat: message"   # Commit with convention
git rebase origin/develop       # Update branch
git push origin feature/name    # Push to remote
```

### PNPM
```bash
pnpm install                    # Install dependencies
pnpm build                      # Build all packages
pnpm test                       # Run all tests
pnpm dev                        # Start dev server
pnpm add package                # Add dependency
```

### Prisma
```bash
pnpm prisma generate            # Generate client
pnpm prisma migrate dev         # Create migration
pnpm prisma studio              # Open GUI
pnpm prisma db push             # Push schema
```

### Docker
```bash
docker-compose up -d            # Start services
docker-compose down             # Stop services
docker-compose logs -f          # View logs
docker ps                       # List containers
```

---

## 📦 CREO PACKAGES (Quick Reference)

### Foundation (3)
- **@creo/core** - Base classes, utilities, patterns
- **@creo/shared** - Shared types and constants
- **@creo/infrastructure** - Database, Prisma wrapper

### Security (2)
- **@creo/security** - JWT, RBAC, guards, decorators
- **@creo/audit** - Audit trails, compliance logging

### Communication (3)
- **@creo/notifications** - Multi-channel notifications
- **@creo/messaging** - Email, SMS services
- **@creo/http-client** - HTTP client with retry

### Data & Performance (3)
- **@creo/redis** - Caching, sessions
- **@creo/queue** - Background jobs (BullMQ)
- **@creo/file-storage** - File management

### Operations (4)
- **@creo/monitoring** - Metrics, health checks
- **@creo/logging** - Structured logging
- **@creo/health** - Health check endpoints
- **@creo/backup** - Backup management

### Enterprise (8)
- **@creo/feature-flags** - Feature toggles
- **@creo/action-limits** - Rate limiting
- **@creo/system-settings** - Dynamic configuration
- **@creo/search** - Search engine integration
- **@creo/i18n** - Internationalization
- **@creo/validation** - Input validation
- **@creo/events** - Event bus
- **@creo/config** - Configuration management

### Developer Tools (7)
- **@creo/swagger** - API documentation
- **@creo/testing** - Test utilities
- **@creo/als** - Async local storage
- Plus 4 more specialized tools

---

## 🎓 LEARNING PATH

### Week 1 - Foundation
- [ ] Complete Day 1 training
- [ ] Set up environment
- [ ] Create first package
- [ ] Write first test

### Month 1 - Core Skills
- [ ] Complete all 5 days
- [ ] Implement 3 features
- [ ] Write 100+ tests
- [ ] Review 10 PRs

### Quarter 1 - Advanced
- [ ] Design new package
- [ ] Lead feature development
- [ ] Optimize performance
- [ ] Mentor 1 developer

### Year 1 - Expert
- [ ] Architect new system
- [ ] Mentor 3 developers
- [ ] Speak at conference
- [ ] Contribute to open source

---

## ✅ DAILY CHECKLIST

### Morning
- [ ] Pull latest changes
- [ ] Review assigned PRs
- [ ] Plan day's work
- [ ] Attend standup

### During Work
- [ ] Write tests first
- [ ] Commit frequently
- [ ] Document as you go
- [ ] Ask questions

### Before Leaving
- [ ] Push your changes
- [ ] Update ticket status
- [ ] Review tomorrow's tasks
- [ ] Help teammates

---

## 🚨 COMMON MISTAKES

### Architecture
- ❌ Business logic in controllers
- ✅ Business logic in domain layer

### Database
- ❌ N+1 queries
- ✅ Use includes/joins

### Security
- ❌ Trust user input
- ✅ Validate everything

### Testing
- ❌ Test implementation details
- ✅ Test behavior

### Git
- ❌ Commit directly to main
- ✅ Use feature branches

---

## 💡 QUICK TIPS

### Code Quality
- Keep functions small (<20 lines)
- Use descriptive names
- Write tests first
- Review your own code first

### Performance
- Cache aggressively
- Index database columns
- Paginate large results
- Profile before optimizing

### Security
- Validate all inputs
- Use parameterized queries
- Implement rate limiting
- Log security events

### Collaboration
- Write clear commit messages
- Provide constructive feedback
- Ask for help early
- Share knowledge

---

## 📊 SUCCESS METRICS

### Individual
- Code quality score: Target 90+
- Test coverage: Target 80%+
- PR review quality: Target 4/5
- Response time: <24 hours

### Team
- Onboarding time: <2 weeks
- Feature velocity: Increasing
- Bug rate: Decreasing
- Knowledge sharing: Active

---

## 🔗 QUICK LINKS

### Documentation
- System Monorepo: `../system-monorepo/README.md`
- Package Docs: `../system-monorepo/docs/`
- Architecture: `../creo-documentation/`

### Training
- Day 1: `./DAY_1_FOUNDATION.md`
- Day 2: `./DAY_2_CORE_PACKAGES.md`
- Day 3: `./DAY_3_DOMAIN_LOGIC.md`
- Day 4: `./DAY_4_ADVANCED_PATTERNS.md`
- Day 5: `./DAY_5_COLLABORATION.md`

### Reference
- Concepts: `./CONCEPTS_LIBRARY.md`
- This Guide: `./QUICK_REFERENCE.md`
- Main README: `./README.md`

---

## 🎯 REMEMBER

**The Goal:** Become the best software engineer ever

**The Path:** Learn → Practice → Teach → Repeat

**The Mindset:** 
- Always be learning
- Always be improving
- Always be helping others

**Start today. Build daily. Never stop growing.** 🚀
