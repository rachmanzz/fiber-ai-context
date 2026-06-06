# Responsibility and Engineering Standards

To ensure the performance, security, and reliability of the Project, all code must adhere to these core principles.

## Security and Integrity (Highest Priority)

Technical decisions must prioritize data protection and system integrity.

### Guidelines for Security:
- **Server-Side Security**: All sensitive operations must occur within the backend context. Never expose raw internal error stacks to the client.
- **Data Protection**: Cryptographic operations should use standard Go standard libraries (e.g., `crypto/` packages). Sensitive secrets must be managed via environment variables or secret vaults.
- **Input Validation**: **STRICT RULE**: Every request MUST be validated using `go-playground/validator` or Fiber's `c.Bind()` before reaching the handler logic.

## Single Responsibility Principle (SRP)

Each module must have a single, well-defined purpose.

### Guidelines for SRP:
- **Core Logic Modules**: Dedicated exclusively to their specific domain logic (e.g., Services, Repositories). They should not be tightly coupled with the HTTP transport layer.
- **Middleware**: Focused on cross-cutting concerns (e.g., Auth, Logging, CORS). Use Fiber middleware and register them on the app or route group.
- **Handlers**: Focused on processing requests and returning responses. Delegate complex logic to specialized service modules.

## Type Safety and Integrity

### Guidelines for Type Safety:
- **Strong Typing**: Leverage Go's strong type system for all data structures, request payloads, and API responses.
- **Context Handling**: Pass `context.Context` through all layers (Handler → Service → Repository).

## Performance and Quality Standards

### Guidelines for Efficiency:
- **Binary Performance**: Write efficient Go code, leveraging goroutines for concurrent tasks when appropriate.
- **Connection Pooling**: Use `pgxpool` for database connection management (avoids connection leaks).
- **Query Optimization**: Write efficient SQL with proper indexing. Avoid N+1 queries by using JOINs or batch queries.

## Reusability and Portability

- **Decoupled Logic**: Keep core logic pure and decoupled from framework-specific APIs (e.g., business logic should be transport-agnostic).
- **Repository Interface**: Define repository interfaces behind services to allow swapping implementations.

## Forbidden Patterns

These patterns are explicitly prohibited. AI must not generate code that follows these anti-patterns under any circumstances.

### In Handlers
- Business logic inside handlers (delegate to Services)
- Direct database access inside handlers
- Hardcoded configuration values or secrets

### In Models & Data Layer
- Global mutable state (e.g., package-level variables for caching data without synchronization)
- Accessing HTTP request/response context inside models

### Error Handling
- `panic()` or `log.Fatal()` for recoverable errors (use proper error returns)
- Returning raw internal error messages or stack traces to API clients
- Swallowing errors with `_ =` without logging or handling

### Security
- Hardcoded secrets, API keys, or passwords in source code
- Disabling or bypassing input validation
- Exposing internal system information through error responses

By adhering to these standards and avoiding forbidden patterns, we ensure the Project is a trustworthy and efficient tool.
