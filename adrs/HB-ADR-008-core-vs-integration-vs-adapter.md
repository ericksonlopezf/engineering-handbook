# HB-ADR-008: Core vs Integration vs Adapter Separation

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-008). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-09-04

## Context
When designing foundational capabilities like Transaction Management, Concurrency, and Multi-Tenancy, there is a risk of tight coupling to specific technologies (e.g., PostgreSQL, Dapper, `EricksonLopez.Mediator`) inside the core domain logic.

## Decision
All `EricksonLopez.*` capabilities must be partitioned into strict boundaries:
- **`*.Core` / `*`**: Contains pure logic, invariants, interfaces, and memory-safe struct implementations. Does not depend on external frameworks.
- **`*.Abstractions`**: Minimal contracts if the `Core` is too heavy (optional, but encouraged for high-use libraries).
- **`*.<Technology>` (e.g., `*.Dapper`, `*.PostgreSql`, `*.Mediator`)**: Specific adapters and integration extensions. Contains the TypeHandlers, Interceptors, and Pipeline behaviors.

## Consequences
- Consumers can reference the Core abstractions without paying the dependency cost of an unwanted technology stack.
- Easier to unit test core logic without mocking the database.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Monolithic package bundling Core + all DB/HTTP drivers | Forces consumers to install unused database/cloud SDKs and degrades trimming/AOT footprint |
| Provider-specific forks per database | Duplicates core invariants and creates behavioral drift across persistence engines |
