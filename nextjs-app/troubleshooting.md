# Next.js App Troubleshooting Guide

Common issues and solutions.

---

## Build Failures

### Module Not Found

```bash
# Clear cache and reinstall
rm -rf .next node_modules
npm install
npm run build
```

### Out of Memory

```bash
# Increase Node.js memory
NODE_OPTIONS='--max-old-space-size=4096' npm run build
```

---

## Runtime Errors

### API Route Not Working

- Check file naming: `app/api/route.ts` or `pages/api/endpoint.ts`
- Verify HTTP method handling (GET, POST, etc.)
- Check CORS configuration

### Environment Variables Not Loading

- Restart development server after changing `.env.local`
- Ensure variables start with `NEXT_PUBLIC_` for client-side access
- Check next.config.js env configuration

---

## Performance Issues

```bash
# Enable verbose logging
DEBUG=* npm run dev

# Check bundle size
npm run build
# Review output for large bundles
```

---

<div align="center">

**[Back to Next.js Guide](./README.md)** • **[View All Services](../README.md)**

</div>

