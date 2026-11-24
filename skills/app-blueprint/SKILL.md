---
name: app-blueprint
description: >-
  Use when starting a new internal or back-office web system (React front end +
  NestJS back end, staff/customer users, role-based screens), or when working in
  a project whose CLAUDE.md contains the marker <!-- app-blueprint --> and you
  are about to add a page, feature, form control, picker, modal, filter, export,
  permission check, library, font or database change. Thai triggers (new system, or a project with the marker):
  ขึ้นโปรเจกต์ใหม่, ตั้งโครงโปรเจกต์, วางโครงสร้างไฟล์, components กลาง,
  ทำ Select/DatePicker กลาง, เพิ่มหน้าใหม่, เพิ่มสิทธิ์, เพิ่ม dependency.
---

# App blueprint

Discipline, not design: **every reusable thing has one home and every page calls it from there**. Rules and structure only; write each project's code fresh.

## Mode detection

Decide the mode first. The rules below apply only in Setup and Extend mode.

- **Empty directory, or the user asks to start a new system:** [Setup](#setup).
- **`CLAUDE.md` contains `<!-- app-blueprint -->`:** [Extend](#extend). If the marker is there but the registry `apps/web/src/components/ui/README.md` is missing (marker but no registry), recreate the registry from the existing `components/ui` first.
- **Existing project without the marker:** do the task the way that project already works. Do not restructure or impose these rules. You may offer a retrofit in one line; do it only if the user asks.

## Core rules

Apply only in Setup and Extend mode.

1. **One home per reusable thing.** UI primitives in `apps/web/src/components/ui`; what both apps need in `packages/shared`. Full map: [architecture.md](references/architecture.md).
2. **Check before you create.** Read `components/ui/README.md` (the registry) and search the shared folders before writing any UI piece or hook.
3. **Extend, never fork.** If a shared component almost fits, add the prop or variant to it, even when the registry says "single only" or "no range". Update its registry row in the same change.
4. **Third-party UI libraries are wrapped once.** Pages never import the select, date-picker, toast, editor or chart library directly. Lint enforces it.
5. **Look changes in one place.** Tokens and one control-height scale: [styling-and-fonts.md](references/styling-and-fonts.md).
6. **Promote on second use.** A second use moves it to the shared layer in that task.
7. **One permission mechanism, enforced on both sides.** Keys once in `packages/shared`; one API guard; every route is marked public, authenticated (login only) or requires key K, and an unmarked route is denied; one web route guard + `useCan`-style hook; menu derived from the keys. The API check ships in the same change as the UI check. [permission.md](references/permission.md).
8. **Layering.** Page → feature hook → feature service → `lib/http`. Controller → service → Prisma service.
9. **One library per job.** Never add a second library beside the job owner in [dependencies.md](references/dependencies.md).
10. **One time helper, one current-user mapper.** [backend.md](references/backend.md), [auth.md](references/auth.md).
11. **Fonts are self-hosted** from `apps/web/public/fonts`; web and PDF export use the same files; no font CDN.

## Setup

1. **Ask before building**: project name, brand colours, fonts, database (default MySQL), time convention, and the **permission design questionnaire** in [permission.md](references/permission.md).
2. npm-workspaces monorepo `apps/web`, `apps/api`, `packages/shared`; strict TypeScript; lint guards; env validation. [tooling.md](references/tooling.md).
3. Fonts in `apps/web/public/fonts`, declared once with tokens. Web `lib`: http, query client, env, time helper.
4. Core shared UI in this project's look, meeting [shared-ui.md](references/shared-ui.md); fill the registry from [templates/ui-registry.README.md](templates/ui-registry.README.md).
5. Auth on both sides: [auth.md](references/auth.md).
6. The permission mechanism, shaped to the design agreed in step 1.
7. Layout shell: sidebar, topbar, mobile nav, dark mode, i18n th/en, menu derived from permission keys.
8. Write `CLAUDE.md` and `AGENTS.md` from [templates/CLAUDE.rules.md](templates/CLAUDE.rules.md); `.env.example`; pm2 config.
9. **Verify**: type-check and lint pass; deliberate guard violations fail lint in web and API; no external font URL in the build; a forbidden route is blocked in the web and gets 403 from the API.

## Extend

1. Read the registry; search `components/ui`, `hooks`, `lib`, `packages/shared`.
2. Reuse, extend the shared one, or create it in the shared folder with a registry row. Schema changes follow [backend.md](references/backend.md).
3. Wire the page through the layers in rule 8; permissions through rule 7 on both sides.
4. Run lint and the type-check before saying done.

When the user asks for a shortcut that breaks a rule, offer the compliant way first. If they still insist after hearing the cost, make the change **inside** the shared wrapper or the permission resolver, and record the reason in `docs/dependencies.md` or `CLAUDE.md`. Never leave two libraries doing one job or a check that exists only in the UI.

## Red flags: stop and re-read the rules

| Thought | Reality |
|---|---|
| "The registry says single-only, so I'll make a new MultiSelect" | The registry describes, it does not forbid. Add `multiple` to the existing Select. |
| "The user explicitly asked for library X, so I'll install it beside the current one" | Offer to swap it inside the wrapper; two toast/date/form libraries is the failure this skill prevents. |
| "`useCan` is a stub, so the literal role check is the demo-safe fallback" | Finish `useCan` and the guard; they are the same size as the hack and survive the demo. |
| "The API check can be a follow-up" | A UI-only check is no check. API guard ships in the same change. |
| "I'll default to EMPLOYEE/MANAGER/ADMIN roles" | Permission design is the user's. Run the questionnaire. |
| "The rules file forbids it, that's enough" | Rules drift. Set up the lint guard so it fails loudly. |

Other references: [lessons.md](references/lessons.md) (pitfalls seen in real projects).
