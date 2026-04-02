# Architecture Decision Record: petomani

**Status:** Accepted
**Date:** 2026-04-02
**Author:** Founding Engineer (PET-3)

---

## Context

petomani is in pre-MVP stage. The product scope is being defined in [PET-4](/PET/issues/PET-4). This ADR captures the technology decisions made now so the team can begin building infrastructure and tooling before full product scope is locked.

**Decision drivers:**

- Small team (1 founding engineer) — minimize operational overhead
- Fast iteration: ship, learn, adjust
- Keep hosting costs near zero until product-market fit
- Avoid lock-in where the cost is low; accept lock-in where the productivity gain is significant
- TypeScript everywhere to reduce context-switching

---

## 1. Tech Stack

### Language & Runtime

| Layer | Choice | Alternatives considered |
|---|---|---|
| Backend | **TypeScript (Node.js 20 LTS)** | Go, Python |
| Frontend | **TypeScript (React 18 + Vite)** | Next.js, Vue |
| Shared types | **Zod** (runtime + static) | io-ts, yup |

**Rationale:** TypeScript on both ends allows sharing data types and validation schemas. Node.js 20 LTS is stable, has a large ecosystem, and matches the `APP_PORT=3000` convention already in `.env.example`. Go and Python were ruled out to avoid a polyglot environment at this stage.

### Framework

| Layer | Choice | Rationale |
|---|---|---|
| HTTP API | **Fastify** | Faster than Express, native TypeScript, schema-first validation |
| Frontend | **React + Vite** | Fast HMR, minimal config, widely understood |
| API contract | **REST (JSON)** | Simpler than GraphQL for MVP; upgrade path exists |

### Database

| Component | Choice | Rationale |
|---|---|---|
| Primary store | **PostgreSQL 16** | ACID guarantees, JSONB for flexible fields, ubiquitous tooling |
| ORM | **Drizzle ORM** | Thin, type-safe, plain SQL when needed, no runtime magic |
| Migrations | **Drizzle Kit** | Co-located with ORM, deterministic |

SQLite was considered for local dev simplicity but rejected to avoid production parity issues. MongoDB was ruled out — relational structure is suitable and PostgreSQL handles unstructured data via JSONB if needed.

### Hosting

| Component | Choice | Rationale |
|---|---|---|
| App + API | **Railway** | Minimal ops, free tier for prototyping, Postgres included |
| Static assets | **Cloudflare Pages** | Free CDN, global edge, zero config |
| Secrets | **Railway environment vars** | Sufficient for MVP; no separate secrets manager yet |

AWS/GCP were deliberately deferred — the operational complexity is not justified at this stage.

---

## 2. System Components

```
┌──────────────────────────────────────────────────────────┐
│                        Client                            │
│           React SPA (Vite, TypeScript)                   │
│           Hosted on Cloudflare Pages                     │
└───────────────────────┬──────────────────────────────────┘
                        │ HTTPS (REST/JSON)
                        ▼
┌──────────────────────────────────────────────────────────┐
│                      API Server                          │
│           Fastify (TypeScript, Node.js 20)               │
│           Hosted on Railway                              │
│                                                          │
│  Routes ──► Controllers ──► Services ──► Repositories   │
│                                    │                     │
└────────────────────────────────────┼─────────────────────┘
                                     │ Drizzle ORM
                                     ▼
┌──────────────────────────────────────────────────────────┐
│                      Database                            │
│           PostgreSQL 16 (Railway managed)                │
└──────────────────────────────────────────────────────────┘
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| **React SPA** | UI rendering, client-side routing, API calls via `fetch` |
| **Fastify API** | Request validation (Zod), business logic, auth, DB access |
| **PostgreSQL** | Persistent state, relational queries |
| **Drizzle ORM** | Type-safe query builder and schema migrations |

### Directory layout (planned)

```
petomani/
├── src/
│   ├── api/           # Fastify server, routes, plugins
│   │   ├── routes/
│   │   ├── services/
│   │   └── repositories/
│   ├── db/            # Drizzle schema, migrations
│   └── web/           # React frontend (Vite)
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
│   └── architecture.md   # this file
└── .github/workflows/
    └── ci.yml
```

---

## 3. Key Trade-offs

| Decision | Upside | Accepted downside |
|---|---|---|
| Monorepo (single repo, two apps) | Shared types, one PR process | Build config is slightly more complex |
| Railway over self-hosted | Near-zero ops, managed Postgres | Vendor dependency, limited customization |
| REST over GraphQL | Simple, cacheable, widely understood | Frontend data-fetching is less flexible |
| Drizzle over Prisma | Closer to SQL, lighter runtime | Smaller community, fewer integrations |
| No auth service yet | Ships faster | Must add auth (JWT or session) before any user-facing feature |

---

## 4. Explicitly NOT Building Yet

The following are intentional exclusions for the MVP phase. They should not be added without a conscious decision:

- **Authentication / authorisation** — deferred until first user story requiring login is confirmed in PET-4
- **Background job queue** (e.g., BullMQ, pg-boss) — no async workloads identified yet
- **Caching layer** (Redis) — premature; add when profiling shows a need
- **Search** (Elasticsearch, pgvector) — not needed until content volume justifies it
- **Multi-tenancy / organisations** — out of scope until business model is clearer
- **Mobile app** — web-first; revisit post-MVP
- **Microservices** — a single deployable monolith is the right shape for this stage
- **Observability stack** (Datadog, Sentry) — add Sentry error tracking when first external user onboards
- **Infrastructure-as-code** (Terraform, Pulumi) — Railway dashboard is sufficient for now

---

## 5. Revisit Criteria

This ADR should be revisited when:

- The product requires a non-HTTP transport (e.g., WebSockets, gRPC)
- PostgreSQL becomes a scaling bottleneck (> ~50k req/min sustained)
- Railway costs exceed $200/month (evaluate self-hosted or AWS migration)
- Team grows past ~4 engineers (monorepo tooling and code ownership may need revisiting)

---

## Related

- [PET-2](/PET/issues/PET-2) — workspace, repo, and CI/CD setup
- [PET-4](/PET/issues/PET-4) — MVP scope (informs which components are built first)
