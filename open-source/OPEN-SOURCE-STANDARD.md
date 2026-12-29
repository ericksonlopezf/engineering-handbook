# OPEN SOURCE ENGINEERING STANDARD

> **Authority:** Open Source Repository & Contribution Standard  
> **Status:** CANONICAL REPOSITORY SPECIFICATION  

---

## 1. Repository Layout Standard

Every repository in `EricksonLopez.*` follows a strict layout:
```
repository-root/
├── .github/
│   └── workflows/ci.yml (40-char SHA pinned, minimal permissions)
├── docs/
│   ├── adr/ (readme.md + adr-NNN-kebab-title.md)
│   ├── showcase/ (api-inventory.md + functional-map.md)
│   ├── architecture.md, cookbook.md, api-reference.md
│   └── *.md (strictly lowercase kebab-case.md)
├── samples/
│   └── EricksonLopez.{Family}.Showcase/ (Levels/Level00_*.cs..Level11_*.cs, dual-mode --all CLI)
├── scripts/
│   └── verify-compliance.ps1
├── src/
│   └── EricksonLopez.{Package}/ (Count == 1 top-level type per .cs file)
├── tests/
│   ├── EricksonLopez.{Package}.UnitTests/
│   ├── EricksonLopez.{Package}.IntegrationTests/
│   └── EricksonLopez.{Package}.AotSmokeTest/
├── benchmarks/
│   └── EricksonLopez.{Package}.Benchmarks/
├── Directory.Build.props
├── EricksonLopez.{Family}.slnx
├── README.md
├── LICENSE (MIT)
└── CHANGELOG.md
```

## 2. Release & Packaging Standard
- Author & Company: `Erickson Lopez` (pure ASCII).
- License: `MIT`.
- Compiler, TFM & SDK: `global.json` (`10.0.100`, `latestFeature`, `allowPrerelease: false`), `<TargetFramework>net10.0</TargetFramework>` (`netstandard2.0` exclusively for Roslyn Analyzer/Generator projects; `net8.0`/`net9.0` prohibited), `<LangVersion>14.0</LangVersion>`, `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, `<ImplicitUsings>disable</ImplicitUsings>`.
- Executable Showcases: `samples/EricksonLopez.{Family}.Showcase` targets `net10.0`, sets `<ImplicitUsings>disable</ImplicitUsings>`, supports non-interactive `--all` / `-a` execution, and achieves `100.00%` AST public API coverage against `docs/showcase/api-inventory.md`.
- Structural & API Invariants: Exact `Count == 1` top-level type per `.cs` file in `src/`, zero `[Obsolete]` in `src/`, `<IsAotCompatible>true</IsAotCompatible>`, `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`.
- Strong-Name Key: Signed with `EricksonLopez.snk` (preserving historical family `.snk` keys where published).
- Continuous Integration: GitHub Actions workflows pinned to 40-char commit SHAs with minimal permissions (`permissions: contents: read`), running tests, `scripts/verify-compliance.ps1`, Stryker gates (`ADR-064`: `break >= 95%` across all Tiers `T0`–`T5`, `concurrency <= 2`), and `linux-x64`/`win-x64` AOT smoke tests.
