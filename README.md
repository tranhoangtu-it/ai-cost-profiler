# ai-cost-profiler

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Full-stack platform for tracking AI/LLM token usage, latency, and costs across multiple providers.

## Features

- Real-time token spending dashboard
- Cost breakdown by model, provider, and project
- Latency monitoring and alerting
- Provider comparison analytics
- Flamegraph visualization

## Supported Providers

- OpenAI (GPT-4, GPT-3.5, etc.)
- Anthropic (Claude)
- Google (Gemini)

## Architecture

```
apps/
├── api/          # Express backend
├── dashboard/    # Next.js 14 frontend
packages/
├── sdk/          # Client SDKs
├── shared/       # Shared types and utilities
```

## Tech Stack

- **Monorepo**: Turborepo + pnpm
- **Backend**: Express + PostgreSQL + Redis
- **Frontend**: Next.js 14
- **Embeddings**: pgvector

## Getting Started

```bash
pnpm install
docker compose up -d    # PostgreSQL + Redis
pnpm dev
```

## License

See [LICENSE](./LICENSE) for details.
