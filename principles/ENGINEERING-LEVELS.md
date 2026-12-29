# ENGINEERING LEVELS & COMPETENCY PROGRESSION

> **Authority:** Technical Competency Framework for Engineers building on `EricksonLopez.*`  
> **Status:** RATIFIED CANONICAL STANDARD  

---

## 1. Overview & Progression Hierarchy

The EricksonLopez Engineering Levels define the exact technical capabilities, package mastery, architectural responsibilities, and anti-pattern recognition required at each stage of engineering seniority.

```
Level 0: Foundation (BCL, Structs, Result Monad)
  └── Level 1: Domain Modeling (DDD Invariants, Primitives, Value Objects)
        └── Level 2: Application CQRS (Mediator Struct Dispatch, Validation)
              └── Level 3: Persistence & Dapper (PostgreSQL, UNNEST, RLS)
                    └── Level 4: Reliability & Outbox (Idempotency, Inbox, Polly)
                          └── Level 5: Distributed Coordination (Advisory Locks, Sagas)
                                └── Level 6: Security & PKI (AES-256-GCM, HSM, SAML2)
                                      └── Level 7: High-Performance & Allocations (Span, Memory)
                                            └── Level 8: Compiler & Roslyn (SourceGen, Analyzers)
                                                  └── Level 9: Enterprise Architecture (Coevolution)
                                                        └── Level 10: Master Architect (Ecosystem Vision)
```

---

## 2. Level Specifications

### LEVEL 0 — Foundation
- **Core Knowledge:** C# 14 type system, value vs reference types, struct memory layouts, functional error handling, explicit imports, nullability.
- **Key Packages:** `EricksonLopez.Result`, `EricksonLopez.Result.Generic`, `EricksonLopez.Result.Maybe`.
- **Practices:** Zero exceptions for business flow; explicit `Result<T>` propagation; zero unhandled errors.
- **Forbidden Anti-Patterns:** Catching exceptions to control business logic; returning `null` instead of `Maybe<T>`.
- **Evidence Criteria:** 100% pass on Result suite; zero trim warnings in AOT smoke tests.

### LEVEL 1 — Domain Core
- **Core Knowledge:** Domain-Driven Design (DDD), aggregate boundaries, entity lifecycle, invariant enforcement, strongly typed IDs.
- **Key Packages:** `EricksonLopez.SharedKernel`, `EricksonLopez.DomainPrimitives`, `EricksonLopez.ValueObjects`, `EricksonLopez.Specification`.
- **Practices:** Encapsulated aggregate roots; immutable value objects with validated factories; declarative specifications.
- **Forbidden Anti-Patterns:** Anemic domain models; public property setters on entities; passing infrastructure types into Domain.
- **Evidence Criteria:** Complete domain unit test coverage using NSubstitute and Roy Osherove naming.

### LEVEL 2 — Application CQRS
- **Core Knowledge:** CQRS segregation, command handlers vs query handlers, mediator pipelines, pre-handler validation.
- **Key Packages:** `EricksonLopez.Mediator`, `EricksonLopez.Validation`, `EricksonLopez.Mediator.FluentValidation`, `EricksonLopez.Pagination`, `EricksonLopez.Mapper`.
- **Practices:** Zero-allocation struct mediator dispatch; pipeline behaviors returning `Result<T>.Failure`; keyset pagination.
- **Forbidden Anti-Patterns:** Adopting external `MediatR` (prohibited); god handlers coordinating multiple transactions; leaking domain entities in API contracts.
- **Evidence Criteria:** Compile-time mediator registration via generator; 100% test isolation.

### LEVEL 3 — Persistence & High-Throughput SQL
- **Core Knowledge:** PostgreSQL 17 execution plans, Dapper connection lifecycle, parameter binding, UNNEST bulk arrays, Multi-Tenancy RLS.
- **Key Packages:** `EricksonLopez.DapperExtensions`, `EricksonLopez.DapperExtensions.PostgreSql`, `EricksonLopez.MultiTenancy.Dapper`, `EricksonLopez.SqlBuilder`.
- **Practices:** Explicit raw SQL over Dapper; batching inserts via `UNNEST`; injecting `SET LOCAL app.current_tenant_id` on every connection.
- **Forbidden Anti-Patterns:** Entity Framework Core adoption; loop inserts (`INSERT INTO` in foreach); missing RLS policy on tenant tables.
- **Evidence Criteria:** Benchmark demonstrating 10x throughput improvement using UNNEST; integration tests with Testcontainers.

### LEVEL 4 — Reliability & Transactional Messaging
- **Core Knowledge:** Dual-write problem, at-least-once delivery, transactional outbox pattern, idempotent message consumers.
- **Key Packages:** `EricksonLopez.Outbox`, `EricksonLopez.Inbox`, `EricksonLopez.Idempotency`, `EricksonLopez.Transaction`.
- **Practices:** Enlisting outbox records inside the business transaction; SHA-256 fingerprinting for idempotency leases; consumer deduplication.
- **Forbidden Anti-Patterns:** Publishing events directly to network broker inside database transaction; fire-and-forget publishing without outbox.
- **Evidence Criteria:** Stress tests verifying zero duplicate processing during simulated network timeouts and process crashes.

### LEVEL 5 — Distributed Systems & Concurrency
- **Core Knowledge:** Optimistic concurrency control (OCC), distributed locks, saga process managers, compensating transactions.
- **Key Packages:** `EricksonLopez.Concurrency`, `EricksonLopez.DistributedLock.PostgreSql`, `EricksonLopez.Processes`, `EricksonLopez.Resilience`.
- **Practices:** CAS version validation with `IVersionedEntity`; PostgreSQL advisory locks (`pg_try_advisory_xact_lock`); state machine sagas.
- **Forbidden Anti-Patterns:** Conflating distributed locks with OCC; infinite retry loops; distributed 2-phase commits across microservices.
- **Evidence Criteria:** Concurrency race condition tests validating zero lost updates under 100 parallel threads.

### LEVEL 6 — Security Engineering & Cryptography
- **Core Knowledge:** Authenticated symmetric encryption, envelope encryption, ZeroMemory disposal, PKCS#11 HSM, XML-DSig, SSRF defense, SAML2, WebAuthn.
- **Key Packages:** `EricksonLopez.Security.Cryptography`, `EricksonLopez.Security.Network`, `EricksonLopez.Security.Saml2`, `EricksonLopez.Xml.Validation`.
- **Practices:** AES-256-GCM authenticated envelopes; immediate `CryptographicOperations.ZeroMemory` disposal; strict Anti-XXE schema validation.
- **Forbidden Anti-Patterns:** AES-CBC mode without authentication; storing secrets in plain memory; trusting unvalidated client XML; SSRF vulnerable HTTP calls.
- **Evidence Criteria:** Cryptographic round-trip tests, Anti-XXE payload tests, XSW 1..8 attack simulation suites.

### LEVEL 7 — Performance Engineering & Low Allocation
- **Core Knowledge:** GC generations, allocation profiling, `Span<T>`, `ReadOnlySpan<T>`, `Memory<T>`, `ArrayPool<T>`, zero-allocation string parsing.
- **Key Packages:** All foundation libraries, BenchmarkDotNet harnesses.
- **Practices:** Zero-allocation hot paths; struct enumerators; pooling buffers; stackalloc for small buffers.
- **Forbidden Anti-Patterns:** Boxing value types; LINQ inside tight loops; excessive string concatenations in hot paths.
- **Evidence Criteria:** BenchmarkDotNet results showing 0 B allocated on critical paths; zero GC Gen 0 collections.

### LEVEL 8 — Compiler Engineering & Roslyn
- **Core Knowledge:** Roslyn compiler platform, Incremental Generators (`IIncrementalGenerator`), SyntaxReceiver, SemanticModel, DiagnosticAnalyzers.
- **Key Packages:** `*.Generators`, `*.Analyzers`.
- **Practices:** Formatting emitted code with clean indentation and `#nullable enable`; caching compilation symbols; diagnostic analyzers for architectural rules.
- **Forbidden Anti-Patterns:** Minified or unreadable emitted code; runtime reflection fallback; unbounded memory retention in generator pipelines.
- **Evidence Criteria:** Automated tests verifying incremental generator caching behavior and analyzer diagnostic reporting.

### LEVEL 9 — Enterprise Architecture & Governance
- **Core Knowledge:** Bounded context mapping, platform-consumer coevolution, backward compatibility, package tier segregation, migration phase-gates.
- **Key Packages:** Ecosystem Master Inventory, Architectural Decision Records (ADRs).
- **Practices:** Enforcing unidirectional dependency flow; eradicating duplicate consumer implementations; managing multi-repo release trains.
- **Forbidden Anti-Patterns:** Permitting consumer-specific domain logic in platform packages; circular package dependencies.
- **Evidence Criteria:** Automated BCL `System.Reflection` architecture tests passing across all platform projects and 27 public MIT libraries.

### LEVEL 10 — Master Systems Strategist
- **Core Knowledge:** Holistic systems theory, organizational technology strategy, uncompromising engineering rigor, radical candor.
- **Key Responsibilities:** Setting the 10-year technological vision; defining non-negotiable quality gates; mentoring staff and principal engineers.
- **Behavioral Mandate:** Zero complacency, relentless rigor, action-oriented execution, adherence to EricksonLopez principles.
