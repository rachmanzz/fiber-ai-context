# Project Setup Quest

AI **must** ask the user these questions before scaffolding:

## Questions

### 1. Project Name
- Default: folder name or `module` from `go.mod` if available
- Ask: "What is the project name?"

### 2. Project Description
- Ask: "What is the project description?"

### 3. Go Version
- Default: `1.25` (Required for Fiber v3)
- Ask: "Which Go version to use? (Default 1.25)"

### 4. Database Driver
- Options: `postgres`
- Ask: "Which database driver do you need? (Default: postgres with pgx)"

### 5. Additional Libraries
- Ask: "Any additional libraries needed? (e.g., jwt, redis, etc.)"
- Free text input

## Example User Clarification

```
Project Name: my-awesome-api
Project Description: A high-performance REST API using Fiber + sqlc + pgx
Go Version: 1.25
Database Driver: postgres
Additional Libraries: jwt, redis
```

## Output

After user answers, AI creates `./.ai/clarification/project-setup.md` with the filled template:

```markdown
# Project Setup Clarification

- **Project Name:** {{project-name}}
- **Project Description:** {{project-description}}
- **Go Version:** {{go-version}}
- **Database Driver:** {{database-driver}}
- **Additional Libraries:** {{additional-libraries}}
```
