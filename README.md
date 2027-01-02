# Vue Nuxt Pinia Patterns

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-GraniteLance%2Fvue-nuxt-pinia-patterns-0A66C2?logo=github)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/GraniteLance/vue-nuxt-pinia-patterns)

Production-ready AI coding agent skills for **Vue Nuxt Pinia Patterns** (`vue`, `javascript`, `typescript`, `css`, `playwright`, `netlify`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@vue -y && node .agents/skills/vue/scripts/check-vue.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add GraniteLance/vue-nuxt-pinia-patterns -y && node .agents/skills/vue/scripts/check-vue.mjs --json
npx -y skills add GraniteLance/vue-nuxt-pinia-patterns --skill vue --skill javascript -y && node .agents/skills/vue/scripts/check-vue.mjs --json
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`vue`](./skills/vue/SKILL.md)** | Frontend Frameworks | [`check-vue.mjs`](./skills/vue/scripts/check-vue.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@vue -y && node .agents/skills/vue/scripts/check-vue.mjs --json` | Production Vue 3.5 Single File Component engineering with typed `<script setup lang="ts">`, `defineModel`, `shallow... |
| 2 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@javascript -y && node .agents/skills/javascript/scripts/check-javascript.mjs --json` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 3 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |
| 4 | **[`css`](./skills/css/SKILL.md)** | Core Web Languages | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@css -y && node .agents/skills/css/scripts/check-css.mjs --json` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |
| 5 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@playwright -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 6 | **[`netlify`](./skills/netlify/SKILL.md)** | Frontend Hosting & Platforms | [`check-netlify.mjs`](./skills/netlify/scripts/check-netlify.mjs) | `npx -y skills add GraniteLance/vue-nuxt-pinia-patterns@netlify -y && node .agents/skills/netlify/scripts/check-netlify.mjs --json` | Production Netlify deployment configuration via version-controlled `netlify.toml`, context-specific build settings,... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/vue/scripts/check-vue.mjs --json
node skills/vue/scripts/check-vue.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
