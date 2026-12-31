---
name: nuxt-auth-session
description: Nuxt session cookies, route middleware, CSRF, and SSR auth isolation. Use when changing login, session, or protected routes.
---

# Nuxt Auth and Session

1. Detect the real session model. Evenyx producer panel uses a server session secret and BFF, not localStorage tokens.
2. Prefer HttpOnly cookies. Do not store sensitive tokens in `localStorage`.
3. Keep middleware cheap. Enforce authorization on the server/API, not only by hiding UI.
4. Isolate per-request auth state. Do not reuse cookie-derived state across Nitro requests.
5. Handle expiry and multi-tab logout when the app already does.

Biometrics and secure device storage belong to the native producer app, not the Nuxt panel.
