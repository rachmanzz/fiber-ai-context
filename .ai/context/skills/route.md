# Routing Standards Skill

This skill documents the mandatory standards for defining routes in Fiber to ensure maintainability and clarity.

## Basic Routing

Fiber uses Express-style routing:

```go
app.Get("/users", handler.Index)
app.Post("/users", handler.Create)
app.Get("/users/:id", handler.Show)
app.Put("/users/:id", handler.Update)
app.Delete("/users/:id", handler.Delete)
```

## Group-Based Prefixing

Use the `Group` method to prefix routes and share middleware:

```go
// Create a group with prefix
v1 := app.Group("/api/v1")

// Add middleware to the group
v1.Use(middleware.Authenticate)

// Define routes in the group
v1.Get("/users", userHandler.Index)
v1.Post("/users", userHandler.Create)
v1.Get("/users/:id", userHandler.Show)
```

## Nested Groups

For feature-specific grouping with middleware:

```go
// Public routes
api := app.Group("/api")
api.Post("/auth/login", authHandler.Login)
api.Post("/auth/register", authHandler.Register)

// Protected routes
protected := api.Group("/admin")
protected.Use(middleware.Authenticate, middleware.RateLimiter)
protected.Get("/dashboard", adminHandler.Dashboard)
```

## Mandatory Standards

1. **Flattened Structure**: Avoid deep nesting of groups (group inside group inside group). Use variable-based prefixing to keep the hierarchy shallow.
2. **Consistent Naming**: Use clear, descriptive names for group variables (e.g., `api`, `v1`, `admin`, `public`).
3. **Handler References**: Always reference handler struct methods, not inline functions (except for trivial routes).

```go
// Good
app.Get("/users", userHandler.Index)

// Avoid (keep handlers in handler package)
app.Get("/users", func(c fiber.Ctx) error {
    // business logic in route file — move to handler
})
```

## Benefits

- **Reduces Complexity**: Prevents callback-heavy routing files.
- **Easier Refactoring**: Changing a version prefix only requires updating one group.
- **Better Organization**: Clearly separates different API versions or logical domains.
