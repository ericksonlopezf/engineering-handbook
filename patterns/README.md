# Patterns

Recurring implementation patterns used across the `ericksonlopezf` ecosystem. Each pattern includes the rationale, implementation reference, and when to apply it.

---

## Result Pattern (Error Handling)

**Problem:** Exceptions for business failures make control flow invisible and force `try/catch` everywhere.

**Solution:** Return `Result<T>` from domain and application methods. Reserve exceptions for infrastructure failures only.

```
Business failure → Result.IsFailure → 422 / 404 / 409 (determined by ErrorType)
Infrastructure failure → unhandled exception → ExceptionHandler middleware → 500
```

**Implementation:**
- [`dotnet-shared-kernel`](https://github.com/ericksonlopezf/dotnet-shared-kernel) — `Result<T>`, `Error`, `ErrorType`
- [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api) — Domain methods + Minimal API error mapping

→ [ADR-001](../adrs/ADR-001-result-over-exceptions.md)

---

## UNNEST Bulk Operations

**Problem:** Inserting N rows with Dapper executes N separate INSERT statements. Multi-value `INSERT ... VALUES` is capped at ~65,535 parameters.

**Solution:** Use PostgreSQL's `UNNEST()` with typed arrays. One round-trip regardless of row count.

```sql
INSERT INTO products (id, name, price)
SELECT * FROM UNNEST(@Ids, @Names, @Prices)
```

**Performance:**
| Rows | Row-by-row | UNNEST | Speedup |
|---|---|---|---|
| 100 | ~15ms | ~3ms | 5x |
| 10,000 | ~1,300ms | ~45ms | 29x |

**Implementation:**
- [`dapper-extensions-pg`](https://github.com/ericksonlopezf/dapper-extensions-pg) — `BulkParameters<T>`, `BulkInsertAsync`, `BulkUpsertAsync`
- [`postgresql-lab/03-bulk-operations`](https://github.com/ericksonlopezf/postgresql-lab/tree/main/03-bulk-operations) — Benchmarks

→ [ADR-002](../adrs/ADR-002-dapper-over-efcore.md)

---

## Keyset Cursor Pagination

**Problem:** `OFFSET` pagination degrades linearly — page 25,000 on a 500k-row table takes 102ms.

**Solution:** Keyset pagination using a composite cursor `(created_at, id)`. Performance is O(log n) at any page depth.

```sql
SELECT ... FROM orders
WHERE (created_at, id) < ($cursor_created_at, $cursor_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**Performance:**
| Page depth | OFFSET | Keyset |
|---|---|---|
| Page 1 | 0.18ms | 0.31ms |
| Page 25,000 | 102ms | 0.31ms |

**Implementation:**
- [`postgresql-lab/05-pagination`](https://github.com/ericksonlopezf/postgresql-lab/tree/main/05-pagination) — Benchmarks
- [`dapper-extensions-pg`](https://github.com/ericksonlopezf/dapper-extensions-pg) — `QueryPagedAsync`

→ [ADR-004](../adrs/ADR-004-keyset-pagination.md)

---

## Validation Pipeline (MediatR Behavior)

**Problem:** Validators scattered across controllers/handlers. Easy to forget validation. Handlers process invalid data.

**Solution:** `IPipelineBehavior<TRequest, TResponse>` runs FluentValidation automatically before every handler. Handler never receives invalid input.

```
Request → ValidationBehavior → Handler → Response
              ↓ (if invalid)
          ValidationException → 422 Unprocessable Entity
```

**Two layers:**
1. **FluentValidation** — input contract validation (string length, required fields)
2. **Domain invariants** — business rule validation (via Result pattern)

**Implementation:**
- [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api) — `ValidationBehavior`, `AbstractValidator<T>` per command

→ [ADR-005](../adrs/ADR-005-fluent-validation-pipeline.md)

---

## Angular Signals State Management

**Problem:** NgRx adds significant complexity and bundle size for single-domain SPAs.

**Solution:** Angular's built-in `signal()` and `computed()` provide the same reactivity and memoization as NgRx selectors with zero additional dependencies.

```typescript
readonly user = signal<UserInfo | null>(null);
readonly isAuthenticated = computed(() => this._user() !== null);
readonly isAdmin = computed(() => this._user()?.roles.includes('Admin') ?? false);
```

**When to use Signals vs NgRx:**
- **Signals:** Single-domain SPA, component-local state, service-scoped state
- **NgRx:** Multi-team applications, complex cross-feature state interactions, time-travel debugging needed

**Implementation:**
- [`angular-enterprise-app`](https://github.com/ericksonlopezf/angular-enterprise-app) — `AuthService`, `ProductService`, `ToastService`

→ [ADR-003](../adrs/ADR-003-signals-over-ngrx.md)

---

## Test Doubles Strategy

**Problem:** Over-mocking creates brittle tests coupled to implementation details.

**Solution:** Use the right test double for the right purpose:

| Double | When to use | Example |
|---|---|---|
| **Fake** | Stateful dependencies (repositories) | `InMemoryOrderRepository` |
| **Stub** | Control indirect inputs | `IEmailService.Returns(true)` |
| **Mock** | Verify critical side-effects | `IEmailService.Received(1).SendAsync()` |
| **Spy** | Record calls for later assertion | Manual recording wrapper |

**Rule of thumb:** Prefer Fakes for stateful dependencies; reserve Mocks for observable side-effects.

**Implementation:**
- [`testing-patterns-dotnet/ch01-test-doubles`](https://github.com/ericksonlopezf/testing-patterns-dotnet/tree/main/chapters/ch01-test-doubles)

→ [Principle: Testing Strategy](../principles/testing-strategy.md)
