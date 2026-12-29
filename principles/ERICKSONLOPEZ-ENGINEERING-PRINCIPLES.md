# ERICKSONLOPEZ ENGINEERING PRINCIPLES

> **Authority:** Canonical Architectural Law derived from 27 public MIT OSS libraries (343 Category A packages published on NuGet.org) and 2 local-only unpublished libraries (345 total packable packages).  
> **Status:** RATIFIED & ENFORCED across `EricksonLopez.*` and ecosystem reference consumers.  
> **Target Framework:** .NET 10 / C# 14 / Native AOT / PostgreSQL  

---

## 1. The 15 Supreme Engineering Principles

### Principle 1: Correctness over Convenience
Software must be provably correct at compile-time and runtime. Convenient shortcuts (e.g. throwing exceptions for business errors, implicit type conversions, ambient mutable state) introduce hidden runtime failure modes and are strictly prohibited.

### Principle 2: Explicitness over Magic
Hidden global state, auto-wiring by reflection, implicit global imports (`<ImplicitUsings>enable</ImplicitUsings>`), and implicit type coercions are forbidden. Every dependency, type handler, validator, and pipeline behavior must be explicitly declared and visible in code.

### Principle 3: Composition over Monoliths
Components must be granular, focused, and composed via strictly defined interfaces and contracts. Monolithic utility assemblies or god-abstractions are broken down into segregated satellite packages (e.g., `EricksonLopez.Result.Generic`, `EricksonLopez.Result.AspNetCore`, `EricksonLopez.Result.FluentValidation`).

### Principle 4: Compile-Time over Runtime when Practical
Any constraint that can be verified by the compiler must be shifted left. Roslyn incremental source generators (`[StrongId<TValue>]`, `EricksonLopez.Mapper.Generator`) replace runtime reflection. Analyzers enforce architectural invariants during build.

### Principle 5: Secure Defaults over Permissive Defaults
All security-sensitive primitives default to maximum protection. XML readers prohibit DTD processing and external resolvers by default (`Anti-XXE`). HTTP handlers reject RFC 1918 private CIDRs (`SSRF`). Multi-tenancy enforces PostgreSQL RLS with `is_local=true`.

### Principle 6: Predictability over Cleverness
Clever idioms that obscure behavior or bypass the type system are rejected. Code must read predictably and behave consistently across all scenarios, retries, concurrency collisions, and process restarts.

### Principle 7: Performance without Sacrificing Clarity
Performance optimizations (struct monads, `ValueTask`, `ArrayPool<T>`, PostgreSQL `UNNEST`) must be architecturally structured rather than ad-hoc micro-hacks. High-performance code must remain readable and maintainable.

### Principle 8: APIs should be Easy to Discover and Hard to Misuse
Public APIs must guide consumers into the pit of success. Fluent builders, required properties, builder chaining, and typed Result outcomes make invalid states unrepresentable.

### Principle 9: Dependencies should be Intentional
Every external dependency brings supply-chain risk and trimming friction. Production packages must minimize external dependencies, favor pure BCL, and isolate third-party SDKs into dedicated adapter packages.

### Principle 10: Compatibility is a Feature
Public surface changes must follow semantic versioning. Additive changes are favored; breaking changes prohibit `[Obsolete]` retention in `src/`, increment the `MAJOR` version cleanly, pass `EnablePackageValidation`/`ApiCompat`, and ship explicit `docs/migration-guide.md` guides. Native AOT compatibility is an immutable requirement.

### Principle 11: Observability is Part of Production Readiness
Every critical pipeline, transaction, event, and database query must emit standard OpenTelemetry traces, activity tags, and metrics without degrading baseline throughput.

### Principle 12: Tests are Executable Contracts
Tests are living specifications whose names appear in CI telemetry and Stryker mutation reports (`ADR-064`). All test methods must strictly adopt `[UnitOfWork]_[ScenarioUnderTest]_[ExpectedBehavior]` (`ADR-038`). `IDE1006` and `CA1707` are deliberately suppressed exclusively in test, benchmark, and sample suites.

### Principle 13: Documentation is Part of the API
An API without documentation is incomplete. Architectural rationale, ADRs, trade-off matrices, and code examples must accompany every shipping library.

### Principle 14: Every Abstraction must Justify its Existence
Abstractions that do not provide polyglot portability, test substitution, or boundary isolation are fake abstractions and must be deleted.

### Principle 15: Complexity must be Paid for Deliberately
Distributed transactions, saga orchestrations, and advisory locks introduce operational overhead. They must be adopted only when domain invariants strictly require them, never as default architecture.

---

## 2. Universal Rule Classification System

Every engineering rule within the EricksonLopez ecosystem is classified into one of seven formal tiers:

| Classification | Definition | Enforcement Mechanism |
| :--- | :--- | :--- |
| **`MANDATORY`** | Non-negotiable architectural invariant. Violation constitutes an immediate build failure or PR rejection. | Roslyn Analyzers, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, BCL `System.Reflection` architecture tests. |
| **`STRONGLY RECOMMENDED`** | Standard ecosystem practice. Bypassing requires an approved ADR documenting the rationale. | Code Review, Architecture Review Board. |
| **`RECOMMENDED`** | Preferred idiomatic approach in absence of conflicting domain constraints. | Code Review checklist. |
| **`CONTEXTUAL`** | Dependent on workload profile (e.g., high-throughput batching vs low-latency command). | Architecture Decision. |
| **`OPTIONAL`** | Available platform feature or extension, enabled when required by consumer. | Opt-in configuration. |
| **`FORBIDDEN`** | Strictly rejected approach. Usage is banned across all repositories and consumers. | Roslyn Analyzers, CI Quality Gates. |
| **`EXTERNAL`** | Industry practice or third-party guideline, marked explicitly as non-canonical to EricksonLopez. | Informational. |

---

## 3. Core Architectural Rules

## EL-CORE-001 — Explicit Imports Mandatory

### Rule
All compilation units across all projects and solutions must explicitly declare their imports, target `<TargetFramework>net10.0</TargetFramework>` (`netstandard2.0` exclusively for Roslyn Analyzer/Generator projects; `net8.0`/`net9.0` prohibited), pin `<LangVersion>14.0</LangVersion>` and `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, and enforce exact `Count == 1` top-level type per `.cs` file in `src/`. Implicit usings (`<ImplicitUsings>enable</ImplicitUsings>`), `GlobalUsings.cs`, `<Using Include>`, and `[Obsolete]` in `src/` are strictly prohibited.

### Classification
MANDATORY

### Scope
All C# Projects (`*.csproj`, `Directory.Build.props`)

### Evidence
`Directory.Build.props:L16`:
```xml
<LangVersion>14.0</LangVersion>
<AnalysisLevel>10.0-recommended</AnalysisLevel>
<ImplicitUsings>disable</ImplicitUsings>
```

### Code Example
```csharp
// CORRECT: Explicit imports at the top of the compilation unit
using System;
using System.Threading;
using System.Threading.Tasks;
using EricksonLopez.Result;
using EricksonLopez.SharedKernel;
```

### Why
Adheres to Principle 2 (*Explicitness over magic*). Eliminates hidden namespace pollution, prevents ambiguous type resolutions when adding new packages, and guarantees deterministic symbol resolution across cross-platform CLI toolchains.

### Consequences
Zero ambiguity during compilation. New package references cannot silently hijack existing type resolutions.

### Violation
```xml
<!-- FORBIDDEN: Implicit usings enabled in csproj -->
<PropertyGroup>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

### Validation
Enforced by MSBuild property evaluation in `Directory.Build.props` and Roslyn build telemetry.

### Related Packages
`EricksonLopez.*` (All 343 Category A / 345 total packable packages)

### Related Rules
`EL-CORE-002`, `EL-CORE-003`

### Exceptions
None. Non-negotiable.

### Confidence
HIGH (Observed & Verified)

---

## EL-CORE-002 — Strong-Name Signing Mandatory

### Rule
All production libraries, abstractions, adapters, analyzers, and shipping packages must be cryptographically strong-name signed using `EricksonLopez.snk` (or preserved historical family `.snk` keys per `ADR-040`).

### Classification
MANDATORY

### Scope
All shipping production assemblies (`src/**/*.csproj`)

### Evidence
`Directory.Build.props`, `EricksonLopez.snk` located at workspace root.

### Code Example
```xml
<PropertyGroup>
  <SignAssembly>true</SignAssembly>
  <AssemblyOriginatorKeyFile>$(MSBuildThisFileDirectory)../../EricksonLopez.snk</AssemblyOriginatorKeyFile>
</PropertyGroup>
```

### Why
Protects supply-chain integrity, prevents assembly identity spoofing, and satisfies enterprise security compliance for financial and fiscal infrastructure.

### Consequences
Assemblies have globally unique identities and cryptographic verification during load time.

### Violation
Distributing or referencing an unsigned assembly in production pipeline.

### Validation
CI build verification script and `sn.exe -v <assembly>`.

### Related Packages
All `EricksonLopez.*` production libraries.

### Related Rules
`EL-CORE-001`, `EL-SEC-001`

### Exceptions
Standalone CLI tools and test runner entry points that are not distributed as libraries.

### Confidence
HIGH (Observed & Verified)

---

## EL-CORE-003 — ASCII Company & Author Identity

### Rule
Company, Author, and Copyright metadata must strictly read `Erickson Lopez` in pure ASCII (never with an accented `o` or non-ASCII mojibake).

### Classification
MANDATORY

### Scope
All project files, package metadata, and assembly attributes.

### Evidence
`Directory.Build.props:L7-L9`:
```xml
<Authors>Erickson Lopez</Authors>
<Company>Erickson Lopez</Company>
<Copyright>Copyright © Erickson Lopez. MIT License.</Copyright>
```

### Why
Accented characters cause UTF-8 / Windows-1252 / ISO-8859-1 encoding corruption across cross-platform CI agents, NuGet package metadata deserialization bugs, and CLI toolchain incompatibilities.

### Consequences
Clean NuGet packaging, zero encoding discrepancies across Linux and Windows runners.

### Violation
```xml
<!-- FORBIDDEN: non-ASCII accented characters or mojibake in author metadata -->
<Authors>Erickson L[accented-o]pez</Authors>
```

### Validation
`scripts/verify-compliance.ps1` scanning `Directory.Build.props`, `.csproj`, and source file headers.

### Related Packages
All packages.

### Related Rules
`EL-CORE-001`

### Exceptions
None.

### Confidence
HIGH (Observed & Verified)

---

## EL-CORE-004 — Roy Osherove Test Naming Standard

### Rule
All unit, integration, architecture, and performance test methods must strictly adopt the naming pattern `[UnitOfWork]_[ScenarioUnderTest]_[ExpectedBehavior]`. Diagnostic rules `IDE1006` and `CA1707` are intentionally suppressed in test suites.

### Classification
MANDATORY

### Scope
All test projects (`tests/**/*.csproj`)

### Evidence
`Directory.Build.props:L38`:
```xml
<NoWarn Condition="$(MSBuildProjectDirectory.Contains('tests'))">$(NoWarn);CA1707;IDE1006</NoWarn>
```
`dotnet-result/tests/EricksonLopez.Result.Tests/Core/Combinators/ResultExtensionsBindTests.cs`:
```csharp
[Fact]
public async Task Bind_Sync_Success_CompletedTask_ReturnsMappedValue()
```

### Code Example
```csharp
[Fact]
public async Task ExecuteAsync_WhenConcurrentCollisionOccurs_RetriesAndSucceeds()
{
    // Arrange ...
    // Act ...
    // Assert ...
}
```

### Why
Under Principle 12 (*Tests are executable contracts*), tests are living specifications. Method names appear directly in CI build logs, pull request annotations, and Stryker mutation testing reports. Semantic delimiters (`_`) guarantee human readability.

### Consequences
Crystal-clear failure diagnostics in CI pipelines without inspecting test method source code.

### Violation
```csharp
// FORBIDDEN: Arbitrary or vague test method name
[Fact]
public void Test1() { /* Arrange, Act, Assert */ }

[Fact]
public void ShouldWork() { /* Arrange, Act, Assert */ }
```

### Validation
Compiler warning suppression check and Roslyn naming analyzer in test projects.

### Related Packages
`EricksonLopez.Result.Testing`, all test suites.

### Related Rules
`EL-TEST-001`, `EL-TEST-002`

### Exceptions
None.

### Confidence
HIGH (Observed & Verified)
