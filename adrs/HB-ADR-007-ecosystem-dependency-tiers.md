# HB-ADR-007: Ecosystem Dependency Tiers

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-007). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-09-04

## Context
The `EricksonLopez.*` ecosystem is comprised of multiple packages with different responsibilities. We need a strict rule on how dependencies can flow to avoid cyclic dependencies, ensure zero-allocation capabilities at the core, and maintain a coherent architecture.

## Decision
We establish a 4-group **pedagogical dependency hierarchy** aligned with the canonical 6-layer (`L0`–`L5`) architecture defined in `docs/adr/ADR-001-ecosystem-dependency-tiers.md` and `EricksonLopez.slnx` (`/01-L0-Foundation/`..`/05-L4-Adapters/`, `/07-Meta/`):

| Pedagogical Group | Canonical `ADR-001` / `EricksonLopez.slnx` Mapping | Architectural Constraint |
|---|---|---|
| **Group 0 — Foundation & Domain** | **`L0` Foundation (`01-L0-Foundation`) & `L1` Domain (`02-L1-Domain`)** (`Result`, `DomainPrimitives`, `Events.Contracts`, `Validation`, `SharedKernel`, `Specification`, `ValueObjects`) | Zero external infrastructure dependencies; zero-allocation struct primitives and pure domain invariants. |
| **Group 1 — Application & Core Capabilities** | **`L2` Application (`03-L2-Application`)** (`Mediator`, `Pagination`, `Mapper`, `MultiTenancy`, `Auditing`, `Concurrency`, `Idempotency`, `Transaction`, `Resilience`, `RateLimiting`, `DistributedLock` abstractions, `Security` core) | May depend on `L0`/`L1`; no direct database drivers, ASP.NET Core, or EF Core coupling. |
| **Group 2 — Integration & Adapters** | **`L3` Integration (`04-L3-Integration`) & `L4` Adapters (`05-L4-Adapters`)** (`Events`, `Outbox`/`Inbox`, `Messaging`, `Webhooks`, `DapperExtensions`, `SqlBuilder`, `Processes`, `Xml.Validation`, `Printing`, provider adapters) | Adapts `L0`–`L2` abstractions to concrete protocols, brokers, and PostgreSQL/relational drivers. |
| **Group 3 — Composition Root & Applications** | **`L5` Meta (`07-Meta`, `EricksonLopez.Ecosystem.DependencyInjection`) & Consumer Hosts** (`dotnet-enterprise-api`, `angular-enterprise-app`) | Leaf composition roots and enterprise applications; may depend on lower layers, never referenced by libraries. |

Dependency flow is strictly downward (higher layers depend on lower layers, never the reverse; `docs/adr/ADR-001` is authoritative for build and `NetArchTest` enforcement).

## Consequences
- Guarantees absolute isolation of the domain and core capabilities.
- Prevents framework pollution in foundational libraries.
- Enforces a clear contract for Native AOT validation.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Flat single-tier library package | Forces domain projects to pull infrastructure, HTTP, and database dependencies transitively |
| Bidirectional / peer tier references | Introduces circular package dependencies and breaks deterministic build ordering |
