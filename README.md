# Composable Vue 3 Frontend Architecture, Vite/Webpack & Playwright Tests

Composable Vue 3 Frontend Architecture, Vite/Webpack & Playwright Tests — production Agent Skills (vue, javascript, typescript, css, playwright) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `GraniteLance/vue-nuxt-pinia-patterns`
- **Skills**: 6 domain-native Agent Skills
- **Stacks**: ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning (1), Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties (1), Netlify / `netlify.toml`, Context-Scoped Builds, Edge Functions, Rewrites & Security Headers (1), Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics (1), TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions (1), Vue 3.5 SFC / `<script setup lang="ts">`, Reactive Props Destructure & `onWatcherCleanup` (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add GraniteLance/vue-nuxt-pinia-patterns
```

List available skills or install specific skills selectively:

```bash
npx skills add GraniteLance/vue-nuxt-pinia-patterns --list
npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill vue
npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill vue --skill javascript
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`vue`](./skills/vue/SKILL.md) | Vue | Frontend Frameworks | Vue 3.5 SFC / `<script setup lang="ts">`, Reactive Props Destructure & `onWatcherCleanup` | [`check-vue.mjs`](./skills/vue/scripts/check-vue.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill vue` |
| 2 | [`javascript`](./skills/javascript/SKILL.md) | JavaScript | Core Web Languages | ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill javascript` |
| 3 | [`typescript`](./skills/typescript/SKILL.md) | TypeScript | Core Web Languages | TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill typescript` |
| 4 | [`css`](./skills/css/SKILL.md) | CSS | Core Web Languages | Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill css` |
| 5 | [`playwright`](./skills/playwright/SKILL.md) | Playwright | Browser E2E & Automation | Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill playwright` |
| 6 | [`netlify`](./skills/netlify/SKILL.md) | Netlify | Frontend Hosting & Platforms | Netlify / `netlify.toml`, Context-Scoped Builds, Edge Functions, Rewrites & Security Headers | [`check-netlify.mjs`](./skills/netlify/scripts/check-netlify.mjs) | `npx skills add GraniteLance/vue-nuxt-pinia-patterns --skill netlify` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`vue`](./skills/vue/SKILL.md) | Production Vue 3.5 Single File Component engineering with typed `<script setup lang="ts">`, `defineModel`, `shallowRef` performance discipline, `onWatcherCleanup` cancellation, and scoped styles. | [Architecture](./skills/vue/references/architecture-rules.md) · [Checklist](./skills/vue/references/verification-checklist.md) |
| [`javascript`](./skills/javascript/SKILL.md) | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeouts, immutable `structuredClone` boundaries, and causal error chaining. | [Architecture](./skills/javascript/references/architecture-rules.md) · [Checklist](./skills/javascript/references/verification-checklist.md) |
| [`typescript`](./skills/typescript/SKILL.md) | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), branded domain IDs, discriminated `Result` types, and exhaustive switches. | [Architecture](./skills/typescript/references/architecture-rules.md) · [Checklist](./skills/typescript/references/verification-checklist.md) |
| [`css`](./skills/css/SKILL.md) | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@container` responsive components, logical spacing properties, and reduced-motion accessibility guards. | [Architecture](./skills/css/references/architecture-rules.md) · [Checklist](./skills/css/references/verification-checklist.md) |
| [`playwright`](./skills/playwright/SKILL.md) | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, deterministic `page.route` network mocking, web-first assertions, and zero-flake CI traces. | [Architecture](./skills/playwright/references/architecture-rules.md) · [Checklist](./skills/playwright/references/verification-checklist.md) |
| [`netlify`](./skills/netlify/SKILL.md) | Production Netlify deployment configuration via version-controlled `netlify.toml`, context-specific build settings, Edge Function routing, immutable asset headers, and explicit SPA/API redirect precedence. | [Architecture](./skills/netlify/references/architecture-rules.md) · [Checklist](./skills/netlify/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
vue-nuxt-pinia-patterns/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── vue/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-vue.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/vue/scripts/check-vue.mjs
node skills/vue/scripts/check-vue.mjs --json --cwd .
node skills/vue/scripts/check-vue.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Granite Lance. See [LICENSE](./LICENSE).
