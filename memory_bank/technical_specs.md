# Technical Specifications

## Database Specification (Draft)

### users
- `id`: UUID, primary key.
- `email`: unique, case-insensitive login identifier.
- `password_hash`: hashed password.
- `created_at`: timestamp of registration.

### watchlist_items
- `id`: UUID, primary key.
- `user_id`: foreign key to `users.id`.
- `symbol`: uppercase ticker symbol.
- `position`: integer ordering index (for reorder support).
- `created_at`: timestamp of creation.
- Unique constraint on (`user_id`, `symbol`).

## API Specification (Draft)

### Auth
- `POST /auth/register`: create user account.
- `POST /auth/login`: authenticate user.
- Auth responses return token only.

### Watchlist
- `GET /watchlist`: list authenticated user's symbols (sorted by `position`).
- `POST /watchlist`: add symbol to authenticated user's list.
- `DELETE /watchlist/{symbol}`: remove symbol from authenticated user's list.
- `PATCH /watchlist/reorder`: persist user-defined symbol order.

## Security Requirements (Baseline)
- Passwords stored only as secure hashes.
- All watchlist endpoints require authenticated context.
- User data isolation must be enforced server-side.
- Email must be normalized on backend (`trim` + lowercase) before persistence and lookup.
- No refresh token in v1; single access token is sufficient.

## Validation Decisions (v1)
- Reorder contract accepts full ordered symbol list only.
- Symbol allowlist/catalog validation is out of scope for v1.
- Error payload shape remains minimal: `{ "message": "..." }`.

## Contract Artifacts
- Database DDL: `contracts/db_schema.sql`
- API contract: `contracts/swagger.json`
