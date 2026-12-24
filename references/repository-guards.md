# Repository Guards

Four files that protect the repository from the first commit. Copy them as they are and
replace `<slug>`. Each one was run against a scaffolded monorepo with a planted violation.

| Guard | Stops | Runs |
|---|---|---|
| dependency-cruiser | an inner layer importing an outer one, import cycles | `pnpm check` |
| gitleaks | a key or password in the pushed commits | CI, `secrets` job |
| Dependabot | versions that age unnoticed | monthly, grouped |
| task-funnel config | a task delivered without the project's own gates | `/task` |

## Layer boundaries

Dev dependency at the root: `dependency-cruiser@^18`. Root scripts:
`"boundaries": "depcruise packages apps --config .dependency-cruiser.cjs"`, called by `check`.

A new integration is one more package allowed in `infrastructure`, never in `application`.

`.dependency-cruiser.cjs`

```js
const TESTS = '\\.(test|spec)\\.tsx?$'

/** @type {import('dependency-cruiser').IConfiguration} */
module.exports = {
  forbidden: [
    {
      name: 'domain-is-pure',
      severity: 'error',
      from: { path: '^packages/domain/src', pathNot: TESTS },
      to: { pathNot: '^packages/domain/src' },
    },
    {
      name: 'application-knows-only-domain-and-zod',
      severity: 'error',
      from: { path: '^packages/application/src', pathNot: TESTS },
      to: { pathNot: '^packages/(application|domain)/src|node_modules/zod/' },
    },
    {
      name: 'infrastructure-not-into-apps',
      severity: 'error',
      from: { path: '^packages/infrastructure/src' },
      to: { path: '^apps/' },
    },
    {
      name: 'only-the-container-builds-adapters',
      severity: 'error',
      from: { path: '^apps/web/src', pathNot: [TESTS, '^apps/web/src/server/container\\.ts$'] },
      to: { path: '^packages/infrastructure/' },
    },
    {
      name: 'no-circular',
      severity: 'error',
      from: {},
      to: { circular: true },
    },
    {
      name: 'every-import-resolves',
      comment: 'An alias missing from tsconfig.depcruise.json would hide the rules above.',
      severity: 'error',
      from: {},
      to: { couldNotResolve: true },
    },
  ],
  options: {
    doNotFollow: { path: 'node_modules' },
    exclude: { path: '(^|/)(dist|coverage|\\.next|generated)/' },
    tsPreCompilationDeps: true,
    tsConfig: { fileName: 'tsconfig.depcruise.json' },
    enhancedResolveOptions: {
      exportsFields: ['exports'],
      conditionNames: ['import', 'types', 'default'],
    },
  },
}
```

`tsconfig.depcruise.json`

```json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "paths": {
      "@<slug>/domain": ["./packages/domain/src/index.ts"],
      "@<slug>/application": ["./packages/application/src/index.ts"],
      "@<slug>/infrastructure": ["./packages/infrastructure/src/index.ts"],
      "@<slug>/i18n": ["./packages/i18n/src/index.ts"],
      "@domain/*": ["./packages/domain/src/*"],
      "@application/*": ["./packages/application/src/*"],
      "@infra/*": ["./packages/infrastructure/src/*"],
      "@i18n/*": ["./packages/i18n/src/*"],
      "@/*": ["./apps/web/src/*"]
    }
  }
}
```

## Secrets scan

The binary, not `gitleaks-action`: the action asks for a paid license when the repository
belongs to an organization. Add the job to `.github/workflows/ci.yml`:

```yaml
  secrets:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      GITLEAKS_VERSION: 8.30.1
      GITLEAKS_SHA256: 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false
      - name: Install gitleaks
        run: |
          curl -sSfLo /tmp/gitleaks.tgz "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz"
          echo "${GITLEAKS_SHA256}  /tmp/gitleaks.tgz" | sha256sum -c
          tar -xzf /tmp/gitleaks.tgz -C /tmp gitleaks
      - name: Scan the history
        run: /tmp/gitleaks git --redact --no-banner
```

`.gitleaks.toml`

```toml
[extend]
useDefault = true

# Tests are full of made-up tokens. Only the generic rule skips them: a key with a known
# format (AWS, GitHub, Stripe) still fails there.
[[rules]]
id = "generic-api-key"

[[rules.allowlists]]
description = "made-up tokens in tests"
paths = ['''\.(test|spec)\.tsx?$''', '''(^|/)testing/''']
```

In a repository that already has history, save what is known to be harmless with
`gitleaks git --redact --report-path .gitleaks-baseline.json` and add
`--baseline-path .gitleaks-baseline.json` to the job. Read every line of that report first:
a real key goes to rotation, not to the baseline.

## Dependency updates

`.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: monthly
    commit-message:
      prefix: ci
    groups:
      actions:
        patterns: ['*']

  - package-ecosystem: npm
    directory: /
    schedule:
      interval: monthly
    commit-message:
      prefix: chore
    groups:
      minor-and-patch:
        update-types: [minor, patch]
    ignore:
      - dependency-name: '*'
        update-types: ['version-update:semver-major']
```

Majors are ignored on purpose: each one is a task of its own. Life Deck ran without this and got
14 pull requests in 20 days, of which 1 was merged.

Also turn on, once, in the repository settings: Dependabot alerts and security updates. Those
open a pull request as soon as a flaw is published, outside the monthly schedule.

## task-funnel

`.claude/funnel.config.json`. Run `kit config check` after filling it in, and
`kit screens --probe --route /` once the app starts.

```json
{
  "$schema": "https://raw.githubusercontent.com/gabrielbsandim/task-funnel/main/templates/funnel.schema.json",
  "base": "main",
  "docs": { "entry": "CLAUDE.md" },
  "branch": {
    "pattern": "{prefix}/{issue}-{slug}",
    "prefix": { "feature": "feat", "bug": "fix", "refactor": "refactor", "chore": "chore" }
  },
  "worktree": {
    "path": "../{repo}-{issue}",
    "setup": [
      "pnpm install --frozen-lockfile",
      "pnpm --filter @<slug>/infrastructure exec prisma generate"
    ],
    "skipSetupWhenDocOnly": true
  },
  "gates": {
    "types": { "cmd": "pnpm typecheck" },
    "test": { "cmd": "pnpm test" },
    "check": { "cmd": "pnpm check", "covers": ["types", "test"] }
  },
  "stages": {
    "implement_first_pass": ["types", "test"],
    "implement_fix_round": ["types", "test"],
    "tests": ["check"],
    "ship": ["check"]
  },
  "lanes": { "direct": { "maxRounds": 1 }, "risk": { "maxRounds": 2 } },
  "risk": {
    "paths": [
      "packages/infrastructure/prisma/*",
      "apps/web/src/server/*",
      "apps/web/src/app/api/*",
      "*/auth/*",
      "*/billing/*"
    ]
  },
  "ledger": false,
  "browser": {
    "enabled": true,
    "baseUrl": "http://localhost:3000",
    "start": "pnpm --filter @<slug>/web dev",
    "readyPath": "/",
    "readyTimeout": 180,
    "artifactsDir": ".playwright-mcp",
    "appDir": "apps/web/src/app",
    "entryFiles": ["page.tsx"],
    "screenGlobs": ["apps/web/src/**", "packages/ui/src/**"],
    "excludeGlobs": ["apps/web/src/app/api/**", "apps/web/src/server/**", "*.test.*", "*.spec.*"],
    "routeParams": {},
    "routes": {},
    "maxRoutes": 6,
    "viewports": [
      { "name": "mobile", "width": 390, "height": 844 },
      { "name": "desktop", "width": 1440, "height": 900 }
    ],
    "uxDocs": []
  }
}
```

Add `.playwright-mcp/` to `.gitignore`.
