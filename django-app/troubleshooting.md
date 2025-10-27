# Django App Troubleshooting Guide

Common issues and solutions.

---

## Application Won't Start

```bash
# Check logs
docker compose logs web

# Common issues:
# - Database connection error: Check DB credentials
# - Import errors: Missing package in requirements.txt
# - Migration issues: Run migrations
```

## Static Files Not Loading

```bash
# Collect static files
docker compose exec web python manage.py collectstatic --noinput

# Verify STATIC_ROOT and STATIC_URL settings
```

## Database Connection Errors

- Verify database credentials in `.env`
- Check if database container is running
- Test connection: `docker compose exec web python manage.py dbshell`

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

