# Django App Backup & Restore Guide

Backup strategies for Django applications.

---

## Database Backup

```bash
# Backup PostgreSQL database
docker compose exec db pg_dump -U myproject_user myproject_db > backup_$(date +%Y%m%d).sql

# Compressed backup
docker compose exec db pg_dump -U myproject_user myproject_db | gzip > backup_$(date +%Y%m%d).sql.gz
```

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

