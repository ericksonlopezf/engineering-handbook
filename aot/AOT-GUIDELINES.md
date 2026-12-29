# NATIVE AOT & SOURCE GENERATION GUIDELINES

> **Authority:** Native AOT Compilation & Trimming Invariants  
> **Status:** CANONICAL AOT SPECIFICATION (`HB-ADR-009`, `HB-ADR-010`; canonical `ADR-039`, `ADR-062`)  
> **Target:** `<IsAotCompatible>true</IsAotCompatible>`, `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, `<LangVersion>14.0</LangVersion>`, `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, `<ImplicitUsings>disable</ImplicitUsings>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`  

---

## 1. Native AOT Architecture

Every library in the EricksonLopez ecosystem is designed Native AOT-first.

### Invariants in `Directory.Build.props`:
```xml
<LangVersion>14.0</LangVersion>
<AnalysisLevel>10.0-recommended</AnalysisLevel>
<ImplicitUsings>disable</ImplicitUsings>
<IsAotCompatible>true</IsAotCompatible>
<EnableTrimAnalyzer>true</EnableTrimAnalyzer>
<TreatWarningsAsErrors>true</TreatWarningsAsErrors>
```

---

## 2. Forbidden Patterns in Native AOT

| Forbidden Pattern | Why Forbidden | AOT-Safe Replacement |
| :--- | :--- | :--- |
| `Type.GetType(string)` | Dynamic type resolution is trimmed | Strongly-typed compile-time generics |
| `MethodInfo.Invoke()` | Reflection method invocation stripped | Direct delegate / lambda / source generator |
| `Assembly.GetTypes()` | Unbounded assembly scanning stripped | Roslyn incremental source generator registration |
| `Newtonsoft.Json` | Relies on deep runtime reflection | `System.Text.Json` with `[JsonSerializable]` |
| `AutoMapper` / Reflection Mappers | Dynamic IL generation trimmed | `EricksonLopez.Mapper.Generator` |
| `BinaryFormatter` / `XmlSerializer` (dynamic) | Code generation at runtime | Source-generated typed serializers |

---

## 3. Roslyn Incremental Generator Rules

## EL-AOT-001 — Formatted Emitted Code Mandatory (Rule 9)

### Rule
Emitted code from Roslyn Incremental Source Generators must never be unformatted or minified. Emitted code must feature strict indentation, clean whitespace, deterministic formatting, explicit `#nullable enable`, and pristine readability (`Generated Code = Compile Correctly + Behave Correctly + Look Correctly + Respect Conventions`).

### Classification
MANDATORY

### Scope
All `*.Generators` projects.

### Evidence
`dotnet-domain-primitives/src/EricksonLopez.DomainPrimitives.Generators/StrongIdGenerator.cs`.
