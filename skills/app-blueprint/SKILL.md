---
name: app-blueprint
description: >-
  Use when starting a new internal or back-office web system (React front end +
  NestJS back end, staff/customer users, role-based screens), or when working in
  a project whose CLAUDE.md contains the marker <!-- app-blueprint --> and you
  are about to add a page, feature, form control, picker, modal, filter, export,
  permission check, library, font or database change. Thai triggers:
  ขึ้นโปรเจกต์ใหม่, ตั้งโครงโปรเจกต์, วางโครงสร้างไฟล์, components กลาง,
  ทำ Select/DatePicker กลาง, เพิ่มหน้าใหม่, เพิ่มสิทธิ์, เพิ่ม dependency.
---

# App blueprint

Discipline, not design. Projects differ in look and permission model; what never changes: **every reusable thing has one home and every page calls it from there**. This skill holds rules and structure only; write each project's code fresh.

## Core rules

1. **One home per reusable thing.** UI primitives in `apps/web/src/components/ui`; what both apps need in `packages/shared`. Full map: [architecture.md](references/architecture.md).
2. **Check before you create.** Read `components/ui/README.md` (the registry) and search the shared folders before writing any UI piece or hook.
3. **Extend, never fork.** If a shared component almost fits, add the prop or variant to it, even when the registry says "single only" or "no range". Update its registry row in the same change.
4. **Third-party UI libraries are wrapped once.** Pages never import `react-select`, `react-datepicker`, `sonner`, the editor or the chart library. Lint enforces it.
5. **Look changes in one place.** Tokens and one control-height scale: [styling-and-fonts.md](references/styling-and-fonts.md).
6. **Promote on second use.** When a second feature needs something, move it to the shared layer in that same task.
7. **One permission mechanism, enforced on both sides.** Keys once in `packages/shared`; one API guard + decorator, denying any route without a key unless marked public; one web route guard + `useCan`-style hook; menu derived from the keys. The API check ships in the same change as the UI check. [permission.md](references/permission.md).
8. **Layering.** Page → feature hook → feature service → `lib/http`. Controller → service → Prisma service.
9. **One library per job.** Never add a second library beside the job owner in [dependencies.md](references/dependencies.md).
10. **One time helper, one current-user mapper.**
11. **Fonts are self-hosted** from `apps/web/public/fonts`; web and PDF export use the same files; no font CDN.

## Mode detection

- **Extend mode:** the project's `CLAUDE.md` contains `<!-- app-blueprint -->` and `apps/web/src/components/ui/README.md` exists. Follow [Extend](#extend).
- **No marker:** do the task the way that project already works. Do not restructure or impose these rules. You may offer a retrofit in one line; do it only if the user asks.
- **Empty directory or "start a new system":** follow [Setup](#setup).

## Setup

1. **Ask before building**: project name, brand colours, fonts, database (default MySQL), time convention, and the **permission design questionnaire** in [permission.md](references/permission.md). Do not assume roles or a matrix; ask.
2. Create the npm-workspaces monorepo `apps/web`, `apps/api`, `packages/shared`; strict TypeScript; both lint guards; env validation. [tooling.md](references/tooling.md).
3. Put font files in `apps/web/public/fonts`; declare `@font-face` and font tokens once.
4. Web `lib`: http client, query client, env, time helper.
5. Build the core shared UI for this project's look, meeting the contracts in [shared-ui.md](references/shared-ui.md); fill the registry from [templates/ui-registry.README.md](templates/ui-registry.README.md).
6. Auth on both sides: [auth.md](references/auth.md). Back-end conventions: [backend.md](references/backend.md).
7. The permission mechanism, shaped to the design agreed in step 1.
8. Layout shell: sidebar, topbar, mobile nav, dark mode, i18n th/en, menu derived from permission keys.
9. Write `CLAUDE.md` and `AGENTS.md` from [templates/CLAUDE.rules.md](templates/CLAUDE.rules.md); `.env.example`; pm2 config.
10. **Verify**: type-check and lint pass; a deliberate `react-select` import in a page and a database-client import in a controller each fail lint; no external font URL in the build; a forbidden route is blocked in the web and gets 403 from the API.

## Extend

1. Read the registry and search `components/ui`, `hooks`, `lib`, `packages/shared`.
2. Reuse it, or extend the shared one, or create the new piece in the shared folder and add a registry row.
3. Wire the page through the layers in rule 8; permissions through rule 7 on both sides.
4. Run lint and the type-check before saying done.

When the user asks for a shortcut that breaks a rule, offer the compliant way first. If they still insist after hearing the cost, make the change **inside** the shared wrapper so pages stay untouched, and record the reason in `docs/dependencies.md` or `CLAUDE.md`. Never leave two libraries doing one job or a check that exists only in the UI.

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
