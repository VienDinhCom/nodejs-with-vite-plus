# Nub.js with Vite+

A minimal TypeScript boilerplate pairing [Nub.js](https://nubjs.com/) — the all-in-one Node.js toolkit — with [Vite+](https://viteplus.dev/) — the unified toolchain for the web — for formatting, linting, and type-checking.

## What's included

- **[Nub.js](https://nubjs.com/)** (`nub`) runs TypeScript directly on stock Node.js without a custom runtime:
  - Rust-powered transpilation via [oxc](https://oxc.rs) (native Node addon, no separate runtime)
  - Automatic `.env` loading, `tsconfig.json` path resolution, decorators, JSX, and YAML/TOML/JSONC imports
  - Watch mode (`nub watch`), script runner (`nub run`), bin runner (`nubx`), package manager (`nub install`), and Node version manager (`nub node`)
  - Reads `engines`/`devEngines` to automatically download and use the pinned Node.js version
- **[Vite+](https://viteplus.dev/)** (`vp`) provides a single CLI for the toolchain:
  - `vp check` — Oxfmt formatting, Oxlint linting (type-aware), and fast type checking via `tsgo`
  - `vp check --fix` — auto-fix formatting and lint issues
  - Staged pre-commit hook via `.vite-hooks/pre-commit` (`nubx vp staged`)
- **TypeScript 7** configured strictly in `tsconfig.json` with `module: nodenext`, `@nubjs/types`, and `noEmit: true`
- **`nub.lock`** lockfile (pnpm-compatible, `lockfileVersion: '9.0'`) and `packageManager` pinned to `nub@0.11.4` in `package.json`

## Requirements

- A Unix shell or Windows with PowerShell
- [Nub.js](https://nubjs.com/docs) installed:

  ```bash
  curl -fsSL https://nubjs.com/install.sh | bash
  ```

  Nub manages the Node.js runtime specified in `package.json` (`devEngines.runtime`, currently Node `^24.21.0`) automatically.

- Optionally, install the [Vite+](https://viteplus.dev/guide) CLI globally to run `vp` directly:

  ```bash
  curl -fsSL https://vite.plus | bash
  ```

  Without a global install, use the project-local CLI via Nub:

  ```bash
  nubx vp check
  ```

## Getting started

```bash
# Install dependencies
nub install

# Run the entrypoint
nub run start
```

## Scripts

| Command       | Description                                              |
| ------------- | -------------------------------------------------------- |
| `nub run start` | Run `src/main.ts` with Nub (`nub src/main.ts`)          |
| `nub run check` | Format, lint, and type-check with Vite+ (`vp check`)    |
| `nub run fix`   | Auto-fix formatting and lint issues (`vp check --fix`)  |

Direct Vite+ equivalents:

```bash
vp check        # Check formatting, lint, and types
vp check --fix  # Fix what can be fixed automatically
```

## Project structure

```text
.
├── src/
│   └── main.ts           # Entry point ("Hello World!")
├── .vite-hooks/
│   └── pre-commit        # Runs `nubx vp staged` on commit
├── package.json          # Scripts, devEngines, packageManager
├── nub.lock              # Dependency lockfile
├── tsconfig.json         # Strict TypeScript config (noEmit)
├── vite.config.ts        # Vite+ config: fmt, lint, staged hooks
└── README.md
```

## Configuration notes

- `vite.config.ts` configures:
  - `staged`: runs `vp check --fix` on staged files
  - `fmt`: formatting via Oxfmt
  - `lint`: type-aware Oxlint with the `vite-plus/prefer-vite-plus-imports` rule enabled
- `tsconfig.json` targets ES2024 with `nodenext` module resolution and strict checks (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), with types from `node` and `@nubjs/types`.
- `package.json` uses `devEngines` so Nub selects/installs the declared Node.js runtime (`^24.21.0`) and declares `packageManager: "nub@0.11.4"`.

## Adding features

Because Nub runs TypeScript directly, you can extend `src/main.ts` without a build step. To add a frontend or tests with Vite+, use `vp dev`, `vp test`, and `vp build` (or add the corresponding `vite-plus` configuration in `vite.config.ts`). See the [Vite+ guide](https://viteplus.dev/guide) and [Nub.js docs](https://nubjs.com/docs) for details.

## Links

- [Nub.js documentation](https://nubjs.com/docs)
- [Nub.js GitHub](https://github.com/nubjs/nub)
- [Vite+ guide](https://viteplus.dev/guide)
- [Vite+ configuration](https://viteplus.dev/config/)
- [Vite+ GitHub](https://github.com/voidzero-dev/vite-plus)
