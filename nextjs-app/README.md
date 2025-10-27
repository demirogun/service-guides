# Next.js Application Deployment

<div align="center">

**React framework for production-grade applications**

[![Next.js](https://img.shields.io/badge/Next.js-14.x-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.x-blue.svg)](https://react.dev/)

</div>

---

## Overview

Next.js is a React framework for building full-stack web applications. It provides features like server-side rendering, static site generation, API routes, and automatic code splitting out of the box.

### Key Features

- ✅ Server-side rendering (SSR)
- ✅ Static site generation (SSG)
- ✅ API routes (serverless functions)
- ✅ Automatic code splitting
- ✅ Built-in CSS and Sass support
- ✅ Fast refresh for instant feedback
- ✅ Image optimization

### Deployment Options

- Docker containerization
- Dokploy platform
- Vercel (official platform)
- Traditional VPS with PM2
- Cloud platforms (AWS, GCP, Azure)

---

## Documentation

### 📖 Quick Links

| Guide | Description |
|-------|-------------|
| **[Setup Guide](./setup.md)** | Deployment configuration and setup |
| **[Backup & Restore](./backup.md)** | Asset and configuration backup |
| **[Maintenance](./maintenance.md)** | Updates and dependency management |
| **[Troubleshooting](./troubleshooting.md)** | Common issues and debugging |
| **[Performance](./performance.md)** | Optimization and caching strategies |
| **[Security](./security.md)** | Security best practices |

---

## Quick Start

### Prerequisites

- Node.js 18.x or later
- Docker (for containerized deployment)
- Domain name (for production)

### Docker Deployment (Recommended)

**Create Dockerfile:**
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

**For detailed setup, see the [Setup Guide](./setup.md).**

---

## Basic Operations

### Development Server

```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

### Start Production Server

```bash
npm start
```

### Run Tests

```bash
npm test
```

---

## Support & Resources

### Official Documentation

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Deployment](https://nextjs.org/docs/deployment)
- [Next.js Examples](https://github.com/vercel/next.js/tree/canary/examples)

### Community

- [Next.js Discord](https://nextjs.org/discord)
- [Next.js GitHub](https://github.com/vercel/next.js)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/next.js)

---

## Version Information

- **Next.js**: 14.x
- **Node.js**: 18.x+
- **React**: 18.x
- **Package Manager**: npm or pnpm

---

<div align="center">

**[Back to Service Guides](../README.md)**

</div>

