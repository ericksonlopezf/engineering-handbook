# HB-ADR-004: Keyset Pagination over OFFSET

> **Namespace Note (ADR-043)**: This is an Engineering Handbook pedagogical record (HB-ADR-004). For canonical binding ecosystem Architecture Decision Records (ADR-001–ADR-044 in `docs/adr/` and ADR-045–ADR-064 in `ARCHITECTURAL-DECISIONS.md`), see the umbrella workspace `docs/adr/` catalog and [EVIDENCE-CATALOG.md](../evidence/EVIDENCE-CATALOG.md).

## Status
Accepted

## Date
2026-07-15

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-07-15 |
| **Deciders** | Erickson Lopez |
| **Repos** | `dotnet-pagination`, `dotnet-dapper-extensions`, `dotnet-enterprise-api`, `postgresql-lab` |

---

## Context

Both `dotnet-enterprise-api` and `angular-enterprise-app` expose paginated list endpoints. The classic approach (`LIMIT n OFFSET m`) is simple but degrades non-linearly as the offset grows.

The `dotnet-pagination` (`EricksonLopez.Pagination.Dapper`, canonical `ADR-056`) library needs to provide a keyset seek query abstraction that works at scale across Dapper and PostgreSQL.

---

## Decision

`EricksonLopez.Pagination` and `EricksonLopez.Pagination.Dapper` implement **keyset pagination** (also called the "seek method" or "cursor-based pagination") as the primary strategy for paginated queries over large datasets.

OFFSET pagination remains available for use cases where it's appropriate (small datasets, admin views requiring "jump to page N").

---

## Performance Evidence

Measured on PostgreSQL 17, `orders` table with 500,000 rows, index on `(created_at DESC, id DESC)`:

| Method | Page 1 | Page 100 | Page 1k | Page 10k | Page 25k |
|---|---|---|---|---|---|
| `OFFSET` | 0.38ms | 0.72ms | 4.1ms | 41ms | **102ms** |
| Keyset | 0.35ms | 0.35ms | 0.33ms | 0.31ms | **0.31ms** |

OFFSET grows O(n) with page depth. Keyset is O(log n) regardless of depth.

Source: [`postgresql-lab/05-pagination/experiments.sql`](https://github.com/ericksonlopezf/postgresql-lab)

---

## Implementation

### SQL pattern

```sql
-- First page (no cursor)
SELECT id, name, price, created_at
FROM products
WHERE is_active = TRUE
ORDER BY created_at DESC, id DESC
LIMIT @PageSize;

-- Subsequent pages (cursor from last row)
SELECT id, name, price, created_at
FROM products
WHERE is_active = TRUE
  AND (created_at, id) < (@CursorCreatedAt, @CursorId)   -- seek condition
ORDER BY created_at DESC, id DESC
LIMIT @PageSize;
```

### .NET abstraction (`EricksonLopez.Pagination.Dapper`)

```csharp
var page = await new DapperKeysetBuilder<Product>(conn, parameters)
    .Select("id, name, price, created_at")
    .From("products")
    .Where("is_active = TRUE")
    .OrderBy("created_at", SortDirection.Descending)
    .ThenBy("id", SortDirection.Descending)
    .UseDialect(DatabaseDialect.PostgreSql)
    .WithCursorColumns(
        p => p.CreatedAt.ToString("O", CultureInfo.InvariantCulture),
        p => p.Id.ToString(CultureInfo.InvariantCulture))
    .ExecuteAsync(ct);
```

And the returned `ICursorPagedList<Product>` exposes `Items`, `NextCursor`, `PreviousCursor`, `HasNextPage`, and `HasPreviousPage`.

### API contract

```http
GET /api/products?pageSize=20&cursor=eyJjcmVhdGVkQXQiOiIyMDI1LTAxLTE1VDEzOjQ1OjIyWiIsImlkIjo0MjM5MTh9

Response:
{
  "items": [...],
  "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI1LTAxLTE1VDEyOjMwOjAxWiIsImlkIjozNDU2Nzh9",
  "hasMore": true
}
```

The cursor is a base64-encoded JSON object containing the sort key values of the last row.

---

## Cursor Encoding

```csharp
public record PageCursor(DateTimeOffset CreatedAt, long Id)
{
    public string Encode() =>
        Convert.ToBase64String(JsonSerializer.SerializeToUtf8Bytes(this));

    public static PageCursor? Decode(string? encoded) =>
        encoded is null ? null
        : JsonSerializer.Deserialize<PageCursor>(Convert.FromBase64String(encoded));
}
```

Base64 encoding is opaque to clients — they cannot construct arbitrary cursors.

---

## Consequences

### Positive
- O(log n) performance regardless of how deep the user pages
- Works correctly with concurrent inserts (OFFSET skips/duplicates rows on concurrent writes; keyset doesn't)
- Index-friendly: `(created_at DESC, id DESC)` serves both ordering and seeking
- Natural fit for infinite scroll / "load more" UX

### Negative
- **No "jump to page N":** clients can only go forward sequentially
- **Cursor is opaque:** cannot be used to construct a deep link to a specific page
- **Multi-column cursor required:** if the sort column is not unique, a tiebreaker column (e.g., `id`) must be added to the cursor to ensure determinism
- **Index requirement:** the sort + filter columns must be indexed for the seek condition to be efficient

### When OFFSET is still appropriate

| Scenario | Reason |
|---|---|
| Admin tables < 10,000 rows | OFFSET performs fine; no need for cursor complexity |
| "Page X of Y" navigation | User expects to jump to arbitrary pages |
| Report exports with fixed snapshots | OFFSET on a frozen result set doesn't drift |

---

## Alternatives Considered

| Alternative | Rejected because |
|---|---|
| OFFSET only | O(n) degradation; results drift on concurrent inserts |
| Row number subquery | Same O(n) scan underneath; more complex SQL |
| LIMIT OFFSET with WHERE id > last_id | Only works for monotonic integer IDs; breaks with UUIDs or time-based sort |
| GraphQL Relay cursor spec | Overkill for REST API; same conceptual approach |

---

## References

- Benchmark: [`postgresql-lab/05-pagination/experiments.sql`](https://github.com/ericksonlopezf/postgresql-lab)
- Implementation: [`dotnet-pagination`](https://github.com/ericksonlopezf/dotnet-pagination) (`EricksonLopez.Pagination.Dapper`, canonical `ADR-056`) and [`dotnet-dapper-extensions`](https://github.com/ericksonlopezf/dotnet-dapper-extensions)
- "We need tool support for keyset pagination" — Markus Winand (use-the-index-luke.com)
