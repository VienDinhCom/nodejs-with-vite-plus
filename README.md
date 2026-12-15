# Node.js with Vite+

Boilerplate for developing Node.js applications in TypeScript with [Vite+](https://viteplus.dev/), the unified toolchain that bundles Vite, Rolldown, Vitest, Oxlint, Oxfmt, and Vite Task behind the `vp` CLI.

## Requirements

- [Vite+](https://viteplus.dev/guide) (optional global install: `curl -fsSL https://vite.plus | bash`)
- Node.js and pnpm are provisioned automatically via `devEngines` in `package.json`.

## Getting Started

```bash
vp install        # or: pnpm install
vp run dev        # watch src/main.ts and rerun on changes
```

## Scripts

```bash
vp run start      # run src/main.ts once
vp run dev        # run src/main.ts in watch mode (vpx --watch)
vp check          # format, lint, and type-check
vp check --fix    # auto-fix formatting and lint issues
vp test           # run tests with Vitest
```

The pre-commit hook in `.vite-hooks/pre-commit` runs `vp staged`, applying `vp check --fix` to staged files.

## Project Structure

```text
src/main.ts       # application entry point
vite.config.ts    # Vite+ config (fmt, lint, staged hooks)
tsconfig.json     # strict TypeScript config (NodeNext, noEmit)
```

See the [Vite+ guide](https://viteplus.dev/guide) for configuration and additional commands.
