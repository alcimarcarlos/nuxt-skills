---
name: nuxt-security
description: Nuxt security headers, secrets, logging redaction, uploads, and LGPD-minded data handling. Use when hardening SSR apps, runtimeConfig, or server routes.
---

# Nuxt Security

1. Private secrets stay in `runtimeConfig`, never `runtimeConfig.public` or client bundles.
2. Use the app's existing header/CSP module (`nuxt-security` in FilaPass `fila/www`) instead of adding a second one.
3. Cookies: HttpOnly, Secure in production, explicit SameSite.
4. Validate and rate-limit mutating server routes. Bound body size.
5. Redact tokens, cookies, KYC, payment, and personal data from logs.
6. Scan for committed secrets before finishing config changes.

LGPD: collect the minimum, keep consent flows if the app already has them, and do not add trackers casually.

Read `reference.md` for the audit checklist.
