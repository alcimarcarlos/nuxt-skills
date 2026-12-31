---
name: nuxt-data-fetching
description: Nuxt data fetching with useAsyncData, useFetch, stable keys, and SSR payload hygiene. Use when loading or mutating remote data in pages or composables.
---

# Nuxt Data Fetching

1. Prefer `useAsyncData` / `useFetch` for SSR data. Use `$fetch` for client-only actions.
2. Use stable keys derived from route and filters.
3. Handle pending, error, and empty states.
4. Do not refetch the same payload in parent and child without a shared key.
5. Keep secrets on the server. Browser calls go to same-origin BFF routes when required.

Evenyx `www` and `produtor-www` talk to Laravel APIs through Nuxt server routes. MixPag `src/www` is Nuxt 3 with i18n.
