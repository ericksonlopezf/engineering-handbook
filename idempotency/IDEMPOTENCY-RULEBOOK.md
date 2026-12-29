# IDEMPOTENCY RULEBOOK

> **Authority:** Idempotent Command Processing from `dotnet-idempotency`  
> **Status:** CANONICAL SPECIFICATION (`EricksonLopez.Idempotency`)  

---

## 1. Idempotency Flow & Conflict Detection

```
Client sends command with Idempotency-Key: "order-2026-001"
                           │
                           ▼
1. Compute SHA-256 Fingerprint of Command Payload
2. Query idempotency_records WHERE key = @Key AND tenant_id = @TenantId
   ├── Case A: No Record Exists -> Acquire Lease (Status = PENDING) -> Execute Command
   ├── Case B: Record PENDING -> 409 Conflict (Concurrent execution in progress)
   ├── Case C: Record COMPLETED + Same Fingerprint -> Return Cached Response (Replay)
   └── Case D: Record COMPLETED + Different Fingerprint -> 422 Unprocessable (PayloadMismatch)
```

---

## 2. Idempotency Rules

## EL-IDEMP-001 — IIdempotentRequest on Financial Commands

### Rule
All mutating commands across financial, inventory, payment, and fiscal contexts must implement `IIdempotentRequest` providing `IdempotencyKey` and `TenantId`.

### Classification
MANDATORY

### Scope
Mutating Commands (`CreateOrderCommand`, `CreatePaymentCommand`, `IssueInvoiceCommand`).

### Evidence
`dotnet-idempotency/src/EricksonLopez.Idempotency.Mediator/IIdempotentRequest.cs`.

---

## EL-IDEMP-002 — Payload Conflict Detection (Anti-Replay Hijacking)

### Rule
If a client sends an existing idempotency key with a modified payload, the engine must immediately reject the request with `PayloadMismatch` (HTTP 422). Returning the prior result for a modified payload is strictly forbidden.

### Classification
MANDATORY

### Evidence
`dotnet-idempotency/src/EricksonLopez.Idempotency/IdempotencyEngine.cs`.
