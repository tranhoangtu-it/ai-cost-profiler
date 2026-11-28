# ai-cost-profiler

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white)](https://turbo.build/)
[![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Full-stack platform for profiling token usage, latency, streaming costs, and spend attribution across OpenAI, Anthropic, and Google Gemini.

<p align="center"><img src="assets/quickstart-demo.svg" alt="AI Cost Profiler Quickstart" width="760" /></p>

## 1-Line Quick Start

```bash
pnpm install && docker compose up -d && pnpm dev
```

## Features

- **Real-Time Cost & Latency Analytics** — Aggregate token spend, latency percentiles, and throughput per model, provider, and API key.
- **Typed SDK & Stream Ingestion** — Drop-in client instrumentation (`packages/sdk`) with shared schemas (`packages/shared`) and SSE event streaming (`stream-routes.ts`).
- **Export & Reporting** — REST routes for analytics queries, telemetry ingestion, and CSV/JSON cost exports (`analytics-routes.ts`, `export-routes.ts`).
- **Workspace Test Coverage** — Vitest test configuration across `apps/server`, `apps/web`, `packages/sdk`, and `packages/shared`.

## Architecture

```mermaid
flowchart LR
  App[LLM Application] --> SDK[packages/sdk]
  SDK -->|HTTP / Stream| Server[apps/server - TypeScript + Drizzle]
  Server --> DB[(PostgreSQL)]
  Server --> Cache[(Redis)]
  Server --> Web[apps/web - Next.js Dashboard]
  Shared[packages/shared] --- SDK
  Shared --- Server
  Shared --- Web
```

## Supported Providers

- OpenAI (GPT-4 / GPT-4o / o-series)
- Anthropic (Claude)
- Google (Gemini)

## Project Structure

```text
ai-cost-profiler/
├── apps/
│   ├── server/          # Backend API, Drizzle schema, Redis, rate limiting & routes
│   └── web/             # Next.js + Tailwind observability dashboard
├── packages/
│   ├── sdk/             # TypeScript profiler SDK
│   └── shared/          # Shared types and pricing utilities
├── docker-compose.yml   # Local PostgreSQL & Redis stack
├── turbo.json           # Monorepo build & test pipeline
└── vitest.workspace.ts  # Workspace unit test runner
```

## Quick Start

```bash
pnpm install
docker compose up -d
pnpm dev
```

### Verification & Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Run server and web dashboard in watch mode |
| `pnpm build` | Build all packages and apps via Turborepo |
| `pnpm test` | Execute Vitest suites across the workspace |
| `pnpm lint` | Run ESLint across workspaces |
| `pnpm db:push` | Push Drizzle schema changes to PostgreSQL |

## License

See [LICENSE](./LICENSE) for details.
