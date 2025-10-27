# Next.js App Backup & Restore Guide

Backup strategies for Next.js applications.

---

## What to Backup

1. **Source Code** (Git repository)
2. **Environment Variables** (.env files)
3. **Database** (if using database)
4. **Uploaded Files** (public/uploads directory)

---

## Git Repository Backup

```bash
# Your source code should be in Git
git push origin main

# Backup to multiple remotes
git remote add backup https://backup-repo-url
git push backup main
```

---

## Environment Variables Backup

```bash
# Backup environment variables (encrypted)
gpg -e -r your@email.com .env.local > .env.local.gpg

# Store securely (not in Git!)
```

---

## Database Backup (if applicable)

```bash
# PostgreSQL
docker compose exec db pg_dump -U user database > backup_$(date +%Y%m%d).sql

# MongoDB
docker compose exec mongo mongodump --out=/backup/
```

---

## Uploaded Files Backup

```bash
# Backup public/uploads
tar czf uploads_backup_$(date +%Y%m%d).tar.gz public/uploads/
```

---

<div align="center">

**[Back to Next.js Guide](./README.md)** • **[View All Services](../README.md)**

</div>

