# PostgreSQL Partitioned Index Audit, Cleanup & Tuning Toolkit

A complete runbook of SQL scripts for diagnosing invalid/unattached partitioned indexes, eliminating duplicate or wasteful indexes, reclaiming disk space, generating clean rebuild scripts, and monitoring `CREATE INDEX` progress—especially on low-RAM environments.

---

## Quick Reference & Golden Rules

1. **Never use `ON ONLY` when rebuilding partitioned indexes:**
   - **Correct:** `CREATE INDEX idx_name ON schema.table (...);` — builds the parent index *and* automatically creates and attaches all child partition indexes.
   - **Broken:** `CREATE INDEX idx_name ON ONLY schema.table (...);` — creates an invalid parent shell with `0` attached child indexes (common artifact of SQL Server-to-PostgreSQL migrations).
2. **`USING btree` is optional:** It only specifies the index type (B-tree is the default). It does *not* control child partition creation.
3. **Dropping `UNIQUE` constraint-backed indexes (`uc_...`, `uq_...`):**
   - If `DROP INDEX` fails with SQL state `2BP01`, drop the constraint instead:
     `ALTER TABLE schema.table DROP CONSTRAINT constraint_name;`
4. **Always size `maintenance_work_mem` to your server's physical RAM, not your database size.** Always include units (e.g., `'512MB'`, not `512`).

---

## 1. Full Health Audit (OK vs. Duplicate Waste vs. Broken)

Categorizes every partitioned parent index across user schemas into `OK - Intact`, `WASTE` (invalid duplicate of an existing valid index), or `BROKEN` (missing child indexes), and generates a `DROP INDEX` statement for `WASTE` rows.

```sql
WITH parent_indexes AS (
    SELECT
        ns.nspname AS schema_name,
        tbl.oid AS table_oid,
        tbl.relname AS table_name,
        idx.oid AS index_oid,
        idx.relname AS index_name,
        pi.indisvalid AS is_valid,
        pi.indisprimary AS is_primary_key,
        pi.indisunique AS is_unique,
        regexp_replace(
            pg_get_indexdef(idx.oid),
            '^CREATE (UNIQUE )?INDEX .*? ON (ONLY )?.*? ',
            ''
        ) AS norm_def,
        (
            SELECT COUNT(*)
            FROM pg_inherits inh
            WHERE inh.inhparent = tbl.oid
        ) AS total_partitions,
        (
            SELECT COUNT(*)
            FROM pg_inherits inh
            WHERE inh.inhparent = idx.oid
        ) AS attached_child_indexes
    FROM pg_index pi
    JOIN pg_class idx ON idx.oid = pi.indexrelid
    JOIN pg_class tbl ON tbl.oid = pi.indrelid
    JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
    WHERE tbl.relkind = 'p'
      AND idx.relkind = 'I'
      AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
),
valid_copies AS (
    SELECT DISTINCT
        table_oid,
        norm_def,
        is_unique,
        FIRST_VALUE(index_name) OVER (
            PARTITION BY table_oid, norm_def, is_unique
            ORDER BY is_primary_key DESC, index_name
        ) AS valid_index_name
    FROM parent_indexes
    WHERE is_valid = true
)
SELECT
    p.schema_name,
    p.table_name,
    p.index_name,
    p.is_primary_key,
    p.is_valid,
    p.total_partitions,
    p.attached_child_indexes,
    CASE
        WHEN p.is_valid = true AND p.total_partitions = p.attached_child_indexes
            THEN 'OK - Intact'
        WHEN p.is_valid = false AND v.valid_index_name IS NOT NULL
            THEN 'WASTE (Duplicate of ' || v.valid_index_name || ') - Safe to DROP'
        WHEN p.is_valid = false AND v.valid_index_name IS NULL
            THEN 'BROKEN - Missing child indexes (needs fix)'
        ELSE 'CHECK - Count mismatch'
    END AS status,
    CASE
        WHEN p.is_valid = false AND v.valid_index_name IS NOT NULL
            THEN 'DROP INDEX ' || quote_ident(p.schema_name) || '.' || quote_ident(p.index_name) || ';'
        ELSE NULL
    END AS suggested_action
FROM parent_indexes p
LEFT JOIN valid_copies v
  ON v.table_oid = p.table_oid
 AND v.norm_def = p.norm_def
 AND v.is_unique = p.is_unique
ORDER BY
    CASE
        WHEN p.is_valid = false AND v.valid_index_name IS NOT NULL THEN 1
        WHEN p.is_valid = false AND v.valid_index_name IS NULL THEN 2
        ELSE 3
    END,
    p.schema_name,
    p.table_name,
    p.index_name;
```

---

## 2. Diagnose Broken / Missing Child Index Attachments

### 2a. Detailed reason why each invalid index is broken
```sql
WITH ParentIndexes AS (
    SELECT
        ns.nspname AS schema_name,
        tbl.oid AS table_oid,
        tbl.relname AS parent_table,
        idx.oid AS index_oid,
        idx.relname AS parent_index,
        pi.indisvalid,
        pi.indisready,
        pg_get_indexdef(idx.oid) AS index_definition
    FROM pg_index pi
    JOIN pg_class idx ON idx.oid = pi.indexrelid
    JOIN pg_class tbl ON tbl.oid = pi.indrelid
    JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
    WHERE tbl.relkind = 'p'
      AND idx.relkind = 'I'
      AND pi.indisvalid = false
      AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
),
IndexStatus AS (
    SELECT
        p.*,
        (SELECT COUNT(*) FROM pg_inherits inh WHERE inh.inhparent = p.table_oid) AS total_child_partitions,
        (SELECT COUNT(*) FROM pg_inherits inh WHERE inh.inhparent = p.index_oid) AS attached_child_indexes
    FROM ParentIndexes p
)
SELECT
    schema_name,
    parent_table,
    parent_index,
    indisvalid AS is_valid,
    indisready AS is_ready,
    total_child_partitions,
    attached_child_indexes,
    total_child_partitions - attached_child_indexes AS missing_index_attachments,
    CASE
        WHEN total_child_partitions > attached_child_indexes
            THEN 'Invalid: ' || (total_child_partitions - attached_child_indexes)::text ||
                 ' child partition(s) do not have an index attached to this parent index. ' ||
                 'The physical indexes may be missing or may exist but are not attached.'
        WHEN total_child_partitions = attached_child_indexes
            THEN 'Invalid: All direct child index attachments exist. Check child index validity, ' ||
                 'nested partitions, and index creation/attachment status.'
        ELSE 'Invalid: Unexpected attachment count. Further investigation required.'
    END AS invalid_reason
FROM IndexStatus
ORDER BY missing_index_attachments DESC, schema_name, parent_table, parent_index;
```

### 2b. Quick list of invalid indexes and their DDL
```sql
SELECT
    ns.nspname AS schema_name,
    tbl.relname AS table_name,
    idx.relname AS broken_index_name,
    pg_get_indexdef(idx.oid) || ';' AS index_definition
FROM pg_index pi
JOIN pg_class idx ON idx.oid = pi.indexrelid
JOIN pg_class tbl ON tbl.oid = pi.indrelid
JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
WHERE tbl.relkind = 'p'
  AND idx.relkind = 'I'
  AND pi.indisvalid = false
  AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
ORDER BY ns.nspname, tbl.relname, idx.relname;
```

---

## 3. Generate `DROP` & `CREATE` Scripts for Broken Indexes

### 3a. Generate both Step 1 (`DROP`) and Step 2 (`CREATE` without `ONLY`)
```sql
SELECT
    format('DROP INDEX %I.%I;', ns.nspname, idx.relname) AS step1_drop_sql,
    replace(pg_get_indexdef(idx.oid), ' ON ONLY ', ' ON ') || ';' AS step2_create_sql
FROM pg_index pi
JOIN pg_class idx ON idx.oid = pi.indexrelid
JOIN pg_class tbl ON tbl.oid = pi.indrelid
JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
WHERE tbl.relkind = 'p'
  AND idx.relkind = 'I'
  AND pi.indisvalid = false
  AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
ORDER BY ns.nspname, tbl.relname, idx.relname;
```

### 3b. Generate `DROP INDEX` only for invalid indexes
```sql
SELECT
    'DROP INDEX ' || quote_ident(ns.nspname) || '.' || quote_ident(idx.relname) || ';' AS drop_sql
FROM pg_index pi
JOIN pg_class idx ON idx.oid = pi.indexrelid
JOIN pg_class tbl ON tbl.oid = pi.indrelid
JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
WHERE tbl.relkind = 'p'
  AND idx.relkind = 'I'
  AND pi.indisvalid = false
  AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
ORDER BY ns.nspname, tbl.relname, idx.relname;
```

---

## 4. Find Duplicate Valid Indexes (and Disk Space Wasted)

### 4a. Duplicate valid indexes with total size across all child partitions
Use this to prioritize which duplicate indexes will reclaim the most disk space first.

```sql
WITH parent_indexes AS (
    SELECT
        ns.nspname AS schema_name,
        tbl.oid AS table_oid,
        tbl.relname AS table_name,
        idx.oid AS index_oid,
        idx.relname AS index_name,
        pi.indisprimary AS is_primary_key,
        pi.indisunique AS is_unique,
        regexp_replace(
            pg_get_indexdef(idx.oid),
            '^CREATE (UNIQUE )?INDEX .*? ON (ONLY )?.*? ',
            ''
        ) AS norm_def,
        COALESCE((
            SELECT SUM(pg_relation_size(inh.inhrelid))
            FROM pg_inherits inh
            WHERE inh.inhparent = idx.oid
        ), 0) AS total_size_bytes
    FROM pg_index pi
    JOIN pg_class idx ON idx.oid = pi.indexrelid
    JOIN pg_class tbl ON tbl.oid = pi.indrelid
    JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
    WHERE tbl.relkind = 'p'
      AND idx.relkind = 'I'
      AND pi.indisvalid = true
      AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
),
ranked AS (
    SELECT
        *,
        COUNT(*) OVER (PARTITION BY table_oid, norm_def, is_unique) AS dup_count,
        ROW_NUMBER() OVER (
            PARTITION BY table_oid, norm_def, is_unique
            ORDER BY is_primary_key DESC, index_name
        ) AS rn
    FROM parent_indexes
)
SELECT
    schema_name,
    table_name,
    index_name,
    is_primary_key,
    pg_size_pretty(total_size_bytes) AS index_size,
    CASE
        WHEN rn = 1 THEN 'KEEP'
        ELSE 'DROP INDEX ' || quote_ident(schema_name) || '.' || quote_ident(index_name) || ';'
    END AS action
FROM ranked
WHERE dup_count > 1
ORDER BY total_size_bytes DESC, schema_name, table_name, norm_def, rn;
```

### 4b. Lightweight duplicate check (without size calculation)
```sql
WITH valid_parent_indexes AS (
    SELECT
        ns.nspname AS schema_name,
        tbl.oid AS table_oid,
        tbl.relname AS table_name,
        idx.relname AS index_name,
        pi.indisprimary AS is_primary_key,
        pi.indisunique AS is_unique,
        regexp_replace(
            pg_get_indexdef(idx.oid),
            '^CREATE (UNIQUE )?INDEX .*? ON (ONLY )?.*? ',
            ''
        ) AS norm_def
    FROM pg_index pi
    JOIN pg_class idx ON idx.oid = pi.indexrelid
    JOIN pg_class tbl ON tbl.oid = pi.indrelid
    JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
    WHERE tbl.relkind = 'p'
      AND idx.relkind = 'I'
      AND pi.indisvalid = true
      AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
),
ranked AS (
    SELECT
        *,
        COUNT(*) OVER (PARTITION BY table_oid, norm_def, is_unique) AS dup_count,
        ROW_NUMBER() OVER (
            PARTITION BY table_oid, norm_def, is_unique
            ORDER BY is_primary_key DESC, index_name
        ) AS rn
    FROM valid_parent_indexes
)
SELECT
    schema_name,
    table_name,
    index_name,
    is_primary_key,
    dup_count,
    CASE
        WHEN rn = 1 THEN 'KEEP'
        ELSE 'DROP INDEX ' || quote_ident(schema_name) || '.' || quote_ident(index_name) || ';'
    END AS action
FROM ranked
WHERE dup_count > 1
ORDER BY schema_name, table_name, norm_def, rn;
```

---

## 5. Total Database Size & Largest Partitioned Indexes

Useful for spotting wide `INCLUDE (...)` indexes that overlap on the same leading columns (which exact-duplicate queries won't catch).

```sql
-- Total database size
SELECT pg_size_pretty(pg_database_size(current_database())) AS total_database_size;

-- Top 20 largest partitioned indexes
SELECT
    ns.nspname AS schema_name,
    tbl.relname AS table_name,
    idx.relname AS index_name,
    pg_size_pretty(COALESCE((
        SELECT SUM(pg_relation_size(inh.inhrelid))
        FROM pg_inherits inh
        WHERE inh.inhparent = idx.oid
    ), 0)) AS total_index_size,
    pg_get_indexdef(idx.oid) AS index_definition
FROM pg_index pi
JOIN pg_class idx ON idx.oid = pi.indexrelid
JOIN pg_class tbl ON tbl.oid = pi.indrelid
JOIN pg_namespace ns ON ns.oid = tbl.relnamespace
WHERE tbl.relkind = 'p'
  AND idx.relkind = 'I'
  AND ns.nspname NOT IN ('pg_catalog', 'information_schema', 'adf')
ORDER BY COALESCE((
    SELECT SUM(pg_relation_size(inh.inhrelid))
    FROM pg_inherits inh
    WHERE inh.inhparent = idx.oid
), 0) DESC
LIMIT 20;
```

---

## 6. Session Tuning & Cancel Stuck Builds

### Recommended session settings (2GB RAM test server)
```sql
-- Check current values
SHOW maintenance_work_mem;
SHOW max_parallel_maintenance_workers;

-- Tune for the current session only (safe for 2GB RAM)
SET maintenance_work_mem = '512MB';
SET max_parallel_maintenance_workers = 0;

-- Reset back to defaults when finished
RESET maintenance_work_mem;
RESET max_parallel_maintenance_workers;
```

### Cancel a stuck or unwanted index build
```sql
-- Replace <pid> with the PID from pg_stat_progress_create_index
SELECT pg_cancel_backend(<pid>);
```

---

## 7. Monitor Live `CREATE INDEX` Progress & % Complete

Run this in a **separate** query tab while your index builds are running:

```sql
SELECT
    p.pid,
    a.state,
    now() - a.query_start AS elapsed_time,
    p.phase,
    p.partitions_done || ' / ' || p.partitions_total AS partitions_progress,
    round(100.0 * p.blocks_done / nullif(p.blocks_total, 0), 2) AS blocks_pct_done,
    round(100.0 * p.tuples_done / nullif(p.tuples_total, 0), 2) AS tuples_pct_done,
    left(a.query, 90) AS current_index
FROM pg_stat_progress_create_index p
JOIN pg_stat_activity a ON a.pid = p.pid
WHERE p.datname = current_database();
```

**What the phases mean:**
- `building index: scanning table` — reading the partition's heap blocks (`blocks_pct_done` climbs).
- `building index: sorting live tuples` — sorting index keys in `maintenance_work_mem` (or spilling to temp disk).
- `building index: loading tuples in tree` — final step writing the B-tree index (`tuples_pct_done` climbs).

---

## 8. Post-Build Verification (Single Table)

After rebuilding indexes on a table (e.g., `elogbgentry`), verify every index is valid and attached to all child partitions:

```sql
SELECT
    idx.relname AS index_name,
    pi.indisvalid AS is_valid,
    (SELECT COUNT(*) FROM pg_inherits WHERE inhparent = idx.oid) AS attached_child_indexes,
    pg_get_indexdef(idx.oid) AS index_definition
FROM pg_index pi
JOIN pg_class idx ON idx.oid = pi.indexrelid
JOIN pg_class tbl ON tbl.oid = pi.indrelid
WHERE tbl.relname = 'elogbgentry'
ORDER BY idx.relname;
```