# ADR-005: FluentValidation in MediatR Pipeline over Domain-Only Validation

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson López |
| **Repos** | `dotnet-enterprise-api` |

---

## Context

In Clean Architecture, validation can happen at multiple layers:
1. **API layer**: DTO model binding attributes (`[Required]`, `[MaxLength]`)
2. **Application layer**: `IValidator<TRequest>` via FluentValidation
3. **Domain layer**: invariants inside aggregate constructors/factory methods

The question is: **which layers should validate what, and how should validation failures surface?**

---

## Decision

Use a **dual-layer validation strategy**:

1. **Domain layer validates business invariants** (via Result pattern — see ADR-001)
2. **Application layer validates command inputs** via `FluentValidation` running as a MediatR `IPipelineBehavior`

The `ValidationBehavior` runs **before** any handler executes. If validation fails, the handler is never called.

---

## Validation Ownership

| Rule | Layer | Mechanism | Example |
|---|---|---|---|
| Input format/length | Application | FluentValidation | Name max 200 chars, price > 0 |
| Business invariants | Domain | Result pattern | "Stock cannot go negative" |
| Cross-aggregate rules | Application | Handler logic | "SKU must be unique" (requires DB query) |
| Authorization | API | JWT middleware / guards | "Must be Admin role" |

**Principle:** domain validation enforces **invariants** (rules that must always hold). Application validation enforces **input contracts** (what a valid command looks like). These are distinct concerns.

---

## Implementation

### ValidationBehavior (MediatR Pipeline)

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        if (!_validators.Any()) return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
            throw new ValidationException(failures);  // → 422 Unprocessable Entity

        return await next();
    }
}
```

### Command Validator (co-located with handler)

```csharp
// In ProductCommands.cs — same file as command and handler
public sealed class CreateProductValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Product name is required.")
            .MaximumLength(200).WithMessage("Name cannot exceed 200 characters.");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero.");

        RuleFor(x => x.InitialStock)
            .GreaterThanOrEqualTo(0).WithMessage("Initial stock cannot be negative.");
    }
}
```

### Pipeline order

```
HTTP Request
    → JWT Middleware (auth)
    → Minimal API endpoint
    → MediatR.Send(command)
        → ValidationBehavior     ← input validation (FluentValidation)
        → LoggingBehavior        ← timing/correlation
        → Handler.Handle()
            → Product.Create()   ← domain invariants (Result pattern)
            → Repository
        ← Result<T>
    ← HTTP Response (204 / 422 / 201)
```

### Error mapping

```
ValidationException (from FluentValidation)  → 422 Unprocessable Entity (via ExceptionHandler middleware)
Result.IsFailure with ErrorType.Validation   → 422 (from endpoint mapping)
Result.IsFailure with ErrorType.NotFound     → 404
Result.IsFailure with ErrorType.Conflict     → 409
Unhandled exception                          → 500 (from ExceptionHandler)
```

---

## Why co-locate commands + validators + handlers?

The Vertical Slice pattern: each feature's command, validator, and handler live in one file. For the `CreateProduct` feature, everything is in `ProductCommands.cs`:

```
ProductCommands.cs
  ├── CreateProductCommand    (record)
  ├── CreateProductValidator  (FluentValidation)
  ├── CreateProductHandler    (IRequestHandler)
  ├── UpdateProductCommand
  ├── UpdateProductValidator
  └── UpdateProductHandler
```

Benefits: adding a new command requires editing one file, not 4 separate files across 4 folders.

---

## Consequences

### Positive
- Handlers never receive invalid input — no defensive nullchecks in handlers
- Validators are automatically discovered via `AddValidatorsFromAssembly`
- FluentValidation's fluent API supports complex rules (dependent rules, custom validators, async validation)
- ValidationException maps cleanly to 422 with field-level errors

### Negative
- Input validation (FluentValidation) and domain validation (Result) can overlap for simple rules
- Developers must decide: "is this an input rule or a domain invariant?"
  - Heuristic: if it requires DB access → Application layer. If it's a pure invariant of the aggregate → Domain layer.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Data Annotations (`[Required]`) | Cannot express complex rules; validation in model binding, not domain |
| Domain-only validation | Commands with malformed input reach handlers; wastes DB round-trips |
| Filter-based validation | Tighter coupling to controller layer; incompatible with Minimal APIs |
| Manual validation in each handler | Repetitive; easy to forget |

---

## References

- Implementation: [`dotnet-enterprise-api/src/EnterpriseApi.Application/Common/Behaviors/ValidationBehavior.cs`](https://github.com/ericksonlopezf/dotnet-enterprise-api)
- Validators: [`dotnet-enterprise-api/src/EnterpriseApi.Application/Products/Commands/ProductCommands.cs`](https://github.com/ericksonlopezf/dotnet-enterprise-api)
