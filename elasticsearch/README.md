# Elasticsearch

<div align="center">

**Distributed search and analytics engine**

[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.x-yellow.svg)](https://www.elastic.co/)

</div>

---

## Overview

Elasticsearch is a distributed, RESTful search and analytics engine capable of solving a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data for lightning-fast search, fine-tuned relevancy, and powerful analytics.

### Key Features

- ✅ Distributed and scalable architecture
- ✅ RESTful API for easy integration
- ✅ Full-text search with scoring
- ✅ Real-time indexing and search
- ✅ Aggregations for analytics
- ✅ Built-in security (authentication & authorization)
- ✅ High availability and fault tolerance

### Use Cases

- Full-text search applications
- Log and event data analysis
- Application performance monitoring
- Security analytics and SIEM
- Business analytics and metrics
- Geospatial data analysis

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Installation and configuration for Docker-based deployment |
| **[Backup & Restore](./backup.md)** | Snapshot strategies and restore procedures |
| **[Maintenance](./maintenance.md)** | Index management and cluster maintenance |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and solutions |
| **[Performance](./performance.md)** | Performance tuning and optimization |
| **[Security](./security.md)** | Security configuration and best practices |

---

## Quick Start

### Prerequisites

- Docker and Docker Compose v2
- Minimum 4GB RAM (8GB+ recommended)
- At least 10GB free disk space
- External Docker network: `docker-network`

### Quick Installation

**Create external network:**
```bash
docker network create docker-network
```

**Create `.env` file:**
```env
STACK_VERSION=8.14.0
CLUSTER_NAME=es-single-node
LICENSE=basic
ELASTIC_PASSWORD=ChangeMe_123!
ES_PORT=9200
```

**Start Elasticsearch:**
```bash
docker compose up -d
```

**Verify installation:**
```bash
# Check status
docker compose ps

# Test connection
curl -u elastic:$ELASTIC_PASSWORD http://localhost:9200
```

**For complete setup instructions, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Check Cluster Health
```bash
curl -u elastic:password http://localhost:9200/_cluster/health?pretty
```

### Create Index
```bash
curl -u elastic:password -X PUT http://localhost:9200/my_index
```

### Index Document
```bash
curl -u elastic:password -X POST http://localhost:9200/my_index/_doc \
  -H 'Content-Type: application/json' \
  -d '{"title": "Test", "content": "Hello Elasticsearch"}'
```

### Search Documents
```bash
curl -u elastic:password http://localhost:9200/my_index/_search?q=Hello
```

---

## Support & Resources

### Official Documentation

- [Elasticsearch Reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Elasticsearch API Reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/rest-apis.html)
- [Elastic Community](https://discuss.elastic.co/)

### Tools

- **Kibana**: Visualization and management UI
- **Logstash**: Data processing pipeline
- **Beats**: Lightweight data shippers

---

## Version Information

- **Elasticsearch**: 8.x
- **Deployment**: Docker Compose
- **Network**: External `docker-network`

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>
