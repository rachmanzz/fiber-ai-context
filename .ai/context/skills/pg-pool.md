# pg-pool Skill

This skill defines the standard pattern for initializing and managing the pgx connection pool.

## Initialization

Use `pgxpool.New()` with a connection string from environment:

```go
package config

import (
    "context"
    "os"

    "github.com/jackc/pgx/v5/pgxpool"
)

func NewPool(ctx context.Context) (*pgxpool.Pool, error) {
    dsn := os.Getenv("DATABASE_URL")
    if dsn == "" {
        dsn = "postgres://postgres:postgres@localhost:5432/myapp?sslmode=disable"
    }

    cfg, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        return nil, err
    }

    cfg.MaxConns = 25
    cfg.MinConns = 5

    pool, err := pgxpool.NewWithConfig(ctx, cfg)
    if err != nil {
        return nil, err
    }

    if err := pool.Ping(ctx); err != nil {
        pool.Close()
        return nil, err
    }

    return pool, nil
}
```

## Graceful Shutdown

Close the pool when the application shuts down:

```go
func main() {
    ctx := context.Background()

    pool, err := config.NewPool(ctx)
    if err != nil {
        log.Fatal(err)
    }
    defer pool.Close()

    q := db.New(pool)
    // ... setup app

    app := fiber.New()
    // ... register routes

    go func() {
        log.Fatal(app.Listen(":3000"))
    }()

    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt, syscall.SIGTERM)
    <-quit

    pool.Close()
    app.Shutdown()
}
```

## Integration with sqlc

The pool satisfies the generated `DBTX` interface directly:

```go
pool, _ := config.NewPool(ctx)
q := db.New(pool) // pool implements DBTX

// In services
type UserService struct {
    q    *db.Queries
    pool *pgxpool.Pool
}
```

## Config via Environment

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgres://postgres:postgres@localhost:5432/myapp?sslmode=disable` | Full connection string |
| `DB_POOL_MAX` | `25` | Maximum connections |
| `DB_POOL_MIN` | `5` | Minimum idle connections |

## Transaction with Pool

```go
tx, err := s.pool.Begin(ctx)
if err != nil {
    return err
}
defer tx.Rollback(ctx)

qtx := s.q.WithTx(tx)
// ... do work

return tx.Commit(ctx)
```

## Testing with Pool

```go
func TestUserService(t *testing.T) {
    pool, err := pgxpool.New(ctx, os.Getenv("TEST_DATABASE_URL"))
    // run migrations, truncate tables

    q := db.New(pool)
    svc := service.NewUserService(q, pool)
    // ...
}
```
