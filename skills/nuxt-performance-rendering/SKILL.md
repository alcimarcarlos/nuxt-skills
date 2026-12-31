---
name: nuxt-performance-rendering
description: Nuxt rendering performance, routeRules, payload size, and lazy loading. Use when improving SSR speed, bundle size, or cache behavior.
---

# Nuxt Performance

1. Measure the actual bottleneck: payload, waterfall, bundle, or image weight.
2. Use `routeRules` for cacheable public pages. Do not cache authenticated panel HTML.
3. Lazy-load heavy widgets (charts, seat maps) that are not needed for first paint.
4. Keep `useAsyncData` payloads small. Do not ship unused API fields.
5. Match the hosting mode: Node, Amplify adapter, or static generate.

`produtor-www` runs on Amplify with a Nitro preset. Preserve that preset when changing Nuxt config.
