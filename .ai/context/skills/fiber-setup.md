# Fiber Setup Skill

This skill provides instructions for scaffolding and configuring a Fiber project.

## Prerequisites

- Go 1.25+ (required by Fiber v3)
- Go module initialized (`go mod init <module-name>`)

## Installation

```bash
go get github.com/gofiber/fiber/v3
```

## Basic Scaffolding

### Minimal main.go

```go
package main

import (
    "log"
    "github.com/gofiber/fiber/v3"
)

func main() {
    app := fiber.New()

    app.Get("/", func(c fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })

    log.Fatal(app.Listen(":3000"))
}
```

### Complete Setup with Database

```go
package main

import (
    "context"
    "log"
    "os"

    "github.com/gofiber/fiber/v3"
    "github.com/jackc/pgx/v5/pgxpool"

    "project/db"
    "project/internal/handler"
    "project/internal/repository"
    "project/internal/router"
    "project/internal/service"
)

func main() {
    pool, err := pgxpool.New(context.Background(), os.Getenv("DATABASE_URL"))
    if err != nil {
        log.Fatal(err)
    }
    defer pool.Close()

    q := db.New(pool)
    userRepo := repository.NewUserRepository(q)
    userSvc := service.NewUserService(userRepo)
    userHandler := handler.NewUserHandler(userSvc)

    app := fiber.New()
    router.SetupRoutes(app, userHandler)
    log.Fatal(app.Listen(":3000"))
}
```

### Recommended Project Layout

```text
cmd/server/main.go         # Entry point
internal/
├── handler/               # HTTP handlers
├── middleware/            # Custom middleware
├── repository/           # Repository layer (wraps db/)
├── router/               # Route definitions
└── service/              # Business logic
app/
└── domain/               # Business-level structs
db/                        # Generated sqlc code (do not edit)
queries/                   # SQL query files
migrations/                # tern SQL migrations
sqlc.yaml                  # sqlc configuration
tern.conf                  # tern configuration
```

## sqlc Setup

### Install

```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

### Configuration (`sqlc.yaml`)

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
        emit_prepared_queries: true
        emit_empty_slices: true
```

### Generate

```bash
sqlc generate
```

## Request Binding (Fiber v3)

```go
type CreateUserRequest struct {
    Name  string `json:"name" form:"name" validate:"required,min=3"`
    Email string `json:"email" form:"email" validate:"required,email"`
}

func CreateUser(c fiber.Ctx) error {
    var req CreateUserRequest
    if err := c.Bind().Body(&req); err != nil {
        return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
            "error": err.Error(),
        })
    }
    return c.Status(fiber.StatusCreated).JSON(fiber.Map{"data": req})
}
```

### Binding methods in v3

| Method | Replaces v2 | Struct Tag |
|--------|-------------|------------|
| `c.Bind().Body(&v)` | `c.BodyParser(&v)` | `json`, `form`, `xml` |
| `c.Bind().URI(&v)` | `c.ParamsParser(&v)` | `uri` |
| `c.Bind().Query(&v)` | `c.QueryParser(&v)` | `form`, `query` |
| `c.Bind().Cookie(&v)` | `c.CookieParser(&v)` | `cookie` |

## Core Dependencies

- `github.com/gofiber/fiber/v3`
- `github.com/jackc/pgx/v5` (PostgreSQL driver + pool)
- `github.com/sqlc-dev/sqlc` (codegen CLI)
- `github.com/jackc/tern/v2` (migration CLI)
- `github.com/go-playground/validator/v10` (validation)
- `github.com/golang-jwt/jwt/v5` (JWT)
- `github.com/gofiber/contrib/jwt` (Fiber JWT middleware)

## Middleware (Built-in)

```go
import "github.com/gofiber/fiber/v3/middleware/..."
```

`cors`, `logger`, `recover`, `compress`, `limiter`, `helmet`, `csrf`

## Dev Hot Reload (Optional)

```bash
go install github.com/air-verse/air@latest
air init
air
```
