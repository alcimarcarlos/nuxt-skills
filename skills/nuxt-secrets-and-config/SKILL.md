---
name: nuxt-secrets-and-config
description: Nuxt runtimeConfig and secret handling. Use when changing environment variables or public vs private config.
---

# Nuxt Secrets and Config

Private values stay in `runtimeConfig`. Only non-secret values go in `runtimeConfig.public`. Never commit `.env` secrets.
