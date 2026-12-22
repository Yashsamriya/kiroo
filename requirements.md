# Requirements Document

## Introduction

Institutional kitchens and banquet venues routinely have meal surpluses after service. Once food leaves controlled holding temperature, dairy, high-moisture curries, and baked goods lose safety at different, non-linear rates. Several field runners may claim fractions of the same shrinking batch while their transit windows overlap with microbial safety cutoffs. Uncoordinated reservations strand partial trays unclaimed, or lead to unsafe handoffs after silent ambient exposure.

SurplusLink is a real-time platform with three isolated role portals. DONORs post surplus batches. SHELTERs and DRIVERs claim fractions of those batches. DRIVERs transport them. The platform computes a non-linear thermal safe window per batch, prevents over-claiming, checks that road transit finishes before the microbial safety cutoff, and quarantines batches whose exposure exceeds that cutoff before an unsafe handoff can occur.

### Assumptions

- Thermal coefficients, risk thresholds, buffers, and impact conversion factors are configurable reference data, not clinical guidance.
- A user holds exactly one fixed role for the life of the account.
- Measured temperatures are entered manually by users. Sensor integration is out of scope.

### Out of Scope for MVP

- Payments, tax receipts, and organization verification workflows
- Native mobile apps and push notifications outside the browser
- Automated sensor or IoT temperature feeds
- Regulatory certification of the safety model
- Turn-by-turn voice navigation

## Glossary

- **System**: The SurplusLink platform, covering its backend, real-time channel, and web client.
- **DONOR**: An authenticated user representing an institutional kitchen or banquet venue.
- **SHELTER**: An authenticated user representing an NGO, shelter, or community kitchen.
- **DRIVER**: An authenticated user representing a field runner or fleet volunteer.
- **Role Dashboard**: The home route of a role: `/donor`, `/shelter`, or `/driver`.
- **Batch**: A posted quantity of one food item with a single Food Safety Class, measured in portions and trays.
- **Food Safety Class**: One of DAIRY, HIGH_MOISTURE_CURRY, or BAKED_GOODS. A Batch may also carry a Veg or Non-Veg sub-label.
- **Tray**: The unit of fractional claiming. A Batch has a total tray count and a portions-per-tray figure.
- **Minimum Claim Unit**: The smallest number of trays a single Claim may reserve, set per Batch.
- **Removal Time**: The timestamp at which a Batch left controlled holding temperature.
- **Degradation Curve**: A configurable non-linear function per Food Safety Class that maps elapsed ambient exposure, holding temperature, and ambient temperature to consumed safety.
- **Safe Window**: The total minutes from Removal Time until the Degradation Curve reaches the microbial safety limit.
- **Remaining Safe Window**: The Safe Window minus elapsed ambient exposure, in minutes.
- **Safety Cutoff**: The timestamp at which the Remaining Safe Window reaches zero.
- **Risk State**: One of SAFE, WARNING, CRITICAL, or EXPIRED, derived from the Remaining Safe Window and configurable thresholds.
- **Batch Status**: One of POSTED, PARTIALLY_CLAIMED, FULLY_CLAIMED, DELIVERED, EXPIRED, or QUARANTINED.
- **Claim**: A reservation of a number of trays from one Batch, with a destination SHELTER and optionally an assigned DRIVER.
- **Claim Status**: One of REQUESTED, RESERVED, PICKED_UP, ON_THE_WAY, DELIVERED, REJECTED, CANCELLED, EXPIRED, or QUARANTINED.
- **Remaining Volume**: Trays of a Batch not held by any active or delivered Claim.
- **Reserved Volume**: Trays of a Batch held by active or delivered Claims.
- **Anti-Stranding Threshold**: The smallest remainder, in trays, that may be left on a Batch by a Claim. It defaults to the Minimum Claim Unit.
- **Predicted Exposure**: Current elapsed ambient exposure plus pickup buffer plus driving ETA plus drop-off buffer.
- **Margin Shortfall**: Predicted Exposure minus the Safe Window, in minutes, when positive.
- **Exposure Reading**: A measured temperature in °C with a timestamp, recorded for a Batch at pickup or handover.
- **OSRM**: The road-routing service used for driving distance, ETA, and route geometry.
- **Geocoder**: The address search service used to convert addresses to coordinates.
- **Safety Monitor**: The background worker that periodically recalculates degradation and quarantines unsafe Batches and Claims.
- **Quarantine**: A lock that prevents any further claim, pickup, or handoff of a Batch or Claim.
- **Real-Time Channel**: The authenticated Socket.IO connection used for live alerts and location updates.
- **Impact Metrics**: Rescued meals, diverted kilograms, prevented CO2 estimate, delivered Batches, and expired or quarantined Batches.
- **PWA Shell**: The installable web app manifest and service worker that cache the application shell.

## Requirements

### Requirement 1: Account Signup, Login, and Fixed Roles

**User Story:** As a donor, shelter, or driver, I want to create an account and sign in with email or Google, so that I get a portal limited to my role.

#### Acceptance Criteria

1. WHEN a visitor submits a valid email, password, display name, and role of DONOR, SHELTER, or DRIVER on the signup page, THE System SHALL create an account with that role and a hashed password.
2. WHEN a visitor submits valid email and password credentials on the login page, THE System SHALL issue a signed JWT carrying the user's identity and role.
3. WHEN a visitor completes Google OAuth for an email with no account, THE System SHALL require the visitor to choose a role before creating the account.
4. WHEN a visitor completes Google OAuth for an email with an existing account, THE System SHALL sign the user in with the stored role.
5. IF a signup email already belongs to an account, THEN THE System SHALL reject the signup without revealing the existing account's role.
6. IF a login attempt has an unknown email or wrong password, THEN THE System SHALL reject it with one generic error message.
7. IF a signup password has fewer than 8 characters or the email is malformed, THEN THE System SHALL reject the signup and identify the invalid field.
8. THE System SHALL NOT allow a user to change the role of an existing account.
9. IF a JWT is missing, malformed, or expired on an API request, THEN THE System SHALL reject the request with an authentication error.

### Requirement 2: Route Guards and Role Isolation

**User Story:** As a user, I want to see only my own portal, so that other roles' data and actions are never reachable.

#### Acceptance Criteria

1. WHEN an unauthenticated visitor opens any route under `/donor`, `/shelter`, or `/driver`, THE System SHALL redirect the visitor to `/login`.
2. WHEN an authenticated user opens `/login` or `/signup`, THE System SHALL redirect the user to that user's Role Dashboard.
3. WHEN an authenticated user opens a portal route belonging to a different role, THE System SHALL redirect the user to that user's own Role Dashboard.
4. IF an authenticated user calls an API operation reserved for a different role, THEN THE System SHALL reject it with an authorization error.
5. WHEN a user signs out, THE System SHALL discard the session and close the user's Real-Time Channel connection.
6. WHEN a visitor opens the landing, login, or signup page, THE System SHALL render it without requiring authentication.

### Requirement 3: Surplus Batch Posting

**User Story:** As a donor, I want to post a surplus batch with its food safety details, so that the platform can compute how long it stays safe.

#### Acceptance Criteria

1. WHEN a DONOR submits a Batch with food name, Food Safety Class, total portions, total trays, Minimum Claim Unit, Removal Time, initial holding temperature in °C, ambient temperature in °C, pickup address with coordinates, and handling notes, THE System SHALL create the Batch with Batch Status POSTED.
2. WHERE a DONOR selects a Veg or Non-Veg sub-label, THE System SHALL store it with the Batch.
3. IF a Batch submission omits a required field, THEN THE System SHALL reject it and identify each missing field.
4. IF total portions, total trays, or Minimum Claim Unit is not a positive integer, THEN THE System SHALL reject the submission.
5. IF the Minimum Claim Unit exceeds the total trays, THEN THE System SHALL reject the submission.
6. IF the Food Safety Class is not DAIRY, HIGH_MOISTURE_CURRY, or BAKED_GOODS, THEN THE System SHALL reject the submission.
7. IF the Removal Time is in the future, THEN THE System SHALL reject the submission.
8. IF a temperature value is outside −30 °C to 120 °C, THEN THE System SHALL reject the submission.
9. WHEN a Batch is created, THE System SHALL set Remaining Volume to the total trays and Reserved Volume to zero.
10. IF a Batch is created with a Remaining Safe Window of zero or less, THEN THE System SHALL create it with Batch Status EXPIRED.
11. WHEN a DONOR cancels a Batch that has no Claim in PICKED_UP or ON_THE_WAY, THE System SHALL set the Batch to EXPIRED and cancel its active Claims.
12. WHEN a DONOR opens the batch list, THE System SHALL display only that DONOR's Batches with their Claims and live statuses.

### Requirement 4: Non-Linear Thermal Degradation

**User Story:** As a donor, shelter, or driver, I want the safe window to follow realistic non-linear decay per food type, so that a flat countdown never misjudges perishability.

#### Acceptance Criteria

1. THE System SHALL maintain a Degradation Curve for each Food Safety Class.
2. WHEN the Remaining Safe Window of a Batch is requested, THE System SHALL compute it from the Degradation Curve of the Batch's Food Safety Class, its Removal Time, its holding temperature, its ambient temperature, and the current time.
3. THE System SHALL make the DAIRY curve consume safety faster than the HIGH_MOISTURE_CURRY and BAKED_GOODS curves for identical elapsed time and temperatures.
4. WHEN ambient temperature rises for a HIGH_MOISTURE_CURRY Batch, THE System SHALL shorten its Safe Window by more than a linear scaling would.
5. WHEN a HIGH_MOISTURE_CURRY Batch spends time in the microbial danger zone, THE System SHALL accelerate its consumption of safety relative to time outside that zone.
6. WHEN ambient temperature or exposure time increases for a BAKED_GOODS Batch, THE System SHALL shorten its Safe Window more slowly than for the other classes.
7. THE System SHALL compute a Remaining Safe Window that does not increase as elapsed ambient exposure increases.
8. WHEN the Remaining Safe Window is computed, THE System SHALL assign Risk State SAFE, WARNING, CRITICAL, or EXPIRED using configurable thresholds, with EXPIRED when the Remaining Safe Window is zero or less.
9. WHEN a client requests a Batch, THE System SHALL return its Remaining Safe Window in minutes, its Risk State, its Safety Cutoff, and projected Degradation Curve points from Removal Time to the Safety Cutoff.
10. WHILE a client displays a Batch, THE System SHALL update the displayed Remaining Safe Window and Risk State at least once per minute.
11. WHEN a Batch's Risk State changes, THE System SHALL broadcast the change over the Real-Time Channel to the Batch's DONOR and to SHELTERs and DRIVERs holding Claims on it.

### Requirement 5: Fractional Claims and Concurrency Safety

**User Story:** As a shelter or driver, I want to reserve part of a batch without conflicting with others, so that nothing is double-assigned or oversold.

#### Acceptance Criteria

1. WHEN a SHELTER submits a Claim for N trays against a Batch, THE System SHALL create a Claim with Claim Status REQUESTED, destination set to that SHELTER, and no assigned DRIVER.
2. WHEN a DRIVER submits a Claim for N trays against a Batch with a chosen destination SHELTER, THE System SHALL create a Claim with Claim Status RESERVED and that DRIVER assigned.
3. WHEN a DRIVER accepts a REQUESTED Claim, THE System SHALL assign the DRIVER and set the Claim Status to RESERVED, after repeating the transit safety check.
4. WHEN a Claim of N trays is created within the Remaining Volume, THE System SHALL decrease Remaining Volume by N and increase Reserved Volume by N in one atomic operation.
5. WHEN concurrent Claims are submitted against the same Batch, THE System SHALL process them so that Remaining Volume never becomes negative and Remaining Volume plus Reserved Volume always equals total trays.
6. IF the requested trays exceed the Remaining Volume, THEN THE System SHALL reject the Claim and return the current Remaining Volume.
7. IF the requested trays are not a positive integer multiple of the Minimum Claim Unit, THEN THE System SHALL reject the Claim unless it takes the entire Remaining Volume.
8. IF a Claim targets a Batch with Batch Status EXPIRED, QUARANTINED, FULLY_CLAIMED, or DELIVERED, THEN THE System SHALL reject it.
9. WHEN a Claim is submitted with an idempotency key already used by the same user, THE System SHALL return the original Claim without changing the volumes.
10. WHEN a Claim becomes CANCELLED, REJECTED, or EXPIRED before PICKED_UP, THE System SHALL return its trays to Remaining Volume.
11. IF a REQUESTED Claim is not accepted by a DRIVER within a configurable period, THEN THE System SHALL set it to EXPIRED.
12. IF a Claim exceeds the destination SHELTER's remaining capacity, THEN THE System SHALL reject it.

### Requirement 6: Anti-Stranding and Batch Status Transitions

**User Story:** As a donor, I want leftover fragments to be absorbed or avoided, so that no partial tray is stranded.

#### Acceptance Criteria

1. IF a Claim would leave a Remaining Volume greater than zero and less than the Anti-Stranding Threshold, THEN THE System SHALL reject it and offer the user the choice to adjust the volume or absorb the whole remainder.
2. WHEN a user chooses to absorb the remainder, THE System SHALL create the Claim for the original trays plus the remainder.
3. WHEN a Batch is created, THE System SHALL set its Batch Status to POSTED.
4. WHEN Reserved Volume is greater than zero and Remaining Volume is greater than zero, THE System SHALL set the Batch Status to PARTIALLY_CLAIMED.
5. WHEN Remaining Volume reaches zero and the Batch is not EXPIRED, THE System SHALL set the Batch Status to FULLY_CLAIMED.
6. WHEN trays are returned to a FULLY_CLAIMED or PARTIALLY_CLAIMED Batch, THE System SHALL recompute its Batch Status from Remaining Volume and Reserved Volume.
7. WHEN the Safety Cutoff of a Batch passes with Remaining Volume greater than zero, THE System SHALL record that Remaining Volume as stranded and set the Batch Status to EXPIRED.
8. WHEN every Claim of a Batch is DELIVERED and Remaining Volume is zero, THE System SHALL set the Batch Status to DELIVERED.
9. WHILE a Batch has Remaining Volume greater than zero and a Risk State of CRITICAL, THE System SHALL flag it as urgent to the DONOR and to SHELTERs and DRIVERs browsing Batches.

### Requirement 7: Transit Window vs. Microbial Safety Cutoff

**User Story:** As a driver or shelter, I want unsafe transit plans blocked before reservation, so that food is never delivered after its safety cutoff.

#### Acceptance Criteria

1. WHEN a Claim is submitted or a REQUESTED Claim is accepted, THE System SHALL request driving distance in km and ETA in minutes from OSRM for the legs from the DRIVER's live coordinates to the pickup address, and from the pickup address to the destination SHELTER.
2. WHEN OSRM results are available, THE System SHALL compute Predicted Exposure as current elapsed ambient exposure plus pickup buffer plus driving ETA plus drop-off buffer.
3. IF Predicted Exposure is greater than or equal to the Safe Window, THEN THE System SHALL reject the Claim and report the Margin Shortfall in minutes.
4. IF Predicted Exposure is below the Safe Window by less than a configurable warning margin, THEN THE System SHALL accept the Claim and flag it as a tight-margin transit with the remaining margin in minutes.
5. IF OSRM is unreachable or returns no route, THEN THE System SHALL reject the Claim with a retryable routing error and SHALL NOT estimate the ETA.
6. WHEN a DRIVER requests dispatch to PICKED_UP, THE System SHALL repeat the Predicted Exposure check with the current location and time.
7. IF the dispatch check at PICKED_UP fails, THEN THE System SHALL block the pickup, state the Margin Shortfall, and release the Claim's trays if the Batch is not Quarantined.
8. WHEN two Claims on the same Batch have overlapping transit windows, THE System SHALL evaluate each Claim's Predicted Exposure independently.
9. WHEN a Claim is accepted, THE System SHALL store its distance, ETA, Predicted Exposure, and margin for display.

### Requirement 8: Pickup, Transit, and Handover Confirmation

**User Story:** As a driver, I want a controlled milestone flow with temperature checks, so that silent ambient exposure is caught at every handoff.

#### Acceptance Criteria

1. WHEN a DRIVER moves a RESERVED Claim to PICKED_UP, THE System SHALL require a measured pickup temperature in °C and a confirmation timestamp.
2. WHEN a DRIVER moves a PICKED_UP Claim to ON_THE_WAY, THE System SHALL accept the transition and begin accepting live location updates for that Claim.
3. WHEN a DRIVER moves an ON_THE_WAY Claim to DELIVERED, THE System SHALL require a measured handover temperature in °C and a confirmation timestamp.
4. IF a milestone transition is requested out of order, THEN THE System SHALL reject it and leave the Claim Status unchanged.
5. IF a measured temperature at pickup or handover exceeds the safe limit of the Batch's Food Safety Class, THEN THE System SHALL quarantine the Claim and reject the transition.
6. IF the confirmation timestamp is later than the Safety Cutoff, THEN THE System SHALL quarantine the Claim and reject the transition.
7. WHEN a measured temperature is recorded, THE System SHALL treat it as an Exposure Reading and recompute the Batch's Remaining Safe Window from it, such that for readings within the 5–60 °C danger zone the recorded reading never extends the window.
8. WHEN a Claim is moved to DELIVERED, THE System SHALL ask the destination SHELTER to accept or reject the delivery.
9. IF a DRIVER or SHELTER tries to change a Claim that belongs to a different DRIVER or SHELTER, THEN THE System SHALL reject the change with an authorization error.
10. THE System SHALL NOT permit an Exposure Reading to be edited or deleted after it is recorded.

### Requirement 9: Background Safety Monitor and Quarantine

**User Story:** As a donor, shelter, or driver, I want unsafe batches locked automatically, so that no one can hand off food that has silently passed its cutoff.

#### Acceptance Criteria

1. THE System SHALL run the Safety Monitor at a configurable interval of at most one minute.
2. WHEN the Safety Monitor runs, THE System SHALL recompute the Remaining Safe Window and Risk State of every Batch whose Batch Status is POSTED, PARTIALLY_CLAIMED, or FULLY_CLAIMED, including unclaimed remainders.
3. WHEN the Safety Monitor finds a Batch with a Remaining Safe Window of zero or less, THE System SHALL set the Batch to QUARANTINED and each of its Claims in RESERVED, PICKED_UP, or ON_THE_WAY to QUARANTINED.
4. WHEN a Batch or Claim is quarantined, THE System SHALL broadcast an alert over the Real-Time Channel to the Batch's DONOR, the destination SHELTER, and the assigned DRIVER.
5. WHILE a Batch or Claim is QUARANTINED, THE System SHALL reject claim, pickup, transit, and delivery operations on it.
6. IF a Batch passes its Safety Cutoff with no Claims, THEN THE System SHALL set it to EXPIRED without Quarantine.
7. THE System SHALL NOT release a Quarantine automatically.
8. WHEN a QUARANTINED Claim exists, THE System SHALL record its trays as wasted and exclude them from rescued-meal totals.
9. IF the Safety Monitor fails during a run, THEN THE System SHALL log the failure and retry at the next interval without changing Batch states.

### Requirement 10: Shelter Capacity, Location, and Batch Browsing

**User Story:** As a shelter, I want to set my capacity and location and see the most useful incoming food, so that I can accept what I can use in time.

#### Acceptance Criteria

1. WHEN a SHELTER saves its meal capacity and storage capacity, THE System SHALL store them and use them to limit new Claims.
2. IF a capacity value is not a non-negative integer, THEN THE System SHALL reject it.
3. WHEN a SHELTER searches an address, THE System SHALL return Geocoder results with coordinates for selection.
4. WHEN a SHELTER clicks a point on the map, THE System SHALL set its location to those coordinates.
5. WHEN a SHELTER saves a location, THE System SHALL store the coordinates and address.
6. WHEN a SHELTER browses Batches, THE System SHALL list only Batches with Remaining Volume greater than zero, a Batch Status of POSTED or PARTIALLY_CLAIMED, and a Risk State other than EXPIRED.
7. THE System SHALL rank listed Batches so that, holding other factors equal, a Batch with higher need, shorter distance, or higher thermal urgency does not rank lower.
8. WHEN a SHELTER accepts a delivery, THE System SHALL record the Claim as DELIVERED and add its meals to the SHELTER's stored count.
9. WHEN a SHELTER rejects a delivery, THE System SHALL set the Claim to REJECTED and, if the Batch is not Quarantined and its Safety Cutoff has not passed, return the trays to Remaining Volume.
10. IF a SHELTER has no saved location, THEN THE System SHALL prompt it to set one before allowing a Claim.

### Requirement 11: Driver Dispatch and Live Tracking

**User Story:** As a driver, I want to see available work and my route live, so that I can move safely and quickly.

#### Acceptance Criteria

1. WHEN a DRIVER opens the available work view, THE System SHALL list REQUESTED Claims and Batches open for claiming, with distance, ETA, margin, and Risk State.
2. WHEN a DRIVER opens an active rescue, THE System SHALL draw the OSRM route polyline from the DRIVER's position through pickup to drop-off on the map, with distance in km and ETA in minutes.
3. WHEN a DRIVER activates "Locate Me" and the browser grants geolocation, THE System SHALL show the DRIVER's position with an accuracy ring on the map.
4. IF the browser denies or fails geolocation, THEN THE System SHALL display the reason and allow the DRIVER to set the position manually.
5. WHILE a Claim is ON_THE_WAY, THE System SHALL send the DRIVER's coordinates over the Real-Time Channel at a configurable interval.
6. WHEN the System receives a driver location update, THE System SHALL deliver it to the Claim's DONOR and destination SHELTER and refresh the displayed OSRM ETA.
7. IF a location update arrives from a user who is not the Claim's assigned DRIVER, THEN THE System SHALL ignore it.
8. WHEN a DRIVER abandons a RESERVED Claim before PICKED_UP, THE System SHALL cancel it and return its trays to Remaining Volume.
9. WHEN the Real-Time Channel disconnects, THE System SHALL reconnect automatically and refresh the displayed Batches and Claims.

### Requirement 12: Impact Reporting

**User Story:** As any user, I want to see the platform's real impact, so that rescued food and prevented waste are visible.

#### Acceptance Criteria

1. WHEN a Claim becomes DELIVERED, THE System SHALL add its meals to rescued meals and its estimated kilograms to diverted kilograms using a configurable kilograms-per-meal factor.
2. WHEN a Claim becomes DELIVERED, THE System SHALL add to prevented CO2 using a configurable kilograms-CO2-per-kilogram factor.
3. WHEN a Batch becomes QUARANTINED or EXPIRED, THE System SHALL count it in the expired or quarantined Batch total.
4. WHEN a Claim is blocked by the transit safety check or a temperature check, THE System SHALL count it as one prevented unsafe handoff.
5. WHEN a user opens a portal impact view, THE System SHALL show Impact Metrics for that user's own activity.
6. WHEN a visitor opens the landing page, THE System SHALL show global Impact Metrics.
7. THE System SHALL NOT count QUARANTINED, REJECTED, CANCELLED, or EXPIRED Claim trays as rescued meals.

### Requirement 13: PWA Installation and Offline Resilience

**User Story:** As a user on a phone or desktop, I want to install the app and keep a usable shell offline, so that I can reach it quickly in the field.

#### Acceptance Criteria

1. WHEN the browser signals that the app is installable, THE System SHALL show an "Install App" button or banner.
2. WHEN a user selects "Install App", THE System SHALL trigger the browser install prompt.
3. WHEN the app is already installed or running in standalone mode, THE System SHALL hide the "Install App" control.
4. THE System SHALL register a service worker that caches the PWA Shell.
5. THE System SHALL provide a web app manifest that launches the app in fullscreen standalone display mode.
6. WHILE the device is offline, THE System SHALL load the cached PWA Shell and show an offline indicator.
7. WHILE the device is offline, THE System SHALL disable Claim, pickup, transit, and delivery actions.
8. WHEN the device returns online, THE System SHALL refresh data and re-enable disabled actions.

### Requirement 14: Audit Trail, Validation, and Failure Behavior

**User Story:** As a donor, I want a durable record and consistent errors, so that I can show food safety diligence and retry safely.

#### Acceptance Criteria

1. WHEN a Batch or Claim changes status, THE System SHALL record an audit entry with actor, previous status, new status, and server timestamp.
2. WHEN a DONOR requests the history of a Batch, THE System SHALL return its audit entries and Exposure Readings in chronological order.
3. THE System SHALL persist users, Batches, Claims, Exposure Readings, and audit entries across restarts.
4. IF a persistence operation fails during a Claim or status change, THEN THE System SHALL leave Remaining Volume, Reserved Volume, and statuses unchanged and return an error.
5. IF a request contains malformed or unexpected data, THEN THE System SHALL reject it with a field-level error message.
6. IF a requested Batch or Claim does not exist, THEN THE System SHALL return a not-found error.
7. WHEN a Claim is rejected, THE System SHALL return the specific reason, such as insufficient volume, Margin Shortfall, anti-stranding, capacity exceeded, or Quarantine.
8. THE System SHALL evaluate all time comparisons using the server clock.
9. THE System SHALL read secrets and service endpoints from environment configuration and SHALL NOT include them in responses or logs.
