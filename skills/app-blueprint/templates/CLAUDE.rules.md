<!-- app-blueprint -->
# {{PROJECT_NAME}}: rules for AI agents

This project follows the app-blueprint rules. They apply to every change, even when no skill is loaded.

## Structure: one home per reusable thing

- Shared UI: `apps/web/src/components/ui`. **Read `apps/web/src/components/ui/README.md` before creating any UI piece.**
- App shell: `apps/web/src/components/layout`. Cross-feature hooks: `apps/web/src/hooks`. Infrastructure: `apps/web/src/lib`.
- Feature code: `apps/web/src/features/<feature>/{components,hooks,pages,services,utils}`, public surface in `index.ts`.
- Shared by web and API (permission keys, types, zod schemas, constants): `packages/shared`.
- API: `apps/api/src/modules/<module>` (controller → service → Prisma service); cross-cutting in `apps/api/src/common`.

## Rules

1. Check the registry and shared folders before creating anything reusable.
2. Extend, never fork: if a shared component almost fits, add a prop or variant to it and update its registry row.
3. Pages never import the select, date-picker, toast, editor, chart or HTTP libraries directly; lint enforces it.
4. Look changes in one place: tokens and the control-height scale. No hard-coded colours or font names.
5. Promote on second use: move it to the shared layer in the same task.
6. Permission: keys in `packages/shared`, one API guard + decorator, one web route guard + `useCan`, menu from keys. API and UI checks ship together. No ad hoc role checks.
7. Layering: page → feature hook → feature service → `lib/http`; controller → service → Prisma service.
8. One library per job (`docs/dependencies.md`). A different library is a swap inside the wrapper, with a recorded reason.
9. Time is converted only in the time helper. The current user is built only by the current-user mapper.
10. Fonts are self-hosted from `apps/web/public/fonts`; no font CDN.
11. Every schema change has a migration; migrations run before the API starts.

## Decisions for this project

- **Permission design:** {{PERMISSION_DESIGN}}
- **Time convention:** {{TIME_CONVENTION}}
- **Fonts:** {{FONTS}}
- **Database:** {{DATABASE}}

## Code style

- TypeScript strict; prefer `unknown` over `any`, and any `any` needs a justification comment.
- Named exports; async/await; early returns; functions do one thing.
- Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`), imperative subject ≤ 72 characters.

## Done means

Lint and type-check pass across all workspaces, the registry is updated for any UI change, and `docs/dependencies.md` is updated for any library change.
