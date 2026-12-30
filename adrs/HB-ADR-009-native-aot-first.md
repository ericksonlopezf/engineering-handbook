# HB-ADR-009: Native AOT First Architecture

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-009). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-09-04

## Context
The .NET runtime is shifting towards ahead-of-time (AOT) compilation for cloud-native workloads to reduce memory footprint and improve startup times. The `EricksonLopez.*` ecosystem must be fully compatible with these paradigms from day zero to avoid future tech debt.

## Decision
All libraries in the `EricksonLopez.*` ecosystem must enforce strict Native AOT compliance:
- **No Runtime Reflection**: The use of `System.Reflection` to dynamically invoke methods, create generics at runtime (`MakeGenericMethod`), or inspect types dynamically for serialization/mapping is strictly prohibited.
- **Source Generators**: All dynamic needs (TypeHandlers registration, JSON serialization, Mapping) MUST be resolved at compile-time using Roslyn Incremental Source Generators.
- **Compiler & Analyzer Enforcements**: `<LangVersion>14.0</LangVersion>`, `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, `<ImplicitUsings>disable</ImplicitUsings>`, `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, `<IsAotCompatible>true</IsAotCompatible>`, and `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` must be enabled in all runtime Core and Platform `.csproj` files (with zero `IL2026`/`IL3050`/`IL2091`/`IL2075` suppressions; `netstandard2.0` Roslyn analyzers/generators are exempted from `IsAotCompatible`).

## Consequences
- Guaranteed zero trim warnings across the ecosystem.
- Forces developers to write explicit code (or source generators) rather than relying on reflection "magic".
- Significantly reduces GC pressure and runtime overhead.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| JIT-only optimization with runtime reflection | Fails `<PublishAot>true</PublishAot>` smoke tests and triggers `IL2026`/`IL3050` trim warnings |
| Dual reflection + source-gen fallback | Doubles maintenance surface and hides trimming defects until production AOT builds |
