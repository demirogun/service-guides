# MinIO Object Storage

<div align="center">

**High-performance S3-compatible object storage**

[![MinIO](https://img.shields.io/badge/MinIO-RELEASE.2025--04--22-red.svg)](https://min.io/)

</div>

---

## Overview

MinIO is a high-performance, S3-compatible object storage system. It is software-defined and runs on any cloud or on-premises infrastructure. MinIO is widely used for machine learning, analytics, application data workloads, and cloud-native applications.

### Key Features

- ✅ S3-compatible API
- ✅ High performance (read/write speeds)
- ✅ Distributed and scalable architecture
- ✅ Data protection (erasure coding, bitrot protection)
- ✅ Built-in management console
- ✅ Encryption (at-rest and in-transit)
- ✅ Versioning and object locking

### Use Cases

- Media storage and streaming
- Backup and archiving
- Data lake infrastructure
- Cloud-native application storage
- Machine learning datasets
- Container image registry

### Important Note

**Version Lock:** This guide uses `RELEASE.2025-04-22T22-12-26Z` as many features were removed from the admin UI in recent releases. We are evaluating alternative object storage solutions.

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Installation with Traefik or Dokploy |
| **[Backup & Restore](./backup.md)** | Bucket backup and disaster recovery |
| **[Maintenance](./maintenance.md)** | Regular maintenance and monitoring |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and solutions |
| **[Performance](./performance.md)** | Performance optimization |
| **[Security](./security.md)** | Security configuration and best practices |

---

## Quick Start

### Prerequisites

**For VPS Deployment:**
- Traefik reverse proxy running
- Docker and Docker Compose
- Domain names pointing to server

**For Dokploy Deployment:**
- Dokploy instance running
- Access to Dokploy dashboard

### Quick Installation

**Create `.env` file:**
```env
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=your-secure-password-min-8-chars
MINIO_BROWSER_REDIRECT_URL=https://s3-portal.example.com
```

**Start MinIO:**
```bash
docker compose up -d
```

**For detailed setup instructions, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Access Web Console

Navigate to console URL (e.g., `https://s3-portal.example.com`)
Login with credentials from `.env`

### Create Bucket via CLI

```bash
# Install mc (MinIO Client)
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure
mc alias set myminio https://s3.example.com admin your-password

# Create bucket
mc mb myminio/my-bucket

# List buckets
mc ls myminio
```

### Upload File

```bash
# Via CLI
mc cp file.txt myminio/my-bucket/

# Via curl (S3 API)
aws s3 cp file.txt s3://my-bucket/ --endpoint-url https://s3.example.com
```

---

## Support & Resources

### Official Documentation

- [MinIO Documentation](https://min.io/docs/minio/linux/index.html)
- [MinIO Client Guide](https://min.io/docs/minio/linux/reference/minio-mc.html)
- [S3 API Compatibility](https://min.io/docs/minio/linux/developers/s3-api.html)

### Community

- [MinIO Slack](https://slack.min.io/)
- [MinIO GitHub](https://github.com/minio/minio)
- [MinIO Community Forum](https://github.com/minio/minio/discussions)

---

## Version Information

- **MinIO**: RELEASE.2025-04-22T22-12-26Z (locked version)
- **Deployment**: Docker with Traefik or Dokploy
- **Protocol**: S3-compatible API

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>
