# PostgreSQL Troubleshooting Guide

Solutions to common PostgreSQL issues and debugging strategies.

---

## Table of Contents

- [Connection Issues](#connection-issues)
- [Performance Problems](#performance-problems)
- [Data Issues](#data-issues)
- [Disk Space Issues](#disk-space-issues)
- [Replication Problems](#replication-problems)
- [Error Messages](#error-messages)
- [Diagnostic Commands](#diagnostic-commands)

---

## Connection Issues

### Cannot Connect to PostgreSQL

**Symptom:** `psql: error: connection to server at "localhost" failed`

**Solution 1: Check if PostgreSQL is running**
```bash
# Check service status
sudo systemctl status postgresql

# Start if stopped
sudo systemctl start postgresql

# For Docker
docker ps | grep postgresql
docker start postgresql-postgis
```

**Solution 2: Check pg_hba.conf**
```bash
# Edit pg_hba.conf
sudo nano /etc/postgresql/18/main/pg_hba.conf

# Add appropriate entry
host    all             all             0.0.0.0/0               md5

# Restart PostgreSQL
sudo systemctl restart postgresql
```

**Solution 3: Check postgresql.conf listen_addresses**
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Change
listen_addresses = '*'

# Restart
sudo systemctl restart postgresql
```

**Solution 4: Check firewall**
```bash
# Check if port 5432 is open
sudo ufw status
sudo ss -tulpn | grep 5432

# Allow PostgreSQL port
sudo ufw allow 5432/tcp
```

### Connection Limit Reached

**Symptom:** `FATAL: sorry, too many clients already`

**Solution 1: Check current connections**
```sql
SELECT count(*) FROM pg_stat_activity;
SHOW max_connections;
```

**Solution 2: Kill idle connections**
```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
AND state_change < current_timestamp - interval '10 minutes';
```

**Solution 3: Increase max_connections**
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Increase limit
max_connections = 200

# Restart
sudo systemctl restart postgresql
```

**Solution 4: Implement connection pooling**
```bash
# Install PgBouncer
sudo apt install pgbouncer

# Configure and start
sudo nano /etc/pgbouncer/pgbouncer.ini
sudo systemctl start pgbouncer
```

### Password Authentication Failed

**Symptom:** `psql: error: FATAL: password authentication failed`

**Solution 1: Reset password**
```sql
-- Connect as superuser
sudo -u postgres psql

-- Reset password
ALTER USER username WITH PASSWORD 'new_password';
```

**Solution 2: Check authentication method**
```bash
sudo nano /etc/postgresql/18/main/pg_hba.conf

# Change from 'peer' to 'md5'
local   all             postgres                                md5

sudo systemctl restart postgresql
```

**Solution 3: Use .pgpass file**
```bash
# Create .pgpass
echo "localhost:5432:*:postgres:your_password" > ~/.pgpass
chmod 600 ~/.pgpass
```

---

## Performance Problems

### Slow Queries

**Symptom:** Queries taking longer than expected

**Solution 1: Analyze query plan**
```sql
-- Use EXPLAIN ANALYZE
EXPLAIN ANALYZE SELECT * FROM table WHERE condition;

-- Check for sequential scans
-- Look for 'Seq Scan' which might need an index
```

**Solution 2: Missing indexes**
```sql
-- Check if index exists
SELECT * FROM pg_indexes WHERE tablename = 'your_table';

-- Create missing index
CREATE INDEX idx_column_name ON table_name(column_name);

-- For composite queries
CREATE INDEX idx_multiple ON table_name(col1, col2);
```

**Solution 3: Run VACUUM and ANALYZE**
```sql
-- Analyze table statistics
ANALYZE table_name;

-- Vacuum to reclaim space
VACUUM ANALYZE table_name;
```

**Solution 4: Check for bloat**
```sql
-- Check table bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Rebuild bloated tables
VACUUM FULL table_name;
REINDEX TABLE table_name;
```

### High CPU Usage

**Symptom:** PostgreSQL process using excessive CPU

**Solution 1: Identify expensive queries**
```sql
-- Enable pg_stat_statements
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Find top CPU-consuming queries
SELECT 
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    max_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

**Solution 2: Check for missing indexes**
```sql
-- Find tables with high sequential scans
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    seq_tup_read / seq_scan AS avg_seq_tup_read
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC
LIMIT 10;
```

**Solution 3: Tune work_mem**
```sql
-- Check current setting
SHOW work_mem;

-- Increase for complex queries (session level)
SET work_mem = '16MB';

-- Or in postgresql.conf for global change
```

### High Memory Usage

**Symptom:** PostgreSQL consuming too much RAM

**Solution 1: Check shared_buffers**
```sql
SHOW shared_buffers;
-- Should be 25% of total RAM

-- Adjust in postgresql.conf
shared_buffers = 2GB  -- For 8GB RAM system
```

**Solution 2: Monitor cache hit ratio**
```sql
SELECT 
    sum(heap_blks_read) AS heap_read,
    sum(heap_blks_hit) AS heap_hit,
    sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) AS cache_hit_ratio
FROM pg_statio_user_tables;
-- Should be > 0.99 (99%)
```

**Solution 3: Check for memory leaks**
```bash
# Monitor PostgreSQL memory usage
ps aux | grep postgres

# Check individual backend processes
SELECT 
    pid,
    usename,
    application_name,
    state,
    pg_size_pretty(pg_backend_memory_usage(pid)) AS memory_usage
FROM pg_stat_activity
ORDER BY pg_backend_memory_usage(pid) DESC;
```

---

## Data Issues

### Table Corruption

**Symptom:** Errors when accessing specific table

**Solution 1: Check for corruption**
```bash
# Use pg_amcheck (PostgreSQL 14+)
pg_amcheck -U postgres ngbb_db

# Or check specific table
pg_amcheck -U postgres -t table_name ngbb_db
```

**Solution 2: Reindex table**
```sql
-- Try reindexing first
REINDEX TABLE table_name;

-- If that fails, rebuild from backup
```

**Solution 3: Export and reimport**
```bash
# Export table
pg_dump -U postgres -t table_name ngbb_db > table_backup.sql

# Drop and recreate
psql -U postgres ngbb_db -c "DROP TABLE table_name;"

# Reimport
psql -U postgres ngbb_db < table_backup.sql
```

### Transaction ID Wraparound

**Symptom:** WARNING: database must be vacuumed

**Solution:**
```sql
-- Check age of oldest transaction
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY age(datfrozenxid) DESC;

-- If age > 200 million, urgent vacuum needed
VACUUM FREEZE;

-- For specific table
VACUUM FREEZE table_name;
```

### Duplicate Key Violations

**Symptom:** `ERROR: duplicate key value violates unique constraint`

**Solution 1: Find duplicate records**
```sql
-- Find duplicates
SELECT column_name, COUNT(*)
FROM table_name
GROUP BY column_name
HAVING COUNT(*) > 1;
```

**Solution 2: Reset sequence (for auto-increment)**
```sql
-- Check current sequence value
SELECT last_value FROM table_id_seq;

-- Reset to max ID
SELECT setval('table_id_seq', (SELECT MAX(id) FROM table_name));
```

---

## Disk Space Issues

### Disk Full Error

**Symptom:** `ERROR: could not extend file: No space left on device`

**Solution 1: Check disk usage**
```bash
# Check available space
df -h

# Find large files in PostgreSQL
du -sh /var/lib/postgresql/18/main/*
```

**Solution 2: Clean up space**
```sql
-- Vacuum full to reclaim space
VACUUM FULL;

-- Check and clean up large tables
SELECT 
    schemaname || '.' || tablename AS table_name,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

**Solution 3: Move WAL files**
```bash
# Check WAL directory size
du -sh /var/lib/postgresql/18/main/pg_wal/

# If necessary, reduce max_wal_size
sudo nano /etc/postgresql/18/main/postgresql.conf
max_wal_size = 1GB

sudo systemctl restart postgresql
```

**Solution 4: Archive old data**
```sql
-- Create archive table
CREATE TABLE orders_archive (LIKE orders INCLUDING ALL);

-- Move old data
INSERT INTO orders_archive SELECT * FROM orders WHERE created_at < '2020-01-01';
DELETE FROM orders WHERE created_at < '2020-01-01';

-- Reclaim space
VACUUM FULL orders;
```

### Log Files Growing Too Large

**Solution:**
```bash
# Configure log rotation
sudo nano /etc/postgresql/18/main/postgresql.conf

log_rotation_age = 1d
log_rotation_size = 100MB
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'

# Compress old logs
find /var/log/postgresql/ -name "*.log" -mtime +7 -exec gzip {} \;

# Delete very old logs
find /var/log/postgresql/ -name "*.log.gz" -mtime +30 -delete
```

---

## Replication Problems

### Replication Lag

**Symptom:** Replica is behind master

**Solution 1: Check replication status**
```sql
-- On primary
SELECT * FROM pg_stat_replication;

-- On replica
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(), 
       pg_last_wal_receive_lsn() - pg_last_wal_replay_lsn() AS lag;
```

**Solution 2: Identify cause**
```sql
-- Check for long-running queries on replica
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;
```

### Replication Broken

**Symptom:** Replication has stopped

**Solution 1: Check replica status**
```bash
# On replica, check logs
sudo tail -f /var/log/postgresql/postgresql-18-main.log
```

**Solution 2: Restart replication**
```sql
-- On replica
SELECT pg_wal_replay_resume();
```

**Solution 3: Rebuild replica**
```bash
# If replication is too far behind, rebuild from base backup
# On replica
sudo systemctl stop postgresql

# Remove old data
sudo rm -rf /var/lib/postgresql/18/main/*

# Create new base backup from primary
pg_basebackup -h primary_host -U replication_user -D /var/lib/postgresql/18/main/ -P -v

# Start replica
sudo systemctl start postgresql
```

---

## Error Messages

### "PANIC: could not locate a valid checkpoint record"

**Cause:** Corrupted WAL files or incomplete shutdown

**Solution:**
```bash
# Try recovery mode
sudo nano /var/lib/postgresql/18/main/postgresql.conf

# Add
wal_level = minimal
fsync = off  # TEMPORARY only for recovery

# Start PostgreSQL
sudo systemctl start postgresql

# Take immediate backup
pg_dumpall > full_backup.sql

# Restore configuration and restart
```

### "ERROR: permission denied for table"

**Solution:**
```sql
-- Grant necessary permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON table_name TO user_name;

-- Grant all on schema
GRANT ALL ON SCHEMA public TO user_name;

-- Grant all on database
GRANT ALL PRIVILEGES ON DATABASE ngbb_db TO user_name;
```

### "ERROR: database is being accessed by other users"

**Symptom:** Cannot drop database

**Solution:**
```sql
-- Disconnect all users
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'ngbb_db' AND pid <> pg_backend_pid();

-- Now drop database
DROP DATABASE ngbb_db;
```

---

## Diagnostic Commands

### System Information

```sql
-- PostgreSQL version
SELECT version();

-- Configuration file location
SHOW config_file;

-- Data directory location
SHOW data_directory;

-- Check if server is in recovery
SELECT pg_is_in_recovery();
```

### Connection Diagnostics

```sql
-- Current connections
SELECT * FROM pg_stat_activity;

-- Connection limits
SHOW max_connections;

-- Current database
SELECT current_database();

-- Current user
SELECT current_user;
```

### Performance Diagnostics

```sql
-- Cache hit ratio (should be > 99%)
SELECT 
    sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::numeric * 100 AS cache_hit_ratio
FROM pg_statio_user_tables;

-- Index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Table statistics
SELECT * FROM pg_stat_user_tables;
```

### Lock Diagnostics

```sql
-- Check for locks
SELECT * FROM pg_locks;

-- Check for blocking queries
SELECT 
    blocked_locks.pid AS blocked_pid,
    blocked_activity.usename AS blocked_user,
    blocking_locks.pid AS blocking_pid,
    blocking_activity.usename AS blocking_user,
    blocked_activity.query AS blocked_statement,
    blocking_activity.query AS blocking_statement
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks 
    ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
    AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page
    AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple
    AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid
    AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid
    AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid
    AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid
    AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid
    AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;
```

### Log Analysis

```bash
# Check recent errors
sudo grep ERROR /var/log/postgresql/postgresql-18-main.log | tail -20

# Check slow queries
sudo grep "duration:" /var/log/postgresql/postgresql-18-main.log

# Check connection errors
sudo grep "connection" /var/log/postgresql/postgresql-18-main.log

# Real-time log monitoring
sudo tail -f /var/log/postgresql/postgresql-18-main.log
```

---

## Getting Help

### Enable Detailed Logging

```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Enable detailed logging
log_min_duration_statement = 0  # Log all queries
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
log_connections = on
log_disconnections = on
log_lock_waits = on
log_statement = 'all'

sudo systemctl restart postgresql
```

### Collect Diagnostic Information

```bash
# System information
uname -a
df -h
free -h

# PostgreSQL version
psql --version
sudo systemctl status postgresql

# Configuration
psql -U postgres -c "SHOW all;" > pg_config.txt

# Current activity
psql -U postgres -c "SELECT * FROM pg_stat_activity;" > pg_activity.txt

# Log files
sudo tail -1000 /var/log/postgresql/postgresql-18-main.log > pg_logs.txt
```

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

