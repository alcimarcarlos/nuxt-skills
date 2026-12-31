---
name: nuxt-server-api-nitro
description: Nitro server routes, BFF proxies, validation, uploads, and safe error handling. Use when changing server/api, server/routes, or server middleware.
---

# Nuxt Server and BFF

1. Read existing `server/` routes and middleware before adding a proxy.
2. Validate input. Do not forward raw bodies to Laravel without checks.
3. Keep API origins and secrets in private runtimeConfig.
4. Mask upstream errors. Log without tokens or PII.
5. For uploads, enforce size/MIME and use presigned URLs when the project already stores files in S3/R2.

## Project notes

- Keep browser calls on the same-origin BFF routes the app already exposes.
- Fail closed when a required private API origin or secret is missing.
- Keep protected non-public assets out of `public/`.
- Same-origin mutation checks must accept the public host behind the CDN or host, not only the internal host.
- Avoid catch-all open proxies.

Read `reference.md` for handler examples.
