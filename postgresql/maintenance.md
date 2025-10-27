# PostgreSQL Maintenance Guide

Essential maintenance tasks for keeping PostgreSQL healthy, performant, and reliable.

---

## Table of Contents

- [Routine Maintenance](#routine-maintenance)
- [Vacuum and Analyze](#vacuum-and-analyze)
- [Reindexing](#reindexing)
- [Disk Space Management](#disk-space-management)
- [Connection Management](#connection-management)
- [Updates and Upgrades](#updates-and-upgrades)
- [Health Checks](#health-checks)

---

## Routine Maintenance

### Daily Tasks

**1. Monitor Database Size:**
```sql
-- Check all database sizes
SELECT 
    datname AS database_name,
    pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;

-- Check specific database
SELECT pg_size_pretty(pg_database_size('ngbb_db')) AS database_size;
```

**2. Monitor Active Connections:**
```sql
-- Count active connections
SELECT count(*) AS active_connections
FROM pg_stat_activity
WHERE state = 'active';

-- View all connections with details
SELECT 
    pid,
    usename,
    application_name,
    client_addr,
    state,
    query_start,
    state_change,
    query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;
```

**3. Check for Long-Running Queries:**
```sql
-- Find queries running longer than 5 minutes
SELECT 
    pid,
    now() - pg_stat_activity.query_start AS duration,
    query,
    state,
    usename
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes'
AND state != 'idle'
ORDER BY duration DESC;
```

### Weekly Tasks

**1. Analyze Tables:**
```sql
-- Analyze all tables in database
ANALYZE;

-- Analyze specific table
ANALYZE table_name;

-- Verbose output
ANALYZE VERBOSE table_name;
```

**2. Check Table Bloat:**
```sql
-- Check table bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - pg_relation_size(schemaname||'.'||tablename)) AS index_size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;
```

**3. Review Log Files:**
```bash
# Check PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-18-main.log

# Search for errors
sudo grep ERROR /var/log/postgresql/postgresql-18-main.log

# Check for slow queries
sudo grep "duration:" /var/log/postgresql/postgresql-18-main.log | sort -n
```

### Monthly Tasks

**1. Full Vacuum:**
```sql
-- Vacuum all tables
VACUUM FULL;

-- Vacuum specific table
VACUUM FULL table_name;

-- Note: VACUUM FULL requires exclusive lock and can take significant time
```

**2. Reindex Database:**
```sql
-- Reindex entire database (requires exclusive lock)
REINDEX DATABASE ngbb_db;

-- Reindex concurrently (PostgreSQL 12+, no lock)
REINDEX INDEX CONCURRENTLY index_name;
```

**3. Review and Archive Old Logs:**
```bash
# Archive logs older than 30 days
find /var/log/postgresql/ -name "*.log" -mtime +30 -exec gzip {} \;

# Delete archived logs older than 90 days
find /var/log/postgresql/ -name "*.log.gz" -mtime +90 -delete
```

---

## Vacuum and Analyze

### Understanding Vacuum

VACUUM reclaims storage by removing dead tuples (deleted or obsoleted rows) and prevents transaction ID wraparound.

### Autovacuum Configuration

**Check autovacuum settings:**
```sql
SHOW autovacuum;
SHOW autovacuum_naptime;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_analyze_threshold;
```

**Configure autovacuum in postgresql.conf:**
```conf
# Enable autovacuum (on by default)
autovacuum = on

# Time between autovacuum runs
autovacuum_naptime = 1min

# Number of tuple updates/deletes before vacuum
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50

# Fraction of table size for vacuum/analyze
autovacuum_vacuum_scale_factor = 0.2
autovacuum_analyze_scale_factor = 0.1

# Maximum autovacuum workers
autovacuum_max_workers = 3

# Cost-based vacuum delay
autovacuum_vacuum_cost_delay = 2ms
autovacuum_vacuum_cost_limit = 200
```

### Manual Vacuum Operations

**Basic Vacuum:**
```sql
-- Vacuum single table
VACUUM table_name;

-- Vacuum with analyze
VACUUM ANALYZE table_name;

-- Vacuum entire database
VACUUM;
```

**Vacuum Full (Reclaim Space):**
```sql
-- Full vacuum with rewrite
VACUUM FULL table_name;

-- Warning: Requires exclusive lock, can take hours on large tables
```

**Verbose Vacuum:**
```sql
-- See detailed vacuum information
VACUUM VERBOSE table_name;
```

### Monitoring Vacuum Activity

```sql
-- Check when tables were last vacuumed
SELECT 
    schemaname,
    tablename,
    last_vacuum,
    last_autovacuum,
    vacuum_count,
    autovacuum_count,
    n_dead_tup,
    n_live_tup
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Check currently running vacuum operations
SELECT 
    pid,
    query,
    query_start,
    now() - query_start AS duration
FROM pg_stat_activity
WHERE query LIKE '%VACUUM%';
```

---

## Reindexing

### When to Reindex

- Index bloat has occurred
- After major data changes
- Performance degradation in index scans
- Regular maintenance (monthly/quarterly)

### Reindex Operations

**Reindex Table:**
```sql
-- Reindex all indexes on a table
REINDEX TABLE table_name;

-- Reindex concurrently (no exclusive lock)
REINDEX TABLE CONCURRENTLY table_name;
```

**Reindex Specific Index:**
```sql
-- Reindex single index
REINDEX INDEX index_name;

-- Reindex concurrently
REINDEX INDEX CONCURRENTLY index_name;
```

**Reindex Database:**
```sql
-- Reindex entire database
REINDEX DATABASE ngbb_db;

-- Note: Cannot be done concurrently at database level
```

**Reindex Schema:**
```sql
-- Reindex all indexes in schema
REINDEX SCHEMA public;
```

### Check Index Bloat

```sql
-- Identify bloated indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
JOIN pg_index ON pg_stat_user_indexes.indexrelid = pg_index.indexrelid
ORDER BY pg_relation_size(indexrelid) DESC
LIMIT 20;
```

---

## Disk Space Management

### Monitor Disk Usage

**System Level:**
```bash
# Check available disk space
df -h

# Check PostgreSQL data directory size
du -sh /var/lib/postgresql/18/main/

# Check individual database sizes
du -sh /var/lib/postgresql/18/main/base/*
```

**Database Level:**
```sql
-- Database sizes
SELECT 
    datname,
    pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;

-- Table sizes with indexes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size,
    pg_size_pretty(pg_indexes_size(schemaname||'.'||tablename)) AS indexes_size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;
```

### Clean Up Space

**Identify Large Objects:**
```sql
-- Find largest tables
SELECT 
    schemaname || '.' || tablename AS table_full_name,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size,
    pg_total_relation_size(schemaname||'.'||tablename) AS size_bytes
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 10;
```

**Clean Up Temporary Files:**
```bash
# Remove old temporary files
sudo find /var/lib/postgresql/18/main/base/pgsql_tmp/ -type f -mtime +1 -delete
```

**Remove Old WAL Files:**
```bash
# Check WAL directory size
du -sh /var/lib/postgresql/18/main/pg_wal/

# PostgreSQL automatically manages WAL files based on configuration
# Check settings:
```
```sql
SHOW wal_keep_size;
SHOW max_wal_size;
```

**Archive Old Data:**
```sql
-- Create archive table
CREATE TABLE orders_archive (LIKE orders INCLUDING ALL);

-- Move old data to archive
INSERT INTO orders_archive 
SELECT * FROM orders WHERE order_date < '2020-01-01';

-- Delete old data
DELETE FROM orders WHERE order_date < '2020-01-01';

-- Vacuum to reclaim space
VACUUM FULL orders;
```

---

## Connection Management

### Monitor Connections

```sql
-- Current connections by database
SELECT 
    datname,
    count(*) AS connections
FROM pg_stat_activity
GROUP BY datname
ORDER BY connections DESC;

-- Connections by user
SELECT 
    usename,
    count(*) AS connections
FROM pg_stat_activity
GROUP BY usename
ORDER BY connections DESC;

-- Connection states
SELECT 
    state,
    count(*) AS count
FROM pg_stat_activity
GROUP BY state;
```

### Manage Connections

**Kill Idle Connections:**
```sql
-- Find idle connections older than 1 hour
SELECT 
    pid,
    usename,
    state,
    state_change,
    query
FROM pg_stat_activity
WHERE state = 'idle'
AND state_change < current_timestamp - interval '1 hour';

-- Terminate idle connections
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
AND state_change < current_timestamp - interval '1 hour'
AND pid != pg_backend_pid();
```

**Cancel Long-Running Query:**
```sql
-- Cancel a query (graceful)
SELECT pg_cancel_backend(pid);

-- Terminate connection (forceful)
SELECT pg_terminate_backend(pid);
```

**Set Connection Limits:**
```sql
-- Set database connection limit
ALTER DATABASE ngbb_db CONNECTION LIMIT 100;

-- Set user connection limit
ALTER USER ngbb_user CONNECTION LIMIT 25;

-- View current limits
SELECT 
    datname,
    datconnlimit
FROM pg_database
WHERE datname = 'ngbb_db';
```

### Connection Pooling with PgBouncer

For better connection management, consider using PgBouncer:

```bash
# Install PgBouncer
sudo apt install pgbouncer

# Configure /etc/pgbouncer/pgbouncer.ini
[databases]
ngbb_db = host=127.0.0.1 port=5432 dbname=ngbb_db

[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25

# Start PgBouncer
sudo systemctl start pgbouncer
sudo systemctl enable pgbouncer
```

---

## Updates and Upgrades

### Minor Version Updates

**Native Installation:**
```bash
# Update package list
sudo apt update

# Upgrade PostgreSQL
sudo apt upgrade postgresql-18 postgresql-18-postgis-3

# Restart PostgreSQL
sudo systemctl restart postgresql

# Verify version
psql --version
```

**Docker Installation:**
```bash
# Pull latest patch version
docker pull postgis/postgis:18-master

# Stop container
docker stop postgresql-postgis

# Remove container (data persists in volume)
docker rm postgresql-postgis

# Recreate with new image
docker run -d \
  --name postgresql-postgis \
  -e POSTGRES_PASSWORD=your_password \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  --restart unless-stopped \
  postgis/postgis:18-master

# Verify
docker logs postgresql-postgis
```

### Major Version Upgrades

**Using pg_upgrade:**
```bash
# Install new PostgreSQL version
sudo apt install postgresql-19 postgresql-19-postgis-3

# Stop both versions
sudo systemctl stop postgresql

# Initialize new cluster
sudo -u postgres /usr/lib/postgresql/19/bin/initdb -D /var/lib/postgresql/19/main

# Run pg_upgrade
sudo -u postgres /usr/lib/postgresql/19/bin/pg_upgrade \
  -b /usr/lib/postgresql/18/bin \
  -B /usr/lib/postgresql/19/bin \
  -d /var/lib/postgresql/18/main \
  -D /var/lib/postgresql/19/main

# Start new version
sudo systemctl start postgresql@19-main

# Analyze new cluster
sudo -u postgres /usr/lib/postgresql/19/bin/vacuumdb --all --analyze-in-stages
```

### Extension Updates

```sql
-- Check installed extensions
\dx

-- Update extension to latest version
ALTER EXTENSION postgis UPDATE;
ALTER EXTENSION postgis_topology UPDATE;

-- Check extension versions
SELECT * FROM pg_available_extensions WHERE name LIKE 'postgis%';
```

---

## Health Checks

### Automated Health Check Script

Create `/opt/scripts/postgres_health_check.sh`:

```bash
#!/bin/bash
#############################################
# PostgreSQL Health Check Script
#############################################

DB_HOST="localhost"
DB_USER="postgres"
DB_NAME="ngbb_db"
LOG_FILE="/var/log/postgres_health.log"

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

# Check if PostgreSQL is running
if ! pg_isready -h $DB_HOST -U $DB_USER > /dev/null 2>&1; then
    log_message "ERROR: PostgreSQL is not responding"
    exit 1
fi

log_message "PostgreSQL is running"

# Check connection count
CONNECTIONS=$(psql -h $DB_HOST -U $DB_USER -t -c "SELECT count(*) FROM pg_stat_activity;")
MAX_CONNECTIONS=$(psql -h $DB_HOST -U $DB_USER -t -c "SHOW max_connections;")
CONN_PERCENT=$((CONNECTIONS * 100 / MAX_CONNECTIONS))

log_message "Connections: $CONNECTIONS / $MAX_CONNECTIONS ($CONN_PERCENT%)"

if [ $CONN_PERCENT -gt 80 ]; then
    log_message "WARNING: Connection usage above 80%"
fi

# Check database size
DB_SIZE=$(psql -h $DB_HOST -U $DB_USER -t -c "SELECT pg_size_pretty(pg_database_size('$DB_NAME'));")
log_message "Database size: $DB_SIZE"

# Check for long-running queries
LONG_QUERIES=$(psql -h $DB_HOST -U $DB_USER -t -c "SELECT count(*) FROM pg_stat_activity WHERE state != 'idle' AND (now() - query_start) > interval '10 minutes';")

if [ $LONG_QUERIES -gt 0 ]; then
    log_message "WARNING: $LONG_QUERIES long-running queries detected"
fi

# Check replication lag (if replica)
# IS_REPLICA=$(psql -h $DB_HOST -U $DB_USER -t -c "SELECT pg_is_in_recovery();")
# if [ "$IS_REPLICA" = " t" ]; then
#     LAG=$(psql -h $DB_HOST -U $DB_USER -t -c "SELECT EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp()));")
#     log_message "Replication lag: ${LAG}s"
# fi

log_message "Health check completed"
```

Make executable and schedule:
```bash
sudo chmod +x /opt/scripts/postgres_health_check.sh

# Run every 15 minutes
crontab -e
*/15 * * * * /opt/scripts/postgres_health_check.sh
```

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

