# Django App Setup Guide

Complete deployment guide for Django applications with GeoDjango extension and PostGIS database.

---

## Project Structure

```
myproject/
├── manage.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   └── myapp/
├── static/
└── media/
```

---

## Docker Deployment

### Dockerfile

```dockerfile
# Use Python 3.11 slim image as base
FROM python:3.11-slim-bookworm

# Set environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    DEBIAN_FRONTEND=noninteractive

# Install system dependencies for PostGIS/GeoDjango
RUN apt-get update && apt-get install -y \
    gdal-bin \
    libgdal-dev \
    libgeos-dev \
    libproj-dev \
    gettext \
    && rm -rf /var/lib/apt/lists/*

# Set GDAL and GEOS library paths (Debian Bookworm versions)
ENV GDAL_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/libgdal.so.32 \
    GEOS_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/libgeos_c.so.1

# Create app directory
WORKDIR /app

# Copy requirements file
COPY requirements.txt .

# Upgrade pip and install Python dependencies
RUN pip install --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Collect static files (if needed)
RUN python manage.py collectstatic --noinput || true

# Create a non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Run migrations and start Gunicorn server
CMD python manage.py migrate --noinput && \
    gunicorn --bind 0.0.0.0:8000 --workers 4 --timeout 120 config.wsgi:application
```

### Environment Variables (.env)

```env
# Django
SECRET_KEY=your-secret-key-here-change-this
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com

# Database
DB_NAME=myproject_db
DB_USER=myproject_user
DB_PASSWORD=secure_password_here
DB_HOST=db
DB_PORT=5432

GDAL_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/libgdal.so.32 # for Debian Bookworm
GEOS_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/libgeos_c.so.1 # for Debian Bookworm

# Cache
CACHE_LOCATION=redis://redis:6379/0
CACHE_KEY_PREFIX=myproject

# Elasticsearch
ELASTICSEARCH_HOST=http://es01:9200
ELASTICSEARCH_USERNAME=elastic
ELASTICSEARCH_PASSWORD=your_secure_password
ELASTICSEARCH_CA_CERTS= /etc/elasticsearch/certs/ca.crt

# Minio
MINIO_ENDPOINT=https://s3.example.com
MINIO_ACCESS_KEY=your_access_key
MINIO_SECRET_KEY=your_secret_key
MINIO_MEDIA_FILES_BUCKET=media
MINIO_STATIC_FILES_BUCKET=static
```

### Production Settings

```python
# settings.py
import os
from pathlib import Path
import environ

# Initialize environ
env = environ.Env(
    DEBUG=(bool, False),
)

env_file = os.path.join(os.path.dirname(os.path.dirname(__file__)), "config/.env.dev")

environ.Env.read_env(env_file)

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = env("SECRET_KEY")

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = env("DEBUG")

ALLOWED_HOSTS = env.list("ALLOWED_HOSTS")

# Security Settings
SECURE_HSTS_SECONDS = 0 if DEBUG else 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = False if DEBUG else True
SECURE_HSTS_PRELOAD = False if DEBUG else True
SECURE_SSL_REDIRECT = False if DEBUG else True
SESSION_COOKIE_SECURE = False if DEBUG else True
CSRF_COOKIE_SECURE = False if DEBUG else True
SECURE_BROWSER_XSS_FILTER = False if DEBUG else True
SECURE_CONTENT_TYPE_NOSNIFF = False if DEBUG else True

SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
USE_X_FORWARDED_HOST = True
USE_X_FORWARDED_PORT = True

# CORS Settings
CORS_ALLOW_ALL_ORIGINS = True

INTERNAL_IPS = ["127.0.0.1"]
```

---

## Deploy to Dokploy

1. **Prepare Git Repository:**
   - Push Django project to Git
   - Include Dockerfile and requirements.txt

2. **Create Application in Dokploy:**
   - Source: Git Repository
   - Build Type: Dockerfile
   - Port: 8000

3. **Add Environment Variables:**
   - Add all variables from `.env`
   - Set `DEBUG=False`
   - Configure `ALLOWED_HOSTS`

4. **Add Database:**
   - Create PostgreSQL database in Dokploy
   - Use connection details in Django app

5. **Deploy:**
   - Click Deploy
   - Monitor build logs
   - Run migrations after first deployment

---

## Initial Deployment Steps

```bash
# Build and start containers
docker compose up -d --build

# Run migrations
docker compose exec web python manage.py migrate

# Create superuser
docker compose exec web python manage.py createsuperuser

# Collect static files
docker compose exec web python manage.py collectstatic --noinput
```

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

