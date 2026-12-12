# 0003: Database access layer and migrations

## Status
Accepted 2026-12-11

## Context
JobScout stores job postings, extraction results, labels and (in Phase 2) embeddings in PostgreSQL. Constraints:
- Ingestion is built on upserts: insert a posting, or update it when the same source + source_job_id already exists and its content hash changed.
- Phase 2 adds pgvector columns for embeddings and similarity search.
- The schema will change often while I learn, so table changes must be versioned and repeatable on every machine (local, CI, AWS).
- I already know JPA/Hibernate and Flyway from SaveMySeat, and I'm strong in SQL.
- The tooling should be what Python teams actually use.

## Options considered
SQLAlchemy 2 + Alembic - the standard Python data stack, like Hibernate + Flyway. Has a built-in Postgres upsert helper, and pgvector's Python library supports it. Downsides: steep learning curve, two styles (ORM and Core), and Alembic's auto-generated migrations need to be read before applying.

psycopg 3 with raw SQL + SQL-file migrations - like JdbcTemplate + Flyway SQL files. Full control, uses my SQL strength, no hidden behavior. Downsides: hand-written row mapping, more repetitive code as the schema grows, and I'd wire up the migration tool myself. Signals less familiarity with standard Python tools.

SQLModel + Alembic - a thin layer over SQLAlchemy where one class is both the table and the Pydantic model. Less code, but younger and smaller, and upserts and pgvector still require dropping down to SQLAlchemy, so I'd learn both anyway.

## Decision
SQLAlchemy 2 + Alembic. Use ORM models to define tables, and SQLAlchemy Core (close to JdbcTemplate) for upserts and performance-sensitive queries, so I still see and control the actual SQL.

## Consequences
I gain the industry-standard stack, a built-in Postgres upsert, pgvector support, and versioned migrations that run the same everywhere. My Hibernate and Flyway experience transfers directly.

I accept a steeper learning curve and the same "hidden queries" risk as Hibernate, such as the N+1 problem. To guard against it, I'll turn on SQL logging while developing, load related data explicitly instead of relying on lazy loading, and use Core for bulk work like ingestion.

Alembic's auto-generated migrations can miss changes (for example renames or custom types like pgvector's vector), so I'll review every generated migration before applying it.

Switching later is moderate work: queries are written in SQLAlchemy's style, but the database itself stays plain PostgreSQL.
