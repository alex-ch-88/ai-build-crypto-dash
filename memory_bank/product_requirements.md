# Product Requirements: Crypto Watchlist

## Vision
Crypto Watchlist is a web application that enables authenticated users to monitor a personal list of cryptocurrency symbols in a simple and reliable dashboard.

## Business Goals
- Provide a clean onboarding flow (register/login) to reduce entry friction.
- Ensure each user has an isolated, persistent watchlist.
- Support core watchlist management operations (create/read/delete/reorder) with predictable behavior.
- Establish a contract-first foundation that allows frontend and backend teams to work in parallel.

## Target User
- Individual crypto-tracking user who wants to keep a curated list of symbols (e.g., BTC, ETH, USDT).

## User Story (Primary Flow)
1. User opens the website and sees authentication options (login/register).
2. User registers or logs in via email/password.
3. User enters personal dashboard.
4. Dashboard displays the user's personal watchlist.
5. User searches symbols and adds new items.
6. User removes items and changes display order.
7. User returns later and sees the same persisted watchlist.

## Functional Requirements

### Authentication
- FR-1: System must support user registration with unique email and password.
- FR-2: System must support user login with email/password.
- FR-3: Unauthorized users must not access watchlist endpoints.
- FR-13: Email must be normalized (`trim` + lowercase) before storage and authentication lookup.
- FR-14: Auth endpoints return token-only response in v1.

### Personal Dashboard
- FR-4: Authenticated user must see only their own watchlist items.
- FR-5: Dashboard must load watchlist from backend API.

### Watchlist CRUD
- FR-6: User can add a symbol to watchlist.
- FR-7: User can list all watchlist symbols.
- FR-8: User can delete symbol from watchlist.
- FR-9: User can reorder symbols; order must be persisted.
- FR-10: Duplicate symbols per user should be prevented.

### Persistence
- FR-11: User data and watchlist must persist in PostgreSQL.
- FR-12: Referential integrity between users and watchlist items must be enforced.

## Non-Functional Requirements
- NFR-1: Contract-first development with explicit API and DB schemas.
- NFR-2: Clear separation between frontend and backend services.
- NFR-3: Basic security baseline for credentials storage (password hash, never plain text).
- NFR-4: Architecture must be extensible for future market-data integrations.

## Out of Scope (Current Stage)
- Real-time market price ingestion.
- Advanced portfolio analytics.
- Social features and sharing.
