# HANDBOOK CONTRADICTIONS & RESOLUTION REPORT

> **Authority:** Forensic Architectural Coherence Audit  
> **Status:** AUDITED & RESOLVED  

---

## 1. Audited Architectural Contradictions

| Conflict ID | Issue Description | Initial State | Resolution / Canonical Standard | Classification |
| :--- | :--- | :--- | :--- | :---: |
| **CON-001** | `MediatR` vs `EricksonLopez.Mediator` in consumer projects | Consumers historically referenced third-party `MediatR` | Completely eliminated MediatR across all consumers in favor of compile-time `EricksonLopez.Mediator` (`HB-ADR-006`). | `RESOLVED` |
| **CON-002** | Cloud Key Vault Real SDK Integration (`ADR-045`) | Earlier `v1.x` prototypes modeled stubs | Real `Azure.Security.KeyVault.Secrets`/`CryptographyClient` (`RsaOaep256`) and HashiCorp Vault HTTPS API + Transit/KV v2 + `ZeroMemory` implemented and verified (`ADR-045`). | `RESOLVED` |
| **CON-003** | Inconsistent Rate Limiting Middlewares | Duplicate `app.UseRateLimiter()` and `app.UseHttpRateLimiting()` | Standardized on canonical `app.UseHttpRateLimiting()` from `EricksonLopez.RateLimiting.AspNetCore`. | `RESOLVED` |
| **CON-004** | Saga Process Manager Relational Projections (`ADR-046`) | Consumers bypassed `dotnet-processes` due to opaque JSONB state | Extended `EricksonLopez.Processes.Storage.PostgreSql` with `IProcessProjectionWriter<TState>`, `pg_try_advisory_xact_lock` sweeper, and GIN index (`ADR-046`). | `RESOLVED` |
