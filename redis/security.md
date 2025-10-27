# Redis Security Guide

Security best practices and hardening guidelines for Redis.

---

## Table of Contents

- [Authentication](#authentication)
- [Network Security](#network-security)
- [Command Security](#command-security)
- [Data Protection](#data-protection)
- [Monitoring and Auditing](#monitoring-and-auditing)
- [Security Checklist](#security-checklist)

---

## Authentication

### Password Protection

**Set Strong Password:**
```bash
# Generate strong password
openssl rand -base64 32

# Set password in redis.conf
sudo nano /etc/redis/redis.conf
requirepass your_very_strong_password_here

# Or set dynamically
redis-cli CONFIG SET requirepass "your_strong_password"
```

**Use Password:**
```bash
# Connect with password
redis-cli -a your_password

# Or authenticate after connecting
redis-cli
AUTH your_password

# In applications
# Python: Redis(host='localhost', password='your_password')
# Node.js: createClient({password: 'your_password'})
```

### ACL (Access Control Lists) - Redis 6+

**Create Users with Limited Access:**
```bash
# Create read-only user
ACL SETUSER readonly on >password ~cached:* +get +ttl +exists

# Create write user
ACL SETUSER writeuser on >password ~data:* +get +set +del +expire

# Create admin user
ACL SETUSER admin on >strongpassword ~* +@all

# List users
ACL LIST

# Check current user
ACL WHOAMI
```

**Common ACL Patterns:**
```bash
# Read-only user
ACL SETUSER reader on >pass ~* +@read

# Cache user (no admin commands)
ACL SETUSER cacheuser on >pass ~* +@all -@dangerous

# Monitor user
ACL SETUSER monitor on >pass ~* +info +ping +client +cluster
```

**Save ACL Configuration:**
```bash
# Save to redis.conf
ACL SAVE

# Or configure in aclfile
# In redis.conf:
aclfile /etc/redis/users.acl
```

---

## Network Security

### Bind to Specific Interface

```bash
# Edit redis.conf
sudo nano /etc/redis/redis.conf

# Bind to localhost only (most secure for local apps)
bind 127.0.0.1 ::1

# Bind to specific private IP
bind 127.0.0.1 10.0.0.5

# Bind to all interfaces (use with caution + firewall)
bind 0.0.0.0

# Protected mode (enabled by default)
protected-mode yes
```

### Change Default Port

```bash
# Security through obscurity (not primary security)
port 6380  # Instead of default 6379

# Update firewall rules accordingly
sudo ufw allow 6380/tcp
```

### Firewall Configuration

**UFW (Ubuntu):**
```bash
# Allow from specific IP only
sudo ufw allow from 192.168.1.100 to any port 6379

# Allow from subnet
sudo ufw allow from 10.0.0.0/24 to any port 6379

# Deny from everywhere else (default)
sudo ufw default deny incoming

# Check rules
sudo ufw status numbered
```

**iptables:**
```bash
# Allow from specific IP
sudo iptables -A INPUT -p tcp -s 192.168.1.100 --dport 6379 -j ACCEPT

# Drop all other Redis traffic
sudo iptables -A INPUT -p tcp --dport 6379 -j DROP

# Save rules
sudo netfilter-persistent save
```

### SSL/TLS (Redis 6+)

**Generate Certificates:**
```bash
# Generate CA
openssl genrsa -out ca-key.pem 4096
openssl req -new -x509 -days 365 -key ca-key.pem -out ca-cert.pem

# Generate server certificate
openssl genrsa -out redis-key.pem 4096
openssl req -new -key redis-key.pem -out redis-req.pem
openssl x509 -req -in redis-req.pem -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out redis-cert.pem -days 365
```

**Configure Redis SSL:**
```conf
# redis.conf
port 0  # Disable non-TLS port
tls-port 6379
tls-cert-file /etc/redis/ssl/redis-cert.pem
tls-key-file /etc/redis/ssl/redis-key.pem
tls-ca-cert-file /etc/redis/ssl/ca-cert.pem
tls-auth-clients no  # Or 'yes' for client cert verification
```

**Connect with SSL:**
```bash
redis-cli --tls --cert /path/to/client-cert.pem --key /path/to/client-key.pem --cacert /path/to/ca-cert.pem -a password
```

---

## Command Security

### Rename Dangerous Commands

```bash
# Edit redis.conf
sudo nano /etc/redis/redis.conf

# Rename dangerous commands
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command CONFIG "CONFIG_a9b8c7d6e5f4"
rename-command SHUTDOWN ""
rename-command BGREWRITEAOF ""
rename-command BGSAVE ""
rename-command SAVE ""
rename-command DEBUG ""
rename-command KEYS ""

# Restart Redis
sudo systemctl restart redis-server
```

**Use renamed commands:**
```bash
# Original command won't work
redis-cli -a password CONFIG GET maxmemory
# Error: unknown command

# Use renamed version
redis-cli -a password CONFIG_a9b8c7d6e5f4 GET maxmemory
```

### Disable Dangerous Commands

**Using ACL:**
```bash
# Disable commands for specific user
ACL SETUSER cacheuser on >pass ~* +@all -flushdb -flushall -shutdown -config -keys

# Disable dangerous command categories
ACL SETUSER appuser on >pass ~* +@all -@dangerous -@admin
```

---

## Data Protection

### Encryption at Rest

**Filesystem Encryption:**
```bash
# Use LUKS for disk encryption
sudo cryptsetup luksFormat /dev/sdb
sudo cryptsetup luksOpen /dev/sdb redis_data
sudo mkfs.ext4 /dev/mapper/redis_data
sudo mount /dev/mapper/redis_data /var/lib/redis
```

**Application-Level Encryption:**
```python
from cryptography.fernet import Fernet
import redis

# Generate key
key = Fernet.generate_key()
cipher = Fernet(key)

# Encrypt before storing
data = "sensitive data"
encrypted = cipher.encrypt(data.encode())
r.set('secure:key', encrypted)

# Decrypt when reading
encrypted_data = r.get('secure:key')
decrypted = cipher.decrypt(encrypted_data).decode()
```

### Secure Backups

```bash
# Encrypt backup with GPG
redis-cli -a password BGSAVE
sleep 5
gpg -e -r admin@example.com /var/lib/redis/dump.rdb

# Encrypt with password
openssl enc -aes-256-cbc -salt -in dump.rdb -out dump.rdb.enc -k your_password

# Decrypt
openssl enc -d -aes-256-cbc -in dump.rdb.enc -out dump.rdb -k your_password
```

### Secure Credentials Management

**Use Environment Variables:**
```bash
# Don't hardcode passwords
export REDIS_PASSWORD="your_password"

# In Python
import os
redis_password = os.environ.get('REDIS_PASSWORD')
```

**Use Secrets Manager:**
```python
# AWS Secrets Manager example
import boto3
import json

def get_redis_password():
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId='redis/password')
    return json.loads(response['SecretString'])['password']
```

---

## Monitoring and Auditing

### Enable Command Logging

```bash
# Edit redis.conf
sudo nano /etc/redis/redis.conf

# Set log level
loglevel notice  # Or 'verbose' for more details

# Log file location
logfile /var/log/redis/redis-server.log

# Log all commands (use carefully, impacts performance)
# Enable via monitoring (not in config)
redis-cli -a password MONITOR > /var/log/redis/commands.log &
```

### Monitor Failed Authentication

```bash
#!/bin/bash
# Monitor failed auth attempts

LOG_FILE="/var/log/redis/redis-server.log"

# Check for authentication failures
grep -i "authentication failed" $LOG_FILE | tail -20

# Alert if too many failures
FAILED_COUNT=$(grep -i "authentication failed" $LOG_FILE | grep "$(date +%Y-%m-%d)" | wc -l)

if [ $FAILED_COUNT -gt 10 ]; then
    echo "WARNING: $FAILED_COUNT failed authentication attempts today!" | \
        mail -s "Redis Security Alert" admin@example.com
fi
```

### Track Configuration Changes

```bash
# Monitor CONFIG SET commands
redis-cli -a password MONITOR | grep CONFIG

# Log configuration changes
redis-cli -a password INFO server > /var/log/redis/config_$(date +%Y%m%d).log
```

### Connection Monitoring

```bash
# Monitor connected clients
redis-cli -a password CLIENT LIST

# Track connections over time
watch -n 5 'redis-cli -a password INFO clients'

# Alert on suspicious connections
redis-cli -a password CLIENT LIST | grep -v "127.0.0.1" | mail -s "External Redis Connection" admin@example.com
```

---

## Security Checklist

### Essential Security Measures

- [ ] **Strong password** configured (requirepass)
- [ ] **Bind to specific IP** (not 0.0.0.0 unless necessary)
- [ ] **Firewall rules** configured (UFW/iptables)
- [ ] **Protected mode** enabled
- [ ] **Dangerous commands** renamed or disabled
- [ ] **Default port changed** (optional but recommended)
- [ ] **Run as non-root** user (redis user)
- [ ] **File permissions** secured (600 for config files)
- [ ] **Regular updates** applied
- [ ] **Monitoring** configured

### Advanced Security Measures

- [ ] **ACL** configured with limited user permissions (Redis 6+)
- [ ] **SSL/TLS** enabled for all connections
- [ ] **Client certificate** authentication enabled
- [ ] **Encryption at rest** implemented
- [ ] **Encrypted backups** configured
- [ ] **Secrets manager** used for credentials
- [ ] **Network segmentation** (private subnet)
- [ ] **Rate limiting** implemented at application level
- [ ] **Audit logging** enabled
- [ ] **Security scanning** automated
- [ ] **Incident response** plan documented

### Production Security

- [ ] **No external exposure** (local only or VPN)
- [ ] **Connection pooling** properly configured
- [ ] **Maximum connections** limit set
- [ ] **Timeout** configured to prevent resource exhaustion
- [ ] **Memory limit** set (maxmemory)
- [ ] **Persistence** configured appropriately
- [ ] **Backup encryption** enabled
- [ ] **Disaster recovery** plan tested
- [ ] **Security updates** automated
- [ ] **Penetration testing** completed

---

## Security Best Practices

### Network Security

1. **Never expose Redis to the internet**
2. **Use private networks/VPNs** for remote access
3. **Implement firewall rules** at network and host level
4. **Enable SSL/TLS** for all connections
5. **Use jump boxes** for administrative access

### Authentication

1. **Use strong, random passwords** (32+ characters)
2. **Implement ACLs** with principle of least privilege
3. **Rotate passwords** regularly
4. **Never commit passwords** to version control
5. **Use secrets managers** for credential storage

### Operational Security

1. **Run Redis as dedicated user** (not root)
2. **Limit file permissions** on config files
3. **Disable or rename** dangerous commands
4. **Regular security audits** and updates
5. **Monitor logs** for suspicious activity
6. **Implement backup encryption**
7. **Test disaster recovery** procedures

### Application Security

1. **Validate all input** before storing in Redis
2. **Implement rate limiting** to prevent abuse
3. **Use connection pooling** with limits
4. **Handle errors** without exposing system info
5. **Implement proper timeout** handling
6. **Use prepared statements** style interfaces
7. **Never concatenate** user input into commands

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

