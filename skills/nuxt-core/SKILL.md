---
name: nuxt-core
description: Nuxt 3 and 4 app structure, runtimeConfig, composables, and SSR-safe state. Use when changing general Nuxt pages, layouts, config, or composables.
---

# Nuxt Core

Detect the installed `nuxt` version and directory layout first.

- Nuxt 4 (`evenyx.io/www`, `produtor-www`, `fila/www`, FilaPass apps): source lives in `app/`.
- Nuxt 3 (`evenyx-www`, MixPag `src/www`): `pages/` may still sit at the project root.

## Workflow

1. Read `nuxt.config.*`, `package.json`, and neighboring pages/composables.
2. Keep pages as composition. Put reusable logic in composables.
3. Use `runtimeConfig` for secrets. Public config is client-visible.
4. Use `useState` for SSR-shared state. Do not keep mutable module singletons.
5. Validate with the scripts that exist: `typecheck`, `test`, `build`.

## Defaults

- Follow the repo's Nuxt UI, Pinia, and Tailwind versions. Do not add modules the app does not use.
- Call same-origin BFF routes when the browser must not see API tokens (`produtor-www` `/promoter/*`).
- Cover loading, empty, error, and success on new screens.
- Prefer Nuxt 4 `app/` layout for new files in Nuxt 4 apps.

## More

Read `reference.md` only for layout or runtimeConfig details.
