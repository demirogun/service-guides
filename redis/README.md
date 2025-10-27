# Redis Cache

<div align="center">

**In-memory data structure store for high-performance caching**

[![Redis](https://img.shields.io/badge/Redis-7.x-red.svg)](https://redis.io/)
[![License](https://img.shields.io/badge/License-BSD-green.svg)](https://redis.io/docs/about/license/)

</div>

---

## Overview

Redis (Remote Dictionary Server) is an open-source, in-memory data structure store used as a database, cache, message broker, and streaming engine. It's known for its exceptional performance, making it ideal for caching and real-time applications.

### Key Features

- ✅ In-memory data storage for ultra-fast access
- ✅ Multiple data structures (strings, hashes, lists, sets, sorted sets)
- ✅ Built-in replication and high availability
- ✅ Pub/Sub messaging capabilities
- ✅ Automatic expiration and eviction policies
- ✅ Atomic operations
- ✅ Persistence options (RDB, AOF)

### Use Cases

- Application caching
- Session management
- Real-time analytics
- Message queues
- Rate limiting
- Leaderboards and counting
- Pub/Sub messaging systems

### Important Note

If the main purpose is caching, it's recommended to run Redis locally and not expose it to the public internet. Use firewall rules to restrict access to application servers only.

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Complete installation and configuration instructions |
| **[Backup & Restore](./backup.md)** | Backup strategies and restore procedures |
| **[Maintenance](./maintenance.md)** | Regular maintenance and optimization tasks |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and solutions |
| **[Performance](./performance.md)** | Performance tuning and monitoring |
| **[Security](./security.md)** | Security best practices and hardening |

---

## Quick Start

### Prerequisites

- Ubuntu 20.04+ or compatible Linux distribution
- Minimum 1GB RAM (2GB+ recommended for production)
- Root or sudo access
- Port 6379 available (or custom port)

### Installation Methods

**Option 1: Native Installation**
```bash
# Add Redis repository
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

# Install Redis
sudo apt-get update
sudo apt-get install redis

# Start Redis
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

**Option 2: Docker Installation**
```bash
docker run -d \
  --name redis-cache \
  -p 6379:6379 \
  -v redis_data:/data \
  --restart unless-stopped \
  redis:7 redis-server --requirepass your_secure_password
```

**For detailed setup instructions, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Connect to Redis
```bash
# Connect locally
redis-cli

# Connect with password
redis-cli -a your_password

# Connect to remote server
redis-cli -h your-server-ip -p 6379 -a your_password
```

### Basic Commands
```bash
# Test connection
PING
# Response: PONG

# Set a key
SET mykey "Hello Redis"

# Get a key
GET mykey

# Set key with expiration (seconds)
SETEX cache_key 3600 "Expires in 1 hour"

# Check time to live
TTL cache_key

# Delete a key
DEL mykey
```

---

## Eviction Policies

Redis supports several eviction policies for cache management:

| Policy | Description |
|--------|-------------|
| **allkeys-lru** | Evict least recently used keys (recommended for caching) |
| **allkeys-lfu** | Evict least frequently used keys |
| **volatile-lru** | Evict LRU keys with TTL set |
| **volatile-lfu** | Evict LFU keys with TTL set |
| **volatile-ttl** | Evict keys with shortest TTL |
| **noeviction** | Return errors when memory limit reached |

**Recommended for caching:**
```conf
maxmemory 256mb
maxmemory-policy allkeys-lru
```

---

## Support & Resources

### Official Documentation

- [Redis Official Documentation](https://redis.io/docs/)
- [Redis Commands Reference](https://redis.io/commands/)
- [Redis Best Practices](https://redis.io/docs/manual/patterns/)

### Community

- [Redis GitHub](https://github.com/redis/redis)
- [Redis Discord](https://discord.gg/redis)
- [Stack Overflow - Redis](https://stackoverflow.com/questions/tagged/redis)

### Tools

- **redis-cli**: Command-line interface
- **redis-benchmark**: Performance testing tool
- **RedisInsight**: GUI management tool

---

## Version Information

- **Redis**: 7.x
- **Supported Platforms**: Ubuntu 20.04+, Debian 10+, Docker

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>
