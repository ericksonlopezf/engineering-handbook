# APPLICATION RULEBOOK & CQRS PIPELINE

> **Authority:** Application Layer Engineering Standards  
> **Status:** CANONICAL PIPELINE SPECIFICATION  

---

## 1. CQRS Architecture with EricksonLopez.Mediator

The application layer strictly implements the Command-Query Responsibility Segregation (CQRS) pattern using `EricksonLopez.Mediator`.

### Prohibited Framework: MediatR
> **MANDATE:** External package `MediatR` is **STRICTLY PROHIBITED** across all platform projects and consumers (`HB-ADR-006`). MediatR relies on runtime reflection, introduces heap allocations for every request/response, and fails Native AOT trimming requirements. All pipelines use `EricksonLopez.Mediator`. Legacy `EricksonLopez.Mediator.Polly` has been decommissioned in favor of `EricksonLopez.Resilience.Mediator` (`dotnet-mediator/ADR-036`).

---

## 2. Command vs Query Separation

| Characteristic | Commands (`ICommand<TResult>`) | Queries (`IQuery<TResult>`) |
| :--- | :--- | :--- |
| **Intent** | Mutates state (Create, Update, Delete) | Reads state (Zero side-effects) |
| **Result Type** | `ValueTask<Result>` or `ValueTask<Result<T>>` | `ValueTask<Result<TDto>>` or `ValueTask<Result<PagedList<TDto>>>` |
| **Transaction** | Enlists in transaction pipeline behavior | Read-only; NO transaction |
| **Idempotency** | Supports `IIdempotentRequest` | Not applicable (naturally idempotent) |
| **Caching** | Invalidates cache tags | Enlists in `EricksonLopez.Mediator.Caching` |

---

## 3. Application Rules

## EL-APP-001 — Zero-Allocation Mediator Struct Dispatch

### Rule
All commands, queries, and handlers must be compiled and dispatched with zero reflection overhead using `EricksonLopez.Mediator.Generator`. Handlers return `ValueTask<TResponse>` (typically `ValueTask<Result<T>>` or `ValueTask<Result>`).

### Classification
MANDATORY

### Scope
Application Layer use cases.

### Evidence
`dotnet-mediator/src/EricksonLopez.Mediator/ICommandHandler.cs`:
```csharp
public interface ICommandHandler<in TCommand, TResponse> where TCommand : ICommand<TResponse>
{
    ValueTask<TResponse> Handle(TCommand command, CancellationToken cancellationToken);
}
```

### Why
Eliminates Task allocation on the hot path when handlers complete synchronously (e.g. cache hit or immediate validation failure).

### Code Example
```csharp
public sealed class CancelOrderCommandHandler : ICommandHandler<CancelOrderCommand, Result<Unit>>
{
    private readonly IOrderRepository _repository;
    private readonly IUnitOfWork _unitOfWork;

    public CancelOrderCommandHandler(IOrderRepository repository, IUnitOfWork unitOfWork)
    {
        _repository = repository;
        _unitOfWork = unitOfWork;
    }

    public async ValueTask<Result<Unit>> Handle(CancelOrderCommand command, CancellationToken ct)
    {
        var order = await _repository.GetByIdAsync(command.OrderId, ct);
        if (order is null)
            return Result<Unit>.Failure(Error.NotFound("Order", command.OrderId.Value));

        var cancelResult = order.Cancel(command.Reason);
        if (cancelResult.IsFailure)
            return Result<Unit>.Failure(cancelResult.Error);

        await _repository.UpdateAsync(order, ct);
        await _unitOfWork.SaveChangesAsync(ct);

        return Result<Unit>.Success(Unit.Value);
    }
}
```

---

## EL-APP-002 — Mandatory Pre-Handler Validation Pipeline

### Rule
Input contracts and command payloads must be validated prior to reaching the command handler using `EricksonLopez.Validation` (`IValidator<TRequest>`, `ValidationResult`, `IValidationFailureFactory<TResponse>` per `ADR-048`) and `EricksonLopez.Mediator.FluentValidation` without `MakeGenericType` reflection. Handlers must never receive invalid input.

### Classification
MANDATORY

### Scope
All CQRS commands.

### Evidence
`dotnet-mediator/src/EricksonLopez.Validation` and `dotnet-mediator/src/EricksonLopez.Mediator.FluentValidation/ValidationPipelineBehavior.cs`.

### Why
Decouples structural input validation (strings, formats, bounds) from business domain invariants. Guarantees handlers operate on sanitized inputs.

### Violation
Manually instantiating validators inside the handler body:
```csharp
// FORBIDDEN
public async ValueTask<Result> Handle(CreateOrderCommand cmd, CancellationToken ct)
{
    var validator = new CreateOrderCommandValidator();
    var valResult = validator.Validate(cmd);
    if (!valResult.IsValid) return Result.Failure(Error.Validation("Validation.Failed", "Invalid input."));
}
```

---

## EL-APP-003 — CancellationToken Propagation

### Rule
Every asynchronous method across Application and Infrastructure must accept and propagate a `CancellationToken`. Dropping cancellation tokens is prohibited.

### Classification
MANDATORY

### Scope
All asynchronous methods (`async ValueTask`, `async Task`).

### Why
Enables graceful shutdown, prevents thread pool starvation, and avoids orphaned database connections when HTTP requests are aborted.

### Violation
```csharp
// FORBIDDEN: Ignoring cancellation token
public async Task<Order> GetOrderAsync(OrderId id) {
    return await _db.QuerySingleOrDefaultAsync<Order>(sql, new { id }); // Dropped CT
}
```
