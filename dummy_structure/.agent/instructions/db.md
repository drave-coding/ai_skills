# Database Instructions

## Engine
- <Postgres/MySQL/Mongo/etc. and version>

## Schema location
- Models/schema: <path>
- Migrations: <path>

## Rules
- Every schema change goes through a migration. Never edit the DB by hand.
- Migrations must be reversible where the tool supports it.
- Check existing tables/collections and columns before adding new ones. Extend before creating.
- Naming: <table/column naming convention>
- Indexes: add for columns used in filters, joins, and sorting. Justify each in the migration.

## Current entities
<!-- Maintained by /sync: short list of tables/collections and relationships -->
| Entity | Purpose | Key relations |
|---|---|---|
| | | |

## Running migrations
- `<command>`