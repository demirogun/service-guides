# PostgreSQL Backup & Restore Guide

Comprehensive guide for implementing backup strategies and disaster recovery for PostgreSQL databases.

---

## Table of Contents

- [Backup Strategies](#backup-strategies)
- [Logical Backups](#logical-backups)
- [Physical Backups](#physical-backups)
- [Automated Backup Scripts](#automated-backup-scripts)
- [Restore Procedures](#restore-procedures)
- [Best Practices](#best-practices)

---

## Backup Strategies

### Types of Backups

1. **Logical Backups** (pg_dump/pg_dumpall)
   - Creates SQL dump files
   - Portable across PostgreSQL versions
   - Slower for large databases
   - Can be selective (specific tables/schemas)

2. **Physical Backups** (File system level)
   - Copies data directory
   - Faster for large databases
   - Version-specific
   - Requires downtime or WAL archiving

3. **Continuous Archiving** (WAL Archiving)
   - Point-in-time recovery (PITR)
   - Minimal data loss
   - More complex setup
   - Best for production environments

### Backup Frequency Recommendations

| Environment | Full Backup | Incremental | Retention |
|-------------|-------------|-------------|-----------|
| Development | Weekly | - | 7 days |
| Staging | Daily | - | 14 days |
| Production | Daily | Hourly (WAL) | 30+ days |

---

## Logical Backups

### Using pg_dump

#### Single Database Backup

**SQL Format (Plain Text):**
```bash
# Basic backup
pg_dump -U postgres -h localhost ngbb_db > backup_$(date +%Y%m%d).sql

# Compressed backup (recommended)
pg_dump -U postgres -h localhost ngbb_db | gzip > backup_$(date +%Y%m%d).sql.gz
```

**Custom Format (Recommended for Large Databases):**
```bash
# Custom format with compression
pg_dump -U postgres -h localhost -Fc ngbb_db > backup_$(date +%Y%m%d).dump

# With parallel workers (faster for large databases)
pg_dump -U postgres -h localhost -Fc -j 4 ngbb_db > backup_$(date +%Y%m%d).dump
```

**Directory Format (Parallel Dump):**
```bash
# Create directory format backup
pg_dump -U postgres -h localhost -Fd -j 4 ngbb_db -f backup_$(date +%Y%m%d)
```

#### Backup Options

```bash
# Backup with specific options
pg_dump -U postgres -h localhost \
  --format=custom \
  --compress=9 \
  --verbose \
  --file=backup_$(date +%Y%m%d).dump \
  ngbb_db

# Options:
# --format=custom (-Fc): Custom format, allows parallel restore
# --compress=9 (-Z 9): Maximum compression (0-9)
# --verbose (-v): Show progress
# --file=filename (-f): Output file
```

#### Selective Backups

**Backup Specific Tables:**
```bash
pg_dump -U postgres -h localhost \
  -t table1 -t table2 \
  ngbb_db > specific_tables_backup.sql
```

**Backup Specific Schema:**
```bash
pg_dump -U postgres -h localhost \
  -n schema_name \
  ngbb_db > schema_backup.sql
```

**Exclude Specific Tables:**
```bash
pg_dump -U postgres -h localhost \
  --exclude-table=logs_table \
  --exclude-table=temp_data \
  ngbb_db > backup_without_logs.sql
```

#### Backup All Databases

```bash
# Backup all databases with pg_dumpall
pg_dumpall -U postgres -h localhost | gzip > all_databases_$(date +%Y%m%d).sql.gz

# Include roles and globals only
pg_dumpall -U postgres -h localhost --globals-only > globals_backup.sql
```

### Docker Backup Commands

**For Docker installations:**
```bash
# Backup from Docker container
docker exec postgresql-postgis pg_dump -U postgres ngbb_db | gzip > backup_$(date +%Y%m%d).sql.gz

# Custom format backup
docker exec postgresql-postgis pg_dump -U postgres -Fc ngbb_db > backup_$(date +%Y%m%d).dump

# All databases
docker exec postgresql-postgis pg_dumpall -U postgres | gzip > all_databases_$(date +%Y%m%d).sql.gz
```

---

## Physical Backups

### File System Backup

#### Stop Database for Backup (Cold Backup)

```bash
# Stop PostgreSQL
sudo systemctl stop postgresql

# Backup data directory
sudo tar -czf postgres_data_backup_$(date +%Y%m%d).tar.gz /var/lib/postgresql/18/main/

# Start PostgreSQL
sudo systemctl start postgresql
```

#### Online Backup (with pg_basebackup)

```bash
# Create backup directory
mkdir -p /backup/postgres/base

# Perform base backup
pg_basebackup -U postgres -h localhost \
  -D /backup/postgres/base/$(date +%Y%m%d) \
  -Ft -z -P

# Options:
# -D: Target directory
# -Ft: Tar format
# -z: Compress with gzip
# -P: Show progress
```

### Docker Volume Backup

```bash
# Stop container
docker stop postgresql-postgis

# Backup volume
docker run --rm \
  -v postgres_data:/data \
  -v /backup:/backup \
  alpine tar czf /backup/postgres_volume_$(date +%Y%m%d).tar.gz /data

# Start container
docker start postgresql-postgis
```

---

## Automated Backup Scripts

### Daily Backup Script

Create `/opt/scripts/postgres_backup.sh`:

```bash
#!/bin/bash
#############################################
# PostgreSQL Daily Backup Script
#############################################

# Configuration
BACKUP_DIR="/var/backups/postgresql"
DB_NAME="ngbb_db"
DB_USER="postgres"
DB_HOST="localhost"
RETENTION_DAYS=7

# Date formatting
DATE=$(date +%Y%m%d_%H%M%S)
DATE_DAY=$(date +%Y%m%d)

# Log file
LOG_FILE="/var/log/postgres_backup.log"

# Create backup directory
mkdir -p $BACKUP_DIR

# Function to log messages
log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log_message "Starting PostgreSQL backup..."

# Perform backup
pg_dump -U $DB_USER -h $DB_HOST -Fc $DB_NAME > $BACKUP_DIR/backup_${DATE}.dump

# Check if backup was successful
if [ $? -eq 0 ]; then
    log_message "Backup completed successfully: backup_${DATE}.dump"
    
    # Get backup file size
    BACKUP_SIZE=$(du -h $BACKUP_DIR/backup_${DATE}.dump | cut -f1)
    log_message "Backup size: $BACKUP_SIZE"
    
    # Delete old backups
    log_message "Removing backups older than $RETENTION_DAYS days..."
    find $BACKUP_DIR -name "backup_*.dump" -type f -mtime +$RETENTION_DAYS -delete
    
    log_message "Backup process completed successfully"
else
    log_message "ERROR: Backup failed!"
    exit 1
fi

# Optional: Upload to remote storage
# Example: aws s3 cp $BACKUP_DIR/backup_${DATE}.dump s3://your-bucket/postgres-backups/
```

Make script executable:
```bash
sudo chmod +x /opt/scripts/postgres_backup.sh
```

### Advanced Backup Script with Rotation

Create `/opt/scripts/postgres_backup_advanced.sh`:

```bash
#!/bin/bash
#############################################
# Advanced PostgreSQL Backup Script
# - Daily, Weekly, Monthly rotation
# - Compression
# - Email notifications
#############################################

# Configuration
BACKUP_BASE_DIR="/var/backups/postgresql"
DB_NAME="ngbb_db"
DB_USER="postgres"
DB_HOST="localhost"
EMAIL="admin@example.com"

# Retention periods
DAILY_RETENTION=7
WEEKLY_RETENTION=28
MONTHLY_RETENTION=365

# Date
DATE=$(date +%Y%m%d_%H%M%S)
DAY=$(date +%d)
DAY_OF_WEEK=$(date +%u)

# Determine backup type
if [ "$DAY" -eq 1 ]; then
    BACKUP_TYPE="monthly"
    BACKUP_DIR="$BACKUP_BASE_DIR/monthly"
    RETENTION=$MONTHLY_RETENTION
elif [ "$DAY_OF_WEEK" -eq 7 ]; then
    BACKUP_TYPE="weekly"
    BACKUP_DIR="$BACKUP_BASE_DIR/weekly"
    RETENTION=$WEEKLY_RETENTION
else
    BACKUP_TYPE="daily"
    BACKUP_DIR="$BACKUP_BASE_DIR/daily"
    RETENTION=$DAILY_RETENTION
fi

# Create directories
mkdir -p $BACKUP_DIR

# Log file
LOG_FILE="$BACKUP_BASE_DIR/backup.log"

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$BACKUP_TYPE] $1" | tee -a $LOG_FILE
}

log_message "Starting $BACKUP_TYPE backup..."

# Perform backup
BACKUP_FILE="$BACKUP_DIR/backup_${BACKUP_TYPE}_${DATE}.dump"
pg_dump -U $DB_USER -h $DB_HOST -Fc $DB_NAME > $BACKUP_FILE

if [ $? -eq 0 ]; then
    BACKUP_SIZE=$(du -h $BACKUP_FILE | cut -f1)
    log_message "Backup completed: $BACKUP_FILE ($BACKUP_SIZE)"
    
    # Cleanup old backups
    find $BACKUP_DIR -name "backup_${BACKUP_TYPE}_*.dump" -type f -mtime +$RETENTION -delete
    log_message "Removed backups older than $RETENTION days"
    
    # Send success email
    echo "PostgreSQL $BACKUP_TYPE backup completed successfully on $(hostname)" | \
        mail -s "PostgreSQL Backup Success - $BACKUP_TYPE" $EMAIL
else
    log_message "ERROR: Backup failed!"
    echo "PostgreSQL $BACKUP_TYPE backup FAILED on $(hostname)" | \
        mail -s "PostgreSQL Backup FAILED - $BACKUP_TYPE" $EMAIL
    exit 1
fi
```

### Backup to Remote Storage

**AWS S3 Example:**
```bash
#!/bin/bash
# Backup and upload to S3

BACKUP_FILE="backup_$(date +%Y%m%d).dump"
S3_BUCKET="s3://your-backup-bucket/postgres/"

# Create backup
pg_dump -U postgres -Fc ngbb_db > /tmp/$BACKUP_FILE

# Upload to S3
aws s3 cp /tmp/$BACKUP_FILE ${S3_BUCKET}${BACKUP_FILE}

# Cleanup local file
rm /tmp/$BACKUP_FILE
```

### Cron Job Setup

```bash
# Edit crontab
crontab -e

# Add backup jobs

# Daily backup at 2:00 AM
0 2 * * * /opt/scripts/postgres_backup.sh >> /var/log/postgres_backup.log 2>&1

# Advanced backup script at 2:30 AM
30 2 * * * /opt/scripts/postgres_backup_advanced.sh >> /var/log/postgres_backup.log 2>&1

# Weekly full backup (Sunday at 3:00 AM)
0 3 * * 0 /opt/scripts/postgres_weekly_backup.sh >> /var/log/postgres_backup.log 2>&1
```

---

## Restore Procedures

### Restore from SQL Dump

**Plain SQL File:**
```bash
# Restore entire database
psql -U postgres ngbb_db < backup_20241010.sql

# Restore with error handling
psql -U postgres ngbb_db < backup_20241010.sql 2>&1 | tee restore.log

# Restore compressed backup
gunzip -c backup_20241010.sql.gz | psql -U postgres ngbb_db
```

### Restore from Custom Format

**Using pg_restore:**
```bash
# Basic restore
pg_restore -U postgres -d ngbb_db backup_20241010.dump

# With options
pg_restore -U postgres -d ngbb_db \
  --verbose \
  --clean \
  --if-exists \
  --no-owner \
  --no-acl \
  backup_20241010.dump

# Parallel restore (faster)
pg_restore -U postgres -d ngbb_db -j 4 backup_20241010.dump
```

**Restore Options:**
- `--clean`: Drop existing objects before recreating
- `--if-exists`: Use IF EXISTS when dropping objects
- `--no-owner`: Don't restore ownership
- `--no-acl`: Don't restore access privileges
- `-j 4`: Use 4 parallel workers

### Restore Specific Tables

```bash
# List available tables in backup
pg_restore -U postgres --list backup_20241010.dump

# Restore specific table
pg_restore -U postgres -d ngbb_db \
  -t specific_table \
  backup_20241010.dump

# Restore multiple tables
pg_restore -U postgres -d ngbb_db \
  -t table1 -t table2 \
  backup_20241010.dump
```

### Restore to New Database

```bash
# Create new database
createdb -U postgres ngbb_db_restored

# Restore to new database
pg_restore -U postgres -d ngbb_db_restored backup_20241010.dump
```

### Docker Restore

```bash
# Restore SQL dump
gunzip -c backup_20241010.sql.gz | docker exec -i postgresql-postgis psql -U postgres ngbb_db

# Restore custom format
docker exec -i postgresql-postgis pg_restore -U postgres -d ngbb_db < backup_20241010.dump

# Or copy backup file into container first
docker cp backup_20241010.dump postgresql-postgis:/tmp/
docker exec postgresql-postgis pg_restore -U postgres -d ngbb_db /tmp/backup_20241010.dump
```

### Point-in-Time Recovery (PITR)

For systems with WAL archiving enabled:

```bash
# 1. Stop PostgreSQL
sudo systemctl stop postgresql

# 2. Backup current data (safety measure)
sudo mv /var/lib/postgresql/18/main /var/lib/postgresql/18/main.old

# 3. Restore base backup
sudo tar xzf postgres_base_backup.tar.gz -C /var/lib/postgresql/18/main

# 4. Create recovery.conf or recovery.signal (PostgreSQL 12+)
sudo -u postgres touch /var/lib/postgresql/18/main/recovery.signal

# 5. Configure recovery in postgresql.conf
restore_command = 'cp /var/lib/postgresql/18/wal_archive/%f %p'
recovery_target_time = '2024-10-10 12:00:00'

# 6. Start PostgreSQL
sudo systemctl start postgresql
```

---

## Best Practices

### Security

1. **Encrypt Backups:**
```bash
# Encrypt with GPG
pg_dump -U postgres -Fc ngbb_db | gpg -e -r your@email.com > backup_encrypted.dump.gpg

# Decrypt
gpg -d backup_encrypted.dump.gpg | pg_restore -U postgres -d ngbb_db
```

2. **Secure Backup Storage:**
   - Store backups on separate physical media
   - Use encrypted storage
   - Implement access controls
   - Keep offsite copies

### Testing

1. **Regular Restore Tests:**
```bash
# Test restore monthly
createdb test_restore
pg_restore -U postgres -d test_restore latest_backup.dump
# Verify data integrity
# Drop test database
dropdb test_restore
```

2. **Automated Verification:**
```bash
# Verify backup integrity
pg_restore --list backup.dump > /dev/null
if [ $? -eq 0 ]; then
    echo "Backup is valid"
else
    echo "Backup is corrupted!"
fi
```

### Monitoring

1. **Backup Monitoring Script:**
```bash
#!/bin/bash
# Check if backup completed today

BACKUP_DIR="/var/backups/postgresql"
ALERT_EMAIL="admin@example.com"

# Check for today's backup
if [ ! -f "$BACKUP_DIR/backup_$(date +%Y%m%d)*.dump" ]; then
    echo "WARNING: No backup found for today!" | \
        mail -s "PostgreSQL Backup Missing" $ALERT_EMAIL
fi
```

### Documentation

1. **Maintain Backup Inventory:**
   - Document backup locations
   - Track backup sizes and frequency
   - Record retention policies
   - Document restore procedures

2. **Recovery Time Objective (RTO):**
   - Test and document restore times
   - Plan for different disaster scenarios
   - Maintain recovery runbooks

### Optimization

1. **Compression:**
   - Use custom format with compression
   - Balance compression level vs. backup time
   - Monitor storage usage

2. **Parallel Operations:**
   - Use `-j` flag for parallel dump/restore
   - Match to available CPU cores
   - Monitor system load

3. **Incremental Backups:**
   - Implement WAL archiving for incremental backups
   - Reduce backup time for large databases
   - Enable point-in-time recovery

---

## Troubleshooting

### Common Backup Issues

**Issue: "Password authentication failed"**
```bash
# Solution: Use .pgpass file
echo "localhost:5432:*:postgres:your_password" > ~/.pgpass
chmod 600 ~/.pgpass
```

**Issue: "Out of disk space during backup"**
```bash
# Check available space
df -h

# Backup to different location with more space
pg_dump -U postgres -Fc ngbb_db -f /mnt/external/backup.dump
```

**Issue: "Backup taking too long"**
```bash
# Use parallel dump
pg_dump -U postgres -Fc -j 4 ngbb_db -f backup.dump

# Or use directory format
pg_dump -U postgres -Fd -j 4 ngbb_db -f backup_dir/
```

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

