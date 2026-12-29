# DOMAIN RULEBOOK & INVARIANTS

> **Authority:** Domain Boundary Law for EricksonLopez Ecosystem  
> **Classification:** MANDATORY ARCHITECTURAL RULES  

---

## EL-DDD-001 — Domain Model Encapsulation & Pure Factories

### Rule
All Aggregate Roots and Value Objects must forbid parameterless public constructors. Creation must pass through explicit static factory methods returning `Result<T>` that enforce domain invariants.

### Classification
MANDATORY

### Scope
`*.Domain` projects.

### Evidence
`dotnet-value-objects/src/EricksonLopez.ValueObjects/Money.cs`:
```csharp
public sealed class Money : ValueObject
{
    private Money(decimal amount, Currency currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public static Result<Money> Create(decimal amount, Currency currency)
    {
        if (amount < 0)
            return Result<Money>.Failure(DomainErrors.Money.NegativeAmount);
        if (currency is null)
            return Result<Money>.Failure(DomainErrors.Money.NullCurrency);

        return Result<Money>.Success(new Money(amount, currency));
    }
}
```

### Why
Adheres to Principle 1 (*Correctness over convenience*). Prevents entities from ever existing in an invalid state. Makes illegal domain states unrepresentable.

### Consequences
Callers cannot bypass validation. Tests cannot construct broken objects.

### Violation
```csharp
// FORBIDDEN: Anemic object with public setters
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; } // Can be null or invalid!
}
```

### Validation
Roslyn Analyzers `ELVO001` (`ValueObjectConstructorAnalyzer`) and `ELVO002` (`ValueObjectFactoryAnalyzer`).

---

## EL-DDD-002 — Domain Purity (Zero External Dependencies)

### Rule
Domain assemblies must not reference any database, persistence, serialization, HTTP, or framework libraries. Pure domain logic must execute entirely in memory.

### Classification
MANDATORY

### Scope
All `*.Domain` projects.

### Evidence
`dotnet-shared-kernel/src/EricksonLopez.SharedKernel/EricksonLopez.SharedKernel.csproj`.

### Why
Insulates core business rules from external technology churn. Guarantees 100% deterministic unit testing without testcontainers or mocks.

### Violation
Adding `[JsonPropertyName("id")]` or `[Table("orders")]` annotations directly to domain entities.

### Validation
BCL `System.Reflection` architecture test checking package references in Domain.

---

## EL-DDD-003 — Domain Events are Immutable Facts

### Rule
Domain events represent historical business occurrences. They must be declared as `readonly record struct` or immutable `record class` with past-tense naming (e.g. `OrderPlacedDomainEvent`).

### Classification
MANDATORY

### Scope
`IDomainEvent` implementations.

### Evidence
`dotnet-events/src/EricksonLopez.Events.Contracts/Contracts/IDomainEvent.cs`.

### Code Example
```csharp
public readonly record struct OrderConfirmedDomainEvent(
    OrderId OrderId,
    CustomerId CustomerId,
    Money TotalAmount,
    DateTimeOffset OccurredOnUtc) : IDomainEvent;
```

### Why
Events are facts that happened in the past and cannot be altered or retracted. Struct records eliminate heap allocations during event dispatch.
