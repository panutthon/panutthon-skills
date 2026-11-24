# Tooling requirements

Requirements only. Write the actual config files for each project with the current tool versions. Every guard below must be **proven**: add a deliberate violation, watch the check fail, remove it.

## TypeScript

- One base config at the repo root, extended by every workspace.
- Turn on: `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`. `exactOptionalPropertyTypes` is optional; decide at setup and keep it.
- `any` is not allowed without a comment explaining why; prefer `unknown` and narrow it.
- `packages/shared` is consumed as a workspace package (by its package name), never by a relative path that climbs out of an app.
- Path alias in the web app: one alias for `src` (for example `@/`). No deep relative imports across feature folders.

## Web lint guard

Use the `no-restricted-imports` rule (ESLint flat config) with an override that re-allows the imports inside the wrapper folders.

Restricted everywhere in `apps/web/src` **except** `src/components/ui/**` and `src/lib/**`:
- the select library (`react-select`)
- the date-picker library (`react-datepicker`)
- the toast library (`sonner`)
- the rich-text editor packages and the chart library, once added
- the HTTP library (`axios`); everything goes through `lib/http`
- `dayjs` plug-ins for time zones and UTC; only the time helper in `lib` loads them

The error message for each restriction names the wrapper to use instead, so the person or agent who hits it knows where to go.

Also enable the React hooks rules and the "only export components" rule for fast refresh.

## API lint guard

Restricted everywhere in `apps/api/src` **except** the listed folder:
- the database client constructor (`PrismaClient` from `@prisma/client`): allowed only in `src/prisma/**`
- `dayjs` time-zone and UTC plug-ins: allowed only in the time-helper file under `src/common/utils`
- importing anything from `apps/web`

Controllers must not import the Prisma service. If the lint tool cannot express that cleanly, add a pattern restriction for files ending in `.controller.ts`.

## Environment

- Each app validates its environment at start-up with a zod schema in one file (`apps/api/src/config`, `apps/web/src/lib/env`). A missing or malformed value stops the app with a message naming the key.
- Group the keys by purpose: database, auth secrets and token lifetimes, mail, public front-end URL used in e-mail links, CORS origins, file storage path, feature flags.
- `.env.example` is committed and lists every key with a safe placeholder and a one-line comment. `.env` files are git-ignored.
- Web-exposed variables use the bundler's public prefix and never contain secrets.

## Process manager

- One process-manager config per deployable app (pm2 `ecosystem.config.cjs`), with the app name, port from env, and log file paths.
- The API start command applies pending database migrations **before** starting the server, so no environment runs code against an old schema.
- The web app is served as built static files.

## Scripts every workspace has

- `dev`, `build`, `lint`, `typecheck`
- A root script that runs `lint` and `typecheck` across all workspaces; "done" means this passes.
- Pure logic (date math, permission resolution, formatting) gets small runnable checks or unit tests next to the code.

## Proving the guards at setup

1. In a page, import the select library directly → web lint must fail with the wrapper hint.
2. In a controller, import the database client → API lint must fail.
3. Remove a required env key → the API must refuse to start, naming the key.
4. Remove both violations and restore the key → everything passes.
