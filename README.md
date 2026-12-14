# Inventra

Inventra is a full-stack inventory and order-management application built around the PERN stack: PostgreSQL, Express, React, and Node.js. A signed-in user can manage products, monitor and adjust stock, place and track orders, and review account-level dashboard metrics. PostgreSQL is the source of truth for business data; the React client calls a JSON API implemented in Express on Node.js.

This guide describes the implementation in this repository, including its current local working-tree files. It focuses on the PERN application and interview-relevant code paths. A file reference is included so a reader with the repository can trace each claim; no external deployment state is assumed.

## Contents

- [Features and workflows](#features-and-workflows)
- [The PERN stack](#the-pern-stack)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [PostgreSQL data model](#postgresql-data-model)
- [Express API and backend](#express-api-and-backend)
- [Authentication and account isolation](#authentication-and-account-isolation)
- [Business logic](#business-logic)
- [React application](#react-application)
- [Request walkthroughs](#request-walkthroughs)
- [Security and error handling](#security-and-error-handling)
- [Tests and current limitations](#tests-and-current-limitations)
- [Interview-ready questions](#interview-ready-questions)

## Features and workflows

- Register and sign in with email/password; Google sign-in is also implemented when its provider configuration and database migration are available.
- Create products with a SKU, price, initial stock and low-stock threshold. Edit product details while managing quantity through Inventory.
- Archive and restore products. Archiving hides a product from active catalogue and inventory views while preserving its record and history.
- Search, filter and sort products and inventory; inspect low-stock alerts and paginated stock movement history.
- Restock or apply a signed stock correction with a reason.
- Create an order containing multiple distinct products. Stock is deducted when the order is placed, and the order keeps product name, SKU and price snapshots.
- Complete a placed order or cancel it. Completion leaves the already-deducted stock alone; cancellation returns quantities and records movements.
- View dashboard inventory totals, order counts, completed revenue, recent orders, low-stock products and daily revenue by date.

The server does not expose a permanent product-delete endpoint, payment processing, supplier purchasing, role-based staff access or multi-currency accounting. Workspace name and theme preferences are browser-local, not shared server-side organization settings.

## The PERN stack

| Layer | Project technology | What it does in Inventra |
|---|---|---|
| P | PostgreSQL | Stores users, products, orders, order items, movements, sessions and Google identity mappings. Relational constraints connect records and preserve same-owner relationships. |
| E | Express | Parses HTTP requests, runs CORS/session/auth/origin middleware, routes API calls to controllers and formats responses. |
| R | React | Renders authentication and workspace screens, forms, tables, dialogs, status and dashboard views. |
| N | Node.js | Runs the Express API and its asynchronous database/authentication calls. The project requires Node `>=22.12.0`. |

Related supporting tools include `pg` for PostgreSQL access, `express-session` and `connect-pg-simple` for persistent sessions, `argon2` for password hashing, `openid-client` for Google OIDC, and Vite for the React development/build pipeline. Core backend SQL is written directly using `pg`; there is no ORM.

The client uses React 19, Vite, TypeScript for API/auth modules, JSX for most screens, and CSS/Tailwind. The server uses Express 5 and handwritten validation helpers. Check `server/package.json` and `client/package.json` for declared dependency versions; lockfiles pin resolved versions.

## Project structure

```text
client/
  src/
    main.jsx                       React entry point and providers
    App.jsx                        Auth gate, workspace shell and page selection
    auth/                          Auth context, state store and hash-route rules
    pages/                         Dashboard, Products, Inventory, Orders, Settings
    components/forms/              Product, stock and order forms
    components/orders/             Order detail and status UI
    components/inventory/          Stock level, alerts and movement history
    components/layout/              Header and sidebar
    services/api.ts                Shared credentialed fetch client
    services/business/             Typed product/inventory/order/dashboard APIs and store
    hooks/useProducts.js           React subscription to the business store
server/
  src/
    app.js                         Express construction and middleware/router mounting
    config/db.js                   PostgreSQL connection pool
    config/auth.js                 Session/cookie configuration
    controllers/                   HTTP handlers and SQL-backed business logic
    routes/                        Express route registrations
    middleware/                    Session, authentication, origin and error handling
    services/                      Google OIDC and account resolution
    utils/                         Validation, SQL fragments, transaction and money helpers
  migrations/                      Manually applied SQL migration(s)
  test/                            API, auth, validation and isolation tests
database/schema.sql                Local PostgreSQL schema definition
```

`client/src/services/inventoryStorage.js`, `client/src/data/products.js` and pure operation utilities retain legacy demo fixtures used by regression tests. The running authenticated workspace uses the account-scoped server-backed store in `client/src/services/business/store.ts`; it does not fall back to demo data.

## Architecture

```mermaid
flowchart LR
  U[Browser] --> R[React application]
  R -->|JSON HTTP; session cookie| E[Express on Node.js]
  E --> M[CORS, session, authentication, Origin middleware]
  M --> Q[Product, inventory, order, dashboard routes]
  Q --> C[Controllers and SQL helpers]
  C -->|pg queries| P[(PostgreSQL)]
  P --> S[Session rows in public.session]
```

The frontend and backend are separate application layers. React owns interaction and transient UI state. Express authenticates each request, validates it, and coordinates persistence. PostgreSQL stores canonical business records and server sessions. The API returns JSON; after a successful mutation, the client reloads affected resources from the server and renders the new values.

```mermaid
sequenceDiagram
  participant UI as React page/store
  participant API as client/src/services/api.ts
  participant X as Express app and middleware
  participant C as Controller
  participant DB as PostgreSQL
  UI->>API: Domain request as JSON
  API->>X: HTTP request with credentials
  X->>DB: Load session/current user
  X->>C: Dispatch authenticated route
  C->>DB: Validate and query/write rows
  DB-->>C: Rows/result
  C-->>API: Status and JSON response
  API-->>UI: Data or ApiError
  UI->>X: Fetch refreshed resources after mutation
  X-->>UI: Current server data
```

## PostgreSQL data model

The main local schema is `database/schema.sql`. It defines a fresh PostgreSQL schema; `server/migrations/001_google_identities.sql` is a separate, manually reviewed migration. Application startup does not run migrations. These files document the repository schema; they do not prove that an external production database has the same schema or grants.

| Table | Role in the application | Important keys and rules |
|---|---|---|
| `users` | Account records and local password hashes | UUID primary key; email uniqueness, including a unique index on `lower(email)`; password hash is nullable for Google-only accounts. |
| `products` | Catalogue and current stock | UUID id, owner UUID, name, SKU, `NUMERIC(12,2)` price, integer stock/threshold, active flag and timestamp. Unique `(user_id,sku)`; checks prohibit negative price, stock and threshold. |
| `orders` | Order lifecycle and total | UUID id, owner, status, `NUMERIC(12,2)` total, created/completed/cancelled timestamps. Check constraints restrict statuses and timestamp combinations. |
| `order_items` | Product details at the time of ordering | Order/product/owner IDs, product name, SKU, quantity and unit-price snapshot. Unique `(order_id,product_id)`; positive quantity; composite foreign keys enforce matching owner. |
| `stock_movements` | History for stock changes | Owner/product, optional order ID, type, delta, previous and new stock, reason and timestamp. Check ensures `previous_stock + quantity_change = new_stock`; composite references enforce same-owner links. |
| `account_identities` | Mapping from Google subject to Inventra user | `(provider,subject)` primary key and unique `(user_id,provider)`; user FK cascades on user deletion. |
| `session` | Persistent Express session store | Session ID `sid`, serialized JSON `sess`, expiry timestamp; used by `connect-pg-simple`. |

Relationship summary: a user owns many products and orders. An order contains item snapshots; each snapshot refers to a product and its order under the same owner. Products have many movements, and order placement/cancellation movements also point to an order. A user can have a Google identity mapping. Foreign keys for order items and movements include `user_id`, so the referenced records must share an owner.

Money is stored in `NUMERIC(12,2)` and represented as decimal strings in API responses. `server/src/utils/money.js` converts amounts to integer paise using `BigInt` when calculating order totals. Quantities use PostgreSQL `INTEGER`, with bounds checked in application validation. Order item snapshots mean later product edits do not rewrite past order names, SKUs or prices.

```mermaid
erDiagram
  USERS ||--o{ PRODUCTS : owns
  USERS ||--o{ ORDERS : owns
  USERS ||--o{ STOCK_MOVEMENTS : owns
  USERS ||--o{ ACCOUNT_IDENTITIES : maps
  ORDERS ||--o{ ORDER_ITEMS : contains
  PRODUCTS ||--o{ ORDER_ITEMS : snapshot
  PRODUCTS ||--o{ STOCK_MOVEMENTS : history
  ORDERS o|--o{ STOCK_MOVEMENTS : order_event
```

This diagram omits the `user_id` component of composite foreign keys for readability. Session records are keyed by session ID and hold serialized session data.

## Express API and backend

`server/src/app.js` creates the Express app and exports `createApp` for HTTP tests. The app sets CORS, JSON parsing, health routes, auth routes and the protected business route groups, then a JSON 404 handler and centralized error middleware. Direct startup validates auth configuration, checks PostgreSQL, listens on the configured port and closes the server/pool on termination signals.

`server/src/config/db.js` creates a `pg.Pool` with a maximum of 10 connections, a 30-second idle timeout and a 10-second connection timeout. There is no ORM. Route files register handlers; controllers validate requests, issue parameterized SQL and return JSON. Helpers in `server/src/utils/` centralize validation, stock status, movement insertion, exact money arithmetic and transaction handling.

All business routes require authentication. Unsafe methods also pass the exact Origin check. Query/body fields are allowlisted, SQL values are parameterized, and dynamic sort identifiers/directions are selected from fixed code maps.

| Method/path | Functionality |
|---|---|
| `GET /` and `GET /api/health` | Public API and database health endpoints. |
| `POST /api/auth/register`, `POST /api/auth/login` | Local registration and login. |
| `GET /api/auth/me`, `POST /api/auth/logout` | Current session and logout. |
| `GET /api/auth/google`, `GET /api/auth/google/callback` | Optional Google OIDC flow. |
| `GET /api/products` | Owned product list with search/status/sort. |
| `GET /api/products/:id` | One owned product. |
| `POST /api/products` | Create a product and opening-stock movement when stock is positive. |
| `PATCH /api/products/:id` | Edit name, SKU, price or threshold; stock is managed separately. |
| `PATCH /api/products/:id/archive`, `PATCH /api/products/:id/restore` | Archive/restore a product. |
| `GET /api/inventory`, `GET /api/inventory/alerts` | Active inventory and stock alerts. |
| `GET /api/inventory/movements` | Filtered and paginated movement history. |
| `POST /api/inventory/:productId/restock`, `POST /api/inventory/:productId/adjust` | Restock or apply signed stock delta. |
| `GET /api/orders`, `GET /api/orders/:id` | Owned, filtered/paginated orders and historical details. |
| `POST /api/orders` | Create a multi-product order. |
| `PATCH /api/orders/:id/complete`, `PATCH /api/orders/:id/cancel` | Transition a placed order. |
| `GET /api/dashboard/summary`, `/recent-orders`, `/low-stock`, `/revenue` | Account-scoped dashboard metrics and chart data. |

Common successful responses use `{ "success": true, "data": ... }`; lists also include `count`, and paginated responses include page, limit and total. Typical errors are 400 for invalid input, 401 for missing/invalid auth, 403 for origin rejection, 404 for missing/inaccessible resources, 409 for state/stock conflicts, 503 for recognized database unavailability and 500 for unexpected failures. Order creation returns 201. Exact response bodies are determined by controller/error-handler branches.

## Authentication and account isolation

`server/src/controllers/authController.js` uses Argon2id with memory cost 65,536 KiB, time cost 3 and parallelism 1. Registration requires a password of at least 12 characters; passwords are not trimmed. Login verifies a dummy Argon2 hash for an unknown email and returns a generic error for unknown users or invalid passwords.

`express-session` signs the browser cookie, while `connect-pg-simple` stores session state in PostgreSQL table `public.session`. The browser cookie carries the session identifier, not the full user object or a JWT. Sessions last seven days and do not roll on each request. Cookies are HttpOnly, `Path=/`, and SameSite=Lax by default; production requires HTTPS, Secure cookies and the `__Host-inventra.sid` name. Sign-in regenerates the session identifier; logout destroys the server record and clears the cookie.

`requireAuth.js` validates session identity/time and loads the current user from `public.users`, then assigns `req.user`. Controllers use `req.user.id` for ownership filters. The schema's composite foreign keys add a second data-integrity check. There are no roles or role-based permissions.

Google login uses `openid-client` and the authorization-code OIDC flow. `googleOidc.js` generates state, nonce and PKCE S256 verifier and validates the returned ID token. `googleController.js` validates and consumes the session-bound attempt, uses a configured callback URL and then creates the local Inventra session. `googleAccounts.js` maps by stable provider subject and requires a verified email. Existing same-email accounts are not automatically linked. The identity migration must be reviewed/applied separately; actual provider-console settings and a live callback are environment-specific and unverified.

## Products, inventory, orders and dashboard

### Products

`server/src/controllers/productController.js` lists and reads only rows matching the authenticated user. Search is case-insensitive over name and SKU, with `%`, `_` and backslash escaped as literal characters. Sort fields/directions are allowlisted. Creation validates the body, inserts the product and records an `INITIAL_STOCK` movement only when initial stock is above zero. Editing cannot change stock directly. Archiving sets `is_active=false`; restoration sets it true. Both preserve product history.

### Inventory

`inventoryController.js` returns stock rows/status, alerts and movement history. A restock quantity must be a positive integer. An adjustment uses a nonzero signed `quantity_change` and requires a reason. Both operations read the current owned product, compute the resulting quantity, update the product and insert the matching movement through a transaction. Negative stock and integer overflow are rejected. Archived products cannot be restocked or adjusted.

Movement types are `INITIAL_STOCK`, `RESTOCK`, `ADJUSTMENT`, `ORDER_PLACED` and `ORDER_CANCELLED`. Each movement stores quantity delta and before/after stock values. The database check requires `previous_stock + quantity_change = new_stock`.

### Orders

`orderController.js` accepts an array of 1–100 distinct product IDs and positive integer quantities. Clients do not submit prices or totals. The controller loads current prices and stock from account-owned rows, rejects unavailable/archived/insufficient items, calculates total in paise with `BigInt`, and stores order and item rows, stock deductions and linked movement rows. Item rows snapshot product name, SKU and unit price. The displayed order ID is a UUID; no sequential invoice number is implemented.

Order states are `placed`, `completed`, and `cancelled`. Placement deducts stock. Completion sets its timestamp and status without changing stock. Cancellation is allowed only for a placed order; it restores snapshot quantities to current stock, records positive cancellation movements and sets cancellation time. Repeated completion/cancellation is rejected as a conflict. Archived products can receive restored quantity when an order is cancelled.

### Dashboard

`dashboardController.js` returns active product and stock totals, inventory selling-price value, order status counts and completed revenue. Product and order aggregate queries are calculated separately so joins do not multiply totals. Recent orders and low-stock lists are bounded. Revenue groups completed orders by completion date in Asia/Kolkata and fills missing dates with zero.

```mermaid
stateDiagram-v2
  [*] --> placed: place order and deduct stock
  placed --> completed: set status/time; stock unchanged
  placed --> cancelled: restore stock and record movement
  completed --> [*]
  cancelled --> [*]
```

Numerical example: start with 10 units at ₹10.00. Placing quantity 3 saves an item snapshot and ₹30.00 order, sets stock to 7, and records `quantity_change=-3, previous_stock=10, new_stock=7`. Completing leaves stock at 7. Cancelling while placed restores stock to 10 and records `+3` from 7 to 10. Attempting to order 11 fails before the order is committed.

## React application

`client/src/main.jsx` mounts React StrictMode, `AuthProvider` and `App`. `AuthProvider` starts an in-memory auth store and restores the session via `/api/auth/me`. `AuthGate` implements protected/public views with hand-written URL hash rules; the project has no routing package. `App.jsx` selects Dashboard, Products, Inventory, Orders or Settings and wires forms, dialogs, navigation and notifications.

`client/src/services/api.ts` is the shared fetch client. It uses `credentials: 'include'`, serializes JSON, encodes query parameters, keeps calls within the configured API base, and returns typed `ApiError` failures for network/HTTP/parse issues. `client/src/services/business/` contains typed domain clients and response parsing. `business/store.ts` keeps separate resources for catalogue, inventory, movements, orders and dashboard, ignores stale reads via version counters, and refreshes relevant resources after successful mutations. `client/src/hooks/useProducts.js` subscribes using `useSyncExternalStore`; each authenticated workspace has its own in-memory cache. A 401 clears it and triggers auth restoration.

`pages/Products.jsx` wires catalogue filters and `ProductForm`; `pages/Inventory.jsx` displays alerts, quantities and `StockMovementHistory`; `pages/Orders.jsx` drives pagination/detail views; `pages/Dashboard.jsx` loads summary, recent orders, low-stock rows and revenue; `pages/Settings.jsx` displays account information and browser-local preferences. `OrderForm.jsx` sends only IDs/quantities. `OrderDetails.jsx` displays saved order-item snapshots and transition controls. Frontend validation improves feedback, but backend validation remains authoritative.

## Request walkthroughs

### Place an order

1. The user submits `client/src/components/forms/OrderForm.jsx`; client-side validation checks items and quantities.
2. The business store calls `createOrdersApi().create()` in `client/src/services/business/orders.ts`.
3. `client/src/services/api.ts` sends `POST /api/orders` as JSON with included credentials.
4. Express session middleware loads the session. `requireAuth` loads the user; Origin middleware checks the unsafe request; `orderRoutes.js` dispatches to `orderController.createOrder`.
5. The controller validates IDs/quantities, uses the owner from `req.user`, obtains authoritative prices, checks stock and persists order, snapshots, deductions and movements.
6. The API returns 201 and order data. The business store refetches relevant views; React rerenders from server data.

### Reload and sign out

On reload, the auth state is `checking`. The provider requests `/api/auth/me` with the session cookie; a valid response opens the workspace. A 401 presents login. On logout, the client posts `/api/auth/logout`; the server destroys the PostgreSQL session and clears the cookie, then the client clears auth state and disposes business data.

```mermaid
sequenceDiagram
  participant B as Browser
  participant R as React AuthProvider
  participant E as Express
  participant P as PostgreSQL
  B->>R: Reload
  R->>E: GET /api/auth/me with cookie
  E->>P: Read session and user
  P-->>E: User or no valid session
  E-->>R: 200 public user or 401
  R-->>B: Workspace or login view
```

## Security and error handling

SQL values are parameterized; dynamic sort identifiers and directions come from fixed allowlists. Request bodies/query keys are validated and unsupported fields rejected. Ownership is derived from the server session, not client input. Composite foreign keys enforce owner consistency for nested rows. Passwords are Argon2id hashes. Session cookies are HttpOnly and production cookies Secure. CORS allows the configured client origin with credentials; a separate exact-Origin check protects unsafe cookie-auth requests. CORS is a browser response policy, not authorization.

The centralized error handler returns a predictable JSON error envelope, maps known database constraints and outages, and hides unexpected SQL/stack details. Authentication and Google callback errors use generic safe responses and fixed redirects. Auth throttles are in process memory and therefore per instance. The database pool code does not visibly configure certificate-validated TLS; verify provider transport requirements in deployment. The public health endpoint reports database name/server time. The local schema enables RLS but shows no per-user RLS policy; server queries provide business ownership filtering. Live database roles/grants are not established by this repository review.

## Tests and current limitations

Backend tests use Node's built-in runner, actual Express HTTP routes, fixture sessions, mocked pool queries and mocked transaction clients. Auth tests use native Argon2; OIDC tests use local test keys/mocked provider calls. Transaction tests establish expected query order and rollback paths but are not evidence of live PostgreSQL concurrent behavior.

Frontend tests use Node's test runner for API/services/utilities. `typecheck`, Oxlint, the Vite render harness and Vite build cover typed code, lint, fixture-based component rendering and bundling. These do not prove browser behavior with a live database or real Google credentials.

The current application is a single Express service with one PostgreSQL pool configured for up to 10 connections per process. Product/inventory lists return full matching results; orders and movement history paginate. Rate limiting is process-local. No shared cache, load balancer, queue, monitoring stack or database replica is evidenced in this PERN application. A future scaling discussion should start with query measurements, connection budgets, list bounds/indexes, shared rate limiting and operational logs/metrics. Stock should remain authoritative in PostgreSQL. No idempotency key is implemented for retrying a write after an ambiguous network timeout; the client warns and expects the user to inspect refreshed state before repeating.

Other limitations: no role system, supplier or payment workflows, permanent product deletion, multi-currency conversion or cross-tab live updates. Google login requires manual identity schema/provider configuration. Deployed environment and actual database schema/grants remain unverified.

## Interview-ready questions

**Why PostgreSQL?** These entities have ownership and history relationships. Foreign keys and transactions support consistent order, item, stock and movement writes; `NUMERIC(12,2)` stores currency accurately.

**How is a product isolated to its owner?** `requireAuth` loads the current user, controller queries include that `user_id`, and composite foreign keys constrain related rows.

**When is inventory decremented?** At order placement. Completing an order does not deduct stock again.

**How does cancellation work?** Only a placed order can transition to cancelled; the handler restores line quantities and records cancellation movements in its database operation.

**How do past orders survive product edits?** `order_items` stores historical name, SKU, quantity and unit price.

**How does login survive refresh?** The browser sends the session cookie to `/api/auth/me`; Express reads server-side session state from PostgreSQL.

**Does the project use JWT or roles?** No JWT bearer auth or role-based permissions are implemented; it uses server-side sessions and owner-scoped access.

**Does CI deploy the app?** No. CI runs checks and builds container images; the workflow sets image pushing off.

**What would you improve?** Measure query latency and catalogue scale, add evidence-based indexes/bounds, share rate limits across instances, and add isolated real-PostgreSQL tests for persistence and concurrent operations.

This README is self-contained for learning the implemented PERN application. Source paths and function names make the evidence traceable when the repository is available; external provider, live database and hosting configuration cannot be inferred from source alone.
