# Project Learning Quest

AI **must** ask these questions to deeply understand the project before generating a learning document.

## Questions

### 1. Project Overview
- What is the core purpose of this project?
- Who are the target users?
- What problem does it solve?

### 2. Tech Stack
- Framework: Fiber v3
- Language: Go 1.25+
- Database: PostgreSQL
- Driver: pgx v5
- Codegen: sqlc
- Migrations: tern
- Cache: Redis, Memcached, or Local?
- Validation: go-playground/validator

### 3. Architecture & Data Flow
- How does data flow within the app? (e.g., Route → Middleware → Handler → Service → sqlc Queries)
- Authentication flow: JWT, Session, or Custom?
- Key architectural decisions.

### 4. Security & Privacy
- Secret management (Environment variables via `.env`).

### 5. API & Backend
- REST API or GraphQL?
- Main endpoints and purposes.

### 6. Key Business Logic
- Core modules (e.g., Auth, Task Management, etc.).
- Complex validations or business rules.

### 7. Deployment & Infrastructure
- Platform: Docker, VPS, Fly.io, etc.?
- CI/CD setup?

## Example User Clarification

```
Project Overview: Backend API for a task management system
Tech Stack: Fiber v3, Go 1.25, PostgreSQL (pgx), sqlc, tern
Architecture: Route -> Auth Middleware -> Handler -> Service -> sqlc Queries
Security: JWT tokens, secrets in .env
API: REST endpoints for task CRUD
Deployment: Docker on VPS
```

## Output

After user answers, AI creates `./.ai/clarification/project-learning.md` with the filled template:

```markdown
# Project Learning: [Project Name]

## Main Principles

### 1. ...
### 2. ...
### 3. ...

---

## Data Flow

### Endpoint A
```
flow diagram (Route -> Middleware -> Handler -> Service -> sqlc)
```

### Endpoint B
```
flow diagram
```

---

## Data Architecture

### Database Schema
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Key Business Logic

```
