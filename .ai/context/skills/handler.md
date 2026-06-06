# Handler Skill

This skill defines the Handler layer pattern in Fiber. Handlers handle HTTP concerns only — parsing input, calling services, and returning responses.

## Architecture

```
Route → Middleware → Handler → Service → Repository → sqlc Queries
```

- **Handler**: Parses input, calls service, returns response
- **Service**: Business logic, transaction management
- **Repository**: Maps between db models and domain types
- **sqlc Queries**: Type-safe generated data access

## Location

Handlers live in `internal/handler/`.

```go
package handler

import (
    "project/internal/service"
    "github.com/gofiber/fiber/v3"
)

type UserHandler struct {
    userService *service.UserService
}

func NewUserHandler(userService *service.UserService) *UserHandler {
    return &UserHandler{userService: userService}
}
```

## Handler Responsibilities

Handlers handle:
1. Parse and bind request data using `c.Bind()`
2. Validate input
3. Call service methods (with `c.Context()`)
4. Map results to HTTP responses

Handlers must **NOT** contain:
- Business logic or domain rules
- Direct repository calls
- Transaction management

## Request Binding & Validation

```go
func (h *UserHandler) Create(c fiber.Ctx) error {
    var input struct {
        Name  string `json:"name" form:"name" validate:"required,min=3"`
        Email string `json:"email" form:"email" validate:"required,email"`
    }

    if err := c.Bind().Body(&input); err != nil {
        return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
            "error": "Invalid request",
        })
    }

    user, err := h.userService.Create(c.Context(), input.Name, input.Email)
    if err != nil {
        return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
            "error": "Failed to create user",
        })
    }

    return c.Status(fiber.StatusCreated).JSON(fiber.Map{"data": user})
}
```

## Response Patterns

### Success (200)
```go
return c.JSON(fiber.Map{"data": user})
```

### Created (201)
```go
return c.Status(fiber.StatusCreated).JSON(fiber.Map{"data": user})
```

### No Content (204)
```go
return c.SendStatus(fiber.StatusNoContent)
```

### Validation Error (422)
```go
return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
    "error": "Validation failed",
    "details": err.Error(),
})
```

### Not Found (404)
```go
return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
    "error": "User not found",
})
```

### Server Error (500)
```go
return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
    "error": "Internal server error",
})
```

## CRUD Template

```go
package handler

import (
    "project/internal/service"
    "github.com/gofiber/fiber/v3"
)

type UserHandler struct {
    userService *service.UserService
}

func NewUserHandler(userService *service.UserService) *UserHandler {
    return &UserHandler{userService: userService}
}

func (h *UserHandler) Index(c fiber.Ctx) error {
    users, err := h.userService.All(c.Context())
    if err != nil {
        return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
            "error": "Failed to fetch users",
        })
    }
    return c.JSON(fiber.Map{"data": users})
}

func (h *UserHandler) Show(c fiber.Ctx) error {
    user, err := h.userService.GetByID(c.Context(), c.Params("id"))
    if err != nil {
        return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
            "error": "User not found",
        })
    }
    return c.JSON(fiber.Map{"data": user})
}

func (h *UserHandler) Create(c fiber.Ctx) error {
    var input struct {
        Name  string `json:"name" validate:"required,min=3"`
        Email string `json:"email" validate:"required,email"`
    }

    if err := c.Bind().Body(&input); err != nil {
        return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
            "error": err.Error(),
        })
    }

    user, err := h.userService.Create(c.Context(), input.Name, input.Email)
    if err != nil {
        return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
            "error": "Failed to create user",
        })
    }
    return c.Status(fiber.StatusCreated).JSON(fiber.Map{"data": user})
}

func (h *UserHandler) Update(c fiber.Ctx) error {
    var input struct {
        Name  string `json:"name"`
        Email string `json:"email"`
    }

    if err := c.Bind().Body(&input); err != nil {
        return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
            "error": err.Error(),
        })
    }

    user, err := h.userService.Update(c.Context(), c.Params("id"), &input)
    if err != nil {
        return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
            "error": "Failed to update user",
        })
    }
    return c.JSON(fiber.Map{"data": user})
}

func (h *UserHandler) Delete(c fiber.Ctx) error {
    if err := h.userService.Delete(c.Context(), c.Params("id")); err != nil {
        return c.Status(fiber.StatusInternalServerError).JSON(fiber.Map{
            "error": "Failed to delete user",
        })
    }
    return c.SendStatus(fiber.StatusNoContent)
}
```

## Best Practices

1. **Thin**: Each method should be 10-25 lines. Delegate to Services.
2. **REST conventions**: `Index`, `Show`, `Create`, `Update`, `Delete`.
3. **Use domain types**: Return `domain.User` types, not `db.User` (sqlc generated).
4. **Validate early**: Return 422 immediately if input is invalid.

## Forbidden Patterns

- Handlers calling repository or `db.Queries` directly
- Handlers opening or managing transactions
- Handlers containing business logic
- Handlers checking auth or roles (use middleware)
