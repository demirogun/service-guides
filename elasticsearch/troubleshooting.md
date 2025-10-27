# Elasticsearch Troubleshooting Guide

Common issues and solutions.

---

## Connection Issues

### Cannot Connect

**Check if running:**
```bash
docker compose ps
docker logs es01
```

**Test connection:**
```bash
curl -u elastic:password http://localhost:9200
```

**Common fixes:**
- Verify ELASTIC_PASSWORD in `.env`
- Check port is exposed in docker-compose.yml
- Check firewall rules
- Ensure docker-network exists

---

## Performance Issues

### Slow Queries

**Check slow log:**
```bash
curl -u elastic:password "http://localhost:9200/_nodes/stats/indices/search?pretty"
```

**Enable slow log:**
```bash
curl -u elastic:password -X PUT "http://localhost:9200/my_index/_settings" -H 'Content-Type: application/json' -d '{
  "index.search.slowlog.threshold.query.warn": "10s",
  "index.search.slowlog.threshold.query.info": "5s",
  "index.search.slowlog.threshold.fetch.warn": "1s"
}'
```

### High Memory Usage

**Check heap usage:**
```bash
curl -u elastic:password "http://localhost:9200/_nodes/stats/jvm?pretty"
```

**Adjust JVM heap in docker-compose.yml:**
```yaml
environment:
  - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
```

---

## Cluster Health Issues

### Yellow Status

Normal for single-node cluster. Replica shards cannot be allocated.

**Disable replicas:**
```bash
curl -u elastic:password -X PUT "http://localhost:9200/_settings" -H 'Content-Type: application/json' -d '{
  "index": {
    "number_of_replicas": 0
  }
}'
```

### Red Status

**Check unassigned shards:**
```bash
curl -u elastic:password "http://localhost:9200/_cat/shards?v&h=index,shard,prirep,state,unassigned.reason"
```

**Try to allocate:**
```bash
curl -u elastic:password -X POST "http://localhost:9200/_cluster/reroute?retry_failed=true"
```

---

## Disk Space Issues

### Disk Full

**Check watermarks:**
```bash
curl -u elastic:password "http://localhost:9200/_cluster/settings?include_defaults=true&pretty" | grep watermark
```

**Temporary fix (increase watermark):**
```bash
curl -u elastic:password -X PUT "http://localhost:9200/_cluster/settings" -H 'Content-Type: application/json' -d '{
  "transient": {
    "cluster.routing.allocation.disk.watermark.low": "95%",
    "cluster.routing.allocation.disk.watermark.high": "98%"
  }
}'
```

**Permanent fix:** Delete old indices or increase disk space.

---

## Index Issues

### Index Corrupted

**Check index:**
```bash
docker exec es01 elasticsearch-shard check /usr/share/elasticsearch/data/indices/index_name
```

**Restore from snapshot:**
```bash
curl -u elastic:password -X DELETE "http://localhost:9200/corrupted_index"
curl -u elastic:password -X POST "http://localhost:9200/_snapshot/my_backup/snapshot_name/_restore" -H 'Content-Type: application/json' -d '{
  "indices": "corrupted_index"
}'
```

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

