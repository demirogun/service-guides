# Redis Backup & Restore Guide

Guide for implementing backup strategies for Redis when persistence is enabled.

---

## Table of Contents

- [Backup Strategies](#backup-strategies)
- [RDB Snapshots](#rdb-snapshots)
- [AOF Persistence](#aof-persistence)
- [Automated Backups](#automated-backups)
- [Restore Procedures](#restore-procedures)
- [Best Practices](#best-practices)

---

## Backup Strategies

### Understanding Redis Persistence

Redis offers two persistence options:

1. **RDB (Redis Database)**: Point-in-time snapshots
   - Compact, single-file backups
   - Faster restart times
   - Data loss possible between snapshots
   - Good for backups

2. **AOF (Append Only File)**: Log of write operations
   - More durable (less data loss)
   - Larger file sizes
   - Slower restart times
   - Good for data durability

3. **Both RDB + AOF**: Maximum durability
   - Best of both worlds
   - More disk space required
   - Recommended for production

### Backup Frequency Recommendations

| Environment | Method | Frequency | Retention |
|-------------|--------|-----------|-----------|
| Pure Cache | None | - | - |
| Development | RDB | Daily | 7 days |
| Staging | RDB + AOF | Hourly | 14 days |
| Production | RDB + AOF | Continuous | 30+ days |

**Note**: If Redis is used purely for caching (no persistence needed), backups are not necessary.

---

## RDB Snapshots

### Configure RDB Snapshots

**Edit redis.conf:**
```conf
# Save snapshots based on time and changes
save 900 1      # Save after 900 seconds if at least 1 key changed
save 300 10     # Save after 300 seconds if at least 10 keys changed
save 60 10000   # Save after 60 seconds if at least 10000 keys changed

# Snapshot filename
dbfilename dump.rdb

# Directory for snapshots
dir /var/lib/redis

# Compression
rdbcompression yes

# Checksum
rdbchecksum yes
```

### Manual Snapshot Creation

```bash
# Create snapshot immediately (background)
redis-cli -a your_password BGSAVE

# Check if save is in progress
redis-cli -a your_password LASTSAVE

# Blocking save (not recommended for production)
redis-cli -a your_password SAVE
```

### Automated RDB Backup Script

Create `/opt/scripts/redis_backup.sh`:

```bash
#!/bin/bash
#############################################
# Redis RDB Backup Script
#############################################

# Configuration
BACKUP_DIR="/var/backups/redis"
REDIS_DIR="/var/lib/redis"
REDIS_PASSWORD="your_password"
RETENTION_DAYS=7

# Date formatting
DATE=$(date +%Y%m%d_%H%M%S)

# Log file
LOG_FILE="/var/log/redis_backup.log"

# Create backup directory
mkdir -p $BACKUP_DIR

# Function to log messages
log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log_message "Starting Redis backup..."

# Trigger background save
redis-cli -a $REDIS_PASSWORD BGSAVE

# Wait for save to complete
sleep 2
while [ $(redis-cli -a $REDIS_PASSWORD INFO persistence | grep rdb_bgsave_in_progress | cut -d: -f2 | tr -d '\r') -eq 1 ]
do
    log_message "Waiting for BGSAVE to complete..."
    sleep 2
done

# Check if save was successful
if [ -f "$REDIS_DIR/dump.rdb" ]; then
    # Copy dump file
    cp $REDIS_DIR/dump.rdb $BACKUP_DIR/dump_$DATE.rdb
    
    BACKUP_SIZE=$(du -h $BACKUP_DIR/dump_$DATE.rdb | cut -f1)
    log_message "Backup completed successfully: dump_$DATE.rdb ($BACKUP_SIZE)"
    
    # Compress backup
    gzip $BACKUP_DIR/dump_$DATE.rdb
    log_message "Backup compressed: dump_$DATE.rdb.gz"
    
    # Delete old backups
    log_message "Removing backups older than $RETENTION_DAYS days..."
    find $BACKUP_DIR -name "dump_*.rdb.gz" -type f -mtime +$RETENTION_DAYS -delete
    
    log_message "Backup process completed successfully"
else
    log_message "ERROR: dump.rdb file not found!"
    exit 1
fi
```

Make executable:
```bash
sudo chmod +x /opt/scripts/redis_backup.sh
```

### Schedule with Cron

```bash
# Edit crontab
crontab -e

# Daily backup at 3:00 AM
0 3 * * * /opt/scripts/redis_backup.sh >> /var/log/redis_backup.log 2>&1

# Hourly backup
0 * * * * /opt/scripts/redis_backup.sh >> /var/log/redis_backup.log 2>&1
```

---

## AOF Persistence

### Configure AOF

**Edit redis.conf:**
```conf
# Enable AOF
appendonly yes

# AOF filename
appendfilename "appendonly.aof"

# Fsync policy
appendfsync everysec  # Options: always, everysec, no

# Automatic AOF rewrite
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# AOF rewrite
no-appendfsync-on-rewrite no
```

**Fsync Options:**
- **always**: Safest, slowest (fsync every command)
- **everysec**: Good balance (fsync every second)
- **no**: Fastest, least safe (OS controls fsync)

### Manual AOF Operations

```bash
# Trigger AOF rewrite
redis-cli -a your_password BGREWRITEAOF

# Check AOF status
redis-cli -a your_password INFO persistence
```

### Backup AOF File

```bash
#!/bin/bash
# AOF Backup Script

BACKUP_DIR="/var/backups/redis"
REDIS_DIR="/var/lib/redis"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR

# Trigger rewrite for cleaner AOF
redis-cli -a your_password BGREWRITEAOF
sleep 5

# Copy AOF file
if [ -f "$REDIS_DIR/appendonly.aof" ]; then
    cp $REDIS_DIR/appendonly.aof $BACKUP_DIR/appendonly_$DATE.aof
    gzip $BACKUP_DIR/appendonly_$DATE.aof
    echo "AOF backup completed: appendonly_$DATE.aof.gz"
fi

# Cleanup old backups
find $BACKUP_DIR -name "appendonly_*.aof.gz" -type f -mtime +7 -delete
```

---

## Automated Backups

### Combined RDB + AOF Backup

Create `/opt/scripts/redis_full_backup.sh`:

```bash
#!/bin/bash
#############################################
# Redis Full Backup (RDB + AOF)
#############################################

BACKUP_DIR="/var/backups/redis"
REDIS_DIR="/var/lib/redis"
REDIS_PASSWORD="your_password"
DATE=$(date +%Y%m%d_%H%M%S)
LOG_FILE="/var/log/redis_backup.log"

mkdir -p $BACKUP_DIR

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log_message "Starting full Redis backup..."

# Backup RDB
log_message "Creating RDB snapshot..."
redis-cli -a $REDIS_PASSWORD BGSAVE
sleep 2

while [ $(redis-cli -a $REDIS_PASSWORD INFO persistence | grep rdb_bgsave_in_progress | cut -d: -f2 | tr -d '\r') -eq 1 ]
do
    sleep 2
done

if [ -f "$REDIS_DIR/dump.rdb" ]; then
    cp $REDIS_DIR/dump.rdb $BACKUP_DIR/dump_$DATE.rdb
    gzip $BACKUP_DIR/dump_$DATE.rdb
    log_message "RDB backup completed"
fi

# Backup AOF
if [ -f "$REDIS_DIR/appendonly.aof" ]; then
    log_message "Backing up AOF..."
    redis-cli -a $REDIS_PASSWORD BGREWRITEAOF
    sleep 5
    cp $REDIS_DIR/appendonly.aof $BACKUP_DIR/appendonly_$DATE.aof
    gzip $BACKUP_DIR/appendonly_$DATE.aof
    log_message "AOF backup completed"
fi

# Upload to remote storage (optional)
# aws s3 sync $BACKUP_DIR s3://your-bucket/redis-backups/

# Cleanup old backups
find $BACKUP_DIR -name "*.gz" -type f -mtime +7 -delete

log_message "Full backup completed successfully"
```

### Docker Volume Backup

```bash
#!/bin/bash
# Docker Redis Backup

CONTAINER_NAME="redis-cache"
BACKUP_DIR="/backup/redis"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR

# Stop container temporarily
docker stop $CONTAINER_NAME

# Backup volume
docker run --rm \
  -v redis_data:/data \
  -v $BACKUP_DIR:/backup \
  alpine tar czf /backup/redis_volume_$DATE.tar.gz /data

# Start container
docker start $CONTAINER_NAME

echo "Docker volume backup completed: redis_volume_$DATE.tar.gz"
```

---

## Restore Procedures

### Restore from RDB

**Native Installation:**
```bash
# Stop Redis
sudo systemctl stop redis-server

# Backup current data
sudo mv /var/lib/redis/dump.rdb /var/lib/redis/dump.rdb.old

# Copy backup file
sudo cp /var/backups/redis/dump_20241010.rdb /var/lib/redis/dump.rdb

# Or extract from compressed backup
gunzip -c /var/backups/redis/dump_20241010.rdb.gz > /var/lib/redis/dump.rdb

# Set ownership
sudo chown redis:redis /var/lib/redis/dump.rdb

# Start Redis
sudo systemctl start redis-server

# Verify
redis-cli -a your_password DBSIZE
```

**Docker Installation:**
```bash
# Stop container
docker stop redis-cache

# Remove container
docker rm redis-cache

# Extract backup to volume
docker run --rm \
  -v redis_data:/data \
  -v /var/backups/redis:/backup \
  alpine sh -c "gunzip -c /backup/dump_20241010.rdb.gz > /data/dump.rdb"

# Recreate container
docker run -d \
  --name redis-cache \
  -p 6379:6379 \
  -v redis_data:/data \
  --restart unless-stopped \
  redis:7 redis-server --requirepass your_password
```

### Restore from AOF

```bash
# Stop Redis
sudo systemctl stop redis-server

# Backup current AOF
sudo mv /var/lib/redis/appendonly.aof /var/lib/redis/appendonly.aof.old

# Restore from backup
gunzip -c /var/backups/redis/appendonly_20241010.aof.gz > /var/lib/redis/appendonly.aof

# Set ownership
sudo chown redis:redis /var/lib/redis/appendonly.aof

# Start Redis
sudo systemctl start redis-server
```

### Verify Restore

```bash
# Connect to Redis
redis-cli -a your_password

# Check number of keys
DBSIZE

# List some keys
KEYS *

# Check specific data
GET some_key
```

---

## Best Practices

### 1. Test Backups Regularly

```bash
#!/bin/bash
# Test restore on separate Redis instance

# Start test Redis on different port
redis-server --port 6380 --dir /tmp/redis-test &

# Restore backup
redis-cli -p 6380 SHUTDOWN NOSAVE
cp /var/backups/redis/dump_latest.rdb /tmp/redis-test/dump.rdb
redis-server --port 6380 --dir /tmp/redis-test &

# Verify
redis-cli -p 6380 DBSIZE

# Cleanup
redis-cli -p 6380 SHUTDOWN
```

### 2. Backup Verification

```bash
# Verify RDB file integrity
redis-check-rdb /var/backups/redis/dump_20241010.rdb

# Verify AOF file integrity
redis-check-aof /var/backups/redis/appendonly_20241010.aof

# Repair AOF if needed
redis-check-aof --fix /var/lib/redis/appendonly.aof
```

### 3. Offsite Backups

```bash
# Sync to remote server
rsync -avz --delete /var/backups/redis/ backup-server:/backups/redis/

# Upload to cloud storage (AWS S3)
aws s3 sync /var/backups/redis/ s3://your-bucket/redis-backups/

# Upload to cloud storage (Google Cloud Storage)
gsutil rsync -r /var/backups/redis/ gs://your-bucket/redis-backups/
```

### 4. Encryption

```bash
# Encrypt backup
gpg -e -r your@email.com /var/backups/redis/dump_20241010.rdb

# Decrypt
gpg -d /var/backups/redis/dump_20241010.rdb.gpg > dump.rdb
```

### 5. Monitoring Backups

```bash
#!/bin/bash
# Check if backup exists for today

BACKUP_DIR="/var/backups/redis"
TODAY=$(date +%Y%m%d)

if ! ls $BACKUP_DIR/dump_${TODAY}*.rdb.gz 1> /dev/null 2>&1; then
    echo "WARNING: No Redis backup found for today!" | \
        mail -s "Redis Backup Missing" admin@example.com
fi
```

---

<div align="center">

**[Back to Redis Guide](./README.md)** • **[View All Services](../README.md)**

</div>

