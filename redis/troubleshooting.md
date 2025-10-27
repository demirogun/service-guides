# Redis Troubleshooting Guide

Solutions to common Redis issues and debugging strategies.

---

## Table of Contents

- [Connection Issues](#connection-issues)
- [Performance Problems](#performance-problems)
- [Memory Issues](#memory-issues)
- [Data Issues](#data-issues)
- [Common Error Messages](#common-error-messages)

---

## Connection Issues

### Cannot Connect to Redis

**Symptom:** Connection refused or timeout

**Solution 1: Check if Redis is running**
```bash
# Native installation
sudo systemctl status redis-server

# Docker
docker ps | grep redis
docker logs redis-cache

# Start if stopped
sudo systemctl start redis-server
# or
docker start redis-cache
```

**Solution 2: Check Redis is listening**
```bash
# Check port binding
sudo ss -tulpn | grep 6379
sudo netstat -tulpn | grep 6379

# Check bind address in config
redis-cli -a your_password CONFIG GET bind
```

**Solution 3: Check firewall**
```bash
# Check UFW
sudo ufw status

# Check iptables
sudo iptables -L -n | grep 6379

# Allow Redis port
sudo ufw allow 6379/tcp
```

**Solution 4: Verify credentials**
```bash
# Test without password (if no password set)
redis-cli ping

# Test with password
redis-cli -a your_password ping

# Check password in config
redis-cli CONFIG GET requirepass
```

### Authentication Failed

**Symptom:** `(error) NOAUTH Authentication required`

**Solution:**
```bash
# Provide password
redis-cli -a your_password

# Or authenticate after connecting
redis-cli
AUTH your_password

# Set password if missing
redis-cli CONFIG SET requirepass your_password
```

### Connection Timeout

**Symptom:** Connection times out

**Solution 1: Check timeout setting**
```bash
redis-cli -a your_password CONFIG GET timeout

# Set to 0 for no timeout
redis-cli -a your_password CONFIG SET timeout 0
```

**Solution 2: Check network**
```bash
# Test connectivity
ping your-redis-server
telnet your-redis-server 6379

# Check from application server
redis-cli -h redis-server-ip -p 6379 -a your_password ping
```

---

## Performance Problems

### Slow Response Times

**Symptom:** Redis responding slower than normal

**Solution 1: Check slow log**
```bash
# Get slow queries
redis-cli -a your_password SLOWLOG GET 10

# Lower threshold to catch more slow queries (in microseconds)
redis-cli -a your_password CONFIG SET slowlog-log-slower-than 10000
```

**Solution 2: Check for blocking operations**
```bash
# Avoid KEYS command in production
# Use SCAN instead
redis-cli -a your_password --scan --pattern '*'

# Check latency
redis-cli -a your_password --latency
redis-cli -a your_password --latency-history

# Intrinsic latency test
redis-cli -a your_password --intrinsic-latency 100
```

**Solution 3: Check memory usage**
```bash
redis-cli -a your_password INFO memory | grep used_memory_human

# Check if evictions are happening
redis-cli -a your_password INFO stats | grep evicted_keys
```

**Solution 4: Monitor operations**
```bash
# Check ops per second
redis-cli -a your_password INFO stats | grep instantaneous_ops_per_sec

# Real-time monitoring
redis-cli -a your_password MONITOR
```

### High CPU Usage

**Symptom:** Redis process consuming high CPU

**Solution 1: Identify expensive operations**
```bash
# Check command statistics
redis-cli -a your_password INFO commandstats

# Monitor in real-time
redis-cli -a your_password MONITOR

# Check slow log
redis-cli -a your_password SLOWLOG GET 10
```

**Solution 2: Avoid expensive commands**
```bash
# Don't use:
# - KEYS * (use SCAN)
# - SMEMBERS on large sets (use SSCAN)
# - HGETALL on large hashes (use HSCAN)
# - SORT without LIMIT
```

**Solution 3: Enable threading (Redis 6+)**
```bash
# Check current setting
redis-cli -a your_password CONFIG GET io-threads

# Enable IO threads
redis-cli -a your_password CONFIG SET io-threads 4
redis-cli -a your_password CONFIG SET io-threads-do-reads yes
```

---

## Memory Issues

### Out of Memory

**Symptom:** `(error) OOM command not allowed when used memory > 'maxmemory'`

**Solution 1: Check memory usage**
```bash
redis-cli -a your_password INFO memory

# Check maxmemory setting
redis-cli -a your_password CONFIG GET maxmemory

# Check eviction policy
redis-cli -a your_password CONFIG GET maxmemory-policy
```

**Solution 2: Increase maxmemory**
```bash
# Increase limit
redis-cli -a your_password CONFIG SET maxmemory 512mb

# Make permanent in redis.conf
sudo nano /etc/redis/redis.conf
# maxmemory 512mb
```

**Solution 3: Set appropriate eviction policy**
```bash
# For caching, use allkeys-lru
redis-cli -a your_password CONFIG SET maxmemory-policy allkeys-lru

# Other options:
# - allkeys-lfu: Evict least frequently used
# - volatile-lru: Evict LRU keys with TTL
# - volatile-ttl: Evict keys with shortest TTL
```

**Solution 4: Clear unnecessary data**
```bash
# Flush specific database
redis-cli -a your_password SELECT 0
redis-cli -a your_password FLUSHDB

# Delete keys by pattern
redis-cli -a your_password --scan --pattern 'temp:*' | xargs redis-cli -a your_password DEL
```

### Memory Fragmentation

**Symptom:** High mem_fragmentation_ratio (> 1.5)

**Solution:**
```bash
# Check fragmentation
redis-cli -a your_password INFO memory | grep mem_fragmentation_ratio

# Enable active defragmentation (Redis 4.0+)
redis-cli -a your_password CONFIG SET activedefrag yes

# Manual defragmentation
redis-cli -a your_password MEMORY PURGE

# Restart Redis (last resort)
sudo systemctl restart redis-server
```

### Memory Leaks

**Symptom:** Memory usage continuously grows

**Solution 1: Find large keys**
```bash
redis-cli -a your_password --bigkeys

# Check specific key size
redis-cli -a your_password MEMORY USAGE key_name
```

**Solution 2: Check for keys without expiration**
```bash
# Find keys without TTL
redis-cli -a your_password --scan | while read key; do
  ttl=$(redis-cli -a your_password TTL "$key")
  if [ "$ttl" -eq "-1" ]; then
    echo "$key"
  fi
done

# Set expiration on keys
redis-cli -a your_password EXPIRE key_name 3600
```

**Solution 3: Monitor key growth**
```bash
# Track database size over time
watch -n 5 'redis-cli -a your_password INFO keyspace'
```

---

## Data Issues

### Lost Data After Restart

**Symptom:** Data not persisted after restart

**Solution: Enable persistence**
```bash
# Check persistence settings
redis-cli -a your_password CONFIG GET save
redis-cli -a your_password CONFIG GET appendonly

# Enable RDB snapshots
redis-cli -a your_password CONFIG SET save "900 1 300 10 60 10000"

# Enable AOF
redis-cli -a your_password CONFIG SET appendonly yes

# Make permanent
sudo nano /etc/redis/redis.conf
```

### Corrupted Data Files

**Symptom:** Redis fails to start, corruption errors

**Solution 1: Check RDB file**
```bash
# Validate RDB file
redis-check-rdb /var/lib/redis/dump.rdb

# If corrupted, restore from backup
sudo systemctl stop redis-server
sudo cp /var/backups/redis/dump.rdb /var/lib/redis/dump.rdb
sudo chown redis:redis /var/lib/redis/dump.rdb
sudo systemctl start redis-server
```

**Solution 2: Fix AOF file**
```bash
# Check AOF file
redis-check-aof /var/lib/redis/appendonly.aof

# Repair AOF file
redis-check-aof --fix /var/lib/redis/appendonly.aof

# Restart Redis
sudo systemctl restart redis-server
```

---

## Common Error Messages

### "MISCONF Redis is configured to save RDB snapshots"

**Error:** Background save failed

**Solution:**
```bash
# Check disk space
df -h

# Check permissions
ls -la /var/lib/redis/

# Disable saves temporarily
redis-cli -a your_password CONFIG SET stop-writes-on-bgsave-error no

# Fix underlying issue and re-enable
redis-cli -a your_password CONFIG SET stop-writes-on-bgsave-error yes
```

### "LOADING Redis is loading the dataset in memory"

**Error:** Redis still loading data on startup

**Solution:** Wait for loading to complete
```bash
# Check loading status
redis-cli -a your_password INFO persistence | grep loading

# Monitor progress
watch -n 1 'redis-cli -a your_password INFO persistence | grep loading'
```

### "READONLY You can't write against a read only replica"

**Error:** Attempting to write to a replica

**Solution:**
```bash
# Check replication status
redis-cli -a your_password INFO replication

# If this should be a master
redis-cli -a your_password REPLICAOF NO ONE

# Connect to master instead
redis-cli -h master-ip -p 6379 -a your_password
```

---

## Diagnostic Commands

### System Information

```bash
# Server info
redis-cli -a your_password INFO server

# All info
redis-cli -a your_password INFO

# Memory info
redis-cli -a your_password INFO memory

# Stats
redis-cli -a your_password INFO stats

# Replication
redis-cli -a your_password INFO replication
```

### Performance Diagnostics

```bash
# Latency test
redis-cli -a your_password --latency
redis-cli -a your_password --latency-history

# Benchmark
redis-benchmark -a your_password -q

# Intrinsic latency
redis-cli -a your_password --intrinsic-latency 100
```

### Client Diagnostics

```bash
# List connected clients
redis-cli -a your_password CLIENT LIST

# Get client info
redis-cli -a your_password CLIENT INFO

# Kill specific client
redis-cli -a your_password CLIENT KILL ip:port
```

### Configuration Check

```bash
# Get all configuration
redis-cli -a your_password CONFIG GET '*'

# Check specific setting
redis-cli -a your_password CONFIG GET maxmemory

# Validate config file
redis-server /etc/redis/redis.conf --test-memory 1024
```

---

## Getting Help

### Enable Debug Logging

```bash
# Edit redis.conf
sudo nano /etc/redis/redis.conf

# Set log level
loglevel debug

# Restart
sudo systemctl restart redis-server

# View logs
sudo tail -f /var/log/redis/redis-server.log
```

### Collect Diagnostic Information

```bash
# System info
uname -a
free -h
df -h

# Redis version
redis-server --version

# Redis info
redis-cli -a your_password INFO > redis_info.txt

# Configuration
redis-cli -a your_password CONFIG GET '*' > redis_config.txt

# Logs
sudo tail -1000 /var/log/redis/redis-server.log > redis_logs.txt
```

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

