# Nezahat Gökyiğit Botanic Garden - Service Guides

<div align="center">

<img src="assets/ngbb.png" alt="Logo" height="50">

**Comprehensive deployment and maintenance guides for services and applications**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

[**E-Flora of Türkiye Portal**](https://turkiyeflorasi.org.tr/) • [**E-Flora of Türkiye API**](https://api.turkiyeflorasi.org.tr/api/docs)
• [**Illustrated Flora of Türkiye Instructions**](https://yazimkurallari.turkiyeflorasi.org.tr/) • [**Web Version of Illustrated Flora of Türkiye**](https://vebsurumu.turkiyeflorasi.org.tr/)

</div>

---

## 📖 Overview

This repository contains comprehensive guides for deploying and maintaining various services and applications used in the E-Flora of Türkiye infrastructure. Each service guide includes detailed documentation for setup, configuration, backup, maintenance, troubleshooting, performance optimization, and security.

### What's Inside

- **Infrastructure Services**: Databases, caching, search, and storage solutions
- **Platform Services**: Deployment and orchestration platforms
- **Application Guides**: Framework-specific deployment guides

---

## 🗂️ Service Guides

### Infrastructure Services

#### 📊 Databases

##### [PostgreSQL with PostGIS](./postgresql/README.md)
> Powerful relational database with spatial capabilities

**Documentation:**
- [Setup Guide](./postgresql/setup.md) - Installation and configuration
- [Backup & Restore](./postgresql/backup.md) - Backup strategies and disaster recovery
- [Maintenance](./postgresql/maintenance.md) - Regular maintenance and optimization
- [Troubleshooting](./postgresql/troubleshooting.md) - Common issues and solutions
- [Performance](./postgresql/performance.md) - Performance tuning and monitoring
- [Security](./postgresql/security.md) - Security best practices and hardening

**Key Features:** ACID compliance, PostGIS for spatial data, full-text search, JSON support

---

#### ⚡ Caching

##### [Redis](./redis/README.md)
> In-memory data structure store for high-performance caching

**Documentation:**
- [Setup Guide](./redis/setup.md) - Installation and configuration
- [Backup & Restore](./redis/backup.md) - Persistence and backup strategies
- [Maintenance](./redis/maintenance.md) - Memory management and monitoring
- [Troubleshooting](./redis/troubleshooting.md) - Common issues and debugging
- [Performance](./redis/performance.md) - Optimization and benchmarking
- [Security](./redis/security.md) - Authentication and network security

**Key Features:** In-memory storage, multiple data structures, automatic eviction, pub/sub

---

#### 🔍 Search & Analytics

##### [Elasticsearch](./elasticsearch/README.md)
> Distributed search and analytics engine

**Documentation:**
- [Setup Guide](./elasticsearch/setup.md) - Docker-based deployment
- [Backup & Restore](./elasticsearch/backup.md) - Snapshot and restore procedures
- [Maintenance](./elasticsearch/maintenance.md) - Index management and cluster health
- [Troubleshooting](./elasticsearch/troubleshooting.md) - Common issues and solutions
- [Performance](./elasticsearch/performance.md) - Query optimization and tuning
- [Security](./elasticsearch/security.md) - Authentication and access control

**Key Features:** Full-text search, real-time analytics, RESTful API, distributed architecture

---

#### 💾 Object Storage

##### [MinIO](./minio/README.md)
> High-performance S3-compatible object storage

**Documentation:**
- [Setup Guide](./minio/setup.md) - Traefik and Dokploy deployment
- [Backup & Restore](./minio/backup.md) - Bucket backup and replication
- [Maintenance](./minio/maintenance.md) - Storage management and monitoring
- [Troubleshooting](./minio/troubleshooting.md) - Common issues and debugging
- [Performance](./minio/performance.md) - Optimization and benchmarking
- [Security](./minio/security.md) - Access policies and encryption

**Key Features:** S3-compatible API, high performance, distributed storage, versioning

---

### Application Deployment Guides

#### [Django Application](./django-app/README.md)
> Python web framework deployment guide

**Documentation:**
- [Setup Guide](./django-app/setup.md) - Docker and Dokploy deployment
- [Backup & Restore](./django-app/backup.md) - Database and media backups
- [Maintenance](./django-app/maintenance.md) - Migrations and updates
- [Troubleshooting](./django-app/troubleshooting.md) - Common Django issues
- [Performance](./django-app/performance.md) - Database and caching optimization
- [Security](./django-app/security.md) - Django security best practices

**Deployment Options:** Docker + Gunicorn, Dokploy, traditional VPS

---

#### [Next.js Application](./nextjs-app/README.md)
> React framework deployment guide

**Documentation:**
- [Setup Guide](./nextjs-app/setup.md) - Docker and Dokploy deployment
- [Backup & Restore](./nextjs-app/backup.md) - Source and asset backups
- [Maintenance](./nextjs-app/maintenance.md) - Dependency management
- [Troubleshooting](./nextjs-app/troubleshooting.md) - Build and runtime issues
- [Performance](./nextjs-app/performance.md) - Optimization strategies
- [Security](./nextjs-app/security.md) - Security headers and authentication

**Deployment Options:** Docker standalone, Dokploy, Vercel, PM2

---

## 🚀 Quick Start

Each service guide follows a uniform structure:

1. **Setup Guide** - Complete installation and configuration
2. **Backup & Restore** - Data protection and disaster recovery
3. **Maintenance** - Regular tasks and health checks
4. **Troubleshooting** - Common issues and solutions
5. **Performance** - Optimization and tuning
6. **Security** - Best practices and hardening

### Getting Started

1. Choose a service from the list above
2. Read the main README for overview
3. Follow the Setup Guide for installation
4. Configure backups following the Backup Guide
5. Set up monitoring and maintenance routines
6. Review security recommendations

---

## 📋 Documentation Structure

Each service guide includes:

```
service-name/
├── README.md              # Service overview and quick start
├── setup.md               # Installation and configuration
├── backup.md              # Backup strategies and restore procedures
├── maintenance.md         # Regular maintenance tasks
├── troubleshooting.md     # Common issues and solutions
├── performance.md         # Performance optimization
└── security.md            # Security best practices
```

---

## 🔗 Related Repositories

### E-Flora of Türkiye Projects

- [E-Flora of Türkiye Portal](https://github.com/demirogun/efloraofturkiye-portal) - Main web portal
- [E-Flora of Türkiye API](https://github.com/demirogun/efloraofturkiye-api) - RESTful API
- [Illustrated Flora of Türkiye Instructions](https://github.com/demirogun/ifot-instructions) - Writing guidelines
- [Web Version of Illustrated Flora of Türkiye](https://github.com/demirogun/ifot-web-version) - Digital flora

---

## 🤝 Contributing

Contributions are welcome! If you find an issue or have improvements to suggest:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Guidelines

- Follow the existing documentation structure
- Include code examples where applicable
- Test commands and configurations
- Update the table of contents if adding new sections

---

## 📄 License

<div align="center">

**[Creative Commons Attribution 4.0 International License](LICENSE)**

Copyright © 2025 Ali Nihat Gökyiğit Vakfı

This documentation is licensed under CC BY 4.0. You are free to share and adapt the material for any purpose, even commercially, as long as you give appropriate credit.

</div>

---

## 📞 Support

### Documentation Issues

- Open an issue in this repository
- Provide detailed description of the problem
- Include relevant context (OS, version, error messages)

### Service-Specific Support

- **PostgreSQL**: [PostgreSQL Community](https://www.postgresql.org/community/)
- **Redis**: [Redis Community](https://redis.io/community/)
- **Elasticsearch**: [Elastic Community](https://discuss.elastic.co/)
- **MinIO**: [MinIO Slack](https://slack.min.io/)
- **Django**: [Django Forum](https://forum.djangoproject.com/)
- **Next.js**: [Next.js Discord](https://nextjs.org/discord)

---

## 🎯 Best Practices

### Security

- Always change default passwords
- Use environment variables for secrets
- Enable SSL/TLS for all connections
- Implement firewall rules
- Regular security updates
- Follow principle of least privilege

### Backups

- Automate backup schedules
- Test restore procedures regularly
- Store backups off-site
- Encrypt sensitive backups
- Document recovery procedures
- Monitor backup success/failure

### Monitoring

- Set up health checks
- Configure resource alerts
- Monitor application logs
- Track performance metrics
- Implement uptime monitoring
- Document incident responses

### Maintenance

- Schedule regular updates
- Plan maintenance windows
- Test in staging first
- Document changes
- Keep configuration in version control
- Maintain runbooks

---

<div align="center">

Copyright © 2025 [Ali Nihat Gökyiğit Vakfı](https://www.ngbb.org.tr/)

</div>
