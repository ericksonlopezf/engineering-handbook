# DOCUMENTATION STANDARD

> **Authority:** Technical Writing & Documentation Quality Standards  
> **Status:** CANONICAL DOCUMENTATION SPECIFICATION  

---

## 1. Documentation Structure: WHAT, WHY, WHEN, HOW, TRADE-OFFS

Every documentation page, README, and ADR must address:
- **WHAT:** Technical description and API contract.
- **WHY:** Architectural motivation grounded in real requirements.
- **WHEN:** Conditions under which the component should be used.
- **HOW:** Concrete, verified code example using idiomatic patterns.
- **TRADE-OFFS:** Costs, memory consumption, latency, and operational considerations.

## 2. XML Documentation Comments
Public types and public methods must contain XML comments:
```csharp
/// <summary>
/// Executes a command with optimistic concurrency verification.
/// </summary>
/// <param name="command">The command to execute.</param>
/// <param name="cancellationToken">Cancellation token.</param>
/// <returns>A ValueTask containing Result.Success on success, or a typed Concurrency Error on collision.</returns>
```
