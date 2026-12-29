# RESULT RULEBOOK & FUNCTIONAL ERROR HANDLING

> **Authority:** Functional Error Handling Directives derived from `dotnet-result`  
> **Status:** CANONICAL STANDARD (`HB-ADR-001`; canonical `ADR-001`)  
> **Target Framework:** .NET 10 / C# 14 / Native AOT  

---

## 1. Core Philosophy: Result over Exceptions

> **MANDATE (`HB-ADR-001`):** Exceptions for business logic control flow are **STRICTLY PROHIBITED**.  
> All domain and application operations that can fail for business reasons must return `Result` or `Result<T>`.

### The Boundary Matrix
| Failure Scenario | Classification | Mechanism | HTTP Status |
| :--- | :--- | :--- | :---: |
| Entity not found by ID | Expected Business Outcome | `Result<T>.Failure(Error.NotFound(...))` | 404 |
| Insufficient funds / invalid state | Domain Invariant Violation | `Result<T>.Failure(DomainErrors.Order.InsufficientFunds)` | 422 |
| Duplicate fiscal sequence | Business Rule Collision | `Result<T>.Failure(Error.Conflict(...))` | 409 |
| Input format invalid | Validation Failure | `Result<T>.Failure(Error.Validation(...))` | 422 |
| Database connection timeout | Infrastructure Failure | Throw `NpgsqlException` / Crash to Middleware | 500 |
| Out of memory / disk full | Fatal System Crash | Throw `FatalException` | 500 |

---

## 2. Struct Memory Layout & Zero Allocations

`EricksonLopez.Result` and `EricksonLopez.Result.Generic` are implemented as **readonly structs**.
- Zero heap allocation when instantiated.
- Contiguous stack layout.
- Fast value copying.
- Zero GC Gen 0 pressure on high-throughput paths.

---

## 3. Result Rules

## EL-RES-001 — Exceptions Banned for Control Flow

### Rule
Methods executing domain logic or application use cases must never throw exceptions to represent business failure. Business failure is a first-class value represented by `Result<T>`.

### Classification
MANDATORY

### Evidence
`dotnet-result/src/EricksonLopez.Result/Result.cs`:
```csharp
[StructLayout(LayoutKind.Auto)]
public readonly struct Result : IEquatable<Result>
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public Error Error { get; }
}
```

### Why
Throwing an exception allocates 2–8 KB on the heap, pauses thread execution, collects stack traces, and degrades throughput by 100x–500x. Business failures are normal expected paths, not exceptional infrastructure catastrophes.

### Violation
```csharp
// FORBIDDEN: Throwing exception for business check
public void Withdraw(Money amount)
{
    if (Balance < amount)
        throw new InsufficientFundsException("Not enough balance"); // BANNED
}
```

### Correct Implementation
```csharp
public Result<Unit> Withdraw(Money amount)
{
    if (Balance < amount)
        return Result<Unit>.Failure(AccountErrors.InsufficientFunds(Balance, amount));

    Balance -= amount;
    return Result<Unit>.Success(Unit.Value);
}
```

---

## EL-RES-002 — Functional Composition (Bind, Map, Match)

### Rule
Result outcomes should be composed functionally using `Map`, `Bind`, `Tap`, and `Match` rather than imperative nested `if (result.IsFailure)` ladders.

### Classification
RECOMMENDED

### Code Example
```csharp
public async ValueTask<Result<InvoiceResponseDto>> ProcessInvoiceAsync(ProcessInvoiceCommand cmd, CancellationToken ct)
{
    return await _orderRepo.GetByIdAsync(cmd.OrderId, ct)
        .Bind(order => order.ValidateForInvoicing())
        .Bind(order => _taxCalculator.CalculateTaxes(order))
        .Bind(taxedOrder => _invoiceRepo.PersistInvoiceAsync(taxedOrder, ct))
        .Map(invoice => invoice.ToDto());
}
```
