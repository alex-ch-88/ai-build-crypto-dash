# Technical Context

## Stack (Strict)
- Frontend: Next.js 16 (App Router)
- Backend: FastAPI (Python)
- Database: PostgreSQL 18
- Architecture Pattern: Contract-First (Schema-First)

## Communication Model
- Frontend and backend communicate via REST API over HTTP.
- API contracts are defined first in `contracts/swagger.json`.
- Backend implementation must conform to the OpenAPI contract.
- Frontend data layer must consume only documented endpoints.

## Data Ownership
- PostgreSQL is the source of truth for users and watchlist data.
- FastAPI handles validation, authorization, and persistence logic.
- Next.js handles UI, routing, and user interactions.

## Contract-First Rules
- Any API or schema change starts with contract update.
- DB schema changes must be tracked in `contracts/db_schema.sql` (later mirrored by migrations).
- Frontend/backend implementation follows approved contracts.

## Runtime Topology (Initial)
- `frontend` service: Next.js app.
- `backend` service: FastAPI app.
- `db` service: PostgreSQL 18 container.
- Local orchestration via Docker Compose.
