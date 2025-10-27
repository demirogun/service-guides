# Elasticsearch Performance Guide

Optimization strategies for Elasticsearch.

---

## Memory Configuration

### JVM Heap Size

**Set in docker-compose.yml:**
```yaml
environment:
  - "ES_JAVA_OPTS=-Xms2g -Xmx2g"
```

**Rules:**
- Set Xms = Xmx (same value)
- Don't exceed 50% of available RAM
- Don't exceed 31GB (compressed pointers limit)

**Recommendations:**
- 4GB RAM system: `-Xms1g -Xmx1g`
- 8GB RAM system: `-Xms2g -Xmx2g`
- 16GB RAM system: `-Xms4g -Xmx4g`

---

## Index Optimization

### Mapping Optimization

```bash
curl -u elastic:password -X PUT "http://localhost:9200/optimized_index" -H 'Content-Type: application/json' -d '{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0,
    "refresh_interval": "30s"
  },
  "mappings": {
    "properties": {
      "title": {"type": "text"},
      "status": {"type": "keyword"},
      "created": {"type": "date"}
    }
  }
}'
```

### Bulk Indexing

```bash
curl -u elastic:password -X POST "http://localhost:9200/_bulk" -H 'Content-Type: application/json' --data-binary @bulk_data.ndjson
```

---

## Query Optimization

### Use Filters Instead of Queries

```bash
# Faster (cached)
{
  "query": {
    "bool": {
      "filter": [
        {"term": {"status": "active"}}
      ]
    }
  }
}

# Slower (scored)
{
  "query": {
    "match": {"status": "active"}
  }
}
```

### Profile Queries

```bash
curl -u elastic:password -X GET "http://localhost:9200/my_index/_search" -H 'Content-Type: application/json' -d '{
  "profile": true,
  "query": {
    "match": {"content": "elasticsearch"}
  }
}'
```

---

## Monitoring

```bash
# Hot threads
curl -u elastic:password "http://localhost:9200/_nodes/hot_threads"

# Pending tasks
curl -u elastic:password "http://localhost:9200/_cluster/pending_tasks?pretty"

# Task management
curl -u elastic:password "http://localhost:9200/_tasks?pretty"
```

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

