# EVIDENCE CATALOG & ARCHITECTURAL TRACEABILITY MATRIX

> **Authority:** Forensic Evidence Linking Rules directly to Ecosystem Source Code and Tests  
> **Traceability Path:** `RULE` ──► `PACKAGE` ──► `PROJECT` ──► `FILE` ──► `TEST CONTRACT`  

---

## 1. Traceability Matrix

| Rule ID | Rule Title | Implementing Package | Source File & AST Anchor | Test Verification Suite |
| :--- | :--- | :--- | :--- | :--- |
| **`EL-CORE-001`** | Explicit Imports Mandatory | Global Build Standard | `Directory.Build.props:L18` | All test projects compile with `ImplicitUsings=disable` |
| **`EL-CORE-002`** | Strong-Name Signing Mandatory | Global Build Standard | `Directory.Build.props`, `EricksonLopez.snk` | CI cryptographic verification |
| **`EL-CORE-003`** | ASCII Company & Author Identity | Global Build Standard | `Directory.Build.props:L7-L9` | Packaging metadata validation |
| **`EL-CORE-004`** | Roy Osherove Test Naming Standard (`ADR-038`) | Testing Framework | `Directory.Build.props:L50` | `EricksonLopez.Result.Tests` |
| **`EL-CORE-005`** | Single Top-Level Type Per File (`Count == 1`) | Global Structural Standard | `scripts/verify-compliance.ps1` | All 29 library repos compliance gates |
| **`EL-ARCH-001`** | Domain Entity Leakage Prohibited | `EricksonLopez.Mapper` | `dotnet-enterprise-api/src/EnterpriseApi.Application/Products/Queries/ProductDto.cs` | `EnterpriseApi.Tests.Unit` |
| **`EL-ARCH-002`** | Domain Dependencies Strictly Isolated | `EricksonLopez.SharedKernel` | `dotnet-shared-kernel/src/EricksonLopez.SharedKernel/EricksonLopez.SharedKernel.csproj` | `EricksonLopez.SharedKernel.ArchitectureTests` |
| **`EL-ARCH-003`** | One Aggregate Root per Transaction | `EricksonLopez.Transaction` | `dotnet-transaction/docs/adr/adr-001-transaction-boundary-ownership.md` | `EricksonLopez.Transaction.ArchitectureTests` |
| **`EL-RES-001`** | Exceptions Banned for Control Flow | `EricksonLopez.Result` | `dotnet-result/src/EricksonLopez.Result/Result.cs` | `EricksonLopez.Result.Tests` (100% Green) |
| **`EL-RES-002`** | Functional Composition (Bind, Map) | `EricksonLopez.Result` & `EricksonLopez.Result.Generic` | `dotnet-result/src/EricksonLopez.Result/ResultExtensions.cs` & `EricksonLopez.Result.Generic/Result.Generic.cs` | `EricksonLopez.Result.Tests` |
| **`EL-APP-001`** | Zero-Allocation Mediator Dispatch | `EricksonLopez.Mediator` | `dotnet-mediator/src/EricksonLopez.Mediator/IMediator.cs` | `EricksonLopez.Mediator.UnitTests` |
| **`EL-APP-002`** | Pre-Handler Validation Pipeline (`ADR-048`) | `EricksonLopez.Validation` & `EricksonLopez.Mediator.FluentValidation` | `dotnet-mediator/src/EricksonLopez.Validation` | `EricksonLopez.Validation.Tests` |
| **`EL-INFRA-001`**| PostgreSQL UNNEST Bulk Operations | `EricksonLopez.DapperExtensions.PostgreSql` | `dotnet-dapper-extensions/src/EricksonLopez.DapperExtensions.PostgreSql/Bulk/BulkExtensions.cs` | Integration tests with PostgreSQL |
| **`EL-INFRA-002`**| Parameterized SQL Mandatory | `EricksonLopez.SqlBuilder` | `dotnet-sql-builder/src/EricksonLopez.SqlBuilder/Sql.cs` | `EricksonLopez.SqlBuilder.UnitTests` |
| **`EL-TENANT-001`**| SET LOCAL app.current_tenant_id | `EricksonLopez.MultiTenancy.PostgreSql` & `EricksonLopez.MultiTenancy.Dapper` | `dotnet-multitenancy/src/EricksonLopez.MultiTenancy.PostgreSql/PostgreSqlRlsExtensions.cs` | MultiTenancy RLS integration tests |
| **`EL-ASYNC-001`**| IVersionedEntity on Aggregates | `EricksonLopez.Concurrency.Abstractions` | `dotnet-concurrency/src/EricksonLopez.Concurrency.Abstractions/IVersionedEntity.cs` | `EricksonLopez.Concurrency.UnitTests` |
| **`EL-ASYNC-002`**| Atomic Dapper OCC Execution | `EricksonLopez.Concurrency.Dapper` | `dotnet-concurrency/src/EricksonLopez.Concurrency.Dapper/ConcurrencyDapperExtensions.cs` | `EricksonLopez.Concurrency.IntegrationTests` |
| **`EL-TX-001`** | Transaction Boundary at Command Handler| `EricksonLopez.Transaction.Mediator` | `dotnet-transaction/src/EricksonLopez.Transaction.Mediator/TransactionPipelineBehavior.cs` | `EricksonLopez.Transaction.Tests` |
| **`EL-OUTBOX-001`**| Advisory Locking Outbox Sweeper | `EricksonLopez.Outbox.Storage.PostgreSql` | `dotnet-outbox/src/EricksonLopez.Outbox.Storage.PostgreSql/PostgreSqlOutboxRepository.cs` | Outbox concurrency stress tests |
| **`EL-IDEMP-001`**| IIdempotentRequest on Financial Cmds | `EricksonLopez.Idempotency.Mediator` | `dotnet-idempotency/src/EricksonLopez.Idempotency.Mediator/IIdempotentRequest.cs` | `EricksonLopez.Idempotency.Tests` |
| **`EL-SEC-001`** | AES-256-GCM & ZeroMemory Disposal | `EricksonLopez.Security.Cryptography` | `dotnet-security/src/EricksonLopez.Security.Cryptography/Encryption/AesGcmAuthenticatedEncryptionEngine.cs` | Security crypto round-trip tests |
| **`EL-SEC-002`** | Strict Anti-XXE by Default | `EricksonLopez.Xml.Validation` | `dotnet-xml/src/EricksonLopez.Xml.Validation/XmlSchemaValidator.cs` | 15/15 XXE attack simulation tests |
| **`EL-SEC-003`** | SSRF SafeSocketsHttpHandler | `EricksonLopez.Security.Network` | `dotnet-security/src/EricksonLopez.Security.Network/SafeSocketsHttpHandler.cs` | Network CIDR blocking tests |
| **`EL-PERF-001`**| Struct Monads on Hot Paths | `EricksonLopez.Result` | `dotnet-result/src/EricksonLopez.Result/Result.cs` | BenchmarkDotNet 0-allocation profile |
| **`EL-PERF-003`**| Keyset Pagination over OFFSET | `EricksonLopez.Pagination.Dapper` | `dotnet-pagination/src/EricksonLopez.Pagination.Dapper/DbConnectionCursorExtensions.cs` | postgresql-lab benchmarks (0.31ms) |
| **`EL-AOT-001`** | Formatted Emitted Code Mandatory | Roslyn Source Generators | `dotnet-domain-primitives/src/EricksonLopez.DomainPrimitives.Generators/StrongIdGenerator.cs` | Source generator output format tests |
