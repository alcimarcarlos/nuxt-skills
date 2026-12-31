---
name: nuxt-multitenant-merchants
description: Multi-tenant Nuxt context for merchants, promoters, and branded hosts. Use when resolving tenant, event, or workspace context in SSR.
---

# Nuxt Multi-Tenant Context

1. Resolve tenant, merchant, or equivalent actor on the server from host, session, or route. Do not trust client-only state.
2. Scope every API call and cache key by that tenant.
3. Keep branding data public-safe. Do not leak another tenant's config into the payload.
4. Apply the isolation levels the app already uses, such as workspace, merchant, or event context.

Fail closed when tenant resolution fails.
