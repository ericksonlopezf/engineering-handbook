# HB-ADR-006: Ecosystem Anti-Overlap and Forbidden Abstractions

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-006). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-08-19

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-08-19 |
| **Deciders** | Principal Software Architect, Staff .NET Engineer |
| **Repos** | All `EricksonLopez.*` repositories |

---

## Context

During the ecosystem-wide architectural coherence audit across 14 repositories and 130+ packages, multiple proposals for new cross-cutting libraries were evaluated. Without strict boundary definitions, distributed library ecosystems suffer from "abstraction sprawl", reinventing standard runtime capabilities, introducing redundant layers, and creating competing type hierarchies.

To maintain a certified architectural health score (>95/100), clean separation of concerns, and Native AOT compatibility, the ecosystem requires an explicit, binding architectural policy regarding prohibited packages and anti-overlap governance.

---

## Decision

We will **explicitly forbid** redundant wrapper packages for **Logging (`EricksonLopez.Logging`)**, **Generic CRUD Repositories (`EricksonLopez.Repository`)**, external **MediatR**, external **AutoMapper**, and deprecated legacy shims (**`EricksonLopez.Mediator.Polly`**, **`EricksonLopez.Outbox.Inbox`**). Every ratified ecosystem capability has a single canonical owner following the **ONE CAPABILITY $\rightarrow$ ONE OWNER** rule.

---

## Reasoning & Capability Ownership Boundaries

### 1. Forbidden: `EricksonLopez.Logging`
* **Rationale:** The .NET ecosystem possesses an undisputed, universal industry standard: `Microsoft.Extensions.Logging.Abstractions`.
* **Policy:** All `EricksonLopez.*` libraries must consume `ILogger<T>` / `ILoggerFactory` from `Microsoft.Extensions.Logging.Abstractions` (with compile-time `[LoggerMessage]` source generation).

### 2. Canonical Owner: `EricksonLopez.Caching` (`ADR-050`)
* **Rationale:** `dotnet-caching` (`EricksonLopez.Caching` and `EricksonLopez.Caching.Redis`) wraps `Microsoft.Extensions.Caching.Hybrid` (`HybridCache`) with Result-aware helpers, stampede protection, tag invalidation, and mandatory multi-tenant prefix isolation (`tenant:{tenant_id}:{key}`).
* **Policy:** Applications use `EricksonLopez.Caching` or `HybridCache` directly rather than inventing local in-memory cache wrappers.

### 3. Canonical Owner: `EricksonLopez.Validation` (`ADR-048`)
* **Rationale:** `EricksonLopez.Validation` (hosted in `dotnet-mediator`) provides lightweight, zero-reflection, zero-FluentValidation-dependency contracts (`IValidator<TRequest>`, `ValidationResult`, `ValidationFailure`, `IValidationFailureFactory<TResponse>`), while `EricksonLopez.Mediator.FluentValidation` and `EricksonLopez.Result.FluentValidation` bridge FluentValidation without `MakeGenericType` reflection.
* **Policy:** Type-level invariants belong in `EricksonLopez.DomainPrimitives` and `EricksonLopez.ValueObjects`; pipeline input validation uses `EricksonLopez.Validation` / `EricksonLopez.Mediator.FluentValidation`.

### 4. Forbidden: `EricksonLopez.Repository` (Generic CRUD Repository)
* **Rationale:** Generic `IRepository<T>` abstractions lead to anemic domain models, hide query execution plans, and obscure database transactions.
* **Policy:** Persistence in Clean Architecture is solved through:
  * **Query Model:** `EricksonLopez.Specification` (composable, strongly-typed AST expressions).
  * **Command & Transaction Model:** `EricksonLopez.DapperExtensions` (`IUnitOfWork`, Savepoints, PostgreSQL `UNNEST` batching).

### 5. Segregated Owners: `EricksonLopez.Idempotency` vs `EricksonLopez.Inbox`
* **Rationale:** Request/command idempotency (`Idempotency-Key` leases, SHA-256 payload fingerprinting, HTTP/Mediator deduplication) is owned by `EricksonLopez.Idempotency` (`dotnet-idempotency`), whereas consumer-side event deduplication is owned by the separated `EricksonLopez.Inbox.*` family inside `dotnet-outbox` (replacing the retired `EricksonLopez.Outbox.Inbox*` package names).
* **Policy:** Never conflate command idempotency with broker consumer inbox deduplication, and never reintroduce `EricksonLopez.Mediator.Polly` (superseded by `EricksonLopez.Resilience.Mediator` per `dotnet-mediator/ADR-036`).

---

## Consequences

### Positive
- Prevents cognitive overload and fragmentation across the 343 Category A packable packages (27 public OSS libraries).
- Guarantees 100% interoperability with native .NET 10 runtime features and ASP.NET Core ecosystem standards.
- Preserves the "ONE CAPABILITY $\rightarrow$ ONE OWNER" golden rule across the technological platform.
- Eliminates redundant persistence tables and competing domain abstractions.

### Negative
- Developers cannot wrap Microsoft-provided logging or caching interfaces in custom proprietary signatures.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Unbounded `EricksonLopez.Logging` | Breaks zero-allocation and structured logging integration with Serilog / OpenTelemetry. |
| Generic `IRepository<TEntity, TKey>` | Promotes anemic architecture; superseded by `Specification` + `DapperExtensions.IUnitOfWork`. |
| External `MediatR` / `AutoMapper` | Runtime reflection breaks Native AOT trimming (`HB-ADR-009`). |
| Legacy `EricksonLopez.Mediator.Polly` | Superseded by `EricksonLopez.Resilience.Mediator` (`dotnet-mediator/ADR-036`). |

---

## References

- [ECOSYSTEM-MASTER-INVENTORY.md](../evidence/ECOSYSTEM-MASTER-INVENTORY.md)
- [Microsoft.Extensions.Caching.Hybrid (.NET 10)](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
- [Microsoft.Extensions.Logging.Abstractions](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging)
