# PACKAGE SELECTION RULEBOOK & CATALOG

> **Authority:** Package Governance & Coexistence Standards  
> **Status:** CANONICAL SELECTION MATRIX  

---

## 1. Selection Guidelines

1. **Never Reinvent Platform Capabilities:** If a transversal capability exists in `EricksonLopez.*` (e.g. `Result`, `Mediator`, `Outbox`, `Idempotency`, `Concurrency`), consumers must adopt the platform package rather than creating local duplicates.
2. **Never Over-Engineer Simple BCL Tasks:** If the standard library (.NET 10) provides a clean, AOT-safe primitive (e.g. `TimeProvider`, `System.Threading.RateLimiting`), favor the BCL unless specific ecosystem coordination (e.g. distributed Redis rate limiting) is required.

---

## 2. Package Selection Matrix

| Problem Space | Adopt Package | DO NOT Adopt | Rationale |
| :--- | :--- | :--- | :--- |
| **Error Handling** | `EricksonLopez.Result` | Exceptions, OneOf, LanguageExt | Struct-based, zero allocation, AOT-safe, native ASP.NET mapping |
| **In-Process CQRS** | `EricksonLopez.Mediator` | MediatR | Zero reflection, compile-time dispatch, struct commands |
| **Data Access** | `EricksonLopez.DapperExtensions` | Entity Framework Core, NHibernate | Predictable SQL, UNNEST bulk operations, low latency |
| **Outbox Messaging** | `EricksonLopez.Outbox` | MassTransit (local), Hangfire | Native PostgreSQL RLS isolation, advisory lock sweeping |
| **Optimistic Concurrency**| `EricksonLopez.Concurrency` | Manual version checking | Unified `IVersionedEntity`, CAS Dapper extensions |
| **Distributed Locks** | `EricksonLopez.DistributedLock.PostgreSql` | RedLock (when Postgres is primary) | Transaction-scoped advisory locks, zero external infra |
| **Multi-Tenancy** | `EricksonLopez.MultiTenancy` | Manual WHERE clauses | PostgreSQL native RLS, tenant escape prevention |
| **Object Mapping** | `EricksonLopez.Mapper` | AutoMapper, Mapster (runtime) | Roslyn compile-time source generated, Native AOT safe |
| **XML Validation** | `EricksonLopez.Xml.Validation` | Default XmlDocument without config | Strict Anti-XXE defaults, precompiled thread-safe XSD cache |
