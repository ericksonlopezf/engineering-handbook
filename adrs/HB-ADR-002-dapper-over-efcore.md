# HB-ADR-002: Dapper over Entity Framework Core

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-002). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-07-15

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson Lopez |
| **Repos** | `dotnet-dapper-extensions`, `dotnet-enterprise-api` |

---

## Context

The `dotnet-enterprise-api` template needs a data access strategy. The two mainstream options in .NET are:

- **Entity Framework Core** — full ORM: change tracking, migrations, LINQ-to-SQL, lazy loading
- **Dapper** — micro-ORM: raw SQL mapping to POCOs, no magic

The architecture is **Clean Architecture with PostgreSQL**. The target workloads are:
- CRUD operations with pagination
- Bulk inserts of 1k–50k rows at a time (via UNNEST)
- Complex reporting queries with window functions, CTEs, and GROUP BY
- Full-text search queries using `tsvector @@ tsquery`

---

## Decision

Use **Dapper** with a thin abstraction layer (`EricksonLopez.DapperExtensions` / `EricksonLopez.DapperExtensions.PostgreSql` in `dotnet-dapper-extensions`) rather than Entity Framework Core for core transactional persistence.

---

## Reasoning

### 1. Query visibility and control

With EF Core, LINQ expressions generate SQL that may be suboptimal or surprising:

```csharp
// EF Core — what SQL does this generate?
var products = await context.Products
    .Where(p => p.Category.ParentId == 5 && p.Price > 100)
    .OrderByDescending(p => p.CreatedAt)
    .Take(20)
    .ToListAsync();
```

With Dapper, the SQL is exactly what you write:

```csharp
// Dapper — no surprises
var sql = """
    SELECT p.id, p.name, p.price
    FROM products p
    JOIN categories c ON c.id = p.category_id
    WHERE c.parent_id = @CategoryId AND p.price > @MinPrice
    ORDER BY p.created_at DESC
    LIMIT 20;
    """;
return await conn.QueryAsync<Product>(sql, new { CategoryId = 5, MinPrice = 100m });
```

### 2. Performance at scale

EF Core's change tracker adds overhead per tracked entity. For bulk operations, EF Core has no native equivalent to PostgreSQL's `UNNEST`:

```sql
-- EricksonLopez.DapperExtensions.PostgreSql implements this directly
INSERT INTO products (name, price, category_id)
SELECT * FROM UNNEST(@names::text[], @prices::numeric[], @category_ids::int[]);
```

**Measured throughput** (from `postgresql-lab/03-bulk-operations`):
- EF Core `AddRange` + `SaveChanges`: ~8,000 rows/sec
- Dapper + UNNEST: ~125,000 rows/sec (15x)

### 3. PostgreSQL-specific features

EF Core's LINQ abstraction cannot express many PostgreSQL features without raw SQL:

| Feature | EF Core | Dapper |
|---|---|---|
| `UNNEST` bulk insert | Not supported natively | Native |
| `ON CONFLICT DO UPDATE` | Raw SQL only | Native |
| `tsvector @@ tsquery` | Raw SQL only | Native |
| `JSONB @>` containment | Raw SQL only | Native |
| Window functions | Raw SQL only | Native |
| `DISTINCT ON` | Raw SQL only | Native |

### 4. Architecture alignment

Clean Architecture requires explicit dependency inversion. Repositories in the Infrastructure layer implement interfaces defined in the Application layer. EF Core's `DbContext` would create a stronger coupling (change tracking, navigation properties) that leaks ORM concepts into the domain. Dapper's explicit SQL keeps the Infrastructure layer thin.

---

## Consequences

### Positive
- SQL is explicit, visible, and optimizable
- No N+1 query problem (developer writes the JOIN)
- PostgreSQL-specific features are first-class
- Unit testing repositories: inject `IDbConnection` mock (or use Testcontainers for integration)
- `EricksonLopez.DapperExtensions.PostgreSql` (`dotnet-dapper-extensions`) provides `BulkInsertAsync<T>` / `UNNEST` batching and `EricksonLopez.Pagination.Dapper` provides `Keyset` pagination to avoid repetitive boilerplate

### Negative
- **No migrations:** database schema must be managed with a migration tool (Flyway, DbUp, or SQL scripts)
- **No change tracking:** developers must explicitly call `UPDATE` — accidental omissions won't be caught automatically
- **More boilerplate for CRUD:** EF Core's `Add`, `Update`, `Remove` pattern is more concise for simple operations
- **No lazy loading:** all data must be explicitly fetched (which is actually a positive for predictability)

### Mitigation

Schema migrations are handled with **version-controlled SQL migration scripts** applied deterministically before deployment. Each migration is a numbered `.sql` file applied exactly once.

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| EF Core with raw SQL escape hatches | Mixed model — raw SQL `FromSqlRaw` alongside LINQ creates inconsistency |
| NHibernate | Older, less .NET-idiomatic, same change-tracker coupling issues |
| Massive / PetaPoco | Less maintained, smaller ecosystem |
| Raw ADO.NET | Too verbose; Dapper adds value without the ORM downsides |

---

## References

- Implementation: [`dotnet-dapper-extensions`](https://github.com/ericksonlopezf/dotnet-dapper-extensions)
- Usage: [`dotnet-enterprise-api/src/EnterpriseApi.Infrastructure/Persistence/Repositories/ProductRepository.cs`](https://github.com/ericksonlopezf/dotnet-enterprise-api)
- Benchmark data: [`postgresql-lab/03-bulk-operations/experiments.sql`](https://github.com/ericksonlopezf/postgresql-lab)
