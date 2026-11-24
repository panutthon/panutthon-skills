# Architecture: where everything lives

The structure exists so every reusable thing has exactly one home. When you are unsure where something goes, the answer is the narrowest folder that every consumer can reach. Never make a second copy.

## Monorepo root

```text
<project>/
  package.json            npm workspaces: apps/*, packages/*
  CLAUDE.md               project rules (starts with the app-blueprint marker)
  AGENTS.md               same rules, for non-Claude agents
  apps/
    web/                  React + Vite front end
    api/                  NestJS back end
  packages/
    shared/               code both apps import
  docs/
    dependencies.md       why each library is here; reasons for exceptions
```

`apps/web` and `apps/api` never import from each other. Anything both need goes to `packages/shared`.

## packages/shared

```text
packages/shared/src/
  permissions/            permission keys (the only place they are defined)
  types/                  API contracts: request/response shapes, current-user shape
  schemas/                zod schemas used by both form validation and API validation
  constants/              enums and code lists both sides display or check
  index.ts                public surface
```

Rules:
- Pure TypeScript only: no React, no NestJS, no database client, no Node-only APIs.
- A value that both apps must agree on (a status code, a permission key, a page-size limit) is defined here once and imported, never retyped.

## apps/web/src

```text
apps/web/src/
  components/
    ui/                   shared UI primitives + README.md registry
    layout/               app shell: sidebar, topbar, mobile nav, page frame
  features/
    <feature>/
      components/         UI used only by this feature
      hooks/              TanStack Query hooks and feature state
      pages/              route components
      services/           API calls for this feature (through lib/http)
      utils/              pure helpers for this feature
      index.ts            the feature's public surface
  hooks/                  hooks used by two or more features
  lib/                    infrastructure: http client, query client, env, download, time helper
  i18n/                   i18next setup + th / en resources
  styles/                 global stylesheet: tokens, @font-face, base layer
  types/                  web-only types (shared contracts live in packages/shared)
  App.tsx, main.tsx       providers and router only
```

Layering, top to bottom; a layer only calls the one below it:
1. **Page** (`features/<f>/pages`) composes UI and calls feature hooks.
2. **Feature hook** (`features/<f>/hooks`) owns server state with TanStack Query.
3. **Feature service** (`features/<f>/services`) maps to API endpoints.
4. **`lib/http`** is the only HTTP client: base URL, auth header, 401 handling, error shape.

Other rules:
- Another feature's internals are off limits. Import through its `index.ts`; if you need something it does not export, either it belongs in a shared folder or the feature should export it on purpose.
- Pages and feature components import UI only from `components/ui` and `components/layout`, never a third-party UI library directly.
- `App.tsx` holds providers and routes only; no business logic.

## apps/api/src

```text
apps/api/src/
  common/
    guards/               authentication + permission guards (one of each)
    decorators/           public, authenticated and requires-key route markings; current-user
    filters/              one global exception filter
    interceptors/         serialization and similar cross-cutting concerns
    utils/                time helper and other pure helpers
  config/                 env schema (zod) + typed config access
  prisma/                 Prisma module and service (the only database client)
  modules/
    <module>/
      <module>.controller.ts
      <module>.service.ts
      dto/
      <module>.module.ts
  main.ts, app.module.ts
```

Layering:
1. **Controller** validates input (DTO), declares permission, calls the service. No business logic, no database access.
2. **Service** holds business rules and talks to the database through the Prisma service.
3. **Prisma service** is the only place a database client is created.

## The promotion rule

Code starts in the narrowest place that works. The moment a second consumer needs it, move it up:

| Used by | Lives in |
|---|---|
| one feature | `features/<feature>/…` |
| two or more web features | `components/ui`, `components/layout`, `hooks` or `lib` |
| web and api | `packages/shared` |

Moving it up is part of the task that creates the second use, not a later clean-up. A moved UI component gets a registry row in `components/ui/README.md` in the same change.

## Where new things go: quick answers

| You are adding | Put it in |
|---|---|
| A control, dialog, picker, menu, toast, skeleton | `components/ui` + registry row |
| A variant of an existing control | a prop on the existing component |
| A page | `features/<feature>/pages` + route + menu entry from permission keys |
| A data fetch | feature service + feature hook |
| A permission | key in `packages/shared/src/permissions` + guard on the endpoint + `useCan` in the UI |
| A status or code list | `packages/shared/src/constants` |
| A date/time conversion | the time helper (web `lib`, api `common/utils`) |
| A font | file in `apps/web/public/fonts`, `@font-face` + token in `styles` |
| A library | `docs/dependencies.md` first (see dependencies.md) |
