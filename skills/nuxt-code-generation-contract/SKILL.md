---
name: nuxt-code-generation-contract
description: Delivery contract for new Nuxt screens, composables, and Nitro routes. Use when generating a new frontend feature rather than a tiny edit.
---

# Nuxt Delivery Contract

1. List the files: page, components, composable, types, server route if needed, tests.
2. Define props/types and API envelopes from the real backend. Do not invent fields.
3. Cover loading, empty, error, unauthorized, and success.
4. Add a focused test when the project already has Vitest or `@nuxt/test-utils`.
5. Run typecheck and the existing test script.

Follow the target app. `produtor-www` must keep parity with the producer app and use `promoter` in code.
