# RELEASE ENGINEERING & QUALITY GATES

> **Authority:** Release Train & Publication Standard  
> **Status:** CANONICAL PIPELINE SPECIFICATION  

---

## 1. Release Quality Gate Pipeline

```
Code Commit ──► Compliance Gate (verify-compliance.ps1: Count==1, ImplicitUsings=disable, kebab-case)
              ├── Compile (LangVersion=14.0, AnalysisLevel=10.0-recommended, TreatWarningsAsErrors=true)
              ├── Unit, Architecture & Integration Tests (100% Green)
              ├── Stryker Mutation Quality Gate (ADR-064: break >= 95% across all Tiers T0-T5, concurrency <= 2)
              ├── Native AOT Trimming Smoke Test (Zero Warnings, IsAotCompatible=true)
              ├── ApiCompat & Package Validation (EnablePackageValidation=true, zero [Obsolete])
              ├── Benchmark Allocation Regression Check (0 B budget)
              ├── GitHub Actions 40-char SHA Pinning & Least-Privilege Permissions
              └── Cryptographic Assembly Signing (EricksonLopez.snk / family .snk)
                    └── NuGet Package Publication (with Build Provenance Attestation)
```
