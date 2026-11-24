# Dependencies

Install the **latest major** of each at setup and check they work together. Versions are never fixed in this skill. A project may swap a baseline library at setup for a stated reason, recorded in its `docs/dependencies.md`; after that, the swap is the job owner.

## One library per job

| Job | Owner | Wrapped / accessed through |
|---|---|---|
| Server state, caching, refetch | TanStack Query | feature hooks |
| HTTP | axios | `lib/http` |
| Forms | react-hook-form | `components/ui` Field + controls |
| Validation (forms and API) | zod | schemas in `packages/shared` |
| Dates and times | dayjs | time helper in `lib` / `common/utils` |
| Select / multi-select / async select | react-select | `components/ui` Select |
| Date and time pickers | react-datepicker | `components/ui` DatePicker, DateRange, TimePicker |
| Toasts | sonner | `components/ui` Toast |
| Confirm dialogs | own promise store + one host | `components/ui` ConfirmDialog |
| Routing | react-router | route table + route guards |
| i18n | i18next + react-i18next | `i18n` |
| Styling | Tailwind + CSS variables | tokens in `styles` |
| HTML sanitizing | DOMPurify | the rich-text view |
| Excel export (when needed) | exceljs | `lib` export helper + ExportButton |
| PDF export (when needed) | jsPDF + autotable | `lib` export helper + ExportButton |
| Rich text (when needed) | one editor library | `components/ui` RichText |
| Charts (when needed) | one chart library | `components/ui` chart wrappers |
| Animation (optional) | framer-motion | layout / ui only |
| API framework | NestJS | — |
| Database access | Prisma (MySQL by default) | `src/prisma` service |
| Env config | @nestjs/config + zod | `src/config` |
| Auth tokens | @nestjs/jwt + passport-jwt | auth module + guard |
| Password hashing | bcrypt | auth module |
| Rate limiting | @nestjs/throttler | global, stricter on auth routes |
| API docs | @nestjs/swagger | `main.ts` |
| Scheduled jobs | @nestjs/schedule | the owning module |
| E-mail | nodemailer | mail module with templates |
| Image processing (when needed) | sharp | the upload service |

## Adding a library

1. Look up the job in the table above. If the job has an owner, use it. Wanting a different one is a **swap**, not an addition.
2. A swap replaces the owner **inside its wrapper**: pages and features do not change, the old library is removed in the same change, and the reason goes in `docs/dependencies.md`.
3. A new job (nothing in the table covers it): add the library, decide where it is wrapped, add a row to the project's `docs/dependencies.md`, and add it to the web lint restriction if pages must not import it directly.
4. Never leave two libraries doing one job, even "just for this page".

## The project's docs/dependencies.md

One table: library, job, where it is wrapped, why it was chosen, date. The setup writes the first version from the table above with any swaps decided at setup.
