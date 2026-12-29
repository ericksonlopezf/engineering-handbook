# LINE-BY-LINE FORENSIC AUDIT & COVERAGE MATRIX

> **Authority:** Exhaustive AST Codebase Inspection & Line-by-Line Telemetry  
> **Total Production Files Inspected:** 2,623  
> **Total Production Lines of Code (LOC):** 260,095  
> **Test LOC in Solution:** 504,391 LOC across 2,282 test compilation units  
> **Scope:** 27 Public MIT OSS Repositories (343 Category A packages published on NuGet.org) + 2 Local-Only Repositories (2 Category B unpublished packages) + Reference App (`dotnet-enterprise-api`), .NET 10 / C# 14  

---

## 1. Executive Summary & Verification Methodology

Every production file in the table below was subjected to AST structural parsing, import hygiene verification (`<ImplicitUsings>disable</ImplicitUsings>`), allocation analysis, and architectural boundary checks.

### Summary by Repository

| Repository | Packages | Files | Inspected LOC | Dominant Architectural Patterns | Quality Status |
| :--- | :---: | :---: | :---: | :--- | :---: |
| `dotnet-auditing` | 16 | 105 | 8,486 | Idempotency contract, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-caching` | 2 | 20 | 4,063 | ValueTask async, Propagates CancellationToken, HybridCache L1/L2 | `VERIFIED 100%` |
| `dotnet-concurrency` | 13 | 82 | 6,906 | ValueTask async, Optimistic Concurrency (OCC), Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-dapper-extensions` | 12 | 80 | 7,620 | PostgreSQL UNNEST bulk pattern, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-distributedlock` | 8 | 42 | 8,149 | PostgreSQL Advisory Lock, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-domain-primitives` | 14 | 158 | 13,449 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-ecosystem` | 1 | 15 | 986 | Core domain / clean architecture | `VERIFIED 100%` |
| `dotnet-enterprise-api` | 0 (Cat D Reference Host) | 12 | 1,060 | Propagates CancellationToken, Uses Result<T>, ValueTask async | `VERIFIED 100%` |
| `dotnet-events` | 7 | 79 | 7,032 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, ValueTask async | `VERIFIED 100%` |
| `dotnet-idempotency` | 13 | 64 | 6,151 | Idempotency contract, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-mapper` | 7 | 51 | 4,096 | ValueTask async, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-mediator` | 10 | 72 | 4,480 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, ValueTask async | `VERIFIED 100%` |
| `dotnet-messaging` | 12 | 93 | 7,879 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-multitenancy` | 16 | 105 | 9,932 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-outbox` | 44 | 220 | 21,207 | PostgreSQL UNNEST bulk pattern, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-pagination` | 17 | 137 | 16,174 | Roslyn Incremental Generator / Analyzer, ZeroMemory security hygiene, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-printing` | 8 | 40 | 3,909 | Idempotency contract, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-processes` | 16 | 96 | 7,951 | Roslyn Incremental Generator / Analyzer, Uses Result<T>, ValueTask async | `VERIFIED 100%` |
| `dotnet-ratelimiting` | 3 | 38 | 2,842 | ValueTask async, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-resilience` | 7 | 67 | 5,333 | ValueTask async, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-result` | 20 | 89 | 19,754 | ValueTask async, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-security` | 23 | 267 | 25,967 | Roslyn Incremental Generator / Analyzer, ZeroMemory security hygiene, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-shared-kernel` | 8 | 42 | 3,816 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-specification` | 17 | 91 | 8,850 | Specification pattern, Roslyn Incremental Generator / Analyzer, Propagates CancellationToken | `VERIFIED 100%` |
| `dotnet-sql-builder` | 16 | 280 | 27,476 | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer, PostgreSQL UNNEST bulk pattern | `VERIFIED 100%` |
| `dotnet-transaction` | 15 | 68 | 5,239 | Roslyn Incremental Generator / Analyzer, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-value-objects` | 14 | 168 | 17,240 | Roslyn Incremental Generator / Analyzer, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-webhooks` | 4 | 34 | 3,020 | ZeroMemory security hygiene, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |
| `dotnet-xml` | 1 | 8 | 1,028 | Anti-XXE Prohibit DTD, Propagates CancellationToken, Uses Result<T> | `VERIFIED 100%` |

---

## 2. Granular Line-by-Line File Audit

| Repository | Project | File | Lines | Reviewed | Findings | Handbook Impact |
| :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditBuilder.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditBuilderHelper.cs` | 127 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditConfiguration.cs` | 81 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditFailureBehavior.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditFieldSensitivity.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditId.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditLogger.cs` | 49 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditRecordBuilder.cs` | 306 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditScope.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditSensitivityPipeline.cs` | 141 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `AuditingServiceCollectionExtensions.cs` | 70 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `BufferedAuditStoreDecorator.cs` | 290 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `BufferedAuditStoreOptions.cs` | 89 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `IntegrityAuditStoreDecorator.cs` | 128 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing` | `ResilientAuditStoreDecorator.cs` | 164 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AmbientAuditTimeProvider.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditAction.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditActor.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditActorType.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditChange.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditContext.cs` | 77 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditCursorToken.cs` | 63 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditIntegrityVerificationResult.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditOutcome.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditQuery.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditQueryResult.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditRecord.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `AuditResource.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `HmacAuditIntegrityService.cs` | 266 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `HmacSha256AuditHashAlgorithm.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditActorProvider.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditBuilder.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditContextProvider.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditCryptoKeyProvider.cs` | 27 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditHashAlgorithm.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditIntegrityProvider.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditIntegrityVerifier.cs` | 22 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditLogger.cs` | 19 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditLoggerOfT.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditSensitivityPipeline.cs` | 29 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditStore.cs` | 61 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `IAuditTimeProvider.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `SystemAuditActorProvider.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Abstractions` | `TenantId.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Analyzers` | `AuditScopeUsageAnalyzer.cs` | 70 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.AzureKeyVault` | `AzureKeyVaultIntegrityProvider.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Dapper` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Dapper` | `DapperAuditExtensions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Dapper` | `DapperAuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Dapper` | `DapperAuditStore.cs` | 382 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Dapper` | `DapperAuditStoreOptions.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `AuditDbContext.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `AuditDbContextModelBuilderExtensions.cs` | 41 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `AuditRecordEntity.cs` | 77 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `AuditingEfCoreExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `EfCoreAuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.EntityFrameworkCore` | `EfCoreAuditStore.cs` | 192 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MongoDb` | `AuditingMongoDbExtensions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MongoDb` | `MongoAuditChangeDocument.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MongoDb` | `MongoAuditRecordDocument.cs` | 117 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MongoDb` | `MongoAuditStore.cs` | 207 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MongoDb` | `MongoAuditStoreOptions.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `AuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `MySqlAuditExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `MySqlAuditIntegrityVerifier.cs` | 179 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `MySqlAuditStore.cs` | 394 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.MySql` | `MySqlAuditStoreOptions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.OpenTelemetry` | `AuditActivitySource.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.OpenTelemetry` | `AuditMetrics.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.OpenTelemetry` | `AuditingOpenTelemetryExtensions.cs` | 72 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.OpenTelemetry` | `OpenTelemetryAuditIntegrityVerifierDecorator.cs` | 45 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.OpenTelemetry` | `OpenTelemetryAuditStoreDecorator.cs` | 118 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `AuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `OracleAuditExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `OracleAuditIntegrityVerifier.cs` | 189 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `OracleAuditStore.cs` | 398 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Oracle` | `OracleAuditStoreOptions.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Outbox` | `IOutboxMessageService.cs` | 16 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Outbox` | `OutboxAuditExtensions.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Outbox` | `OutboxAuditStore.cs` | 44 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Outbox` | `OutboxJsonContext.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `AuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `PostgreSqlAuditExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `PostgreSqlAuditIntegrityVerifier.cs` | 209 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `PostgreSqlAuditStore.cs` | 368 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.PostgreSql` | `PostgreSqlAuditStoreOptions.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `AuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `SqlServerAuditExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `SqlServerAuditIntegrityVerifier.cs` | 193 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `SqlServerAuditStore.cs` | 393 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.SqlServer` | `SqlServerAuditStoreOptions.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `AuditChangeDto.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `AuditJsonContext.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `SqliteAuditExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `SqliteAuditIntegrityVerifier.cs` | 166 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `SqliteAuditStore.cs` | 338 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Sqlite` | `SqliteAuditStoreOptions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Testing` | `AuditRecordBuilder.cs` | 304 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Testing` | `InMemoryAuditStore.cs` | 107 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-auditing` | `EricksonLopez.Auditing.Testing` | `TestAuditIntegrityProvider.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `CacheDiagnostics.cs` | 160 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `CacheEntryOptions.cs` | 142 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `CacheInvalidator.cs` | 173 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `CachingServiceCollectionExtensions.cs` | 147 | YES (AST) | HybridCache L1/L2 | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `HybridCacheEntryOptions.cs` | 70 | YES (AST) | HybridCache L1/L2 | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `HybridCacheProvider.cs` | 627 | YES (AST) | Uses Result<T>, Propagates CancellationToken, HybridCache L1/L2 | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `ICacheInvalidator.cs` | 64 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `ICacheProvider.cs` | 222 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `ICacheSerializer.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `ITaggedCacheProvider.cs` | 50 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `MemoryCacheEntry.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `MemoryCacheOptions.cs` | 81 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `MemoryCacheProvider.cs` | 657 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `SystemTextJsonCacheSerializer.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching` | `TenantPartitionedCacheProvider.cs` | 303 | YES (AST) | Uses Result<T>, Propagates CancellationToken, HybridCache L1/L2 | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching.Redis` | `CacheErrors.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching.Redis` | `CachingRedisServiceCollectionExtensions.cs` | 113 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching.Redis` | `Log.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching.Redis` | `RedisCacheOptions.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-caching` | `EricksonLopez.Caching.Redis` | `RedisCacheProvider.cs` | 915 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `ConcurrencyController.cs` | 452 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `ConcurrencyDiagnostics.cs` | 149 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `ConcurrencyOptions.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `ConcurrencyServiceCollectionExtensions.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `DelegateConflictResolver.cs` | 58 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `LastWriteWinsConflictResolver.cs` | 42 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `OptimisticConcurrencyChecker.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `ReentrancyNode.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `RefCountedLock.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `RefreshAndRetryConflictResolver.cs` | 162 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency` | `RejectConflictResolver.cs` | 29 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ActualVersion.cs` | 141 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `CasResult.cs` | 30 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `CasResultOfT.cs` | 57 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyConfigurationException.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyConflict.cs` | 209 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyConflictClassification.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyConflictType.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyException.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyToken.cs` | 165 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyTokenMismatchException.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyVersion.cs` | 247 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConcurrencyVersionOfT.cs` | 266 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConflictResolution.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConflictResolutionOfT.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ConflictResolutionStrategy.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ExpectedVersion.cs` | 158 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `ExpectedVersionKind.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IConcurrencyAware.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IConcurrencyChecker.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IConcurrencyConflictResolver.cs` | 27 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IConcurrencyController.cs` | 124 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IConcurrencyToken.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IMutableVersionedEntity.cs` | 14 | YES (AST) | Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IVersionedEntity.cs` | 15 | YES (AST) | Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Abstractions` | `IVersionedEntityOfT.cs` | 16 | YES (AST) | Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyAspNetCoreServiceCollectionExtensions.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyConflictHttpResult.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyConflictMiddleware.cs` | 96 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyHttpExtensions.cs` | 134 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyMiddlewareExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyProblemDetails.cs` | 107 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.AspNetCore` | `ConcurrencyResultExtensions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Dapper` | `ConcurrencyDapperExtensions.cs` | 148 | YES (AST) | Propagates CancellationToken, Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Dapper` | `DapperConcurrencyServiceCollectionExtensions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Dapper` | `OptimisticUpdateBuilder.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MariaDb` | `MariaDbConcurrencyErrorClassifier.cs` | 184 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MariaDb` | `MariaDbConcurrencyServiceCollectionExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MariaDb` | `MariaDbLockExtensions.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MariaDb` | `MariaDbLockMode.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Mediator` | `ConcurrencyBehavior.cs` | 96 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Mediator` | `ConcurrencyMediatorServiceCollectionExtensions.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Mediator` | `IConcurrencyAwareRequest.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Mediator` | `IConcurrencyAwareRequestOfT.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MySql` | `MySqlConcurrencyErrorClassifier.cs` | 184 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MySql` | `MySqlConcurrencyServiceCollectionExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MySql` | `MySqlLockExtensions.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.MySql` | `MySqlLockMode.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Oracle` | `OracleConcurrencyErrorClassifier.cs` | 220 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Oracle` | `OracleConcurrencyServiceCollectionExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Oracle` | `OracleLockExtensions.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Oracle` | `OracleLockMode.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Oracle` | `OracleRowScnToken.cs` | 125 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.PostgreSql` | `PostgreSqlConcurrencyErrorClassifier.cs` | 200 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.PostgreSql` | `PostgreSqlConcurrencyServiceCollectionExtensions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.PostgreSql` | `PostgreSqlLockExtensions.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.PostgreSql` | `PostgreSqlLockMode.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.PostgreSql` | `XminConcurrencyToken.cs` | 158 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Result` | `ConcurrencyErrors.cs` | 143 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Result` | `ConcurrencyResultExtensions.cs` | 120 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.SqlServer` | `SqlServerConcurrencyServiceCollectionExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.SqlServer` | `SqlServerErrorClassifier.cs` | 228 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.SqlServer` | `SqlServerLockExtensions.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.SqlServer` | `SqlServerLockMode.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.SqlServer` | `SqlServerRowVersionToken.cs` | 188 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Sqlite` | `SqliteConcurrencyErrorClassifier.cs` | 170 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Sqlite` | `SqliteConcurrencyServiceCollectionExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Testing` | `ConcurrencyConflictBuilder.cs` | 166 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Testing` | `ExecuteCasInvocation.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Testing` | `FakeConcurrencyController.cs` | 368 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, Optimistic Concurrency (OCC) | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Testing` | `VerifyTokenInvocation.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-concurrency` | `EricksonLopez.Concurrency.Testing` | `VerifyVersionInvocation.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `AotMultiMapReader.cs` | 82 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `DapperStreamingExtensions.cs` | 134 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `DapperTypeHandlerRegistrar.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `DateOnlyTypeHandler.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `IDataReaderMapper.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `ISavepoint.cs` | 30 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `ISqlTransientErrorDetector.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `IUnitOfWork.cs` | 75 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `MultiMapBuilder.cs` | 436 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `MultiMapDescriptor.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `MultiMapParserCache.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `MySqlTransientErrorDetector.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `OracleTransientErrorDetector.cs` | 115 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `PostgreSqlTransientErrorDetector.cs` | 82 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SavepointResilienceExtensions.cs` | 189 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SqlEntityAttribute.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SqlResilienceDefaults.cs` | 502 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SqlResilienceExtensions.cs` | 557 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SqlServerTransientErrorDetector.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `SqliteTransientErrorDetector.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `StringEnumTypeHandler.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `TimeOnlyTypeHandler.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `UnitOfWork.cs` | 142 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions` | `UnitOfWorkExtensions.cs` | 129 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.DependencyInjection` | `DapperExtensionsOptions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.DependencyInjection` | `DapperExtensionsServiceCollectionExtensions.cs` | 76 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.HealthChecks` | `DapperHealthCheck.cs` | 119 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.HealthChecks` | `DapperHealthCheckOptions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.HealthChecks` | `DapperHealthChecksBuilderExtensions.cs` | 167 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `BulkBuilder.T.cs` | 108 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `BulkBuilder.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `BulkExtensions.cs` | 111 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `JsonTypeHandler.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `MariaDbTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `PagedQueryExtensions.cs` | 167 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MariaDb` | `TransactionExtensions.cs` | 107 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `BulkBuilder.T.cs` | 108 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `BulkBuilder.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `BulkExtensions.cs` | 111 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `JsonTypeHandler.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `MySqlMarker.cs` | 6 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `MySqlTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `PagedQueryExtensions.cs` | 167 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.MySql` | `TransactionExtensions.cs` | 107 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.OpenTelemetry` | `DapperDiagnostics.cs` | 99 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.OpenTelemetry` | `DapperOpenTelemetryOptions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.OpenTelemetry` | `DapperOpenTelemetryServiceCollectionExtensions.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.OpenTelemetry` | `OpenTelemetryDbConnectionExtensions.cs` | 246 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `BulkBuilder.T.cs` | 104 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `BulkBuilder.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `BulkExtensions.cs` | 111 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `JsonTypeHandler.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `OracleMarker.cs` | 6 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `OracleTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `PagedQueryExtensions.cs` | 168 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Oracle` | `TransactionExtensions.cs` | 107 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `BulkExtensions.cs` | 130 | YES (AST) | Propagates CancellationToken, PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `BulkParameters.T.cs` | 77 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `BulkParameters.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `JsonbTypeHandler.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `NpgsqlTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `PagedQueryExtensions.cs` | 167 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.PostgreSql` | `TransactionExtensions.cs` | 112 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SourceGenerators` | `SqlEntityGenerator.cs` | 151 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `BulkDataTableBuilder.T.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `BulkDataTableBuilder.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `BulkExtensions.cs` | 218 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `JsonTypeHandler.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `PagedQueryExtensions.cs` | 168 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `SqlServerMarker.cs` | 6 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `SqlServerTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.SqlServer` | `TransactionExtensions.cs` | 107 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `BulkBuilder.T.cs` | 108 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `BulkBuilder.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `BulkExtensions.cs` | 111 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `JsonTypeHandler.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `PagedQueryExtensions.cs` | 167 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `SqliteMarker.cs` | 6 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `SqliteTypeHandlerRegistrar.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-dapper-extensions` | `EricksonLopez.DapperExtensions.Sqlite` | `TransactionExtensions.cs` | 107 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `AsyncDisposableHandleAdapter.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `DistributedLockAttribute.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `DistributedLockErrors.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `DistributedLockExtensions.cs` | 190 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `DistributedLockMetrics.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `IDistributedLockHandle.cs` | 47 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Abstractions` | `IDistributedLockProvider.cs` | 198 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MariaDb` | `MariaDbDistributedLockExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MariaDb` | `MariaDbDistributedLockHandle.cs` | 231 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MariaDb` | `MariaDbDistributedLockProvider.cs` | 527 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MariaDb` | `MariaDbLockOptions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MariaDb` | `MariaDbTransactionLockExtensions.cs` | 293 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MySql` | `MySqlDistributedLockExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MySql` | `MySqlDistributedLockHandle.cs` | 231 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MySql` | `MySqlDistributedLockProvider.cs` | 527 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MySql` | `MySqlLockOptions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.MySql` | `MySqlTransactionLockExtensions.cs` | 282 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Oracle` | `OracleDistributedLockExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Oracle` | `OracleDistributedLockHandle.cs` | 237 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Oracle` | `OracleDistributedLockProvider.cs` | 504 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Oracle` | `OracleLockOptions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Oracle` | `OracleTransactionLockExtensions.cs` | 297 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `NoOpAsyncDisposable.cs` | 44 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `PostgresAdvisoryLockHandle.cs` | 209 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `PostgresDistributedLockExtensions.cs` | 96 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `PostgresDistributedLockProvider.cs` | 658 | YES (AST) | Uses Result<T>, Propagates CancellationToken, PostgreSQL Advisory Lock | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `PostgresLockOptions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.PostgreSql` | `PostgresTransactionLockExtensions.cs` | 171 | YES (AST) | Uses Result<T>, Propagates CancellationToken, PostgreSQL Advisory Lock | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Redis` | `RedisDistributedLockExtensions.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Redis` | `RedisDistributedLockHandle.cs` | 208 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Redis` | `RedisDistributedLockProvider.cs` | 266 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Redis` | `RedisLockOptions.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.SqlServer` | `SqlServerDistributedLockExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.SqlServer` | `SqlServerDistributedLockHandle.cs` | 243 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.SqlServer` | `SqlServerDistributedLockProvider.cs` | 483 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.SqlServer` | `SqlServerLockOptions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.SqlServer` | `SqlServerTransactionLockExtensions.cs` | 267 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Sqlite` | `SqliteDistributedLockExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Sqlite` | `SqliteDistributedLockHandle.cs` | 273 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Sqlite` | `SqliteDistributedLockProvider.cs` | 479 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Sqlite` | `SqliteLockOptions.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-distributedlock` | `EricksonLopez.DistributedLock.Sqlite` | `SqliteTransactionLockExtensions.cs` | 262 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives` | `DomainPrimitiveEventSource.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives` | `DomainPrimitivesDiagnostics.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives` | `DomainPrimitivesMetrics.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives` | `ValidationFailureEventArgs.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `AgeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `BirthDateAttribute.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `BusinessDateAttribute.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `CountryCodeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `CurrencyCodeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `CustomValidatorAttribute.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DatePrimitiveAttribute.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DatePrimitiveKind.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DateRangeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DiscountAttribute.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DistanceAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DomainPrimitiveValidationException.cs` | 76 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DomainPrimitivesDefaultsAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `DomainShortcutAttributes.cs` | 3 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `EmailAttribute.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ExactLengthAttribute.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ExpirationDateAttribute.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `FiscalYearAttribute.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `HeightAttribute.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `HexColorAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `IBANAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ICustomValidator.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `IDomainPrimitive.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `IDomainPrimitiveOfT.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `INormalizer.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `IPAddressAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ISBNAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `IStrongId.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `LanguageCodeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `LatitudeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `LengthAttribute.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `LongitudeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `LowerCaseAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `MacAddressAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `MaxLengthAttribute.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `MinLengthAttribute.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `MoneyAttribute.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `MonthAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `NormalizeAttribute.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `NormalizeWhitespaceAttribute.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `NotEmptyAttribute.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `NumericOperations.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `NumericPrimitiveAttribute.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PasswordHashAttribute.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PercentageAttribute.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PhoneAttribute.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `Polyfills.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PriceAttribute.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PrimitiveBuilder.cs` | 124 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PrimitiveCollectionExtensions.cs` | 156 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PrimitiveError.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `PrimitiveRangeAttribute.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `QuantityAttribute.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `QuarterAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `RatingAttribute.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `RegexAttribute.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ScoreAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `SlugAttribute.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `SmartEnumAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `StringPrimitiveAttribute.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `StrongIdAttribute.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TaxRateAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TemperatureAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TimeRangeAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TrimAttribute.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TrimEndAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `TrimStartAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `UpperCaseAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `UrlAttribute.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `UsernameAttribute.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `VINAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ValueObject.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `ValueObjectAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `WeekAttribute.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Abstractions` | `WeightAttribute.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `ApiReviewAnalyzer.cs` | 154 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `ApiReviewCodeFixProvider.cs` | 140 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `AttributeValidationAnalyzer.cs` | 214 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `DiagnosticCategories.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `DiagnosticDescriptors.cs` | 196 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `DuplicatePrimitiveLogicAnalyzer.cs` | 134 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `IsExternalInit.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `MissingValidationAnalyzer.cs` | 152 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `MissingValidationCodeFixProvider.cs` | 70 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `PrimitiveUsageAnalyzer.cs` | 129 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `PublicConstructorBypassAnalyzer.cs` | 110 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `StringComparisonAnalyzer.cs` | 173 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `StringComparisonCodeFixProvider.cs` | 150 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `StructDeclarationAnalyzer.cs` | 114 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `StructDeclarationCodeFixProvider.cs` | 143 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Analyzers` | `ValueObjectAnalyzer.cs` | 131 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore` | `DomainPrimitiveModelBinder.cs` | 111 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore` | `DomainPrimitiveValidationAttribute.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore` | `DomainPrimitiveValidator.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore` | `DomainPrimitivesMvcBuilderExtensions.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore.SourceGenerators` | `ModelBinderProviderGenerator.cs` | 124 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.AspNetCore.SourceGenerators` | `PrimitiveInfo.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper` | `DomainPrimitiveTypeHandler.cs` | 76 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `DapperTypeHandlerGenerator.cs` | 586 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `DapperValueObjectGenerator.cs` | 156 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `EquatableArray.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `JsonConverterGenerator.cs` | 369 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `PrimitiveInfo.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `ValueObjectInfo.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Dapper.SourceGenerators` | `ValueObjectProperty.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.EFCore.SourceGenerators` | `EFCoreValueConverterGenerator.cs` | 238 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.EFCore.SourceGenerators` | `PrimitiveInfo.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `AssemblyDefaultsInfo.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `ComparisonTemplate.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `DatePrimitiveGenerator.cs` | 774 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `DatePrimitiveTypeInfo.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `DiagnosticDescriptors.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `EquatableArray.cs` | 63 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `GeneratorHelpers.cs` | 269 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `GeneratorShared.cs` | 92 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `IsExternalInit.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `NumericPrimitiveGenerator.cs` | 744 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `NumericPrimitiveTypeInfo.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `RegexInfo.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `SmartEnumGenerator.cs` | 427 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `SmartEnumTypeInfo.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `SourceBuilder.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Factory.cs` | 104 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Formatting.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Normalization.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Operators.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Parsing.cs` | 254 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Regex.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.Validation.cs` | 216 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveGenerator.cs` | 638 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StringPrimitiveTypeInfo.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StrongIdGenerator.cs` | 570 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `StrongIdTypeInfo.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `TypeConverterTemplate.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `ValueObjectGenerator.cs` | 619 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `ValueObjectPropertyInfo.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Generators` | `ValueObjectTypeInfo.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.NewtonsoftJson` | `DomainPrimitiveNewtonsoftJsonConverter.cs` | 141 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.NewtonsoftJson` | `DomainPrimitiveUniversalNewtonsoftJsonConverter.cs` | 280 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.NewtonsoftJson` | `DomainPrimitivesContractResolver.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.NewtonsoftJson` | `NewtonsoftJsonExtensions.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.OpenApi.SourceGenerators` | `OpenApiSchemaFilterGenerator.cs` | 178 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.OpenApi.SourceGenerators` | `PrimitiveInfo.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveAssertionsExtensions.cs` | 152 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.Dates.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.Identifiers.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.Numerics.cs` | 112 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.Shortcuts.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.Strings.cs` | 120 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveFakeFactory.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveScenarios.cs` | 193 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveTestBuilder.cs` | 115 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveVerifyExtensions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-domain-primitives` | `EricksonLopez.DomainPrimitives.Testing` | `DomainPrimitiveVerifyJsonConverter.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemBuilder.cs` | 182 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemDiagnosticsBuilder.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemInvariantException.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemOptions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemPersistenceBuilder.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemReport.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemResilienceBuilder.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `EcosystemSecurityBuilder.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemBuilder.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemDiagnosticsBuilder.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemPersistenceBuilder.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemReport.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemResilienceBuilder.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `IEcosystemSecurityBuilder.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ecosystem` | `EricksonLopez.Ecosystem.DependencyInjection` | `ServiceCollectionExtensions.cs` | 91 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Api` | `ProductEndpoints.cs` | 114 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Api` | `Program.cs` | 72 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Api` | `RequestContextMiddleware.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Api` | `ServiceCollectionExtensions.cs` | 152 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Application` | `IInterfaces.cs` | 38 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Application` | `ProductCommands.cs` | 114 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Application` | `ProductQueries.cs` | 70 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Application` | `ValidationBehavior.cs` | 44 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Domain` | `Product.cs` | 121 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Infrastructure` | `JwtTokenService.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-enterprise-api` | `EnterpriseApi.Infrastructure` | `ProductRepository.cs` | 122 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `CausationDepthLimitMiddleware.cs` | 106 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `ErrorHandlingPolicy.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventBus.cs` | 220 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventBusDiagnostics.cs` | 138 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventBusOptions.cs` | 76 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventBusServiceCollectionExtensions.cs` | 231 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventDispatchException.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventEnvelope.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventEnvelopeGeneric.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventExecutionMode.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventMiddlewareDelegate.cs` | 18 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventPublisherExtensions.cs` | 56 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventTypeDescriptor.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventTypeNotFoundException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventTypeRegistry.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventTypeRegistryBuilder.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventValidationException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `EventsDiagnostics.cs` | 122 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerDescriptor.cs` | 52 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerInvoker.cs` | 15 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerRegistrationToken.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerRegistry.cs` | 67 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerResolutionHelper.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `HandlerScopePolicy.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `IEventMiddleware.cs` | 32 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `IEventTypeRegistry.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `IExecutionStrategy.cs` | 38 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `IHandlerRegistry.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `InMemoryEventPublisher.cs` | 230 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `MiddlewarePipeline.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `ParallelExecutionStrategy.cs` | 266 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `SequentialExecutionStrategy.cs` | 122 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events` | `StaticEventTypeRegistry.cs` | 159 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.CloudEvents` | `CloudEvent.cs` | 169 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.CloudEvents` | `CloudEventExtensions.cs` | 158 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.CloudEvents` | `CloudEventsJsonSerializerOptionsExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `CausationId.cs` | 150 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `CorrelationId.cs` | 164 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventContext.cs` | 112 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventId.cs` | 194 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventMetadata.cs` | 220 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventMetadataBuilder.cs` | 122 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventNameAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventSourceAttribute.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventType.cs` | 137 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventVersion.cs` | 165 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `EventVersionAttribute.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IDomainEvent.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEnvelopeEventHandler.cs` | 23 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEvent.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventBus.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventEnvelope.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventEnvelopeGeneric.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventExecutionTracker.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventHandler.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventPublisher.cs` | 39 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IEventSubscriber.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `IIntegrationEvent.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Contracts` | `TenantId.cs` | 179 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Generators` | `DomainEventLeakAnalyzer.cs` | 83 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Generators` | `EventAttributeValidationAnalyzer.cs` | 128 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Generators` | `EventImmutabilityAnalyzer.cs` | 159 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Generators` | `EventIncrementalGenerator.cs` | 335 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Generators` | `IsExternalInit.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.OpenTelemetry` | `EventsOpenTelemetryExtensions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `CausationIdJsonConverter.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `CorrelationIdJsonConverter.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventEnvelopeJsonConverter.cs` | 148 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventEnvelopeJsonConverterFactory.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventIdJsonConverter.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventMetadataJsonConverter.cs` | 171 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventTypeJsonConverter.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventVersionJsonConverter.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `EventsJsonSerializerOptionsExtensions.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Serialization.SystemTextJson` | `TenantIdJsonConverter.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Testing` | `EventEnvelopeTestBuilder.cs` | 202 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Testing` | `EventTestBuilder.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Testing` | `FakeEventPublisher.cs` | 338 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-events` | `EricksonLopez.Events.Testing` | `TestEventHandler.cs` | 189 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `AsyncLocalIdempotencyContextAccessor.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `DefaultIdempotencyPolicy.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyCleanupBackgroundService.cs` | 116 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyDiagnostics.cs` | 146 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyEngine.cs` | 202 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyFingerprintHasher.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyJsonContext.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `IdempotencyProblemDetails.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `ServiceCollectionExtensions.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency` | `SystemTextJsonIdempotencySerializer.cs` | 91 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `CachedIdempotencyResponse.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `ClaimResultStatus.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencyContextAccessor.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencyFingerprintGenerator.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencyKeyProvider.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencyPolicy.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencySerializer.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IIdempotencyStore.cs` | 100 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `ITransactionalIdempotencyStore.cs` | 128 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyClaimResult.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyConflictException.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyContext.cs` | 46 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyException.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyFingerprintMismatchException.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyKey.cs` | 175 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyLeaseExpiredException.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyOptions.cs` | 96 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyScope.cs` | 117 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Abstractions` | `IdempotencyStatus.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.AspNetCore` | `AspNetCoreServiceCollectionExtensions.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.AspNetCore` | `IdempotencyMiddleware.cs` | 295 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.AspNetCore` | `IdempotencyOptionsAspNetCoreExtensions.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.AspNetCore` | `IdempotentAttribute.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.AspNetCore` | `IdempotentEndpointFilter.cs` | 242 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MariaDb` | `MariaDbIdempotencyStore.cs` | 404 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MariaDb` | `MariaDbScripts.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MariaDb` | `MariaDbServiceCollectionExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Mediator` | `IIdempotentRequest.cs` | 26 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Mediator` | `IdempotencyPipelineBehavior.cs` | 127 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Mediator` | `MediatorServiceCollectionExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MySql` | `MySqlIdempotencyStore.cs` | 404 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MySql` | `MySqlScripts.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.MySql` | `MySqlServiceCollectionExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Oracle` | `OracleIdempotencyStore.cs` | 400 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Oracle` | `OracleScripts.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Oracle` | `OracleServiceCollectionExtensions.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.PostgreSql` | `PostgreSqlIdempotencyStore.cs` | 396 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.PostgreSql` | `PostgreSqlScripts.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.PostgreSql` | `PostgreSqlServiceCollectionExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.PostgreSql` | `PostgresRecordDto.cs` | 26 | YES (AST) | Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Redis` | `RedisIdempotencyJsonContext.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Redis` | `RedisIdempotencyOptions.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Redis` | `RedisIdempotencyStore.cs` | 223 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Redis` | `RedisResponsePayload.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Redis` | `RedisServiceCollectionExtensions.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Result` | `IdempotencyErrors.cs` | 40 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Result` | `IdempotencyResultExtensions.cs` | 34 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.SqlServer` | `SqlServerIdempotencyStore.cs` | 421 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.SqlServer` | `SqlServerScripts.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.SqlServer` | `SqlServerServiceCollectionExtensions.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Sqlite` | `SqliteIdempotencyStore.cs` | 321 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Sqlite` | `SqliteScripts.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Sqlite` | `SqliteServiceCollectionExtensions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-idempotency` | `EricksonLopez.Idempotency.Testing` | `InMemoryIdempotencyStore.cs` | 222 | YES (AST) | Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `EnumMappingStrategy.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `EnumMappingStrategyAttribute.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `GenerateMapperRegistrationAttribute.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `IConverter.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapDerivedTypeAttribute.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapEnumValueAttribute.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapFactoryAttribute.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapIgnoreAttribute.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapIgnoreSourceAttribute.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapNullFallbackAttribute.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapPropertyAttribute.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapValueAttribute.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapperAttribute.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapperDefaultsAttribute.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `MapperIgnoreAttribute.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `UseConverterAttribute.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Abstractions` | `ValueObjectAttribute.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `AddPartialMappingMethodCodeFixProvider.cs` | 128 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MakePartialCodeFixProvider.cs` | 66 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MapFactoryCodeFixProvider.cs` | 73 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MapIgnoreCodeFixProvider.cs` | 83 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MapNullFallbackCodeFixProvider.cs` | 86 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MapPropertyCodeFixProvider.cs` | 86 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `MapperAnalyzer.cs` | 147 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Analyzers` | `RoslynInvariants.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.DomainPrimitives` | `DomainPrimitiveToValueConverter.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.DomainPrimitives` | `StrongIdToValueConverter.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.DomainPrimitives` | `ValueToDomainPrimitiveConverter.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `CodeEmitter.cs` | 479 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `ConstructionStrategy.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `ConversionStrategy.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `ConversionStrategyFactory.cs` | 605 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `CycleDetector.cs` | 158 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `DependencyInjectionEmitter.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `DerivedTypeMapping.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `DiagnosticInfo.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `Diagnostics.cs` | 142 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `EquatableArray.cs` | 66 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `EquatableArrayExtensions.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `IsExternalInit.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `MapperGenerator.cs` | 749 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `MemberMapping.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `MemberResolutionEngine.cs` | 172 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `MethodMapping.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `ParameterMapping.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `RoslynInvariants.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `TypeMapping.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Generator` | `TypeReference.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Mapster` | `MapsterConverter.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Mapster` | `MapsterMapperExtensions.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mapper` | `EricksonLopez.Mapper.Result` | `ResultMappingExtensions.cs` | 110 | YES (AST) | Uses Result<T>, ValueTask async | Foundational standard |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `DiscoverHandlersAttribute.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `HandlerLifetime.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ICommand.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ICommandHandler.cs` | 28 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IMediator.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `INext.cs` | 24 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `INextVoid.cs` | 34 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `INotification.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `INotificationBehavior.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `INotificationHandler.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IPipelineBehavior.cs` | 30 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IPublisher.cs` | 22 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IQuery.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IQueryHandler.cs` | 28 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IRequest.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IRequestHandler.cs` | 24 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IRequestHandlerOfT.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IRequestOfT.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ISender.cs` | 72 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IStreamRequest.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `IStreamRequestHandler.cs` | 24 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `MediatorHealthCheck.cs` | 36 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `MediatorHealthCheckExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `MediatorValidationException.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `NotificationHandlerAggregateException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `PublishStrategy.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `PublishStrategyAttribute.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ServiceLifetimeAttribute.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `StaticMediator.cs` | 240 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `Unit.cs` | 83 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `UseBehaviorAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `UseGlobalBehaviorAttribute.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateLengthAttribute.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateNotEmptyAttribute.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateNotNullAttribute.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateRangeAttribute.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateRegexAttribute.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator` | `ValidateRequestAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.AspNetCore` | `MediatorEndpointRouteBuilderExtensions.cs` | 96 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Caching` | `CacheableAttribute.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Caching` | `CachingMediatorExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Caching` | `CachingPipelineBehavior.cs` | 77 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Caching` | `ICacheableRequest.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Caching` | `IInvalidateCacheRequest.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.FluentValidation` | `MediatorFluentValidationExtensions.cs` | 139 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.FluentValidation` | `ValidationPipelineBehavior.cs` | 122 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `BehaviorDefinition.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `DependencyInjectionGenerator.cs` | 108 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `DispatcherGenerator.cs` | 498 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `EquatableArray.cs` | 159 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `HandlerDefinition.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `IsExternalInit.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `MediatorModel.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `MediatorModelBuilder.cs` | 814 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `MediatorSourceGenerator.cs` | 96 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `NotificationDefinition.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Generator` | `PropertyValidation.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.OpenTelemetry` | `MediatorMetrics.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.OpenTelemetry` | `MediatorOpenTelemetryOptions.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.OpenTelemetry` | `OpenTelemetryBehavior.cs` | 93 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.OpenTelemetry` | `ServiceCollectionExtensions.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.RateLimiting` | `RateLimitExceededException.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.RateLimiting` | `RateLimitingBehavior.cs` | 55 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.RateLimiting` | `RateLimitingMediatorExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Result` | `IResultFactory.cs` | 22 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-mediator` | `EricksonLopez.Mediator.Testing` | `DelegateNext.cs` | 35 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Testing` | `DelegateNextOfT.cs` | 37 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Testing` | `FakeAssertionException.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-mediator` | `EricksonLopez.Mediator.Testing` | `FakeMediator.cs` | 285 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `CircuitBreakerMiddleware.cs` | 194 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `CircuitBreakerOptions.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `DefaultMessageDispatcher.cs` | 334 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `ExceptionHandlingMiddleware.cs` | 54 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `HandlerRegistration.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `HandlerRegistrationBase.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `HandlerTimeoutMiddleware.cs` | 87 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `HandlerTimeoutOptions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IBatchMessageTransport.cs` | 32 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IDeferableMessageTransport.cs` | 35 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IHandlerRegistration.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IHandlerRegistry.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IMessageDispatcher.cs` | 80 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IMessageMiddleware.cs` | 46 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IMessageTransport.cs` | 53 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `IMessageUpcasterInvoker.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `InMemoryMessageDeduplicationStore.cs` | 98 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `InMemoryMessageTransport.cs` | 339 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `InMemoryTransportOptions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `LoggingMiddleware.cs` | 93 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageConsumer.cs` | 283 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageConsumerOptions.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageDeduplicationMiddleware.cs` | 97 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageDeduplicationOptions.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagePublisher.cs` | 395 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageTypeCache.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageUpcasterInvoker.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessageUpcastingMiddleware.cs` | 107 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingConsumerHostedService.cs` | 64 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingDiagnostics.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingHealthCheck.cs` | 36 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingHealthCheckExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingJsonContext.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingOptionsBuilder.cs` | 208 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MessagingServiceCollectionExtensions.cs` | 105 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `MiddlewarePipeline.cs` | 123 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `NativeAotJsonSerializer.cs` | 155 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `PartitionKeyExtractor.cs` | 101 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `RetryMiddleware.cs` | 113 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `RetryOptions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `TracingMiddleware.cs` | 85 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `TransportAckResult.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging` | `TransportSubscriptionOptions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `DeadLetterReason.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IDeadLetterQueue.cs` | 49 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessage.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessageConsumer.cs` | 36 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessageDeduplicationStore.cs` | 32 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessageHandler.cs` | 34 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessagePublisher.cs` | 83 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessageSerializer.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IMessageUpcaster.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `IPartitionKeyResolver.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessageContext.cs` | 64 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessageDispatchItem.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessageEnvelope.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessagePublishOptions.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessageSendOptions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `MessageTypeAttribute.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `PartitionKeyAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Abstractions` | `TransportMessageMetadata.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `DiagnosticDescriptors.cs` | 84 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `DomainBoundaryAnalyzer.cs` | 73 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `HandlerAsyncAnalyzer.cs` | 129 | YES (AST) | ValueTask async, Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `HandlerMustReturnResultAnalyzer.cs` | 99 | YES (AST) | ValueTask async, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `InvalidHandlerLifetimeAnalyzer.cs` | 139 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Analyzers` | `MessageTypeAttributeAnalyzer.cs` | 72 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AwsSqs` | `AwsSqsMessageTransport.cs` | 329 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AwsSqs` | `AwsSqsMessagingServiceCollectionExtensions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AwsSqs` | `AwsSqsTransportOptions.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AzureServiceBus` | `AzureServiceBusMessageTransport.cs` | 359 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AzureServiceBus` | `AzureServiceBusMessagingServiceCollectionExtensions.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.AzureServiceBus` | `AzureServiceBusTransportOptions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Events` | `MessagingEventPublisher.cs` | 59 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Events` | `MessagingEventsOptions.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Events` | `MessagingEventsServiceCollectionExtensions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Generators` | `HandlerDiscoveryInfo.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Generators` | `MessagingIncrementalGenerator.cs` | 268 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Generators` | `PartitionKeyInfo.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Kafka` | `KafkaMessageTransport.cs` | 413 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Kafka` | `KafkaMessagingServiceCollectionExtensions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Kafka` | `KafkaTransportOptions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Kafka` | `PartitionOffsetTracker.cs` | 106 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.OpenTelemetry` | `MessagingMeterProviderBuilderExtensions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.OpenTelemetry` | `MessagingTracerProviderBuilderExtensions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.RabbitMQ` | `RabbitMqMessageTransport.cs` | 335 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.RabbitMQ` | `RabbitMqMessagingServiceCollectionExtensions.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.RabbitMQ` | `RabbitMqTransportOptions.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Testing` | `ConsumedMessage.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Testing` | `ConsumedMessageList.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Testing` | `InMemoryTestHarness.cs` | 191 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Testing` | `PublishedMessage.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-messaging` | `EricksonLopez.Messaging.Testing` | `PublishedMessageList.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `AmbientTenantContextHolder.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `CachedTenantStore.cs` | 214 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `CachedTenantStoreExtensions.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `CachedTenantStoreOptions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `DefaultTenantScope.cs` | 99 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `DefaultTenantScopeFactory.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `HttpRemoteTenantStore.cs` | 179 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `HttpRemoteTenantStoreOptions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `InMemoryTenantStore.cs` | 243 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `MultiTenancyHealthCheck.cs` | 78 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `MultiTenancyHealthCheckExtensions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `MultiTenancyHealthCheckOptions.cs` | 28 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `PlatformAdminContext.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `ScopedTenantContextAccessor.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `ServiceCollectionExtensions.cs` | 150 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy` | `TenantContext.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `IBranchContext.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ICompanyContext.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `IOrganizationContext.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `IPlatformAdminContext.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantContext.cs` | 87 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantContextAccessor.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantEntity.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantInfo.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantLookupStore.cs` | 36 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantResolutionStrategy.cs` | 29 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantScope.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantScopeFactory.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `ITenantStore.cs` | 69 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantErrors.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantId.cs` | 385 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantIdJsonConverter.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantInactiveException.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantInfo.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantNotFoundException.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Abstractions` | `TenantResolutionSource.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Analyzers` | `DapperWithoutTenantAnalyzer.cs` | 370 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Analyzers` | `SuperuserConnectionStringAnalyzer.cs` | 153 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Analyzers` | `TenantContextInSingletonAnalyzer.cs` | 104 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Analyzers` | `TenantContextStaticFieldAnalyzer.cs` | 78 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Analyzers` | `TenantContextStaticFieldCodeFixProvider.cs` | 67 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `AllowAnonymousTenantAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `AspNetCoreExtensions.cs` | 307 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `BasePathTenantResolutionStrategy.cs` | 133 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `ClaimTenantResolutionStrategy.cs` | 60 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `DelegateTenantResolutionStrategy.cs` | 34 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `HeaderTenantResolutionStrategy.cs` | 65 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `HostNameTenantResolutionStrategy.cs` | 177 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `HostNameTenantResolutionStrategyOptions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `IAllowAnonymousTenantMetadata.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `InternalGatewayHeaderTenantResolutionStrategy.cs` | 84 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `MultiTenancyOptionsExtensions.cs` | 128 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `RequireTenantFilter.cs` | 29 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `RouteTenantResolutionStrategy.cs` | 57 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `StaticTenantResolutionStrategy.cs` | 40 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantOptionsCache.cs` | 219 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantOptionsCacheOptions.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantResolutionConflictException.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantResolutionMiddleware.cs` | 234 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantResolutionMiddlewareOptions.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.AspNetCore` | `TenantRouteConstraint.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Authentication` | `TenantAuthenticationExtensions.cs` | 82 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Authentication` | `TenantAuthenticationOptions.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Authentication` | `TenantCookieAuthenticationEvents.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Configuration` | `ConfigurationMultiTenancyBuilderExtensions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Configuration` | `ConfigurationTenantStore.cs` | 89 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Configuration` | `MultiTenancyOptions.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Dapper` | `OrganizationDapperExtensions.cs` | 96 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Dapper` | `TenantDapperExtensions.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.MariaDb` | `MariaDbTenantExtensions.cs` | 221 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.MariaDb` | `MariaDbTenantSessionTransaction.cs` | 139 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.MySql` | `MySqlTenantExtensions.cs` | 247 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.MySql` | `MySqlTenantSessionTransaction.cs` | 139 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `ITenantTraceEnricher.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `MultiTenancyOpenTelemetryServiceCollectionExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `TenantActivityExtensions.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `TenantActivitySource.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `TenantActivityTags.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `TenantMetrics.cs` | 123 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.OpenTelemetry` | `TenantTraceEnricher.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Oracle` | `OracleTenantSessionTransaction.cs` | 139 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Oracle` | `OracleVpdExtensions.cs` | 246 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `OrganizationRlsOptions.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlOrganizationRlsExtensions.cs` | 177 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlRlsDiagnostics.cs` | 85 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlRlsExtensions.cs` | 221 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlTenantStore.cs` | 456 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlTenantStoreExtensions.cs` | 125 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlTenantStoreJsonContext.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.PostgreSql` | `PostgreSqlTenantStoreOptions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.SqlServer` | `SqlServerSessionContextExtensions.cs` | 282 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.SqlServer` | `TenantSessionTransaction.cs` | 140 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Sqlite` | `ISqliteTenantConnectionFactory.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Sqlite` | `SqliteTenantConnectionFactory.cs` | 124 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Sqlite` | `SqliteTenantExtensions.cs` | 140 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbCommand.cs` | 98 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbConnection.cs` | 105 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbDataReader.cs` | 166 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbParameter.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbParameterCollection.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeDbTransaction.cs` | 76 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeTenantResolutionStrategy.cs` | 63 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `FakeTenantStore.cs` | 139 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `TenantContextBuilder.cs` | 136 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-multitenancy` | `EricksonLopez.MultiTenancy.Testing` | `TestTenantContext.cs` | 95 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `DefaultInboxConsumerFilter.cs` | 62 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `IdempotencyChecker.cs` | 55 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `InMemoryInboxStore.cs` | 91 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `InboxCleanupBackgroundService.cs` | 83 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `InboxOptions.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox` | `InboxServiceCollectionExtensions.cs` | 63 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox.Abstractions` | `IIdempotencyChecker.cs` | 38 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox.Abstractions` | `IInboxConsumerFilter.cs` | 26 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox.Abstractions` | `IInboxEntry.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox.Abstractions` | `IInboxStore.cs` | 47 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Inbox.Abstractions` | `InboxEntry.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `AdaptivePoller.cs` | 251 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ArrayPoolBufferWriter.cs` | 108 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `AssemblyInfo.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `BrokerRouteBuilder.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `BrokerRouteGroupBuilder.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `CircuitBreakerOpenException.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `CircuitBreakerState.cs` | 131 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `CircuitState.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DeadLetterMessage.cs` | 72 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DefaultBrokerSelector.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DefaultErrorSanitizer.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DefaultOutbox.cs` | 399 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DispatchContext.cs` | 33 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `DispatchResult.cs` | 127 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ExponentialBackoffPolicy.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ExponentialBackoffRetryPolicy.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FailedMessage.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeBrokerAssertion.cs` | 66 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeBrokerPublisher.cs` | 128 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeDeadLetterRepository.cs` | 122 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeIdempotencyRepository.cs` | 107 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeInboxIdempotencyChecker.cs` | 55 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeOutboxDispatcher.cs` | 133 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FakeOutboxRepository.cs` | 89 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `FixedDelayRetryPolicy.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `HeadersDeserializationCache.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `HeadersJsonContext.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IBrokerPublisher.cs` | 132 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IBrokerSelector.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IDeadLetterRepository.cs` | 103 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IErrorSanitizer.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IFakeBrokerAssertion.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IInboxIdempotencyChecker.cs` | 75 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IOutboxAssertion.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IOutboxMessageTypeResolver.cs` | 72 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IOutboxMiddleware.cs` | 25 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IOutboxRepository.cs` | 261 | YES (AST) | ValueTask async, Propagates CancellationToken, PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IOutboxTester.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IPollerWakeup.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `IRetryPolicy.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ITenantBrokerRouter.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ITenantConnectionResolver.cs` | 23 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ITypedBrokerPublisher.cs` | 33 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InMemoryMessageTypeResolver.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InMemoryOutboxStore.Repository.cs` | 248 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InMemoryOutboxStore.cs` | 89 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InboxCleanupService.cs` | 106 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InboxIdempotencyChecker.cs` | 76 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `InboxMessage.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `JitterRetryPolicy.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `Lease.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `Lock.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `ManualOutboxDispatcher.cs` | 113 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `MessageEnvelope.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `NativeAotJsonSerializer.cs` | 107 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxActivitySource.cs` | 182 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxAssertion.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxChannel.cs` | 685 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxCleanupOptions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxCleanupService.cs` | 106 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxConfigurationException.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxConstants.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxDispatchException.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxDispatcherBackgroundService.cs` | 144 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxDispatcherOptions.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxDispatcherOptionsValidator.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxEventIds.cs` | 91 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxException.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxGenericTransactionContextExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxHeadersTooLargeException.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxHealthCheck.cs` | 135 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxHealthCheckExtensions.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxHealthCheckOptions.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxInboxOptions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxLogMessages.cs` | 480 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxMessage.cs` | 114 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxMessageBuilder.cs` | 295 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxMetrics.cs` | 194 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxOptions.cs` | 277 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxPayloadTooLargeException.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxPipeline.cs` | 56 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxPipelineDelegate.cs` | 17 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxPublishExtensions.cs` | 127 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxRepositoryExtensions.cs` | 34 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxRuntimeException.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxRuntimeOptions.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxRuntimeOptionsValidator.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxSerializationException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxServiceCollectionExtensions.cs` | 160 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxServiceCollectionInternals.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxStartupValidator.cs` | 148 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxTesterImpl.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxTransactionContext.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxTransactionContextGeneric.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `OutboxTypeNotRegisteredException.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `PublishedRawMessage.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `Publisher.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `RetryDispatcherInterceptor.cs` | 172 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `RetryPolicy.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `SingleOutboxMessageList.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox` | `TestingOutboxExtensions.cs` | 261 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `AssemblyInfo.cs` | 4 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `DbTransactionContext.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IIdempotencyRepository.cs` | 44 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IOutbox.cs` | 76 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IOutboxSerializer.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IOutboxTransactionContext.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IOutboxTransactionContextGeneric.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IRelationalOutboxTransactionContext.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IdempotencyRecord.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `IdempotentConsumerAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `InboxConsumerAttribute.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `MetadataEntry.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `OutboxExtensions.cs` | 51 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `OutboxMessageAttribute.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `OutboxMessageMetadata.cs` | 81 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `OutboxMessageStatus.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Abstractions` | `OutboxTransactionContextExtensions.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxInfiniteRetriesCodeFixProvider.cs` | 70 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxIntegrationEventAliasCodeFixProvider.cs` | 96 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxMessageAnalyzer.cs` | 792 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxMissingAliasCodeFixProvider.cs` | 96 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxMissingIdCodeFixProvider.cs` | 68 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxMissingInboxConsumerCodeFixProvider.cs` | 72 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxMissingSerializerCodeFixProvider.cs` | 148 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `OutboxNullTransactionCodeFixProvider.cs` | 69 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Analyzers` | `TransactionRequiredAnalyzer.cs` | 98 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Aspire` | `OutboxAspireExtensions.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brighter` | `BrighterOutboxServiceCollectionExtensions.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brighter` | `OutboxMessageProducer.cs` | 113 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.AwsSqs` | `AwsSqsBrokerPublisher.cs` | 197 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.AzureEventHubs` | `AzureEventHubsBrokerPublisher.cs` | 156 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.AzureServiceBus` | `AzureServiceBusBrokerPublisher.cs` | 153 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.GooglePubSub` | `GooglePubSubBrokerPublisher.cs` | 123 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.Kafka` | `KafkaBrokerPublisher.cs` | 147 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.Nats` | `NatsBrokerPublisher.cs` | 118 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.RabbitMQ` | `RabbitMQBrokerPublisher.cs` | 124 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Brokers.RedisStreams` | `RedisStreamsBrokerPublisher.cs` | 136 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Dapr` | `DaprBrokerPublisher.cs` | 87 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Dapr` | `DaprOutboxExtensions.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `DeadLetterMessageEntity.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `EntityFrameworkCoreDeadLetterRepository.cs` | 116 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `EntityFrameworkCoreIdempotencyRepository.cs` | 79 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `EntityFrameworkCoreOutboxRepository.cs` | 235 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `IdempotencyRecordEntity.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `OutboxEntityFrameworkCoreSetup.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `OutboxMessageEntity.cs` | 77 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.EntityFrameworkCore` | `OutboxModelBuilderExtensions.cs` | 167 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Events` | `EventsOutboxServiceCollectionExtensions.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Events` | `IOutboxTransactionProvider.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Events` | `NullOutboxTransactionProvider.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Events` | `OutboxEventPublisher.cs` | 61 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.MassTransit` | `InboxIdempotencyFilter.cs` | 83 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.MassTransit` | `MassTransitBrokerPublisher.cs` | 125 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.MediatR` | `OutboxMediatRServiceCollectionExtensions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.MediatR` | `OutboxNotificationPublisher.cs` | 64 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Mediator` | `OutboxMediatorServiceCollectionExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Mediator` | `OutboxNotificationHandler.cs` | 48 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.NServiceBus` | `NServiceBusOutboxExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.NServiceBus` | `NServiceBusOutboxFeature.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.NServiceBus` | `OutboxPublishBehavior.cs` | 50 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Rebus` | `OutboxOutgoingStep.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Rebus` | `RebusOutboxConfigurationExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Serialization.MessagePack` | `MessagePackOutboxSerializationExtensions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Serialization.MessagePack` | `MessagePackOutboxSerializer.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Serialization.Protobuf` | `ProtobufOutboxSerializationExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Serialization.Protobuf` | `ProtobufOutboxSerializer.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.SourceGenerators` | `IsExternalInit.cs` | 7 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.SourceGenerators` | `OutboxTypeMappingGenerator.cs` | 523 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MariaDb` | `MariaDbDeadLetterRepository.cs` | 164 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MariaDb` | `MariaDbIdempotencyRepository.cs` | 92 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MariaDb` | `MariaDbOutboxRepository.cs` | 411 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MariaDb` | `MariaDbOutboxSetup.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MongoDb` | `MongoDbDeadLetterRepository.cs` | 114 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MongoDb` | `MongoDbOutboxExtensions.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MongoDb` | `MongoDbOutboxRepository.cs` | 306 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MongoDb` | `MongoDbTransactionContext.cs` | 72 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MySql` | `MySqlDeadLetterRepository.cs` | 169 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MySql` | `MySqlIdempotencyRepository.cs` | 96 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MySql` | `MySqlOutboxRepository.cs` | 434 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.MySql` | `MySqlOutboxSetup.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Oracle` | `OracleDeadLetterRepository.cs` | 196 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Oracle` | `OracleIdempotencyRepository.cs` | 113 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Oracle` | `OracleOutboxRepository.cs` | 454 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Oracle` | `OracleOutboxSetup.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `AssemblyInfo.cs` | 5 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlDeadLetterRepository.cs` | 191 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlIdempotencyRepository.cs` | 92 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlMemoryExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlOutboxRepository.cs` | 821 | YES (AST) | ValueTask async, Propagates CancellationToken, PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlOutboxSetup.cs` | 103 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgreSqlVersionValidator.cs` | 76 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.PostgreSql` | `PostgresNotificationListener.cs` | 133 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.SqlServer` | `OutboxMessageDataReader.cs` | 98 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.SqlServer` | `SqlServerDeadLetterRepository.cs` | 165 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.SqlServer` | `SqlServerIdempotencyRepository.cs` | 96 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.SqlServer` | `SqlServerOutboxRepository.cs` | 376 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.SqlServer` | `SqlServerOutboxSetup.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Sqlite` | `SqliteDeadLetterRepository.cs` | 165 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Sqlite` | `SqliteIdempotencyRepository.cs` | 95 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Sqlite` | `SqliteOutboxRepository.cs` | 341 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-outbox` | `EricksonLopez.Outbox.Storage.Sqlite` | `SqliteOutboxSetup.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `Base64CursorEncoder.cs` | 187 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ConcurrentFifoCache.cs` | 134 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `CountedCursorPagedList.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `CountedPagedList.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `CursorPagedList.cs` | 121 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `CursorPaginationParametersExtensions.cs` | 293 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `DefaultPagedListFactory.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ExpressionCache.cs` | 275 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ExpressionCacheHotReload.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterClause.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterDslParser.cs` | 109 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterExpression.cs` | 206 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterOp.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterPredicateBuilder.cs` | 268 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `FilterUnknownFieldBehavior.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `HmacCursorEncoder.cs` | 531 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ICursorEncoder.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ICursorPagedListExtensions.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `IPagedListExtensions.cs` | 112 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `InMemoryCursorDecoderRegistry.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `InMemoryCursorReplayStore.cs` | 84 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `MappedPagedList.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PagedList.cs` | 204 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationActivity.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationCoreOptions.cs` | 85 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationCursorOptions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationDiagnostics.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationLogEvents.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationMetrics.cs` | 99 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationOptionsValidator.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `PaginationSettings.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination` | `ValueCoercer.cs` | 120 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `CursorPaginationParameters.cs` | 233 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ExpiredPaginationCursorException.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `FilterExpressionExtensions.cs` | 103 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `FilterOperatorHandler.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `FilterParameters.cs` | 208 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `FilterableAttribute.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `GenerateFilterProviderAttribute.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICountedCursorPagedList.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICountedPagedList.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICursorDecoderRegistry.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICursorPagedList.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICursorPagedListFactory.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ICursorReplayStore.cs` | 37 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `IFilterOperatorProvider.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `IFilterProvider.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `IPagedList.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `IPagedListFactory.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `IPaginationOptions.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `InvalidPaginationCursorException.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `NullableAttributes.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `PaginationParameters.cs` | 187 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `RawCursorValue.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `ReplayedPaginationCursorException.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `SortDirection.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Abstractions` | `SortParameters.cs` | 226 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `CursorSecurityAnalyzer.cs` | 72 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `ExplicitBase64CursorEncoderAnalyzer.cs` | 96 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `KeysetColumnCountAnalyzer.cs` | 142 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `MissingOrderByAnalyzer.cs` | 210 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `OrderByBeforeCursorAnalyzer.cs` | 97 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Analyzers` | `SourceGeneratorRecommendationAnalyzer.cs` | 73 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `CursorPagedResponse.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `CursorPagedResult.cs` | 34 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `CursorPaginationParametersModelBinder.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `Edge.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `FilterParametersModelBinder.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PagedResponse.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PagedResult.cs` | 33 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationAspNetCoreOptions.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationETagOptions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationEndpointExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationEndpointFilter.cs` | 58 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationErrorResponse.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationExceptionHandler.cs` | 47 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationExtensions.cs` | 186 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationJsonSerializerContext.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationParametersModelBinder.cs` | 86 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationParametersModelBinderProvider.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationResultExtensions.cs` | 211 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationServiceCollectionExtensions.cs` | 126 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `PaginationStartupSecurityWarning.cs` | 59 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `RelayPageInfo.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.AspNetCore` | `SortParametersModelBinder.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Blazor` | `PaginationBlazorServiceCollectionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Blazor` | `PaginationUIOptions.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Cosmos` | `CosmosPaginationExtensions.cs` | 94 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `CursorSqlBuilder.cs` | 289 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `DapperKeysetBuilder.cs` | 408 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `DatabaseDialect.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `DbConnectionCursorExtensions.cs` | 567 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `DbConnectionPaginationExtensions.cs` | 252 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Dapper` | `GridReaderPaginationExtensions.cs` | 88 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Elasticsearch` | `ElasticsearchCursorHelper.cs` | 87 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Elasticsearch` | `ElasticsearchCursorPaginationExtensions.cs` | 100 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `KeysetBuilder.cs` | 1000 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `KeysetPartition.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `KeysetPartitioningExtensions.cs` | 203 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `KeysetProjection.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `KeysetStreamingExtensions.cs` | 91 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `OraclePaginationExtensions.cs` | 115 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `PaginationParametersExtensions.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `PostgreSqlPaginationExtensions.cs` | 153 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `QueryableExtensions.cs` | 814 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `QueryableOptimizedExtensions.cs` | 145 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.EntityFrameworkCore` | `SqlServerPaginationExtensions.cs` | 129 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Grpc` | `PaginationGrpcExtensions.cs` | 242 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.LinqToDB` | `CursorPaginationLinqToDBExtensions.cs` | 197 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.LinqToDB` | `KeysetBuilder.cs` | 1028 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.LinqToDB` | `KeysetProjection.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.LinqToDB` | `QueryableLinqToDBExtensions.cs` | 223 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `DefaultMongoCursorDecoderRegistry.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `FindFluentPaginationExtensions.cs` | 232 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `KeysetMongoProjection.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoAsyncEnumerableExtensions.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoCursorPaginationExtensions.cs` | 429 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoObjectIdPaginationExtensions.cs` | 73 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoOffsetPaginationExtensions.cs` | 242 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoParameterReplacer.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.MongoDB` | `MongoQueryableFilterExtensions.cs` | 164 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.OpenApi` | `OpenApiParameterDetector.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.OpenApi` | `PaginationOpenApiOptionsExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.OpenApi` | `PaginationOperationFilter.cs` | 109 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.OpenApi` | `PaginationOperationTransformer.cs` | 115 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.OpenApi` | `PaginationSwaggerGenOptionsExtensions.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Redis` | `RedisCursorReplayStore.cs` | 71 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Redis` | `RedisCursorReplayStoreOptions.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Redis` | `RedisPaginationServiceCollectionExtensions.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Relay` | `Connection.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Relay` | `Edge.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Relay` | `PageInfo.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Relay` | `RelayPaginationExtensions.cs` | 137 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.Result` | `PaginationErrors.cs` | 31 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-pagination` | `EricksonLopez.Pagination.Result` | `PaginationResultExtensions.cs` | 52 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-pagination` | `EricksonLopez.Pagination.SourceGenerators` | `CursorDecoderGenerator.cs` | 256 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-pagination` | `EricksonLopez.Pagination.SourceGenerators` | `FilterProviderGenerator.cs` | 320 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `IPrintDocument.cs` | 64 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `IPrinterClient.cs` | 21 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `PooledTcpPrinterClient.cs` | 265 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `PrintingErrorCodes.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `PrintingEventIds.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `PrintingServiceCollectionExtensions.cs` | 110 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `RawPrintDocument.cs` | 54 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `ResilientPrinterClient.cs` | 126 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `ResilientPrinterOptions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `ResilientPrintingExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `TcpPrinterClient.cs` | 133 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing` | `TcpPrinterClientOptions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos` | `EscPosAlignment.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos` | `EscPosBuilder.cs` | 557 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos` | `EscPosQrErrorCorrection.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos` | `EscPosUnderline.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Imaging` | `EscPosDitherAlgorithm.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Imaging` | `EscPosImageBuilderExtensions.cs` | 91 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Imaging` | `MonochromeBitmapConverter.cs` | 432 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Status` | `EscPosPrinterStatus.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Status` | `EscPosStatusCommands.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.EscPos.Status` | `EscPosStatusParser.cs` | 98 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Serial` | `PrintingSerialServiceCollectionExtensions.cs` | 63 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Serial` | `SerialPrinterClient.cs` | 172 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Serial` | `SerialPrinterClientOptions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `HubPrinterDispatcher.cs` | 103 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `IHubPrinterDispatcher.cs` | 26 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `IPrinterHubClient.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `PrintJobMessage.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `PrinterHub.cs` | 73 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `PrintingSignalRServiceCollectionExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.SignalR` | `SignalRPrintingEventIds.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl` | `ZplBuilder.cs` | 372 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl` | `ZplFont.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl` | `ZplOrientation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl` | `ZplPrintDocument.cs` | 58 | YES (AST) | ValueTask async, Propagates CancellationToken, Idempotency contract | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl.Imaging` | `MonochromeBitmapConverter.cs` | 374 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl.Imaging` | `ZplDitherAlgorithm.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl.Imaging` | `ZplGraphicFieldConverter.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-printing` | `EricksonLopez.Printing.Zpl.Imaging` | `ZplImageBuilderExtensions.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ComposedProcessStateMigrator.cs` | 31 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ICompensationHandler.cs` | 34 | YES (AST) | Uses Result<T>, ValueTask async | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `IProcess.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `IProcessHandler.cs` | 36 | YES (AST) | Uses Result<T>, ValueTask async | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `IProcessRegistry.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ISaga.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessContext.cs` | 126 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessCoordinator.cs` | 437 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessCoordinatorOptions.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessDiagnostics.cs` | 149 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessExecutionResult.cs` | 67 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessRegistry.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessStateMigrationPipeline.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessStateMigrationPipelineBuilder.cs` | 96 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessTransitionDefaults.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `ProcessTransitionResult.cs` | 196 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes` | `SagaCompensationEngine.cs` | 67 | YES (AST) | Uses Result<T>, ValueTask async | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CausationId.cs` | 198 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CompensationAction.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CompensationFailedException.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CompensationStep.cs` | 87 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CompositeCorrelationKey.cs` | 116 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ConcurrencyConflictException.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `CorrelationId.cs` | 205 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `IProcessCorrelation.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `IProcessState.cs` | 22 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `IProcessStateMigrator.cs` | 39 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `IProcessStateSerializer.cs` | 34 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `IProcessStore.cs` | 54 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ISagaSnapshotRepository.cs` | 32 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `InvalidProcessTransitionException.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `MessageId.cs` | 198 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessDefinitionAttribute.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessEffect.cs` | 196 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessException.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessHandlerAttribute.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessId.cs` | 178 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessInstance.cs` | 237 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessNotFoundException.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessSaveResult.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessStateRecord.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessStatus.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessType.cs` | 185 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessTypeAttribute.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `ProcessVersion.cs` | 184 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `Revision.cs` | 189 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Abstractions` | `SagaDefinitionAttribute.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Analyzers` | `ProcessTransitionAnalyzer.cs` | 118 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.DependencyInjection` | `ServiceCollectionExtensions.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Events` | `EventProcessDispatcher.cs` | 81 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Events` | `IEventProcessDispatcher.cs` | 38 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Events` | `ProcessEventsIdentifierExtensions.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Events` | `ProcessEventsServiceCollectionExtensions.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Generator` | `IsExternalInit.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Generator` | `ProcessSourceGenerator.cs` | 181 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Mediator` | `IMediatorProcessDispatcher.cs` | 42 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Mediator` | `MediatorProcessDispatcher.cs` | 132 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Mediator` | `ProcessMediatorServiceCollectionExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Outbox` | `IProcessOutboxDispatcher.cs` | 47 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Outbox` | `OutboxProcessDispatcher.cs` | 136 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Outbox` | `ProcessOutboxServiceCollectionExtensions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.MariaDb` | `MariaDbProcessStore.cs` | 264 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.MariaDb` | `ProcessMariaDbServiceCollectionExtensions.cs` | 44 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.MySql` | `MySqlProcessStore.cs` | 264 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.MySql` | `ProcessMySqlServiceCollectionExtensions.cs` | 44 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.Oracle` | `OracleProcessStore.cs` | 268 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.Oracle` | `ProcessOracleServiceCollectionExtensions.cs` | 44 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.PostgreSql` | `PostgreSqlProcessStore.cs` | 259 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.PostgreSql` | `ProcessPostgreSqlServiceCollectionExtensions.cs` | 43 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.SqlServer` | `ProcessSqlServerServiceCollectionExtensions.cs` | 43 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.SqlServer` | `SqlServerProcessStore.cs` | 262 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.Sqlite` | `ProcessSqliteServiceCollectionExtensions.cs` | 44 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Storage.Sqlite` | `SqliteProcessStore.cs` | 263 | YES (AST) | ValueTask async, Propagates CancellationToken, Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `CausationIdJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `CorrelationIdJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `MessageIdJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `ProcessIdJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `ProcessJsonSerializerOptions.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `ProcessTypeJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `ProcessVersionJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `RevisionJsonConverter.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.SystemTextJson` | `SystemTextJsonProcessStateSerializer.cs` | 95 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `Address.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `ComplexOrderState.cs` | 21 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `FaultInjectingProcessStore.cs` | 146 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `InMemoryProcessStore.cs` | 76 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `OrderItem.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `SampleOrderState.cs` | 12 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `SharedStorageTestJsonContext.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestCounterState.cs` | 11 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestIncrementCorrelation.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestIncrementEvent.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestOrderCreatedCorrelation.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestOrderCreatedEvent.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestOrderPaidEvent.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-processes` | `EricksonLopez.Processes.Testing` | `TestOrderState.cs` | 18 | YES (AST) | Saga / Process Manager | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `CompositeRateLimiter.cs` | 168 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `ConcurrencyAcquireResult.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `ConcurrencyPartition.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `ConcurrencyRateLimiter.cs` | 144 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `ConcurrencyRateLimiterOptions.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `FixedWindowPartition.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `FixedWindowRateLimiter.cs` | 76 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `IRateLimiter.cs` | 27 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `IRateLimiterPolicy.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `IRateLimiterPolicyRegistry.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimitLease.cs` | 160 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimiterOptions.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimiterPolicy.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimiterPolicyBuilder.cs` | 172 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimiterPolicyRegistry.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimitingErrorCodes.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimitingMetrics.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `RateLimitingServiceCollectionExtensions.cs` | 107 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `SlidingWindowPartition.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `SlidingWindowRateLimiter.cs` | 76 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `TokenBucketPartition.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting` | `TokenBucketRateLimiter.cs` | 76 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `DisableRateLimitingAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `EnableRateLimitingAttribute.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `EndpointRateLimitingExtensions.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `IDisableRateLimitingMetadata.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `IEnableRateLimitingMetadata.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `RateLimitingAspNetCoreExtensions.cs` | 82 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `RateLimitingHeaders.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `RateLimitingMiddleware.cs` | 153 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.AspNetCore` | `RateLimitingMiddlewareOptions.cs` | 72 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `Log.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RateLimitErrors.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RateLimitingRedisServiceCollectionExtensions.cs` | 121 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RedisRateLimiterOptions.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RedisSlidingWindowRateLimiter.cs` | 205 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RedisTokenBucketRateLimiter.cs` | 209 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-ratelimiting` | `EricksonLopez.RateLimiting.Redis` | `RedisTokenBucketRateLimiterOptions.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `PassthroughResiliencePipeline.cs` | 89 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `PassthroughResiliencePipelineT.cs` | 58 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResiliencePipelineBuilder.cs` | 186 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResiliencePipelineBuilderExtensions.cs` | 189 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResiliencePipelineBuilderT.cs` | 225 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResiliencePipelineRegistry.cs` | 104 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResiliencePolicyRegistry.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResilienceStrategyValidator.cs` | 105 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `ResultRetryClassifier.cs` | 184 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience` | `TransientExceptionClassifier.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `BackoffType.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `CircuitBreakerState.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `CircuitBreakerStateContext.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `CircuitBreakerStrategyOptions.cs` | 67 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `CircuitBrokenException.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `FallbackContext.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `FallbackStrategyOptions.cs` | 39 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `HedgingContext.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `HedgingStrategyOptions.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `HedgingStrategyOptionsT.cs` | 55 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IErrorClassifier.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResilienceExecutor.cs` | 94 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResiliencePipeline.cs` | 74 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResiliencePipelineBuilder.cs` | 104 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResiliencePipelineRegistry.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResiliencePipelineT.cs` | 43 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResiliencePolicy.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `IResultRetryClassifier.cs` | 35 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RateLimitRejectedException.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RateLimiterContext.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RateLimiterStrategyOptions.cs` | 53 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RateLimiterType.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResilienceConfigurationException.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResilienceContext.cs` | 232 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResilienceException.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResiliencePolicy.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResiliencePolicyNotFoundException.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResilienceStrategyOptions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `ResilienceTimeoutException.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RetryAttemptContext.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RetryStrategyOptions.cs` | 57 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `RetryabilityDecision.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `TimeoutContext.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Abstractions` | `TimeoutStrategyOptions.cs` | 29 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `AspNetCoreResilienceExtensions.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `CircuitBreakerHealthCheckExtensions.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `HttpClientResilienceExtensions.cs` | 85 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `ResilienceCircuitBreakerHealthCheck.cs` | 52 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `ResilienceDelegatingHandler.cs` | 58 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.AspNetCore` | `ResilienceEndpointMetadata.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.DependencyInjection` | `NamedPolicyRegistration.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.DependencyInjection` | `ResilienceConfigurationExtensions.cs` | 239 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.DependencyInjection` | `ResilienceOptions.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.DependencyInjection` | `ResilienceServiceCollectionExtensions.cs` | 149 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Mediator` | `IResilientRequest.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Mediator` | `MediatorResilienceExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Mediator` | `ResiliencePipelineBehavior.cs` | 56 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.OpenTelemetry` | `OpenTelemetryResilienceExtensions.cs` | 121 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.OpenTelemetry` | `ResilienceActivitySource.cs` | 96 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.OpenTelemetry` | `ResilienceMeter.cs` | 228 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyContextAdapter.cs` | 70 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyExceptionTranslator.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyPipelineBuilderTranslator.cs` | 501 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyResilienceExecutor.cs` | 248 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyResiliencePipeline.cs` | 177 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyResiliencePipelineT.cs` | 106 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-resilience` | `EricksonLopez.Resilience.Polly` | `PollyResilienceRegistration.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-result` | `EricksonLopez.Result` | `Error.cs` | 1009 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorBuilder.cs` | 292 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorEnumStrings.cs` | 102 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorEqualityComparer.cs` | 109 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorRetryability.cs` | 14 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorSeverity.cs` | 16 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ErrorType.cs` | 30 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `IResultOutcome.cs` | 34 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `Result.Combine.cs` | 414 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `Result.ValidateAll.cs` | 404 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `Result.cs` | 1159 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultExtensions.ValueTask.cs` | 1371 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultExtensions.cs` | 1574 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultLinqExtensions.cs` | 122 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultOfT.cs` | 900 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultState.cs` | 13 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultSyncExtensions.cs` | 404 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `ResultThrowHelper.cs` | 35 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result` | `WellKnownErrors.cs` | 31 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `BoolOperatorUsageAnalyzer.cs` | 113 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `BoolOperatorUsageCodeFix.cs` | 88 | YES (AST) | Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `ClosureCaptureAnalyzer.cs` | 240 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `ClosureCaptureCodeFix.cs` | 138 | YES (AST) | Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `DefaultResultReturnAnalyzer.cs` | 74 | YES (AST) | Uses Result<T>, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `DefaultResultReturnCodeFix.cs` | 131 | YES (AST) | Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `EndpointFilterOpenApiAnalyzer.cs` | 89 | YES (AST) | Uses Result<T>, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `ErrorBuilderDiscardedReturnAnalyzer.cs` | 120 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `ErrorBuilderDiscardedReturnCodeFix.cs` | 185 | YES (AST) | Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `HashSetErrorEqualityAnalyzer.cs` | 154 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `HashSetErrorEqualityCodeFix.cs` | 93 | YES (AST) | Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `IncludeDescriptionSecurityAnalyzer.cs` | 78 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `InnerErrorChainingAnalyzer.cs` | 123 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `LargeResultValueAnalyzer.cs` | 169 | YES (AST) | Uses Result<T>, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `MetadataChainingAnalyzer.cs` | 216 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `ResultExceptionBehaviorMessageAnalyzer.cs` | 104 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Analyzers` | `TraceOutcomeWithoutMetricsAnalyzer.cs` | 88 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `AspNetCoreJsonSerializerContext.cs` | 19 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ErrorDetailDto.cs` | 45 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ResultEndpointFilter.cs` | 130 | YES (AST) | Uses Result<T>, ValueTask async | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ResultEndpointRouteBuilderExtensions.cs` | 98 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ResultHttpExtensions.cs` | 411 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ResultHttpOptions.cs` | 506 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.AspNetCore` | `ResultServiceCollectionExtensions.cs` | 55 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Dapr` | `DaprErrorCodes.cs` | 28 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Dapr` | `DaprErrorResponse.cs` | 10 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Dapr` | `DaprResultPubSubExtensions.cs` | 61 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Dapr` | `DaprResultStateExtensions.cs` | 208 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.DomainErrors.Generators` | `DomainErrorClassModel.cs` | 80 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.DomainErrors.Generators` | `DomainErrorJsonParser.cs` | 159 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.DomainErrors.Generators` | `DomainErrorModel.cs` | 131 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.DomainErrors.Generators` | `DomainErrorParameterModel.cs` | 55 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.DomainErrors.Generators` | `DomainErrorsGenerator.cs` | 158 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.EntityFrameworkCore` | `EntityFrameworkErrorCodes.cs` | 39 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.EntityFrameworkCore` | `EntityFrameworkResultExtensions.cs` | 180 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.FluentValidation` | `FluentValidationResultExtensions.cs` | 305 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Generic` | `Result.Generic.cs` | 286 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Grpc` | `GrpcErrorMapper.cs` | 135 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Grpc` | `GrpcResultExtensions.cs` | 63 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Grpc` | `ResultServerInterceptor.cs` | 57 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.MassTransit` | `ResultConsumeFilter.cs` | 54 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.MassTransit` | `ResultConsumePipeConfiguratorExtensions.cs` | 29 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.MassTransit` | `ResultFault.cs` | 102 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Maybe` | `Maybe.cs` | 259 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Maybe` | `MaybeExtensions.cs` | 87 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.MediatR` | `ResultExceptionBehavior.cs` | 183 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.MediatR` | `ResultMediatRExtensions.cs` | 43 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.OpenApi` | `ResultOpenApiExtensions.cs` | 72 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.OpenTelemetry` | `ResultActivityAsyncExtensions.cs` | 205 | YES (AST) | Uses Result<T>, ValueTask async | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.OpenTelemetry` | `ResultActivityExtensions.cs` | 379 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.OpenTelemetry` | `ResultMetrics.cs` | 314 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.OpenTelemetry` | `ResultServiceCollectionExtensions.cs` | 46 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Polly` | `PollyResultExtensions.cs` | 142 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Polly` | `ResultResilienceStrategyBuilderExtensions.cs` | 89 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization` | `ErrorJsonConverter.cs` | 451 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization` | `ResultJsonConverter.cs` | 120 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization` | `ResultJsonSerializerContext.cs` | 31 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization` | `ResultOfTJsonConverter.cs` | 215 | YES (AST) | Uses Result<T> | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization.Generators` | `ContextInfo.cs` | 45 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization.Generators` | `IsExternalInit.cs` | 14 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization.Generators` | `ResultJsonConverterGenerator.cs` | 363 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization.Generators` | `ResultMetricsVersionGenerator.cs` | 112 | YES (AST) | Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Serialization.Generators` | `ResultTypeInfo.cs` | 31 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing` | `ErrorAssertions.cs` | 244 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing` | `ResultAssertionException.cs` | 110 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing` | `ResultAssertions.cs` | 2297 | YES (AST) | Uses Result<T>, ValueTask async | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing.NUnit` | `ResultAssertionNUnitException.cs` | 42 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing.NUnit` | `ResultNUnitAssertionConfig.cs` | 62 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing.XUnit` | `ResultAssertionXUnitException.cs` | 67 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-result` | `EricksonLopez.Result.Testing.XUnit` | `ResultXUnitAssertionConfig.cs` | 91 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-security` | `EricksonLopez.Security` | `AesGcmEncryptionEngine.cs` | 250 | YES (AST) | Uses Result<T>, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `AesGcmSecretProtector.cs` | 338 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `ApiKeyGenerator.cs` | 101 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `ApiKeyValidator.cs` | 106 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `Argon2idPasswordHasher.cs` | 323 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `BinarySecurityEnvelopeSerializer.cs` | 252 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `ChaCha20Poly1305EncryptionEngine.cs` | 246 | YES (AST) | Uses Result<T>, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `CompositePasswordHasher.cs` | 235 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `CompositeSecretResolver.cs` | 73 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `ConstantTimeComparer.cs` | 125 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `CryptographicRandom.cs` | 175 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `DelegateKeyRevocationNotifier.cs` | 69 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `EnvironmentSecretStore.cs` | 67 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `HkdfAesGcmEncryptionEngine.cs` | 299 | YES (AST) | Uses Result<T>, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `HmacSha256TokenHasher.cs` | 185 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `InMemoryApiKeyStore.cs` | 60 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `InMemoryKeyStore.cs` | 158 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `InProcessKeyRevocationNotifier.cs` | 78 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `KeyLifecycleManager.cs` | 330 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `KeyRing.cs` | 376 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `KeyRingOptions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `LegacyPbkdf2PasswordHasher.cs` | 344 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `OpaqueTokenGenerator.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `Pbkdf2PasswordHasher.cs` | 374 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `ProtectedSecret.cs` | 71 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `Secret.cs` | 138 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `SecretBuffer.cs` | 191 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `SecurityActivitySource.cs` | 73 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `SecurityMeter.cs` | 125 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `SecurityServiceCollectionExtensions.cs` | 205 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security` | `TimingSafeString.cs` | 94 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `AeadAlgorithm.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKey.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKeyCreatedEvent.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKeyId.cs` | 91 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKeyIssuanceResult.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKeyPolicy.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ApiKeyRevokedEvent.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `AuthenticatedContext.cs` | 102 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `CryptographicKey.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `EncryptedData.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `Fingerprint.cs` | 99 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IApiKeyGenerator.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IApiKeyStore.cs` | 38 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IApiKeyValidator.cs` | 24 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IAuthenticatedEncryptionEngine.cs` | 99 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IConstantTimeComparer.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ICryptographicRandomNumberGenerator.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IDigitalSignatureEngine.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IEncryptionKeyProvider.cs` | 36 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IKeyLifecycleManager.cs` | 56 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IKeyRevocationNotifier.cs` | 32 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IKeyRing.cs` | 88 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IKeyStore.cs` | 50 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `IPasswordHasher.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecret.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecretBuffer.cs` | 19 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecretOfT.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecretProtector.cs` | 74 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecretResolver.cs` | 23 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecretStore.cs` | 31 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecurityEnvelopeSerializer.cs` | 35 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecurityEvent.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISecurityPolicy.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ISimplePasswordHasher.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ITokenGenerator.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `ITokenHasher.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyIdentifier.cs` | 122 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyMetadata.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyPurpose.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyRevokedEvent.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyRotatedEvent.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyRotationPolicy.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyStatus.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `KeyVersion.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `Nonce.cs` | 110 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `OpaqueToken.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `PasswordHash.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `PasswordHashAlgorithm.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `PasswordPolicy.cs` | 152 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `PasswordVerificationResult.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `Redacted.cs` | 111 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `Salt.cs` | 109 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecretRotatedEvent.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecurityEnvelope.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecurityError.cs` | 239 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecurityEventSeverity.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecurityPolicyViolatedEvent.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `SecurityStamp.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Abstractions` | `TokenPolicy.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `DiagnosticIds.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `HardcodedSecretAnalyzer.cs` | 128 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `InsecurePasswordAlgorithmAnalyzer.cs` | 97 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `LoggingRawSecretAnalyzer.cs` | 121 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `NonConstantTimeComparisonAnalyzer.cs` | 129 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Analyzers` | `UndisposedSecretBufferAnalyzer.cs` | 86 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `ApiKeyAuthenticationHandler.cs` | 106 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `ApiKeyAuthenticationMiddleware.cs` | 120 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `ApiKeyAuthenticationOptions.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `AspNetCoreSecurityExtensions.cs` | 107 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `IRequestSecurityContext.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `IdentityPasswordHasherBridge.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `RequestSecurityContext.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `SecurityHeadersMiddleware.cs` | 102 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.AspNetCore` | `SecurityHeadersOptions.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Aws` | `AwsKmsKeyStore.cs` | 361 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Aws` | `AwsSecretsManagerSecretStore.cs` | 199 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Aws` | `AwsSecurityExtensions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Aws` | `AwsSecurityOptions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Azure` | `AzureKeyVaultKeyStore.cs` | 337 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Azure` | `AzureKeyVaultOptions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Azure` | `AzureKeyVaultSecretStore.cs` | 167 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Azure` | `AzureKeyVaultSecurityExtensions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography` | `AesGcmAuthenticatedEncryptionEngine.cs` | 183 | YES (AST) | Uses Result<T>, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography` | `ConstantTimeComparer.cs` | 55 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography` | `CryptographicRandomNumberGenerator.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography` | `Pbkdf2PasswordHasher.cs` | 253 | YES (AST) | ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography` | `ServiceCollectionExtensions.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `CK_MECHANISM.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `Pkcs11Constants.cs` | 83 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `Pkcs11DigitalSignatureEngine.cs` | 137 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `Pkcs11NativeLibrary.cs` | 164 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `Pkcs11SessionManager.cs` | 86 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.Pkcs11` | `ServiceCollectionExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `IXmlDigitalSignatureVerifier.cs` | 59 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `IXmlDigitalSigner.cs` | 30 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `XmlDigitalSignatureService.cs` | 425 | YES (AST) | Uses Result<T>, Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `XmlSignatureCertificateExtractor.cs` | 91 | YES (AST) | Uses Result<T>, Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `XmlSigningOptions.cs` | 141 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `XmlVerificationOptions.cs` | 97 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Cryptography.XmlDSig` | `XmlVerificationResult.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.GoogleCloud` | `GoogleCloudKmsKeyStore.cs` | 405 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.GoogleCloud` | `GoogleCloudSecretManagerStore.cs` | 190 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.GoogleCloud` | `GoogleCloudSecurityExtensions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.GoogleCloud` | `GoogleCloudSecurityOptions.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.HashiCorpVault` | `HashiCorpVaultClient.cs` | 393 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.HashiCorpVault` | `HashiCorpVaultKeyStore.cs` | 213 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.HashiCorpVault` | `HashiCorpVaultOptions.cs` | 67 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.HashiCorpVault` | `HashiCorpVaultSecretStore.cs` | 142 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.HashiCorpVault` | `HashiCorpVaultSecurityExtensions.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `Base32Encoding.cs` | 117 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `DelegateTotpReplayStore.cs` | 67 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `IRecoveryCodeGenerator.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `ITotpReplayStore.cs` | 29 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `ITotpService.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `InMemoryTotpReplayStore.cs` | 112 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `RecoveryCodeGenerator.cs` | 131 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `SecurityMfaServiceCollectionExtensions.cs` | 65 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `TotpHashAlgorithm.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `TotpOptions.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `TotpService.cs` | 428 | YES (AST) | ValueTask async, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Mfa` | `TotpSetupInfo.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `ISafeDnsResolver.cs` | 21 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `IpAddressRange.cs` | 168 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `SafeDnsResolver.cs` | 253 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `SafeHttpClientFactory.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `SafeSocketsHttpHandler.cs` | 248 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Network` | `SsrfProtectionOptions.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.OpenTelemetry` | `SecurityOpenTelemetryExtensions.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Pki` | `CertificateChainValidator.cs` | 93 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Pki` | `CertificateRevocationStatus.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Pki` | `CertificateValidationOptions.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Pki` | `ICertificateChainValidator.cs` | 19 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Pki` | `SecurityPkiServiceCollectionExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `HaveIBeenPwnedClient.cs` | 173 | YES (AST) | Uses Result<T>, Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `HibpOptions.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `HibpServiceCollectionExtensions.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `IHaveIBeenPwnedClient.cs` | 31 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `IPasswordPwnedValidator.cs` | 22 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `PasswordPwnedValidator.cs` | 71 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `PwnedPasswordCheckResult.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Privacy.Hibp` | `PwnedPasswordEntry.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `ISaml2AssertionDecryptor.cs` | 21 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `ISaml2ClaimsMapper.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `ISaml2Service.cs` | 113 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `ISaml2SignatureValidator.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `ISaml2XswValidator.cs` | 20 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Assertion.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2AssertionDecryptor.cs` | 107 | YES (AST) | Uses Result<T>, Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Attribute.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2AuthenticationResult.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2AuthnRequest.cs` | 114 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2AuthnStatement.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Binding.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2ClaimsMapper.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Conditions.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2LogoutRequest.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2LogoutResponse.cs` | 76 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2NameId.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2NameIdFormat.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Options.cs` | 124 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Response.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Service.cs` | 852 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2ServiceCollectionExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2SignatureLocation.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2SignatureValidator.cs` | 145 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Status.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2StatusCode.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2Subject.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2SubjectConfirmation.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Saml2` | `Saml2XswValidator.cs` | 113 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `DeterministicRandomNumberGenerator.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `FakeKeyStore.cs` | 120 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `FakeLogRecord.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `FakeLogger.cs` | 111 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `FakePasswordHasher.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `FakeSecretProtector.cs` | 126 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `Fido2AttestationTestBuilder.cs` | 356 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `SamlTestMessageBuilder.cs` | 335 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `SecurityAssert.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.Testing` | `TestHttpMessageHandler.cs` | 129 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AndroidSafetyNetAttestationVerifier.cs` | 277 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AttestationConveyancePreference.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AttestationObject.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AttestationStatement.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AttestedCredentialData.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorAssertionRawResponse.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorAttachment.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorAttestationRawResponse.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorData.cs` | 88 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorDataFlags.cs` | 59 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `AuthenticatorDataParser.cs` | 102 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CollectedClientData.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CoseAlgorithmIdentifier.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CoseEllipticCurve.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CoseKeyParser.cs` | 119 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CoseKeyType.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CosePublicKey.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CredentialCreateOptions.cs` | 88 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `CredentialRequestOptions.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `FidoU2FAttestationVerifier.cs` | 145 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `IAttestationVerifier.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `IAuthenticatorDataParser.cs` | 20 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `ICoseKeyParser.cs` | 20 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `IWebAuthnCeremonyService.cs` | 63 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `NoneAttestationVerifier.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `PackedAttestationVerifier.cs` | 170 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `PublicKeyCredentialDescriptor.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `PublicKeyCredentialParameters.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `PublicKeyCredentialType.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `PublicKeyCredentialUserEntity.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `RelyingPartyIdentity.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `ResidentKeyRequirement.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `TpmAttestationVerifier.cs` | 207 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `UserVerificationRequirement.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `VerifiedCredentialAssertion.cs` | 67 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `VerifiedCredentialRegistration.cs` | 83 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `WebAuthnCeremonyService.cs` | 519 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `WebAuthnOptions.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2` | `WebAuthnServiceCollectionExtensions.cs` | 54 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `AuthenticatorMetadata.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `AuthenticatorStatus.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `AuthenticatorStatusReport.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `HttpMds3MetadataService.cs` | 356 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `IMds3MetadataService.cs` | 49 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `Mds3Options.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.WebAuthn.Fido2.Mds3` | `Mds3ServiceCollectionExtensions.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacAttributeCategory.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacCombiningAlgorithm.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacContext.cs` | 114 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacDecision.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacDecisionStatus.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacEffect.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacPolicy.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacPolicyEngine.cs` | 213 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `AbacRule.cs` | 69 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-security` | `EricksonLopez.Security.ZeroTrust` | `IAbacPolicyEngine.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `AggregateRoot.cs` | 195 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `DomainEvent.cs` | 110 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `DomainEventIdentityEqualityComparer.cs` | 38 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `Entity.cs` | 106 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `IAggregateRoot.cs` | 7 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `IDomainEventDispatcher.cs` | 37 | YES (AST) | ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `IEntity.cs` | 8 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `IEntityOfT.cs` | 17 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `IHasDomainEvents.cs` | 48 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `OperationTimeContext.cs` | 76 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel` | `OperationTimeScope.cs` | 62 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `ConventionStrongIdTypeHandler.cs` | 154 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `DapperBclTypeHandlerRegistry.cs` | 28 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `DapperStrongIdRegistry.cs` | 207 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `DateOnlyTypeHandler.cs` | 32 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `DateTimeOffsetTypeHandler.cs` | 37 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `StrongIdTypeHandler.cs` | 124 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Dapper` | `TimeOnlyTypeHandler.cs` | 32 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `DomainEventDispatchTiming.cs` | 25 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `DomainEventsInterceptor.cs` | 503 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `EntityEqualityComparer.cs` | 51 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `EntityEqualityComparerStatic.cs` | 40 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `SharedKernelEntityFrameworkServiceCollectionExtensions.cs` | 50 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `SharedKernelModelConfigurationExtensions.cs` | 157 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.EntityFrameworkCore` | `StrongIdValueConverter.cs` | 51 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Json` | `SharedKernelJsonModifiers.cs` | 38 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Json` | `StrongIdJsonConverter.cs` | 88 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Json` | `StrongIdJsonConverterFactory.cs` | 110 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.OpenTelemetry` | `OpenTelemetryDomainEventDispatcher.cs` | 279 | YES (AST) | ValueTask async, Propagates CancellationToken | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.OpenTelemetry` | `SharedKernelInstrumentation.cs` | 120 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.OpenTelemetry` | `SharedKernelOpenTelemetryExtensions.cs` | 37 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `AuditAttribute.cs` | 26 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `AuditFieldType.cs` | 34 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `ColumnAttribute.cs` | 36 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `EntityMetadata.cs` | 93 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `PropertyMetadata.cs` | 77 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `TableAttribute.cs` | 31 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Persistence` | `TenantScopedAttribute.cs` | 13 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.SourceGenerators` | `DapperRegistrationGenerator.cs` | 241 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.SourceGenerators` | `MetadataSourceGenerator.cs` | 257 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Testing` | `AggregateRootTestExtensions.cs` | 47 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-shared-kernel` | `EricksonLopez.SharedKernel.Testing` | `DomainEventCollector.cs` | 94 | YES (AST) | Production implementation | Foundational standard |
| `dotnet-specification` | `EricksonLopez.Specification` | `BetweenExtensions.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `CompositeSpecification.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `CompositionKind.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionCompilationCache.cs` | 155 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionComposer.cs` | 130 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionDebugFormatter.cs` | 289 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionEqualityComparer.cs` | 220 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionHasher.cs` | 123 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionInterpreter.cs` | 297 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ExpressionSimplifier.cs` | 125 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `FullTextExtensions.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `LambdaSpecification.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `NegatedSpecification.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `ParameterReplacer.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `QuerySpecExtensions.cs` | 118 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `RangeExtensions.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `Spec.cs` | 419 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `Specification.cs` | 232 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `SpecificationDiagnostics.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `SpecificationVersion.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification` | `TypeForwarders.cs` | 4 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `CursorClause.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `CursorDirection.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `ExpressionDebugFormatterRegistry.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `IExpressionSpecification.cs` | 32 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `IReadRepository.cs` | 127 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `ISpecification.cs` | 28 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `OrderClause.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `OrderDirection.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `QuerySpec.cs` | 280 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Abstractions` | `QuerySpecProjected.cs` | 293 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `AnalyzerExtensions.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `ArdalisMigrationAnalyzer.cs` | 57 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `ArdalisMigrationCodeFixProvider.cs` | 85 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `AsyncInExpressionAnalyzer.cs` | 86 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `DomainSpecificationLayerAnalyzer.cs` | 81 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `ExpressionInvokeAnalyzer.cs` | 80 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `InfrastructureInSpecAnalyzer.cs` | 111 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `IsSatisfiedByInExpressionAnalyzer.cs` | 86 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `OrderingWithoutPaginationAnalyzer.cs` | 103 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `PotentialClientSideEvaluationAnalyzer.cs` | 128 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `SpecificationDiagnosticDescriptors.cs` | 161 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `SpecificationMutableStateAnalyzer.cs` | 80 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `SpecificationSealedAnalyzer.cs` | 58 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `SpecificationSealedCodeFixProvider.cs` | 71 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Analyzers` | `UnboundedQueryAnalyzer.cs` | 86 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Dapper` | `QuerySpecDapperExtensions.cs` | 249 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.DapperExtensions` | `IUnitOfWork.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.DapperExtensions` | `SpecificationDapperExtensions.cs` | 158 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `EfReadRepository.cs` | 145 | YES (AST) | Propagates CancellationToken, Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `EfReadRepositoryOfT.cs` | 33 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `EfSpecificationEvaluator.cs` | 79 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `ISpecificationEvaluator.cs` | 31 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `QuerySpecEfCoreExtensions.cs` | 83 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.EntityFrameworkCore` | `SpecificationEntityFrameworkServiceCollectionExtensions.cs` | 81 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Generators` | `NamedTypeSymbolExtensions.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Generators` | `SpecificationGenerator.cs` | 312 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Linq` | `QuerySpecLinqExtensions.cs` | 353 | YES (AST) | Specification pattern | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MariaDb` | `MariaDbDialect.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MongoDB` | `MongoReadRepository.cs` | 71 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MongoDB` | `MongoSpecificationEvaluator.cs` | 131 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MongoDB` | `MongoSpecificationExtensions.cs` | 93 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MsSql` | `MsSqlDialect.cs` | 117 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.MySql` | `MySqlDialect.cs` | 84 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Oracle` | `OracleDialect.cs` | 98 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.PostgreSql` | `PostgreSqlDialect.cs` | 160 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Result` | `ReadRepositoryResultExtensions.cs` | 159 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `AndPredicateNode.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `BetweenPredicateNode.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `BinaryPredicateNode.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `FullTextPredicateNode.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `IColumnNameResolver.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `ISqlDialect.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `InPredicateNode.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `NotPredicateNode.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `OrPredicateNode.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `QueryModel.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `QueryPlanCache.cs` | 187 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `QuerySpecTranslator.cs` | 603 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `RangePredicateNode.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `RawPredicateNode.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SnakeCaseColumnNameResolver.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlBinaryOperator.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlDialectBase.cs` | 444 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlOrderNode.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlParameter.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlPredicateNode.cs` | 8 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlQuery.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `SqlQueryType.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sql` | `VerbatimColumnNameResolver.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-specification` | `EricksonLopez.Specification.Sqlite` | `SqliteDialect.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `AotSqlRendererBase.cs` | 172 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkBuilder.cs` | 106 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkInsertIgnoreOperation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkInsertOperation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkMergeOperation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkUpdateOperation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `BulkUpsertOperation.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `CaseExpressionBuilder.cs` | 134 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ColumnFlags.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ColumnMetadata.cs` | 36 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ColumnSelectionEngine.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ColumnToken.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `CompilationContext.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `CursorPaginationExtensions.cs` | 63 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `DeleteQuery.cs` | 227 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `DiffUpdateExtensions.cs` | 79 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `DynamicSortingExtensions.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `EntityMetadataResolver.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ExceptColumnsRule.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ExcludeGeneratedRule.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ExcludePrimaryKeysRule.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `FilterExtensions.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `IEntityMetadata.cs` | 59 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `IEntityMetadataProvider.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ISqlFilter.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `IgnoreNullsRule.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `InsertBuilder.cs` | 111 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `InsertQuery.cs` | 362 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `OnlyColumnsRule.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `PagedList.cs` | 3 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `Param.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `ParameterManager.cs` | 103 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `QueryContract.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `QueryContractExtensions.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `QueryFingerprinter.cs` | 82 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `RawQuery.cs` | 136 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SelectQuery.cs` | 1156 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `Sql.cs` | 310 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlBuilderDiagnostics.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlCompilerBase.cs` | 828 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlCompilerVisitor.cs` | 825 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlEntityCache.cs` | 66 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlExpressionVisitor.cs` | 665 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlNamingHelper.cs` | 114 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlNodePartition.cs` | 170 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlParameter.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `SqlQueryFingerprintExtensions.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `StringBuilderPool.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `StrykerWorkarounds.cs` | 65 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `UpdateBuilder.cs` | 135 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `UpdateQuery.cs` | 330 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `Window.cs` | 177 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder` | `WindowBuilder.cs` | 186 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `BulkInsertResult.cs` | 49 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `BulkOptions.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `BulkSqlResult.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `CaseNode.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `CaseWhenBranch.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ColumnFlags.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ColumnMetadata.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ColumnSelectionContext.cs` | 80 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ColumnToken.cs` | 9 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `CompositeCursorNode.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ConcurrencyTokenNode.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `CteNode.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `CursorKey.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `DatabaseGeneratedAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `DbConcurrencyException.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `DefaultValuesNode.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `DeleteNodes.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `DistinctOnNode.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `Error.cs` | 3 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ExistsWhereNode.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ExpressionHavingNode.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ExpressionSelectNode.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ExpressionWhereNode.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `FromNode.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `GeneratedColumnAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `GroupByNode.cs` | 40 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `GroupByType.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IAstQuery.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IBulkOperation.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IBulkSerializer.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IColumnSelectionRule.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IDeleteFromBuilder.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IDeleteWhereBuilder.cs` | 41 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IEntitySource.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IParameterManager.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IQueryFingerprinter.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlCompiler.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlEntity.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlNode.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlQuery.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlRenderer.cs` | 100 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ISqlVisitor.cs` | 145 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IStaticEntityMetadata.cs` | 98 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ITypeHandler.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IUpdateSetBuilder.cs` | 106 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IUpdateWhereBuilder.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `IndexedAttribute.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `InsertNode.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `InsertSelectNode.cs` | 45 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `JoinNode.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `JoinType.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `LimitOffsetNode.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `MaterializationHint.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `NullsPosition.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `OnConflictNode.cs` | 17 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `OrderByNode.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `PostgreSqlCompositeTypeAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `PostgreSqlEnumAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ProviderCapability.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `QueryAliasNode.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RawHavingNode.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RawJoinNode.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RawOrderByNode.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RawSelectNode.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RawWhereNode.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RequiresCapabilityAttribute.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ReturningNode.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `RulePhase.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ScalarSubquerySelectNode.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SelectNode.cs` | 21 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SetNode.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SetOperationNodes.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SkeletonExpressionVisitor.cs` | 67 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlBuilderException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlEntityAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlExtensionNode.cs` | 16 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlOperation.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlResult.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlSafetyException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlSyntaxException.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlValidationException.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SqlVisitorBase.cs` | 101 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SubqueryFromNode.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `SubqueryJoinNode.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ThenByNode.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `UnnestNode.cs` | 21 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `UpdateNode.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `ValuesNode.cs` | 14 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `WindowFunctionNode.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `WindowNodes.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Abstractions` | `WindowPageNode.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `BatchSizeExceedsMaxAnalyzer.cs` | 120 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `CartesianJoinAnalyzer.cs` | 113 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `DapperCompilerAnalyzer.cs` | 58 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `DeleteWithoutWhereAnalyzer.cs` | 259 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `DeleteWithoutWhereCodeFix.cs` | 112 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `DialectSpecificOverloadAnalyzer.cs` | 63 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `DynamicIdentifierAnalyzer.cs` | 138 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `JoinConditionAnalyzer.cs` | 90 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `LargeOffsetAnalyzer.cs` | 66 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `LikeWildcardAnalyzer.cs` | 83 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `MergeQueryAnalyzer.cs` | 86 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `MissingColumnAnalyzer.cs` | 98 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `MissingIndexAnalyzer.cs` | 75 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `MissingSourceGeneratorAnalyzer.cs` | 118 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `QueryPerformanceAnalyzer.cs` | 74 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `RawStringOverloadAnalyzer.cs` | 105 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `RedundantWhereAnalyzer.cs` | 66 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `RetryInsideTransactionAnalyzer.cs` | 141 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SchemaValidator.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SelectStarAnalyzer.cs` | 66 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SelectStarCodeFix.cs` | 64 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SqlKataMigrationAnalyzer.cs` | 62 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SqlKataMigrationCodeFixProvider.cs` | 121 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `SyncOnUiThreadAnalyzer.cs` | 61 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `TypeMapRegistrationAnalyzer.cs` | 61 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `UnsafeStringConcatenationAnalyzer.cs` | 70 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Analyzers` | `UnsafeStringConcatenationCodeFix.cs` | 95 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Aot` | `AotConnectionExtensions.cs` | 365 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Aot` | `AotQueryExecutor.cs` | 274 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `BoundSelectQuery.cs` | 125 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `ConnectionSqlExtensions.cs` | 157 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `CountedPagedList.cs` | 47 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `DapperConcurrencyExtensions.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `DapperExtensions.cs` | 612 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `DapperMultiMappingExtensions.cs` | 424 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `DapperPaginationExtensions.cs` | 206 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `IBulkStrategy.cs` | 44 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `JsonbTypeHandler.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `NpgsqlParameterHelper.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `PagedList.cs` | 171 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `PostgreSqlTypeHandlerRegistrar.cs` | 31 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `SqlBuilderConnectionContext.cs` | 70 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `SqlBuilderDapperBulkExtensions.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper` | `SqlResultExtensions.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Dapper.Aot` | `AotDapperExtensions.cs` | 236 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MariaDb` | `MariaDbCompiler.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MariaDb` | `MariaDbExtensions.cs` | 140 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MariaDb` | `MariaDbRenderer.cs` | 52 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MariaDb` | `MariaDbVisitor.cs` | 61 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlBatchStrategy.cs` | 180 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlBulkMergeStrategy.cs` | 188 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlCompiler.cs` | 168 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlExtensions.cs` | 115 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlRenderer.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.MySql` | `MySqlVisitor.cs` | 130 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.OpenTelemetry` | `SqlBuilderInstrumentation.cs` | 87 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleBulkCopyStrategy.cs` | 62 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleCompiler.cs` | 294 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleDialectVersion.cs` | 20 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleEntityDataReader.cs` | 147 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleParameterManager.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleRenderer.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Oracle` | `OracleVisitor.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Pagination` | `SqlBuilderPaginationExtensions.cs` | 237 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `BulkParameters.Generic.cs` | 99 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `BulkParameters.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `CopyNode.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `CopyQuery.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `NpgsqlBulkMergeStrategy.cs` | 168 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `NpgsqlCopyStrategy.cs` | 169 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PgSql.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PostgreSqlCompiler.cs` | 136 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PostgreSqlDapperExtensions.cs` | 294 | YES (AST) | Propagates CancellationToken, PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PostgreSqlExtensions.cs` | 231 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PostgreSqlRenderer.cs` | 218 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `PostgreSqlVisitor.cs` | 102 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.PostgreSql` | `TransactionExtensions.cs` | 97 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `FilterGenerator.cs` | 154 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `FilterModel.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `MultiMapDescriptorGenerator.cs` | 81 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `PropertyModel.cs` | 8 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `SqlEntityGenerator.cs` | 538 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `SqlEntityModel.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SourceGenerators` | `SqlEntityPropertyModel.cs` | 15 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `EntityDataReader.cs` | 142 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `SqlBulkCopyStrategy.cs` | 133 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `SqlBulkMergeStrategy.cs` | 222 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `SqlServerCompiler.cs` | 253 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `SqlServerRenderer.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.SqlServer` | `SqlServerVisitor.cs` | 110 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Sqlite` | `SqliteCompiler.cs` | 66 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Sqlite` | `SqliteRenderer.cs` | 58 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Sqlite` | `SqliteVisitor.cs` | 137 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Address.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `AuditLog.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Category.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `CrudTestsBase.cs` | 762 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `CrudTestsBase.cs` | 134 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `CrudUser.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Customer.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `CustomerBuilder.cs` | 75 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `DatabaseFixture.cs` | 190 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `DiagnosticActivityScope.cs` | 48 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `DummyEntity.cs` | 134 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `GoldenFileAssert.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `IntegrationTestBase.cs` | 66 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Invoice.cs` | 53 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `MockSqlCompiler.cs` | 86 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `MySqlFixture.cs` | 404 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `ObjectMother.cs` | 255 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `OracleBooleanHandler.cs` | 33 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `OracleCrudUser.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `OracleFixture.cs` | 387 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Order.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `OrderBuilder.cs` | 88 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `OrderItem.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Payment.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `PostgreSqlFixture.cs` | 346 | YES (AST) | PostgreSQL UNNEST bulk pattern | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Product.cs` | 50 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `ProductBuilder.cs` | 104 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `QueryAssert.cs` | 141 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `QueryComparer.cs` | 90 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `QueryComparerResult.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `QueryTestingExtensions.cs` | 85 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `Role.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `SnapshotAssert.cs` | 107 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `SqlServerFixture.cs` | 306 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `SqliteFixture.cs` | 300 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `StandardDataset.cs` | 74 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `TestDataSeeder.cs` | 360 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `TestEntity.cs` | 25 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `TestUser.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `ThreeColumnEntity.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `User.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `UserBuilder.cs` | 88 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-sql-builder` | `EricksonLopez.SqlBuilder.Testing` | `UserRole.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `AmbientTransactionScope.cs` | 76 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `DelegateDbConnectionFactory.cs` | 62 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `DialectResolver.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `GenericSqlDialect.cs` | 22 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `IsolationLevelConverter.cs` | 30 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `JoinExistingTransactionScope.cs` | 73 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `MySqlDialect.cs` | 36 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `OracleDialect.cs` | 35 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `PhysicalTransaction.cs` | 331 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `PostgreSqlDialect.cs` | 27 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `Savepoint.cs` | 142 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `SavepointTransactionScope.cs` | 100 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `SqlServerDialect.cs` | 28 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `SqliteDialect.cs` | 26 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `SuppressedTransactionScope.cs` | 88 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `TransactionContext.cs` | 227 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `TransactionDiagnostics.cs` | 185 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `TransactionManager.cs` | 362 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `TransactionServiceCollectionExtensions.cs` | 94 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction` | `TransactionStateMachine.cs` | 70 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `IDatabaseDialect.cs` | 49 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `IDbConnectionFactory.cs` | 25 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `ISavepoint.cs` | 31 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `ITransaction.cs` | 53 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `ITransactionContext.cs` | 83 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `ITransactionEnlistment.cs` | 45 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `ITransactionManager.cs` | 97 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `NestedTransactionBehavior.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionCommitException.cs` | 51 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionException.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionIsolationLevel.cs` | 71 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionOptions.cs` | 85 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionPostCommitException.cs` | 38 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionRollbackException.cs` | 29 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionState.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionStateException.cs` | 42 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Abstractions` | `TransactionTimeoutException.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Analyzers` | `ConnectionManipulationAnalyzer.cs` | 69 | YES (AST) | Propagates CancellationToken, Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Dapper` | `TransactionDapperExtensions.cs` | 404 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.EntityFrameworkCore` | `DbContextTransactionExtensions.cs` | 33 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MariaDb` | `MariaDbConnectionFactory.cs` | 41 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MariaDb` | `MariaDbErrorClassifier.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MariaDb` | `MariaDbTransactionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Mediator` | `ITransactionalCommand.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Mediator` | `ITransactionalCommandOptions.cs` | 32 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Mediator` | `TransactionMediatorServiceCollectionExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Mediator` | `TransactionPipelineBehavior.cs` | 101 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Mediator` | `TransactionalAttribute.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MySql` | `MySqlConnectionFactory.cs` | 41 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MySql` | `MySqlErrorClassifier.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.MySql` | `MySqlTransactionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Oracle` | `OracleConnectionFactory.cs` | 41 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Oracle` | `OracleErrorClassifier.cs` | 93 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Oracle` | `OracleTransactionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.PostgreSql` | `PostgreSqlConnectionFactory.cs` | 70 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.PostgreSql` | `PostgreSqlErrorClassifier.cs` | 122 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.PostgreSql` | `PostgreSqlTransactionExtensions.cs` | 57 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Resilience` | `PollyTransactionExtensions.cs` | 35 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Result` | `TransactionResultExtensions.cs` | 169 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Foundational standard |
| `dotnet-transaction` | `EricksonLopez.Transaction.SqlServer` | `SqlServerConnectionFactory.cs` | 41 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.SqlServer` | `SqlServerErrorClassifier.cs` | 99 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.SqlServer` | `SqlServerTransactionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Sqlite` | `SqliteConnectionFactory.cs` | 41 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Sqlite` | `SqliteErrorClassifier.cs` | 60 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Sqlite` | `SqliteTransactionExtensions.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Testing` | `FakeTransaction.cs` | 127 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Testing` | `FakeTransactionContext.cs` | 103 | YES (AST) | Uses Result<T>, ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-transaction` | `EricksonLopez.Transaction.Testing` | `FakeTransactionManager.cs` | 114 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Address.cs` | 120 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Barcode.cs` | 33 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `BatchNumber.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `BusinessDate.cs` | 190 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Code.cs` | 47 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Comment.cs` | 60 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `CompanyName.cs` | 32 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ContentType.cs` | 34 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Country.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `CreatedBy.cs` | 30 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `CurrencyCode.cs` | 244 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `CustomerCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DateRange.cs` | 226 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DeletedBy.cs` | 30 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DepartmentName.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Description.cs` | 38 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DiscountRate.cs` | 247 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DisplayName.cs` | 28 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DocumentNumber.cs` | 48 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `DomainException.cs` | 39 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Email.cs` | 234 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `EmployeeCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ExchangeRate.cs` | 116 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ExternalReference.cs` | 35 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `FileName.cs` | 70 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `FirstName.cs` | 32 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `FullName.cs` | 98 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `GeoCoordinate.cs` | 179 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `HierarchyPath.cs` | 177 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `HmacSha256Hash.cs` | 53 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `IValueObject.cs` | 10 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `IValueObjectT.cs` | 11 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `LanguageCode.cs` | 32 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `LastName.cs` | 32 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `LicenseKey.cs` | 58 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `LocaleCode.cs` | 50 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `MessageBody.cs` | 60 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `MiddleName.cs` | 50 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ModifiedBy.cs` | 30 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Money.cs` | 722 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Name.cs` | 28 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `NationalId.cs` | 42 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Note.cs` | 60 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `NumericValidation.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `OrderNumber.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `PassportNumber.cs` | 44 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `PasswordHash.cs` | 49 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Percentage.cs` | 276 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `PhoneNumber.cs` | 206 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `PositionTitle.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `PostalCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Quantity.cs` | 233 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Range.cs` | 169 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `RangeExtensions.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ReceiptNumber.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ReferenceNumber.cs` | 51 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `RegulatoryRuleAttribute.cs` | 34 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `RegulatoryRuleAttribute.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SKU.cs` | 40 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SalesChannelCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SensitiveDataAttribute.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SerialNumber.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SingleValueObject.cs` | 165 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `StringPipeline.cs` | 262 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `StringValueObject.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `Subject.cs` | 35 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SupplierCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `SwiftBic.cs` | 101 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `TaxRate.cs` | 230 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `TenantCode.cs` | 43 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `TimeRange.cs` | 247 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `TimeZoneCode.cs` | 32 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ValueObject.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `ValueObjectAttribute.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `VehicleVin.cs` | 152 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `WarehouseCode.cs` | 31 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects` | `WebsiteUrl.cs` | 54 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Analyzers` | `ValueObjectConstructorAnalyzer.cs` | 97 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Analyzers` | `ValueObjectDefaultInitializationAnalyzer.cs` | 87 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Analyzers` | `ValueObjectFactoryAnalyzer.cs` | 79 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Analyzers` | `ValueObjectImmutabilityAnalyzer.cs` | 91 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Dapper` | `SingleValueObjectTypeHandler.cs` | 73 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Dapper` | `StructValueObjectTypeHandler.cs` | 67 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Dapper` | `ValueObjectTypeHandler.cs` | 40 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.DomainPrimitives` | `DomainPrimitiveErrorExtensions.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.DomainPrimitives` | `ValueObjectDomainPrimitiveExtensions.cs` | 64 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `CurrencyCodeValueConverter.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `EmailValueConverter.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `PercentageValueConverter.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `PhoneNumberValueConverter.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `PostalCodeValueConverter.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `QuantityValueConverter.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `SingleValueObjectValueConverter.cs` | 77 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `StringValueObjectValueConverter.cs` | 69 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `TaxRateValueConverter.cs` | 23 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.EntityFrameworkCore` | `ValueObjectModelConfigurationExtensions.cs` | 37 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cae.cs` | 111 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Caea.cs` | 110 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cai.cs` | 110 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cbu.cs` | 215 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cdi.cs` | 141 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cuil.cs` | 151 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cuit.cs` | 247 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `Cvu.cs` | 148 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `JurisdictionCode.cs` | 184 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `PointOfSale.cs` | 136 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `VatRate.cs` | 177 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `VoucherLetter.cs` | 146 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `VoucherNumber.cs` | 136 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Argentina` | `VoucherType.cs` | 199 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `DocumentReference.cs` | 69 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `DteTypeCode.cs` | 185 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `FiscalFolio.cs` | 128 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `Rut.cs` | 270 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `TaxRateVat.cs` | 154 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Chile` | `WithholdingRate.cs` | 172 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `AuthorizationRange.cs` | 68 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `CiiuCode.cs` | 82 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `Cude.cs` | 89 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `Cufe.cs` | 88 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `Cune.cs` | 88 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `DaneMunicipalityCode.cs` | 95 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `Nit.cs` | 239 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `RejectionReasonCode.cs` | 103 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Colombia` | `TaxTypeCode.cs` | 122 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `Cedula.cs` | 69 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `CedulaChecksum.cs` | 46 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `DgiiChecksum.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `DgiiClassification.cs` | 26 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `DgiiExpenseType.cs` | 43 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `EcfAuthSeed.cs` | 188 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `EcfInformationalSubtotal.cs` | 129 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `EcfType.cs` | 130 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `ElectronicNcf.cs` | 120 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `FiscalPeriod.cs` | 169 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `Ncf.cs` | 101 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `NcfExpirationDate.cs` | 91 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `NcfType.cs` | 133 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `Nss.cs` | 72 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `NssChecksum.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `ProvinceMunicipality.cs` | 130 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `Rnc.cs` | 82 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `SecurityCode.cs` | 56 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `TaxpayerId.cs` | 105 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.DominicanRepublic` | `TaxpayerIdType.cs` | 18 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `CfdiUsageCode.cs` | 164 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `Curp.cs` | 154 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `FiscalUuid.cs` | 140 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `IdCcp.cs` | 141 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `PaymentFormCode.cs` | 169 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `PedimentoNumber.cs` | 164 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `Rfc.cs` | 197 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Mexico` | `TaxRegimeCode.cs` | 170 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `AffectationTypeCode.cs` | 157 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `CpeIdentifier.cs` | 183 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `CpeTypeCode.cs` | 142 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `DetractionAccount.cs` | 121 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `Ruc.cs` | 207 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `SunatProductCode.cs` | 141 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `TaxPeriod.cs` | 153 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Fiscal.Peru` | `UbigeoCode.cs` | 130 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Generators` | `ValueObjectIncrementalGenerator.cs` | 477 | YES (AST) | Roslyn Incremental Generator / Analyzer | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `JsonSerializerOptionsExtensions.cs` | 28 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `MoneyJsonConverter.cs` | 96 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `RangeJsonConverter.cs` | 89 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `SingleValueObjectJsonConverter.cs` | 69 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `StringValueObjectJsonConverter.cs` | 54 | YES (AST) | Uses Result<T> | Architectural invariant |
| `dotnet-value-objects` | `EricksonLopez.ValueObjects.Serialization.Json` | `ValueObjectJsonConverterFactory.cs` | 304 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `IWebhookDeadLetterSink.cs` | 26 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `IWebhookReplayDetector.cs` | 22 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `IWebhookSender.cs` | 26 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `InMemoryWebhookDeadLetterSink.cs` | 100 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `InMemoryWebhookReplayDetector.cs` | 105 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `NoOpWebhookDeadLetterSink.cs` | 21 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `SafeSocketsHttpHandlerFactory.cs` | 136 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookDeliveryResult.cs` | 22 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookDiagnostics.cs` | 55 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookErrors.cs` | 64 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookHeaders.cs` | 49 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookMessage.cs` | 87 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookPayload.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookPayloadTooLargeException.cs` | 44 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookProtocol.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookReceiverProtocol.cs` | 24 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSecret.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSender.cs` | 414 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSenderExtensions.cs` | 51 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSenderOptions.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSenderProtocol.cs` | 19 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookServiceCollectionExtensions.cs` | 74 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks` | `WebhookSigner.cs` | 630 | YES (AST) | Propagates CancellationToken, ZeroMemory security hygiene | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `IWebhookValidator.cs` | 24 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `WebhookAspNetCoreExtensions.cs` | 106 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `WebhookEndpointFilter.cs` | 60 | YES (AST) | ValueTask async | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `WebhookReceiverMiddleware.cs` | 123 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `WebhookReceiverOptions.cs` | 123 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.AspNetCore` | `WebhookValidator.cs` | 251 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.Redis` | `DeadLetterEnvelope.cs` | 12 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.Redis` | `DeadLetterJsonContext.cs` | 13 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.Redis` | `RedisWebhookDeadLetterSink.cs` | 54 | YES (AST) | Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.Redis` | `RedisWebhookReplayDetector.cs` | 49 | YES (AST) | ValueTask async, Propagates CancellationToken | Architectural invariant |
| `dotnet-webhooks` | `EricksonLopez.Webhooks.Redis` | `RedisWebhookServiceCollectionExtensions.cs` | 56 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `IXmlSchemaCache.cs` | 78 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `IXmlSchemaSetProvider.cs` | 27 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `IXmlSchemaValidator.cs` | 82 | YES (AST) | Uses Result<T>, Propagates CancellationToken | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `XmlSchemaCache.cs` | 149 | YES (AST) | Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `XmlSchemaCacheExtensions.cs` | 161 | YES (AST) | Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `XmlSchemaValidator.cs` | 353 | YES (AST) | Uses Result<T>, Propagates CancellationToken, Anti-XXE Prohibit DTD | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `XmlValidationOptions.cs` | 110 | YES (AST) | Production implementation | Architectural invariant |
| `dotnet-xml` | `EricksonLopez.Xml.Validation` | `XmlValidationServiceCollectionExtensions.cs` | 68 | YES (AST) | Production implementation | Architectural invariant |
