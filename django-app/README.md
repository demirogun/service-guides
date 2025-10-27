# Django Application Deployment

<div align="center">

**High-level Python web framework for rapid development**

[![Django](https://img.shields.io/badge/Django-5.x-green.svg)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)

</div>

---

## Overview

Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. This guide covers deploying Django applications in production environments using modern DevOps practices.

### Key Features

- ✅ Fast development with batteries included
- ✅ Built-in admin interface
- ✅ ORM for database operations
- ✅ Security features (CSRF, XSS, SQL injection protection)
- ✅ Scalable architecture
- ✅ Rich ecosystem of packages

### Deployment Options

- Docker with Gunicorn
- Dokploy platform
- Traditional VPS with Nginx
- Cloud platforms (AWS, GCP, Azure)

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Deployment configuration and setup |
| **[Backup & Restore](./backup.md)** | Database and media backup strategies |
| **[Maintenance](./maintenance.md)** | Updates, migrations, and maintenance |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and debugging |
| **[Performance](./performance.md)** | Optimization and scaling strategies |
| **[Security](./security.md)** | Security best practices |

---

## Quick Start

### Prerequisites

- Python 3.11+
- PostgreSQL with PostGIS extension
- Docker (for containerized deployment)
- Domain name (for production)

### Docker Deployment (Recommended)

**Create Dockerfile:**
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

**For detailed setup, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Run Development Server

```bash
python manage.py runserver 0.0.0.0:8000
```

### Create Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Collect Static Files

```bash
python manage.py collectstatic
```

---

## Support & Resources

### Official Documentation

- [Django Documentation](https://docs.djangoproject.com/)
- [Django Deployment Checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/)

---

## Version Information

- **Django**: 5.x
- **Python**: 3.11+
- **Database**: PostgreSQL with PostGIS extension
- **WSGI Server**: Gunicorn

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>

