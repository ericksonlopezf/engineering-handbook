# Engineering Handbook

[![CI](https://img.shields.io/github/actions/workflow/status/ericksonlopezf/engineering-handbook/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI)](https://github.com/ericksonlopezf/engineering-handbook/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

Architecture decisions, engineering principles, and operational runbooks for the `ericksonlopezf` technical ecosystem.

> This is not a general textbook. Every document here is grounded in code that exists in the repositories of this ecosystem. ADRs link to the files that implement their decisions. Runbooks were validated against real environments.

---

## Repositories in this Ecosystem

| Repository | Language | Role |
|---|---|---|
| [`dotnet-shared-kernel`](https://github.com/ericksonlopezf/dotnet-shared-kernel) | C# / .NET 10 | BaseEntity, Result<T>, ValueObject, Specification |
| [`dapper-extensions-pg`](https://github.com/ericksonlopezf/dapper-extensions-pg) | C# / .NET 10 | Dapper + PostgreSQL: bulk ops, pagination, transactions |
| [`testing-patterns-dotnet`](https://github.com/ericksonlopezf/testing-patterns-dotnet) | C# / .NET 10 | Unit, integration, mutation, architecture testing patterns |
| [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api) | C# / .NET 10 | Clean Architecture REST API template (consumes the above) |
| [`angular-enterprise-app`](https://github.com/ericksonlopezf/angular-enterprise-app) | TypeScript / Angular 22 | Enterprise SPA (JWT auth, CRUD, Signals) |
| [`postgresql-lab`](https://github.com/ericksonlopezf/postgresql-lab) | SQL / PostgreSQL 17 | Performance benchmarks, EXPLAIN ANALYZE experiments |
| [`engineering-handbook`](https://github.com/ericksonlopezf/engineering-handbook) | Markdown | This document |

---

## Architecture Decision Records (ADRs)

ADRs record **why** a technical decision was made, not just what was decided. Each ADR includes context, decision, consequences, and alternatives rejected.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](adrs/ADR-001-result-over-exceptions.md) | Use `Result<T>` over exceptions for business failures | ✅ Accepted |
| [ADR-002](adrs/ADR-002-dapper-over-efcore.md) | Use Dapper over Entity Framework Core | ✅ Accepted |
| [ADR-003](adrs/ADR-003-signals-over-ngrx.md) | Use Angular Signals over NgRx for state management | ✅ Accepted |
| [ADR-004](adrs/ADR-004-keyset-pagination.md) | Keyset (cursor) pagination over OFFSET | ✅ Accepted |
| [ADR-005](adrs/ADR-005-fluent-validation-pipeline.md) | FluentValidation in MediatR pipeline + domain invariants | ✅ Accepted |

---

## Principles

| Document | Summary |
|---|---|
| [Clean Architecture](principles/clean-architecture.md) | Layer diagram, dependency rule, DI wiring, common mistakes |
| [Testing Strategy](principles/testing-strategy.md) | Unit (NSubstitute) + Integration (Testcontainers) patterns, coverage targets |

---

## Patterns

Recurring implementation patterns used across the ecosystem:

| Pattern | Summary |
|---|---|
| [Result Pattern](patterns/README.md#result-pattern-error-handling) | `Result<T>` over exceptions for business failures |
| [UNNEST Bulk Operations](patterns/README.md#unnest-bulk-operations) | 10-30x faster inserts via PostgreSQL UNNEST |
| [Keyset Cursor Pagination](patterns/README.md#keyset-cursor-pagination) | O(log n) pagination at any depth |
| [Validation Pipeline](patterns/README.md#validation-pipeline-mediatr-behavior) | FluentValidation + MediatR automatic validation |
| [Angular Signals](patterns/README.md#angular-signals-state-management) | Signals over NgRx for single-domain SPAs |
| [Test Doubles Strategy](patterns/README.md#test-doubles-strategy) | Fake > Stub > Mock > Spy decision guide |

---

## Glossary

Domain-specific terms used across the ecosystem → [Full Glossary](glossary/README.md)

---

## Runbooks

| Runbook | When to use |
|---|---|
| [Local Development Setup](runbooks/local-dev-setup.md) | First-time setup of the full stack |

---

## Key Architectural Decisions at a Glance

### Error handling

All domain and application operations that can fail for **business reasons** return `Result<T>`. Exceptions are reserved for infrastructure failures. The Minimal API layer maps `Result` to HTTP status codes without `try/catch`:

```
Business failure → Result.IsFailure → 422 / 404 / 409 (determined by ErrorType)
Infrastructure failure → unhandled exception → ExceptionHandler middleware → 500
```

→ [ADR-001](adrs/ADR-001-result-over-exceptions.md)

### Data access

Dapper with explicit SQL over EF Core. High-throughput writes use PostgreSQL's `UNNEST` array operator for 15x faster bulk inserts. All queries are visible and optimizable.

→ [ADR-002](adrs/ADR-002-dapper-over-efcore.md) · [`dapper-extensions-pg`](https://github.com/ericksonlopezf/dapper-extensions-pg)

### Pagination

Keyset (cursor) pagination is O(log n) at any page depth. OFFSET degrades to 102ms at page 25k on a 500k-row table. Keyset stays at 0.31ms.

→ [ADR-004](adrs/ADR-004-keyset-pagination.md) · [`postgresql-lab/05-pagination`](https://github.com/ericksonlopezf/postgresql-lab)

### Frontend state

Angular 22 Signals (`signal`, `computed`) replace NgRx for single-domain SPAs. Zero additional bundle size. Same memoization semantics as NgRx selectors.

→ [ADR-003](adrs/ADR-003-signals-over-ngrx.md)

### Validation

Two-layer strategy: FluentValidation in MediatR pipeline (input contracts) + domain invariants via Result pattern. Handler never receives invalid input.

→ [ADR-005](adrs/ADR-005-fluent-validation-pipeline.md)

---

## Repository Dependency Graph

```
engineering-handbook  ← documents decisions made in all repos below
        │
        ├── dotnet-enterprise-api     ← uses:
        │       ├── dotnet-shared-kernel    (NuGet)
        │       └── dapper-extensions-pg   (NuGet)
        │
        ├── angular-enterprise-app    ← consumes dotnet-enterprise-api REST API
        │
        ├── postgresql-lab            ← benchmarks that informed ADR-002, ADR-004
        │
        ├── testing-patterns-dotnet   ← patterns applied in dotnet-enterprise-api tests
        │
        ├── dotnet-shared-kernel      ← foundational abstractions
        └── dapper-extensions-pg      ← PostgreSQL extensions
```

---

## How to add an ADR

1. Copy [`adrs/ADR-000-template.md`](adrs/ADR-000-template.md) to `adrs/ADR-NNN-short-title.md`
2. Fill in Context, Decision, Consequences, Alternatives Considered
3. Add a row to the ADR table in this README
4. Link to the implementation files in the relevant repositories

**Format requirements:**
- Status: `Proposed` → `Accepted` → `Deprecated` / `Superseded by ADR-NNN`
- Date: ISO 8601 (`YYYY-MM-DD`)
- Every decision must link to the code that implements it

---

## License

MIT © [Erickson López](https://github.com/ericksonlopezf)
