# Utility Library Standards: Validation

This document defines the standards for data validation in the Fiber project.

## Core Stack
- **Validation**: `go-playground/validator` + Fiber's `c.Bind()`
- **Source**: `github.com/go-playground/validator/v10`

## Implementation Rules

### 1. Request Binding (Fiber v3)

```go
type CreateUserRequest struct {
    Name  string `json:"name" form:"name" validate:"required,min=3,max=255"`
    Email string `json:"email" form:"email" validate:"required,email"`
}

func CreateUser(c fiber.Ctx) error {
    var req CreateUserRequest
    if err := c.Bind().Body(&req); err != nil {
        return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
            "error": "Invalid request body",
        })
    }
    // ...
}
```

### 2. Validation with go-playground/validator

```go
import "github.com/go-playground/validator/v10"

var v = validator.New()

if err := v.Struct(req); err != nil {
    return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
        "errors": err.Error(),
    })
}
```

### 3. Common Validation Rules

| Tag | Usage |
|-----|-------|
| `required` | Field must be present |
| `min=N` | Minimum length/value |
| `max=N` | Maximum length/value |
| `email` | Valid email format |
| `oneof=a b c` | One of the listed values |
| `uuid` | Valid UUID format |
| `gte=N` | Greater than or equal |
| `lte=N` | Less than or equal |

### 4. Error Handling

Always check validation errors before proceeding. Return consistent JSON:

```go
if err := v.Struct(req); err != nil {
    return c.Status(fiber.StatusUnprocessableEntity).JSON(fiber.Map{
        "error":   "Validation failed",
        "details": err.Error(),
    })
}
```

By adhering to these standards, we ensure robust and consistent data validation across the project.
