---
name: nuxt-bff-hardening
description: Harden Nuxt BFF proxies and server routes. Use when a server proxy forwards browser calls to an upstream API.
---

# Nuxt BFF Hardening

Validate input, bound body size, mask upstream errors, and keep secrets on the server. Reject open catch-all proxies. Same-origin mutation checks must accept the public host behind CDN/Amplify. Prefer `nuxt-server-api-nitro` for new BFF work.
