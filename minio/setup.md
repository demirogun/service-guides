# MinIO Setup Guide

Complete installation guide for MinIO with Traefik or Dokploy.

---

## Prerequisites

### For VPS with Traefik

- Ubuntu/Debian VPS
- Docker Engine and Docker Compose v2
- Traefik reverse proxy running
- Domains pointing to server:
  - API: `s3.example.com`
  - Console: `s3-portal.example.com`

### For Dokploy

- Dokploy instance running
- Access to Dokploy dashboard

---

## VPS Setup with Traefik

### 1. Prepare System

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Create project directory
sudo mkdir -p /opt/minio
cd /opt/minio
```

### 2. Create Environment File

```bash
sudo nano .env
```

```env
# MinIO Root Credentials
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=your-secure-password-min-8-chars

# MinIO Browser Redirect URL
MINIO_BROWSER_REDIRECT_URL=https://s3-portal.example.com
```

### 3. Verify Traefik Network

```bash
docker network ls | grep docker-network

# If not exists
docker network create docker-network
```

### 4. Start MinIO

```bash
docker compose up -d

# Check logs
docker compose logs -f minio
```

### 5. Access Services

- API: `https://s3.example.com`
- Console: `https://s3-portal.example.com`

---

## Dokploy Setup

### 1. Access Dokploy Dashboard

Log in to your Dokploy instance.

### 2. Create New Project

1. Click "New Project" or "Create Project"
2. Name: `minio-storage`
3. Type: "Docker Compose"

### 3. Upload Configuration

Upload `dockploy/docker-compose.yml` (optimized for Dokploy without Traefik labels).

### 4. Configure Environment Variables

In Dokploy project settings:

- `MINIO_ROOT_USER`: admin
- `MINIO_ROOT_PASSWORD`: (strong password)
- `MINIO_BROWSER_REDIRECT_URL`: (console URL if using custom domain)

### 5. Configure Domains (Optional)

In Dokploy domain settings:
- API: `s3.example.com` → Port 9000
- Console: `s3-portal.example.com` → Port 9001

### 6. Deploy

Click "Deploy" and monitor logs.

---

## Verification

### Check Container Status

```bash
docker ps | grep minio
docker logs efloraofturkiye-minio
```

### Test API Endpoint

```bash
# Should return 403 (normal for S3 API without authentication)
curl -I https://s3.example.com
```

### Access Web Console

1. Navigate to console URL
2. Login with `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD`
3. Create test bucket
4. Upload test file

---

## MinIO Client Setup

```bash
# Download MinIO Client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure alias
mc alias set myminio https://s3.example.com admin your-password

# Test connection
mc admin info myminio

# List buckets
mc ls myminio
```

---

## AWS CLI Configuration

```bash
# Install AWS CLI
pip install awscli

# Configure
aws configure --profile minio
# AWS Access Key ID: your_MINIO_ROOT_USER
# AWS Secret Access Key: your_MINIO_ROOT_PASSWORD
# Default region: us-east-1
# Default output: json

# Edit ~/.aws/config to add endpoint
[profile minio]
region = us-east-1
output = json
s3 =
    endpoint_url = https://s3.example.com
    signature_version = s3v4

# Test
aws --profile minio s3 ls
```

---

<div align="center">

**[Back to MinIO Guide](./README.md)** • **[View All Services](../README.md)**

</div>

