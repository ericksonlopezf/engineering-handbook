# HB-ADR-011: Domain Primitives Source Generation Strategy

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-011). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-09-04

## Context
The ecosystem enforces the use of Strongly-Typed IDs (Domain Primitives) via `readonly partial record struct` annotated with `[StrongId<TValue>]` implementing `IStrongId<TSelf, TValue>`. However, Dapper and System.Text.Json require specific `TypeHandler` and `JsonConverter` implementations to marshal these structs. Writing these manually scales poorly (600+ classes across large enterprise codebases) and is prone to human error.

## Decision
We mandate the use of `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` (`ADR-058`) and `EricksonLopez.DomainPrimitives.Generators` for all strongly-typed entity identifiers.
- The generator MUST emit a specific `SqlMapper.TypeHandler<T>` for each `IStrongId<TSelf, TValue>`.
- The generator MUST emit a specific `JsonConverter<T>` for each `IStrongId<TSelf, TValue>`.
- The generator MUST emit a static `[ModuleInitializer]` that registers all generated Dapper TypeHandlers automatically upon assembly load.
- Manual registration or creation of these handlers for `IStrongId<TSelf, TValue>` is strictly forbidden.

## Consequences
- Boilerplate code is eradicated across consumers.
- Registrations are guaranteed to be Native AOT compliant.
- Adding a new Entity ID requires zero additional infrastructure code.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| Hand-written `SqlMapper.TypeHandler<T>` and `JsonConverter<T>` per ID | High maintenance burden, repetitive boilerplate, and easy to forget startup registration |
| Runtime reflection scanning for `IStrongId<,>` types | Fails Native AOT trimming (`IL2026`/`IL3050`) and slows application startup |
