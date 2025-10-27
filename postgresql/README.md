# PostgreSQL with PostGIS

<div align="center">

**A powerful, open-source relational database with spatial capabilities**

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-blue.svg)](https://www.postgresql.org/)
[![PostGIS](https://img.shields.io/badge/PostGIS-3.x-green.svg)](https://postgis.net/)

</div>

---

## Overview

PostgreSQL is a powerful, open-source object-relational database system with over 35 years of active development. PostGIS is a spatial database extension that adds support for geographic objects, allowing location-based queries to be run in SQL.

### Key Features

- ✅ ACID-compliant relational database
- ✅ Advanced SQL support with JSON/JSONB
- ✅ Spatial data support with PostGIS
- ✅ Full-text search capabilities
- ✅ Extensible with custom functions and data types
- ✅ Robust replication and high availability
- ✅ Strong community and enterprise support

### Use Cases

- Geographic information systems (GIS)
- Web applications requiring complex queries
- Data warehousing and analytics
- Spatial data management
- Transaction processing systems

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Complete installation and configuration instructions |
| **[Backup & Restore](./backup.md)** | Backup strategies, automation, and restore procedures |
| **[Maintenance](./maintenance.md)** | Regular maintenance tasks and database optimization |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and solutions |
| **[Performance](./performance.md)** | Performance tuning and monitoring |
| **[Security](./security.md)** | Security best practices and hardening |

---

## Quick Start

### Prerequisites

- Ubuntu 20.04+ or compatible Linux distribution
- Minimum 2GB RAM (4GB+ recommended for production)
- Root or sudo access
- Open port 5432 (if allowing remote connections)

### Installation Methods

**Option 1: Native Installation**
```bash
# Quick install PostgreSQL 18 with PostGIS
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
sudo apt install -y postgresql-18 postgresql-18-postgis-3
```

**Option 2: Docker Installation**
```bash
docker run -d \
  --name postgresql-postgis \
  -e POSTGRES_PASSWORD=your_secure_password \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_DB=maindb \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  --restart unless-stopped \
  postgis/postgis:18-master
```

**For detailed setup instructions, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Connect to PostgreSQL
```bash
psql -U postgres -h localhost
```

### Create Database with PostGIS
```sql
CREATE DATABASE ngbb_db;
\c ngbb_db
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;
```

### Check PostGIS Version
```sql
SELECT PostGIS_version();
```

---

## Support & Resources

### Official Documentation

- [PostgreSQL Official Docs](https://www.postgresql.org/docs/)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)

### Community

- [PostgreSQL Mailing Lists](https://www.postgresql.org/list/)
- [PostGIS User List](https://lists.osgeo.org/mailman/listinfo/postgis-users)
- [Stack Overflow - PostgreSQL](https://stackoverflow.com/questions/tagged/postgresql)

---

## Version Information

- **PostgreSQL**: 18.x
- **PostGIS**: 3.x
- **Supported Platforms**: Ubuntu 20.04+, Debian 10+, Docker

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>
