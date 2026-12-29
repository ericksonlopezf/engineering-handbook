# OUTBOX & INBOX RULEBOOK

> **Authority:** Transactional Outbox/Inbox Standards from `dotnet-outbox`  
> **Status:** CANONICAL DISTRIBUTED MESSAGING SPECIFICATION  

---

## 1. Dual-Write Elimination Architecture

```
┌────────────────────────────────────────────────────────┐
│              POSTGRESQL TRANSACTION SCOPE              │
│                                                        │
│  1. UPDATE orders SET status = 'Shipped' WHERE id = ?  │
│  2. INSERT INTO outbox.messages (id, type, payload)    │
│                                                        │
│  COMMIT ATOMICALLY                                     │
└────────────────────────────────────────────────────────┘
                           │
                           ▼ (Background Sweeper)
Outbox Sweeper Polls Pending Messages with pg_try_advisory_xact_lock
                           │
                           ▼
Dispatches to Network Broker (RabbitMQ / Kafka / CloudEvents)
                           │
                           ▼
Consumer Receives Event -> INBOX Table Checks for Deduplication
```

---

## 2. Delivery Guarantees

- **Outbox Guarantee:** **At-Least-Once Delivery**.
  The background sweeper guarantees every event will be delivered at least once. Network partitions, timeouts, and process crashes can cause redelivery.
- **Inbox Guarantee:** **Effectively-Once Processing Semantics (Transactional Store Boundary)**.
  While network transport remains **at-least-once**, the Inbox pattern records event IDs in the consumer database within the local business transaction (fenced by lease/unique constraint) to deduplicate redeliveries.

---

## 3. Outbox Rules

## EL-OUTBOX-001 — Outbox Table Schema & Advisory Sweeping

### Rule
Outbox tables must be stored in PostgreSQL with indexed `processed_at_utc` columns and swept using transaction advisory locks (`pg_try_advisory_xact_lock`) to prevent concurrent dispatcher collisions across multi-node instances.

### Classification
MANDATORY

### Evidence
`dotnet-outbox/src/EricksonLopez.Outbox.Storage.PostgreSql/PostgreSqlOutboxRepository.cs`.

---

## EL-OUTBOX-002 — Source Generated Event Serialization

### Rule
All integration events stored in the Outbox must be serialized using `System.Text.Json` source generation (`[JsonSerializable]`). Runtime reflection serialization is prohibited.

### Classification
MANDATORY

### Why
Satisfies Native AOT trimming requirements and guarantees maximum serialization throughput.
