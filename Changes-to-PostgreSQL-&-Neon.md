**This page is WIP**

## PostgreSQL
+ Create hooks for collecting read/write sets. The implementations are empty by default. Loading the `remotexact` library installs the actual implementations. 

+ Create new column `relregion` in the `pg_class` table to specify the region of a relation.

## Neon
+ Postgres config `wal_level` is set to `logical`.