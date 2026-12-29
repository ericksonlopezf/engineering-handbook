# ASYNC & CONCURRENCY RULEBOOK

> **Authority:** Concurrency Control Directives from `dotnet-concurrency`  
> **Status:** CANONICAL CONCURRENCY SPECIFICATION  

---

## 1. Concurrency Control Architecture

The ecosystem relies on **Optimistic Concurrency Control (OCC)** using version tokens (`long Version`) combined with Compare-And-Swap (CAS) database atomic operations.

```
Thread A: Read Order (v=1) ─────────────────┐
                                            ▼
Thread B: Read Order (v=1) ───► Update (v=2) [COMMITTED]
                                            │
Thread A: Update (v=1 -> 2) ◄───────────────┘
          ❌ OCC Collision Detected!
          0 Rows Updated -> ConcurrencyConflict returned (or ConcurrencyException)
          Automatic Retry via Concurrency.Mediator Pipeline
```

---

## 2. Concurrency Rules

## EL-ASYNC-001 — IVersionedEntity on Mutable Aggregates

### Rule
Every mutable Aggregate Root persisted in relational storage must implement `IVersionedEntity` exposing a `long Version { get; }` property.

### Classification
MANDATORY

### Scope
Domain Entities with concurrent write risk.

### Evidence
`dotnet-concurrency/src/EricksonLopez.Concurrency.Abstractions/IVersionedEntity.cs`:
```csharp
public interface IVersionedEntity
{
    long Version { get; }
}
```

### Why
Prevents lost updates and race conditions in high-concurrency environments without holding long-lived database row locks.

---

## EL-ASYNC-002 — Atomic Dapper OCC Execution

### Rule
Repository update methods on versioned entities must use `ExecuteOptimisticAsync` from `EricksonLopez.Concurrency.Dapper`. The SQL statement must check `WHERE id = @Id AND version = @ExpectedVersion` and increment the version.

### Classification
MANDATORY

### Evidence
`dotnet-concurrency/src/EricksonLopez.Concurrency.Dapper/ConcurrencyDapperExtensions.cs`:
```csharp
public static async Task<ConcurrencyConflict?> ExecuteOptimisticAsync(
    this IDbConnection connection,
    string sql,
    object? param,
    ExpectedVersion expectedVersion,
    string entityId,
    string entityType,
    IDbTransaction? transaction = null,
    int? commandTimeout = null,
    CommandType? commandType = null,
    CancellationToken cancellationToken = default);
```

### Code Example
```csharp
const string sql = @"
    UPDATE inventory.items 
    SET stock_quantity = @Stock, version = version + 1
    WHERE id = @Id AND version = @ExpectedVersion;";

var conflict = await connection.ExecuteOptimisticAsync(
    sql,
    new { item.Id, item.Stock, ExpectedVersion = item.Version },
    ExpectedVersion.Specific(item.Version),
    item.Id.ToString(),
    nameof(InventoryItem),
    transaction,
    cancellationToken: ct);

if (conflict is not null)
    return Result.Failure(Error.Conflict("Concurrency.Conflict", "Item was updated by another concurrent actor."));
```
