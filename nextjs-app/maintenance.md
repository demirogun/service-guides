# Next.js App Maintenance Guide

Regular maintenance tasks.

---

## Update Dependencies

```bash
# Check outdated packages
npm outdated

# Update all packages
npm update

# Update to latest (major versions)
npx npm-check-updates -u
npm install
```

---

## Clear Build Cache

```bash
# Remove .next directory
rm -rf .next

# Remove node_modules
rm -rf node_modules
npm install

# Rebuild
npm run build
```

---

## Monitor and Optimize

```bash
# Analyze bundle size
npm run build
# Check .next/analyze output

# Check for unused dependencies
npx depcheck
```

---

<div align="center">

**[Back to Next.js Guide](./README.md)** • **[View All Services](../README.md)**

</div>

