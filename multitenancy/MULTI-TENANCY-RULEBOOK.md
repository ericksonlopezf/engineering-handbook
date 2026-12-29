# MULTI-TENANCY RULEBOOK & POSTGRESQL RLS

> **Authority:** Multi-Tenancy Isolation from `dotnet-multitenancy`  
> **Status:** CANONICAL DATA ISOLATION STANDARD  

---

## 1. Row-Level Security (RLS) Architecture

The EricksonLopez ecosystem enforces **PostgreSQL Native Row-Level Security (RLS)** as the primary defense against cross-tenant data leaks.

```
                    TENANT CONTEXT INJECTION
                               │
                               ▼
        EXECUTE 'SET LOCAL app.current_tenant_id = @TenantId'
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 POSTGRESQL RLS KERNEL FILTER                │
│                                                             │
│  CREATE POLICY tenant_isolation ON orders                   │
│  FOR ALL                                                    │
│  USING (tenant_id = current_setting('app.current_tenant_id')::uuid); │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Multi-Tenancy Rules

## EL-TENANT-001 — SET LOCAL app.current_tenant_id Mandatory

### Rule
Every rented database connection in a multi-tenant environment must execute `SET LOCAL app.current_tenant_id = @TenantId` within an active transaction. The flag `is_local=true` is mandatory to ensure connection reset upon return to the pool.

### Classification
MANDATORY

### Evidence
`dotnet-multitenancy/src/EricksonLopez.MultiTenancy.PostgreSql/PostgreSqlRlsExtensions.cs` and `dotnet-multitenancy/src/EricksonLopez.MultiTenancy.Dapper/TenantDapperExtensions.cs`:
```csharp
const string sql = "SELECT set_config('app.current_tenant_id', @TenantId, true);"; // true = local to tx
await connection.ExecuteAsync(sql, new { TenantId = tenantId.ToString() }, transaction);
```

### Why
Using session-level settings without `is_local=true` leaks tenant IDs to other HTTP requests when connections are returned to the ADO.NET connection pool.

---

## EL-TENANT-002 — Tenant Escape Prevention

### Rule
All tenant-isolated tables must define `tenant_id UUID NOT NULL` and include `tenant_id` in compound primary keys and foreign keys. Cross-tenant queries are classified as a critical security vulnerability.

### Classification
MANDATORY

### Violation
Omitting `tenant_id` on child tables and relying on application-level filtering instead of database RLS.
