# Back-end conventions (NestJS + Prisma)

## Modules

- One Nest module per feature under `src/modules/<module>`: controller, service, `dto/`, module file.
- Cross-cutting pieces live in `src/common` (guards, decorators, filters, interceptors, utils) and are registered globally in one place.
- A module uses another module's **service** through Nest dependency injection, never its database tables directly from a different service.

## Requests and responses

- **Validate at the edge:** every body and query has a DTO or zod schema; unknown fields are stripped or rejected. Shared shapes come from `packages/shared`.
- **One error shape:** a global exception filter returns the same JSON shape for every error. Business errors use proper status codes (400 bad input, 403 no permission, 404 not found, 409 conflict such as "still in use").
- **Pagination contract:** list endpoints take `page`, `pageSize`, `sort` and filter parameters, and return `{ items, total, page, pageSize }`. The type is in `packages/shared`. The page-size maximum is enforced on the server.
- **Serialization:** decimals, big integers and dates are converted in one interceptor, not per endpoint.
- **Swagger** is on in non-production environments.

## Database

- **Prisma service is the only client.** Controllers never touch it.
- **One migration per schema change**, committed with the code that needs it. Never edit an applied migration.
- **Apply migrations before the app starts** in every environment (see tooling.md). A deploy that ships code without applying its migration is a broken deploy.
- **Seeds are idempotent** (upsert) and safe to run on every deploy. Reference data a feature depends on (code lists, default settings, permission keys if stored) is seeded, not hand-inserted.
- **Indexes** for every column used in a list filter or sort on large tables, added in the same migration as the feature.
- **Soft delete** when records are referenced elsewhere; deleting something still in use returns 409 with a clear message.
- **Audit fields** (created/updated by and at) on business tables.

## Time

- Decide at setup how timestamps are stored (UTC, or local time without zone) and write it in the project's `CLAUDE.md`.
- One time helper (`src/common/utils`) is the only code that converts between stored time, "now", and user-facing time zones. Date-only values (birthdays, due dates) are kept as dates, not midnight timestamps.
- The web has its own time helper with the same convention.

## Mail

- One mail module; templates are files with a shared layout (logo, colours, footer).
- Links in e-mails use the public front-end URL from env, never a hard-coded host.
- Sending failures are logged and do not break the request that triggered them unless the e-mail is the point of the request (for example password reset).

## Jobs

- Scheduled jobs live in the module that owns the data, are idempotent, and log a start/finish line with counts.
- A job can be switched off by an env flag per environment.

## Files

- Uploads go to one storage path from env, with type and size limits from config.
- Keep the original file name for display; store under a generated name; never build paths from user input.
