# Django App Performance Guide

Performance optimization strategies.

---

## Database Optimization

### Use select_related and prefetch_related

```python
# Bad
books = Book.objects.all()
for book in books:
    print(book.author.name)  # N+1 query problem

# Good
books = Book.objects.select_related('author').all()
for book in books:
    print(book.author.name)  # Single query
```

### Add Database Indexes

```python
class MyModel(models.Model):
    name = models.CharField(max_length=100, db_index=True)
    created = models.DateTimeField(auto_now_add=True, db_index=True)
```

## Caching

### Redis Cache Configuration

```python
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': os.environ.get('REDIS_URL'),
    }
}
```

### Cache Views

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)  # Cache for 15 minutes
def my_view(request):
    ...
```

## Gunicorn Configuration

```bash
# Optimal workers: (2 x CPU cores) + 1
gunicorn myproject.wsgi:application \
  --bind 0.0.0.0:8000 \
  --workers 4 \
  --threads 2 \
  --worker-class gthread \
  --timeout 30 \
  --max-requests 1000 \
  --max-requests-jitter 50
```

---

<div align="center">

**[Back to Django Guide](./README.md)** • **[View All Services](../README.md)**

</div>

