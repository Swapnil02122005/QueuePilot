# QueuePilot

QueuePilot is a multi-tenant digital queue management platform for colleges, clinics, and service centers.

## Current implementation status

The workspace includes a React/Vite system-status screen and an Express API with organization-scoped authentication, service/counter/staff administration, and visitor/staff queue workflows. The API reports actual MongoDB readiness. The browser frontend is not yet a role-specific application, and Socket.IO updates, notifications, and analytics are not implemented.

### Feature checklist

| Area | Status | Verification |
| --- | --- | --- |
| API, frontend, lint, and TypeScript builds | Verification pending after auth update | The command results are not claimed until `npm test`, `npm run lint`, `npm run typecheck`, and `npm run build` are rerun with workspace permission. |
| Environment database selection | Verified | Unit tests confirm test mode selects only `queuepilot_test` and rejects `queuepilot_prod`. |
| MongoDB connectivity | Partially verified | A local API instance connected to Atlas and returned healthy status during manual verification. Jest does not exercise database persistence. |
| Authentication and organization-scoped API | Implemented; verification pending | bcrypt password hashing, JWT-cookie auth, role checks, organization filters, and duplicate-email checks are included. Shell verification was blocked after the changes. |
| Service, counter, staff, and queue APIs | Implemented; integration testing incomplete | REST routes and queue state transitions exist; tests focus on validation and API boundaries, not persisted concurrent operations. |
| Visitor, staff, and admin user interface | Incomplete | The frontend is a system-readiness page, not role-specific workflows. |
| Real-time updates, analytics, and notifications | Incomplete | Socket.IO, charts, and notification delivery are not implemented. |
| Public deployment | Partial | The Vercel URL serves the static frontend; its `/api/health` route returns 404 because no API deployment is connected. |
| CRUD API modules | Implemented; live DB integration pending | Service, counter, staff/user, organization, queue-token, and notification CRUD routes use Mongoose and organization/role checks. Automated tests currently verify validation and HTTP boundaries, not every live database mutation. |
| Frontend CRUD workspace | Implemented for API-backed modules | Login/registration and admin module forms/list/edit/deactivate flows are connected to Express APIs. Queue and organization screens remain incomplete. |

## Architecture

- `apps/web`: React, Vite, TypeScript, and Tailwind CSS.
- `apps/api`: Express, TypeScript, Zod, Mongoose, JWT, bcryptjs, and Supertest.
- API modules separate controllers, middleware, Mongoose models, routes, services, validators, and tests.
- The browser uses Vite's `/api` development proxy. API requests use an explicit configured CORS origin and HTTP-only session cookie.

```text
apps/
  api/
    src/
      config/
      controllers/
      database/
      middleware/
      models/
      routes/
      services/
      types/
      utils/
      validators/
      app.ts
      server.ts
    tests/
  web/
    src/
      App.tsx
      main.tsx
      index.css
```

## Setup

1. Copy `.env.example` to `apps/api/.env`. The API explicitly loads this file.
2. Set `MONGODB_URI` to a MongoDB URI whose database name is `queuepilot_dev`.
3. Set `TEST_MONGODB_URI` to a separate database named `queuepilot_test`. Test mode never falls back to the development URI.
4. Replace `JWT_SECRET` with a unique random value of at least 32 characters. For example, generate one locally with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.
5. Install dependencies using `npm ci`.
6. Start both applications with `npm run dev`.
7. Open `http://localhost:5173`; the status panel reports the API and database state returned by the health endpoint.

The API listens on port `4000` by default. `GET /api/health` returns `200` only when MongoDB is connected and `503` otherwise. It is intentionally possible to start the API without MongoDB credentials so the service reports its degraded state accurately.

## Environment variables

| Variable | Required for | Description |
| --- | --- | --- |
| `NODE_ENV` | No | `development`, `test`, or `production` |
| `API_PORT` | No | API listen port; defaults to `4000` |
| `CLIENT_URL` | No | Allowed browser origin; defaults to `http://localhost:5173` |
| `MONGODB_URI` | Database-backed routes | MongoDB Atlas connection string |
| `TEST_MONGODB_URI` | Automated tests using MongoDB | Separate MongoDB connection string targeting `queuepilot_test`; never use production data |
| `JWT_SECRET` | Authentication routes | Random signing key, minimum 32 characters |

Authentication endpoints return `503 AUTH_NOT_CONFIGURED` if `JWT_SECRET` is absent. Passwords and visitor join codes are bcrypt-hashed; session JWTs are set as HTTP-only, same-site cookies and are not included in JSON responses. Admin organization registration returns the new organization's public slug. Visitors register using that slug and the join code established during admin registration. Newly created staff accounts are required to change the administrator-supplied temporary password before using service, counter, or staff-management APIs.

### Authentication behavior

- Supported roles are `admin`, `staff`, and `visitor`.
- `POST /api/auth/register` creates an organization and its initial admin account.
- `POST /api/auth/register/visitor` creates a visitor account only when the organization slug and join code are valid.
- `POST /api/auth/login` authenticates by normalized email and password and sets an HTTP-only `queuepilot_session` cookie.
- `GET /api/auth/me` requires a valid session.
- `POST /api/auth/change-password` requires a valid session and the correct current password.
- `POST /api/auth/logout` clears the session cookie.
- Email addresses are globally unique; duplicate registration returns `409 EMAIL_ALREADY_EXISTS`.
- Invalid credentials return `401 INVALID_CREDENTIALS`.
- Missing or invalid session authentication returns `401 UNAUTHENTICATED`.
- Role authorization is enforced by middleware; unauthorized roles return `403 FORBIDDEN`.

## API endpoints currently implemented

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | API and MongoDB readiness |
| `POST` | `/api/auth/register` | Create an organization and its initial admin |
| `POST` | `/api/auth/register/visitor` | Register a visitor using organization slug and join code |
| `POST` | `/api/auth/login` | Authenticate and set the session cookie |
| `POST` | `/api/auth/logout` | Clear the session cookie |
| `GET` | `/api/auth/me` | Return the authenticated user's profile |
| `POST` | `/api/auth/change-password` | Change the authenticated user's password |
| `GET` | `/api/services` | List active services for the authenticated organization |
| `GET` | `/api/services/:serviceId` | Fetch a service by ID |
| `POST` | `/api/services` | Admin: create a service |
| `PATCH` | `/api/services/:serviceId` | Admin: update a service |
| `DELETE` | `/api/services/:serviceId` | Admin: disable a service |
| `GET` | `/api/counters` | Admin: list all active counters; staff: list assigned counters |
| `GET` | `/api/counters/:counterId` | Fetch an accessible counter by ID |
| `POST` | `/api/counters` | Admin: create a counter with organization-owned services/staff |
| `PATCH` | `/api/counters/:counterId` | Admin: update a counter and its assignments |
| `DELETE` | `/api/counters/:counterId` | Admin: disable a counter |
| `GET` | `/api/staff` | Admin: list organization staff |
| `POST` | `/api/staff` | Admin: create staff with a temporary password |
| `PATCH` | `/api/staff/:staffId/status` | Admin: activate/deactivate staff |
| `GET` | `/api/staff/:staffId` | Admin: fetch staff by ID |
| `GET` | `/api/users` | Admin: paginated organization users |
| `GET` | `/api/users/:userId` | Admin: fetch a user |
| `PATCH` | `/api/users/:userId` | Admin: update user name, role, or status |
| `DELETE` | `/api/users/:userId` | Admin: deactivate a user safely |
| `GET` | `/api/organizations/current` | Admin: fetch the current organization |
| `PATCH` | `/api/organizations/current` | Admin: update organization name or status |
| `GET` | `/api/notifications` | Authenticated: list accessible notifications |
| `POST` | `/api/notifications` | Admin: create a notification |
| `GET` | `/api/notifications/:notificationId` | Authenticated: fetch an accessible notification |
| `PATCH` | `/api/notifications/:notificationId` | Admin: update or mark a notification |
| `DELETE` | `/api/notifications/:notificationId` | Admin: deactivate a notification |
| `POST` | `/api/queue/tokens` | Visitor: join a service queue |
| `GET` | `/api/queue/tokens/active` | Visitor: list active tokens |
| `GET` | `/api/queue/tokens/history` | Visitor: list recent token history |
| `GET` | `/api/queue/tokens/:tokenId/position` | Visitor: get queue position and estimated wait |
| `POST` | `/api/queue/tokens/:tokenId/cancel` | Visitor: cancel a waiting token |
| `DELETE` | `/api/queue/tokens/:tokenId` | Visitor: cancel a waiting token |
| `PATCH` | `/api/queue/tokens/:tokenId` | Admin: update waiting-token priority or cancel it |
| `POST` | `/api/queue/tokens/:tokenId/requeue` | Admin: requeue a skipped token |
| `GET` | `/api/queue/counters/:counterId/waiting` | Assigned staff: list waiting visitors |
| `POST` | `/api/queue/counters/:counterId/next` | Assigned staff: call the next visitor |
| `POST` | `/api/queue/counters/:counterId/tokens/:tokenId/recall` | Assigned staff: recall a called visitor |
| `POST` | `/api/queue/counters/:counterId/tokens/:tokenId/start` | Assigned staff: start service |
| `POST` | `/api/queue/counters/:counterId/tokens/:tokenId/complete` | Assigned staff: complete service |
| `POST` | `/api/queue/counters/:counterId/tokens/:tokenId/skip` | Assigned staff: skip the current visitor |

## Development commands

- `npm run dev`: start API and frontend.
- `npm run build`: production-build both workspaces.
- `npm test`: run API tests.
- `npm run lint`: lint API, tests, and frontend sources.
- `npm run typecheck`: type-check API and frontend.

## Testing

The Jest/Supertest tests cover health responses, environment database selection, request validation, anonymous access rejection, logout cookie clearing, successful login boundaries, invalid credentials, and duplicate email registration. Live MongoDB authentication persistence is not claimed as verified. CRUD and concurrent queue operations still require broader integration coverage.

## Known limitations and next work

- The frontend is only a system-status screen; visitor, staff, and admin workflows need to be built and connected to the API.
- Socket.IO events, notifications, and analytics are not implemented.
- MongoDB-backed API workflows and queue concurrency need integration tests against the isolated `queuepilot_test` database.
- Live CRUD persistence, role-permission combinations, and cross-organization isolation need dedicated database integration tests.
- Queue number allocation and state transitions use database indexes and conditional updates, but multi-document operations are not wrapped in transactions.
- The public Vercel deployment is static only; deploy the API and configure the frontend/API origin before presenting it as an integrated application.
- `npm audit --omit=dev` reports no production dependency vulnerabilities. A full `npm audit` currently reports moderate advisories in transitive development/test dependencies (`glob` and `minimatch`).
- This workspace has no Git repository or remote configured. Initialize a repository and add a remote before relying on GitHub Actions or claiming GitHub readiness. The CI workflow is present at `.github/workflows/ci.yml`.

## AI ASSISTANCE AND CODE0 ACTIVITIES

Add 3–5 genuine Code0 activity records here. For each, document:

- Task performed.
- What Code0 helped with.
- AI suggestion.
- Independent verification performed.
- Final result.

No activity records are pre-filled; add them only after the corresponding work and verification occur.
