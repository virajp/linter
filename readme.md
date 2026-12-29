# @virajp.dev/linter

A self-contained linter CLI for JavaScript, TypeScript, Astro, JSON, JSONC, CSS,
HTML, Markdown, YAML, TOML, and more. It bundles ESLint and all plugins so you
don't have to install them in every project.

## Features

- **Zero-config** — Works out of the box with an opinionated flat config
- **Self-contained** — Bundles ESLint and all plugins; no peer dependency
  headaches
- **Multi-language** — One command lints 10+ file types
- **Fast** — Optional caching and native Bun support
- **VS Code ready** — First-class integration with the official ESLint extension

## Installation

No installation required for one-off use:

```bash
# Via Bun
bunx --bun @virajp.dev/linter

# Via npx
npx @virajp.dev/linter
```

Install locally for faster repeated runs:

```bash
# With Bun
bun install --dev @virajp.dev/linter

# With npm
npm install --save-dev @virajp.dev/linter
```

## Quick Start

```bash
# Lint the current directory
bunx --bun @virajp.dev/linter

# Lint specific files or directories
bunx --bun @virajp.dev/linter src/ tests/

# Auto-fix issues
bunx --bun @virajp.dev/linter --fix

# Scaffold config files for your project
bunx --bun @virajp.dev/linter --init
```

## Supported File Types

| Language   | Extensions                                  |
| ---------- | ------------------------------------------- |
| JavaScript | `.js`, `.mjs`, `.cjs`, `.jsx`               |
| TypeScript | `.ts`, `.mts`, `.cts`, `.tsx`               |
| Astro      | `.astro`                                    |
| JSON       | `.json`                                     |
| JSONC      | `.jsonc`, `tsconfig.json`, `.vscode/*.json` |
| Markdown   | `.md` (and its fenced code blocks)          |
| CSS        | `.css`                                      |
| YAML       | `.yaml`, `.yml`                             |
| TOML       | `.toml`                                     |
| HTML       | `.html`                                     |

The CLI also lints the fenced code blocks in Markdown files. A block is linted
with the preset of its language (for example, a `ts` block with `typescript`). A
block in a language that is not in this table, for example `sh`, is skipped. JS
and TS blocks use relaxed rules: unused and undefined names are not errors.

## CLI Reference

| Flag                      | Short | Description                                                                                         |
| ------------------------- | ----- | --------------------------------------------------------------------------------------------------- |
| `--init`                  |       | Scaffold `eslint.config.mjs` and `.config/linter.yaml`; update `.vscode/settings.json` if it exists |
| `--force`                 |       | Overwrite `eslint.config.mjs` and `.config/linter.yaml` when used with `--init`                     |
| `--fix`                   |       | Automatically fix problems                                                                          |
| `--cache`                 |       | Only check changed files                                                                            |
| `--cache-location <path>` |       | Path to the cache file or directory                                                                 |
| `--no-ignore`             |       | Disable use of ignore files, the built-in ignore list, and `ignores` of `.config/linter.yaml`       |
| `--quiet`                 |       | Report errors only                                                                                  |
| `--debug`                 |       | Enable ESLint debug logging                                                                         |
| `--format`, `-f <name>`   |       | Use a specific output format                                                                        |
| `--max-warnings <n>`      |       | Number of warnings to trigger nonzero exit code                                                     |
| `--version`, `-v`         |       | Show version and plugin versions                                                                    |
| `--help`, `-h`            |       | Show help                                                                                           |

Positional arguments are treated as file or directory targets. Defaults to `.`
when none are provided. Use `--` to pass file names that look like flags (for
example, `linter -- --fix.js`).

`--no-ignore` turns off all ignore lists. The built-in ignore list and the
`ignores` of `.config/linter.yaml` have no effect, and the CLI lints each file
that you give it. The gate `code:lint:05-linter` of bootstrap runs
`linter --no-ignore <files>` and supplies its own list of files.

## Configuration

### `.config/linter.yaml`

Create this file in your repo to customize the bundled config:

```yaml
version: 1

ignores:
  - "**/generated/**"
  - "**/*.d.ts"

overrides:
  typescript:
    rules:
      "@typescript-eslint/no-explicit-any": "error"

configs:
  - name: "custom"
    files: [ "**/*.test.ts" ]
    rules:
      "no-console": "off"
```

#### Supported keys

| Key         | Type                        | Description                                               |
| ----------- | --------------------------- | --------------------------------------------------------- |
| `version`   | `number \| string`          | **Required.** Schema version (currently `1`).             |
| `ignores`   | `string[]`                  | Additional global ignore patterns.                        |
| `overrides` | `Record<string, { rules }>` | Rule overrides keyed by preset name.                      |
| `configs`   | `unknown[]`                 | Raw ESLint config objects appended after the base config. |

#### Preset names for `overrides`

Use these names in the `overrides` section:

- `javascript`
- `typescript`
- `astro`
- `astro-client-js` — JavaScript in the client `<script>` of an `.astro` file
- `astro-client-ts` — TypeScript in the client `<script>` of an `.astro` file
- `json`
- `jsonc`
- `markdown`
- `markdown-code-blocks` — relaxed rules for JS/TS code blocks in Markdown
- `yaml`
- `toml`
- `html`
- `css`

### Scaffolding

Run `--init` to create the following files in your project:

- `eslint.config.mjs` — imports `@virajp.dev/linter/auto`
- `.config/linter.yaml` — your customization file

If `.vscode/settings.json` exists, `--init` also sets `eslint.useFlatConfig` to
`true` in it. The comments and the trailing commas in the file stay. If the file
does not exist, `--init` does not create it and reports `[skipped]`. If the file
is not valid JSONC, `--init` does not change it, reports `[failed]`, and exits
with an error. Fix the file and run `--init` again.

Use `--force` to overwrite an existing `eslint.config.mjs` or
`.config/linter.yaml`. `--force` does not change how `--init` uses
`.vscode/settings.json`.

## VS Code Integration

The package exports `@virajp.dev/linter/auto` for use with the
`dbaeumer.vscode-eslint` extension.

After running `--init`, VS Code discovers `eslint.config.mjs` and loads the
bundled config automatically. Edit `.config/linter.yaml` to customize rules; the
extension picks up changes without restarting.

The extension shows problems in Markdown content, but not in Markdown code
blocks. ESLint cannot lint both in one run, and the extension runs only one. Run
the CLI to see code-block problems.

## How It Works

1. `npx` or `bunx` installs `@virajp.dev/linter` and its dependencies in a
   temporary or local `node_modules`.
2. The bundled CLI reads `.config/linter.yaml` from the target repo (if present)
   to load user customizations.
3. It builds the ESLint config by merging YAML overrides with the bundled base
   config.
4. ESLint's programmatic API lints the current working directory. Third-party
   plugins are resolved from the package's own `node_modules`, not the target
   repo's. The Tailwind CSS rules, the YAML rules and language, the TOML rules
   and language, the HTML rules and language, the Astro rules and processor,
   and the TypeScript rules are part of the package itself.
5. A second ESLint run lints the fenced code blocks of the Markdown files. The
   CLI merges its results into the same report.

## Known Vulnerabilities

These advisories have no fix in the allowed version range of the dependency that
pulls them in. `osv-scanner` ignores them through
[`.config/osv-scanner.toml`](./.config/osv-scanner.toml), `grype` through
[`.config/grype.yaml`](./.config/grype.yaml), and `pnpm audit` through
`auditConfig.ignoreGhsas` in [`pnpm-workspace.yaml`](./pnpm-workspace.yaml).
Remove an entry from all three places when its fix can install.

Only Snyk reports CVE-2026-138148, so the three files have no entry for it. Run
`mise run p:upgrade` when `picomatch` publishes the fix, then remove its row.

| Advisory                                                                    | Severity | Package             | Path                                                                | Reason                                                                                              |
| --------------------------------------------------------------------------- | -------- | ------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [GHSA-238p-pmpm-9mq7](https://github.com/advisories/GHSA-238p-pmpm-9mq7)    | Low      | `katex` <0.18.2     | `@eslint/markdown` > `micromark-extension-math` > `katex`           | `micromark-extension-math` 3.1.0 (latest) requires `katex ^0.16.0`. The fix is in 0.18.2.           |
| [CVE-2026-138148](https://security.snyk.io/vuln/SNYK-JS-PICOMATCH-23050693) | Medium   | `picomatch` <=4.0.7 | `@typescript-eslint/typescript-estree` > `tinyglobby` > `picomatch` | 4.0.7 is the latest version. The fix is on the main branch of `picomatch`, but it is not published. |

## License

MIT — see [LICENSE](./LICENSE) for details.
