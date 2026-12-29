# Changelog

All notable changes to the EricksonLopez Engineering Handbook are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.1.0] - 2026-12-29

### Added
- Added `SUPPORT.md` and `.github/CODEOWNERS` (`@ericksonlopezf`) for OSS governance alignment.
- Added `## Alternatives Considered` sections to `adrs/HB-ADR-007` through `adrs/HB-ADR-011`.

### Changed
- Removed remaining `CAT-C` commercial reference from `adrs/HB-ADR-011-domain-primitives-source-generation.md`.
- Reconciled `reports/FINAL-CERTIFICATION.md` (`dotnet-messaging` broker transport list), `ddd/DDD-HANDBOOK.md` and `glossary/README.md` (`ValueObject` in `dotnet-value-objects`, `IDomainEvent` in `dotnet-events`, `AggregateRoot<TId>.RaiseDomainEvent()` in `dotnet-shared-kernel`), `evidence/ECOSYSTEM-MASTER-INVENTORY.md` (`EricksonLopez.SharedKernel.Persistence`), `principles/clean-architecture.md` and `adrs/HB-ADR-001` / `HB-ADR-005` (`dotnet-enterprise-api` vertical-slice file paths and AOT-safe validator registration), `application/APPLICATION-RULEBOOK.md` (`ICommandHandler<CancelOrderCommand, Result<Unit>>`), `outbox/OUTBOX-INBOX-RULEBOOK.md` (transactional Inbox effectively-once semantics), `principles/ERICKSONLOPEZ-ENGINEERING-PRINCIPLES.md` and `testing/TESTING-HANDBOOK.md` (`EricksonLopez.Result.Tests` paths), `principles/testing-strategy.md` (line coverage vs `ADR-064` Stryker >= 95% gate), `CONTRIBUTING.md`, `SECURITY.md`, and `.github/PULL_REQUEST_TEMPLATE.md`.
- Reconciled `adrs/` filenames and internal citations to `HB-ADR-000`..`HB-ADR-011` (`ADR-043` namespace alignment, zero collision with global `ADR-001`..`ADR-064`).
- Updated compiler, analyzer, and quality-gate conventions: `global.json` pinned to `10.0.100`, `<LangVersion>14.0</LangVersion>`, `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, `<ImplicitUsings>disable</ImplicitUsings>`, `<IsAotCompatible>true</IsAotCompatible>`, `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, exact `Count == 1` top-level type per `.cs` file in `src/`, zero `[Obsolete]` in `src/`, Roy Osherove test naming (`ADR-038`), `kebab-case.md` under `docs/` (`ADR-044`), and Stryker mutation gates (`ADR-064`: `break >= 95%` across all Tiers `T0`–`T5`, `concurrency <= 2`).
- Reconciled package inventory and capability ownership: added `EricksonLopez.Validation` (`ADR-048`), `EricksonLopez.Security.ZeroTrust.PostgreSql` (`ADR-052`), and separated `EricksonLopez.Inbox.*`; removed decommissioned `EricksonLopez.Mediator.Polly` (`dotnet-mediator/ADR-036`) and `EricksonLopez.Outbox.Inbox*`; aligned counts to `27` public MIT OSS libraries (`343` published NuGet packages across `343` Category A packable projects / `345` total packable including `2` local-only Category B `1.0.0` candidate packages).
- Updated `ADR-045`..`ADR-064` status across reports and rulebooks (real Azure/HashiCorp Vault SDKs implemented, `EricksonLopez.Caching` `HybridCache` `ADR-050`, `Processes` `IProcessProjectionWriter<TState>` `ADR-046`, Native AOT XmlDSig `ADR-054`).
- Hardened `.github/workflows/ci.yml` with explicit least-privilege `permissions: contents: read`.
- Reconciled stale `EricksonLopez.*` API signatures, file anchors, and diagnostic IDs across rulebooks, ADRs, and `evidence/EVIDENCE-CATALOG.md` (`StrongIdGenerator`, `[StrongId<TValue>]`, `IStrongId<TSelf, TValue>`, `RaiseDomainEvent`, `ICommandHandler<TCommand, TResponse>`, `ISender.Send`, `ResultHttpExtensions.ToHttpResult`, `BulkExtensions.BulkInsertAsync`, `DapperStrongIdRegistry`/`DapperBclTypeHandlerRegistry`, `ConcurrencyDapperExtensions.ExecuteOptimisticAsync`, `DapperKeysetBuilder<T>`, `AesGcmAuthenticatedEncryptionEngine`, `XmlSchemaValidator`, `RESULT001`–`RESULT014`, `ELVO001`/`ELVO002`).
- Fixed malformed JSON in `rules/engineering-rules.json`, replaced `ArchUnitNET` references with BCL `System.Reflection`, enforced Mermaid 12 quoting in `architecture/ARCHITECTURAL-DIAGRAMS.md`, aligned `open-source/OPEN-SOURCE-STANDARD.md` with the `.NET 10` pure LTS floor and `Level 00`–`11` `--all` Showcase layout, and removed Category C stub/domain references from `SECURITY.md`, `adrs/HB-ADR-002`, and `ddd/DDD-HANDBOOK.md`.

## [3.0.0] - 2026-09-26

### Added
- Comprehensive forensic audit of the `EricksonLopez.*` ecosystem (`evidence/LINE-BY-LINE-COVERAGE.md`, `evidence/ECOSYSTEM-MASTER-INVENTORY.md`).
- Codified all 15 canonical engineering principles (`principles/ERICKSONLOPEZ-ENGINEERING-PRINCIPLES.md`).
- Established 11 engineering competency levels from Level 0 to Level 10 (`principles/ENGINEERING-LEVELS.md`).
- Dedicated tactical rulebooks for:
  - Domain-Driven Design (`ddd/DDD-HANDBOOK.md`, `domain/DOMAIN-RULEBOOK.md`).
  - Application Pipelines & CQRS (`application/APPLICATION-RULEBOOK.md`).
  - Infrastructure & Dapper PostgreSQL persistence (`infrastructure/INFRASTRUCTURE-RULEBOOK.md`, `database/DATABASE-ENGINEERING-HANDBOOK.md`).
  - Presentation & Minimal APIs (`presentation/PRESENTATION-RULEBOOK.md`).
  - Functional Result pattern (`patterns/RESULT-RULEBOOK.md`).
  - Concurrency & Optimistic Concurrency Control (`concurrency/ASYNC-CONCURRENCY-RULEBOOK.md`).
  - Transaction lifecycle & savepoint scopes (`transactions/TRANSACTION-RULEBOOK.md`).
  - Transactional Outbox & Inbox event deduplication (`outbox/OUTBOX-INBOX-RULEBOOK.md`).
  - Idempotency & SHA-256 fingerprinting (`idempotency/IDEMPOTENCY-RULEBOOK.md`).
  - Multi-Tenancy PostgreSQL Row-Level Security (`multitenancy/MULTI-TENANCY-RULEBOOK.md`).
  - Security Engineering (AES-256-GCM, ZeroMemory, Anti-XXE, SSRF) (`security/SECURITY-ENGINEERING-HANDBOOK.md`).
  - Performance Engineering & Zero-Allocation Budgets (`performance/PERFORMANCE-ENGINEERING-HANDBOOK.md`).
  - Native AOT & Incremental Source Generators (`aot/AOT-GUIDELINES.md`).
  - Testing & Mutation Quality Gates (`testing/TESTING-HANDBOOK.md`).
  - API Design & Semantic Versioning (`api-design/API-DESIGN-HANDBOOK.md`).
  - Package Governance & Selection Matrix (`package-guides/PACKAGE-SELECTION-RULEBOOK.md`).
  - Visual Mermaid topology diagrams (`architecture/ARCHITECTURAL-DIAGRAMS.md`).
  - Machine-readable structured rule database (`rules/engineering-rules.json`).
  - AI-assisted development directives (`ai-engineering/AI-ENGINEERING-GUIDELINES.md`).
  - Code review standards, open-source guidelines, and release engineering.
  - Final certification report answering all 17 governance questions (`reports/FINAL-CERTIFICATION.md`).

### Changed
- Complete overhaul of the legacy handbook skeleton (which covered only 6 repos and 6 ADRs) into an enterprise-scale engineering reference.

[Unreleased]: https://github.com/ericksonlopezf/engineering-handbook/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/ericksonlopezf/engineering-handbook/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/ericksonlopezf/engineering-handbook/releases/tag/v3.0.0
