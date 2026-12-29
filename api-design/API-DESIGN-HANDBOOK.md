# API DESIGN & EVOLUTION HANDBOOK

> **Authority:** Public API Design, Extension Methods & Semantic Versioning  
> **Status:** CANONICAL API SPECIFICATION  

---

## 1. Public API Design Philosophy

1. **Pit of Success:** APIs must be intuitive to discover and impossible to misuse.
2. **Explicit Dependency Injection:** Services register via `AddEricksonLopez{Feature}()` extension methods on `IServiceCollection`.
3. **No Hidden Overloads:** Overloads must delegate to a canonical master method.
4. **CancellationToken as Last Parameter:** All async APIs accept `CancellationToken cancellationToken = default` as their final parameter.

---

## 2. Semantic Versioning & Breaking Change Policy

- **Major Version (`X.0.0`):** Breaking binary or source changes verified with `Microsoft.DotNet.ApiCompat.Tool` (`EnablePackageValidation=true`).
- **Minor Version (`x.Y.0`):** Additive features, new packages, non-breaking overloads.
- **Patch Version (`x.y.Z`):** Bug fixes, performance improvements, internal optimizations.

### Zero-`[Obsolete]` Policy:
1. **`[Obsolete]` is strictly prohibited in `src/`**: Never introduce or retain `[Obsolete]` shims, `CS0618` suppressions, or duplicate `V2`/`Legacy` types.
2. **Clean Major Evolution:** Superseded APIs are removed cleanly on a `MAJOR` SemVer increment (`M+1.0.0`) without skipping major versions, while prior major versions remain immutable on NuGet.org.
3. **Migration Documentation:** Document verified breaking changes in `docs/migration-guide.md` (lowercase `kebab-case.md`).
