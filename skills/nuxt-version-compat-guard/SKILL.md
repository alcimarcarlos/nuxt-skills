---
name: nuxt-version-compat-guard
description: Nuxt 3 to 4 compatibility checks for directories, composables, and deprecated APIs. Use when migrating Nuxt versions or writing code that must run on both.
---

# Nuxt Version Guard

1. Read the installed `nuxt` version. Do not assume Nuxt 5.
2. Nuxt 4 apps use `app/` for pages, components, composables, and middleware.
3. Avoid Bridge/legacy APIs (`useContext`, `ssrRef`, `@nuxtjs/composition-api`).
4. Await Nuxt hooks. Do not rely on hook promise helpers.
5. Keep Vite config compatible with the installed Nuxt major.

Evenyx still has Nuxt 3 (`evenyx-www`) and Nuxt 4 (`www`, `produtor-www`). Match the app you are in.
