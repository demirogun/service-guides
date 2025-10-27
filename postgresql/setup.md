# PostgreSQL Setup Guide

Complete guide for installing and configuring PostgreSQL with PostGIS extension on a VPS.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [System Preparation](#system-preparation)
- [Installation Options](#installation-options)
  - [Native Installation](#native-installation)
  - [Docker Installation](#docker-installation)
- [Configuration](#configuration)
- [Initial Database Setup](#initial-database-setup)
- [Verification](#verification)

---

## Prerequisites

### System Requirements

- **OS**: Ubuntu 20.04+ or Debian 10+
- **RAM**: Minimum 2GB (4GB+ recommended for production)
- **Storage**: At least 10GB free space (depends on your data needs)
- **CPU**: 2+ cores recommended

### Network Requirements

- **Port 5432**: PostgreSQL default port (configure firewall if needed)
- **Internet Access**: Required for package installation

### Access Requirements

- Root or sudo privileges
- SSH access to the server

---

## System Preparation

### Update System Packages

```bash
sudo apt update && sudo apt upgrade -y
```

### Install Required Dependencies

```bash
sudo apt install -y curl ca-certificates gnupg
```

---

## Installation Options

Choose between native installation (recommended for production) or Docker installation (easier for development).

### Native Installation

#### Step 1: Add PostgreSQL Repository

**Automatic Method (Recommended):**
```bash
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
```

**Manual Method:**
```bash
# Create directory for repository key
sudo install -d /usr/share/postgresql-common/pgdg

# Download PostgreSQL repository key
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
  --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc

# Create repository configuration
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```

#### Step 2: Install PostgreSQL and PostGIS

```bash
# Update package list
sudo apt update

# Install PostgreSQL 18 and PostGIS
sudo apt install -y postgresql-18 postgresql-18-postgis-3
```

#### Step 3: Verify Installation

```bash
# Check PostgreSQL service status
sudo systemctl status postgresql

# Check installed version
psql --version
```

### Docker Installation

#### Step 1: Install Docker (if not already installed)

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add your user to docker group
sudo usermod -aG docker $USER
```

#### Step 2: Run PostgreSQL with PostGIS

**Basic Setup:**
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

**With Docker Compose (Recommended):**

Create `docker-compose.yml`:
```yaml
version: '3.8'

services:
  postgresql:
    image: postgis/postgis:18-master
    container_name: postgresql-postgis
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: maindb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - database-network

volumes:
  postgres_data:

networks:
  database-network:
    driver: bridge
```

Create `.env` file:
```env
POSTGRES_PASSWORD=your_secure_password_here
```

Start the service:
```bash
docker compose up -d
```

---

## Configuration

### Native Installation Configuration

#### Configure postgresql.conf

```bash
# Edit configuration file
sudo nano /etc/postgresql/18/main/postgresql.conf
```

**Essential Settings:**
```conf
# Network
listen_addresses = '*'              # Listen on all interfaces
port = 5432                         # Default port

# Connection Settings
max_connections = 100               # Maximum concurrent connections

# Memory Settings
shared_buffers = 256MB              # Memory for caching
effective_cache_size = 1GB          # Available system cache
work_mem = 4MB                      # Memory per query operation
maintenance_work_mem = 64MB         # Memory for maintenance operations

# Write Ahead Log (WAL)
wal_level = replica                 # For replication support
max_wal_size = 1GB                  # Maximum WAL size
min_wal_size = 80MB                 # Minimum WAL size

# Query Performance
random_page_cost = 4.0              # Disk page fetch cost
effective_io_concurrency = 2        # I/O concurrency for SSDs

# Logging
log_destination = 'stderr'
logging_collector = on
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_rotation_age = 1d
log_rotation_size = 10MB
log_line_prefix = '%m [%p] %u@%d '
log_timezone = 'UTC'
```

**Memory Configuration Guidelines:**

For a system with:
- **2GB RAM**: shared_buffers = 512MB, effective_cache_size = 1.5GB
- **4GB RAM**: shared_buffers = 1GB, effective_cache_size = 3GB
- **8GB RAM**: shared_buffers = 2GB, effective_cache_size = 6GB

#### Configure Access Control (pg_hba.conf)

```bash
# Edit pg_hba.conf
sudo nano /etc/postgresql/18/main/pg_hba.conf
```

**Basic Configuration:**
```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# Local connections
local   all             postgres                                peer
local   all             all                                     md5

# IPv4 local connections
host    all             all             127.0.0.1/32            md5

# IPv6 local connections
host    all             all             ::1/128                 md5

# Remote connections (adjust IP range as needed)
host    all             all             0.0.0.0/0               md5
```

**Security Note**: For production, restrict `0.0.0.0/0` to specific IP addresses or ranges.

#### Apply Configuration Changes

```bash
# Restart PostgreSQL to apply changes
sudo systemctl restart postgresql

# Check status
sudo systemctl status postgresql
```

#### Enable Auto-start on Boot

```bash
sudo systemctl enable postgresql
```

### Docker Installation Configuration

For Docker, configuration can be passed via environment variables or custom configuration files.

**Using Custom postgresql.conf:**
```bash
# Create custom config
nano custom-postgresql.conf

# Mount it in docker-compose.yml
volumes:
  - ./custom-postgresql.conf:/etc/postgresql/postgresql.conf
  - postgres_data:/var/lib/postgresql/data

# Update command
command: postgres -c config_file=/etc/postgresql/postgresql.conf
```

---

## Initial Database Setup

### Connect to PostgreSQL

**Native Installation:**
```bash
sudo -u postgres psql
```

**Docker Installation:**
```bash
docker exec -it postgresql-postgis psql -U postgres
```

### Create Application Database

```sql
-- Create database
CREATE DATABASE ngbb_db;

-- Connect to the database
\c ngbb_db

-- Enable PostGIS extension
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;

-- Verify PostGIS installation
SELECT PostGIS_version();
```

### Create Application User

```sql
-- Create user with password
CREATE USER ngbb_user WITH ENCRYPTED PASSWORD 'secure_password_here';

-- Grant privileges on database
GRANT ALL PRIVILEGES ON DATABASE ngbb_db TO ngbb_user;

-- Connect to database and grant schema privileges
\c ngbb_db
GRANT ALL ON SCHEMA public TO ngbb_user;

-- Grant default privileges for future objects
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO ngbb_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO ngbb_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON FUNCTIONS TO ngbb_user;
```

### Set Password Policies (Optional)

```sql
-- Set password encryption method
ALTER SYSTEM SET password_encryption = 'scram-sha-256';

-- Reload configuration
SELECT pg_reload_conf();
```

---

## Verification

### Check PostgreSQL Service

**Native Installation:**
```bash
# Check service status
sudo systemctl status postgresql

# Check if PostgreSQL is listening
sudo ss -tulpn | grep 5432
```

**Docker Installation:**
```bash
# Check container status
docker ps | grep postgresql-postgis

# Check logs
docker logs postgresql-postgis
```

### Test Database Connection

**Local Connection:**
```bash
# As postgres user
sudo -u postgres psql

# Or with specific user
psql -U postgres -h localhost
```

**Remote Connection:**
```bash
psql -U postgres -h <your-vps-ip> -p 5432
```

### Verify PostGIS Extension

```sql
-- Connect to your database
\c ngbb_db

-- Check PostGIS version
SELECT PostGIS_version();

-- Check installed extensions
\dx

-- Test spatial query
SELECT ST_AsText(ST_MakePoint(-71.060316, 48.432044)) AS point;

-- Expected output: POINT(-71.060316 48.432044)
```

### Check Database Information

```sql
-- List all databases
\l

-- List all users
\du

-- List all tables in current database
\dt

-- Check current database
SELECT current_database();

-- Check current user
SELECT current_user;

-- Check server version
SELECT version();
```

### Performance Check

```sql
-- Check active connections
SELECT count(*) FROM pg_stat_activity;

-- Check database size
SELECT pg_size_pretty(pg_database_size('ngbb_db'));

-- Check connection limits
SHOW max_connections;
```

---

## Firewall Configuration

### UFW (Ubuntu Firewall)

```bash
# Allow PostgreSQL from specific IP
sudo ufw allow from <trusted-ip> to any port 5432

# Or allow from anywhere (not recommended for production)
sudo ufw allow 5432/tcp

# Check firewall status
sudo ufw status
```

### iptables

```bash
# Allow PostgreSQL from specific IP
sudo iptables -A INPUT -p tcp -s <trusted-ip> --dport 5432 -j ACCEPT

# Save rules
sudo netfilter-persistent save
```

---

## Next Steps

After completing the setup:

1. **Configure Backups**: See [Backup & Restore Guide](./backup.md)
2. **Performance Tuning**: See [Performance Guide](./performance.md)
3. **Security Hardening**: See [Security Guide](./security.md)
4. **Regular Maintenance**: See [Maintenance Guide](./maintenance.md)

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

