# Design Document

## Overview

SurplusLink is a real-time perishable food rescue platform with three isolated portals (DONOR, SHELTER, DRIVER) plus public landing, login, and signup pages.

- **Frontend:** React 19 + Vite 8 (JavaScript, ES modules), a custom History API router, Leaflet maps, Socket.IO client, and a PWA shell. Styling follows the Neo-Brutalist system in the steering files.
- **Backend:** Node.js + Express 5 (CommonJS, port 5001), MongoDB with Mongoose 9, Socket.IO server, JWT + bcryptjs, `google-auth-library`.
- **Geo:** OSRM for road routing, Nominatim for geocoding, OpenStreetMap tiles.

Key decisions:

- **Pure thermal core.** `thermalService.js` has no Express or Mongoose imports. It takes the current time as an argument, so it is deterministic and property-testable.
- **Atomic claims.** A claim is a single conditional `findOneAndUpdate` on the batch. The filter holds every rule (enough trays, eligible status, anti-stranding), so concurrent requests cannot oversell.
- **Fail safe on routing.** `mapService.js` can fall back to a straight-line Haversine estimate for map display only. Safety decisions require an OSRM result. If OSRM is unreachable, the claim is rejected with a retryable error (Requirement 7.5).
- **One safety path.** Request handlers and the background worker call the same `thermalService` and `claimService` functions.
- **Server clock only.** All time comparisons use the server clock (Requirement 14.8).
- **Route alias.** Requirements name each Role Dashboard `/donor`, `/shelter`, `/driver`. The router treats these as aliases that redirect to `/{role}/dashboard`.

## Architecture

```mermaid
flowchart LR
  subgraph Client[React + Vite PWA]
    ROUTER[History API router and guards]
    PAGES[Pages and portals]
    MAP[RealMap Leaflet]
    SOCKC[Socket.IO client]
  end
  subgraph Server[Express 5 on port 5001]
    AUTH[JWT and role middleware]
    ROUTES[Routes and controllers]
    SVC[claimService, thermalService, mapService, impactService]
    WORKER[Safety worker]
    SOCKS[Socket.IO server]
  end
  PAGES -->|REST| AUTH --> ROUTES --> SVC
  SOCKC <-->|events| SOCKS
  SVC --> DB[(MongoDB)]
  WORKER --> SVC
  SVC --> SOCKS
  SVC -->|route| OSRM[OSRM]
  PAGES -->|geocode| NOM[Nominatim]
```

## Frontend Design

### Design tokens

| Token | Value |
|---|---|
| `--canvas` | `#F4EFE2` |
| `--card` | `#FFFFFF` |
| `--ink` | `#0F172A` |
| `--gold` | `#EFC86B` |
| `--steel` | `#8EAEC9` |
| `--live` | `#2A9D8F` |
| `--urgent` | `#E05A47` |
| `--warn` | `#F4A261` |
| `--border` | `3px solid var(--ink)` (2px for dense tables) |
| `--shadow` | `4px 4px 0 var(--ink)` (no blur) |

Buttons, cards, badges, and pills use bold rounded corners. Hover moves the element by `-1px, -1px` and enlarges the shadow. Active moves it by `+3px, +3px` and removes the shadow. Headings, wordmark, and labels use Space Grotesk, bold, uppercase.

Risk badge colors: SAFE teal `--live`, WARNING amber `--warn`, CRITICAL coral `--urgent`, EXPIRED charcoal `--ink` with white text. Every badge also carries its text label so color is never the only signal.

### Landing page (`/landing` and `/`)

1. **Navbar.** Full-width cream bar with a dark bottom border.
   - Left: dark rounded-square badge with a white heart-shield icon, then the uppercase wordmark SurplusLink.
   - Center: text links "How It Works", "Impact", "About", which scroll to sections.
   - Right: gold "Install App" button with a Download icon, white "Log In" button, and solid `--ink` "Sign Up" button with white text. All have thick borders and hard shadows.
2. **Hero, two columns on cream.**
   - Left column, top to bottom:
     - White pill badge with a dark border, hard shadow, a coral dot, and the micro-label "REAL-TIME THERMAL FOOD RESCUE".
     - Oversized tight uppercase display headline on four stacked lines, left-aligned.
     - Two-line description of rescuing surplus before microbial cutoff windows expire.
     - Button row: solid dark "Post Surplus →" and white outlined "How It Works".
     - Thin dark divider.
     - Three-column KPI row: Meals Rescued, Food Diverted, Successful Rescues. Each shows a large bold value over a small muted caption.
   - KPI values come from `GET /api/impact/global`. While loading or when the API is unreachable, each value shows an em-dash fallback and the caption "Offline: live numbers unavailable".
   - Right column: large rounded card with a thick border and a heavy solid black bottom-right shadow.
     - A tilted white sticker pinned to the top-right edge with three lines: "FRESH FOOD / FAST ROUTES / SAFE HANDOFF".
     - An inline SVG grid-map: square gridlines, light neutral city blocks, a curved `--steel` waterfront on the right edge, a dashed white road lane, a dark dashed route line from a navy pickup pin (tooltip "Kitchen / Venue") to a white outlined drop-off pin (tooltip "Shelter"), and a small van icon mid-route.
     - A bottom inset pill with a teal live dot and "Active Network: N Shelters Ready" on the left, and a dark "Live Demo →" button on the right. N comes from the global impact API, with a fallback of "—".
3. **Below the fold.** Four sections in the same style:
   - "How It Works" with four steps: thermal decay, fractional claims, OSRM safety routing, verified handover.
   - Thermal category cards for Dairy, High-Moisture Curries, and Baked Goods, each showing its decay profile in a small inline curve.
   - Live impact summary using the global impact API.
   - About.

### Authenticated platform shell

```
┌──────────────┬───────────────────────────────────────────────┐
│  Sidebar     │ Status bar (white, dark bottom border)         │
│  (dark,      │  ● Backend API: Connected (Node + Express +    │
│  role-aware, │    MongoDB) · Port 5001      AUTHENTICATED: [Name (ROLE)] │
│  collapsible)├───────────────────────────────────────────────┤
│              │ Main content on cream                          │
│              │                              [PWAInstallBanner]│
└──────────────┴───────────────────────────────────────────────┘
```

- **Layout.** A flex container on a cream background. The sidebar is fixed on desktop and a drawer on mobile, opened by a hamburger button.
- **Status bar.** Left: pulsing dot (teal when the Socket.IO connection and `/api/health` succeed, amber while connecting), the text "Backend API: Connected (Node + Express + MongoDB)", a separator dot, and "Port 5001". Right: muted uppercase "AUTHENTICATED:" and a dark badge "{user.name} ({ROLE})". The shell has no role-switching control.
- **Mobile header.** Dark bar with a Menu icon button, the uppercase wordmark, and a square colored initial avatar that navigates to `/{role}/profile`.
- **PWAInstallBanner.** Floating at the bottom. It appears when `beforeinstallprompt` fires and is hidden once the app is installed or `display-mode: standalone` matches.

### Routing

The router is a small module (`src/services/router.js`) that wraps `window.history.pushState` and listens to `popstate`. The route guard is a pure function so it can be property-tested:

```js
resolveRoute(pathname, user) // -> { path, redirected }
```

Rules, in order:

1. Unknown public paths render the landing page; `/` is an alias for `/landing`.
2. `/login` or `/signup` with a user redirects to `/{role}/dashboard`.
3. A path under `/donor`, `/shelter`, or `/driver` with no user redirects to `/login`.
4. A path under another role's prefix redirects to the user's own `/{role}/dashboard`.
5. `/{role}` alone redirects to `/{role}/dashboard`.
6. An unknown path under the user's own prefix redirects to the user's dashboard.

`active_tracking_donation` is stored in `sessionStorage` so `/donor/tracking` and `/shelter/tracking` survive a refresh. Sign-out clears it.

| Portal | Routes |
|---|---|
| Public | `/landing`, `/`, `/login`, `/signup` |
| DONOR | `/donor/dashboard`, `/donor/donations`, `/donor/map`, `/donor/create`, `/donor/matching`, `/donor/donation-details`, `/donor/tracking`, `/donor/impact`, `/donor/profile` |
| SHELTER | `/shelter/dashboard`, `/shelter/map`, `/shelter/available`, `/shelter/accepted`, `/shelter/capacity`, `/shelter/tracking`, `/shelter/impact`, `/shelter/profile` |
| DRIVER | `/driver/dashboard`, `/driver/map`, `/driver/requests`, `/driver/rescue`, `/driver/route`, `/driver/history`, `/driver/profile` |

### Shared UI components

All cards, tables, modals, inputs, map containers, and badges use the 2px-3px dark border, hard shadow, and Space Grotesk headers.

- **RealMap** (Leaflet + React-Leaflet, `src/components/ui/RealMap.jsx`). OpenStreetMap tiles; distinct pins for kitchens, shelters, and drivers; OSRM route polylines; a pulsing green "Locate Me" marker with an accuracy ring from the geolocation `accuracy` value; auto-fit bounds over all visible markers and the route. If geolocation is denied, it shows the reason and lets the driver click the map to set a manual position (Requirement 11.4).
- **ThermalCurveWidget.** A compact inline SVG with no chart library. It plots remaining safety (y) against minutes since removal (x) from `curvePoints`. A vertical line marks current elapsed exposure, a second marker shows predicted arrival (elapsed + buffers + ETA), and the curve ends at the Safety Cutoff. Marker color follows the Risk State.
- **FractionalClaimPanel.** A tray slider with step equal to the Minimum Claim Unit, quick-pick chips (min unit, half, all remaining), and live remaining trays from socket updates. It shows an anti-stranding hint when the chosen amount would leave a remainder below the threshold, with "Adjust" and "Take remaining" actions. It shows an ETA-versus-cutoff pill: green "SAFE +N min margin", amber "TIGHT +N min", or red "BLOCKED −N min". The pill uses the server's pre-check endpoint (`POST /api/claims/preview`) so the UI never decides safety on its own.
- **RiskBadge, StatusDot, StatCard, DataTable, Modal** as plain styled primitives in `components/ui`.

## Components and Interfaces

The frontend components and routes are described above. The backend components are the Express routes and controllers, the services, the safety worker, and the Socket.IO server. The REST contract is in the API Contract section, and the event contract is in Real-Time Events.

`backend/src/{server.js, models/, routes/, controllers/, services/, middleware/, workers/}` as in the structure steering file. Controllers stay thin. Rules live in services.

## Data Models

Mongoose schemas:

**User**

| Field | Notes |
|---|---|
| `name`, `email` (unique, lowercase), `passwordHash`, `googleId` | `passwordHash` absent for Google-only users |
| `role` | `DONOR`, `SHELTER`, `DRIVER`; immutable after creation |
| `phone`, `vehicle` | `vehicle` only for DRIVER |
| `location` | GeoJSON Point plus `address`; `2dsphere` index |
| `shelterCapacity` | `{ currentMeals, maxMeals, storageMax }` for SHELTER |

**SurplusBatch** (collection `donations`)

| Field | Notes |
|---|---|
| `donorId` | ref User |
| `foodType` | display name |
| `foodClass` | `DAIRY`, `HIGH_MOISTURE_CURRY`, `BAKED_GOODS` |
| `category` | `Veg`, `Non-Veg`, `Bakery` |
| `totalQuantity`, `remainingQuantity`, `unit` | portions; `totalQuantity` is divisible by `trayCount` |
| `trayCount`, `remainingTrays`, `reservedTrays` | `remainingTrays + reservedTrays = trayCount` |
| `minClaimQuantity` | minimum claim in trays (Minimum Claim Unit) |
| `strandedTrays`, `wastedTrays` | recorded at expiry or quarantine |
| `removedFromHoldingAt`, `initialTempC`, `ambientTempC` | thermal inputs |
| `exposureReadings[]` | append-only `{ tempC, at, by, stage }` |
| `safeCutoffAt` | recomputed on reading or ambient update |
| `thermalCurveProfile` | snapshot of the class parameters used at posting |
| `status` | `POSTED`, `PARTIALLY_CLAIMED`, `FULLY_CLAIMED`, `EXPIRED`, `QUARANTINED`, `DELIVERED` |
| `pickupLocation` | GeoJSON Point plus `address` |
| `matchedShelters[]` | shelter ids chosen at matching |
| `notes`, `version` | `version` uses Mongoose optimistic concurrency |

Indexes: `{ status, safeCutoffAt }`, `{ donorId, createdAt }`, and `2dsphere` on `pickupLocation`.

**FractionalClaim**

| Field | Notes |
|---|---|
| `batchId`, `driverId` (null while REQUESTED), `shelterId` | refs |
| `claimedQuantity`, `claimedTrays` | portions and trays |
| `idempotencyKey` | unique with `createdBy` |
| `pickupLocationSnapshot`, `shelterLocationSnapshot` | copied at creation |
| `estimatedRoadDistanceKm`, `estimatedEtaMinutes`, `predictedExposureMinutes`, `safetyMarginMinutes`, `tightMargin` | stored from the transit check (Requirement 7.9) |
| `status` | `REQUESTED`, `RESERVED`, `PICKED_UP`, `ON_THE_WAY`, `DELIVERED`, `REJECTED`, `CANCELLED`, `EXPIRED`, `EXPIRED_BLOCKED`, `QUARANTINED` |
| `pickedUpAt`, `pickupTempC`, `deliveredAt`, `handoverTempC` | milestone data |
| `exposureLogs[]` | append-only `{ stage, tempC, at }` |
| `requestExpiresAt` | timeout for REQUESTED claims |

`EXPIRED_BLOCKED` is used when the dispatch check fails at pickup (Requirement 7.7). `EXPIRED` is used when a REQUESTED claim times out (Requirement 5.11). `QUARANTINED` is used for safety lockouts (Requirement 9.3). `REQUESTED` and `REJECTED` support shelter-initiated claims and delivery refusal.

**AuditLog**: `{ entityType, entityId, actorId, from, to, at }`. Written in the same unit of work as each status change.

## Backend Services

### ThermalService (`backend/src/services/thermalService.js`)

The model combines a class-specific Q10 exponential rate with Newtonian temperature relaxation from `initialTempC` toward `ambientTempC`.

**Temperature trajectory.** With elapsed minutes `t` since removal:

```
T(t) = ambient + (initial − ambient) · e^(−t / τ)        τ = 45 min (configurable)
```

**Rate of safety consumption** per minute, with `Te = clamp(T, 0, 120)`:

```
rate(T) = zone(T) · (1 / S20) · Q10^((Te − 20) / 10)
zone(T) = 1 if 5 ≤ T ≤ 60 (danger zone), otherwise outsideFactor
```

**Consumed safety** `D(t) = ∫₀ᵗ rate(T(s)) ds`, computed by trapezoid rule at a fixed 1-minute step. Food is safe while `D < 1`.

| Class | `S20` (safe min at 20 °C in danger zone) | `Q10` | `outsideFactor` |
|---|---|---|---|
| DAIRY | 90 | 3.0 | 0.15 |
| HIGH_MOISTURE_CURRY | 150 | 2.5 | 0.05 |
| BAKED_GOODS | 360 | 2.0 | 0.20 |

Values are illustrative reference data held in `config/thermalProfiles.js`, not clinical guidance. A temperature below 0 °C uses the rate at 0 °C. Under this clamp, DAIRY's rate is at least that of the other classes at every temperature, so dairy never outlasts the others (Requirement 4.3). The curry's small `outsideFactor` makes its consumption jump sharply when food crosses into the danger zone (Requirement 4.5). Because `Q10^(ΔT/10)` is exponential, a higher ambient temperature shortens the window by more than a linear scaling (Requirement 4.4). Baked goods have the largest `S20` and smallest `Q10`, so their window shrinks most slowly (Requirement 4.6).

**Exposure readings.** A measured temperature at time `tr` restarts the trajectory from `max(Tmeasured, T(tr))` toward ambient, carrying `D(tr)` forward. A reading that is cooler than the model therefore never extends the window (Requirement 8.7), and readings are append-only.

**Exports:**

```js
computeThermalStatus(batch, now) // -> { remainingSafeMinutes, safeWindowMinutes, elapsedMinutes,
                                 //      riskLevel, safeCutoffAt, curvePoints[] }
evaluateTransitSafety(batch, etaMinutes, bufferMinutes, now)
  // bufferMinutes = { pickup, dropoff }
  // -> { safe, tight, predictedExposureMinutes, marginMinutes, shortfallMinutes }
classifyRisk(remainingMinutes, safeWindowMinutes, thresholds) // SAFE | WARNING | CRITICAL | EXPIRED
```

- `safeWindowMinutes` is found by stepping the projection forward (ambient stays constant) until `D ≥ 1`, capped at 48 hours.
- `remainingSafeMinutes = safeWindowMinutes − elapsedMinutes`, floored for display only.
- `curvePoints` are `{ minute, remainingFraction }` sampled from 0 to the Safe Window, with `remainingFraction = 1 − D`.
- Risk: `EXPIRED` when remaining ≤ 0; otherwise `CRITICAL` when remaining ≤ 20% of the Safe Window, `WARNING` when ≤ 50%, else `SAFE`. Thresholds are configurable.
- `evaluateTransitSafety`: `predictedExposureMinutes = elapsed + pickupBuffer + eta + dropoffBuffer`. `safe` is `predicted < safeWindowMinutes`. `shortfallMinutes = max(0, predicted − safeWindow)`. `tight` is true when `safe` and the margin is below the configurable warning margin.

### MapService (`backend/src/services/mapService.js`)

- `getRoute(from, to)` calls the OSRM public API and returns `{ distanceKm, durationMinutes, polyline, source: 'osrm' }`.
- On network failure it can return a Haversine estimate with `source: 'haversine'` for map drawing only.
- `claimService` and `evaluateTransitSafety` callers accept only `source: 'osrm'`; otherwise they reject with `ROUTING_UNAVAILABLE` (Requirement 7.5).
- `geocode(query)` calls Nominatim with a User-Agent header and a short in-memory cache and rate limit.
- The OSRM base URL and Nominatim URL come from environment variables.

### Atomic claim strategy (`claimService.js`)

Reserve `n` trays (`q = n × portionsPerTray`):

1. Validate input, idempotency key, role, shelter capacity, and `n` as a positive multiple of `minClaimQuantity`, unless `n` equals the whole remainder.
2. Fetch routes with `mapService`, then run `evaluateTransitSafety`. Reject on shortfall or routing failure.
3. Run one conditional update:

```js
Batch.findOneAndUpdate(
  {
    _id: batchId,
    status: { $in: ['POSTED', 'PARTIALLY_CLAIMED'] },
    safeCutoffAt: { $gt: now },
    remainingTrays: { $gte: n },
    $or: [
      { remainingTrays: n },                                  // takes everything
      { $expr: { $gte: [{ $subtract: ['$remainingTrays', n] }, '$minClaimQuantity'] } } // anti-stranding
    ]
  },
  [ { $set: {
      remainingTrays: { $subtract: ['$remainingTrays', n] },
      reservedTrays: { $add: ['$reservedTrays', n] },
      remainingQuantity: { $subtract: ['$remainingQuantity', q] }
  } }, { $set: { status: { $cond: [{ $eq: ['$remainingTrays', 0] }, 'FULLY_CLAIMED', 'PARTIALLY_CLAIMED'] } } } ],
  { new: true }
)
```

4. If the update matches nothing, re-read the batch to return the precise reason (insufficient volume, anti-stranding, unavailable, cutoff passed).
5. Insert the claim. When a replica set is available, steps 3 to 5 and the audit write run inside a transaction. Otherwise a failed insert triggers a compensating conditional `$inc` that restores the trays, and the failure is logged.
6. Release (cancel, reject, expire, blocked) uses the inverse conditional update and recomputes the status from volumes.
7. Idempotency: a unique index on `(createdBy, idempotencyKey)` returns the existing claim on a duplicate.

Anti-stranding rejection returns `ANTI_STRANDING` with the amounts needed to adjust or to absorb the remainder (Requirement 6.1, 6.2).

### Claim state machine

```mermaid
stateDiagram-v2
  [*] --> REQUESTED: shelter claim
  [*] --> RESERVED: driver claim
  REQUESTED --> RESERVED: driver accepts
  REQUESTED --> EXPIRED: timeout
  REQUESTED --> CANCELLED
  RESERVED --> PICKED_UP: pickup temp ok
  RESERVED --> EXPIRED_BLOCKED: dispatch check fails
  RESERVED --> CANCELLED
  PICKED_UP --> ON_THE_WAY
  ON_THE_WAY --> DELIVERED: handover temp ok
  DELIVERED --> REJECTED: shelter rejects
  RESERVED --> QUARANTINED
  PICKED_UP --> QUARANTINED
  ON_THE_WAY --> QUARANTINED
```

A rejected delivery is modeled as `REJECTED` and the shelter decision is recorded before the claim counts toward impact. Delivery counts as rescued only after the shelter accepts (Requirement 10.8).

### Background safety worker (`workers/safetyMonitor.js`)

- Runs every 60 seconds or less, using `setInterval` and a guard so runs never overlap.
- For each batch in `POSTED`, `PARTIALLY_CLAIMED`, `FULLY_CLAIMED`: recompute thermal status.
  - Remaining ≤ 0 with active claims: set the batch and its RESERVED, PICKED_UP, ON_THE_WAY claims to `QUARANTINED`, record `wastedTrays`, emit `batch:quarantined`.
  - Remaining ≤ 0 with no active claims: set `EXPIRED`, record `strandedTrays` for the remainder.
  - Risk state changed: emit `batch:updated`. Entering CRITICAL with remaining trays emits `alert:cutoff_risk`.
- Expires REQUESTED claims past `requestExpiresAt` and restores their trays.
- A failure in one batch is logged and does not stop the loop. Quarantine is never lifted automatically.

### Impact service

Aggregates over claims accepted by shelters: rescued meals = sum of `claimedQuantity`; diverted kg = meals × `KG_PER_MEAL`; prevented CO2 = kg × `CO2_PER_KG`. Also counts delivered batches, expired or quarantined batches, and prevented unsafe handoffs (counter incremented on blocked transit or temperature checks). Quarantined, rejected, cancelled, and expired claims never count.

## API Contract

All routes are under `/api`, JSON, with `Authorization: Bearer <JWT>` except where noted. Errors use `{ code, message, fields? }`.

| Route | Role | Purpose | Requirements |
|---|---|---|---|
| `POST /auth/register` | public | Email signup with role | 1.1, 1.5, 1.7 |
| `POST /auth/login` | public | Email login, returns JWT | 1.2, 1.6 |
| `POST /auth/google` | public | Google ID token login or signup (role required for new users) | 1.3, 1.4 |
| `GET /auth/me` | any | Current user | 1.9 |
| `POST /donations` | DONOR | Post a batch | 3.1-3.10 |
| `GET /donations` | DONOR | Own batches; others use feed endpoints | 3.12 |
| `GET /donations/:id` | owner or claimant | Detail with claims and history | 14.2 |
| `GET /donations/:id/thermal` | any role with access | Remaining window, risk, cutoff, curve points | 4.2, 4.9 |
| `POST /donations/:id/cancel` | DONOR | Cancel a batch | 3.11 |
| `POST /claims/preview` | SHELTER, DRIVER | Dry-run transit and volume check | 7.2-7.4 |
| `POST /claims` | SHELTER, DRIVER | Reserve trays (`Idempotency-Key` header) | 5.1, 5.2, 5.4-5.12, 6.1, 6.2 |
| `POST /claims/:id/accept` | DRIVER | Accept a REQUESTED claim | 5.3 |
| `POST /claims/:id/pickup` | DRIVER | Milestone with pickup temperature | 7.6, 7.7, 8.1, 8.5, 8.6 |
| `POST /claims/:id/in-transit` | DRIVER | Start transit | 8.2 |
| `POST /claims/:id/deliver` | DRIVER | Handover temperature | 8.3, 8.5, 8.6 |
| `POST /claims/:id/respond` | SHELTER | Accept or reject delivery | 8.8, 10.8, 10.9 |
| `POST /claims/:id/cancel` | claim owner | Cancel or abandon | 5.10, 11.8 |
| `GET /matching/shelters?batchId=` | DONOR | Rank nearby shelters by need, distance, urgency | 10.7 |
| `POST /matching/confirm` | DONOR | Save `matchedShelters` and notify them | 10.7 |
| `GET /shelters/feed` | SHELTER | Eligible batches, ranked | 10.6, 10.7 |
| `PUT /shelters/capacity` | SHELTER | Meal and storage capacity | 10.1, 10.2 |
| `PUT /shelters/location` | SHELTER | Save location from search or map click | 10.4, 10.5 |
| `GET /shelters/accepted` | SHELTER | Accepted and in-progress deliveries | 10.8 |
| `GET /drivers/requests` | DRIVER | Open claim requests and claimable batches | 11.1 |
| `GET /drivers/active` | DRIVER | Active rescues with routes | 11.2 |
| `GET /drivers/history` | DRIVER | Completed rescues | 12.5 |
| `POST /drivers/location` | DRIVER | GPS update during ON_THE_WAY | 11.5, 11.7 |
| `GET /map/route` | any | OSRM route for two points | 7.1, 11.2 |
| `GET /map/geocode` | any | Nominatim search | 10.3 |
| `GET /impact/global` | public | Landing metrics | 12.6 |
| `GET /impact/me` | any | Portal metrics | 12.5 |
| `GET /health` | public | Status for the shell status bar | |

## Real-Time Events

The Socket.IO handshake carries the JWT. A bad token is refused. Each socket joins `user:{id}` and `role:{ROLE}`. It also joins `batch:{id}` rooms for batches it owns or has claims on.

| Event | Emitted to | Payload |
|---|---|---|
| `batch:created` | `role:SHELTER`, `role:DRIVER`, matched shelters | batch summary |
| `batch:updated` | `batch:{id}`, `role:SHELTER`, `role:DRIVER` | status, remaining trays, risk, remaining minutes |
| `batch:quarantined` | donor, claim shelters and drivers | batch id, reason, affected claim ids |
| `claim:reserved` | donor, shelter, driver | claim |
| `claim:updated` | donor, shelter, driver | claim id, status, milestone data |
| `driver:location` | donor and shelter of the claim | claim id, coordinates, ETA minutes |
| `alert:cutoff_risk` | donor, claim shelters and drivers | batch id, risk, remaining minutes |

The client reconnects automatically and re-fetches the current lists after a reconnect (Requirement 11.9). A location update is accepted only from the claim's assigned driver.

## Error Handling

- Validation errors are 400 with field messages; 401 for missing or expired tokens; 403 for wrong role or ownership; 404 for missing entities; 409 for volume conflicts and illegal transitions; 422 for safety rejections (`CUTOFF_EXCEEDED` with shortfall, `ANTI_STRANDING`, `QUARANTINED`, `CAPACITY_EXCEEDED`); 503 `ROUTING_UNAVAILABLE` with retry guidance.
- Login failures use one generic message. Signup collisions do not reveal the existing role.
- Persistence failures leave volumes and statuses unchanged (transaction or compensating update) and return 500.
- Secrets (`JWT_SECRET`, `MONGO_URI`, `GOOGLE_CLIENT_ID`, `PORT`, OSRM and Nominatim URLs) come from environment variables and never appear in responses or logs.
- When no MongoDB is reachable, the server starts an in-memory MongoDB and logs a notice.
- Offline client: the service worker serves the cached shell. The UI shows an offline indicator and disables claim, pickup, transit, and delivery actions until connectivity returns.

## Testing Strategy

- **Property-based tests** use `fast-check` with Vitest, at least 100 runs per property. Each is tagged `Feature: surplus-food-redistribution, Property N: <title>`.
- **Example tests** cover the auth matrix, claim creation paths, milestone flows with temperature checks, shelter accept and reject, abandon and cancel, impact counters, and error codes.
- **Edge-case tests** cover duplicate signup, generic login error, expired token, future removal time, already expired batch, OSRM outage, late confirmation timestamp, geolocation denial, and not-found.
- **Integration tests** use supertest with `mongodb-memory-server` (replica set mode) for concurrent claim stress, rollback on injected failure, persistence across restart, Google auth with a mocked verifier, OSRM and Nominatim with mocked HTTP, Socket.IO delivery with a socket client, and worker behavior with a fake clock.
- **UI tests** use React Testing Library for landing KPIs and fallback, shell status bar, install banner visibility, offline disabling, claim panel hints and pill, and map fallback. No property tests for rendering.
- **Smoke tests** check that a curve exists for each class, the service worker and manifest are registered, the worker interval is at most 60 seconds, and secrets are read from the environment.

## Correctness Properties

*A property is a characteristic that should hold across all valid executions. Properties link the requirements to automated tests.*

### Property 1: Dairy never outlasts other classes

*For any* removal time, initial temperature, ambient temperature, and elapsed time, the Safe Window and the Remaining Safe Window of a DAIRY batch are less than or equal to those of a HIGH_MOISTURE_CURRY or BAKED_GOODS batch with identical inputs.

**Validates: Requirements 4.3**

### Property 2: Remaining safe window never increases with time

*For any* batch, and any two times `t1 ≤ t2` with no new exposure readings, the Remaining Safe Window at `t2` is less than or equal to the value at `t1`.

**Validates: Requirements 4.7**

### Property 3: Hotter ambient never lengthens the safe window

*For any* class, initial temperature, and two ambient temperatures `a1 ≤ a2` at or above the reference temperature within the 5–60 °C danger zone, the Safe Window at `a2` is less than or equal to that at `a1`.

**Validates: Requirements 4.4, 4.6**

### Property 4: Curve points are consistent with the cutoff

*For any* batch, the returned curve points have non-increasing remaining fraction, start at 1, and reach 0 at the Safe Window (or, when the Safe Window is capped at 48 h, end at the cap with a remaining fraction in [0, 1)), and the Safety Cutoff equals the removal time plus the Safe Window.

**Validates: Requirements 4.9**

### Property 5: Risk classification follows the thresholds

*For any* remaining minutes and Safe Window, the Risk State is EXPIRED if and only if remaining ≤ 0, and otherwise is CRITICAL, WARNING, or SAFE in order of decreasing remaining fraction, with no state skipped.

**Validates: Requirements 4.8**

### Property 6: Concurrent claims conserve volume

*For any* batch and any set of concurrent claim and release requests, remaining trays are never negative, `remainingTrays + reservedTrays` always equals `trayCount`, no tray is assigned to two active claims, and total claimed never exceeds total quantity.

**Validates: Requirements 5.4, 5.5, 6.6**

### Property 7: Claim acceptance rule

*For any* batch state and requested tray count `n`, a claim is accepted if and only if the batch is claimable, `n` is a positive integer not above remaining trays, `n` is a multiple of the Minimum Claim Unit or equals the whole remainder, and the leftover is zero or at least the Anti-Stranding Threshold.

**Validates: Requirements 5.6, 5.7, 6.1**

### Property 8: Release restores volume

*For any* claim that is then cancelled, rejected, expired, or blocked before pickup, the batch's remaining trays return to their value before the claim.

**Validates: Requirements 5.10**

### Property 9: Claim creation is idempotent

*For any* claim request repeated with the same user and idempotency key, exactly one claim exists, the same claim is returned, and volumes are reduced once.

**Validates: Requirements 5.9**

### Property 10: Batch status follows volumes

*For any* batch that is not expired, quarantined, or delivered, the status is POSTED when reserved trays are zero, FULLY_CLAIMED when remaining trays are zero, and PARTIALLY_CLAIMED otherwise.

**Validates: Requirements 6.4, 6.5, 6.6**

### Property 11: Transit safety gate

*For any* elapsed exposure, buffers, ETA, and Safe Window, transit is accepted if and only if elapsed + pickup buffer + ETA + drop-off buffer is less than the Safe Window, and a rejection reports a shortfall equal to the amount over.

**Validates: Requirements 7.2, 7.3**

### Property 12: Milestones only move forward in order

*For any* claim status and requested transition not in the state machine, the transition is rejected and the status is unchanged, and quarantined claims reject every operation.

**Validates: Requirements 8.4, 9.5**

### Property 13: Route guard isolates roles

*For any* pathname and user (or no user), `resolveRoute` returns `/login` for protected paths with no user, the user's own dashboard for auth pages or another role's prefix, and never a path under a different role's prefix.

**Validates: Requirements 2.1, 2.2, 2.3**

### Property 14: Shelter ranking is monotonic

*For any* two batches that differ only in need, distance, or thermal urgency, the one with higher need, shorter distance, or higher urgency does not rank lower.

**Validates: Requirements 10.7**

### Property 15: Impact counts only accepted deliveries

*For any* set of claims in mixed statuses, rescued meals equal the sum of meals over claims accepted by shelters, diverted kilograms and prevented CO2 equal the configured multiples of that sum, and no QUARANTINED, REJECTED, CANCELLED, or EXPIRED claim contributes.

**Validates: Requirements 12.1, 12.2, 12.7**

### Property 16: Readings never extend the safe window

*For any* batch and any added exposure reading, with the batch's initial and ambient temperatures and the reading all within the 5–60 °C danger zone, the recomputed Remaining Safe Window is less than or equal to the value before it.

**Validates: Requirements 8.7**

### Property 17: Invalid input is rejected without side effects

*For any* signup, batch, capacity, or claim payload with a missing required field, a wrong type, a non-positive integer, an out-of-range temperature, a short password, or a malformed email, the System rejects it with field-level errors and changes no stored state.

**Validates: Requirements 1.7, 3.3, 3.4, 3.5, 3.6, 3.8, 10.2, 14.5**

### Property 18: Every status change is audited

*For any* sequence of operations, each status change of a batch or claim produces exactly one audit entry whose previous status matches the prior entry's new status, in chronological order.

**Validates: Requirements 14.1**
