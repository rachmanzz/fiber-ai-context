# Database Management Standards

This document defines the standards for database integration, schema management, and code generation within the Fiber Project.

## Library & Tooling

| Component | Library |
|-----------|---------|
| Driver | `github.com/jackc/pgx/v5` |
| Pool | `github.com/jackc/pgx/v5/pgxpool` |
| Migration | `github.com/jackc/tern/v2` (or tern CLI) |
| Codegen | `github.com/sqlc-dev/sqlc` |

PostgreSQL is the required database. We write SQL — code is generated with sqlc.

---

## sqlc Setup

### Installation

```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

### Configuration (`sqlc.yaml` at project root)

```yaml
version: "2"
sql:
  - engine: "postgresql"
    schema: "migrations/"
    queries: "queries/"
    gen:
      go:
        package: "db"
        out: "db"
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_interface: true
        emit_empty_slices: true
        emit_prepared_queries: true
```


### Generate Code

```bash
sqlc generate
```

Generates `db/` with:
- `models.go` — Go structs from your schema
- `db.go` — `DBTX` interface + `Queries` struct + `New()`
- `querier.go` — `Querier` interface
- `*.sql.go` — type-safe query methods

---

## Project Structure

```text
queries/                 # SQL query files (annotated for sqlc)
├── users.sql
└── orders.sql
db/                      # Generated Go code (auto-generated, do not edit)
├── models.go
├── db.go
├── querier.go
├── users.sql.go
└── orders.sql.go
migrations/              # tern SQL migrations
sqlc.yaml
tern.conf
```

---

## Writing Queries for sqlc

### `queries/users.sql`

```sql
-- name: GetUser :one
SELECT id, name, email, created_at, updated_at
FROM users
WHERE id = $1;

-- name: ListUsers :many
SELECT id, name, email, created_at, updated_at
FROM users
ORDER BY name;

-- name: CreateUser :one
INSERT INTO users (name, email)
VALUES ($1, $2)
RETURNING *;

-- name: UpdateUser :exec
UPDATE users SET name = $2, updated_at = now()
WHERE id = $1;

-- name: DeleteUser :exec
DELETE FROM users WHERE id = $1;
```

### Query Annotations

| Annotation | Return Type | Behavior |
|------------|-------------|----------|
| `:one` | `(T, error)` | Exactly one row |
| `:many` | `([]T, error)` | Zero or more rows |
| `:exec` | `(error)` | No rows returned |
| `:execrows` | `(int64, error)` | Affected rows count |
| `:copyfrom` | `(int64, error)` | COPY FROM |

### Security: Sensitive Fields

For queries involving passwords, tokens, or secrets:
- **General Get/List**: Explicitly omit sensitive columns from SELECT
- **Auth queries**: Name with `ForAuth` suffix, include sensitive columns
- **Create/Update**: Use RETURNING with only non-sensitive columns

See [sqlc.md](./skills/sqlc.md) for full security rules.

---

## Usage in Application

```go
import "project/db"

pool, err := pgxpool.New(ctx, dsn)
q := db.New(pool)

// Queries are type-safe
user, err := q.GetUser(ctx, userID)
users, err := q.ListUsers(ctx)
```

## Connection Pool

```go
import (
    "github.com/jackc/pgx/v5/pgxpool"
    "project/db"
)

pool, err := pgxpool.New(ctx, "postgres://user:pass@localhost:5432/dbname")
if err != nil {
    log.Fatal(err)
}
defer pool.Close()

q := db.New(pool)
```

See [pg-pool.md](./skills/pg-pool.md) for pool configuration and graceful shutdown.

---

## Migration Management with tern

### Installation

```bash
go install github.com/jackc/tern/v2@latest
```

### Configuration (`tern.conf`)

```ini
[tern]
host       = "localhost"
port       = 5432
database   = "myapp"
user       = "user"
password   = "pass"
migrations = "./migrations"
```

### Create & Run

```bash
tern new create_users      # creates migrations/001_create_users.sql
tern migrate               # applies pending migrations
tern migrate --destination 0   # rollback all
```

### Migration File Format

```sql
-- migrate:up
CREATE TABLE users (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name       TEXT NOT NULL,
    email      TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- migrate:down
DROP TABLE IF EXISTS users;
```

**Workflow**: Write DDL in `migrations/` via tern → run `tern migrate` → write queries in `queries/` → run `sqlc generate`.

---

## General Principles

- **Raw SQL**: Write explicit SQL queries in `queries/`. No ORM.
- **Type-safe**: sqlc generates Go functions with proper types — no manual scanning.
- **DBTX interface**: Generated `DBTX` is satisfied by `*pgxpool.Pool`, `*pgx.Conn`, and `pgx.Tx`.
- **Context**: Always pass `context.Context` as the first argument.
- **Soft Deletes**: Add `deleted_at TIMESTAMPTZ` column and filter in queries with `WHERE deleted_at IS NULL`.
