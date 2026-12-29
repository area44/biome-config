# AGENTS.md

Practical guidance for AI coding agents and contributors working in this repository.

## 1. Project Overview

`@area44/biome-config` is a shared Biome configuration package for AREA44 projects. It provides a standardized, reusable configuration for linting and formatting JavaScript, TypeScript, JSX, TSX, CSS, SCSS, HTML, SVG, JSON, JSONC, YAML, Markdown, GraphQL, Astro, Svelte, and Vue files.

### Architectural Principle & Configuration Philosophy

- **Modular internally, unified externally**: Configurations are decoupled by concern (`configs/base/`) and language (`configs/languages/`), merged via `configs/recommended.json`. Consumers extend a single unified entry point.
- **Opinionated defaults**: Inspired by Ultracite, prioritizing correctness, error-first linting, type safety, performance, and accessibility.
- **Experimental features enabled by default**: HTML full support (Vue, Svelte, Astro), embedded CSS/GraphQL snippet formatting, and Markdown embed formatting are enabled natively where supported.

### What Problem It Solves

Instead of duplicating Biome linting and formatting rules across multiple repositories, downstream projects extend `@area44/biome-config/configs/recommended` directly in their `biome.json` or `biome.jsonc`.

### What the Package Exposes

- `biome-manifest.json`: Biome 2.6+ manifest exposing configuration profiles (such as `recommended`).
- `configs/recommended.json`: Recommended entry point composing base and language configs without version-locked `$schema`.
- `configs/base/`: Shared defaults (`files.json`, `formatter.json`, `linter.json`).
- `configs/languages/`: Language configurations (`javascript.json`, `json.json`, `css.json`, `html.json`, `markdown.json`, `yaml.json`, `graphql.json`).
- Package exports in `package.json`:
  - `"biome"`: Resolves `./biome-manifest.json` for Biome 2.6+ manifest-based resolution.
  - `"."`: Resolves `./configs/recommended.json` as a backward-compatible root entry point for v2 consumers extending the bare package specifier.
- Consumers should extend the package using `@area44/biome-config/configs/recommended`. Biome 2.6+ manifest resolvers normally require a named `configs/<NAME>` subpath and reject the bare specifier with `Biome manifests must select a named configuration with the configs/ subpath` (see [Publish Biome configurations](https://biomejs.dev/guides/publish-packages/#publish-biome-configurations)); the root export alias preserves compatibility for legacy bare specifiers.

### Supported Languages & Capabilities

| Language         | Extensions                    | Parser  | Formatter | Linter | Experimental Status | Known Limitations                                                                                                             |
| :--------------- | :---------------------------- | :------ | :-------- | :----- | :------------------ | :---------------------------------------------------------------------------------------------------------------------------- |
| **JavaScript**   | `.js`, `.jsx`, `.mjs`, `.cjs` | Full    | Full      | Full   | Stable              | Embedded snippets enabled (`javascript.experimentalEmbeddedSnippetsEnabled`) for CSS/GraphQL literals without interpolations. |
| **TypeScript**   | `.ts`, `.tsx`, `.mts`, `.cts` | Full    | Full      | Full   | Stable              | TypeScript files share core lint rules and formatter conventions.                                                             |
| **JSON & JSONC** | `.json`, `.jsonc`             | Full    | Full      | Full   | Stable              | Comments and trailing commas are allowed natively based on file type and common config patterns.                              |
| **CSS**          | `.css`                        | Full    | Full      | Full   | Stable              | Tailwind CSS 4.0 directives (`@theme`, `@utility`) and CSS Modules enabled.                                                   |
| **SCSS**         | `.scss`                       | Partial | Full      | Full   | Stable              | Line comments (`//`) allowed; SCSS nesting, mixins, and functions parse and format cleanly.                                   |
| **HTML & SVG**   | `.html`, `.htm`, `.svg`       | Full    | Full      | Full   | Experimental        | `html.experimentalFullSupportEnabled: true`. Tag self-closing follows HTML void element standards.                            |
| **Vue**          | `.vue`                        | Full    | Full      | Full   | Experimental        | Handled via HTML super-language. Single-file components parse, format, and lint template bindings natively.                   |
| **Svelte**       | `.svelte`                     | Full    | Full      | Full   | Experimental        | Handled via HTML super-language. Svelte 5 runes (`$state`, `$derived`, `$props`) format and lint template bindings cleanly.   |
| **Astro**        | `.astro`                      | Full    | Full      | Full   | Experimental        | Handled via HTML super-language. Astro frontmatter and markup parse, format, and lint template bindings natively.             |
| **Markdown**     | `.md`                         | Full    | Full      | Full   | Stable              | Frontmatter (YAML) and GFM enabled. Embedded code block formatting (`formatEmbeds: true`) enabled.                            |
| **YAML**         | `.yaml`, `.yml`               | Full    | Full      | Full   | Stable              | GitHub Actions workflows under `.github/workflows/*.ya?ml` are fully processed and validated.                                 |
| **GraphQL**      | `.graphql`, `.gql`            | Full    | Full      | Full   | Stable              | Schema and query formatting enabled with double quote style.                                                                  |

### File Inclusions and Exclusions

The configuration processes all supported file types across your repository by default (`"**"`).

- **Included by default**: Source code, Markdown documentation, GraphQL schemas/queries, Vue/Svelte/Astro components, CSS/SCSS files, and GitHub Actions workflows (`.github/workflows/*.yml`, `.github/workflows/*.yaml`).
- **Excluded by default**: Build artifacts and dependencies (`dist`, `build`, `out`, `public`, `.astro`, `.next`, `.netlify`, `.output`, `.svelte-kit`, `coverage`, `.turbo`), minified files (`*.min.*`), and source maps (`*.map`).

### Scope Boundaries

This repository is strictly dedicated to maintaining the shared Biome configuration. Custom build pipelines, transpilation, runtime application code, and unrelated developer utilities are intentionally out of scope.

## 2. Project Architecture

```text
biome-config/
├── biome-manifest.json
├── biome.json
├── package.json
│
├── configs/
│   ├── recommended.json
│   │
│   ├── base/
│   │   ├── files.json
│   │   ├── formatter.json
│   │   └── linter.json
│   │
│   └── languages/
│       ├── javascript.json
│       ├── json.json
│       ├── css.json
│       ├── html.json
│       ├── markdown.json
│       ├── yaml.json
│       └── graphql.json
│
├── tests/
│   ├── unit/
│   │   ├── config.test.mjs
│   │   └── fixtures.test.mjs
│   ├── integration/
│   │   └── consumer.test.mjs
│   └── fixtures/
│       ├── javascript/
│       ├── typescript/
│       ├── json/
│       ├── css/
│       ├── scss/
│       ├── html/
│       ├── svg/
│       ├── vue/
│       ├── svelte/
│       ├── astro/
│       ├── markdown/
│       ├── yaml/
│       └── graphql/
│
├── README.md
├── AGENTS.md
└── .github/
    └── workflows/
```

- `biome-manifest.json`: Manifest declaring package configs (`recommended: ./configs/recommended.json`) under schema `version: 1`.
- `configs/recommended.json`: Composed entry point extending base and language configurations.
- `biome.json`: Repository configuration extending `./configs/recommended.json` with an explicit `$schema` matching the installed developer Biome version for contributor editor validation.
- `tests/unit/`: Automated unit tests validating configuration structure, schema keys, and fixture idempotency.
- `tests/integration/`: Automated integration tests (`vitest run`) validating real packed tarballs (`pnpm pack`) against isolated consumer projects.
- `package.json`: Package metadata, export conditions (`biome` and root `.`), file packaging list (`biome-manifest.json`, `configs`), peer dependencies, and script definitions.

### Package Scripts

- `pnpm run check`: Non-mutating validation command running `biome ci .`.
- `pnpm run fix`: Applies safe fixes, formatting, and lint fixes using `biome check --write`.
- `pnpm run lint`: Applies automatic linter fixes using `biome lint --write`.
- `pnpm run format`: Applies automatic formatting fixes using `biome format --write`.
- `pnpm test`: Runs Vitest test suites (`vitest run`).

## 3. Development Guidelines

When modifying this repository, follow these core principles:

- **Inspect First**: Check existing implementations and repository configurations before making changes.
- **Follow Conventions**: Adhere to existing style, formatting, and configuration idioms across JSON and YAML files.
- **Prefer Established Tooling**: Utilize established tools (`pnpm`, `biome`, Vitest, GitHub Actions) rather than introducing unnecessary external packages.
- **Minimal & Focused Diffs**: Keep changes targeted to the requested task. Do not add speculative features or unnecessary abstractions.
- **Preserve LF Line Endings**: `configs/base/formatter.json` sets `lineEnding: "lf"`; committing CRLF breaks `pnpm run check` and `autofix.ci`.
- **Adhere to Manifest Specifications**: Follow official Biome package conventions. Biome manifests resolve configs via `<package>/configs/<name>`; the root export alias is only for backward compatibility with legacy bare specifiers.
- **Avoid Lockfile Churn**: Do not modify `pnpm-lock.yaml` unless dependencies are deliberately added, updated, or removed.
- **Validate Truthfully**: Never claim tests or checks passed without executing them in the environment.

## 4. Documentation and References

Consult authoritative documentation when making technical changes:

| Subject             | Preferred Reference                                 |
| :------------------ | :-------------------------------------------------- |
| Biome configuration | https://biomejs.dev/reference/configuration/        |
| Biome packages      | https://biomejs.dev/guides/publish-packages/        |
| Biome CLI           | https://biomejs.dev/reference/cli/                  |
| Vitest              | https://vitest.dev/                                 |
| pnpm                | https://pnpm.io/                                    |
| Node.js             | https://nodejs.org/docs/latest/api/                 |
| GitHub Actions      | https://docs.github.com/en/actions                  |
| Release Please      | https://github.com/googleapis/release-please-action |
| npm publishing      | https://docs.npmjs.com/                             |

## 5. Configuration and Version Management

To prevent drift and obsolete instructions, do not hard-code or duplicate package or runtime version numbers in `AGENTS.md`. Agents must discover current versions dynamically from repository files using the following hierarchy:

1. `package.json` (`packageManager`, `devDependencies`, `peerDependencies`, and `scripts`)
2. `pnpm-lock.yaml` (pinned dependency resolution)
3. Workflow files (`.github/workflows/`) for action SHAs and runner runtime arguments
4. Official documentation corresponding to the detected tool versions

## 6. Operations Lifecycle

### Development

1. Edit configuration in `configs/` or repository files as needed.
2. Validate non-destructively using `pnpm run check`.
3. Verify test suites using `pnpm test`.
4. Apply safe fixes if needed using `pnpm run fix`.

### Continuous Integration (CI)

- Handled by `.github/workflows/ci.yml`.
- Triggers on `pull_request` events only.
- Runs `pnpm run check` and `pnpm test` as validation gates prior to merging.

### Release

- Handled by `.github/workflows/release.yml`.
- Triggers on pushes to `main` only.
- Runs `pnpm run check` and `pnpm test` before executing Release Please.
- Release Please relies on Conventional Commits to determine release versions and create release pull requests.

### Publishing

- Handled by the `publish` job within `.github/workflows/release.yml`.
- Runs only after `release` succeeds and outputs `release_created == 'true'`.
- Checks out the generated release tag and publishes using npm Trusted Publishing (OIDC) with provenance:

  ```sh
  npm publish --provenance --access public
  ```
- Does not repeat validation or install project dependencies.
