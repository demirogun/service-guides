# Django App Security Guide

Security best practices.

---

## Essential Security Settings

```python
# settings.py

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get('SECRET_KEY')

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = False

ALLOWED_HOSTS = ['yourdomain.com']

# Security middleware
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    # ...other middleware
]

# HTTPS settings
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# Security headers
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

## Environment Variables

Never hardcode secrets:
- SECRET_KEY
- DATABASE_PASSWORD
- API_KEYS
- EMAIL_PASSWORD

Use `.env` file and load with python-dotenv or django-environ.

## User Authentication

```python
# Use Django's built-in authentication
from django.contrib.auth.decorators import login_required

@login_required
def my_view(request):
    ...
```

## SQL Injection Prevention

Always use Django ORM querysets, never raw SQL with user input.

## CSRF Protection

Django enables CSRF protection by default. Always use `{% csrf_token %}` in forms.

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

