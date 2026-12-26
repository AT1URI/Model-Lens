# Model-Lens

> Inspect what's happening inside models.

Model-Lens is an AI observability platform for LLMs and AI agents: trace model
interactions, track prompts/responses, token usage and cost, latency, tool and
agent execution, and evaluate outputs from a single platform.

> **Attribution.** This codebase is derived from the open-source
> [Langfuse](https://github.com/langfuse/langfuse) project — the root
> `package.json` still carries the upstream package name, `packages/shared` is
> `@langfuse/shared`, and `ai-gateway/README.md` describes uploading generations
> "as a Langfuse generation". Model-Lens is a renamed, independently maintained
> derivative, not a from-scratch implementation. Upstream copyright and license
> notices must be retained; see [LICENSE](LICENSE) and the separate terms in
> `ee/LICENSE` for the enterprise directory.

## Architecture

This is a pnpm + Turborepo monorepo (Node 24 per `.nvmrc`, pnpm 12.6.0 per
`package.json` `packageManager`). Workspace members are declared in
`pnpm-workspace.yaml`: `web`, `worker`, `ai-gateway`, `packages/**`, and `ee`.

| Component | What it is |
|---|---|
| `web/` | Next.js web application and API (has `build`, `typecheck`, `test`, `test:e2e`, and `storybook` scripts) |
| `worker/` | Background worker (ingestion/queue processing; `build`, `typecheck`, `test` scripts) |
| `packages/shared/` | Shared library (`@langfuse/shared`): database (Prisma) migrations/seeds and ClickHouse migration scripts |
| `packages/config-eslint`, `packages/config-typescript`, `packages/eslint-plugin` | Shared lint/TypeScript configuration |
| `packages/native`, `packages/in-app-agent-sandbox-runtime`, `packages/langfuse-skills` | Native helpers, agent sandbox runtime, and bundled skills |
| `ai-gateway/` | Standalone Rust gateway for native provider APIs (`/openai/v1`, `/anthropic/v1` namespaces); see `ai-gateway/README.md` |
| `ee/` | Enterprise-edition code under its own `ee/LICENSE` — check those terms before use |
| `docker-compose*.yml` | Local/self-hosted stacks (web + worker backed by PostgreSQL, ClickHouse, Redis, and MinIO/S3-compatible storage) |

Root scripts (from `package.json`) orchestrate the workspace through Turborepo:
`build`, `typecheck`, `lint`, `test`, `dev`, `dev:web`, `dev:worker`, plus
database helpers (`db:migrate`, `db:seed`) and local infrastructure
(`infra:dev:up` / `infra:dev:down`).

## Quickstart (development)

Prerequisites: Node 24 (`.nvmrc`), pnpm 12.6.0, and Docker for the local
infrastructure services. The Rust gateway additionally needs a Rust toolchain
and a native compiler/linker (see `ai-gateway/README.md`).

```bash
git clone https://github.com/AT1URI/Model-Lens.git
cd Model-Lens
pnpm install
pnpm run infra:dev:up   # local PostgreSQL/ClickHouse/Redis/MinIO via docker-compose.dev.yml
pnpm run dev            # Turborepo watch mode: web, worker, ai-gateway
```

Environment configuration is required before the stack will run end to end —
start from the `.env.*.example` files in the repository root and replace every
placeholder secret. Database setup/migration and seeding are available through
the root `db:*` scripts.

> Note: this quickstart is assembled from the repository's own scripts and
> compose files; a clean-clone run has not been verified yet, and the full
> `pnpm run test` suite needs the backing services above.

## CI

`.github/workflows/ci.yml` runs on pushes and pull requests: it installs with
the pinned pnpm/Node versions and runs the workspace `typecheck` script, and a
separate job runs the `ai-gateway` Cargo test suite (which its README states
needs no real Web, database, or provider credentials). The full test/build
suite is not yet gated in CI because it requires the backing services.

## Limitations

- Derived from Langfuse: upstream naming (`langfuse`, `@langfuse/shared`,
  `langfuse-*` compose services/images) remains throughout the codebase, and
  divergence from upstream is not yet documented release-by-release.
- `ee/` is under separate enterprise terms (`ee/LICENSE`), not the root MIT license.
- No verified clean-clone demo, benchmark, or coverage figures are published yet.
- npm and GitHub Actions Dependabot updates are intentionally disabled in
  `.github/dependabot.yml` (`ignore: "*"`); only the grouped Cargo updates for
  `ai-gateway` are enabled.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE) for the root license and `ee/LICENSE` for the
enterprise directory. Upstream attribution must be retained.
