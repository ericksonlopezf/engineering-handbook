# ANTI-PATTERN CATALOG — EMPIRICAL REPOSITORY AUDIT

> **Authority:** Forensic Anti-Pattern Detection from Code Inspection  
> **Status:** STRICTLY PROHIBITED PATTERNS  

---

## 1. Catalog of Prohibited Anti-Patterns

### Anti-Pattern 1: Anemic Domain Model
- **Description:** Entities declared as mere data bags with public getters and setters, while business logic is scattered across service classes.
- **Why Harmful:** Violates object-oriented and DDD principles; allows invalid states to exist; destroys aggregate consistency boundaries.
- **Ecosystem Standard:** Rich Domain Model (`Entity<TId>`, `AggregateRoot<TId>`) with private setters and factory methods.

### Anti-Pattern 2: Exceptions as Business Control Flow
- **Description:** Throwing exceptions to signal validation failures, entity not found, or business rule collisions.
- **Why Harmful:** Catastrophic performance penalty (stack trace allocation, thread pausing); obscures the contract; unpredictable error propagation.
- **Ecosystem Standard:** Pure `Result<T>` and `Result` struct monads (`HB-ADR-001`, canonical `ADR-001`).

### Anti-Pattern 3: Adopting External MediatR
- **Description:** Referencing `MediatR` package instead of `EricksonLopez.Mediator`.
- **Why Harmful:** Incurs reflection overhead on every dispatch; allocates heap memory; violates Native AOT trimming requirements.
- **Ecosystem Standard:** Zero-allocation compile-time struct mediator `EricksonLopez.Mediator` (`HB-ADR-006`).

### Anti-Pattern 4: Generic Repository Abuse
- **Description:** Exposing generic `IRepository<T>` with `IQueryable<T>` or broad `GetAll()` methods.
- **Why Harmful:** Leaks database query capabilities into application layer; generates uncontrolled queries; breaks aggregate boundaries.
- **Ecosystem Standard:** Intentionally designed, task-specific application repository contracts.

### Anti-Pattern 5: God Aggregate
- **Description:** Lumping unrelated entities into a single massive aggregate root.
- **Why Harmful:** High lock contention, database deadlocks, complex invariant validation.
- **Ecosystem Standard:** Small, focused aggregates bounded by immediate transactional invariants.

### Anti-Pattern 6: Tenant Escape
- **Description:** Relying solely on application-level filtering (`WHERE tenant_id = @id`) without database RLS enforcement.
- **Why Harmful:** A single missed WHERE clause in a custom query exposes cross-tenant data.
- **Ecosystem Standard:** PostgreSQL Native RLS with mandatory `SET LOCAL app.current_tenant_id` (`is_local=true`).

### Anti-Pattern 7: Unsafe Dynamic SQL
- **Description:** Concatenating user inputs into SQL query strings.
- **Why Harmful:** Critical SQL Injection vulnerability.
- **Ecosystem Standard:** Strongly-typed parameterized Dapper queries.

### Anti-Pattern 8: Dropping CancellationTokens
- **Description:** Accepting a `CancellationToken` in a public method but failing to pass it to underlying async calls.
- **Why Harmful:** Prevents cancellation from propagating; leads to thread pool exhaustion and orphaned database connections.
- **Ecosystem Standard:** Mandatory token forwarding across all async calls.
