# Go Resilience Roadmap

> **From Automated Verification to Resilience Engineering.**
> A public log of my transition from Senior SDET (6 yrs) to remote Go backend / AI-infrastructure engineer.

## Who I am
Senior SDET with six years building and breaking software — Playwright, TypeScript, automation logic, failure-mode reasoning. I spent six years watching systems fail in every possible way. Now I build backends that are designed not to.

## What I'm building toward
A remote Go backend engineer specializing in **AI-serving infrastructure** — Go services that wrap, serve, and orchestrate AI (RAG pipelines, vector search, LLM orchestration). Secondary interest: Web3/crypto backend & infrastructure.

**The thesis:** *Go is the substrate of modern AI infrastructure, and an engineer who thinks in failure modes builds it better.*

## The stack I'm mastering
- **Core:** Go (concurrency, stdlib, generics, pprof)
- **Data:** PostgreSQL · pgvector · Redis
- **Distributed/infra:** gRPC · NATS/Kafka · Docker · Kubernetes · AWS · OpenTelemetry/Prometheus/Grafana
- **AI lane:** Python · FastAPI · RAG · embeddings
- **Leveraged:** TypeScript/React (thin frontends for demoable products)

## The flagship — "ChainLens"
A resilient, fully-instrumented Go service that indexes on-chain blockchain data into PostgreSQL and exposes a **RAG-powered natural-language query layer** over it (Python/FastAPI + pgvector). Proves the entire stack — and serves both the AI and crypto lanes from one repo.

## How this repo is organized
| Folder | What's in it |
|---|---|
| `/roadmap` | The phased plan + milestone gates |
| `/weekly-reports` | My Sunday progress reports (the accountability loop) |
| `/adrs` | Architecture Decision Records — why I chose X over Y |
| `/notes` | Selected engineering notes (the public slice of my second brain) |
| `/projects` | The flagship and supporting builds |

## Progress
- [ ] **Gate 0** — Setup complete · daily-note streak · Boot.dev through "Learn Git"
- [ ] **Gate 1** — Go competent (Boot.dev path done · worker pool from scratch)
- [ ] **Gate 2** — Go idiomatic (Ardan done · flagship instrumented & profiled)
- [ ] **Gate 3** — Full-stack proof (gRPC + queue + RAG, measured quality)
- [ ] **Gate 4** — Deployed & observable on AWS → *start applying*
- [ ] **Gate 5** — Job-ready (public footprint + interview-ready)

---
*Started May 2026. Building in public, one commit a week, minimum.*
