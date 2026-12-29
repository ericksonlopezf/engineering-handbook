# CLEAN ARCHITECTURE HANDBOOK & DEPENDENCY RULEBOOK

> **Authority:** Clean Architecture Directives for .NET 10 / C# 14  
> **Status:** RATIFIED & ENFORCED across all applications and bounded contexts  

---

## 1. Architectural Blueprint & Dependency Rule

Clean Architecture in the EricksonLopez ecosystem strictly enforces the **Unidirectional Dependency Flow**:

```
Presentation / API (Minimal APIs, Controllers, Filters, Middlewares)
        │
        ▼
Application (Commands, Queries, Handlers, Pipelines, DTOs, Mappings)
        │
        ▼
Domain (Entities, Aggregates, Value Objects, Domain Events, Invariants)
        ▲
        │
Infrastructure (Dapper Repositories, Database Contexts, Outbox Publisher, External Adapters)
```

### The Inviolable Dependency Axioms
1. **The Domain Layer depends on NOTHING.** It references only the BCL and Tier 0/1 foundational primitives (`EricksonLopez.Result`, `EricksonLopez.SharedKernel`, `EricksonLopez.DomainPrimitives`).
2. **The Application Layer depends ONLY on Domain.** It defines abstract port interfaces (`IRepository`, `IUnitOfWork`, `IOutbox`) and application use cases. It has ZERO knowledge of Dapper, PostgreSQL, HTTP, or ASP.NET.
3. **The Infrastructure Layer implements Application contracts.** It depends on Application and Domain to satisfy data persistence, external HTTP clients, hardware printing, and message brokers.
4. **The Presentation Layer orchestrates execution.** It depends on Application and Infrastructure (composition root) to bind HTTP endpoints, execute Mediator pipelines, and map Result outcomes to HTTP responses.

---

## 2. Layer Responsibility Matrix

| Layer | Permitted Responsibilities | Prohibited Elements | Permitted Packages |
| :--- | :--- | :--- | :--- |
| **Domain** | Entities, Aggregate Roots, Value Objects, Strong IDs, Domain Events, Specifications, Invariants, Domain Services | Infrastructure, Dapper, SQL, ASP.NET, HTTP, JSON serialization attributes, ORMs, DI registrations | `EricksonLopez.SharedKernel`, `EricksonLopez.DomainPrimitives`, `EricksonLopez.ValueObjects`, `EricksonLopez.Specification` |
| **Application** | Commands, Queries, Handlers, DTOs, Mappings, Validation contracts, Saga state machines, Port interfaces | Direct SQL execution, DbConnection, Web framework handlers, concrete third-party SDKs | `EricksonLopez.Mediator`, `EricksonLopez.Validation`, `EricksonLopez.Mapper`, `EricksonLopez.Pagination`, `EricksonLopez.Processes` |
| **Infrastructure** | Dapper repositories, Unit of Work, SQL queries, UNNEST batching, Outbox store, Redis caching, HSM PKCS#11 | Business invariant validation, endpoint routing, Presentation formatting | `EricksonLopez.DapperExtensions`, `EricksonLopez.Transaction`, `EricksonLopez.Outbox`, `EricksonLopez.MultiTenancy.Dapper` |
| **Presentation** | Minimal API endpoints, Controllers, Middlewares, Auth filters, HTTP status mapping, Model binders | Domain logic, direct persistence queries, database connection creation | `EricksonLopez.Result.AspNetCore`, `EricksonLopez.Pagination.AspNetCore`, `EricksonLopez.Security.AspNetCore` |

---

## 3. Boundary Crossing & DTO Placement

### Rule EL-ARCH-001 — Domain Entity Leakage Prohibited
Domain entities and aggregate roots must NEVER be returned directly from API endpoints or accepted as request parameters.

### Classification
MANDATORY

### Code Example
```csharp
// CORRECT: Application layer maps Entity to Response DTO
public async ValueTask<Result<ProductResponseDto>> Handle(
    GetProductQuery query, 
    CancellationToken ct)
{
    var product = await _repository.GetByIdAsync(query.ProductId, ct);
    if (product is null)
        return Result<ProductResponseDto>.Failure(Error.NotFound("Product", query.ProductId.Value));

    // Compile-time source generated mapping
    return product.ToDto();
}
```

### Violation
```csharp
// FORBIDDEN: Returning aggregate root directly to HTTP client
app.MapGet("/products/{id}", async (Guid id, IProductRepository repo) => {
    var product = await repo.GetByIdAsync(id);
    return Results.Ok(product); // Leaks domain invariants and internal state
});
```

---

## 4. Composition Root Pattern

All dependency injection registrations occur strictly in the Presentation or Host layer. Neither Domain nor Application may reference Microsoft.Extensions.DependencyInjection unless providing standalone extension methods in designated `.DependencyInjection` packages.

```csharp
// Presentation / Program.cs
var builder = WebApplication.CreateBuilder(args);

// Register Application & Infrastructure via explicit extension methods
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructurePersistence(builder.Configuration);
builder.Services.AddEricksonLopezMediator();
builder.Services.AddEricksonLopezResilience();

var app = builder.Build();
```
