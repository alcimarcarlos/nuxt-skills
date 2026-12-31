---
name: nuxt-secret-scanning
description: Scan Nuxt apps for leaked keys and unsafe public config. Use when auditing secrets or finishing config changes.
---

# Nuxt Secret Scanning

Check `runtimeConfig.public`, client bundles, and committed env files for tokens and keys. Fail the change if a secret would ship to the browser.
