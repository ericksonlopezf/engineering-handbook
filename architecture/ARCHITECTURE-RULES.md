# ARCHITECTURE RULES & VERIFIABLE CONSTRAINTS

> **Authority:** Machine-Verifiable Architectural Constraints  
> **Status:** RATIFIED & ENFORCED via Roslyn Analyzers and Architecture Tests  

---

## 1. Verifiable Architecture Rules Catalog

## EL-ARCH-002 — Domain Dependencies Strictly Isolated

### Rule
The Domain project must not reference any Infrastructure, Presentation, or Database packages. Allowed dependencies are strictly limited to Tier 0 and Tier 1 foundational primitives.

### Classification
MANDATORY

### Scope
`*.Domain.csproj`

### Evidence
`dotnet-shared-kernel/src/EricksonLopez.SharedKernel/EricksonLopez.SharedKernel.csproj`: Zero package references to external frameworks.

### Why
Guarantees domain model longevity, framework portability, and testability in pure memory without database dependencies.

### Violation
Adding `Dapper`, `Npgsql`, or `Microsoft.AspNetCore.*` to a Domain project.

### Validation
BCL `System.Reflection` architecture rule:
```csharp
[Fact]
public void DomainAssembly_WhenInspected_MustNotReferenceInfrastructureOrPresentation()
{
    var referenced = typeof(Product).Assembly.GetReferencedAssemblies();
    Assert.DoesNotContain(referenced, a =>
        a.Name is not null &&
        (a.Name.Contains(".Infrastructure", StringComparison.Ordinal) ||
         a.Name.Contains(".Presentation", StringComparison.Ordinal)));
}
```

### Related Rules
`EL-ARCH-001`, `EL-DDD-001`

---

## EL-ARCH-003 — One Aggregate Root per Transaction

### Rule
A single command handler execution and its database transaction must mutate at most ONE Aggregate Root. Inter-aggregate coordination must be executed asynchronously via Domain Events, Integration Events, or Saga Process Managers.

### Classification
STRONGLY RECOMMENDED

### Scope
Application Command Handlers (`ICommandHandler<TCommand, TResult>`)

### Evidence
`dotnet-transaction/docs/adr/adr-001-transaction-boundary-ownership.md`

### Why
Adheres to DDD consistency boundary principles. Mutating multiple aggregates inside a single database transaction creates massive database contention, lock escalation, and distributed deadlocks under high concurrency.

### Violation
A command handler injecting multiple repositories and calling `UpdateAsync` on multiple distinct aggregate roots within the same transaction scope.

### Validation
Architecture test scanning handler methods for multiple distinct repository mutation calls.

### Related Rules
`EL-TX-001`, `EL-DDD-002`

---

## EL-ARCH-004 — Infrastructure Implements Application Contracts

### Rule
All repository, unit of work, and external service interfaces must be declared in the Application or Domain layers. Infrastructure projects may only contain concrete implementations (adapters).

### Classification
MANDATORY

### Scope
All `Infrastructure` and `Application` projects.

### Evidence
`dotnet-enterprise-api/src/EnterpriseApi.Application/Common/Interfaces/IProductRepository.cs` vs `dotnet-enterprise-api/src/EnterpriseApi.Infrastructure/Persistence/Repositories/ProductRepository.cs`.

### Why
Preserves the Inversion of Control principle (DIP). Allows the core business application to be compiled, tested, and verified independently of any concrete database provider.

### Violation
Defining `ICustomerRepository` directly inside `Infrastructure` and referencing Infrastructure from Application.

### Validation
BCL `System.Reflection` interface residence check.

### Related Rules
`EL-ARCH-001`
