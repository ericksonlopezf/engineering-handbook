# TESTING HANDBOOK & ARCHITECTURE TESTING

> **Authority:** Automated Testing Strategy & Mutation Quality Gates  
> **Status:** CANONICAL TESTING SPECIFICATION  

---

## 1. The EricksonLopez Testing Pyramid

```
        ▲
       / \    Architecture Tests (BCL System.Reflection)
      /   \   AOT Smoke Tests (Native AOT Trimming Verification)
     /     \  Integration Tests (Testcontainers + Real PostgreSQL)
    /       \ Concurrency & Race Condition Stress Tests
    /         \ Mutation Tests (Stryker.NET: ADR-064 >= 95% across all Tiers T0-T5, concurrency <= 2)
   /___________\ Unit Tests (NSubstitute, Roy Osherove Pattern ADR-038, Pure Memory)
```

---

## 2. Testing Invariants

## EL-TEST-001 — 1:1 Structural Test Symmetry

### Rule
Every shipping production project in `src/` must have a corresponding test project in `tests/` maintaining 1:1 structural symmetry.

### Classification
MANDATORY

### Evidence
`dotnet-result/src/EricksonLopez.Result` -> `dotnet-result/tests/EricksonLopez.Result.Tests`.

---

## EL-TEST-002 — Mutation Testing Quality Gate (Stryker, ADR-064)

### Rule
Every production package must pass Stryker.NET mutation testing under `ADR-064`: all Tiers (`T0` through `T5`, including Roslyn analyzers and source generators) enforce `thresholds.break >= 95%` (`high: 100`, `low: 98`, `break: 95`) and `concurrency <= 2` in `stryker*-config.json`, with zero `ignore-mutations` and safe `ignore-methods` only. Mutants surviving in invariant validation are classified as test failures.

### Classification
MANDATORY

### Evidence
Per-repo `stryker-*-config.json` configurations and `ADR-064`.
