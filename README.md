# EricksonLopez Engineering Handbook

[![Engineering Handbook v3.1](https://img.shields.io/badge/Handbook-v3.1-blue.svg?style=for-the-badge)](https://github.com/ericksonlopezf/engineering-handbook/blob/main/README.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://github.com/ericksonlopezf/engineering-handbook/blob/main/LICENSE)
[![Target: .NET 10 / C# 14](https://img.shields.io/badge/.NET-10.0-purple.svg?style=for-the-badge)](https://dotnet.microsoft.com)
[![Native AOT](https://img.shields.io/badge/Native%20AOT-Verified-success.svg?style=for-the-badge)](https://github.com/ericksonlopezf/engineering-handbook/blob/main/aot/AOT-GUIDELINES.md)

The definitive, authoritative engineering specification, architectural laws, and operational standards for the **EricksonLopez Technical Ecosystem** (`EricksonLopez.*`).

> **RULE = CODE EVIDENCE + ARCHITECTURAL INTENT + RUNTIME BEHAVIOR + TEST EVIDENCE + RATIONALE**  
> Every rule, constraint, and pattern documented in this handbook is derived directly from forensic inspection of **27 public MIT OSS libraries (`343` Category A packages published on NuGet.org) + `2` unpublished local-only libraries (`345` total packable packages across `29` library repositories)**, verified against **ADR-001 through ADR-064** (`docs/adr/` & `ARCHITECTURAL-DECISIONS.md`) and pedagogical records **HB-ADR-000 through HB-ADR-011** (`adrs/`, namespaced per `ADR-043`).

---

## Handbook Navigation Matrix

```
engineering-handbook/
├── README.md                                   # Master Overview & Reading Guide
├── principles/
│   ├── ERICKSONLOPEZ-ENGINEERING-PRINCIPLES.md # The 15 Supreme Principles & Core Rules
│   ├── ENGINEERING-LEVELS.md                   # Levels 0 to 10 Seniority Progression
│   ├── clean-architecture.md                   # Foundational Clean Architecture Guide
│   └── testing-strategy.md                     # Unit & Integration Test Targets
├── architecture/
│   ├── ARCHITECTURE-RULES.md                   # Verifiable Architectural Constraints
│   ├── CLEAN-ARCHITECTURE-HANDBOOK.md          # Layer Boundaries & Dependency Flow
│   └── ARCHITECTURAL-DIAGRAMS.md               # Mermaid Visual Architecture Reference
├── ddd/
│   └── DDD-HANDBOOK.md                         # Entities, Aggregates, Value Objects, Strong IDs
├── domain/
│   └── DOMAIN-RULEBOOK.md                      # Pure Domain Models & Invariants
├── application/
│   └── APPLICATION-RULEBOOK.md                 # CQRS, Struct Mediator, Validation Pipelines
├── infrastructure/
│   └── INFRASTRUCTURE-RULEBOOK.md              # Dapper, PostgreSQL, UNNEST Bulk Operations
├── presentation/
│   └── PRESENTATION-RULEBOOK.md                # Minimal APIs, Result HTTP Mappings
├── database/
│   └── DATABASE-ENGINEERING-HANDBOOK.md        # Relational PostgreSQL 17 Standards
├── patterns/
│   └── RESULT-RULEBOOK.md                      # Functional Error Handling (Result<T>)
├── concurrency/
│   └── ASYNC-CONCURRENCY-RULEBOOK.md           # Optimistic Concurrency (OCC), Version Tokens
├── transactions/
│   └── TRANSACTION-RULEBOOK.md                 # Transaction Boundaries & Savepoint Scopes
├── outbox/
│   └── OUTBOX-INBOX-RULEBOOK.md                # Dual-Write Elimination & Deduplication
├── idempotency/
│   └── IDEMPOTENCY-RULEBOOK.md                 # SHA-256 Fingerprinting & Lease Acquisition
├── multitenancy/
│   └── MULTI-TENANCY-RULEBOOK.md               # PostgreSQL Native Row-Level Security (RLS)
├── security/
│   └── SECURITY-ENGINEERING-HANDBOOK.md        # AES-256-GCM, ZeroMemory, Anti-XXE, SSRF
├── performance/
│   └── PERFORMANCE-ENGINEERING-HANDBOOK.md     # Zero-Allocation Budgets, ArrayPool, Keyset
├── aot/
│   └── AOT-GUIDELINES.md                       # Native AOT, Trimming & Source Generators
├── testing/
│   └── TESTING-HANDBOOK.md                     # Roy Osherove Pattern, Stryker Mutations
├── api-design/
│   └── API-DESIGN-HANDBOOK.md                  # Public API Design & Semantic Versioning
├── package-guides/
│   ├── PACKAGE-SELECTION-RULEBOOK.md           # Package Governance & Anti-Reinvention
│   └── PACKAGE-INTERACTION-MAP.md              # Composition Topology & Natural Stacks
├── anti-patterns/
│   └── ANTI-PATTERNS.md                        # Empirical Anti-Pattern Catalog
├── code-review/
│   └── CODE-REVIEW-HANDBOOK.md                 # 10-Point Pull Request Review Standard
├── release-engineering/
│   └── RELEASE-ENGINEERING.md                  # Quality Gates & NuGet Publishing
├── open-source/
│   └── OPEN-SOURCE-STANDARD.md                 # Repository Layout & Licensing
├── ai-engineering/
│   └── AI-ENGINEERING-GUIDELINES.md            # Non-Negotiable Directives for AI Agents
├── adrs/
│   └── HB-ADR-000 through HB-ADR-011         # Pedagogical Handbook ADRs (ADR-043 compliant)
├── evidence/
│   ├── ECOSYSTEM-MASTER-INVENTORY.md           # 343 Category A / 345 Total Packable Packages
│   ├── LINE-BY-LINE-COVERAGE.md                # Inspected Production Units across 29 Library Repos + Reference App
│   └── EVIDENCE-CATALOG.md                     # Traceability: Rule -> File -> Test
├── rules/
│   └── engineering-rules.json                  # Machine-Readable Structured Rule Database
├── standards/
│   └── DOCUMENTATION-STANDARD.md               # WHAT, WHY, WHEN, HOW, TRADE-OFFS
└── reports/
    ├── HANDBOOK-CONTRADICTIONS.md              # Audited Contradictions & Resolutions
    ├── MISSING-ENGINEERING-STANDARDS.md        # Identified Gaps
    ├── PROPOSED-STANDARDS.md                   # Forward-Looking Proposals
    └── FINAL-CERTIFICATION.md                  # The 17 Architectural Certification Answers
```

---

## The 15 EricksonLopez Principles at a Glance

1. **Correctness over convenience.**
2. **Explicitness over magic.**
3. **Composition over monoliths.**
4. **Compile-time over runtime when practical.**
5. **Secure defaults over permissive defaults.**
6. **Predictability over cleverness.**
7. **Performance without sacrificing clarity.**
8. **APIs should be easy to discover and hard to misuse.**
9. **Dependencies should be intentional.**
10. **Compatibility is a feature.**
11. **Observability is part of production readiness.**
12. **Tests are executable contracts.**
13. **Documentation is part of the API.**
14. **Every abstraction must justify its existence.**
15. **Complexity must be paid for deliberately.**

---

## How to Read & Use this Handbook

- **For New Developers:** Begin with [Engineering Levels](https://github.com/ericksonlopezf/engineering-handbook/blob/main/principles/ENGINEERING-LEVELS.md), then study [The Result Pattern](https://github.com/ericksonlopezf/engineering-handbook/blob/main/patterns/RESULT-RULEBOOK.md) and [Clean Architecture](https://github.com/ericksonlopezf/engineering-handbook/blob/main/architecture/CLEAN-ARCHITECTURE-HANDBOOK.md).
- **For Pull Request Reviewers:** Follow the checklist in [Code Review Handbook](https://github.com/ericksonlopezf/engineering-handbook/blob/main/code-review/CODE-REVIEW-HANDBOOK.md) and verify against [Anti-Patterns](https://github.com/ericksonlopezf/engineering-handbook/blob/main/anti-patterns/ANTI-PATTERNS.md).
- **For AI Coding Agents:** Strictly adhere to [AI Engineering Guidelines](https://github.com/ericksonlopezf/engineering-handbook/blob/main/ai-engineering/AI-ENGINEERING-GUIDELINES.md) and consume [Machine-Readable Rules](https://github.com/ericksonlopezf/engineering-handbook/blob/main/rules/engineering-rules.json).
- **For Security & Compliance Auditors:** Review [Security Engineering](https://github.com/ericksonlopezf/engineering-handbook/blob/main/security/SECURITY-ENGINEERING-HANDBOOK.md) and [Multi-Tenancy RLS](https://github.com/ericksonlopezf/engineering-handbook/blob/main/multitenancy/MULTI-TENANCY-RULEBOOK.md).
- **For Performance Engineers:** Check [Performance Engineering](https://github.com/ericksonlopezf/engineering-handbook/blob/main/performance/PERFORMANCE-ENGINEERING-HANDBOOK.md) and [Native AOT Guidelines](https://github.com/ericksonlopezf/engineering-handbook/blob/main/aot/AOT-GUIDELINES.md).
- **For Governance & Support:** See [Contributing](https://github.com/ericksonlopezf/engineering-handbook/blob/main/CONTRIBUTING.md), [Code of Conduct](https://github.com/ericksonlopezf/engineering-handbook/blob/main/CODE_OF_CONDUCT.md), [Security Policy](https://github.com/ericksonlopezf/engineering-handbook/blob/main/SECURITY.md), and [Support](https://github.com/ericksonlopezf/engineering-handbook/blob/main/SUPPORT.md).

---

## License

MIT © [Erickson Lopez](https://github.com/ericksonlopezf)
