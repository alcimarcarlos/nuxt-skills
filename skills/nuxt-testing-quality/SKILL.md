---
name: nuxt-testing-quality
description: Nuxt and Vue test quality with Vitest, Nuxt test utils, and CI checks. Use when adding tests or finishing a frontend change.
---

# Nuxt Testing

1. Use the runner already in the app (`vitest`, `@nuxt/test-utils`).
2. Test composables and server routes for logic. Keep page tests focused on states and contracts.
3. Run `typecheck` and the existing test script. Add lint only if the project has it.
4. Do not add Playwright or a new CI stack unless asked.

`produtor-www` Definition of Done includes `npm run typecheck`, `npm test`, and `npm run build`.
