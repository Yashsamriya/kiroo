# Implementation Plan: SurplusLink Surplus Food Redistribution

## Overview

Build SurplusLink in JavaScript. The backend (Node.js, Express 5, CommonJS, Mongoose 9) comes first: foundation, thermal service, map service, and atomic fractional claims. The frontend (React 19, Vite 8) follows: Neo-Brutalist theme and landing page, auth and role-isolated shell, the three portals, then Socket.IO live tracking and the PWA. Unit, integration, and UI tests come last. Property tests use `fast-check` with Vitest, at least 100 runs each, and sit beside the module they check. Deployment configs are optional.

## Tasks

- [x] 1. Scaffold the project
  - Create `backend/` (Express 5, Mongoose 9, mongodb-memory-server, socket.io, axios, jsonwebtoken, bcryptjs, google-auth-library, cors, dotenv, vitest, fast-check, supertest) with `backend/src/` folders `models`, `routes`, `controllers`, `services`, `middleware`, `workers`, `config`
  - Create the root Vite + React 19 app with `index.html`, `vite.config.js`, `.oxlintrc.json`, `public/`, and `src/` folders `pages`, `components/layout`, `components/ui`, `services`, `data`
  - Add `.env.example` (JWT secret, Mongo URI, Google client ID, port, OSRM and Nominatim URLs, thermal and impact factors), gitignore `.env`, and test and lint scripts
  - _Requirements: 14.9_

- [x] 2. Build the backend foundation
  - [x] 2.1 Implement the server entry point
    - Create `server.js` with Express 5, CORS, JSON parsing, `GET /api/health`, and a central error handler that maps errors to `{ code, message, fields }`
    - Connect to MongoDB from the environment and start `mongodb-memory-server` when no database is reachable
    - Read all secrets and endpoints from environment variables and keep them out of responses and logs
    - _Requirements: 14.5, 14.6, 14.9_
  - [x] 2.2 Define the Mongoose models
    - Create `User`, `SurplusBatch`, `FractionalClaim`, and `AuditLog` schemas exactly as in the design, with the `2dsphere`, status, and unique idempotency indexes
    - Make `role` immutable and make exposure readings and exposure logs append-only
    - _Requirements: 1.8, 3.9, 8.10, 14.1, 14.3_
  - [x] 2.3 Implement authentication and role middleware
    - Implement register, login, Google sign-in, and `me` with bcryptjs hashing, signed JWTs, a generic login error, duplicate-email handling that does not reveal the role, and a role choice for new Google users
    - Add JWT verification middleware and a role-guard middleware that return authentication and authorization errors
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.8, 1.9, 2.4_
  - [x] 2.4 Implement validation helpers and the audit writer
    - Add reusable validators for email, password, positive integers, temperature range, and required fields that return field-level errors
    - Add an audit helper that records actor, previous status, new status, and server time with every status change
    - _Requirements: 1.7, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 14.1, 14.5, 14.7, 14.8_

- [x] 3. Implement the thermal service
  - [x] 3.1 Implement the degradation model and risk classification
    - Add `config/thermalProfiles.js` with `S20`, `Q10`, and `outsideFactor` for DAIRY, HIGH_MOISTURE_CURRY, and BAKED_GOODS, and the cooling constant
    - Implement `computeThermalStatus` with Newtonian temperature relaxation, the clamped Q10 rate, the danger-zone factor, trapezoid integration at one-minute steps, the Safe Window, the Safety Cutoff, and `curvePoints`
    - Implement `classifyRisk` with configurable SAFE, WARNING, CRITICAL, and EXPIRED thresholds
    - Keep the module free of Express and Mongoose imports
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9_
  - [x] 3.2 Implement transit safety and exposure readings
    - Implement `evaluateTransitSafety` returning `safe`, `tight`, predicted exposure, margin, and shortfall from elapsed time, pickup buffer, ETA, and drop-off buffer
    - Apply exposure readings by restarting the trajectory from the higher of the measured and modeled temperature so a reading never extends the window
    - _Requirements: 7.2, 7.3, 7.4, 7.9, 8.7_
  - [x] 3.3 Write property test for dairy decay
    - **Property 1: Dairy never outlasts other classes**
    - **Validates: Requirements 4.3**
  - [x] 3.4 Write property test for time monotonicity
    - **Property 2: Remaining safe window never increases with time**
    - **Validates: Requirements 4.7**
  - [x] 3.5 Write property test for ambient temperature monotonicity
    - **Property 3: Hotter ambient never lengthens the safe window**
    - **Validates: Requirements 4.4, 4.6**
  - [x] 3.6 Write property test for curve points
    - **Property 4: Curve points are consistent with the cutoff**
    - **Validates: Requirements 4.9**
  - [x] 3.7 Write property test for risk classification
    - **Property 5: Risk classification follows the thresholds**
    - **Validates: Requirements 4.8**
  - [x] 3.8 Write property test for the transit safety gate
    - **Property 11: Transit safety gate**
    - **Validates: Requirements 7.2, 7.3**
  - [x] 3.9 Write property test for exposure readings
    - **Property 16: Readings never extend the safe window**
    - **Validates: Requirements 8.7**

- [x] 4. Implement the map service
  - [x] 4.1 Implement routing and geocoding
    - Implement `getRoute` with the OSRM API returning distance, duration, polyline, and `source`, with a Haversine fallback marked `source: 'haversine'` for display only
    - Implement `geocode` with Nominatim, a User-Agent header, caching, and rate limiting
    - Make safety callers reject any route whose source is not `osrm` with a retryable `ROUTING_UNAVAILABLE` error
    - _Requirements: 7.1, 7.5, 10.3_
  - [x] 4.2 Add the map routes
    - Add `GET /api/map/route` and `GET /api/map/geocode` behind authentication
    - _Requirements: 7.1, 10.3, 11.2_

- [x] 5. Implement batches and atomic fractional claims
  - [x] 5.1 Implement the donation service and routes
    - Implement create, list own, detail with history, thermal status, and cancel, with validation, divisibility of quantity by tray count, initial EXPIRED status when the window is already zero, and audit entries
    - Expose `POST /api/donations`, `GET /api/donations`, `GET /api/donations/:id`, `GET /api/donations/:id/thermal`, and `POST /api/donations/:id/cancel`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12, 4.2, 4.9, 6.3, 14.2_
  - [x] 5.2 Implement atomic claim reservation
    - Implement `claimService.reserve` with validation, shelter capacity check, OSRM transit check, and the single conditional `findOneAndUpdate` carrying the status, volume, cutoff, multiple-of-minimum, and anti-stranding conditions
    - Return precise rejection reasons, the anti-stranding adjust and absorb options, and the existing claim for a repeated idempotency key
    - Use a transaction when a replica set is available and a compensating restore otherwise
    - Implement the preview endpoint and the release path that restores trays and recomputes the batch status
    - _Requirements: 5.1, 5.2, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 5.12, 6.1, 6.2, 6.4, 6.5, 6.6, 7.1, 7.2, 7.3, 7.4, 7.5, 7.8, 14.4, 14.7_
  - [x] 5.3 Implement the claim lifecycle
    - Implement accept, pickup, in-transit, deliver, shelter respond, and cancel with the state machine, ownership checks, dispatch re-check at pickup, temperature and cutoff checks that quarantine, append-only exposure logs, and batch status updates to DELIVERED
    - Release trays when the pickup check fails, a shelter rejects a safe batch, or a driver abandons a reserved claim
    - Emit changes through a `realtime` emitter module whose Socket.IO implementation comes later
    - _Requirements: 5.3, 5.10, 5.11, 6.8, 7.6, 7.7, 7.9, 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.8, 8.9, 9.5, 10.8, 10.9, 11.8_
  - [x] 5.4 Implement shelter, driver, and matching services
    - Implement shelter capacity, location, feed, and accepted endpoints, driver requests, active, history, and location endpoints, and matching rank and confirm
    - Rank by need, distance, and thermal urgency and filter feeds to claimable batches
    - _Requirements: 6.9, 10.1, 10.2, 10.4, 10.5, 10.6, 10.7, 10.10, 11.1, 11.7_
  - [x] 5.5 Implement the impact service
    - Aggregate rescued meals, diverted kilograms, prevented CO2, delivered batches, expired or quarantined batches, and prevented unsafe handoffs from shelter-accepted claims only
    - Expose `GET /api/impact/global` and `GET /api/impact/me`
    - _Requirements: 9.8, 12.1, 12.2, 12.3, 12.4, 12.5, 12.6, 12.7_
  - [x] 5.6 Implement the background safety worker
    - Run at most every 60 seconds with no overlapping runs, recompute active batches, quarantine over-exposed batches and claims, expire unclaimed batches and record stranded trays, expire timed-out REQUESTED claims, and emit risk changes and alerts
    - Never lift a quarantine and continue after a per-batch failure
    - _Requirements: 4.11, 5.11, 6.7, 9.1, 9.2, 9.3, 9.4, 9.6, 9.7, 9.9_
  - [x] 5.7 Write property test for claim volume conservation
    - **Property 6: Concurrent claims conserve volume**
    - **Validates: Requirements 5.4, 5.5, 6.6**
  - [x] 5.8 Write property test for the claim acceptance rule
    - **Property 7: Claim acceptance rule**
    - **Validates: Requirements 5.6, 5.7, 6.1**
  - [x] 5.9 Write property test for release round trip
    - **Property 8: Release restores volume**
    - **Validates: Requirements 5.10**
  - [x] 5.10 Write property test for idempotent claims
    - **Property 9: Claim creation is idempotent**
    - **Validates: Requirements 5.9**
  - [x] 5.11 Write property test for batch status derivation
    - **Property 10: Batch status follows volumes**
    - **Validates: Requirements 6.4, 6.5, 6.6**
  - [x] 5.12 Write property test for the claim state machine
    - **Property 12: Milestones only move forward in order**
    - **Validates: Requirements 8.4, 9.5**
  - [x] 5.13 Write property test for shelter ranking
    - **Property 14: Shelter ranking is monotonic**
    - **Validates: Requirements 10.7**
  - [x] 5.14 Write property test for impact counting
    - **Property 15: Impact counts only accepted deliveries**
    - **Validates: Requirements 12.1, 12.2, 12.7**
  - [x] 5.15 Write property test for input validation
    - **Property 17: Invalid input is rejected without side effects**
    - **Validates: Requirements 1.7, 3.3, 3.4, 3.5, 3.6, 3.8, 10.2, 14.5**
  - [x] 5.16 Write property test for audit completeness
    - **Property 18: Every status change is audited**
    - **Validates: Requirements 14.1**

- [x] 6. Checkpoint: backend core
  - Ensure all tests pass, ask the user if questions arise.

- [x] 7. Build the Neo-Brutalist theme and landing page
  - [x] 7.1 Implement the design tokens and UI primitives
    - Add CSS variables for the palette, borders, and hard shadows, load Space Grotesk, and build Button, Card, Badge, RiskBadge, StatusDot, StatCard, DataTable, and Modal with tactile hover and active offsets
    - _Requirements: 4.8_
  - [x] 7.2 Build the landing navbar and hero
    - Build the navbar with wordmark, section links, gold "Install App", "Log In", and "Sign Up" buttons, and the two-column hero with pill badge, headline, description, button row, divider, KPI row, and the grid-map card with sticker, pins, route, van, and live-network pill
    - _Requirements: 2.6, 12.6, 13.1_
  - [x] 7.3 Build the landing sections below the fold
    - Build "How It Works", the three thermal category cards with inline curves, the live impact summary, and About
    - _Requirements: 4.3, 4.5, 4.6, 12.6_
  - [x] 7.4 Implement the API client and landing impact data
    - Build the `services` API client with token handling and error mapping, load global impact into the KPIs and the shelter count, and show a fallback state when the API is unreachable
    - _Requirements: 12.6, 14.5, 14.7_

- [x] 8. Build authentication and the role-isolated shell
  - [x] 8.1 Implement the History API router and route guard
    - Implement `resolveRoute` as a pure function, `pushState` and `popstate` navigation, the `/` alias, role-prefix aliases, and `active_tracking_donation` persistence in `sessionStorage`
    - _Requirements: 2.1, 2.2, 2.3, 2.6_
  - [x] 8.2 Write property test for the route guard
    - **Property 13: Route guard isolates roles**
    - **Validates: Requirements 2.1, 2.2, 2.3**
  - [x] 8.3 Build the login and signup pages
    - Build email and Google sign-in forms, role selection at signup, and field-level error display
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7_
  - [x] 8.4 Build the authenticated platform shell
    - Build the role-aware dark sidebar and mobile drawer, the status bar with the connection dot, API text, port, and the "{user.name} ({ROLE})" badge, and the mobile header with avatar linking to `/{role}/profile`, with no role-switching control
    - _Requirements: 2.1, 2.2, 2.3, 2.5_
  - [x] 8.5 Implement session handling
    - Store and restore the token, redirect on authentication errors, clear session data and close the socket on sign-out
    - _Requirements: 1.9, 2.5_

- [x] 9. Build the shared feature components
  - [x] 9.1 Build the thermal curve widget
    - Draw the inline SVG curve with the elapsed-exposure marker, predicted-arrival marker, and Safety Cutoff end, colored by Risk State, and refresh values at least once per minute
    - _Requirements: 4.9, 4.10_
  - [x] 9.2 Build the fractional claim panel
    - Build the tray slider, quick-pick chips, live remaining trays, anti-stranding hint with adjust and take-remaining actions, and the safety pill driven by the preview endpoint
    - _Requirements: 5.6, 5.7, 6.1, 6.2, 7.3, 7.4_
  - [x] 9.3 Build the RealMap component
    - Build Leaflet with OpenStreetMap tiles, kitchen, shelter, and driver pins, OSRM polylines, the "Locate Me" marker with accuracy ring, auto-fit bounds, and a geolocation-denied message with a manual position click
    - _Requirements: 10.4, 11.2, 11.3, 11.4_

- [x] 10. Build the three role portals
  - [x] 10.1 Build the DONOR portal
    - Build dashboard, donations, map, create, matching, donation-details, tracking, impact, and profile pages, with batch posting, urgency flags, claim and status views, history, and cancellation
    - _Requirements: 3.1, 3.2, 3.11, 3.12, 6.9, 12.5, 14.2_
  - [x] 10.2 Build the SHELTER portal
    - Build dashboard, map, available, accepted, capacity, tracking, impact, and profile pages, with capacity and location setup by address search or map click, ranked batch browsing, claim requests, and accept or reject delivery
    - _Requirements: 5.1, 5.12, 10.1, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 12.5_
  - [x] 10.3 Build the DRIVER portal
    - Build dashboard, map, requests, rescue, route, history, and profile pages, with claim requests, direct claims, OSRM route and Locate Me, and milestone controls with temperature entry
    - _Requirements: 5.2, 5.3, 8.1, 8.2, 8.3, 11.1, 11.2, 11.3, 11.4, 11.8, 12.5_

- [x] 11. Implement Socket.IO live tracking
  - [x] 11.1 Implement the Socket.IO server
    - Authenticate the handshake with the JWT, join user, role, and batch rooms, implement the `realtime` emitter for `batch:created`, `batch:updated`, `batch:quarantined`, `claim:reserved`, `claim:updated`, `driver:location`, and `alert:cutoff_risk`, and accept location updates only from the assigned driver
    - _Requirements: 4.11, 9.4, 11.5, 11.6, 11.7_
  - [x] 11.2 Implement the Socket.IO client service
    - Connect with the token, reconnect automatically, refresh batches and claims after reconnect, and drive the status bar dot
    - _Requirements: 4.10, 11.9_
  - [x] 11.3 Wire live tracking into the portals
    - Send driver coordinates while a claim is ON_THE_WAY, update donor and shelter maps and ETA, and show quarantine and cutoff alerts in all portals
    - _Requirements: 9.4, 11.5, 11.6_

- [x] 12. Implement the PWA
  - [x] 12.1 Add the manifest, service worker, and icons
    - Add a manifest with standalone display, icons, and a service worker that caches the application shell
    - _Requirements: 13.4, 13.5_
  - [x] 12.2 Build the install banner and offline behavior
    - Show the install button and floating banner on the install signal, hide them once installed or standalone, show an offline indicator, disable claim, pickup, transit, and delivery actions offline, and re-enable and refresh on reconnect
    - _Requirements: 13.1, 13.2, 13.3, 13.6, 13.7, 13.8_

- [x] 13. Checkpoint: full application
  - Ensure all tests pass, ask the user if questions arise.

- [x] 14. Write unit, integration, and UI tests
  - [x] 14.1 Write backend example tests
    - Cover signup, login, token role, role and operation matrix, batch posting paths, claim creation paths, milestone flows, shelter accept and reject, abandon and cancel, impact counters, audit history order, and rejection reasons
    - _Requirements: 1.1, 1.2, 1.8, 2.4, 3.1, 3.2, 3.9, 3.11, 3.12, 5.1, 5.2, 5.3, 6.2, 8.1, 8.2, 8.3, 8.8, 10.8, 10.9, 11.8, 12.3, 12.4, 12.5, 14.2, 14.7_
  - [x] 14.2 Write backend edge-case tests
    - Cover duplicate signup, generic login error, expired token, future removal time, already expired batch, OSRM outage, late confirmation timestamp, REQUESTED timeout, quarantine without auto-release, location from an unassigned user, and not-found
    - _Requirements: 1.5, 1.6, 1.9, 3.7, 3.10, 5.11, 7.5, 8.6, 9.7, 11.7, 14.6_
  - [x] 14.3 Write integration tests
    - Cover concurrent claim stress on a replica-set test database, rollback on injected failure, persistence across restart, Google sign-in with a mocked verifier, OSRM and Nominatim with mocked HTTP, Socket.IO delivery and reconnect, and the safety worker with a fake clock
    - _Requirements: 1.3, 1.4, 4.11, 5.5, 7.1, 9.2, 9.3, 9.4, 9.9, 10.3, 11.6, 11.9, 14.3, 14.4_
  - [x] 14.4 Write UI tests with React Testing Library
    - Cover landing KPIs and offline fallback, shell status bar, install banner visibility, offline action disabling, claim panel hint and pill, and map geolocation fallback
    - _Requirements: 4.10, 6.1, 7.3, 11.4, 12.6, 13.1, 13.3, 13.7_
  - [x] 14.5 Write smoke tests
    - Check a thermal profile exists per class, the worker interval is at most 60 seconds, the service worker and manifest are registered, time comparisons use the server clock, and secrets come from the environment
    - _Requirements: 4.1, 9.1, 13.4, 13.5, 14.8, 14.9_

- [x] 15. Add deployment configuration
  - [x] 15.1 Add `render.yaml` for the backend service
    - Define the Node web service, build and start commands, and environment variable keys without values
    - _Requirements: 14.9_
  - [x] 15.2 Add `vercel.json` for the frontend
    - Define the Vite build, output directory, and a rewrite of all paths to `index.html` so History API routes work on refresh
    - _Requirements: 2.1, 13.4_

- [x] 16. Final checkpoint
  - Ensure all tests pass, ask the user if questions arise.

## Task Dependency Graph

```json
{
"waves": [
  { "id": 0, "tasks": ["1"] },
  { "id": 1, "tasks": ["2.1", "2.2", "2.4", "3.1"] },
  { "id": 2, "tasks": ["2.3", "3.2", "4.1"] },
  { "id": 3, "tasks": ["3.3", "3.4", "3.5", "3.6", "3.7", "3.8", "3.9", "4.2", "5.1"] },
  { "id": 4, "tasks": ["5.2"] },
  { "id": 5, "tasks": ["5.3", "5.5"] },
  { "id": 6, "tasks": ["5.4", "5.6", "5.7", "5.8", "5.9", "5.10", "5.11", "5.12", "5.14", "5.15", "5.16"] },
  { "id": 7, "tasks": ["5.13"] },
  { "id": 8, "tasks": ["6"] },
  { "id": 9, "tasks": ["7.1", "7.4", "8.1"] },
  { "id": 10, "tasks": ["7.2", "7.3", "8.2", "8.5", "9.1", "9.2", "9.3"] },
  { "id": 11, "tasks": ["8.3", "8.4"] },
  { "id": 12, "tasks": ["10.1", "10.2", "10.3"] },
  { "id": 13, "tasks": ["11.1", "11.2", "12.1"] },
  { "id": 14, "tasks": ["11.3", "12.2"] },
  { "id": 15, "tasks": ["13"] },
  { "id": 16, "tasks": ["14.1", "14.2", "14.3", "14.4", "14.5", "15.1", "15.2"] },
  { "id": 17, "tasks": ["16"] }
]
}
```
