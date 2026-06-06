# Project Context Map

This directory contains the foundational documents that define the identity, rules, and engineering standards for the Project.

## Context Files

### 1. [Authority & Boundaries](./authority.md)
- **Purpose**: Establishes the relationship between the AI and the User/Owner.
- **Key Concepts**: Respecting manual edits, API structure integrity, and proactive recommendations.

### 2. [Execution Workflow](./execution.md)
- **Purpose**: Mandates the protocols for implementation and development.
- **Key Concepts**: Strategy-first requirement, API Excellence priority, and validation protocols.

### 3. [Engineering Standards](./responsibility.md)
- **Purpose**: Defines high-level engineering principles and technical responsibilities.
- **Key Concepts**: Security Integrity, Single Responsibility Principle (SRP), and Type Safety.

### 4. [Project Structure & Architecture](./project-structures.md)
- **Purpose**: Defines the layered architecture (Handlers, Services, Models, Routes).
- **Key Concepts**: Separation of concerns and implementation patterns.

### 5. [Database Management](./database.md)
- **Purpose**: Standards for database integration, migrations, and ORM rules.
- **Key Concepts**: Migration locations, model encapsulation, query patterns.

### 6. [Utility Library Standards (Validation)](./libraries/utilities.md)
- **Purpose**: Standards for data validation and schema definitions.

### 7. [Roles & Responsibilities](./roles.md)
- **Purpose**: Defines the two AI roles (Code Execution and Code Audit) and their separation of concerns.
- **Key Concepts**: Role assignment, agent file generation, Code Audit constraints.

### 8. [Session Entry Protocol](./entry.md)
- **Purpose**: Defines how AI agents initialize sessions and determine project state.
- **Key Concepts**: Context loading priority, setup mode vs feature mode, re-entry protocol.

### 9. [Fiber Setup Skill](./skills/fiber-setup.md)
- **Purpose**: Procedure for scaffolding and configuring a Fiber project.

### 10. [Model Creation Skill](./skills/models.md)
- **Purpose**: Instructions for creating models.
- **Key Concepts**: GORM tags, JSONB serialization, model relations.

### 11. [Routing Standards Skill](./skills/route.md)
- **Purpose**: Standards for defining routes with grouping and middleware.
- **Key Concepts**: Group-based prefixing, middleware chaining, descriptive naming.

### 12. [Handler Standards Skill](./skills/handler.md)
- **Purpose**: Defines the handler layer pattern for request/response processing.
- **Key Concepts**: Thin handlers, input validation, service delegation.

### 13. [Services Skill](./skills/services.md)
- **Purpose**: Defines the Service layer pattern for business logic and orchestration.
- **Key Concepts**: Thin handlers, service interfaces, dependency injection, transaction management.

### 14. [SQLC Skill](./skills/sqlc.md)
- **Purpose**: Type-safe Go code generation from SQL queries.
- **Key Concepts**: Annotated queries, `sqlc.yaml`, generated models/querier, security rules for sensitive fields.

### 15. [pg-pool Skill](./skills/pg-pool.md)
- **Purpose**: Standard pattern for pgxpool initialization, config, and graceful shutdown.
- **Key Concepts**: `pgxpool.NewWithConfig`, `DATABASE_URL`, graceful shutdown, pool→sqlc integration.

### 16. [Transaction Skill](./skills/transaction.md)
- **Purpose**: Defines database transaction and locking patterns.
- **Key Concepts**: Closure-based transactions, locking strategies, transactional outbox.


---
## Related Work Files
- **[Strategy Buffer](../work/strategy.md)**: The required staging area for all implementation plans.
- **[Execution Workflow](../work/workflow.md)**: Step-by-step execution plan for complex tasks.
- **[API Documentation](../work/api.docs.md)**: Documentation for the API endpoints.
- **[Audit Checklist](../work/audit.md)**: Findings and reviews from the Code Audit agent.
