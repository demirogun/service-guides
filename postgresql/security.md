# PostgreSQL Security Guide

Comprehensive security best practices and hardening guidelines for PostgreSQL.

---

## Table of Contents

- [Authentication](#authentication)
- [Authorization](#authorization)
- [Network Security](#network-security)
- [Encryption](#encryption)
- [Audit Logging](#audit-logging)
- [Security Best Practices](#security-best-practices)
- [Security Checklist](#security-checklist)

---

## Authentication

### Password Policies

**1. Strong Password Requirements:**
```sql
-- Create user with strong password
CREATE USER ngbb_user WITH ENCRYPTED PASSWORD 'Complex!Pass123$Secure';

-- Change password
ALTER USER ngbb_user WITH PASSWORD 'NewComplex!Pass456$';

-- Set password expiration
ALTER USER ngbb_user VALID UNTIL '2025-12-31';
```

**2. Configure Password Encryption:**
```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Use SCRAM-SHA-256 (most secure)
password_encryption = scram-sha-256

# Restart to apply
sudo systemctl restart postgresql
```

**3. Update Existing Users to SCRAM:**
```sql
-- Reset password to use SCRAM
ALTER USER postgres PASSWORD 'new_password';
```

### pg_hba.conf Configuration

**Edit pg_hba.conf for secure access:**
```bash
sudo nano /etc/postgresql/18/main/pg_hba.conf
```

**Recommended Configuration:**
```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# Local connections
local   all             postgres                                peer
local   all             all                                     scram-sha-256

# IPv4 local connections
host    all             all             127.0.0.1/32            scram-sha-256

# IPv6 local connections
host    all             all             ::1/128                 scram-sha-256

# Remote connections (specific IP only)
host    all             ngbb_user       192.168.1.100/32        scram-sha-256

# Application server subnet
host    ngbb_db         ngbb_user       10.0.0.0/24             scram-sha-256

# Reject all other connections
host    all             all             0.0.0.0/0               reject
```

**Authentication Methods:**
- **peer**: Use OS user authentication (local only)
- **scram-sha-256**: Most secure password authentication
- **md5**: Legacy, less secure (avoid if possible)
- **cert**: SSL certificate authentication
- **reject**: Explicitly reject connections

**Reload configuration:**
```bash
sudo systemctl reload postgresql
```

### SSL Certificate Authentication

**Generate certificates:**
```bash
# Create SSL directory
sudo mkdir -p /var/lib/postgresql/18/main/ssl
cd /var/lib/postgresql/18/main/ssl

# Generate server key
sudo openssl genrsa -out server.key 2048
sudo chmod 600 server.key

# Generate certificate signing request
sudo openssl req -new -key server.key -out server.csr

# Self-sign certificate (or use CA-signed for production)
sudo openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

# Change ownership
sudo chown postgres:postgres server.key server.crt
```

**Configure SSL in postgresql.conf:**
```conf
ssl = on
ssl_cert_file = '/var/lib/postgresql/18/main/ssl/server.crt'
ssl_key_file = '/var/lib/postgresql/18/main/ssl/server.key'
ssl_prefer_server_ciphers = on
ssl_min_protocol_version = 'TLSv1.2'
```

**Require SSL in pg_hba.conf:**
```conf
# Require SSL for remote connections
hostssl all             all             0.0.0.0/0               scram-sha-256
```

---

## Authorization

### Role-Based Access Control

**1. Create Roles:**
```sql
-- Read-only role
CREATE ROLE readonly;
GRANT CONNECT ON DATABASE ngbb_db TO readonly;
GRANT USAGE ON SCHEMA public TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO readonly;

-- Read-write role
CREATE ROLE readwrite;
GRANT CONNECT ON DATABASE ngbb_db TO readwrite;
GRANT USAGE, CREATE ON SCHEMA public TO readwrite;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO readwrite;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO readwrite;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO readwrite;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT USAGE, SELECT ON SEQUENCES TO readwrite;

-- Admin role
CREATE ROLE dbadmin WITH CREATEDB CREATEROLE;
GRANT ALL PRIVILEGES ON DATABASE ngbb_db TO dbadmin;
```

**2. Create Users and Assign Roles:**
```sql
-- Read-only user
CREATE USER reader WITH ENCRYPTED PASSWORD 'secure_pass_here';
GRANT readonly TO reader;

-- Application user (read-write)
CREATE USER app_user WITH ENCRYPTED PASSWORD 'secure_pass_here';
GRANT readwrite TO app_user;

-- Database administrator
CREATE USER db_manager WITH ENCRYPTED PASSWORD 'secure_pass_here';
GRANT dbadmin TO db_manager;
```

**3. Principle of Least Privilege:**
```sql
-- Grant minimal permissions for application user
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON specific_table TO app_user;
GRANT USAGE, SELECT ON SEQUENCE specific_seq TO app_user;
```

### Column-Level Security

```sql
-- Grant access to specific columns only
GRANT SELECT (id, name, email) ON users TO app_user;
GRANT UPDATE (name, email) ON users TO app_user;
```

### Row-Level Security (RLS)

**Enable and configure RLS:**
```sql
-- Enable RLS on table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Create policy: users can only see their own orders
CREATE POLICY user_orders_policy ON orders
    FOR SELECT
    USING (customer_id = current_user_id());

-- Create policy: users can only update their own orders
CREATE POLICY user_orders_update_policy ON orders
    FOR UPDATE
    USING (customer_id = current_user_id())
    WITH CHECK (customer_id = current_user_id());

-- Admin bypass (optional)
ALTER TABLE orders FORCE ROW LEVEL SECURITY;
CREATE POLICY admin_all_policy ON orders
    FOR ALL
    TO dbadmin
    USING (true);
```

### View Permissions

```sql
-- Check user permissions
SELECT grantee, privilege_type 
FROM information_schema.role_table_grants 
WHERE table_name='orders';

-- Check current user's privileges
SELECT * FROM information_schema.table_privileges 
WHERE grantee = current_user;

-- List all roles
\du
```

---

## Network Security

### Firewall Configuration

**UFW (Ubuntu Firewall):**
```bash
# Allow PostgreSQL from specific IP
sudo ufw allow from 192.168.1.100 to any port 5432

# Allow from application server subnet
sudo ufw allow from 10.0.0.0/24 to any port 5432

# Check rules
sudo ufw status numbered

# Delete rule if needed
sudo ufw delete [number]
```

**iptables:**
```bash
# Allow PostgreSQL from specific IP
sudo iptables -A INPUT -p tcp -s 192.168.1.100 --dport 5432 -j ACCEPT

# Drop all other PostgreSQL connections
sudo iptables -A INPUT -p tcp --dport 5432 -j DROP

# Save rules
sudo netfilter-persistent save
```

### Bind to Specific Interface

```bash
sudo nano /etc/postgresql/18/main/postgresql.conf

# Listen on specific IP only (not all interfaces)
listen_addresses = '127.0.0.1,10.0.0.5'

# Or localhost only
listen_addresses = 'localhost'

sudo systemctl restart postgresql
```

### Port Configuration

```conf
# Change default port (security through obscurity)
port = 5433  # Instead of default 5432

# Don't forget to update firewall rules
```

---

## Encryption

### Data at Rest Encryption

**1. Full Disk Encryption (Recommended):**
```bash
# Use LUKS for Linux disk encryption
# Configure during OS installation or:
sudo cryptsetup luksFormat /dev/sdb
sudo cryptsetup luksOpen /dev/sdb pgdata_encrypted
sudo mkfs.ext4 /dev/mapper/pgdata_encrypted
```

**2. Filesystem-Level Encryption:**
```bash
# Use encfs or similar
sudo apt install encfs
encfs /encrypted/postgresql /var/lib/postgresql
```

**3. Transparent Data Encryption (TDE):**
- Not natively supported in PostgreSQL
- Consider enterprise solutions or extensions
- Use application-level encryption for sensitive fields

### Application-Level Encryption

**Encrypt sensitive columns:**
```sql
-- Using pgcrypto extension
CREATE EXTENSION pgcrypto;

-- Encrypt data
INSERT INTO users (name, ssn_encrypted) 
VALUES ('John Doe', pgp_sym_encrypt('123-45-6789', 'encryption_key'));

-- Decrypt data
SELECT name, pgp_sym_decrypt(ssn_encrypted::bytea, 'encryption_key') AS ssn 
FROM users;

-- Hash passwords (one-way)
INSERT INTO users (username, password_hash) 
VALUES ('john', crypt('user_password', gen_salt('bf')));

-- Verify password
SELECT * FROM users 
WHERE username = 'john' 
AND password_hash = crypt('user_password', password_hash);
```

### SSL/TLS Connections

**Enforce SSL for all connections:**
```conf
# postgresql.conf
ssl = on
ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL'
ssl_prefer_server_ciphers = on
ssl_min_protocol_version = 'TLSv1.2'

# pg_hba.conf - require SSL
hostssl all             all             0.0.0.0/0               scram-sha-256
```

**Client-side SSL verification:**
```bash
# Connect with SSL
psql "host=localhost port=5432 dbname=ngbb_db user=postgres sslmode=require"

# SSL modes:
# disable - No SSL
# allow - Try SSL, fallback to non-SSL
# prefer - Try SSL first, fallback to non-SSL
# require - Require SSL
# verify-ca - Require SSL and verify server certificate
# verify-full - Require SSL, verify certificate and hostname
```

---

## Audit Logging

### Configure Logging

**Edit postgresql.conf:**
```conf
# Enable logging
logging_collector = on
log_destination = 'stderr'
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_rotation_age = 1d
log_rotation_size = 100MB

# What to log
log_connections = on
log_disconnections = on
log_duration = off
log_line_prefix = '%t [%p]: user=%u,db=%d,app=%a,client=%h '
log_timezone = 'UTC'

# Log all DDL statements
log_statement = 'ddl'

# Log statements taking longer than 100ms
log_min_duration_statement = 100

# Log authentication attempts
log_connection_attempts = on
```

### Advanced Audit with pgAudit

**Install pgAudit extension:**
```bash
sudo apt install postgresql-18-pgaudit
```

**Enable and configure:**
```sql
-- Load extension
CREATE EXTENSION pgaudit;

-- Configure audit logging
ALTER SYSTEM SET pgaudit.log = 'write, ddl, role';
ALTER SYSTEM SET pgaudit.log_catalog = off;
ALTER SYSTEM SET pgaudit.log_parameter = on;
ALTER SYSTEM SET pgaudit.log_relation = on;

-- Reload configuration
SELECT pg_reload_conf();
```

**pgAudit log classes:**
- **READ**: SELECT, COPY
- **WRITE**: INSERT, UPDATE, DELETE, TRUNCATE, COPY
- **FUNCTION**: Function calls
- **ROLE**: GRANT, REVOKE, CREATE/DROP ROLE
- **DDL**: CREATE, ALTER, DROP
- **MISC**: DISCARD, FETCH, CHECKPOINT, etc.

### Monitor Authentication Attempts

**Create monitoring script:**
```bash
#!/bin/bash
# Monitor failed authentication attempts

LOG_FILE="/var/log/postgresql/postgresql-18-main.log"
ALERT_EMAIL="admin@example.com"

# Check for failed authentication in last hour
FAILED_AUTHS=$(grep "authentication failed" $LOG_FILE | grep "$(date -d '1 hour ago' +%Y-%m-%d)" | wc -l)

if [ $FAILED_AUTHS -gt 10 ]; then
    echo "WARNING: $FAILED_AUTHS failed authentication attempts in the last hour" | \
        mail -s "PostgreSQL Security Alert" $ALERT_EMAIL
fi
```

---

## Security Best Practices

### 1. Regular Security Updates

```bash
# Keep PostgreSQL updated
sudo apt update
sudo apt upgrade postgresql-18 postgresql-18-postgis-3

# Check for security advisories
# Visit: https://www.postgresql.org/support/security/
```

### 2. Secure Configuration Files

```bash
# Restrict file permissions
sudo chmod 600 /etc/postgresql/18/main/postgresql.conf
sudo chmod 600 /etc/postgresql/18/main/pg_hba.conf
sudo chown postgres:postgres /etc/postgresql/18/main/*.conf
```

### 3. Disable Unnecessary Features

```sql
-- Remove unused extensions
DROP EXTENSION IF EXISTS extension_name;

-- Revoke PUBLIC privileges
REVOKE ALL ON SCHEMA public FROM PUBLIC;

-- Remove default postgres user if not needed (create other superuser first)
-- CREATE ROLE admin WITH SUPERUSER LOGIN PASSWORD 'secure_pass';
-- DROP ROLE postgres;
```

### 4. Backup Security

```bash
# Encrypt backups
pg_dump -U postgres ngbb_db | gpg -e -r admin@example.com > backup.sql.gpg

# Secure backup storage
chmod 600 /backup/*.dump
chown postgres:postgres /backup/

# Store backups off-site
rsync -avz --delete /backup/ remote-server:/secure-backups/
```

### 5. Monitor Security Events

**Create security monitoring script:**
```bash
#!/bin/bash
# Security event monitor

LOG_FILE="/var/log/postgresql/postgresql-18-main.log"

echo "=== Security Events in Last 24 Hours ==="

# Failed authentications
echo "Failed Authentication Attempts:"
grep "authentication failed" $LOG_FILE | grep "$(date +%Y-%m-%d)" | wc -l

# Unauthorized access attempts
echo "Connection Rejections:"
grep "no pg_hba.conf entry" $LOG_FILE | grep "$(date +%Y-%m-%d)" | wc -l

# Privilege escalation attempts
echo "Authorization Failures:"
grep "permission denied" $LOG_FILE | grep "$(date +%Y-%m-%d)" | wc -l

# DDL operations
echo "DDL Operations:"
grep -E "(CREATE|DROP|ALTER)" $LOG_FILE | grep "$(date +%Y-%m-%d)" | wc -l
```

### 6. Environment Variable Security

```bash
# Never store passwords in command history
export HISTCONTROL=ignorespace

# Use .pgpass for password management
cat > ~/.pgpass << EOF
localhost:5432:ngbb_db:postgres:secure_password
EOF
chmod 600 ~/.pgpass

# Use environment variables for applications
export PGHOST=localhost
export PGPORT=5432
export PGDATABASE=ngbb_db
export PGUSER=app_user
export PGPASSWORD=secure_password
```

### 7. Regular Security Audits

```sql
-- Check for weak passwords (requires password hashes)
-- Review user list
SELECT usename, valuntil, usesuper, usecreatedb, usecreaterole
FROM pg_user
ORDER BY usename;

-- Check for users without password expiration
SELECT usename FROM pg_user WHERE valuntil IS NULL AND usename != 'postgres';

-- Review table permissions
SELECT grantee, table_schema, table_name, privilege_type
FROM information_schema.table_privileges
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY grantee, table_name;

-- Check for public schema access
SELECT * FROM information_schema.role_table_grants 
WHERE grantee = 'PUBLIC';
```

---

## Security Checklist

### Essential Security Measures

- [ ] **Strong passwords** for all database users
- [ ] **Password encryption** using scram-sha-256
- [ ] **pg_hba.conf** properly configured (specific IPs, no trust method)
- [ ] **SSL/TLS** enabled for all connections
- [ ] **Firewall** configured to restrict port 5432 access
- [ ] **listen_addresses** set to specific IPs (not '*')
- [ ] **Regular updates** applied to PostgreSQL
- [ ] **File permissions** secured (600 for config files)
- [ ] **Audit logging** enabled (connections, disconnections, DDL)
- [ ] **Backups** encrypted and stored securely
- [ ] **Monitoring** configured for security events
- [ ] **Row-level security** implemented where appropriate
- [ ] **Least privilege** principle applied to all users/roles
- [ ] **Default postgres user** password changed or disabled
- [ ] **PUBLIC schema** permissions revoked
- [ ] **Unused extensions** removed
- [ ] **pgAudit** installed and configured
- [ ] **Security updates** monitored
- [ ] **Regular security audits** scheduled
- [ ] **Incident response plan** documented

### Production Environment Additional Measures

- [ ] **Certificate-based authentication** for critical systems
- [ ] **Network segmentation** (database on private subnet)
- [ ] **Intrusion detection** system configured
- [ ] **Full disk encryption** enabled
- [ ] **Backup verification** automated
- [ ] **Disaster recovery** plan tested
- [ ] **Security training** for database administrators
- [ ] **Compliance requirements** met (GDPR, HIPAA, etc.)
- [ ] **Third-party security audit** completed
- [ ] **Vulnerability scanning** automated

---

<div align="center">

**[Back to PostgreSQL Guide](./README.md)** • **[View All Services](../README.md)**

</div>

