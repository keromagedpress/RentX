# RentX — Smart Rental Marketplace

RentX connects people who own products and equipment with people who want to rent them.
Renters browse, book and review items. Owners list items and manage requests, handovers and returns.
Administrators moderate the platform.

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS 4 · React Router 7 · TanStack Query —
Node.js · Express 5 · Zod · JWT (httpOnly cookie) — **Microsoft SQL Server** · Prisma ORM — Vitest · Supertest.

---

## 1. Quick start

### Windows: one click (no terminal)
1. Double-click **`INSTALL RentX.bat`** and click **Yes** when Windows asks for permission.
   It installs Node.js and SQL Server 2022 Express if they're missing, creates the database
   with demo data and adds a **RentX** shortcut to the Desktop and Start menu.
2. Double-click **RentX** on the Desktop. The site opens at http://localhost:4000.

The installer is `scripts/windows/setup.ps1`. It skips anything already installed, uses an existing
SQL Server instance (Windows sign-in) when there is one, and only loads demo data into an empty
database. See `START-HERE.txt`.

### Manual setup (any OS)

### Prerequisites
* Node.js 20+ and npm 10+
* **Microsoft SQL Server 2019+** running locally, e.g. with Docker:
  ```bash
  docker run -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='YourStrong!Passw0rd' -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
  ```

### Setup
```bash
npm install
```
```bash
cp server/.env.example server/.env      # then edit DATABASE_URL and JWT_SECRET
```
```bash
npm run db:deploy                        # create the schema in SQL Server
```
```bash
npm run db:seed                          # demo data (wipes RentX tables!)
```
```bash
npm run dev                              # API on :4000, web app on http://localhost:5173
```

### Demo accounts
| Role | Email | Password |
|---|---|---|
| Renter | `ali@rentx.app`, `nour@rentx.app`, `youssef@rentx.app` | `Password123` |
| Owner | `sara@rentx.app`, `omar@rentx.app`, `lina@rentx.app` | `Password123` |
| Admin | `admin@rentx.app` | `Admin@12345` |

The admin account is created **only** by the seed (`SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD`);
public registration can never create one.

---

## 2. Project structure

```
rentx/
├── database/            ← ALL database code (see database/README.md)
│   ├── prisma/          schema.prisma + T-SQL migrations
│   ├── sql/             standalone schema.sql for SSMS + inspection queries
│   └── seed/            demo data + product images
├── server/              ← Express REST API
│   ├── src/
│   │   ├── config/        environment validation
│   │   ├── domain/        enums / value sets (mirrors the DB CHECK constraints)
│   │   ├── lib/           prisma client, JWT, password hashing, errors, dates
│   │   ├── middleware/    auth + roles, Zod validation, uploads, error handler
│   │   ├── validators/    Zod schemas per module
│   │   ├── repositories/  data access — the only code that talks to SQL Server
│   │   ├── services/      business rules: pricing, availability, state machines…
│   │   ├── controllers/   HTTP ↔ service
│   │   ├── routes/        REST endpoints
│   │   └── utils/         state machines (diagrams 07–09), serialisation
│   └── tests/           integration tests against a real SQL Server test database
└── client/              ← React SPA
    └── src/
        ├── api/           React Query hooks per module (api-client layer)
        ├── hooks/         auth context
        ├── components/    ui/ (design system), layout/, product/
        └── pages/         public pages, dashboard/, owner/, admin/
```

The layering follows the package diagram (14):
`routes → middleware → controllers → validators → services → repositories (Prisma) → SQL Server`.

---

## 3. How the requirements are met

| Requirement / business rule | Where |
|---|---|
| Roles RENTER / OWNER / ADMIN; no public admin sign-up (rules 1, 2) | `validators/auth.schema.ts`, `services/auth.service.ts` |
| Access check: token → role → ownership → Zod input (activity diagram 11) | `middleware/auth.ts`, services, `middleware/validate.ts` |
| Owners manage only their listings; renters see only their bookings (3, 4, 5) | `product.service.ts`, `booking.service.ts` |
| Renter cannot book own product (6); valid dates (7) | `booking.service.ts` |
| No overlapping confirmed bookings, checked on the server inside a locked transaction (8, 9) | `booking.service.ts`, `product.repository.ts` (`UPDLOCK, ROWLOCK`) |
| Server-side price calculation; historical price snapshot (10, 11) | `pricing.service.ts`, `bookings.price_per_period` |
| Reviews only after a completed rental, once (12) | `review.service.ts`, unique `reviews.rental_id` |
| Admin-only functions (13) | `routes/index.ts` (`/api/admin/*`) |
| Defined status transitions (14) | `utils/state-machine.ts` |
| History preserved (15) | soft-delete listings; `NO ACTION` foreign keys |
| Secure uploads | `middleware/upload.ts`: MIME allow-list, magic-byte check, 5 MB limit, random names |
| Password hashing | bcrypt (12 rounds) |

**Booking workflow (diagram 06):** request (PENDING) → owner accepts (CONFIRMED + rental SCHEDULED;
overlapping pending requests are declined automatically) → handover (ACTIVE) → return (RETURN_PENDING)
→ inspection (rental + booking COMPLETED) → review. Every step notifies the other party.

**Cancellation (diagrams 20 / 24):** a renter can cancel while PENDING, or while CONFIRMED before
handover. After that the API returns 409.

---

## 4. Testing

```bash
npm test                 # server + client
```
```bash
npm test -w server       # 31 integration tests against SQL Server (TEST_DATABASE_URL)
```
```bash
npm test -w client       # component + helper tests (jsdom)
```

The server suite migrates a separate `rentx_test` database and covers: authentication and
hashing, admin sign-up refusal, suspension, booking validation, own-product refusal, overlap
prevention, **concurrent accepts (exactly one wins)**, price snapshots, privacy, cancellation
rules, the full rental lifecycle, review eligibility and duplicates, upload validation,
search/filter/pagination, soft delete, moderation and admin authorisation.

---

## 5. Production build

```bash
npm run build
```
```bash
NODE_ENV=production npm start     # Express serves the API and the built React app
```

Set a long random `JWT_SECRET`, use a trusted TLS certificate for SQL Server (remove
`trustServerCertificate=true`), and run `npm run db:deploy` (never `db:reset`) when deploying.

---

## 6. API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/session`, `GET /api/auth/me`, `PATCH /api/users/me`, `PATCH /api/users/me/password` |
| Catalogue | `GET /api/categories`, `GET /api/products` (`q, category, minPrice, maxPrice, period, sort, page`), `GET /api/products/featured`, `GET /api/products/:id`, `GET /api/products/:id/reviews`, `GET /api/products/:id/quote` |
| Listings (owner) | `GET /api/products/mine`, `POST /api/products`, `PUT /api/products/:id`, `PATCH /api/products/:id/status`, `DELETE /api/products/:id`, `POST /api/products/:id/images`, `PUT /api/products/:id/images/order`, `DELETE /api/products/:id/images/:imageId` |
| Bookings | `POST /api/bookings`, `GET /api/bookings/mine`, `GET /api/bookings/incoming`, `GET /api/bookings/:id`, `PATCH /api/bookings/:id/accept · reject · cancel` |
| Rentals | `GET /api/rentals?as=owner\|renter`, `POST /api/rentals/:id/handover · return · complete` |
| Other | `POST /api/reviews`, `/api/wishlist`, `/api/notifications`, `POST /api/reports`, `/api/dashboard/owner · renter` |
| Admin | `/api/admin/stats`, `/users`, `/products/:id/suspend · restore`, `/categories`, `/reports` |

Errors always have the shape `{ "error": { "code", "message", "details?" } }`.
