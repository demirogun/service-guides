# MinIO Backup & Restore Guide

Bucket backup and disaster recovery strategies.

---

## Backup Strategies

### 1. MinIO Client (mc) Backup

```bash
# Mirror bucket to local directory
mc mirror myminio/my-bucket /backup/my-bucket

# Mirror with versioning
mc mirror --preserve myminio/my-bucket /backup/my-bucket

# Automated backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
mc mirror myminio/important-bucket /backup/$DATE/important-bucket
```

### 2. Volume Backup

```bash
# Stop MinIO temporarily
docker stop efloraofturkiye-minio

# Backup Docker volume
docker run --rm \
  -v minio-data:/data \
  -v /backup/minio:/backup \
  alpine tar czf /backup/minio-backup-$(date +%Y%m%d).tar.gz /data

# Start MinIO
docker start efloraofturkiye-minio
```

### 3. Bucket Replication

**Set up replication to another MinIO instance:**

```bash
# Configure remote alias
mc alias set remote https://remote-s3.example.com admin password

# Enable versioning on source
mc version enable myminio/source-bucket

# Enable versioning on destination
mc version enable remote/dest-bucket

# Setup replication
mc replicate add myminio/source-bucket \
  --remote-bucket https://remote-s3.example.com/dest-bucket \
  --replicate "delete,delete-marker"
```

---

## Automated Backup Script

Create `/opt/scripts/minio_backup.sh`:

```bash
#!/bin/bash

MC_ALIAS="myminio"
BUCKETS="bucket1 bucket2 bucket3"
BACKUP_DIR="/backup/minio"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=7

mkdir -p $BACKUP_DIR

for bucket in $BUCKETS; do
    echo "Backing up $bucket..."
    mc mirror --preserve $MC_ALIAS/$bucket $BACKUP_DIR/$DATE/$bucket
    
    # Create compressed archive
    tar czf $BACKUP_DIR/$DATE/$bucket.tar.gz -C $BACKUP_DIR/$DATE $bucket
    rm -rf $BACKUP_DIR/$DATE/$bucket
done

# Delete backups older than retention period
find $BACKUP_DIR -type f -mtime +$RETENTION_DAYS -delete

echo "Backup completed: $DATE"
```

**Schedule with cron:**
```bash
0 2 * * * /opt/scripts/minio_backup.sh >> /var/log/minio_backup.log 2>&1
```

---

## Restore Procedures

### Restore Single Bucket

```bash
# Restore from backup directory
mc mirror /backup/20241010/my-bucket myminio/my-bucket

# Restore from archive
tar xzf /backup/20241010/my-bucket.tar.gz -C /tmp
mc mirror /tmp/my-bucket myminio/my-bucket
```

### Restore Docker Volume

```bash
# Stop MinIO
docker stop efloraofturkiye-minio

# Restore volume
docker run --rm \
  -v minio-data:/data \
  -v /backup/minio:/backup \
  alpine sh -c "cd / && tar xzf /backup/minio-backup-20241010.tar.gz"

# Start MinIO
docker start efloraofturkiye-minio
```

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

