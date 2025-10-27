# MinIO Performance Guide

Performance optimization strategies.

---

## Performance Testing

### Using MinIO warp

```bash
# Install warp
wget https://github.com/minio/warp/releases/latest/download/warp_Linux_x86_64.tar.gz
tar xzf warp_Linux_x86_64.tar.gz
sudo mv warp /usr/local/bin/

# Run benchmark
warp get --host=s3.example.com:443 --access-key=admin --secret-key=password \
  --tls --bucket=test-bucket --objects=1000

# Upload benchmark
warp put --host=s3.example.com:443 --access-key=admin --secret-key=password \
  --tls --bucket=test-bucket --objects=1000 --obj.size=1MiB
```

---

## Optimization

### Memory Configuration

Add to docker-compose.yml:
```yaml
deploy:
  resources:
    limits:
      memory: 2G
    reservations:
      memory: 1G
```

### Concurrent Uploads

```bash
# Use parallel uploads with mc
mc cp --recursive --parallel 4 /data/ myminio/bucket/
```

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

