# Elasticsearch Setup Guide

Complete Docker-based installation guide for Elasticsearch 8.x.

---

## Prerequisites

- **Docker Engine** and **Docker Compose v2**
- **RAM**: Minimum 4GB (8GB+ recommended)
- **Storage**: At least 10GB free space
- **Network**: External Docker network `docker-network`

---

## Installation Steps

### 1. Create External Docker Network

```bash
docker network create docker-network
```

If network already exists, ignore the error.

### 2. Create Environment File

Create `.env` file in the project root:

```env
# Elasticsearch Stack Version
STACK_VERSION=9.1.4

# Cluster Settings
CLUSTER_NAME=es-single-node
LICENSE=basic

# Security
ELASTIC_PASSWORD=ChangeMe_123!

# Port (optional, only if exposing)
ES_PORT=9200

# Memory Limit
MEM_LIMIT=1073741824
```

**Important:** Change `ELASTIC_PASSWORD` to a strong password!

### 3. Start the Stack

```bash
docker compose up -d
```

**What happens:**
- `setup` service runs first (sets permissions, waits for Elasticsearch)
- `es01` starts once setup is healthy
- Data persists in Docker volume `esdata01`

### 4. Verify Installation

```bash
# Check container status
docker compose ps

# View logs
docker compose logs -f es01

# Wait for "started" message
```

---

## Configuration

### Expose Elasticsearch Port (Optional)

**Edit docker-compose.yml:**

Uncomment the `ports` section under `es01`:
```yaml
ports:
  - "${ES_PORT}:9200"
```

**Restart:**
```bash
docker compose up -d
```

### Firewall Configuration

```bash
# Allow from specific IP
sudo ufw allow from 192.168.1.100 to any port 9200

# Check rules
sudo ufw status
```

---

## Accessing Elasticsearch

### Option A: From Host (If Port Exposed)

```bash
# Test connection
curl -u elastic:$ELASTIC_PASSWORD http://localhost:9200

# From remote host
curl -u elastic:YOUR_PASSWORD http://<SERVER_IP>:9200
```

### Option B: From Within Container

```bash
# Execute into container
docker exec -it $(docker compose ps -q es01) bash

# Inside container
curl -u elastic:$ELASTIC_PASSWORD http://localhost:9200
```

### Option C: From Other Docker Services

Other services on `docker-network` can access via:
```
http://es01:9200
```

---

## Initial Setup

### Create First Index

```bash
curl -u elastic:password -X PUT http://localhost:9200/my_index -H 'Content-Type: application/json' -d '{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}'
```

### Index a Document

```bash
curl -u elastic:password -X POST http://localhost:9200/my_index/_doc -H 'Content-Type: application/json' -d '{
  "title": "Test Document",
  "content": "Hello Elasticsearch",
  "timestamp": "2024-01-01T00:00:00Z"
}'
```

### Search Documents

```bash
curl -u elastic:password "http://localhost:9200/my_index/_search?q=Hello&pretty"
```

---

## Configuration Details

### Memory Settings

Edit `docker-compose.yml` to adjust JVM heap:
```yaml
environment:
  - "ES_JAVA_OPTS=-Xms512m -Xmx512m"  # Adjust based on available RAM
```

**Recommendations:**
- 2GB RAM: `-Xms256m -Xmx256m`
- 4GB RAM: `-Xms512m -Xmx512m`
- 8GB RAM: `-Xms1g -Xmx1g`
- 16GB+ RAM: `-Xms2g -Xmx2g`

### Security Settings

Current configuration (from docker-compose.yml):
```yaml
xpack.security.enabled=true
xpack.security.http.ssl.enabled=false
xpack.security.transport.ssl.enabled=false
```

**For production:** Enable SSL/TLS for HTTP and Transport layers.

---

## Dokploy Deployment

### Deploy via Dokploy UI

1. Go to **Project → Apps → New → Docker Compose**
2. Paste `docker-compose.yml` contents
3. Add environment variables in Environment tab:
   - `ELASTIC_PASSWORD`: (your secure password)
   - `STACK_VERSION`: 9.1.4
   - `CLUSTER_NAME`: es-single-node
   - `LICENSE`: basic
   - `ES_PORT`: 9200 (if exposing)
   - `MEM_LIMIT`: 1073741824


4. Ensure `dokploy-network` is available
5. Deploy and wait for `setup` and `es01` to become healthy

### Access from Other Dokploy Apps

```
http://es01:9200
```

Use Basic Auth with username `elastic` and your password.

---

## Verification

### Check Cluster Health

```bash
curl -u elastic:password http://localhost:9200/_cluster/health?pretty
```

Expected:
```json
{
  "cluster_name" : "es-single-node",
  "status" : "yellow",
  "number_of_nodes" : 1
}
```

**Note:** Single-node cluster shows "yellow" (normal), not "green".

### Check Node Info

```bash
curl -u elastic:password http://localhost:9200/_nodes?pretty
```

### List Indices

```bash
curl -u elastic:password http://localhost:9200/_cat/indices?v
```

---

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker compose logs es01

# Common issues:
# - Insufficient memory
# - Port already in use
# - Permission issues with volume
```

### Network Not Found

```bash
# Create docker-network
docker network create docker-network
```

### "Set the ELASTIC_PASSWORD environment variable"

Ensure `.env` file contains `ELASTIC_PASSWORD` and restart:
```bash
docker compose down
docker compose up -d
```

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

