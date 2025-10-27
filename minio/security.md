# MinIO Security Guide

Security configuration and best practices.

---

## Authentication

### Strong Credentials

```env
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=VeryStrongPassword123!@#WithMinimum8Chars
```

**Best practices:**
- Use 16+ character passwords
- Include uppercase, lowercase, numbers, symbols
- Rotate passwords regularly
- Never commit `.env` to version control

---

## Access Policies

### Create Service Account

Via Web Console:
1. Login to console
2. Go to Identity → Service Accounts
3. Create New Service Account
4. Save Access Key and Secret Key

Via CLI:
```bash
mc admin user svcacct add myminio admin \
  --access-key "SERVICEACCOUNT" \
  --secret-key "ServiceAccountPassword"
```

### Bucket Policies

**Read-only public access:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {"AWS": ["*"]},
            "Action": ["s3:GetObject"],
            "Resource": ["arn:aws:s3:::public-bucket/*"]
        }
    ]
}
```

Apply via CLI:
```bash
mc anonymous set download myminio/public-bucket
```

---

## Network Security

### Firewall

```bash
# Allow only from application servers
sudo ufw allow from 10.0.0.0/24 to any port 9000

# Or use Traefik/reverse proxy (recommended)
# Don't expose MinIO ports directly
```

### HTTPS Only

- Always use HTTPS in production
- Configure via Traefik/reverse proxy
- Enable `MINIO_SERVER_URL` with https://

---

## Security Checklist

- [ ] Strong root credentials
- [ ] HTTPS enabled (via Traefik)
- [ ] Firewall configured
- [ ] Service accounts for applications
- [ ] Bucket policies properly configured
- [ ] Regular security updates
- [ ] Encrypted backups
- [ ] Access logs enabled
- [ ] No public write access
- [ ] Secrets management for credentials

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

