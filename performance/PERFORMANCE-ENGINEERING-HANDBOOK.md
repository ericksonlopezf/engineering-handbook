# PERFORMANCE ENGINEERING HANDBOOK

> **Authority:** Zero-Allocation & High-Throughput Engineering Standards  
> **Status:** CANONICAL PERFORMANCE SPECIFICATION  

---

## 1. The Allocation Budget & Hot Path Invariants

Critical hot paths (mediator dispatch, result composition, Dapper mapping, JSON serialization) operate under strict **Zero-Allocation Budgets**:

```
Hot Path Execution ──► Zero Heap Allocations (0 Bytes)
                    ├── Struct Monads (Result, Maybe)
                    ├── ValueTask / ValueTask<T>
                    ├── ArrayPool<T> / MemoryPool<T>
                    └── ReadOnlySpan<char> / ReadOnlySpan<byte>
```

---

## 2. Performance Rules

## EL-PERF-001 — Struct Monads on Hot Paths

### Rule
Foundational primitives (`Result`, `Result<T>`, `Maybe<T>`, `StrongId<T>`) must be declared as `readonly struct` or `readonly record struct`. Class-based wrappers are prohibited on hot paths.

### Classification
MANDATORY

### Why
Structs are allocated directly on the thread stack. Returning a struct result avoids creating short-lived heap objects that trigger GC Gen 0 collections.

---

## EL-PERF-002 — ArrayPool Buffer Management

### Rule
When transforming collections, reading byte streams, or computing hashes, buffers must be rented from `ArrayPool<T>.Shared` and guaranteed to be returned via `try/finally`.

### Classification
STRONGLY RECOMMENDED

### Code Example
```csharp
byte[] buffer = ArrayPool<byte>.Shared.Rent(4096);
try
{
    int bytesRead = await stream.ReadAsync(buffer.AsMemory(0, 4096), ct);
    ProcessBytes(buffer.AsSpan(0, bytesRead));
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

---

## EL-PERF-003 — Keyset Pagination over OFFSET

### Rule
High-volume database queries must use Keyset (cursor-based) pagination (`WHERE (created_at, id) < (@CursorDate, @CursorId) ORDER BY created_at DESC, id DESC LIMIT @Limit`). `OFFSET` pagination is prohibited for datasets exceeding 1,000 rows.

### Classification
MANDATORY

### Evidence
`postgresql-lab/05-pagination`:
- Benchmark: Keyset pagination remains steady at **0.31 ms** at page 25,000.
- OFFSET degrades to **102.40 ms** at page 25,000 (330x slower due to full index scan).
