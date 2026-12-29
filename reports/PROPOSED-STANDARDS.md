# HISTORICAL & OPTIONAL ARCHITECTURE PROPOSALS

> **Authority:** Archived Design Proposals (Evaluated; not active pending roadmap commitments)  
> **Classification:** INFORMATIONAL ARCHIVE  

---

## 1. Multi-Instance L1 Cache Tag Invalidation via Redis Pub/Sub
- **Context:** Multi-instance deployments using `EricksonLopez.Caching` + `EricksonLopez.Caching.Redis` (`ADR-050`, built on `Microsoft.Extensions.Caching.Hybrid`) isolate tenant entries with `tenant:{tenant_id}:{key}`.
- **Trade-off:** Distributed Redis L2 provides shared backing across nodes; cross-pod L1 eviction via Redis Pub/Sub remains an optional deployment-specific extension rather than a mandatory core dependency.

## 2. Compile-Time Result Usage & Return Enforcement (`RESULT001`–`RESULT014`, `RESULT_OTEL_001`)
- **Status:** Implemented via `EricksonLopez.Result.Analyzers` (`dotnet-result`), providing compile-time diagnostics for discarded `ErrorBuilder` instances (`RESULT003`), default uninitialized `Result` returns/conditions (`RESULT012`, `RESULT014`), and related Result safety invariants.
