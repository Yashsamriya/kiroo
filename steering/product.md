# Product: SurplusLink

SurplusLink is a real-time perishable surplus food redistribution platform. It connects three roles:

- **DONOR**: institutional kitchens and banquet venues that list post-service surplus.
- **SHELTER**: shelters, NGOs, and community kitchens that receive food.
- **DRIVER**: field runners and fleet volunteers who transport it.

## Problem

Surplus meals removed from controlled holding temperatures degrade along non-linear thermal curves. The curve differs for Dairy, High-Moisture Curries, and Baked Goods. Several drivers make fractional claims against the same shared tray volume, and their transit windows overlap with microbial safety cutoffs.

Without coordination this causes:

- stranded partial trays that nobody claims
- double-claims on the same portions
- unsafe handoffs after silent ambient exposure

## Platform Rules

- Every batch has a computed safety cutoff based on its food category and exposure history.
- Claims must never exceed remaining portions, and a claim whose transit would finish after the cutoff is rejected.
- Handoffs are blocked when the batch is unsafe.
- Quantity, status, and cutoff changes are pushed to clients in real time.

## Portals

- Public pages: landing, login, signup.
- Role portals: DONOR, SHELTER, and DRIVER, strictly isolated. A user can only reach the portal for their own role, and the backend enforces this independently of the UI.
