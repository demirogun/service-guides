# PostgreSQL Performance Guide

Comprehensive guide for optimizing PostgreSQL performance, monitoring, and tuning.

---

## Table of Contents

- [Performance Monitoring](#performance-monitoring)
- [Configuration Tuning](#configuration-tuning)
- [Query Optimization](#query-optimization)
- [Index Optimization](#index-optimization)
- [Hardware Considerations](#hardware-considerations)
- [Connection Pooling](#connection-pooling)
- [Advanced Tuning](#advanced-tuning)

---

## Performance Monitoring

### Key Performance Metrics

**1. Cache Hit Ratio**
```sql
-- Should be > 99%
SELECT 
    sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::numeric * 100 AS cache_hit_ratio
FROM pg_statio_user_tables;

-- Index cache hit ratio
SELECT 
    sum(idx_blks_hit) / nullif(sum(idx_blks_hit) + sum(idx_blks_read), 0)::numeric * 100 AS index_cache_hit_ratio
FROM pg_statio_user_indexes;
```

**2. Active Connections**
```sql
-- Connection count by state
SELECT 
    state,
    count(*) AS connections
FROM pg_stat_activity
GROUP BY state
ORDER BY count(*) DESC;

-- Connection usage percentage
SELECT 
    count(*) AS current_connections,
    current_setting('max_connections')::int AS max_connections,
    round((count(*)::numeric / current_setting('max_connections')::numeric) * 100, 2) AS usage_percentage
FROM pg_stat_activity;
```

**3. Query Performance**
```sql
-- Enable pg_stat_statements extension
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Top slow queries
SELECT 
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    max_exec_time,
    stddev_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Most frequently called queries
SELECT 
    query,
    calls,
    total_exec_time,
    mean_exec_time
FROM pg_stat_statements
ORDER BY calls DESC
LIMIT 20;
```

**4. Table Statistics**
```sql
-- Table access patterns
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_tup_ins + n_tup_upd + n_tup_del AS modifications,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;

-- Tables needing indexes (high sequential scans)
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    seq_tup_read / NULLIF(seq_scan, 0) AS avg_tup_per_scan
FROM pg_stat_user_tables
WHERE seq_scan > 0
AND schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY seq_tup_read DESC
LIMIT 20;
```

**5. Index Usage**
```sql
-- Unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
AND schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_relation_size(indexrelid) DESC;

-- Index efficiency
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

### Monitoring Tools

**1. pg_stat_activity - Current Activity**
```sql
-- Active queries with duration
SELECT 
    pid,
    usename,
    application_name,
    client_addr,
    state,
    now() - query_start AS duration,
    query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;
```

**2. Configure Slow Query Logging**
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Log queries taking longer than 100ms
log_min_duration_statement = 100

# Restart to apply
sudo systemctl restart postgresql
```

**3. Real-time Monitoring Script**

Create `/opt/scripts/postgres_monitor.sh`:
```bash
#!/bin/bash

DB_HOST="localhost"
DB_USER="postgres"

echo "=== PostgreSQL Performance Monitor ==="
echo "Timestamp: $(date)"
echo ""

# Connections
echo "=== Connections ==="
psql -h $DB_HOST -U $DB_USER -t -c "
SELECT 
    'Total: ' || count(*) || ' / Max: ' || current_setting('max_connections') as connections
FROM pg_stat_activity;
"

# Cache Hit Ratio
echo ""
echo "=== Cache Hit Ratio ==="
psql -h $DB_HOST -U $DB_USER -t -c "
SELECT 
    round(sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::numeric * 100, 2) || '%' as cache_hit_ratio
FROM pg_statio_user_tables;
"

# Active Queries
echo ""
echo "=== Active Queries ==="
psql -h $DB_HOST -U $DB_USER -c "
SELECT 
    pid,
    usename,
    state,
    now() - query_start AS duration,
    left(query, 80) as query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;
"

# Database Sizes
echo ""
echo "=== Database Sizes ==="
psql -h $DB_HOST -U $DB_USER -c "
SELECT 
    datname,
    pg_size_pretty(pg_database_size(datname)) as size
FROM pg_database
ORDER BY pg_database_size(datname) DESC
LIMIT 10;
"
```

---

## Configuration Tuning

### Memory Configuration

**Recommended Settings Based on Available RAM:**

**For 2GB RAM:**
```conf
shared_buffers = 512MB
effective_cache_size = 1536MB
maintenance_work_mem = 128MB
work_mem = 4MB
```

**For 4GB RAM:**
```conf
shared_buffers = 1GB
effective_cache_size = 3GB
maintenance_work_mem = 256MB
work_mem = 8MB
```

**For 8GB RAM:**
```conf
shared_buffers = 2GB
effective_cache_size = 6GB
maintenance_work_mem = 512MB
work_mem = 16MB
```

**For 16GB+ RAM:**
```conf
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
work_mem = 32MB
```

**Edit postgresql.conf:**
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Apply settings above based on your RAM
# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Checkpoint and WAL Configuration

```conf
# Checkpoint settings
checkpoint_completion_target = 0.9
wal_buffers = 16MB
max_wal_size = 2GB
min_wal_size = 1GB

# WAL compression (PostgreSQL 9.5+)
wal_compression = on

# Synchronous commit (for better performance, with slight risk)
synchronous_commit = off  # Use with caution
```

### Query Planner Configuration

```conf
# Cost-based query planner
random_page_cost = 1.1     # For SSD (default 4.0 for HDD)
effective_io_concurrency = 200  # For SSD (default 1 for HDD)

# Parallel query execution
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_worker_processes = 8

# Enable JIT compilation (PostgreSQL 11+)
jit = on
```

### Autovacuum Tuning

```conf
# Autovacuum configuration
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 10s

# Aggressive autovacuum for busy systems
autovacuum_vacuum_scale_factor = 0.1
autovacuum_analyze_scale_factor = 0.05
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50

# Cost-based delay
autovacuum_vacuum_cost_delay = 2ms
autovacuum_vacuum_cost_limit = 200
```

### Connection Settings

```conf
# Connection limits
max_connections = 100

# Connection pooling settings
superuser_reserved_connections = 3

# Connection timeouts
idle_in_transaction_session_timeout = 30000  # 30 seconds
statement_timeout = 60000  # 60 seconds
```

---

## Query Optimization

### Using EXPLAIN and EXPLAIN ANALYZE

**Basic EXPLAIN:**
```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 123;
```

**EXPLAIN ANALYZE (actually runs query):**
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 123;
```

**Detailed output:**
```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) 
SELECT * FROM orders WHERE customer_id = 123;
```

### Interpreting EXPLAIN Output

**Key things to look for:**

1. **Sequential Scan (Seq Scan)** - May need an index
2. **Index Scan** - Good, using index
3. **Bitmap Heap Scan** - Good for multiple matches
4. **Nested Loop** - Can be slow for large datasets
5. **Hash Join** - Good for large joins
6. **Cost values** - Lower is better

### Common Query Patterns

**1. Add WHERE clause indexes:**
```sql
-- Create index on frequently queried columns
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_created_at ON orders(created_at);
```

**2. Composite indexes for multiple columns:**
```sql
-- For queries with multiple WHERE conditions
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at);
```

**3. Partial indexes:**
```sql
-- Index only active records
CREATE INDEX idx_active_orders ON orders(customer_id) 
WHERE status = 'active';
```

**4. Use LIMIT when appropriate:**
```sql
-- Limit results for pagination
SELECT * FROM orders 
WHERE customer_id = 123 
ORDER BY created_at DESC 
LIMIT 20;
```

**5. Avoid SELECT *:**
```sql
-- Select only needed columns
SELECT id, name, email FROM users WHERE id = 123;
```

**6. Use JOINs instead of subqueries:**
```sql
-- Better performance with JOIN
SELECT u.name, o.total
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed';

-- Instead of subquery
SELECT name, (SELECT SUM(total) FROM orders WHERE user_id = users.id) 
FROM users;
```

**7. Use EXISTS instead of IN for subqueries:**
```sql
-- More efficient
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- Less efficient for large datasets
SELECT * FROM users 
WHERE id IN (SELECT user_id FROM orders);
```

---

## Index Optimization

### Index Types

**1. B-tree Index (Default):**
```sql
CREATE INDEX idx_column ON table_name(column_name);
-- Good for: =, <, >, <=, >=, BETWEEN, ORDER BY
```

**2. Hash Index:**
```sql
CREATE INDEX idx_column_hash ON table_name USING HASH(column_name);
-- Good for: = only
```

**3. GiST Index (for spatial data):**
```sql
CREATE INDEX idx_geom ON locations USING GIST(geom);
-- Good for: PostGIS spatial queries
```

**4. GIN Index (for full-text search):**
```sql
CREATE INDEX idx_content_gin ON articles USING GIN(to_tsvector('english', content));
-- Good for: full-text search, arrays, JSONB
```

**5. BRIN Index (for very large tables):**
```sql
CREATE INDEX idx_created_brin ON logs USING BRIN(created_at);
-- Good for: large tables with natural ordering
```

### Index Maintenance

**Check index bloat:**
```sql
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
    idx_scan AS index_scans
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

**Reindex regularly:**
```sql
-- Reindex table
REINDEX TABLE table_name;

-- Reindex concurrently (no locks)
REINDEX INDEX CONCURRENTLY index_name;
```

**Remove unused indexes:**
```sql
-- Find unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
AND indexrelname NOT LIKE '%_pkey';

-- Drop unused index
DROP INDEX IF EXISTS index_name;
```

---

## Hardware Considerations

### Storage

**SSD vs HDD Configuration:**

**For SSD:**
```conf
random_page_cost = 1.1
effective_io_concurrency = 200
```

**For HDD:**
```conf
random_page_cost = 4.0
effective_io_concurrency = 2
```

### RAM

**Optimal PostgreSQL RAM allocation:**
- **shared_buffers**: 25% of total RAM
- **effective_cache_size**: 50-75% of total RAM
- **work_mem**: (Total RAM - shared_buffers) / (max_connections * 3)

### CPU

**Parallel query settings:**
```conf
# For 4-core CPU
max_parallel_workers_per_gather = 2
max_parallel_workers = 4

# For 8-core CPU
max_parallel_workers_per_gather = 4
max_parallel_workers = 8

# For 16+ core CPU
max_parallel_workers_per_gather = 6
max_parallel_workers = 12
```

---

## Connection Pooling

### Using PgBouncer

**Install PgBouncer:**
```bash
sudo apt install pgbouncer
```

**Configure /etc/pgbouncer/pgbouncer.ini:**
```ini
[databases]
ngbb_db = host=127.0.0.1 port=5432 dbname=ngbb_db

[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

# Pool mode
pool_mode = transaction  # transaction | session | statement

# Connection limits
max_client_conn = 1000
default_pool_size = 25
reserve_pool_size = 5

# Timeouts
server_idle_timeout = 600
server_lifetime = 3600
```

**Create userlist.txt:**
```bash
sudo nano /etc/pgbouncer/userlist.txt
# Add: "username" "md5_hashed_password"
```

**Start PgBouncer:**
```bash
sudo systemctl start pgbouncer
sudo systemctl enable pgbouncer

# Test connection
psql -h 127.0.0.1 -p 6432 -U postgres ngbb_db
```

---

## Advanced Tuning

### Table Partitioning

**Range Partitioning (for time-series data):**
```sql
-- Create partitioned table
CREATE TABLE orders (
    id SERIAL,
    customer_id INT,
    order_date DATE,
    total DECIMAL
) PARTITION BY RANGE (order_date);

-- Create partitions
CREATE TABLE orders_2024_q1 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
```

### Materialized Views

```sql
-- Create materialized view for expensive queries
CREATE MATERIALIZED VIEW sales_summary AS
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total) AS total_sales
FROM orders
GROUP BY customer_id;

-- Create index on materialized view
CREATE INDEX idx_sales_summary_customer ON sales_summary(customer_id);

-- Refresh materialized view
REFRESH MATERIALIZED VIEW sales_summary;

-- Refresh concurrently (requires unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY sales_summary;
```

### Query Result Caching

**Application-level caching with Redis:**
```python
import redis
import psycopg2

cache = redis.Redis()

def get_user(user_id):
    # Try cache first
    cached = cache.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    # Query database
    conn = psycopg2.connect("dbname=ngbb_db")
    cur = conn.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    user = cur.fetchone()
    
    # Cache for 1 hour
    cache.setex(f"user:{user_id}", 3600, json.dumps(user))
    return user
```

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

