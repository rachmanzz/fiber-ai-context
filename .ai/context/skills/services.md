# Services Skill

This skill defines the Service layer pattern. Services encapsulate business logic and orchestration, keeping handlers thin.

## Architecture

```
Handler → Service → Repository → sqlc Queries (generated)
```

- **Handler**: Validates input, calls service, returns response
- **Service**: Business logic, transaction management, cross-entity orchestration
- **Repository**: Wraps `*db.Queries`, maps to domain types
- **sqlc Queries**: Type-safe generated data access methods

## Mandatory Standards

### Handler Restrictions

Handlers must **NOT** contain:
- Business logic or domain rules
- Direct database calls
- Transaction management

**STRICT RULE**: All data access goes through Services, which use Repository.

### Service Responsibilities

Services handle:
- Business logic and domain rules
- Transaction management via `repo.WithTx()`
- Cross-entity orchestration
- Caching, queuing, and external API calls

## Service Location

Services live in `internal/service/`.

### File Naming

```go
package service

import (
    "context"
    "app/domain"
    "project/internal/repository"
)

type UserService struct {
    repo repository.UserRepository
}

func NewUserService(repo repository.UserRepository) *UserService {
    return &UserService{repo: repo}
}

func (s *UserService) GetByID(ctx context.Context, id uuid.UUID) (*domain.User, error) {
    return s.repo.GetByID(ctx, id)
}
```

## Transaction Pattern

Use `repo.WithTx()` for multi-step operations:

```go
func (s *OrderService) Create(ctx context.Context, params CreateOrderInput) (*domain.Order, error) {
    var order *domain.Order
    err := s.repo.WithTx(ctx, func(q *db.Queries) error {
        var err error
        order, err = s.repo.CreateOrder(ctx, q, params)
        if err != nil {
            return err
        }
        for _, item := range params.Items {
            if err := s.repo.CreateOrderItem(ctx, q, order.ID, item); err != nil {
                return err
            }
        }
        return nil
    })
    return order, err
}
```

## Constructor Injection

```go
q := db.New(pool)
userRepo := repository.NewUserRepository(q)
userSvc := service.NewUserService(userRepo)
userHandler := handler.NewUserHandler(userSvc)
```

## Best Practices

1. **Stateless**: Services must not hold per-request state.
2. **Single Responsibility**: One service per domain aggregate.
3. **Interface-First**: Define repository interfaces for testability.
4. **Context as first param**: Every method receives `context.Context`.
5. **Testability**: Services are testable without HTTP context — pure Go unit tests.

## Forbidden Patterns

- Handlers calling `db.Queries` or Repository directly
- Services returning HTTP responses (`c.JSON(...)`)
- Services accessing `fiber.Ctx`
- Editing generated `db/*.go` files
