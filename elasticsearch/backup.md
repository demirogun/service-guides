# Elasticsearch Backup & Restore Guide

Snapshot and restore strategies for Elasticsearch.

---

## Snapshot Repositories

### Create Snapshot Repository

**1. Create directory in container:**
```bash
docker exec -u root es01 mkdir -p /usr/share/elasticsearch/backup
docker exec -u root es01 chown elasticsearch:elasticsearch /usr/share/elasticsearch/backup
```

**2. Update docker-compose.yml:**
```yaml
volumes:
  - esdata01:/usr/share/elasticsearch/data
  - ./backup:/usr/share/elasticsearch/backup
```

**3. Register repository:**
```bash
curl -u elastic:password -X PUT "http://localhost:9200/_snapshot/my_backup" -H 'Content-Type: application/json' -d '{
  "type": "fs",
  "settings": {
    "location": "/usr/share/elasticsearch/backup",
    "compress": true
  }
}'
```

---

## Create Snapshots

### Manual Snapshot

```bash
# Create snapshot of all indices
curl -u elastic:password -X PUT "http://localhost:9200/_snapshot/my_backup/snapshot_$(date +%Y%m%d_%H%M%S)?wait_for_completion=true"

# Create snapshot of specific indices
curl -u elastic:password -X PUT "http://localhost:9200/_snapshot/my_backup/snapshot_1" -H 'Content-Type: application/json' -d '{
  "indices": "index1,index2",
  "ignore_unavailable": true,
  "include_global_state": false
}'
```

### List Snapshots

```bash
curl -u elastic:password "http://localhost:9200/_snapshot/my_backup/_all?pretty"
```

### Check Snapshot Status

```bash
curl -u elastic:password "http://localhost:9200/_snapshot/my_backup/snapshot_name?pretty"
```

---

## Automated Backups

### Backup Script

Create `/opt/scripts/elasticsearch_backup.sh`:
```bash
#!/bin/bash

ES_HOST="http://localhost:9200"
ES_USER="elastic"
ES_PASS="your_password"
SNAPSHOT_REPO="my_backup"
DATE=$(date +%Y%m%d_%H%M%S)
SNAPSHOT_NAME="snapshot_$DATE"

# Create snapshot
curl -u $ES_USER:$ES_PASS -X PUT "$ES_HOST/_snapshot/$SNAPSHOT_REPO/$SNAPSHOT_NAME?wait_for_completion=true"

# Delete snapshots older than 7 days
CUTOFF_DATE=$(date -d '7 days ago' +%s)

curl -u $ES_USER:$ES_PASS "$ES_HOST/_snapshot/$SNAPSHOT_REPO/_all" | jq -r '.snapshots[].snapshot' | while read snapshot; do
    SNAP_DATE=$(echo $snapshot | grep -oP '\d{8}_\d{6}')
    SNAP_TIMESTAMP=$(date -d "${SNAP_DATE:0:8} ${SNAP_DATE:9:2}:${SNAP_DATE:11:2}:${SNAP_DATE:13:2}" +%s)
    
    if [ $SNAP_TIMESTAMP -lt $CUTOFF_DATE ]; then
        echo "Deleting old snapshot: $snapshot"
        curl -u $ES_USER:$ES_PASS -X DELETE "$ES_HOST/_snapshot/$SNAPSHOT_REPO/$snapshot"
    fi
done
```

**Schedule with cron:**
```bash
0 2 * * * /opt/scripts/elasticsearch_backup.sh >> /var/log/elasticsearch_backup.log 2>&1
```

---

## Restore Procedures

### Restore All Indices

```bash
# Close indices first (if they exist)
curl -u elastic:password -X POST "http://localhost:9200/_all/_close"

# Restore snapshot
curl -u elastic:password -X POST "http://localhost:9200/_snapshot/my_backup/snapshot_name/_restore"

# Monitor restore progress
curl -u elastic:password "http://localhost:9200/_recovery?pretty"
```

### Restore Specific Indices

```bash
curl -u elastic:password -X POST "http://localhost:9200/_snapshot/my_backup/snapshot_name/_restore" -H 'Content-Type: application/json' -d '{
  "indices": "index1,index2",
  "ignore_unavailable": true,
  "include_global_state": false
}'
```

### Restore to Different Index Name

```bash
curl -u elastic:password -X POST "http://localhost:9200/_snapshot/my_backup/snapshot_name/_restore" -H 'Content-Type: application/json' -d '{
  "indices": "original_index",
  "rename_pattern": "(.+)",
  "rename_replacement": "restored_$1"
}'
```

---

## Docker Volume Backup

### Backup Docker Volume

```bash
# Stop Elasticsearch
docker compose stop es01

# Backup volume
docker run --rm \
  -v esdata01:/data \
  -v $(pwd)/backup:/backup \
  alpine tar czf /backup/esdata_$(date +%Y%m%d).tar.gz /data

# Start Elasticsearch
docker compose start es01
```

### Restore Docker Volume

```bash
# Stop and remove container
docker compose down

# Remove old volume (CAUTION!)
docker volume rm esdata01

# Create new volume
docker volume create esdata01

# Restore data
docker run --rm \
  -v esdata01:/data \
  -v $(pwd)/backup:/backup \
  alpine tar xzf /backup/esdata_20241010.tar.gz -C /

# Start Elasticsearch
docker compose up -d
```

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

