# Skill: SQLC

## Description
SQLC is a tool that generates type-safe Go code from SQL queries. No ORM needed, write SQL directly and get type-safe Go code.

## Core Concepts

### How SQLC Works
1. Write SQL queries with annotations
2. Generate Go code (models, queries)
3. Use generated code in application
4. Compile-time type checking

### Configuration for New Structure
```yaml
# sqlc.yaml
version: "2"
sql:
  - schema: "migrations/"
    queries: "queries/"
    engine: "postgresql"
    gen:
      go:
        package: "db"
        out: "db"                    # Generated to db/ folder
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_empty_slices: true
        emit_interface: true
```

### Query Files
```sql
-- queries/users.sql

-- name: GetUser :one
SELECT * FROM users WHERE id = $1;

-- name: ListUsers :many
SELECT * FROM users ORDER BY created_at DESC;

-- name: CreateUser :one
INSERT INTO users (name, email) 
VALUES ($1, $2) 
RETURNING *;

-- name: UpdateUser :one
UPDATE users 
SET name = $2, email = $3, updated_at = NOW()
WHERE id = $1
RETURNING *;

-- name: DeleteUser :exec
DELETE FROM users WHERE id = $1;
```

## Security Rules for Sensitive Fields

### Overview
When creating SQL queries for sqlc, sensitive fields like `password`, `secret_key`, `api_key`, `token`, and similar credentials must be handled carefully to prevent accidental exposure in API responses.

### Sensitive Fields to Omit
Common sensitive fields that should be omitted from general queries:
- `password` / `password_hash`
- `secret_key` / `secret`
- `api_key` / `api_secret`
- `token` / `refresh_token`
- `private_key`
- `salt`
- `otp_secret` / `mfa_secret`

### Query Categories

#### 1. General Get/List Queries (OMIT sensitive fields)
For queries that retrieve user/entity information for display or general use, **MUST omit sensitive fields**:

```sql
-- CORRECT: Omit password from user list
-- name: ListUsers :many
SELECT id, name, email, created_at, updated_at
FROM users
ORDER BY created_at DESC;

-- CORRECT: Omit password from single user get
-- name: GetUser :one
SELECT id, name, email, created_at, updated_at
FROM users
WHERE id = $1;

-- CORRECT: Omit secret_key from API key list
-- name: ListAPIKeys :many
SELECT id, user_id, name, prefix, created_at, expires_at
FROM api_keys
WHERE user_id = $1;

-- CORRECT: Omit secret from session list
-- name: ListSessions :many
SELECT id, user_id, created_at, expires_at, ip_address
FROM sessions
WHERE user_id = $1;
```

#### 2. Authentication Queries (DO NOT omit sensitive fields)
For queries specifically used in authentication flows, **MUST include sensitive fields**:

```sql
-- CORRECT: Include password_hash for authentication
-- name: GetUserForAuth :one
SELECT id, email, password_hash, name
FROM users
WHERE email = $1;

-- CORRECT: Include secret for API key validation
-- name: GetAPIKeyForValidation :one
SELECT id, user_id, secret_key, permissions
FROM api_keys
WHERE id = $1;

-- CORRECT: Include token for session validation
-- name: GetSessionForValidation :one
SELECT id, user_id, token, expires_at
FROM sessions
WHERE id = $1;

-- CORRECT: Include OTP secret for MFA verification
-- name: GetUserMFA :one
SELECT user_id, otp_secret, backup_codes
FROM user_mfa
WHERE user_id = $1;
```

#### 3. Create/Update Queries (Include all fields as needed)
For insert and update operations, include all necessary fields:

```sql
-- CORRECT: Include password_hash in creation
-- name: CreateUser :one
INSERT INTO users (name, email, password_hash)
VALUES ($1, $2, $3)
RETURNING id, name, email, created_at, updated_at;

-- CORRECT: Include secret_key in API key creation
-- name: CreateAPIKey :one
INSERT INTO api_keys (user_id, name, secret_key, prefix)
VALUES ($1, $2, $3, $4)
RETURNING id, name, prefix, created_at;
```

### Naming Conventions for Query Separation

Use clear naming to distinguish query purposes:

| Query Type | Naming Pattern | Example |
|------------|----------------|---------|
| General Get | `Get<Entity>` | `GetUser`, `GetAPIKey` |
| General List | `List<Entity>s` | `ListUsers`, `ListAPIKeys` |
| Auth Get | `Get<Entity>ForAuth` | `GetUserForAuth` |
| Auth Validation | `Get<Entity>ForValidation` | `GetAPIKeyForValidation` |
| MFA/OTP | `Get<Entity>MFA` | `GetUserMFA` |

### Repository Layer Implementation

```go
// internal/repository/user_repository.go
package repository

// GetUser returns user without sensitive fields (for general use)
func (r *userRepository) GetByID(ctx context.Context, id int64) (*domain.User, error) {
    user, err := r.queries.GetUser(ctx, id)
    if err != nil {
        return nil, err
    }
    // password_hash is not included in the query result
    return &domain.User{
        ID:        user.ID,
        Name:      user.Name,
        Email:     user.Email,
        CreatedAt: user.CreatedAt,
        UpdatedAt: user.UpdatedAt,
    }, nil
}

// GetUserForAuth returns user with password_hash (for authentication only)
func (r *userRepository) GetForAuth(ctx context.Context, email string) (*domain.UserAuth, error) {
    user, err := r.queries.GetUserForAuth(ctx, email)
    if err != nil {
        return nil, err
    }
    // password_hash IS included for password comparison
    return &domain.UserAuth{
        ID:           user.ID,
        Email:        user.Email,
        PasswordHash: user.PasswordHash,
        Name:         user.Name,
    }, nil
}
```

### Security Checklist

When creating SQL queries for sqlc:

- [ ] **Get/List queries**: Explicitly list non-sensitive columns, avoid `SELECT *`
- [ ] **Auth queries**: Use dedicated query names like `GetUserForAuth`
- [ ] **Create/Update**: Return only non-sensitive fields in `RETURNING` clause
- [ ] **Documentation**: Comment the purpose of auth-related queries
- [ ] **Review**: Verify no sensitive fields leak through JOINs

### Anti-Patterns to Avoid

```sql
-- WRONG: Using SELECT * may expose sensitive fields
-- name: ListUsers :many
SELECT * FROM users ORDER BY created_at DESC;

-- WRONG: Returning password in general get query
-- name: GetUser :one
SELECT id, email, password_hash, name FROM users WHERE id = $1;

-- WRONG: Missing password_hash for authentication query
-- name: GetUserForAuth :one
SELECT id, email, name FROM users WHERE email = $1;
```

## Best Practices

### Directory Structure (New Architecture)
```
project-root/
├── db/                         # Generated database code (sqlc)
│   ├── models.go              # Generated models
│   ├── queries.sql.go         # Generated queries
│   ├── db.go                  # DB connection interface
│   └── querier.go             # Generated Querier interface
├── queries/                    # SQL queries for sqlc
│   ├── users.sql              # User queries
│   └── posts.sql              # Post queries
├── migrations/                 # Database migrations (tern)
│   ├── 001_init.sql           # Schema migrations
│   └── tern.conf
    └── internal/
        └── repository/             # Repository layer uses generated db/
            ├── user_repository.go
            └── post_repository.go
```

### Repository Pattern with SQLC (New Structure)
```go
// internal/repository/user_repository.go
package repository

import (
    "context"
    "db"  // Generated sqlc package
    "cores/domain"
)

type UserRepository interface {
    Create(ctx context.Context, params db.CreateUserParams) (*domain.User, error)
    GetByID(ctx context.Context, id int64) (*domain.User, error)
    List(ctx context.Context) ([]domain.User, error)
    Update(ctx context.Context, params db.UpdateUserParams) (*domain.User, error)
    Delete(ctx context.Context, id int64) error
}

type userRepository struct {
    queries *db.Queries
}

func NewUserRepository(queries *db.Queries) UserRepository {
    return &userRepository{queries: queries}
}

func (r *userRepository) Create(ctx context.Context, params db.CreateUserParams) (*domain.User, error) {
    user, err := r.queries.CreateUser(ctx, params)
    if err != nil {
        return nil, err
    }
    return &domain.User{
        ID:        user.ID,
        Name:      user.Name,
        Email:     user.Email,
        CreatedAt: user.CreatedAt,
        UpdatedAt: user.UpdatedAt,
    }, nil
}

func (r *userRepository) GetByID(ctx context.Context, id int64) (*domain.User, error) {
    user, err := r.queries.GetUser(ctx, id)
    if err != nil {
        return nil, err
    }
    return &domain.User{
        ID:        user.ID,
        Name:      user.Name,
        Email:     user.Email,
        CreatedAt: user.CreatedAt,
        UpdatedAt: user.UpdatedAt,
    }, nil
}
```

### Transaction Support (New Structure)
```go
// internal/service/user_service.go
package services

import (
    "context"
    "db"
)

func (s *UserService) TransferPoints(ctx context.Context, fromID, toID int64, points int) error {
    return s.db.ExecTx(ctx, func(q *db.Queries) error {
        // Deduct from sender
        err := q.DeductPoints(ctx, db.DeductPointsParams{
            ID:     fromID,
            Points: points,
        })
        if err != nil {
            return err
        }
        
        // Add to receiver
        err = q.AddPoints(ctx, db.AddPointsParams{
            ID:     toID,
            Points: points,
        })
        return err
    })
}
```

## Query Patterns

### Pagination
```sql
-- name: ListUsersPaginated :many
SELECT * FROM users
ORDER BY created_at DESC
LIMIT $1 OFFSET $2;
```

```go
// internal/handler/user_handler.go
func (h *UserHandler) List(c *fiber.Ctx) error {
    page := c.QueryInt("page", 1)
    pageSize := c.QueryInt("page_size", 10)
    offset := (page - 1) * pageSize
    
    users, err := h.service.ListPaginated(c.Context(), db.ListUsersPaginatedParams{
        Limit:  int32(pageSize),
        Offset: int32(offset),
    })
    // ...
}
```

### Filtering
```sql
-- name: SearchUsers :many
SELECT * FROM users
WHERE ($1::text IS NULL OR name ILIKE '%' || $1 || '%')
  AND ($2::text IS NULL OR email ILIKE '%' || $2 || '%')
ORDER BY created_at DESC;
```

### Joins
```sql
-- name: GetUserWithPosts :one
SELECT 
    u.id, u.name, u.email,
    p.id AS post_id, p.title, p.content
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
WHERE u.id = $1;

-- Or use json_agg for nested results
-- name: GetUserWithPostsJSON :one
SELECT 
    u.id, u.name, u.email,
    COALESCE(
        json_agg(
            json_build_object(
                'id', p.id,
                'title', p.title,
                'content', p.content
            )
        ) FILTER (WHERE p.id IS NOT NULL), '[]'
    ) AS posts
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
WHERE u.id = $1
GROUP BY u.id;
```

### Batch Operations
```sql
-- name: CreateUsers :copyfrom
INSERT INTO users (name, email) 
VALUES ($1, $2);
```

## Generated Code Examples

### Model
```go
// db/models.go - Code generated by sqlc. DO NOT EDIT.

type User struct {
    ID        int64     `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"created_at"`
    UpdatedAt time.Time `json:"updated_at"`
}
```

### Query Interface
```go
// db/querier.go - Code generated by sqlc. DO NOT EDIT.

type Querier interface {
    CreateUser(ctx context.Context, params CreateUserParams) (User, error)
    DeleteUser(ctx context.Context, id int64) error
    GetUser(ctx context.Context, id int64) (User, error)
    ListUsers(ctx context.Context) ([]User, error)
    UpdateUser(ctx context.Context, params UpdateUserParams) (User, error)
}
```

## Commands

### Generate Code
```bash
# Generate from sqlc.yaml
sqlc generate

# Generate with specific config
sqlc -f path/to/sqlc.yaml generate

# Verify queries without generating
sqlc compile
```

### Development Workflow
```bash
# 1. Create migration
tern new create_users_table

# 2. Write SQL queries
# Edit queries/users.sql

# 3. Generate code
sqlc generate

# 4. Use in application
# Implement repository layer using generated db/ code
```

## Configuration Options

### Common Settings for New Structure
```yaml
# sqlc.yaml
version: "2"
sql:
  - schema: "migrations/"
    queries: "queries/"
    engine: "postgresql"
    gen:
      go:
        package: "db"
        out: "db"                        # Output to db/ folder
        sql_package: "pgx/v5"
        emit_json_tags: true             # Add JSON tags
        emit_db_tags: true               # Add DB tags
        emit_prepared_queries: true      # Prepared statements
        emit_interface: true             # Generate Querier interface
        emit_empty_slices: true          # Empty slices instead of nil
        emit_exact_table_names: false
        emit_exported_queries: false
        emit_result_struct_pointers: false
        emit_params_struct_pointers: false
        emit_methods_with_db_argument: false
        emit_enum_valid_method: false
        emit_all_enum_values: true
```

## Integration with Repository Layer

### Repository Implementation Pattern
```go
// internal/repository/repository.go
package repository

import (
    "db"
    "github.com/jackc/pgx/v5/pgxpool"
)

type Repository struct {
    db      *pgxpool.Pool
    queries *db.Queries
}

func NewRepository(pool *pgxpool.Pool) *Repository {
    return &Repository{
        db:      pool,
        queries: db.New(pool),
    }
}

// GetQueries returns the queries for normal operations
func (r *Repository) GetQueries() *db.Queries {
    return r.queries
}

// WithTx returns a new Queries for transaction operations
func (r *Repository) WithTx(ctx context.Context, fn func(*db.Queries) error) error {
    tx, err := r.db.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx)
    
    q := db.New(tx)
    if err := fn(q); err != nil {
        return err
    }
    
    return tx.Commit(ctx)
}
```

### Using Repository in Service
```go
// internal/service/user_service.go
package services

import (
    "context"
    "internal/repository"
    "cores/domain"
    "db"
)

type UserService struct {
    repo *repository.Repository
}

func NewUserService(repo *repository.Repository) *UserService {
    return &UserService{repo: repo}
}

func (s *UserService) Create(ctx context.Context, params db.CreateUserParams) (*domain.User, error) {
    user, err := s.repo.GetQueries().CreateUser(ctx, params)
    if err != nil {
        return nil, err
    }
    return &domain.User{
        ID:        user.ID,
        Name:      user.Name,
        Email:     user.Email,
        CreatedAt: user.CreatedAt,
        UpdatedAt: user.UpdatedAt,
    }, nil
}

func (s *UserService) TransferPoints(ctx context.Context, fromID, toID int64, points int) error {
    return s.repo.WithTx(ctx, func(q *db.Queries) error {
        // Deduct from sender
        err := q.DeductPoints(ctx, db.DeductPointsParams{
            ID:     fromID,
            Points: points,
        })
        if err != nil {
            return err
        }
        
        // Add to receiver
        return q.AddPoints(ctx, db.AddPointsParams{
            ID:     toID,
            Points: points,
        })
    })
}
```

## Related Skills
- golang (language)
- fiber (web framework)
- tern (migrations)

## Resources
- [SQLC Documentation](https://docs.sqlc.dev/)
- [SQLC GitHub](https://github.com/kyleconroy/sqlc)
- [SQLC Playground](https://play.sqlc.dev/)
