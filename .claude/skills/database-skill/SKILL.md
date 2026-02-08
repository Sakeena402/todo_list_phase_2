---
name: database-skill
description: Handle database operations including table creation, schema design, and migrations for SQL databases like PostgreSQL.
---

# Database Skill

## Instructions

1. **Schema Design**
   - Plan tables, columns, and relationships
   - Define primary keys, foreign keys, and constraints
   - Normalize data to avoid redundancy

2. **Table Creation**
   - Generate SQL statements or ORM models (SQLModel / SQLAlchemy)
   - Ensure data types match requirements
   - Include indexes for performance-critical columns

3. **Migrations**
   - Create migration scripts for schema changes
   - Apply migrations safely without data loss
   - Track versioning for database evolution

## Best Practices
- Keep schema consistent and well-documented
- Apply constraints and validations at database level
- Use meaningful table and column names
- Test migrations in a development environment before production
- Optimize queries using indexes and relationships

## Example Usage
```python
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    email: str
    hashed_password: str

# Migration example (Alembic)
# alembic revision --autogenerate -m "Create user table"
# alembic upgrade head
