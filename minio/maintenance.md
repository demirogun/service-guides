# MinIO Maintenance Guide

Regular maintenance tasks and monitoring.

---

## Monitoring

### Storage Usage

```bash
# Check disk usage
mc admin info myminio

# Bucket sizes
mc du myminio

# Specific bucket
mc du myminio/my-bucket
```

### Server Health

```bash
# Server info
mc admin info myminio

# Service status
mc admin service status myminio

# Check healing status
mc admin heal myminio
```

---

## Cleanup

### Remove Old Versions

```bash
# Remove all versions except current
mc rm --recursive --versions --older-than 30d myminio/bucket-name

# Remove delete markers
mc rm --recursive --force myminio/bucket-name/.minio.sys/multipart/
```

---

## Updates

### Update MinIO (Docker)

```bash
# Pull new image (use specific version)
docker pull minio/minio:RELEASE.2025-04-22T22-12-26Z

# Stop and remove container
docker stop efloraofturkiye-minio
docker rm efloraofturkiye-minio

# Recreate with docker compose
docker compose up -d

# Verify
docker logs efloraofturkiye-minio
```

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

