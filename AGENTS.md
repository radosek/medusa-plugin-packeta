# AGENTS.md

`medusa-plugin-packeta` — Packeta (Zásilkovna) fulfillment provider, module, admin UI and storefront widget helper for Medusa v2. Published to npm. `README.md` is the user documentation; `docs/superpowers/specs/` holds design records.

## Commands

Use Node.js 22.22 or later for development (the dev dependencies use the latest Medusa). `engines` describes the stores that install the plugin, not the development setup.

```bash
bun install
bun run check              # format:check + lint + typecheck + unit tests (CI runs this)
bun run format             # oxfmt, rewrites files
bun run build              # medusa plugin:build -> .medusa/server
bun run test:integration   # boots this repo as a Medusa app against integration-tests/mock-packeta.ts
                           # needs Postgres: DB_HOST DB_PORT DB_USERNAME DB_PASSWORD
bun run smoke              # live Packeta account (creates and cancels a real packet)
scripts/dev-install.sh <medusa-app>   # build, pack and install into a local app
```

## Layout

- `src/providers/packeta/` fulfillment provider (`service.ts`), options and types (`types.ts`), Packeta clients in `lib/`, unit tests in `__tests__/`.
- `src/modules/packeta/` `packeta_packet` model, migrations, module service (feed, client, options for routes).
- `src/api/` admin and store routes, `/hooks/packeta` webhook; shared helpers in `src/api/lib/`.
- `src/workflows/`, `src/subscribers/`, `src/jobs/`, `src/links/` Medusa file conventions.
- `src/admin/` widgets, route and components; strings in `src/admin/lib/i18n.ts` (en + cs).
- `src/widget/` dependency-free storefront helper, exported as `medusa-plugin-packeta/widget`.
- `medusa-config.ts` exists only for the integration test runner; it is not published.

## Rules

- **Medusa compatibility is a contract.** Peer dependencies stay `2.x` and `engines` keeps Node 20.19, so stores on older Medusa can install and update. `package-contract.spec.ts` enforces it. Dev dependencies track the latest Medusa; check new code against older hosts (no React 19-only APIs in `src/admin`, only `@medusajs/ui` components that exist in 4.0).
- `@mikro-orm/*` dev versions must equal the ones the pinned Medusa uses. TypeScript stays on the newest release with a JS compiler API (6.x): ts-jest and `medusa plugin:build` need it, 7.x has none.
- Server code imports through `#src/*`, not deep relative paths.
- Validate every provider option in `validatePacketaOptions`; reject unknown keys and wrong types instead of ignoring them.
- No runtime dependencies. Use `fetch` and `node:crypto`.
- User documentation (README, CHANGELOG, `docs/*.md`) is written in ASD-STE100 Simplified Technical English: short sentences, active voice, one instruction per sentence. Design records in `docs/superpowers/specs/` are exempt.
- Every user-visible change gets a CHANGELOG entry under the next version.
- Release: branch `release/x.y.z`, PR to `main`, CI green, merge, then `npm publish` from `main`.
- Packeta has no sandbox. Never run `smoke` with production credentials unless asked; test packets are free until consigned, cancel them.
