# Redis Performance Guide

Comprehensive guide for optimizing Redis performance and monitoring.

---

## Table of Contents

- [Performance Monitoring](#performance-monitoring)
- [Configuration Tuning](#configuration-tuning)
- [Data Structure Optimization](#data-structure-optimization)
- [Network Optimization](#network-optimization)
- [Benchmarking](#benchmarking)

---

## Performance Monitoring

### Key Performance Metrics

**1. Operations Per Second:**
```bash
# Current ops/sec
redis-cli -a your_password INFO stats | grep instantaneous_ops_per_sec

# Watch in real-time
watch -n 1 'redis-cli -a your_password INFO stats | grep instantaneous_ops_per_sec'
```

**2. Cache Hit Rate:**
```bash
# Get hits and misses
redis-cli -a your_password INFO stats | grep -E 'keyspace_hits|keyspace_misses'

# Calculate hit rate
# Hit Rate = hits / (hits + misses) * 100
# Target: > 80% for effective caching
```

**3. Memory Usage:**
```bash
# Memory statistics
redis-cli -a your_password INFO memory

# Key metrics:
# - used_memory_human: Total memory used
# - used_memory_peak_human: Peak memory usage
# - mem_fragmentation_ratio: Should be close to 1.0
# - evicted_keys: Number of evicted keys
```

**4. Latency:**
```bash
# Average latency
redis-cli -a your_password --latency

# Latency history
redis-cli -a your_password --latency-history

# Intrinsic latency (baseline)
redis-cli -a your_password --intrinsic-latency 100
```

**5. Connected Clients:**
```bash
redis-cli -a your_password INFO clients

# List all clients
redis-cli -a your_password CLIENT LIST

# Count clients
redis-cli -a your_password CLIENT LIST | wc -l
```

### Performance Monitoring Script

Create `/opt/scripts/redis_monitor.sh`:
```bash
#!/bin/bash

REDIS_PASSWORD="your_password"

echo "=== Redis Performance Monitor ==="
echo "Timestamp: $(date)"
echo ""

# Operations per second
echo "=== Operations Per Second ==="
redis-cli -a $REDIS_PASSWORD INFO stats | grep instantaneous_ops_per_sec

# Memory usage
echo ""
echo "=== Memory Usage ==="
redis-cli -a $REDIS_PASSWORD INFO memory | grep -E 'used_memory_human|used_memory_peak_human|mem_fragmentation_ratio'

# Hit rate
echo ""
echo "=== Cache Performance ==="
HITS=$(redis-cli -a $REDIS_PASSWORD INFO stats | grep keyspace_hits | cut -d: -f2 | tr -d '\r')
MISSES=$(redis-cli -a $REDIS_PASSWORD INFO stats | grep keyspace_misses | cut -d: -f2 | tr -d '\r')
if [ "$HITS" -gt 0 ] || [ "$MISSES" -gt 0 ]; then
    HIT_RATE=$(awk "BEGIN {printf \"%.2f\", $HITS / ($HITS + $MISSES) * 100}")
    echo "Hit Rate: ${HIT_RATE}%"
fi

# Evicted keys
echo "Evicted Keys: $(redis-cli -a $REDIS_PASSWORD INFO stats | grep evicted_keys | cut -d: -f2 | tr -d '\r')"

# Connected clients
echo ""
echo "=== Clients ==="
redis-cli -a $REDIS_PASSWORD INFO clients | grep connected_clients

# Slow log
echo ""
echo "=== Recent Slow Commands ==="
redis-cli -a $REDIS_PASSWORD SLOWLOG GET 5
```

---

## Configuration Tuning

### Memory Configuration

```conf
# Maximum memory (adjust based on available RAM)
maxmemory 256mb

# Eviction policy (for caching)
maxmemory-policy allkeys-lru

# LRU/LFU sample size (higher = more accurate but slower)
maxmemory-samples 5

# LFU counter decay (for allkeys-lfu policy)
lfu-log-factor 10
lfu-decay-time 1
```

**Memory Recommendations:**
- Leave 25-30% system RAM for OS and other processes
- For 2GB RAM server: maxmemory 1400mb
- For 4GB RAM server: maxmemory 3gb
- For 8GB RAM server: maxmemory 6gb

### Connection Configuration

```conf
# Maximum clients
maxclients 10000

# TCP backlog
tcp-backlog 511

# Timeout (0 = no timeout, in seconds)
timeout 300

# TCP keepalive
tcp-keepalive 300
```

### Threading Configuration (Redis 6+)

```conf
# Number of I/O threads (set to CPU cores - 1)
io-threads 4

# Enable threaded reads
io-threads-do-reads yes

# Note: More threads ≠ always better
# Test to find optimal value for your workload
```

### Persistence Tuning

**For pure cache (no persistence):**
```conf
save ""
appendonly no
```

**For persistence with minimal performance impact:**
```conf
# RDB
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes

# AOF (if needed)
appendonly yes
appendfsync everysec  # Good balance
no-appendfsync-on-rewrite yes
```

### Network Optimization

```conf
# TCP backlog
tcp-backlog 511

# Disable or increase timeout
timeout 0

# Enable TCP keepalive
tcp-keepalive 300

# For pipelining support
pipeline yes
```

---

## Data Structure Optimization

### Choose Right Data Structure

**Strings:**
```bash
# Good for: Simple values, counters, cache
SET user:1000 "John Doe"
INCR counter:views

# Use for TTL expiration
SETEX session:abc123 3600 "session_data"
```

**Hashes:**
```bash
# Good for: Objects with multiple fields
HSET user:1000 name "John" email "john@example.com" age 30
HGETALL user:1000

# More memory efficient than multiple strings
```

**Lists:**
```bash
# Good for: Queues, recent items, activity feeds
LPUSH queue:tasks "task1"
RPOP queue:tasks

# Use for fixed-size lists
LPUSH recent:items "item1"
LTRIM recent:items 0 99  # Keep only 100 items
```

**Sets:**
```bash
# Good for: Unique items, tags, relationships
SADD user:1000:tags "python" "redis" "docker"
SISMEMBER user:1000:tags "python"

# Efficient set operations
SINTER set1 set2  # Intersection
SUNION set1 set2  # Union
```

**Sorted Sets:**
```bash
# Good for: Leaderboards, rankings, time-series
ZADD leaderboard 100 "player1" 95 "player2"
ZREVRANGE leaderboard 0 9 WITHSCORES  # Top 10
```

### Memory Optimization

**Use Hashes for Small Objects:**
```conf
# Configure hash optimization
hash-max-ziplist-entries 512
hash-max-ziplist-value 64
```

**Compress Large Values:**
```bash
# Compress on application side before storing
# Example in Python:
# import zlib
# compressed = zlib.compress(data.encode())
# redis.set('key', compressed)
```

**Set Appropriate TTLs:**
```bash
# Always set expiration for cache
SETEX user:session:abc 3600 "data"

# Or set after creation
EXPIRE key_name 3600
```

**Avoid Large Collections:**
```bash
# Don't use:
HGETALL large_hash  # If hash has 1000+ fields

# Instead use:
HSCAN large_hash 0 COUNT 100
```

---

## Network Optimization

### Pipelining

**Without Pipelining (slow):**
```python
# Each command is a round trip
redis.set('key1', 'value1')
redis.set('key2', 'value2')
redis.set('key3', 'value3')
```

**With Pipelining (fast):**
```python
pipe = redis.pipeline()
pipe.set('key1', 'value1')
pipe.set('key2', 'value2')
pipe.set('key3', 'value3')
pipe.execute()
```

### Connection Pooling

**Python example:**
```python
import redis

# Create connection pool
pool = redis.ConnectionPool(
    host='localhost',
    port=6379,
    password='your_password',
    max_connections=50,
    decode_responses=True
)

# Use pool for connections
r = redis.Redis(connection_pool=pool)
```

**Node.js example:**
```javascript
const redis = require('redis');

const client = redis.createClient({
    host: 'localhost',
    port: 6379,
    password: 'your_password',
    // Connection pool configuration
    socket: {
        keepAlive: true,
        initialDelay: 0
    }
});
```

### Batch Operations

```bash
# Use multi-key operations when possible
MGET key1 key2 key3  # Instead of 3 GET commands
MSET key1 val1 key2 val2 key3 val3  # Instead of 3 SET commands

# Scan instead of KEYS
SCAN 0 MATCH pattern* COUNT 100
```

---

## Benchmarking

### Using redis-benchmark

**Basic Benchmark:**
```bash
redis-benchmark -a your_password -q
```

**Specific Operations:**
```bash
# Test GET and SET
redis-benchmark -a your_password -t set,get -n 100000 -q

# Test with specific data size
redis-benchmark -a your_password -n 100000 -d 256 -q

# With multiple clients
redis-benchmark -a your_password -c 50 -n 100000 -q
```

**Pipelining Test:**
```bash
# Test with pipelining
redis-benchmark -a your_password -n 100000 -P 16 -q

# Different pipeline sizes
redis-benchmark -a your_password -t get,set -n 100000 -P 16 -q
```

**Custom Commands:**
```bash
# Test specific command
redis-benchmark -a your_password -n 100000 -c 50 -t lpush -q

# Test with key space
redis-benchmark -a your_password -n 100000 -r 10000 -t get,set -q
```

### Performance Targets

**Typical Performance (modern hardware):**

| Operation | Without Pipeline | With Pipeline (16) |
|-----------|------------------|-------------------|
| SET | 50,000 ops/sec | 200,000 ops/sec |
| GET | 70,000 ops/sec | 300,000 ops/sec |
| INCR | 60,000 ops/sec | 250,000 ops/sec |
| LPUSH | 55,000 ops/sec | 220,000 ops/sec |
| LPOP | 55,000 ops/sec | 220,000 ops/sec |

### Custom Benchmark Script

```bash
#!/bin/bash
# Custom Redis benchmark

REDIS_PASSWORD="your_password"
ITERATIONS=100000

echo "=== Redis Performance Benchmark ==="
echo "Iterations: $ITERATIONS"
echo ""

# SET performance
echo "Testing SET performance..."
redis-benchmark -a $REDIS_PASSWORD -t set -n $ITERATIONS -q

# GET performance
echo "Testing GET performance..."
redis-benchmark -a $REDIS_PASSWORD -t get -n $ITERATIONS -q

# INCR performance
echo "Testing INCR performance..."
redis-benchmark -a $REDIS_PASSWORD -t incr -n $ITERATIONS -q

# Pipeline performance
echo ""
echo "Testing with pipelining (16)..."
redis-benchmark -a $REDIS_PASSWORD -t set,get -n $ITERATIONS -P 16 -q

# With multiple clients
echo ""
echo "Testing with 50 parallel clients..."
redis-benchmark -a $REDIS_PASSWORD -t set,get -n $ITERATIONS -c 50 -q
```

---

## Performance Best Practices

### Do's ✅

1. **Use pipelining** for multiple commands
2. **Set appropriate TTLs** on all cache keys
3. **Use connection pooling** in applications
4. **Choose right data structures** for your use case
5. **Monitor hit rate** and aim for > 80%
6. **Use SCAN** instead of KEYS in production
7. **Enable IO threading** on multi-core systems
8. **Batch operations** when possible (MGET, MSET)
9. **Set maxmemory** and appropriate eviction policy
10. **Regular monitoring** of performance metrics

### Don'ts ❌

1. **Don't use KEYS \*** in production (use SCAN)
2. **Don't use SMEMBERS** on large sets (use SSCAN)
3. **Don't use HGETALL** on large hashes (use HSCAN)
4. **Don't store large objects** (> 1MB) in Redis
5. **Don't use SORT** without LIMIT
6. **Don't forget to set TTLs** on cache keys
7. **Don't ignore evicted_keys** metric
8. **Don't run slow commands** on production
9. **Don't use blocking operations** in main thread
10. **Don't ignore slow log** warnings

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

