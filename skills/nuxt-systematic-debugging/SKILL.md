---
name: nuxt-systematic-debugging
description: Nuxt debugging that separates SSR, client, and Nitro failures. Use when diagnosing hydration errors, BFF bugs, or failing frontend tests.
---

# Nuxt Debugging

1. Reproduce on the same side as the failure: SSR HTML, client hydration, or Nitro route.
2. Check payload, cookies, and runtimeConfig before rewriting components.
3. Change one variable. Re-run the same page or test.
4. Add a regression test when Vitest or `@nuxt/test-utils` already exists.

Hydration mismatches usually come from client-only values rendered on the server.
