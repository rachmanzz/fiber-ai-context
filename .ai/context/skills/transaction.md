# Transaction Skill

This skill defines database transaction patterns using sqlc + pgx.

## Ownership

Transactions belong exclusively in the **Service** layer:

```
Handler → Service (Transaction) → Repository → sqlc Queries
```

Handlers must **never** open or manage transactions.

## Transaction via Repository

The repository provides a `WithTx` helper:

```go
type Repository struct {
    pool *pgxpool.Pool
    q    *db.Queries
}

func (r *Repository) WithTx(ctx context.Context, fn func(*db.Queries) error) error {
    tx, err := r.pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx)

    qtx := r.q.WithTx(tx)
    if err := fn(qtx); err != nil {
        return err
    }

    return tx.Commit(ctx)
}
```

## Usage in Service

```go
func (s *OrderService) Create(ctx context.Context, input CreateOrderInput) (*domain.Order, error) {
    var order *domain.Order

    err := s.repo.WithTx(ctx, func(q *db.Queries) error {
        var err error

        order, err = s.orderRepo.Create(ctx, q, input)
        if err != nil {
            return err
        }

        for _, item := range input.Items {
            if err := s.itemRepo.Create(ctx, q, order.ID, item); err != nil {
                return err
            }
        }

        return nil
    })

    return order, err
}
```

## Repository Method with Transaction Awareness

Repositories accept `db.Queries` or `*db.Queries` to work in both normal and transactional contexts:

```go
type OrderRepository interface {
    Create(ctx context.Context, q *db.Queries, params CreateOrderParams) (*domain.Order, error)
    GetByID(ctx context.Context, q *db.Queries, id uuid.UUID) (*domain.Order, error)
}

type orderRepository struct{}

func (r *orderRepository) Create(ctx context.Context, q *db.Queries, params CreateOrderParams) (*domain.Order, error) {
    order, err := q.CreateOrder(ctx, db.CreateOrderParams{
        UserID: params.UserID,
        Total:  params.Total,
    })
    if err != nil {
        return nil, err
    }
    return &domain.Order{
        ID:     order.ID,
        UserID: order.UserID,
        Total:  order.Total,
    }, nil
}
```

## How sqlc WithTx Works

The generated `Queries.WithTx` method creates a new `*Queries` backed by a transaction:

```go
func (q *Queries) WithTx(tx pgx.Tx) *Queries {
    return &Queries{db: tx}
}
```

The `DBTX` interface is satisfied by both `*pgxpool.Pool` and `pgx.Tx`.

## Best Practices

1. **Short-lived**: Keep transactions as short as possible. No external API calls inside.
2. **No HTTP in transactions**: Never access `fiber.Ctx` inside a transaction.
3. **Always defer Rollback**: `defer tx.Rollback(ctx)` ensures cleanup if Commit fails.
4. **Repository as boundary**: Only the repository layer creates `WithTx` — services call it.

## Forbidden Patterns

- Handlers calling `pool.Begin()` or `tx.Commit()/Rollback()`
- External HTTP calls inside a transaction
- Sending emails or push notifications inside a transaction
- Holding a transaction open while waiting for user input
