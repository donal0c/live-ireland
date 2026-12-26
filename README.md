# Live Ireland

**A storm warning lands. Where is the rain falling, which areas have lost power and are trains still moving?**

Live Ireland brings public Irish feeds together in a local dashboard. Start in Outages & Alerts, check the weather stations and water levels, then look at train positions and departures.

Each feed updates on its own schedule. Panels flag stale data when the connection drops, and the source health view lets you investigate a missing update.

## What the app does

The dashboard ships four live tabs:

- **Grid & Energy**: EirGrid demand/generation/frequency/wind, interconnection, CO2 intensity, SEMO market context, gas demand, and outage overlays.
- **Weather & Water**: Met Eireann observations and warnings, OPW water levels, EPA monitoring sites, and radar/map overlays.
- **Transport**: Irish Rail train positions and departures, Luas forecasts, Dublin Bikes availability, and TII traffic sites.
- **Outages & Alerts**: ESB outages, warning/incident summaries, and timeline views for active disruption signals.

## Local-first architecture

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind v4, Tremor
- **API**: Hono + tRPC v11 on `http://localhost:8787`
- **Realtime**: SSE subscriptions for dashboard streams
- **Data adapters**: per-source polling runtime with adapter health reporting
- **Optional local infra**: Redis/Valkey via Docker Compose for cache/pubsub

## Routes

- `/grid-energy`
- `/weather-water`
- `/transport`
- `/outages-alerts`

## Run locally

Install Node.js, Docker with Compose and the Supabase CLI. Live feeds require internet access.

```bash
npm install
cp -n .env.example .env
npm run infra:up
npm run dev:local
```

Open [http://localhost:3000](http://localhost:3000).

The infrastructure script uses Docker Compose and the Supabase CLI. Keep local values in `.env`, including `REDIS_URL=redis://localhost:6379`.

Stop local infra with:

```bash
npm run infra:down
```

## API operational endpoints

- `GET /health` - API liveness + uptime
- `GET /health/ready` - adapter readiness summary
- `GET /metrics` - basic API metrics
- `GET /adapters/health` - detailed adapter run state
- `GET /trpc/dashboard.adapterStatuses` - adapter status via tRPC

## Production-readiness work in progress

Phase 10 hardening currently includes:

- security headers and CSP on web responses
- API request IDs, rate limiting, and secure response headers
- SSE auto-reconnect with stale-data signaling in live panels
- route-level loading/error boundaries and fallback UI states

## Quality checks

```bash
npm run lint
npm test
npx tsc --noEmit
npm run build
npm run audit:deps
# with dev stack running in another terminal:
npm run a11y:scan
SSE_TEST_CLIENTS=60 SSE_TEST_DURATION_MS=15000 npm run load:sse
```
