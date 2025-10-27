# Elasticsearch Security Guide

Security configuration and best practices.

---

## Authentication

### Built-in Users

Default superuser: `elastic`

**Change password:**
```bash
docker exec -it es01 /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
```

### Create Users

```bash
# Create user via API
curl -u elastic:password -X POST "http://localhost:9200/_security/user/myuser" -H 'Content-Type: application/json' -d '{
  "password": "secure_password",
  "roles": ["kibana_admin", "monitoring_user"],
  "full_name": "My User"
}'
```

---

## Authorization

### Roles

**Create custom role:**
```bash
curl -u elastic:password -X POST "http://localhost:9200/_security/role/read_only_role" -H 'Content-Type: application/json' -d '{
  "cluster": ["monitor"],
  "indices": [
    {
      "names": ["*"],
      "privileges": ["read"]
    }
  ]
}'
```

---

## Network Security

### Firewall

```bash
# Allow from specific IP only
sudo ufw allow from 192.168.1.100 to any port 9200

# Or use reverse proxy (recommended)
# Don't expose Elasticsearch directly to internet
```

### Enable TLS/SSL

See [Elasticsearch official documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/security-basic-setup-https.html) for enabling HTTPS.

---

## Security Best Practices

- ✅ Change default `elastic` password
- ✅ Create users with minimum required permissions
- ✅ Use API keys for applications
- ✅ Don't expose port 9200 to internet
- ✅ Use reverse proxy (Nginx, Traefik) with SSL
- ✅ Enable audit logging in production
- ✅ Regular security updates
- ✅ Monitor authentication failures
- ✅ Implement IP whitelisting
- ✅ Use encrypted snapshots

---

<div align="center">

**[Back to Elasticsearch Guide](./README.md)** • **[View All Services](../README.md)**

</div>

