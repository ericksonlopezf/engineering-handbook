# Glossary

Domain-specific terms used across the `ericksonlopezf` ecosystem. Each entry includes a definition and links to the implementation where applicable.

---

## A

### Aggregate

A cluster of domain objects treated as a single unit for data changes. Only the aggregate root is accessible from outside. In this ecosystem, `Product` ([dotnet-enterprise-api](https://github.com/ericksonlopezf/dotnet-enterprise-api)) and `Order` ([testing-patterns-dotnet](https://github.com/ericksonlopezf/testing-patterns-dotnet)) are aggregate roots.

---

## B

### Bulk Insert (UNNEST)

PostgreSQL-native strategy for inserting multiple rows in a single round-trip using typed arrays passed to the `UNNEST()` function. 10-30x faster than row-by-row inserts. Implemented in [`dotnet-dapper-extensions`](https://github.com/ericksonlopezf/dotnet-dapper-extensions) (`EricksonLopez.DapperExtensions.PostgreSql`).

→ [HB-ADR-002](../adrs/HB-ADR-002-dapper-over-efcore.md) · [Lab 03](https://github.com/ericksonlopezf/postgresql-lab/tree/main/03-bulk-operations)

---

## C

### Clean Architecture

Architectural pattern where dependencies point inward: `Domain ← Application ← Infrastructure ← Api`. The domain layer has zero external dependencies. Applied in [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api).

→ [Principle: Clean Architecture](../principles/clean-architecture.md)

### CQRS (Command Query Responsibility Segregation)

Pattern that separates read (Query) and write (Command) operations into distinct models. Implemented via `EricksonLopez.Mediator` in [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api).

### Correlation ID

A unique identifier propagated through all log entries for a single HTTP request. Enables tracing a request across all layers. Implemented via `RequestContextMiddleware` in [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api).

---

## D

### Domain Event

An event that signifies something important happened in the domain. Raised via `AggregateRoot<TId>.RaiseDomainEvent()` in [`dotnet-shared-kernel`](https://github.com/ericksonlopezf/dotnet-shared-kernel) and defined by `IDomainEvent` in [`dotnet-events`](https://github.com/ericksonlopezf/dotnet-events).

---

## E

### Entity

A domain object with a unique identity (`Id`) that persists through its lifecycle. Distinguished from Value Objects by identity-based (not structural) equality. Base class `Entity<TId>` provided by [`dotnet-shared-kernel`](https://github.com/ericksonlopezf/dotnet-shared-kernel).

---

## K

### Keyset Pagination (Cursor Pagination)

Pagination strategy using `WHERE (col, id) < ($cursor_col, $cursor_id)` instead of `OFFSET`. O(log n) at any page depth vs O(n) for OFFSET. Benchmarked in [`postgresql-lab/05-pagination`](https://github.com/ericksonlopezf/postgresql-lab/tree/main/05-pagination).

→ [HB-ADR-004](../adrs/HB-ADR-004-keyset-pagination.md)

---

## P

### PagedList\<T\>

Immutable paginated result container with metadata (`TotalCount`, `TotalPages`, `HasNextPage`, `HasPreviousPage`). Supports `Map()` projection without losing metadata. Provided by [`dotnet-pagination`](https://github.com/ericksonlopezf/dotnet-pagination).

### Pipeline Behavior

`EricksonLopez.Mediator` middleware (`IPipelineBehavior<TRequest, TResponse>`) that intercepts every request before it reaches the handler. Used for cross-cutting concerns like validation (`ValidationPipelineBehavior` via `EricksonLopez.Validation` / `EricksonLopez.Mediator.FluentValidation`).

→ [HB-ADR-005](../adrs/HB-ADR-005-fluent-validation-pipeline.md)

---

## R

### Result Pattern

Error handling approach that returns `Result<T>` instead of throwing exceptions for business failures. Enables explicit error propagation without `try/catch`. Supports `Map()` and `Bind()` for monadic chaining. Provided by [`dotnet-result`](https://github.com/ericksonlopezf/dotnet-result).

→ [HB-ADR-001](../adrs/HB-ADR-001-result-over-exceptions.md)

---

## S

### Signals (Angular)

Angular's built-in reactive primitive (`signal()`, `computed()`) that replaces NgRx for state management in single-domain SPAs. Zero additional bundle size. Used in [`angular-enterprise-app`](https://github.com/ericksonlopezf/angular-enterprise-app).

→ [HB-ADR-003](../adrs/HB-ADR-003-signals-over-ngrx.md)

### Specification Pattern

Encapsulates a business rule as a strongly-typed specification that can be composed with `&`, `|`, `!` operators. Supports both in-memory evaluation and SQL/Dapper translation. Provided by [`dotnet-specification`](https://github.com/ericksonlopezf/dotnet-specification).

---

## V

### Value Object

A domain object without identity — defined entirely by its attributes. Two value objects are equal if all their properties are equal (structural equality). Base class `ValueObject` provided by [`dotnet-value-objects`](https://github.com/ericksonlopezf/dotnet-value-objects). Example: `Money` in [`testing-patterns-dotnet`](https://github.com/ericksonlopezf/testing-patterns-dotnet).

### ValidationPipelineBehavior

`EricksonLopez.Mediator` pipeline behavior (`EricksonLopez.Validation` / `EricksonLopez.Mediator.FluentValidation`) that validates requests before every command handler and maps failures directly to `Result` (`422 Unprocessable Entity`) without control-flow exceptions.

→ [HB-ADR-005](../adrs/HB-ADR-005-fluent-validation-pipeline.md)
