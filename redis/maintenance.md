# Redis Maintenance Guide

Essential maintenance tasks for keeping Redis healthy and performant.

---

## Table of Contents

- [Routine Maintenance](#routine-maintenance)
- [Memory Management](#memory-management)
- [Performance Monitoring](#performance-monitoring)
- [Updates and Upgrades](#updates-and-upgrades)

---

## Routine Maintenance

### Daily Tasks

**Monitor Memory Usage:**
```bash
redis-cli -a your_password INFO memory | grep used_memory_human

# Check memory usage percentage
redis-cli -a your_password INFO memory | grep used_memory_rss_human
```

**Check Hit Rate:**
```bash
redis-cli -a your_password INFO stats | grep keyspace

# Calculate hit rate
redis-cli -a your_password INFO stats | grep -E 'keyspace_hits|keyspace_misses'
# Hit rate = hits / (hits + misses)
# Good cache should have > 80% hit rate
```

**Monitor Connections:**
```bash
redis-cli -a your_password INFO clients
redis-cli -a your_password CLIENT LIST
```

### Weekly Tasks

**Analyze Key Distribution:**
```bash
# Find large keys
redis-cli -a your_password --bigkeys

# Sample keys
redis-cli -a your_password --scan --pattern '*' | head -20
```

**Check Slow Log:**
```bash
redis-cli -a your_password SLOWLOG GET 10
```

**Review Logs:**
```bash
# Native installation
sudo tail -f /var/log/redis/redis-server.log

# Docker
docker logs --tail=100 redis-cache
```

### Monthly Tasks

**Full Persistence Check (if enabled):**
```bash
# Check RDB file
redis-check-rdb /var/lib/redis/dump.rdb

# Check AOF file (if enabled)
redis-check-aof /var/lib/redis/appendonly.aof
```

**Review Configuration:**
```bash
redis-cli -a your_password CONFIG GET '*' > redis_config_backup.txt
```

---

## Memory Management

### Monitor Memory Usage

```bash
# Detailed memory info
redis-cli -a your_password INFO memory

# Key metrics to watch:
# - used_memory_human: Total memory used
# - used_memory_rss_human: Physical memory used
# - maxmemory: Maximum memory limit
# - mem_fragmentation_ratio: Should be close to 1.0
```

### Handle Memory Issues

**Check Evicted Keys:**
```bash
redis-cli -a your_password INFO stats | grep evicted_keys

# High evictions indicate:
# 1. maxmemory too low
# 2. Inappropriate eviction policy
# 3. Missing TTLs on keys
```

**Find Memory Hogs:**
```bash
# Find biggest keys
redis-cli -a your_password --bigkeys

# Sample key memory usage
redis-cli -a your_password --memkeys
```

**Defragmentation (Redis 4.0+):**
```bash
# Check fragmentation ratio
redis-cli -a your_password INFO memory | grep mem_fragmentation_ratio

# If ratio > 1.5, consider defragmentation
redis-cli -a your_password MEMORY PURGE

# Enable active defragmentation
redis-cli -a your_password CONFIG SET activedefrag yes
```

### Clean Up Expired Keys

```bash
# Redis automatically handles expired keys
# But you can force cleanup of specific keys

# Check TTL of keys
redis-cli -a your_password TTL key_name

# Set expiration on keys without TTL
redis-cli -a your_password EXPIRE key_name 3600
```

---

## Performance Monitoring

### Monitor Operations Per Second

```bash
# Real-time operations
redis-cli -a your_password INFO stats | grep instantaneous_ops_per_sec

# Watch in real-time
watch -n 1 'redis-cli -a your_password INFO stats | grep instantaneous_ops_per_sec'
```

### Check Slow Queries

```bash
# Configure slow log threshold (microseconds)
redis-cli -a your_password CONFIG SET slowlog-log-slower-than 10000

# Get slow queries
redis-cli -a your_password SLOWLOG GET 10

# Reset slow log
redis-cli -a your_password SLOWLOG RESET
```

### Monitor Commands

```bash
# Real-time command monitoring
redis-cli -a your_password MONITOR

# Command statistics
redis-cli -a your_password INFO commandstats
```

### Health Check Script

Create `/opt/scripts/redis_health_check.sh`:
```bash
#!/bin/bash

REDIS_PASSWORD="your_password"
LOG_FILE="/var/log/redis_health.log"

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

# Check if Redis is running
if ! redis-cli -a $REDIS_PASSWORD ping > /dev/null 2>&1; then
    log_message "ERROR: Redis is not responding"
    exit 1
fi

log_message "Redis is running"

# Check memory usage
USED_MEMORY=$(redis-cli -a $REDIS_PASSWORD INFO memory | grep used_memory_human | cut -d: -f2 | tr -d '\r')
MAX_MEMORY=$(redis-cli -a $REDIS_PASSWORD CONFIG GET maxmemory | tail -1)
log_message "Memory: $USED_MEMORY / $MAX_MEMORY bytes"

# Check connections
CONNECTIONS=$(redis-cli -a $REDIS_PASSWORD INFO clients | grep connected_clients | cut -d: -f2 | tr -d '\r')
log_message "Connections: $CONNECTIONS"

# Check hit rate
HITS=$(redis-cli -a $REDIS_PASSWORD INFO stats | grep keyspace_hits | cut -d: -f2 | tr -d '\r')
MISSES=$(redis-cli -a $REDIS_PASSWORD INFO stats | grep keyspace_misses | cut -d: -f2 | tr -d '\r')
if [ "$HITS" -gt 0 ] || [ "$MISSES" -gt 0 ]; then
    HIT_RATE=$(awk "BEGIN {printf \"%.2f\", $HITS / ($HITS + $MISSES) * 100}")
    log_message "Hit Rate: ${HIT_RATE}%"
    
    if (( $(echo "$HIT_RATE < 80" | bc -l) )); then
        log_message "WARNING: Hit rate below 80%"
    fi
fi

log_message "Health check completed"
```

Schedule with cron:
```bash
*/15 * * * * /opt/scripts/redis_health_check.sh
```

---

## Updates and Upgrades

### Native Installation Updates

```bash
# Update package list
sudo apt update

# Check available version
apt-cache policy redis-server

# Upgrade Redis
sudo apt upgrade redis-server redis-tools

# Restart Redis
sudo systemctl restart redis-server

# Verify version
redis-server --version
redis-cli -a your_password INFO server | grep redis_version
```

### Docker Installation Updates

```bash
# Pull latest image
docker pull redis:7

# Stop current container
docker stop redis-cache

# Backup data (optional but recommended)
docker run --rm \
  -v redis_data:/data \
  -v /backup:/backup \
  alpine tar czf /backup/redis_backup_$(date +%Y%m%d).tar.gz /data

# Remove old container
docker rm redis-cache

# Run new container with same volume
docker run -d \
  --name redis-cache \
  -p 6379:6379 \
  -v redis_data:/data \
  --restart unless-stopped \
  redis:7 redis-server --requirepass your_password

# Verify
docker logs redis-cache
redis-cli -a your_password INFO server
```

### Major Version Upgrades

**Before upgrading:**
1. Read release notes
2. Test in staging environment
3. Backup all data
4. Plan for downtime

**Upgrade process:**
```bash
# 1. Create backup
redis-cli -a your_password BGSAVE

# 2. Stop Redis
sudo systemctl stop redis-server

# 3. Backup config
sudo cp /etc/redis/redis.conf /etc/redis/redis.conf.backup

# 4. Upgrade
sudo apt upgrade redis-server

# 5. Check config for deprecated options
sudo nano /etc/redis/redis.conf

# 6. Start Redis
sudo systemctl start redis-server

# 7. Verify
redis-cli -a your_password INFO server
redis-cli -a your_password DBSIZE
```

### Configuration Updates

```bash
# View current configuration
redis-cli -a your_password CONFIG GET '*'

# Update configuration dynamically
redis-cli -a your_password CONFIG SET maxmemory 512mb

# Make permanent (edit redis.conf)
sudo nano /etc/redis/redis.conf

# Reload configuration
redis-cli -a your_password CONFIG REWRITE
sudo systemctl restart redis-server
```

---

## Database Maintenance

### Flush Operations (Use with Caution)

```bash
# Flush current database
redis-cli -a your_password FLUSHDB

# Flush all databases
redis-cli -a your_password FLUSHALL

# Asynchronous flush (non-blocking)
redis-cli -a your_password FLUSHDB ASYNC
redis-cli -a your_password FLUSHALL ASYNC
```

### Key Management

```bash
# Count keys in current database
redis-cli -a your_password DBSIZE

# Scan for keys (better than KEYS *)
redis-cli -a your_password --scan --pattern 'user:*'

# Delete keys matching pattern
redis-cli -a your_password --scan --pattern 'temp:*' | xargs redis-cli -a your_password DEL
```

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

