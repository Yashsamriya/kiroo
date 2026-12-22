# Tech Stack

## Frontend

- React 19 + Vite 8, ES modules.
- Custom client routing with the History API (`window.history.pushState` and `popstate`). Do not add `react-router-dom`.
- `lucide-react` icons.
- Leaflet + React-Leaflet with OpenStreetMap tiles.
- `socket.io-client` for live updates.
- `@react-oauth/google` for Google sign-in.
- `canvas-confetti` for celebration effects.
- PWA: web manifest and service worker with install support.
- Linting: oxlint, configured in `.oxlintrc.json`.

## Backend

- Node.js + Express 5, CommonJS, port 5001.
- MongoDB with Mongoose 9. Fall back to `mongodb-memory-server` automatically when no Mongo URI is reachable, so local runs need no setup.
- Socket.IO server, Axios, CORS, dotenv.
- Auth: JWT and bcryptjs password hashing. Google sign-in via `google-auth-library`.

## Geo and Routing

- OpenStreetMap tiles.
- OSRM for road distance, ETA, and route polylines.
- Nominatim for geocoding.

## Visual Design System (Neo-Brutalist, high contrast)

**Typography**
- Space Grotesk for bold uppercase headings, wordmarks, and UI labels.
- Clean sans-serif for body text.

**Colors**

| Use | Value |
|---|---|
| Canvas (cream) | `#F4EFE2` |
| Cards | `#FFFFFF` |
| Ink, borders, primary buttons (charcoal-navy) | `#0F172A` |
| PWA install button (muted gold) | `#EFC86B` |
| Map accent (muted steel-blue) | `#8EAEC9` |
| Live status dot (teal) | `#2A9D8F` |
| Urgency dot (coral) | `#E05A47` |
| Warning accent (amber) | `#F4A261` |

**Borders and shadows**
- Solid dark borders, 2px to 3px.
- Hard bottom-right offset box shadows. No soft or blurred shadows.
- Bold rounded corners on buttons, cards, and badges.
- Hover and active states shift the element to simulate a physical press.

## Security and Conventions

- Never hardcode secrets. Read the JWT secret, Mongo URI, Google client ID, and port from environment variables.
- Track `.env.example`. Gitignore `.env`.
- Keep code modular with descriptive file and function names.
