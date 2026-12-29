# AI-ASSISTED DEVELOPMENT RULES & ENGINEERING PROTOCOL

> **Authority:** Non-Negotiable Directives for AI Coding Agents Operating in EricksonLopez  
> **Target Audience:** Antigravity AI, Gemini, Claude, Copilot, and Autonomous Agents  
> **Status:** MANDATORY AGENT CONSTRAINTS  

---

## 1. Prime AI Directive

> **NO INVENTED APIS. NO UNVERIFIED ASSUMPTIONS. CODE FIRST, VERIFY ALWAYS.**  
> An AI agent modifying this codebase must adhere strictly to established architectural invariants. Convenience shortcuts will be rejected.

---

## 2. Operational Rules for AI Agents

1. **Inspect Before Proposing:** The AI must read the active `.csproj`, interfaces, and tests before writing code. Never assume an API signature from third-party frameworks.
2. **Respect Package Boundaries:** Never add an Infrastructure dependency to a Domain project. Never bypass `EricksonLopez.Mediator` with direct handler instantiation.
3. **No Unnecessary Abstractions:** Do not create wrapper interfaces or adapter layers unless polyglot persistence or mock substitution explicitly requires it.
4. **Preserve Build Invariants:** Never enable `<ImplicitUsings>enable</ImplicitUsings>`, `<LangVersion>latest</LangVersion>`, or `<AnalysisLevel>latest*</AnalysisLevel>`. Enforce the pure `.NET 10` LTS floor (`<TargetFramework>net10.0</TargetFramework>`, with `netstandard2.0` exclusively for Roslyn Analyzer/Generator projects; never add `net8.0` or `net9.0`). Pin `<LangVersion>14.0</LangVersion>`, `<AnalysisLevel>10.0-recommended</AnalysisLevel>`, `<ImplicitUsings>disable</ImplicitUsings>`, and `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`. Never add `[Obsolete]` in `src/` or introduce `GlobalUsings.cs` / `<Using Include>`.
5. **Enforce Structural & Naming Invariants:** Every `.cs` file in `src/` must declare **strictly one (`Count == 1`)** top-level type matching the filename (`partial` permitted only for Roslyn `.g.cs` pairing). All `docs/**/*.md` files must use lowercase `kebab-case.md`. Author/Company/Copyright metadata must read `Erickson Lopez` (pure ASCII).
6. **Enforce English in Codebase:** Even when conversational prompt instructions are in Spanish, all code, comments, documentation, and commit messages MUST BE IN ENGLISH.
7. **Produce Verifiable Tests:** Every feature or bug fix written by AI must be accompanied by unit tests adopting the Roy Osherove naming pattern (`Method_Scenario_Result`, `ADR-038`) and satisfy Stryker mutation gates (`ADR-064`).
8. **Verify Native AOT Compliance:** Never introduce reflection (`Type.GetType`, `MethodInfo.Invoke`, `MakeGenericType`, unannotated serialization). Verify build with `<IsAotCompatible>true</IsAotCompatible>` and `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, and never suppress `IL2026`/`IL3050`/`IL2091`/`IL2075` in `src/`.
