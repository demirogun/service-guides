# MinIO Troubleshooting Guide

Common issues and solutions.

---

## Connection Issues

### Cannot Access Web Console

**Check container:**
```bash
docker ps | grep minio
docker logs efloraofturkiye-minio
```

**Check DNS:**
```bash
# Verify domain points to server
nslookup s3-portal.example.com
```

**Check Traefik:**
```bash
docker logs traefik | grep minio
```

---

## Authentication Issues

### Invalid Credentials

- Verify `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` in `.env`
- Restart container after changing credentials
- Check browser console for errors

---

## Performance Issues

### Slow Uploads/Downloads

**Check network:**
```bash
# Test upload speed
mc cp test-file.dat myminio/test-bucket/

# Test download speed
mc cp myminio/test-bucket/test-file.dat /tmp/
```

**Check resources:**
```bash
docker stats efloraofturkiye-minio
```

---

## Certificate Issues (HTTPS)

### Certificate Errors

- Verify Traefik cert resolver configuration
- Check domain DNS records
- View Traefik logs for certificate errors
- Ensure ports 80 and 443 are accessible

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

