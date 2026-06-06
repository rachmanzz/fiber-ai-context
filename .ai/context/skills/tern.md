# Skill: Tern (Database Migration)

## Description
Tern is a database migration tool for PostgreSQL. Simple, reliable, and easy to use for managing database schemas.

## Critical Rules for AI

### Migration Creation Rules
1. **NEVER create SQL migration files directly** - AI must always use `tern new {table_name}_table` command to generate migration files
2. **Only edit after creation** - After tern generates the SQL file, AI can update/edit the generated SQL content
3. **Never modify existing migrations** - Do NOT update SQL files that already exist unless explicitly requested by user
4. **Assume migrations are applied** - Always assume existing SQL migrations have been applied to the database; modifying them can cause migration conflicts

### Why These Rules Exist
- Modifying existing migration files breaks the migration history
- Can cause `schema_version` mismatch errors
- May lead to data loss or inconsistent database states
- Always create new migrations for schema changes instead of editing existing ones

## Migration Path Configuration

### Common Issue
When running `tern new {table_name}_table`, the migration file is often generated in the project root directory instead of the intended `migrations/` directory.

### Solution: tern_source.sh
Create a shell script to properly export the migration path:

```bash
#!/bin/bash
# tern_source.sh - Source this file before using tern commands

# Get the full root path of the project
PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Export tern migrations path
export TERN_MIGRATIONS="${PROJECT_ROOT}/migrations"

echo "Tern migrations path set to: $TERN_MIGRATIONS"
```

### Setup Instructions
```bash
# 1. Create tern_source.sh in project root
# 2. Make it executable
chmod +x tern_source.sh

# 3. Source before using tern
source ./tern_source.sh

# 4. Now tern commands will use correct path
tern new create_users_table
```

### Alternative: Permanent Configuration
Add to shell profile (`~/.bashrc` or `~/.zshrc`):
```bash
export TERN_MIGRATIONS="/full/path/to/your/project/migrations"
```

### Verify Configuration
```bash
# Check current migration path
echo $TERN_MIGRATIONS

# List migrations in configured path
tern status
```

## Core Concepts

### Migration Files
- Sequential numbered files
- Up migrations (apply changes)
- Down migrations (rollback)
- SQL-based migrations

### Migration Structure
```
migrations/
  001_create_users_table.sql
  002_create_posts_table.sql
  003_add_user_status.sql
```

### Migration File Format
```sql
-- 001_create_users_table.sql

-- migrate:up
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- migrate:down
DROP TABLE users;
```

## Best Practices

### Naming Conventions
```
{number}_{action}_{description}.sql

Examples:
001_create_users_table.sql
002_add_email_index.sql
003_alter_posts_add_status.sql
004_create_posts_fulltext_index.sql
```

### Directory Structure
```
migrations/
  001_init.sql
  002_create_posts.sql
  003_create_comments.sql
tern.conf              # at project root
```

### Configuration File
```ini
[tern]
host       = "localhost"
port       = 5432
database   = "myapp"
user       = "user"
password   = "pass"
migrations = "./migrations"
```

### Environment Variables
```bash
export DATABASE_URL="postgres://user:pass@localhost:5432/mydb?sslmode=disable"
export TERN_MIGRATIONS="./migrations"
```

## Migration Patterns

### Create Table
```sql
-- 001_create_users_table.sql

-- migrate:up
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);

-- migrate:down
DROP TABLE users;
```

### Add Column
```sql
-- 002_add_user_phone.sql

-- migrate:up
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

CREATE INDEX idx_users_phone ON users(phone);

-- migrate:down
DROP INDEX IF EXISTS idx_users_phone;
ALTER TABLE users DROP COLUMN phone;
```

### Create Index
```sql
-- 003_create_users_fulltext_index.sql

-- migrate:up
CREATE INDEX idx_users_name_search ON users USING gin(to_tsvector('english', name));

-- migrate:down
DROP INDEX IF EXISTS idx_users_name_search;
```

### Add Foreign Key
```sql
-- 004_create_posts_table.sql

-- migrate:up
CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    status VARCHAR(50) DEFAULT 'draft',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_status ON posts(status);

-- migrate:down
DROP TABLE posts;
```

### Update Trigger
```sql
-- 005_add_updated_at_trigger.sql

-- migrate:up
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- migrate:down
DROP TRIGGER IF EXISTS update_users_updated_at ON users;
DROP FUNCTION IF EXISTS update_updated_at_column();
```

## Commands

### Create New Migration
```bash
# IMPORTANT: Always source tern_source.sh first to set migration path
source ./tern_source.sh

# Create new migration file
tern new {table_name}_table

# Example
tern new create_products_table
tern new users_table
tern new orders_table
```

### AI Workflow for Creating Migrations
```bash
# Step 1: Source the migration path configuration
source ./tern_source.sh

# Step 2: Create migration using tern new (NOT manually)
tern new create_users_table

# Step 3: After tern generates the file, edit the SQL content
# The file will be at: migrations/{number}_create_users_table.sql

# Step 4: Apply the migration
tern migrate

# Step 5: Generate sqlc code (if using sqlc)
sqlc generate
```

### Apply Migrations
```bash
# Apply all pending migrations
tern migrate

# Migrate to specific version
tern migrate --destination 003

# Migrate with connection string
tern migrate -c "postgres://user:pass@localhost:5432/db"
```

### Rollback
```bash
# Rollback last migration
tern migrate --destination 0

# Rollback to specific version
tern migrate --destination 002
```

### Status
```bash
# Show migration status
tern status

# Show pending migrations
tern status --pending
```

### Other Commands
```bash
# Connect to database
tern connect

# Execute SQL file
tern exec path/to/file.sql

# Drop all tables
tern drop
```

## Integration with Go

### Migration in Code
```go
package main

import (
    "context"
    "log"
    "os"

    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/jackc/tern/v2/migrate"
)

func runMigrations(ctx context.Context, dbURL string) error {
    pool, err := pgxpool.New(ctx, dbURL)
    if err != nil {
        return err
    }
    defer pool.Close()

    conn, err := pool.Acquire(ctx)
    if err != nil {
        return err
    }
    defer conn.Release()

    migrator, err := migrate.NewMigrator(ctx, conn.Conn(), "schema_version")
    if err != nil {
        return err
    }

    err = migrator.LoadMigrations("./migrations")
    if err != nil {
        return err
    }

    err = migrator.Migrate(ctx)
    if err != nil {
        return err
    }

    return nil
}
```

### CLI Integration
```go
// cmd/migrate/main.go
package main

import (
    "context"
    "log"
    "os"

    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/jackc/tern/v2/migrate"
)

func main() {
    ctx := context.Background()
    dbURL := os.Getenv("DATABASE_URL")

    pool, err := pgxpool.New(ctx, dbURL)
    if err != nil {
        log.Fatal(err)
    }
    defer pool.Close()

    conn, err := pool.Acquire(ctx)
    if err != nil {
        log.Fatal(err)
    }
    defer conn.Release()

    migrator, err := migrate.NewMigrator(ctx, conn.Conn(), "schema_version")
    if err != nil {
        log.Fatal(err)
    }

    if err := migrator.LoadMigrations("./migrations"); err != nil {
        log.Fatal(err)
    }

    if err := migrator.Migrate(ctx); err != nil {
        log.Fatal(err)
    }
}
```

## Workflow

### Development Workflow
```bash
# 1. Create migration
tern new add_user_avatar

# 2. Edit migration file
# Edit migrations/006_add_user_avatar.sql

# 3. Apply migration
tern migrate

# 4. Generate sqlc code
sqlc generate

# 5. Update application code
# Implement new features
```

### Production Deployment
```bash
# In deployment script
tern migrate -c $DATABASE_URL

# Or with version lock
tern migrate --destination 010 -c $DATABASE_URL
```

## Common Patterns

### Soft Delete
```sql
-- migrate:up
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP WITH TIME ZONE;

CREATE INDEX idx_users_deleted_at ON users(deleted_at);

-- migrate:down
DROP INDEX IF EXISTS idx_users_deleted_at;
ALTER TABLE users DROP COLUMN deleted_at;
```

### Audit Table
```sql
-- migrate:up
CREATE TABLE users_audit (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    action VARCHAR(50) NOT NULL,
    old_data JSONB,
    new_data JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_users_audit_user_id ON users_audit(user_id);

-- migrate:down
DROP TABLE users_audit;
```

### Enum Types
```sql
-- migrate:up
CREATE TYPE user_status AS ENUM ('active', 'inactive', 'suspended');

ALTER TABLE users ALTER COLUMN status TYPE user_status USING status::user_status;

-- migrate:down
ALTER TABLE users ALTER COLUMN status TYPE VARCHAR(50);
DROP TYPE IF EXISTS user_status;
```

## Creating Migrations from DBML

### What is DBML?
DBML (Database Markup Language) is a simple, human-readable language for defining database schemas. AI can convert DBML definitions into tern migration files automatically.

### DBML Syntax Overview
```dbml
// Table definition
Table users {
  id bigserial [pk]
  name varchar(255) [not null]
  email varchar(255) [unique, not null]
  status varchar(50) [default: 'active']
  created_at timestamp with time zone [default: `now()`]
  updated_at timestamp with time zone [default: `now()`]

  indexes {
    email [unique]
    status
  }
}

// Table with foreign key
Table posts {
  id bigserial [pk]
  user_id bigint [ref: > users.id, not null]
  title varchar(255) [not null]
  content text
  status varchar(50) [default: 'draft']
  created_at timestamp with time zone [default: `now()`]

  indexes {
    user_id
    status
  }
}

// Enum type
Enum user_status {
  active
  inactive
  suspended
}
```

### DBML to SQL Conversion Rules

#### Data Type Mapping
| DBML Type | PostgreSQL Type |
|-----------|-----------------|
| `int` | `INTEGER` |
| `bigint` | `BIGINT` |
| `bigserial` | `BIGSERIAL` |
| `serial` | `SERIAL` |
| `varchar(n)` | `VARCHAR(n)` |
| `text` | `TEXT` |
| `boolean` | `BOOLEAN` |
| `timestamp` | `TIMESTAMP` |
| `timestamp with time zone` | `TIMESTAMP WITH TIME ZONE` |
| `date` | `DATE` |
| `decimal(p,s)` | `DECIMAL(p,s)` |
| `numeric(p,s)` | `NUMERIC(p,s)` |
| `jsonb` | `JSONB` |
| `json` | `JSON` |
| `uuid` | `UUID` |

#### Column Constraints Mapping
| DBML Syntax | PostgreSQL Syntax |
|-------------|-------------------|
| `[pk]` | `PRIMARY KEY` |
| `[not null]` | `NOT NULL` |
| `[unique]` | `UNIQUE` |
| `[default: 'value']` | `DEFAULT 'value'` |
| `[default: \`now()\`]` | `DEFAULT NOW()` |
| `[ref: > table.column]` | `REFERENCES table(column)` |

### AI Workflow: DBML to Tern Migration

#### Step 1: Receive DBML Definition
User provides DBML schema definition for the table.

#### Step 2: Create Migration File
```bash
# Source tern configuration
source ./tern_source.sh

# Create new migration file
tern new create_{table_name}_table
```

#### Step 3: Convert DBML to SQL
AI converts the DBML definition to PostgreSQL SQL and writes to the migration file.

#### Step 4: Apply Migration
```bash
tern migrate
```

### Example: Complete DBML to Migration

#### Input DBML
```dbml
Table products {
  id bigserial [pk]
  name varchar(255) [not null]
  description text
  price decimal(10,2) [not null]
  category_id bigint [ref: > categories.id, not null]
  status product_status [default: 'draft']
  created_at timestamp with time zone [default: `now()`]
  updated_at timestamp with time zone [default: `now()`]

  indexes {
    name
    category_id
    status
    created_at
  }
}

Enum product_status {
  draft
  published
  archived
}
```

#### Generated Migration SQL
```sql
-- 001_create_products_table.sql

-- migrate:up
CREATE TYPE product_status AS ENUM ('draft', 'published', 'archived');

CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    category_id BIGINT NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    status product_status DEFAULT 'draft',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_products_name ON products(name);
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_products_created_at ON products(created_at);

-- migrate:down
DROP INDEX IF EXISTS idx_products_created_at;
DROP INDEX IF EXISTS idx_products_status;
DROP INDEX IF EXISTS idx_products_category_id;
DROP INDEX IF EXISTS idx_products_name;
DROP TABLE products;
DROP TYPE IF EXISTS product_status;
```

### Complex DBML Patterns

#### Many-to-Many Junction Table
```dbml
// DBML Input
Table users {
  id bigserial [pk]
  email varchar(255) [unique, not null]
}

Table roles {
  id bigserial [pk]
  name varchar(100) [unique, not null]
}

Table user_roles {
  user_id bigint [ref: > users.id, not null]
  role_id bigint [ref: > roles.id, not null]

  indexes {
    (user_id, role_id) [unique]
  }
}
```

#### Generated SQL for Junction Table
```sql
-- 003_create_user_roles_table.sql

-- migrate:up
CREATE TABLE user_roles (
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id BIGINT NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    CONSTRAINT pk_user_roles PRIMARY KEY (user_id, role_id)
);

CREATE INDEX idx_user_roles_role_id ON user_roles(role_id);

-- migrate:down
DROP TABLE user_roles;
```

#### Composite Index
```dbml
Table orders {
  id bigserial [pk]
  user_id bigint [ref: > users.id, not null]
  status varchar(50) [not null]
  created_at timestamp with time zone [default: `now()`]

  indexes {
    (user_id, status)
    (status, created_at)
  }
}
```

#### Generated SQL for Composite Index
```sql
-- migrate:up
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_orders_status_created ON orders(status, created_at);

-- migrate:down
DROP TABLE orders;
```

### DBML Conversion Checklist for AI

When converting DBML to tern migration, AI must:

1. **Create enum types first** - Before table creation
2. **Handle foreign key references** - Ensure referenced tables exist or create in correct order
3. **Generate proper indexes** - Including composite and unique indexes
4. **Add proper down migration** - Drop in reverse order (indexes -> table -> enums)
5. **Use tern new command** - Never create migration files manually
6. **Follow naming conventions** - `{number}_{action}_{description}.sql`

### DBML File Processing

If user provides a `.dbml` file, AI can process entire schema:

```bash
# User provides schema.dbml
# AI reads the file and creates migrations for each table

# Process order:
# 1. Enum types first
# 2. Base tables (no dependencies)
# 3. Tables with foreign keys
# 4. Junction tables last
```

### Integration with Development Workflow

```bash
# 1. User defines schema in DBML
# 2. AI creates tern migrations from DBML
source ./tern_source.sh
tern new create_users_table
# AI writes converted SQL to migration file

# 3. Apply migrations
tern migrate

# 4. Generate sqlc code
sqlc generate

# 5. Implement application logic
```

## Related Skills
- golang (language)
- fiber (web framework)
- sqlc (database queries)

## Resources
- [Tern GitHub](https://github.com/jackc/tern)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Migration Best Practices](https://github.com/jackc/tern#best-practices)
