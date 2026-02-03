# Modular Monolith – Project Template

This repository is an **example template** of Modular Monolith architecture for .NET projects.  
It is **not a framework**, nor a closed solution, and **should not be used as a rigid boilerplate**.

The goal is to **demonstrate a modular organization within a single deployment unit**, with clear boundaries between modules while maintaining the operational simplicity of a monolith.

---

## 🎯 Template Objective

This template exists to:

- Demonstrate **module isolation and independence**
- Serve as **architectural reference** for scalable monoliths
- Support **gradual evolution** towards distributed systems if needed
- Facilitate **independent development** of business capabilities
- Avoid common monolithic pitfalls (tight coupling, shared database hell)
- Maintain **operational simplicity** of a single deployment

> ⚠️ **Important**  
> This repository **does not attempt to solve all scenarios** nor impose absolute rules.  
> Modular Monolith is a **pragmatic approach**, not a one-size-fits-all solution.

---

## 🧱 Project Structure

The solution is organized around **independent modules**, each representing a business capability.
```
src/
 ├── BuildingBlocks/
 │   ├── BuildingBlocks.Domain
 │   ├── BuildingBlocks.Application
 │   └── BuildingBlocks.Infrastructure
 └── Modules/
     ├── Company/
     │   ├── Company.Domain
     │   ├── Company.Application
     │   └── Company.Infrastructure
     └── Product/
         ├── Product.Domain
         ├── Product.Application
         └── Product.Infrastructure

tests/
 ├── ArchitectureTests/
 ├── ContractTests/
 └── EndToEnd/

infra/
 ├── kubernetes/
 ├── pipelines/
 └── terraform/
```

---

## 🧠 Architecture Overview

### 🔹 Modules

**Responsibility:**  
Each module represents a **bounded context** or business capability.

**Characteristics:**
- **Independent domain model** – Each module has its own entities, value objects, and business rules
- **Isolated data** – Modules should not directly access other modules' databases/tables
- **Clear boundaries** – Inter-module communication through well-defined contracts
- **Self-contained** – Each module has its own Domain, Application, and Infrastructure layers

**Module Structure:**
```
Module/
 ├── Module.Domain/       # Business entities, rules, interfaces
 ├── Module.Application/  # Use cases, services, DTOs
 └── Module.Infrastructure/ # Persistence, external integrations
```

> **Each module is a mini Clean Architecture** within the monolith.

---

### 🔹 BuildingBlocks

**Responsibility:**  
Provide **shared abstractions and utilities** used across modules.

**Contains:**
- Common domain patterns (Entity base classes, Value Objects)
- Shared interfaces (IRepository, IUnitOfWork)
- Cross-cutting concerns abstractions
- Infrastructure utilities
- Common application patterns

**Does NOT contain:**
- Business logic
- Module-specific code
- Concrete implementations that couple modules

> BuildingBlocks enables consistency without creating coupling.

---

### 🔹 Inter-Module Communication

Modules should communicate through:

1. **Events (Recommended)**
   - Asynchronous, loosely coupled
   - Publish-subscribe pattern
   - Enables eventual consistency

2. **Integration Contracts**
   - Well-defined interfaces
   - Minimal data exposure
   - Version-controlled APIs

3. **Shared Kernel (Carefully)**
   - Only for truly shared concepts
   - Immutable value objects
   - Common domain primitives

**Never:**
- Direct database access between modules
- Direct entity references across modules
- Shared mutable state

---

## 🧪 Testing Strategy

### **ArchitectureTests**
Enforce architectural rules:
- Module independence
- Dependency direction
- Layer isolation
- No circular dependencies

### **ContractTests**
Validate inter-module contracts:
- Message schemas
- API contracts
- Integration points

### **EndToEnd**
Full system validation:
- Complete user flows
- Cross-module scenarios
- System behavior

---

## 🔄 Dependency Flow
```
Module A → BuildingBlocks ← Module B
    ↓                          ↓
[Domain ← Application ← Infrastructure]
```

**Rules:**
- Modules depend only on BuildingBlocks, never on each other
- Each module follows Clean Architecture internally
- Communication flows through events or explicit contracts

---

## 🧩 When to Use Modular Monolith

This architecture is ideal when:

✅ **You want microservices benefits without the complexity**
- Clear boundaries between business capabilities
- Independent development and testing
- Future migration path to microservices

✅ **Your system has distinct business domains**
- Clear separation between contexts (e.g., Sales, Inventory, Billing)
- Different teams can own different modules
- Business capabilities evolve independently

✅ **Operational simplicity matters**
- Single deployment unit
- Simpler infrastructure
- Easier debugging and monitoring
- Lower operational costs

✅ **Team is growing but not huge**
- 5-50 developers
- Multiple feature teams
- Need coordination without chaos

---

## 🚫 When NOT to Use

Avoid this architecture when:

❌ **Your system is truly simple**
- Basic CRUD operations
- Single bounded context
- Small team (1-3 developers)
- Short-lived project

❌ **You need independent scaling**
- Different modules have drastically different load patterns
- Specific modules require different infrastructure
- True horizontal scaling is critical

❌ **You need independent deployments**
- Teams must deploy independently at any time
- Zero-downtime requirements for specific services
- Different release cycles are essential

❌ **Geographic distribution is required**
- Modules must run in different regions
- Latency requirements vary significantly
- Data sovereignty is a concern

> If microservices are truly necessary, start with them. If a traditional monolith works, use it.  
> Modular Monolith is the **middle ground**.

---

## ⚖️ Trade-offs

### **Advantages:**

✅ **Simpler Operations**
- Single deployment
- One database to manage
- Easier monitoring and debugging
- Lower infrastructure costs

✅ **Transaction Support**
- Cross-module ACID transactions possible
- No distributed transaction complexity
- Easier data consistency

✅ **Development Speed**
- Faster local development
- No network overhead between modules
- Easier refactoring across modules

✅ **Migration Path**
- Can evolve to microservices gradually
- Clear module boundaries make extraction easier
- Validate boundaries before distribution

### **Disadvantages:**

⚠️ **Scaling Limitations**
- Entire application scales together
- Can't scale individual modules independently
- Resource usage is shared

⚠️ **Deployment Coupling**
- All modules deploy together
- Deployment coordination required
- Rollback affects entire system

⚠️ **Technology Homogeneity**
- All modules use same tech stack
- Shared runtime and dependencies
- Harder to adopt new technologies per module

⚠️ **Requires Discipline**
- Easy to violate boundaries without enforcement
- Architecture tests are **mandatory**
- Team discipline is critical

---

## 🛡️ Architecture Governance

**How to maintain module boundaries:**

1. **Architecture Tests**
   - Automated checks for dependency violations
   - Enforce layer rules within modules
   - Prevent circular dependencies

2. **Code Reviews**
   - Check for cross-module direct references
   - Validate communication patterns
   - Ensure proper abstractions

3. **Module Ownership**
   - Clear team ownership per module
   - Document module responsibilities
   - Define integration contracts

4. **Shared Understanding**
   - Regular architecture reviews
   - Document design decisions
   - Communicate trade-offs

---

## 🔄 Evolution Path

### **From Modular Monolith to Microservices:**

When a module needs independent deployment:

1. **Already have clear boundaries** ✅
2. **Extract module to separate service**
3. **Replace in-process calls with HTTP/gRPC**
4. **Split database if needed**
5. **Deploy independently**

The modular structure makes this **significantly easier** than refactoring a traditional monolith.

---

## ⚙️ Adapt to Context

You don't need to:
- Start with all modules from day one
- Strictly separate databases from the beginning
- Follow exactly the naming conventions
- Implement all communication patterns upfront

Use this repository as:
- Guide for structuring growth
- Reference for module isolation
- Base for architectural discussions
- Starting point, not dogma

---

## 🧠 Philosophy

> "Modular Monolith gives you microservices' **structure** with monolith's **simplicity**."

The goal is:
- **Clear boundaries** without operational complexity
- **Module independence** without network overhead
- **Future flexibility** without premature distribution
- **Team scalability** without infrastructure chaos

---

## 📌 Final Notes

This template represents a **pragmatic approach** to building scalable systems in the .NET ecosystem.

**Key Principles:**
- Start simple, evolve intentionally
- Boundaries first, distribution later
- Optimize for change, not perfection
- Architecture serves the business, not the other way around

**Remember:**  
The best architecture is the one that **solves your current problems** while keeping **future options open**.

Not too simple to be unmaintainable.  
Not too complex to be impractical.

**Just modular enough.**
