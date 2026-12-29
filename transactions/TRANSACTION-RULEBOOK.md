# TRANSACTION RULEBOOK & SCOPE MANAGEMENT

> **Authority:** Transaction Directives derived from `dotnet-transaction`  
> **Status:** CANONICAL TRANSACTION SPECIFICATION (`EricksonLopez.Transaction`)  

---

## 1. Transaction Principles

1. **Explicit Scope Ownership:** Transactions are owned strictly by the Application command pipeline via `EricksonLopez.Transaction.Mediator`.
2. **Automatic Rollback on Functional Failure:** If a handler returns `IResultOutcome.IsFailure` or an unhandled exception occurs, the transaction is **automatically rolled back**.
3. **Nested Transactions Prohibited:** Nested transactions (`BEGIN` inside an open transaction) are strictly forbidden by PostgreSQL. The ecosystem uses **Savepoints** (`SAVEPOINT sp_name`) for partial recovery.

---

## 2. Transaction Rules

## EL-TX-001 — Transaction Boundary at Command Handler

### Rule
Every mutating business operation must be wrapped in a transaction scope that commits only upon `Result.IsSuccess`. Queries must NEVER open a transaction.

### Classification
MANDATORY

### Evidence
`dotnet-transaction/src/EricksonLopez.Transaction.Mediator/TransactionPipelineBehavior.cs`.

### Code Example
```csharp
// Handled automatically by EricksonLopez.Transaction.Mediator
public async ValueTask<Result<TResponse>> Handle(TCommand command, RequestHandlerDelegate<Result<TResponse>> next, CancellationToken ct)
{
    using var scope = await _txManager.BeginTransactionAsync(ct);
    var result = await next();
    
    if (result.IsFailure)
    {
        await scope.RollbackAsync(ct);
        return result;
    }

    await scope.CommitAsync(ct);
    return result;
}
```

---

## EL-TX-002 — Atomic Outbox Enlistment

### Rule
Publishing integration events must be enlisted into the **same database transaction** that mutates business state using the Outbox pattern. Calling external message brokers within an active database transaction is strictly prohibited.

### Classification
MANDATORY

### Why
Network brokers cannot participate in PostgreSQL ACID transactions. External calls risk 2-phase commit anomalies, network timeouts holding database locks, and dual-write inconsistencies.
