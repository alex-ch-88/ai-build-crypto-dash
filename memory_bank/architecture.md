# System Architecture: Crypto Watchlist

## High-Level Overview
Crypto Watchlist is a 3-tier web system with a dedicated frontend, backend API, and relational database.

- Client interacts with Next.js UI (App Router).
- Next.js communicates with FastAPI via REST endpoints.
- FastAPI persists and queries data in PostgreSQL 18.
- Contract artifacts define integration boundaries for both teams.

## Mermaid Data Flow
```mermaid
flowchart LR
    A[Client Browser] --> B[Next.js 16 Frontend]
    B --> C[FastAPI Backend]
    C --> D[(PostgreSQL 18)]
```

## Component Responsibilities
- Next.js: Authentication screens, dashboard rendering, watchlist UX flows.
- FastAPI: Auth API, watchlist API, validation, authorization, persistence orchestration.
- PostgreSQL: Durable storage for users and watchlist items with integrity constraints.
- Contracts: OpenAPI + SQL DDL as source-of-truth design artifacts.

## Architectural Decisions
- Contract-first to minimize frontend/backend drift.
- Service-level separation for independent deployment and scaling.
- Relational schema with foreign keys for strong consistency.
