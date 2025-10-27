# Elasticsearch Maintenance Guide

Essential maintenance tasks for Elasticsearch.

---

## Index Management

### List Indices

```bash
# List all indices
curl -u elastic:password "http://localhost:9200/_cat/indices?v"

# With sorting by size
curl -u elastic:password "http://localhost:9200/_cat/indices?v&s=store.size:desc"
```

### Delete Old Indices

```bash
# Delete specific index
curl -u elastic:password -X DELETE "http://localhost:9200/old_index"

# Delete indices matching pattern
curl -u elastic:password -X DELETE "http://localhost:9200/logs-2023-*"
```

### Force Merge

```bash
# Force merge an index (optimize segments)
curl -u elastic:password -X POST "http://localhost:9200/my_index/_forcemerge?max_num_segments=1"

# Force merge all indices
curl -u elastic:password -X POST "http://localhost:9200/_forcemerge?max_num_segments=1"
```

### Reindex

```bash
curl -u elastic:password -X POST "http://localhost:9200/_reindex" -H 'Content-Type: application/json' -d '{
  "source": {
    "index": "old_index"
  },
  "dest": {
    "index": "new_index"
  }
}'
```

---

## Cluster Maintenance

### Check Cluster Health

```bash
curl -u elastic:password "http://localhost:9200/_cluster/health?pretty"

# Detailed health
curl -u elastic:password "http://localhost:9200/_cluster/health?level=indices&pretty"
```

### Monitor Cluster Stats

```bash
# Cluster stats
curl -u elastic:password "http://localhost:9200/_cluster/stats?pretty"

# Node stats
curl -u elastic:password "http://localhost:9200/_nodes/stats?pretty"
```

### Clear Cache

```bash
# Clear all caches
curl -u elastic:password -X POST "http://localhost:9200/_cache/clear"

# Clear specific index cache
curl -u elastic:password -X POST "http://localhost:9200/my_index/_cache/clear"
```

---

## Disk Space Management

### Check Disk Usage

```bash
# Index sizes
curl -u elastic:password "http://localhost:9200/_cat/indices?v&h=index,store.size&s=store.size:desc"

# Shard allocation
curl -u elastic:password "http://localhost:9200/_cat/allocation?v"
```

### Cleanup Strategies

**1. Index Lifecycle Management (ILM):**
```bash
curl -u elastic:password -X PUT "http://localhost:9200/_ilm/policy/cleanup_policy" -H 'Content-Type: application/json' -d '{
  "policy": {
    "phases": {
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}'
```

**2. Automated cleanup script:**
```bash
#!/bin/bash
# Delete indices older than 30 days

ES_HOST="http://localhost:9200"
ES_USER="elastic"
ES_PASS="your_password"
DAYS=30

curl -u $ES_USER:$ES_PASS "$ES_HOST/_cat/indices?h=index" | while read index; do
    # Extract date from index name (assumes format: logs-2024-01-01)
    if [[ $index =~ logs-([0-9]{4}-[0-9]{2}-[0-9]{2}) ]]; then
        INDEX_DATE="${BASH_REMATCH[1]}"
        CUTOFF_DATE=$(date -d "$DAYS days ago" +%Y-%m-%d)
        
        if [[ "$INDEX_DATE" < "$CUTOFF_DATE" ]]; then
            echo "Deleting old index: $index"
            curl -u $ES_USER:$ES_PASS -X DELETE "$ES_HOST/$index"
        fi
    fi
done
```

---

## Updates and Upgrades

### Update Docker Image

```bash
# Update STACK_VERSION in .env
STACK_VERSION=8.15.0

# Pull new image
docker compose pull

# Recreate containers
docker compose up -d --force-recreate
```

### Check Version

```bash
curl -u elastic:password "http://localhost:9200"
```

---

## Monitoring

### Health Check Script

```bash
#!/bin/bash

ES_HOST="http://localhost:9200"
ES_USER="elastic"
ES_PASS="your_password"

# Check if Elasticsearch is responding
if ! curl -s -u $ES_USER:$ES_PASS $ES_HOST > /dev/null; then
    echo "ERROR: Elasticsearch not responding"
    exit 1
fi

# Check cluster health
HEALTH=$(curl -s -u $ES_USER:$ES_PASS "$ES_HOST/_cluster/health" | jq -r '.status')

if [ "$HEALTH" != "green" ] && [ "$HEALTH" != "yellow" ]; then
    echo "WARNING: Cluster health is $HEALTH"
fi

# Check disk usage
DISK_USAGE=$(df -h | grep '/var/lib/docker' | awk '{print $5}' | sed 's/%//')

if [ $DISK_USAGE -gt 80 ]; then
    echo "WARNING: Disk usage above 80%: ${DISK_USAGE}%"
fi

echo "Elasticsearch health check passed"
```

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

