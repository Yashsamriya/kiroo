# Project Structure

## Frontend (repository root)

```
index.html
vite.config.js
.oxlintrc.json
public/            PWA manifest, service worker, icons
src/
  App.jsx          History API router and role-guarded portals
  pages/           Landing, login, signup, DONOR, SHELTER, DRIVER pages
  components/
    layout/        Navbar, footer, portal shells
    ui/            Buttons, cards, badges, status dots (neo-brutalist primitives)
  services/        API client, Socket.IO client, auth helpers
  data/            Static data and constants
```

## Backend

```
backend/
  package.json
  src/
    server.js      Express app, Socket.IO, Mongo connection with in-memory fallback
    models/        Mongoose schemas
    routes/        Express routers
    controllers/   Request handlers
    services/
      mapService.js      OSRM routing, distance, ETA, polylines
      thermalService.js  Non-linear decay and safety cutoff math
    middleware/    JWT auth, role checks, error handling
    workers/       Background expiry and exposure monitor
```

## Deployment

```
render.yaml        Backend deployment
vercel.json        Frontend deployment
```

## Conventions

- Keep route files thin. Put business rules in `controllers/` and `services/`.
- Keep `thermalService.js` free of Express and Mongoose imports so it stays testable.
- Workers call the same services as request handlers.
