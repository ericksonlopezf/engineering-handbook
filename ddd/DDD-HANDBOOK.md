# DOMAIN-DRIVEN DESIGN (DDD) HANDBOOK

> **Authority:** Domain-Driven Design Standards derived from `dotnet-shared-kernel`, `dotnet-domain-primitives`, and `dotnet-value-objects`  
> **Status:** CANONICAL ARCHITECTURAL SPECIFICATION  
> **Target Framework:** .NET 10 / C# 14 / Native AOT  

---

## 1. Tactical DDD Patterns in EricksonLopez

The EricksonLopez ecosystem provides a rich, strongly-typed domain modeling infrastructure designed for maximum type safety, immutability, zero-allocation runtime performance, and compile-time verification.

```
┌────────────────────────────────────────────────────────┐
│                     AGGREGATE ROOT                     │
│  Entity<TId> + IAggregateRoot + Version                │
│                                                        │
│  ┌────────────────────────┐  ┌──────────────────────┐  │
│  │   STRONGLY TYPED ID    │  │     VALUE OBJECTS    │  │
│  │   IStrongId<Self,Guid> │  │  Money, Email, Percent │  │
│  └────────────────────────┘  └──────────────────────┘  │
│                                                        │
│  ┌────────────────────────┐  ┌──────────────────────┐  │
│  │    INTERNAL ENTITIES   │  │    DOMAIN EVENTS     │  │
│  │    OrderLine, TaxItem  │  │    OrderPlacedEvent  │  │
│  └────────────────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

## 2. Core Tactical Elements

### 2.1 Entities (`Entity<TId>`)
- **Definition:** An object defined by its continuous thread of identity rather than its attributes.
- **Base Class:** `EricksonLopez.SharedKernel.Entity<TId>`.
- **Invariants:**
  - Must have a strongly typed identifier (`IStrongId<TSelf, TValue>`).
  - Equality is determined solely by identity and type (`Id.Equals(other.Id)`).
  - Internal state mutators must be encapsulated (private/protected setters or methods).
- **When to Use:** Whenever a domain concept has lifecycle, state transitions, and unique identity (e.g., `Customer`, `Order`, `Invoice`).
- **When NOT to Use:** When the concept is defined entirely by its attributes without an identity lifecycle (use a Value Object instead).

### 2.2 Aggregate Roots (`AggregateRoot<TId>`)
- **Definition:** The root entity of a consistency boundary. External references may only reference the Aggregate Root directly; internal entities cannot be referenced from the outside.
- **Base Class:** `EricksonLopez.SharedKernel.AggregateRoot<TId>`.
- **Invariants:**
  - Manages internal domain events (`RaiseDomainEvent(IDomainEvent)`).
  - Enforces all business invariants across its child entities.
  - Implements `IVersionedEntity` (`long Version { get; }`) for optimistic concurrency control (OCC).
- **Consistency Boundary:** Exactly one Aggregate Root per transaction (Rule `EL-ARCH-003`).

### 2.3 Value Objects
- **Definition:** Immutable concepts defined entirely by their structural values. Two value objects with identical properties are equal.
- **Base Classes:** `EricksonLopez.ValueObjects.ValueObject` or `readonly record struct`.
- **Invariants:**
  - Absolute immutability. Mutation creates a new instance.
  - Construction must pass through a static factory method returning `Result<TValueObject>`.
  - Zero unvalidated public constructors.
- **Examples in Ecosystem:** `Money` (Amount, Currency), `EmailAddress`, `TaxId`, `Percentage`.

### 2.4 Strongly-Typed Identifiers (`IStrongId<TSelf, TValue>`)
- **Definition:** Type-safe wrappers around primitive keys (Guid, long, int) preventing primitive obsession and accidental transposition.
- **Generator:** `[StrongId<TValue>]` from `EricksonLopez.DomainPrimitives` and `EricksonLopez.DomainPrimitives.Generators`.
- **Example:**
```csharp
[StrongId<Guid>]
public readonly partial record struct CustomerId;
```
- **Generated Capabilities:** Compile-time `IStrongId<CustomerId, Guid>`, `IGuidStrongId<CustomerId>`, `IEquatable<CustomerId>`, Dapper type handlers, `System.Text.Json` converter.

### 2.5 Domain Specifications (`ISpecification<T>`)
- **Definition:** Encapsulated predicate and query criteria defined in the domain layer.
- **Base Contract:** `EricksonLopez.Specification.ISpecification<T>`.
- **Combinators:** Strongly typed boolean algebra: `.And()`, `.Or()`, `.Not()`.

### 2.6 Domain Events vs Integration Events
| Feature | Domain Event (`IDomainEvent`) | Integration Event (`IIntegrationEvent`) |
| :--- | :--- | :--- |
| **Scope** | In-process, synchronous or same-transaction | Cross-process, distributed, asynchronous |
| **Contract** | `EricksonLopez.Events.Contracts.IDomainEvent` (base record `EricksonLopez.SharedKernel.DomainEvent`) | `EricksonLopez.Events.Contracts.IIntegrationEvent` |
| **Payload** | Rich domain objects allowed | Serialized primitives, CloudEvents v1.0 standard |
| **Publishing** | Aggregate internal list, dispatched on commit | Transactional Outbox pattern (`EricksonLopez.Outbox`) |
