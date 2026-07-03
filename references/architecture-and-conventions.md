# Architecture & Conventions

## The dependency rule

```
domain  ←  application  ←  infrastructure  ←  apps/web
(pure)     (use cases)     (adapters/IO)       (delivery)
```

Each arrow means "depends on". Inner layers NEVER import outer layers. The domain knows nothing about Prisma, Next.js, Resend, or HTTP. This is enforced by package boundaries in the monorepo and by review in the single-app variant.

### Layer responsibilities

**`packages/domain`** — Pure business model. Zero runtime dependencies.
- Entities as classes with a private constructor + static `create()` (validates) + static `restore()` (rehydrates from persistence, no validation) + getters + intent-named mutators + `toJSON()`.
- Value objects (e.g. `Email`, `TaskStatus`, `Plan`) and typed enums/unions.
- A `DomainError` base class; specific errors carry a stable `code`.
- `shared/`: `guard.ts` (notEmpty, maxLength, etc.), `domain-error.ts`, `id.ts` (`EntityId` branded type + `asEntityId`).

**`packages/application`** — Use cases and the contracts to the outside world.
- Use cases as factories: `makeXxx(deps) => async (input) => output`. The returned function is verb-named (`createTask`, `registerNumber`).
- **Ports**: interfaces named by capability, not tech (`TaskRepository`, `EmailSender`, `Clock`, `IdGenerator`, `TokenVault`, `MetaCloudApiPort`). The implementation lives in infrastructure.
- **DTOs**: Zod schemas for input; `z.infer` for the types. Output "view" types are plain interfaces.
- **Mappers**: domain entity → DTO/view (`toTaskView`).
- **Errors**: use-case errors (`NotFoundError`, `ForbiddenError`, `QuotaExceededError`) with a `code`.
- **`testing/`**: in-memory fakes for every port (`InMemoryTaskRepository`, `FixedClock`, `SequentialIdGenerator`, `FakeUnitOfWork`). These let use-case tests run with zero IO.

**`packages/infrastructure`** — Concrete adapters implementing ports.
- Prisma repositories (`PrismaTaskRepository implements TaskRepository`), each scoped by tenant id.
- Record mappers (`toDomainTask` / `toTaskRecord`): never let a Prisma row leak past this layer.
- `PrismaUnitOfWork` for transactions (AsyncLocalStorage-based transparent transactions — see code-templates).
- `ResendEmailSender` (+ `ConsoleEmailSender` fallback), crypto (Argon2/bcrypt hasher, AES token vault), `UuidGenerator`, `SystemClock`, and chosen integrations (OAuth, billing, AI, storage, rate limiter).

**`apps/web`** — Delivery (Next.js App Router).
- `src/server/container.ts`: the composition root — the ONLY place that `new`s concrete adapters and wires use cases. Conditionally selects real vs fallback adapters based on env (e.g. Resend if `RESEND_KEY` set, else console).
- `src/server/api/`: `respond.ts` (ok/fail envelopes), `errors.ts` (domain/app error → HTTP), `authenticate.ts` (API key + session, scopes), `rate-limit.ts`.
- `src/app/api/v1/*`: thin route handlers. Pattern: authenticate/authorize → validate with Zod → call `getContainer().useCase(...)` → map result/errors to a response.
- `src/lib/api/`: React Query hooks (`use-tasks.ts`) + a `client.ts` fetch wrapper.
- `src/env.ts`: Zod-parsed env, fail-fast on startup, separate server/client schemas (secrets never reach the browser).

**`packages/ui`** — Design system (React + Tailwind 4). Peer-deps React. Exported as TS source.
**`packages/i18n`** — Typed message catalogs (`en`, `pt-BR`, ...) + Accept-Language detection + `getMessages(locale)`.
**`packages/config`** — Shared `tsconfig/*`, `eslint/*`, `vitest/*` presets.

## Monorepo import rules

**Path aliases everywhere. Never relative imports (`./`, `../`) for intra-package modules.** Shared packages ship TypeScript source (no build step for `domain`/`application`/`infrastructure`/`ui`/`i18n`); Next.js transpiles them via `transpilePackages`.

- Each **app** uses `@/*` → its own `./src/*`.
- Each **shared package** uses its OWN alias `@<pkg>/*` → its `./src/*`: `@domain/*`, `@application/*`, `@infra/*`, `@i18n/*`, `@ui/*`.
- **Why not a shared `@/` in packages:** packages ship raw source and are transpiled in the *consumer's* build, which has a single `@/` → its own `src`. A package's internal `@/` would resolve to the consumer's src and break the build. Distinct per-package aliases avoid the collision.
- **Raw-source caveat — every consumer declares every alias it transitively loads.** Because the consumer's resolver (tsc / Next webpack / vitest) follows into the raw source of dependencies, each `tsconfig.paths` must list the aliases of ALL packages it loads transitively:
  - `packages/application/tsconfig.json`: `@application/*` + `@domain/*`
  - `packages/infrastructure/tsconfig.json`: `@infra/*` + `@application/*` + `@domain/*`
  - `apps/web/tsconfig.json`: `@/*` + `@domain/*` + `@application/*` + `@infra/*` + `@i18n/*` (paths like `../../packages/domain/src/*`)
  - `apps/worker/tsconfig.json`: `@/*` + `@domain/*` + `@application/*` + `@infra/*`
- **Resolver wiring:** every package/app `vitest.config.ts` adds the `vite-tsconfig-paths` plugin (`plugins: [tsconfigPaths()]`) and lists `vite-tsconfig-paths` in devDeps. `tsx` (worker runtime) and Next resolve tsconfig paths automatically — no plugin needed there.
- Cross-package imports use the scope: `@<slug>/application`, `@<slug>/domain`. Workspace linking via `"@<slug>/x": "workspace:*"`.
- Import order: node builtins → external packages → `@<slug>/*` packages → `@/`, `@domain/`, ... aliases.
- `verbatimModuleSyntax` is on, so use `import type { ... }` for type-only imports.

(Life Deck builds shared packages with tsup to `dist` and imports built output — which lets a uniform `@/` work inside every package. WPP Wizard / this default ships raw source via `transpilePackages` with per-package aliases as above. Default to **shipping source via `transpilePackages`** — fewer moving parts, direct source maps, no cache invalidation. Use tsup only if a package must be published to npm, like an SDK, or if you want one uniform `@/` alias everywhere.)

## Naming conventions

| Context | Convention | Example |
|---|---|---|
| Files (code) | `kebab-case.ts` | `create-task.ts`, `prisma-task-repository.ts` |
| React component folders | `PascalCase/` (one folder per component) | `Button/`, `TaskCard/`, `DashboardScreen/` |
| React component files | `<Name>Component.tsx`, export PascalCase | `Button/ButtonComponent.tsx` → `Button` |
| Classes & types | PascalCase | `Task`, `Email`, `TaskRepository` |
| Functions & vars | camelCase | `createTask`, `handleError` |
| Use-case factories | `makeXxx` → verb fn | `makeCreateTask` → `createTask` |
| Booleans | predicates | `isRegistered`, `hasOpenWindow`, `canSendMarketing` |
| Constants | SCREAMING_SNAKE_CASE | `DEFAULT_TIME_ZONE`, `MAX_TITLE_LENGTH` |
| Prisma models | PascalCase singular | `Task`, `User` |
| Prisma tables | `snake_case` plural via `@@map` | `@@map("tasks")` |
| Prisma fields | `camelCase` → `@map("snake_case")` | `listId String @map("list_id")` |
| Test files | colocated `*.test.ts(x)` | `create-task.test.ts` |

Obra Nova (single-app) additionally uses interface prefix `I` (`IWork`) and type prefix `T` (`TWorkStatus`). In the **monorepo standard, prefer unprefixed names** (`Task`, `WorkStatus`) — match whichever variant the project uses, consistently.

## Component file structure

Every React component gets **its own PascalCase folder** named after the component. Never dump components flat in one folder, and never mix component + types + styles + logic in a single file. Inside the folder, split by concern (create a satellite file only when it has content):

```
Button/
  ButtonComponent.tsx          # the component (JSX + hooks) only
  ButtonComponent.types.ts     # named types/interfaces (props, variants)
  ButtonComponent.styles.ts    # external/inline style objects, color/tone maps, grid strings
  ButtonComponent.rules.ts     # pure logic helpers and non-visual data/config constants
  ButtonComponent.test.tsx     # colocated test
```

Rules:
- The component file is always `<Name>Component.tsx`; satellites share the `<Name>Component.` prefix. The exported symbol keeps its plain name (`Button`, not `ButtonComponent`).
- This applies to BOTH the `packages/ui` design system and `apps/web` feature components. App feature components live under their feature group: `apps/web/src/components/<feature>/<Name>/<Name>Component.tsx` (e.g. `dashboard/DashboardScreen/DashboardScreenComponent.tsx`).
- The component imports its own satellites and **re-exports any types** that are part of its public surface (`export type { ButtonProps } from '@/components/.../ButtonComponent.types'`) so consumers' imports do not change. Use the package/app alias even for same-folder satellites — no `./` (see "Monorepo import rules").
- A satellite file `export`s what it holds; the component imports it back. Only create `.types.ts` / `.styles.ts` / `.rules.ts` when there is something to put there — do not create empty files.
- **Private sub-components** (small functions returning JSX used only by the parent) stay inline in the `.tsx`. Only promote a sub-component to its own folder when it is shared or reused.
- A module shared across several components in a feature (sample data, an icon set, layout helpers) stays as a feature-level module at the feature root, not inside any single component folder.

## Exports

- Named exports only. No default exports for entities, use cases, utilities.
- Default export only where a framework requires it (Next.js `page.tsx`, `layout.tsx`, route handlers export named `GET`/`POST`).
- Barrel `index.ts` files only for a package's public surface (`packages/application/src/index.ts`). Barrels are excluded from coverage.

## No comments

Code is self-documenting through names, types, and tests. Do not write "what" comments. A comment is only acceptable for a genuinely non-obvious "why" (e.g. "We ack the webhook immediately and process async to avoid Meta's 20s timeout."). If a comment explains what the code does, rename the thing instead.

## Multi-tenancy

Every tenant-scoped model carries `organizationId` (or `companyId`). The repository layer ALWAYS filters by it — never a bare `findMany`. Use-case access checks (`list.isOwnedBy(owner)`) belong in the domain/application layers. Cascade delete on tenant removal.

## Error handling

1. `domain` defines `DomainError` (abstract, `code`) and subclasses like `ValidationError`.
2. `application` defines use-case errors (`NotFoundError`, `ForbiddenError`, `QuotaExceededError`) with stable `code`s.
3. `apps/web` maps them to HTTP in one place (`server/api/errors.ts`): `ZodError`→422, `ValidationError`→422, `NotFoundError`→404, `ForbiddenError`→403, `ConflictError`→409, `RateLimitedError`/`QuotaExceededError`→429, auth→401, unknown→500 (captured to Sentry/logger). Response shape: `{ error: { code, message, details? } }`; success: `{ data, meta? }`.

For the single-app variant with Prisma errors surfaced directly, also map `PrismaClientKnownRequestError` codes: `P2002`→409, `P2003`→400, `P2025`→404.

## API conventions

- Versioned: `app/api/v1/...`.
- Thin handlers: auth → Zod validate → use case → respond. No business logic in routes.
- Support `Idempotency-Key` for create/send endpoints that have side effects (replays return the first result).
- Cursor pagination: `{ data: items, meta: { pagination: { nextCursor } } }`.
- Cron endpoints guard on `Authorization: Bearer ${CRON_SECRET}` and set `export const maxDuration`.

## Single-app variant (Obra Nova style)

For clearly small / MVP scopes, skip the monorepo. One Next.js app:

```
src/
├── app/            # App Router: pages + api routes
├── domain/         # entities (interfaces/types or light classes)
├── application/    # usecases/ + dtos/
├── infra/          # database/ (prisma client), email/, providers (adapter + factory)
├── features/       # UI per domain: Screen.tsx + screen.rules.ts (hooks) + screen.types.ts
├── components/     # shared UI primitives
├── lib/            # cross-cutting: auth, permissions, validations, utils, api/ helpers
└── tests/          # vitest setup + mirrored test tree
prisma/schema.prisma
```

Differences from the monorepo: npm instead of pnpm/turbo; a single `tsconfig` with `@/* → ./src/*`; providers use a `factory.ts` that returns a real-or-mock implementation based on env; coverage thresholds set per-path in `vitest.config.ts` (90% general, 95% on critical infra). Everything else (no comments, `@/` imports, named exports, Zod/Yup validation, Prisma+Neon, Resend, thin handlers, multi-tenancy) is identical. The frontend "Screen split" (`*.tsx` view / `*.rules.ts` hooks / `*.types.ts` contracts) is the Obra Nova UI convention.

## Project documentation

Docs are a first-class deliverable, written so an AI agent (or a new engineer)
is productive without reading the whole codebase. Every project ships:

- **Root `CLAUDE.md`** — the agent-facing guide and the single entry point. It
  covers: what the product is and the end-to-end flow; the architecture (layers
  + the dependency rule); the non-negotiable conventions (path aliases, no
  comments, named exports, Zod boundaries, 95% coverage, English, multi-tenancy);
  the commit/PR rules; how to run (`pnpm install`, migrate, seed, `dev`, `check`);
  the env vars and the config files the human edits; and the non-obvious gotchas
  learned during setup. Keep it tight and link out to `docs/` for depth.
- **`docs/` folder** with at least:
  - `architecture.md` — each layer's responsibility, the ports/adapters, the DI
    container, and the key patterns (unit of work, job queue, guardrails, etc.).
  - `conventions.md` — code, testing, and git conventions in one place.
  - `deployment.md` — the ops runbook: hosting, env matrix, secrets, external
    integrations (webhooks), and how to enable gated features.
  - `docs/design/` when there is a design reference — extract the tokens
    (palette, type, spacing, signature element) into a `README.md`, and keep the
    prototype next to it (prettier-ignore tool exports; do not hand-edit them).
- **Link the docs from `README.md`** under a "Documentation" section.

Rules of thumb: document the *why* and the *gotchas*, not the obvious *what* the
code already shows. Convert relative dates to absolute. Update docs in the same
change that makes them stale — treat a docs drift like a failing test.
