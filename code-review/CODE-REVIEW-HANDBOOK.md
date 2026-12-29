# CODE REVIEW HANDBOOK & PULL REQUEST STANDARD

> **Authority:** Pull Request Inspection Standard for EricksonLopez Ecosystem  
> **Status:** MANDATORY REVIEW PROTOCOL  

---

## 1. Review Checklist by Layer

Every Pull Request must be audited across the following ten dimensions:

### 1. Architectural Boundaries
- [ ] Dependency direction respected (Domain <- Application <- Infrastructure <- Presentation).
- [ ] No direct persistence or framework references in Domain.
- [ ] No MediatR references; uses `EricksonLopez.Mediator`.
- [ ] No Entity Framework Core references; uses Dapper.

### 2. Domain & DDD
- [ ] Entities have private constructors; instantiations pass through static factory returning `Result<T>`.
- [ ] Value objects are immutable records or readonly record structs.
- [ ] Domain invariants are enforced inside aggregate boundaries.

### 3. Application & CQRS
- [ ] Commands mutate state; Queries are strictly read-only.
- [ ] Handlers accept and propagate `CancellationToken`.
- [ ] Pre-handler validation returns `Result<T>.Failure`.

### 4. Persistence & SQL
- [ ] Bulk inserts (>5 records) use PostgreSQL `UNNEST`.
- [ ] All queries are parameterized; zero string interpolation in SQL.
- [ ] Multi-tenant queries execute `SET LOCAL app.current_tenant_id`.

### 5. Security & Cryptography
- [ ] Sensitive byte buffers cleared with `CryptographicOperations.ZeroMemory`.
- [ ] XML parsers prohibit DTDs (`DtdProcessing.Prohibit`, `XmlResolver = null`).
- [ ] Outgoing webhooks guarded by `SafeSocketsHttpHandler` (SSRF defense).

### 6. Performance & Memory
- [ ] Hot path methods use `ValueTask<Result<T>>` or `readonly struct`.
- [ ] Large buffers rented from `ArrayPool<T>.Shared`.
- [ ] Keyset pagination used for large queries.

### 7. Native AOT & Trimming
- [ ] Zero unannotated reflection (`Type.GetType`, `MethodInfo.Invoke`).
- [ ] JSON serialization uses source generators (`[JsonSerializable]`).
- [ ] Project compiles with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`.

### 8. Testing Quality Gate
- [ ] Test names follow Roy Osherove pattern: `Method_Scenario_Result` (`ADR-038`).
- [ ] 1:1 structural symmetry between `src/` and `tests/`.
- [ ] Stryker mutation score satisfies `ADR-064` (`thresholds.break >= 95%` across all Tiers `T0`–`T5`, `concurrency <= 2`, zero `ignore-mutations`).

### 9. Build Invariants
- [ ] `<TargetFramework>net10.0</TargetFramework>` enforced (`netstandard2.0` exclusively for Roslyn Analyzer/Generator projects; `net8.0`/`net9.0` prohibited).
- [ ] `<ImplicitUsings>disable</ImplicitUsings>`, `<LangVersion>14.0</LangVersion>`, and `<AnalysisLevel>10.0-recommended</AnalysisLevel>` enforced; zero `GlobalUsings.cs` or `<Using Include>`.
- [ ] Exact `Count == 1` top-level type per `.cs` file in `src/` (no `0`-type tombstones or manual `partial` splits).
- [ ] Zero `[Obsolete]` attributes in `src/`.
- [ ] Assembly signed with `EricksonLopez.snk` (or preserved family `.snk` key).
- [ ] Author and Company metadata reads `Erickson Lopez` (pure ASCII).

### 10. Documentation
- [ ] Breaking changes documented in ADR and `docs/migration-guide.md`.
- [ ] All Markdown files under `docs/` use lowercase `kebab-case.md`.
- [ ] Public API methods have XML doc comments explaining errors and invariants (`CS1591` = 0).

---

## 2. Concrete Examples: Good vs Bad vs Why

### Example 1: Domain Entity Creation
- **BAD:** `var customer = new Customer { Name = name, Email = email };`
  - *Why:* Bypasses validation, permits invalid domain state, violates encapsulation.
- **GOOD:** `var customerResult = Customer.Create(name, email);`
  - *Why:* Enforces email format, name bounds, returns explicit `Result<Customer>`.

### Example 2: Bulk Database Insertion
- **BAD:** `foreach (var item in items) { await conn.ExecuteAsync("INSERT ...", item); }`
  - *Why:* N database round-trips, network latency multiplication, transaction log bloat.
- **GOOD:** `await conn.BulkInsertAsync(sql, parameters, tx, cancellationToken: ct);`
  - *Why:* Single round-trip using PostgreSQL `UNNEST`, streams typed `NpgsqlParameter[]` arrays built via `BulkParameters<T>` directly.
