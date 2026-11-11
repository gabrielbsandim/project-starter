# project-starter

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill%20%2Fnew--project-6B46C1.svg)](SKILL.md)
[![Next.js](https://img.shields.io/badge/Next.js-16%20App%20Router-black.svg?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Coverage](https://img.shields.io/badge/Coverage%20Gate-95%25-brightgreen.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An opinionated **Claude Code skill** (`/new-project`) that bootstraps production-grade, full-stack applications. Distilled from three production systems (**Obra Nova**, **Life Deck**, and **WPP Wizard**), it enforces battle-tested architectural boundaries, 95% test coverage, strict TypeScript, i18n, and PWA capabilities from commit zero.

---

## Why project-starter?

Most scaffolds give you an empty starter with no architecture, leaving you to reinvent dependency boundaries, test harnesses, and i18n late in the game. `project-starter` embeds strict, non-negotiable standards into Claude Code:

1. **Clean Architecture with Inward Dependency Flow:** `domain ← application ← infrastructure ← apps/web`. The domain has zero third-party dependencies.
2. **In-Memory Fakes over Fragile DB Mocks:** Use cases are tested against lightning-fast in-memory fakes implementing pure interfaces, enforced by a **95% coverage gate**.
3. **Always Production-Ready:** Multi-locale message catalogs (default: `en` + `pt-BR`) and PWA offline shells (`@serwist/next`) are built-in from the start. No hardcoded user-facing strings.
4. **Boundary Validation:** Every boundary is validated with **Zod**; static TypeScript types are inferred directly from runtime schemas.

---

## Generated Architecture

By default, the skill provisions a high-performance **pnpm + Turborepo monorepo**:

```
<project>/
├── apps/
│   └── web/                   # Next.js 16 (App Router): routes, UI composition, DI container, PWA
└── packages/
    ├── domain/                # Pure business entities, value objects, domain errors (0 dependencies)
    ├── application/           # Use cases (makeXxx), ports (interfaces), Zod DTOs, in-memory fakes
    ├── infrastructure/        # Prisma 7 repositories, Neon Postgres, Resend email adapters
    ├── i18n/                  # Typed message catalogs (≥2 locales) + request locale detection
    ├── ui/                    # Design system & shared components (React 19 + Tailwind CSS 4)
    └── config/                # Shared tsconfig, ESLint 9 (flat config), and Vitest presets
```

> **Prefer a lighter footprint?** A documented single Next.js app variant (Obra Nova style) is available for small MVPs while keeping clean internal layering.

---

## The Tech Stack

| Area | Technology |
| :--- | :--- |
| **Framework** | Next.js 16 + React 19 (Server Components & Route Handlers) |
| **Language** | Strict TypeScript (no `any`, path aliases everywhere) |
| **Database & ORM** | Prisma 7 + Neon Serverless Postgres (`@prisma/adapter-neon`) |
| **Validation** | Zod schemas at all API and application boundaries |
| **Styling** | Tailwind CSS 4 + custom design tokens |
| **Testing** | Vitest, `@vitest/coverage-v8` (95% CI gate), Testing Library, Playwright |
| **Email** | Resend with typed templates (plus dev console fallback) |
| **i18n & PWA** | Typed catalogs (`en`, `pt-BR`), `@serwist/next` service worker & web manifest |

---

## Installation & Usage

### 1. Install the Skill

Clone or symlink this repository into your Claude Code skills directory:

```bash
git clone git@github.com:gabrielbsandim/project-starter.git ~/.claude/skills/new-project
```

### 2. Scaffold a New Project

Inside Claude Code, run:

```
/new-project
```

Describe your product idea (e.g., *"A B2B SaaS for fleet maintenance scheduling with WhatsApp alerts"*). 

The skill will:
1. Ask 3–5 targeted questions to clarify domain boundaries and external integrations.
2. Present a concise architectural blueprint and vertical-slice plan.
3. Scaffold packages, configuration files, domain models, ports, and tests.
4. Verify tests pass against the 95% coverage threshold before handing the project over.

---

## Skill Documentation & Reference Guide

- [`SKILL.md`](SKILL.md) — Main skill definition, non-negotiable rules, and interactive workflow.
- [`references/architecture-and-conventions.md`](references/architecture-and-conventions.md) — Layer boundaries, dependency rules, component layout, and the single-app variant.
- [`references/stack-and-configs.md`](references/stack-and-configs.md) — Tooling, dependencies, and configuration templates (ESLint 9, Vitest, TypeScript).
- [`references/code-templates.md`](references/code-templates.md) — Copy-paste patterns for entities, use cases, ports, in-memory fakes, and UI components.
- [`references/testing.md`](references/testing.md) — Testing philosophy, fake implementations, and the 95% coverage gate.

---

## License

[MIT](LICENSE) © Gabriel Sandim
