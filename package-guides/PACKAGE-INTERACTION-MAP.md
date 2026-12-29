# PACKAGE INTERACTION MAP & COMPOSITION TOPOLOGY

> **Authority:** Visual & Structural Integration Topology of `EricksonLopez.*` Packages  
> **Status:** CANONICAL INTERACTION TOPOLOGY  

---

## 1. Natural Composition Stacks

```mermaid
graph TD
    subgraph FoundationStack [Foundational Stack]
        Result[EricksonLopez.Result]
        SharedKernel[EricksonLopez.SharedKernel]
        DomainPrimitives[EricksonLopez.DomainPrimitives]
    end

    subgraph CQRSStack [Application CQRS Stack]
        Mediator[EricksonLopez.Mediator]
        Validation[EricksonLopez.Mediator.FluentValidation]
        Pagination[EricksonLopez.Pagination]
        Mapper[EricksonLopez.Mapper]
    end

    subgraph PersistenceStack [Persistence & Reliability Stack]
        DapperExt[EricksonLopez.DapperExtensions.PostgreSql]
        Tx[EricksonLopez.Transaction.Mediator]
        Outbox[EricksonLopez.Outbox]
        Idemp[EricksonLopez.Idempotency]
        OCC[EricksonLopez.Concurrency.Dapper]
        RLS[EricksonLopez.MultiTenancy.Dapper]
    end

    subgraph PresentationStack [HTTP Presentation Stack]
        Api[ASP.NET Core Minimal APIs]
        ResultHttp[EricksonLopez.Result.AspNetCore]
        PaginationHttp[EricksonLopez.Pagination.AspNetCore]
        SecHttp[EricksonLopez.Security.AspNetCore]
    end

    FoundationStack --> CQRSStack
    CQRSStack --> PersistenceStack
    PersistenceStack --> PresentationStack
```

---

## 2. Incompatible Combinations (Forbidden Couplings)

| Combination | Why Forbidden | Correct Alternative |
| :--- | :--- | :--- |
| `EricksonLopez.Mediator` + `MediatR` | Binary conflict, duplicate dispatchers | Use `EricksonLopez.Mediator` exclusively |
| `EricksonLopez.DapperExtensions` + `EF Core` | Fragmented connection pool, conflicting UoW | Use Dapper raw SQL exclusively |
| `EricksonLopez.Mapper` + `AutoMapper` | Runtime reflection vs compile-time generation | Use `EricksonLopez.Mapper` exclusively |
| `Domain` + `Dapper` | Leaks persistence into Domain | Domain defines pure interfaces; Infrastructure implements |
