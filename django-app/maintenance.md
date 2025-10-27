# Django App Maintenance Guide

Regular maintenance tasks.

---

## Database Migrations

```bash
# Create migrations
docker compose exec web python manage.py makemigrations

# Apply migrations
docker compose exec web python manage.py migrate

# Show migrations
docker compose exec web python manage.py showmigrations
```

## Clear Cache

```bash
# Clear cache
docker compose exec web python manage.py clear_cache

# Or using Django shell
docker compose exec web python manage.py shell
>>> from django.core.cache import cache
>>> cache.clear()
```

## Update Dependencies

```bash
# Update requirements.txt
pip list --outdated
pip install --upgrade package_name
pip freeze > requirements.txt

# Rebuild Docker image
docker compose up -d --build
```

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

