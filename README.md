# Vue Nuxt Pinia Patterns

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-GraniteLance%2Fvue-nuxt-pinia-patterns-0A66C2?logo=github)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)

Production-ready AI coding agent skills for **Vue Nuxt Pinia Patterns** (`css`, `javascript`, `netlify`, `playwright`, `typescript`, `vue`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@css -y
node .agents/skills/css/scripts/check-css.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add GraniteLance/vue-nuxt-pinia-patterns -y
node .agents/skills/css/scripts/check-css.mjs --json
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`css`](./skills/css/SKILL.md)** | Core Web Languages | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@css -y` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |
| 2 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@javascript -y` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 3 | **[`netlify`](./skills/netlify/SKILL.md)** | Frontend Hosting & Platforms | [`check-netlify.mjs`](./skills/netlify/scripts/check-netlify.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@netlify -y` | Production Netlify deployment configuration via version-controlled `netlify.toml`, context-specific build settings,... |
| 4 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@playwright -y` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 5 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@typescript -y` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 6 | **[`vue`](./skills/vue/SKILL.md)** | Frontend Frameworks | [`check-vue.mjs`](./skills/vue/scripts/check-vue.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@vue -y` | Production Vue 3.5 Single File Component engineering with typed `<script setup lang="ts">`, `defineModel`, `shallow... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/css/scripts/check-css.mjs --json
node skills/css/scripts/check-css.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
