# Redis Setup Guide

Complete guide for installing and configuring Redis on a VPS.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [System Preparation](#system-preparation)
- [Installation Options](#installation-options)
- [Configuration](#configuration)
- [Running Redis](#running-redis)
- [Verification](#verification)

---

## Prerequisites

### System Requirements

- **OS**: Ubuntu 20.04+ or Debian 10+
- **RAM**: Minimum 1GB (2GB+ recommended for production)
- **Storage**: At least 5GB free space
- **CPU**: 1+ cores (2+ recommended)

### Network Requirements

- **Port 6379**: Redis default port
- **Internet Access**: Required for package installation

### Access Requirements

- Root or sudo privileges
- SSH access to the server

---

## System Preparation

### Update System Packages

```bash
sudo apt update && sudo apt upgrade -y
```

### System Configuration for Redis

#### Disable Transparent Huge Pages

```bash
# Temporary (until reboot)
echo never > /sys/kernel/mm/transparent_hugepage/enabled

# Permanent - add to /etc/rc.local
sudo nano /etc/rc.local

# Add before 'exit 0':
echo never > /sys/kernel/mm/transparent_hugepage/enabled

# Make rc.local executable
sudo chmod +x /etc/rc.local
```

#### Configure Overcommit Memory

```bash
# Temporary
sudo sysctl vm.overcommit_memory=1

# Permanent
echo 'vm.overcommit_memory = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

#### Increase Maximum Open Files

```bash
# Edit limits.conf
sudo nano /etc/security/limits.conf

# Add:
redis soft nofile 65536
redis hard nofile 65536
```

---

## Installation Options

### Native Installation

#### Step 1: Add Redis Repository

```bash
# Install dependencies
sudo apt-get install lsb-release curl gpg

# Download and add Redis GPG key
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg

# Add Redis repository
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
```

#### Step 2: Install Redis

```bash
# Update package list
sudo apt-get update

# Install Redis
sudo apt-get install redis
```

#### Step 3: Enable and Start Redis

```bash
# Enable auto-start on boot
sudo systemctl enable redis-server

# Start Redis
sudo systemctl start redis-server

# Check status
sudo systemctl status redis-server
```

### Docker Installation

#### Basic Docker Setup

```bash
# Run Redis container
docker run -d \
  --name redis-cache \
  -p 6379:6379 \
  -v redis_data:/data \
  --restart unless-stopped \
  redis:7 redis-server --requirepass your_secure_password
```

#### Docker Compose Setup (Recommended)

Create `docker-compose.yml`:
```yaml
version: '3.8'

services:
  redis:
    image: redis:7
    container_name: redis-cache
    command: redis-server /usr/local/etc/redis/redis.conf
    ports:
      - "6379:6379"
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf
      - redis_data:/data
    restart: unless-stopped
    networks:
      - cache-network

volumes:
  redis_data:

networks:
  cache-network:
    driver: bridge
```

Create `.env` file:
```env
REDIS_PASSWORD=your_secure_password_here
```

Start the service:
```bash
docker compose up -d
```

---

## Configuration

### Native Installation Configuration

#### Edit redis.conf

```bash
# Edit configuration file
sudo nano /etc/redis/redis.conf
```

#### Essential Configuration for Caching

```conf
# Network Configuration
bind 0.0.0.0
# For local only: bind 127.0.0.1
port 6379

# Security
requirepass your_secure_password_here

# Memory Management
maxmemory 256mb
maxmemory-policy allkeys-lru
maxmemory-samples 5

# Persistence (Disable for pure cache)
save ""
appendonly no

# Performance
tcp-backlog 511
timeout 0
tcp-keepalive 300

# Logging
loglevel notice
logfile /var/log/redis/redis-server.log

# Slow Log
slowlog-log-slower-than 10000
slowlog-max-len 128
```

#### Configuration with Persistence

If you need persistence:
```conf
# RDB Snapshots
save 900 1
save 300 10
save 60 10000
dbfilename dump.rdb
dir /var/lib/redis

# AOF (Append Only File)
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec

# Auto AOF Rewrite
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

#### Threading (Redis 6+)

```conf
# Enable IO threads for better performance
io-threads 4
io-threads-do-reads yes
```

#### Security Configuration

```conf
# Password protection
requirepass your_very_secure_password_here

# Rename dangerous commands
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command CONFIG "CONFIG_9a8b7c6d5e4f3a2b"
rename-command SHUTDOWN ""
```

#### Apply Configuration

```bash
# Restart Redis to apply changes
sudo systemctl restart redis-server

# Check status
sudo systemctl status redis-server
```

### Docker Configuration

Create custom `redis.conf`:
```bash
cat > redis.conf << 'EOF'
# Network
bind 0.0.0.0
port 6379

# Security
requirepass your_secure_password

# Memory
maxmemory 256mb
maxmemory-policy allkeys-lru

# Persistence (disabled for cache)
save ""
appendonly no

# Performance
tcp-backlog 511
timeout 300
tcp-keepalive 300

# Threading
io-threads 4
io-threads-do-reads yes
EOF
```

Mount in Docker Compose (already shown above).

---

## Running Redis

### Native Installation

```bash
# Start Redis
sudo systemctl start redis-server

# Stop Redis
sudo systemctl stop redis-server

# Restart Redis
sudo systemctl restart redis-server

# Check status
sudo systemctl status redis-server

# View logs
sudo tail -f /var/log/redis/redis-server.log

# Enable auto-start on boot
sudo systemctl enable redis-server
```

### Docker Installation

```bash
# Start container
docker start redis-cache

# Stop container
docker stop redis-cache

# Restart container
docker restart redis-cache

# View logs
docker logs -f redis-cache

# Execute commands in container
docker exec -it redis-cache redis-cli -a your_password
```

---

## Verification

### Check Redis Service

**Native Installation:**
```bash
# Check service status
sudo systemctl status redis-server

# Check if Redis is listening
sudo ss -tulpn | grep 6379

# Check process
ps aux | grep redis
```

**Docker Installation:**
```bash
# Check container status
docker ps | grep redis-cache

# Check container logs
docker logs redis-cache

# Check port binding
docker port redis-cache
```

### Test Redis Connection

#### Using redis-cli

```bash
# Local connection without password
redis-cli ping
# Expected: PONG

# With password
redis-cli -a your_password ping

# Remote connection
redis-cli -h your-vps-ip -p 6379 -a your_password ping
```

#### Interactive Session

```bash
# Connect to Redis
redis-cli -a your_password

# Inside redis-cli:
# Check server info
INFO

# Check memory usage
INFO memory

# Check statistics
INFO stats

# Set a test key
SET test_key "Hello Redis"

# Get the key
GET test_key

# Set key with expiration (TTL in seconds)
SETEX cache_key 3600 "This expires in 1 hour"

# Check TTL
TTL cache_key

# Delete key
DEL test_key
```

### Verify Configuration

```bash
# Connect to redis-cli
redis-cli -a your_password

# Check configuration
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
CONFIG GET requirepass

# Check server information
INFO server
```

### Performance Testing

```bash
# Basic benchmark
redis-benchmark -q -a your_password

# Specific tests (GET and SET)
redis-benchmark -t set,get -n 100000 -q -a your_password

# With multiple clients
redis-benchmark -t set,get -n 100000 -c 50 -q -a your_password

# Pipeline tests (more realistic)
redis-benchmark -t set,get -n 100000 -P 16 -q -a your_password

# Custom test
redis-benchmark -a your_password -n 100000 -d 256 -P 16 -q
```

**Expected results (on typical hardware):**
- SET: 50,000+ ops/sec
- GET: 70,000+ ops/sec
- With pipelining: 200,000+ ops/sec

### Monitor Real-time Activity

```bash
# Real-time command monitoring
redis-cli -a your_password MONITOR

# Get statistics
redis-cli -a your_password INFO stats

# Check slow log
redis-cli -a your_password SLOWLOG GET 10

# Check connected clients
redis-cli -a your_password CLIENT LIST
```

---

## Firewall Configuration

### UFW (Ubuntu Firewall)

```bash
# Allow Redis from specific IP
sudo ufw allow from <trusted-ip> to any port 6379

# Allow from application server subnet
sudo ufw allow from 10.0.0.0/24 to any port 6379

# For local-only access (no firewall rule needed)
# Just bind to 127.0.0.1 in redis.conf

# Check firewall status
sudo ufw status
```

### iptables

```bash
# Allow Redis from specific IP
sudo iptables -A INPUT -p tcp -s <trusted-ip> --dport 6379 -j ACCEPT

# Drop all other Redis connections
sudo iptables -A INPUT -p tcp --dport 6379 -j DROP

# Save rules
sudo netfilter-persistent save
```

---

## Next Steps

After completing the setup:

1. **Configure Backups**: See [Backup & Restore Guide](./backup.md) (if using persistence)
2. **Performance Tuning**: See [Performance Guide](./performance.md)
3. **Security Hardening**: See [Security Guide](./security.md)
4. **Regular Maintenance**: See [Maintenance Guide](./maintenance.md)

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

