# DATABASE ENGINEERING HANDBOOK

> **Authority:** Relational Schema & SQL Engineering Standards  
> **Database Engine:** PostgreSQL 17  
> **Status:** CANONICAL DATABASE SPECIFICATION  

---

## 1. Database Schema Invariants

1. **Naming Conventions:** All schemas, tables, and columns must use `snake_case`.
2. **Primary Keys:** UUID v7 or identity bigint. Never composite natural keys for primary identity.
3. **Multi-Tenancy Foreign Keys:** Tenant-isolated tables must define `tenant_id UUID NOT NULL REFERENCES tenancy.tenants(id) ON DELETE RESTRICT`.
4. **Audit Columns:** Tables must contain `created_at_utc TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()` and `updated_at_utc TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()`.
5. **Optimistic Concurrency:** Tables with concurrent mutation risk must contain `version BIGINT NOT NULL DEFAULT 1`.

---

## 2. SQL DO & SQL DON'T

### SQL DO
- Use `SELECT * FROM UNNEST(@Col1, @Col2)` for bulk operations.
- Use `UPDATE ... RETURNING *` to fetch modified rows atomically.
- Use `pg_try_advisory_xact_lock(hashtext(@Key))` for distributed locks.
- Use parameterized queries exclusively (`@Param`).
- Add index on foreign keys and tenant discriminators.

### SQL DON'T
- Never use `SELECT *` in production repository queries; declare explicit column lists.
- Never concatenate strings to build SQL queries.
- Never execute DDL migrations inside transaction blocks that hold metadata table locks.
- Never use `OFFSET` for large-scale pagination.
