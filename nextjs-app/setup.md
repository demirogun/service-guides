# Next.js App Setup Guide

Complete deployment guide for Next.js applications.

---

## Project Structure

```
myapp/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── api/
├── public/
├── components/
├── lib/
├── package.json
├── next.config.js
├── Dockerfile
├── docker-compose.yml
└── .env.local
```

---

## Docker Deployment

### Dockerfile (Standalone Output)

```dockerfile
# Base stage with common dependencies
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Copy package files
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Set environment variables for build
ENV NEXT_TELEMETRY_DISABLED=1

# Build the application
RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Create a non-root user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy necessary files
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

# Copy messages directory for i18n support
COPY --from=builder /app/messages ./messages

# Set the correct permissions
RUN chown -R nextjs:nodejs /app

USER nextjs

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# Start the application
CMD ["node", "server.js"]
```

### next.config.js

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
  images: {
    domains: ['your-cdn-domain.com'],
  },
  env: {
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
  },
}

module.exports = nextConfig
```

### Environment Variables

```env
# .env.local
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
NEXT_PUBLIC_API_URL=https://api.example.com
NEXTAUTH_SECRET=your-secret-here
NEXTAUTH_URL=https://yourdomain.com
```

---

## Deploy to Dokploy

1. **Prepare Git Repository:**
   - Push Next.js project to Git
   - Include Dockerfile and next.config.js
   - Ensure `output: 'standalone'` in next.config.js

2. **Create Application in Dokploy:**
   - Source: Git Repository
   - Build Type: Dockerfile
   - Port: 3000

3. **Add Environment Variables:**
   - Add all public variables (NEXT_PUBLIC_*)
   - Add secrets (API keys, database URLs)

4. **Configure Domain:**
   - Add custom domain
   - Enable SSL

5. **Deploy:**
   - Click Deploy
   - Monitor build logs

---

## PM2 Deployment (Alternative)

```bash
# Install PM2
npm install -g pm2

# Build application
npm run build

# Start with PM2
pm2 start npm --name "nextjs-app" -- start

# Save PM2 configuration
pm2 save
pm2 startup
```

### ecosystem.config.js

```javascript
module.exports = {
  apps: [{
    name: 'nextjs-app',
    script: 'npm',
    args: 'start',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    instances: 'max',
    exec_mode: 'cluster'
  }]
}
```

---

## Nginx Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Initial Deployment Steps

```bash
# Build and start with Docker Compose
docker compose up -d --build

# Check logs
docker compose logs -f web

# Access application
curl http://localhost:3000
```

---

<div align="center">

**[Back to Next.js Guide](./README.md)** • **[View All Services](../README.md)**

</div>

