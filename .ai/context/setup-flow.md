# Setup Flow

This document defines the step-by-step flow for setting up a new project from scratch.

**Note**: Session entry, context loading priority, and re-entry for existing projects are handled by `.ai/context/entry.md`.

## 1. Check Existing Clarification

Look inside `.ai/clarification/` for these files:
- `user-story.md` — optional but highly recommended user requirements
- `project-setup.md` — contains answers from `.ai/quest/setup.md`
- `project-learning.md` — contains answers from `.ai/quest/learning.md`

A clarification file is considered **incomplete** if:
- Required fields are missing or empty
- Answers contain placeholders (e.g., `{{your-value}}`, `...`)
- Answers are marked as `TBD`, `TODO`, or `unknown`

### If project-setup.md and project-learning.md exist AND contain complete answers:
- Skip all questions
- Read their contents and use them directly
- Proceed to step 2

### If either project-setup.md or project-learning.md is missing or incomplete:
- **First Step**: Check if `.ai/clarification/user-story.md` exists. If it does, read it carefully.
- Ask the user remaining questions from `.ai/quest/setup.md` and `.ai/quest/learning.md`.
- Generate `.ai/clarification/project-setup.md` and `.ai/clarification/project-learning.md`.
- Proceed to step 2.

## 2. Setup AI Roles

Check `.ai/clarification/ai-roles.md`:
- If it exists with complete role definitions, read and use it.
- For each role listed, ensure the corresponding agent file exists.

### If ai-roles.md is missing or incomplete:

Ask the user:
- "Which AI/tool handles **Code Execution**?"
- "Which AI/tool handles **Code Audit**?"

Generate `.ai/clarification/ai-roles.md`:

```markdown
# AI Roles Clarification

## Code Execution
- **Tool:** {{code-execution-tool}}
- **Model/Provider:** {{code-execution-model}}

## Code Audit
- **Tool:** {{code-audit-tool}}
- **Model/Provider:** {{code-audit-model}}
```

**Note:** Agent files are NOT generated here. They are generated later when the AI receives its role mandate (see `.ai/context/roles.md`).

Proceed to step 3.

## 3. Validate Clarification

Confirm the generated files are saved correctly in `.ai/clarification/`.

## 4. Check Fiber Installation

Check if Fiber is already installed:
- Look for `github.com/gofiber/fiber/v3` in `go.mod`.

### If NOT installed:
- Read `.ai/context/skills/fiber-setup.md` for scaffolding instructions.

### If installed:
- Skip scaffolding, proceed to step 5.

## 5. Read Clarification Context

Read `.ai/clarification/project-setup.md` and `.ai/clarification/project-learning.md`.

Extract:
- **Go Version** (e.g., 1.25)
- **Additional Libraries** list

## 6. Standardize Dependency Management

- Use `go mod tidy` to manage dependencies.
- Ensure Go version in `go.mod` matches project requirement.

## 7. Install Additional Libraries

For each library listed in `project-setup.md`:
```bash
go get <library-path>
```

## 8. Install Required Stack Libraries

**Default stack (sqlc + pgx + tern):**
- `github.com/jackc/pgx/v5`
- `github.com/go-playground/validator/v10`
- `github.com/joho/godotenv` or `github.com/spf13/viper`

**CLI tools (install globally):**
```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
go install github.com/jackc/tern/v2@latest
```

## 9. Initialize Database Tooling

### Create `sqlc.yaml`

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

### Create `tern.conf`

```ini
[tern]
host       = "localhost"
port       = 5432
database   = "myapp"
user       = "user"
password   = "pass"
migrations = "./migrations"
```

### Create Directories

```bash
mkdir -p queries db migrations app/domain internal/repository internal/service internal/handler internal/router
```

## 10. Verify Setup

- Confirm `go.mod` contains all expected dependencies.
- Confirm `.env` exists (copy from `.env.example` if missing).
- Run `sqlc generate` to verify codegen works.
- Run `go build ./...` to ensure no errors.

## 11. Check API Documentation

Check `.ai/work/api.docs.md`:
- If it contains real documentation, proceed to step 12.
- If empty or placeholder only:
  - Ask: **"Do you want to add API documentation first?"**
  - If yes: Stop and wait for user to fill `.ai/work/api.docs.md` then type `continue execution`.
  - If no: Proceed without API docs (use mock data during implementation).

## 12. Create Workflow & Strategy

### `.ai/work/workflow.md`
- Write step-by-step execution plan based on project learning context.

### `.ai/work/strategy.md`
- Document implementation strategy based on facts.
- Reference `.ai/work/api.docs.md` if it has real content.
- Wait for user validation before executing.

## 13. Execute Strategy

- After user validates, implement features and API endpoints.
- Ensure handlers, services, and repositories are properly connected.
- Run final checks (`go build ./...`, `sqlc compile`).
