# HB-ADR-005: Pre-Handler Validation Pipeline (`EricksonLopez.Validation` & `EricksonLopez.Mediator`) over Domain-Only Validation

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-005). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-07-15

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson Lopez |
| **Repos** | `dotnet-mediator`, `dotnet-result`, `dotnet-enterprise-api` |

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

1. **Domain layer validates business invariants** (via Result pattern — see `HB-ADR-001`)
2. **Application layer validates command inputs** via `EricksonLopez.Validation` (`IValidator<TRequest>`, `ValidationResult`, `IValidationFailureFactory<TResponse>` per canonical `ADR-048`) and optional FluentValidation bridge (`EricksonLopez.Mediator.FluentValidation`) running as an `EricksonLopez.Mediator` pipeline behavior (`IPipelineBehavior<TRequest, TResponse>`).

The `ValidationPipelineBehavior` runs **before** any handler executes and returns a typed `Result` failure via `IValidationFailureFactory<TResponse>` (zero `MakeGenericType` reflection, Native AOT compatible). If validation fails, the handler is never called.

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

### ValidationPipelineBehavior (`EricksonLopez.Mediator` + `EricksonLopez.Validation`, ADR-048)

```csharp
public sealed class ValidationPipelineBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;
    private readonly IValidationFailureFactory<TResponse> _failureFactory;

    public ValidationPipelineBehavior(
        IEnumerable<IValidator<TRequest>> validators,
        IValidationFailureFactory<TResponse> failureFactory)
    {
        _validators = validators;
        _failureFactory = failureFactory;
    }

    public ValueTask<TResponse> Handle<TNext>(
        TRequest request,
        TNext next,
        CancellationToken cancellationToken)
        where TNext : struct, INext<TResponse>
    {
        // Zero-reflection validation; failures map directly to Result/Result<T> via _failureFactory
        // without throwing ValidationException for control flow.
        return next.InvokeAsync();
    }
}
```

### Command Validator (co-located with handler)

```csharp
// In Products/Commands/CreateProductValidator.cs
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
    → Mediator.Send(command)
        → ValidationPipelineBehavior ← input validation (EricksonLopez.Validation / FluentValidation)
        → LoggingBehavior            ← timing/correlation
        → Handler.Handle()
            → Product.Create()       ← domain invariants (Result pattern)
            → Repository
        ← Result<T>
    ← HTTP Response (204 / 422 / 201)
```

### Error mapping

```
ValidationPipelineBehavior (Result.Failure)  → 422 Unprocessable Entity (via IValidationFailureFactory<TResponse> + ProblemDetails)
Result.IsFailure with ErrorType.Validation   → 422 (from endpoint mapping)
Result.IsFailure with ErrorType.NotFound     → 404
Result.IsFailure with ErrorType.Conflict     → 409
Unhandled infrastructure exception           → 500 (from ExceptionHandler)
```

---

## Why co-locate commands, validators, and handlers by feature folder?

The Vertical Slice pattern groups each feature's command, validator, and handler inside the same feature folder while preserving the ecosystem's strict `Count == 1` top-level type per `.cs` file invariant (`EL-CORE-005`):

```text
Products/Commands/
  ├── CreateProductCommand.cs      (ICommand<Result<Guid>>)
  ├── CreateProductValidator.cs    (AbstractValidator<CreateProductCommand>)
  ├── CreateProductHandler.cs      (ICommandHandler<CreateProductCommand, Result<Guid>>)
  ├── UpdateProductCommand.cs
  ├── UpdateProductValidator.cs
  └── UpdateProductHandler.cs
```

Benefits: adding or reviewing a command touches one cohesive feature directory without violating single-type-per-file compilation rules.

---

## Consequences

### Positive
- Handlers never receive invalid input — no defensive nullchecks in handlers
- Validators are registered explicitly without assembly-scanning reflection via `AddMediatorFluentValidationValidator<TValidator, TCommand>()` and `AddMediatorValidationFailureFactory<TResponse>()` (preserving Native AOT compatibility)
- FluentValidation's fluent API supports complex rules (dependent rules, custom validators, async validation)
- Validation failures return typed `Result`/`Result<T>` values cleanly with zero control-flow exceptions and zero `MakeGenericType` reflection (`ADR-048`)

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

- Canonical Contracts: [`dotnet-mediator/src/EricksonLopez.Validation`](https://github.com/ericksonlopezf/dotnet-mediator) (`ADR-048`) and [`dotnet-mediator/src/EricksonLopez.Mediator.FluentValidation`](https://github.com/ericksonlopezf/dotnet-mediator)
- Implementation: [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api)
