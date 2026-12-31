# Nuxt Skills

Canonical skills live in `skills/<name>/SKILL.md`. `.cursor/skills/` contains aliases only.

## How to work

- Detect Nuxt 3 vs 4 and whether source lives in `app/` or the repo root.
- Load the smallest matching skill. Read `reference.md` only when needed.
- Follow local modules: Nuxt UI, Pinia, Tailwind, `nuxt-security`.
- Keep diffs small.

## Skill routing

- General Nuxt work: `nuxt-core`
- Data loading: `nuxt-data-fetching`
- BFF / `server/`: `nuxt-server-api-nitro`
- Login/session: `nuxt-auth-session`
- Headers, secrets, LGPD, logs: `nuxt-security`
- Amplify Hosting or Gen 2: skills from `nuxt-amplify-skills`

Do not assume Cognito. Evenyx `produtor-www` is Amplify Hosting plus a Laravel BFF.

## Validation

Run existing `typecheck`, `test`, and `build` scripts.
