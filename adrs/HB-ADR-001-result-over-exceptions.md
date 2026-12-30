# HB-ADR-001: Result Pattern over Exceptions for Business Failures

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-001). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-07-15

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson Lopez |
| **Repos** | `dotnet-result`, `dotnet-enterprise-api` |

---

## Context

In .NET, the traditional approach to signaling business rule failures is throwing exceptions:

```csharp
// Traditional approach
public Product Create(string name, decimal price)
{
    if (string.IsNullOrWhiteSpace(name))
        throw new DomainException("Name is required");
    if (price <= 0)
        throw new DomainException("Price must be positive");
    // ...
}
```

Exceptions in .NET have significant costs:
- Stack unwinding allocates memory and costs ~1-5ms per throw
- Exceptions interrupt the normal flow and are hard to compose
- `catch` blocks in middleware become the only error handling path
- Unit tests require `Assert.Throws<>()` wrappers instead of asserting on return values
- Business failures (validation, not-found, conflict) are fundamentally different from system failures (null ref, network timeout) — they should not be modeled the same way

The question: **should we use exceptions or a return value to communicate business failures?**

---

## Decision

Use a **`Result<T>` and `Result` return type** from `EricksonLopez.Result` (`dotnet-result`) for all domain and application layer operations that can fail for business reasons.

Exceptions remain appropriate for **unexpected technical failures** (network errors, infrastructure bugs, null reference).

### The Rule

| Failure Type | Example | Mechanism |
|---|---|---|
| Business rule violation | "Price must be positive" | `Result.Failure(Error.Validation(...))` |
| Resource not found | "Product 123 does not exist" | `Result.Failure(Error.NotFound(...))` |
| Conflict | "SKU already taken" | `Result.Failure(Error.Conflict(...))` |
| Infrastructure failure | DB connection timeout | `throw` (unhandled → 500) |
| Programming error | NullReferenceException | `throw` (unhandled → 500) |

---

## Consequences

### Positive

**Domain layer:** Methods return `Result<Product>` instead of `Product`. Callers must explicitly handle both paths:

```csharp
// dotnet-enterprise-api — Product.Create
public static Result<Product> Create(string name, string description, decimal price, int stock)
{
    if (string.IsNullOrWhiteSpace(name))
        return Error.Validation("Product.NameRequired", "Name is required.");
    if (price <= 0)
        return Error.Validation("Product.InvalidPrice", "Price must be greater than zero.");

    var product = new Product(name, description, price, stock);
    product.RaiseDomainEvent(new ProductCreatedEvent(product.Id));
    return product;
}
```

**Application layer:** Handlers propagate failures without catching:

```csharp
public async Task<Result<Guid>> Handle(CreateProductCommand cmd, CancellationToken ct)
{
    var product = Product.Create(cmd.Name, cmd.Description, cmd.Price, cmd.InitialStock);
    if (product.IsFailure) return product.Error;  // propagate, no throw

    await _repo.AddAsync(product.Value, ct);
    await _uow.SaveChangesAsync(ct);
    return product.Value.Id;
}
```

**API layer:** Minimal API maps Result to HTTP without try/catch:

```csharp
var result = await sender.Send(command, ct);
return result.IsSuccess
    ? Results.CreatedAtRoute("GetProductById", new RouteValueDictionary { ["id"] = result.Value }, result.Value)
    : result.Error.Type switch
    {
        ErrorType.Validation => Results.ValidationProblem(BuildValidationErrors(result.Error)),
        ErrorType.NotFound => Results.NotFound(result.Error.Description),
        ErrorType.Conflict => Results.Conflict(result.Error.Description),
        _ => Results.Problem(result.Error.Description)
    };
```

**Unit tests:** Simple value assertions, no `Assert.Throws<>`:

```csharp
// Without Result pattern:
Assert.Throws<DomainException>(() => Product.Create("", "desc", 10m, 0));

// With Result pattern:
var result = Product.Create("", "desc", 10m, 0);
result.IsFailure.Should().BeTrue();
result.Error.Code.Should().Be("Product.NameRequired");
// 27/27 unit test cases (23 AST methods) in EnterpriseApi.Tests.Unit avoid business-rule exception assertions
```

### Negative

- Developers unfamiliar with Result pattern need onboarding
- Adds `IsSuccess`/`IsFailure` checks in every handler (but this is intentional — explicit error handling)
- Cannot use `await` directly on `Result` without extension methods

### Metrics from this ecosystem

- `ValidationPipelineBehavior` (`EricksonLopez.Mediator` + `EricksonLopez.Mediator.FluentValidation` / `EricksonLopez.Validation`) triggers validation BEFORE handlers
- Domain validation in aggregate roots catches business rule violations
- 0 business-rule `catch` blocks in the entire `dotnet-enterprise-api` codebase

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Exceptions everywhere | Performance cost; exceptions as flow control is an antipattern |
| `OneOf<T, Error>` | No standard library support; similar to Result but less idiomatic |
| `FluentValidation` only | Only validates DTO inputs, not domain invariants |
| `Try/catch in handlers` | Couples infrastructure failures with business failures |

---

## References

- Implementation: [`dotnet-result/src/EricksonLopez.Result/Result.cs`](https://github.com/ericksonlopezf/dotnet-result)
- Usage: [`dotnet-enterprise-api/src/EnterpriseApi.Application/Products/Commands/CreateProductHandler.cs`](https://github.com/ericksonlopezf/dotnet-enterprise-api)
- Vladimir Khorikov, "Functional Error Handling in C#" — the inspiration
