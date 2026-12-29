# Clean Architecture in .NET

This document explains Clean Architecture as implemented in `dotnet-enterprise-api`. It focuses on the **why** behind each architectural decision rather than repeating the general theory.

---

## Layer Diagram

```
┌──────────────────────────────────────────┐
│                 API Layer                │  ← HTTP concerns only
│   Minimal APIs · Middleware · DI wiring  │
└─────────────────┬────────────────────────┘
                  │ calls
┌─────────────────▼────────────────────────┐
│             Application Layer            │  ← Use cases (CQRS handlers)
│  Commands · Queries · Validators · IRepo │
└─────────┬──────────────┬─────────────────┘
          │ implements   │ depends on
          │              │ (interfaces only)
┌─────────▼──────────┐  ┌▼────────────────────┐
│   Domain Layer     │  │ Infrastructure Layer │  ← I/O details
│ Entities · Events  │  │ Dapper · JWT · HTTP  │
│ Value Objects      │  │ Repository impls     │
│ Result<T>          │  └──────────────────────┘
└────────────────────┘
```

**Dependency rule:** Dependencies point INWARD. Infrastructure knows about Application. Application knows about Domain. Domain knows about nothing.

---

## Why Each Layer Exists

### Domain Layer

**Contains:** Aggregates, entities, value objects, domain events, and the `Result<T>` type.

**Does NOT contain:** database queries, HTTP types, or any infrastructure reference.

**Key invariant:** `Product.Create()` returns `Result<Product>` — it can never fail silently, and it never talks to a database.

```
dotnet-enterprise-api/src/EnterpriseApi.Domain/
└── Products/
    ├── Product.cs          ← Aggregate root
    └── ProductCreatedEvent.cs
```

### Application Layer

**Contains:** `EricksonLopez.Mediator` commands, queries, validators (`EricksonLopez.Validation` / FluentValidation), pipeline behaviors, and **interfaces** (`IProductRepository`, `IJwtTokenService`, `ICurrentUser`).

**Does NOT contain:** EF Core, Dapper, HttpClient, or any I/O.

The Application layer defines **what** the infrastructure must do (the interface contract) but does not know **how** it's implemented. This is the Dependency Inversion Principle.

```
EnterpriseApi.Application/
├── Common/
│   └── Interfaces/                    ← contracts that Infrastructure implements
│       ├── ICurrentUser.cs
│       ├── IJwtTokenService.cs
│       └── IProductRepository.cs
└── Products/
    ├── Commands/                      ← one top-level type per .cs file (Count == 1)
    │   ├── CreateProductCommand.cs
    │   ├── CreateProductValidator.cs
    │   └── CreateProductHandler.cs
    └── Queries/
        ├── GetProductByIdQuery.cs
        ├── GetProductByIdHandler.cs
        └── ProductDto.cs
```

### Infrastructure Layer

**Contains:** Dapper repositories, JWT service, connection factory, external HTTP clients.

**Key pattern:** Implements the interfaces defined by Application. The Application project references Infrastructure **only through the interface** — the actual type is registered in the DI container at startup.

```csharp
// Application layer (interface)
public interface IProductRepository
{
    Task<PagedList<Product>> QueryPagedAsync(ProductQuery query, CancellationToken ct);
    Task AddAsync(Product product, CancellationToken ct);
}

// Infrastructure layer (implementation — Application doesn't know this exists)
public sealed class ProductRepository : IProductRepository
{
    // uses Dapper, NpgsqlConnection, EricksonLopez.DapperExtensions.PostgreSql
}
```

### API Layer

**Contains:** Minimal API endpoint registration, middleware, DI wiring (`ServiceCollectionExtensions`), and `Program.cs`.

**Does NOT contain:** business logic. Endpoints call `ISender.Send(command)` and map `Result<T>` to HTTP status codes.

---

## Dependency Injection Wiring

```csharp
// Program.cs
builder.Services
    .AddApplication()      // EricksonLopez.Mediator, EricksonLopez.Validation, behaviors
    .AddInfrastructure(config) // Dapper, repositories, JWT
    .AddAuth(config)       // JWT Bearer
    .AddSerilog(config);   // structured logging
```

Each `Add*` extension is defined in `ServiceCollectionExtensions.cs` in the appropriate layer's project. Infrastructure wires its own implementations.

---

## Testing Strategy

| Test type | Project | What's tested |
|---|---|---|
| Unit | `Tests.Unit` | Domain aggregates + Application handlers (NSubstitute mocks) |
| Integration | `Tests.Integration` | Full HTTP pipeline + real PostgreSQL (Testcontainers) |

Domain and Application layers have zero infrastructure dependencies → unit tests run without a database.

---

## Common Mistakes to Avoid

| Mistake | Impact |
|---|---|
| Calling Dapper from a handler | Couples Application to Infrastructure — breaks DI |
| Returning `Product` from `IProductRepository` (EF navigation) | Leaks ORM into domain |
| Throwing exceptions in domain methods | Skips Result pattern — inconsistent error handling |
| Putting business logic in the API layer | Cannot test without HTTP; cannot reuse |
| Fat constructors in domain entities | Hard to test; use factory methods (`Product.Create`) |
