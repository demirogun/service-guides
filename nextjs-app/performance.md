# Next.js App Performance Guide

Performance optimization strategies.

---

## Image Optimization

```tsx
import Image from 'next/image'

export default function MyImage() {
  return (
    <Image
      src="/photo.jpg"
      width={500}
      height={300}
      alt="Photo"
      loading="lazy"
      placeholder="blur"
    />
  )
}
```

---

## Code Splitting

```tsx
import dynamic from 'next/dynamic'

const DynamicComponent = dynamic(() => import('../components/Heavy'), {
  loading: () => <p>Loading...</p>,
  ssr: false
})
```

---

## Caching Strategies

### Revalidation

```tsx
// app/page.tsx
export const revalidate = 3600 // Revalidate every hour

export default async function Page() {
  const data = await fetch('https://api.example.com/data', {
    next: { revalidate: 3600 }
  })
  return <div>{/* ... */}</div>
}
```

### Static Generation

```tsx
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/posts').then(res => res.json())
  return posts.map((post) => ({ id: post.id }))
}
```

---

## Bundle Analysis

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // other config
})
```

Run: `ANALYZE=true npm run build`

---

<div align="center">

**[Back to Next.js Guide](./README.md)** • **[View All Services](../README.md)**

</div>

