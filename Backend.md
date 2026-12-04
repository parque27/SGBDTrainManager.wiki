# Backend (FastAPI)

The Python server between the web app and the databases. It reads **PostgreSQL + PostGIS** (the recorded data) and
**Redis** (the live state that the replay publishes every simulated minute, plus a query cache), and exposes a JSON
API documented at **http://localhost:8080/docs**.

Code: `backend/` · Owner: Oriol · Jira: KAN-13, KAN-14 (design), KAN-15 to KAN-19 (implementation, PRs #14–#18).

## Run it

```bash
cp .env.example .env          # first time; set ADMIN_TOKEN to use the clock controls
docker compose up -d --build
```

PostgreSQL loads all the data by itself the first time (`db/init/`, about a minute). Then open
http://localhost:8080/docs.

## How it works

```
web ──HTTP──► routers ──► services ─┬─► live/ ──────────► Redis  (replay keys, read only; sim:control for the clock)
                                    ├─► cache (cache:v1:*) ► Redis  ── miss ──► repositories ──► PostgreSQL/PostGIS
web ◄── SSE /live/events ◄── Redis Pub/Sub ocemt:clock ◄── replay
```

- **Two kinds of time.** *Live* = the shared simulated clock of the replay (one for everybody, read from Redis; 503
  if the replay is not running, never a frozen map). *History* = any minute of the five recorded days that a user
  picks (read from PostgreSQL, never touches the shared clock).
- **Query cache (cache-aside).** Every PostgreSQL answer is stored in Redis (`cache:v1:{query}:{params}`); the
  `X-Cache` header says `MISS` (PostgreSQL) or `HIT` (Redis). Only one request runs a slow query at a time (lock).
- **Robust.** Redis down → cached endpoints answer from PostgreSQL, live endpoints 503 at once (circuit breaker).
  Bad parameters → 422, unknown ids → 404. Rate limit per IP.
- All times are UTC ISO-8601; the web shows them in Barcelona time.

## Endpoints (29)

| Group | Endpoints |
|---|---|
| Live (Redis) | `GET/POST /clock` (POST admin only), `/live/events` (SSE), `/live/positions`, `/trains/{id}`, `/trains/{id}/trail`, `/trains/near`, `/trains/delayed`, `/trains/search` |
| History (PostgreSQL + cache) | `/history/positions?at=`, `/history/trains/{id}/path`, `/trips/{id}`, `/trips/{id}/delays`, `/stations/{id}/departures`, `/trains/by-number/{n}/reliability` |
| Events | `/incidents/active`, `/incidents/detected`, `/incidents`, `/alerts` |
| Stats (Redis) | `/stats/delay`, `/stats/lines/{op}/{line}/delay`, `/stats/lines`, `/stats/today` |
| Network | `/routes`, `/routes/{id}/shape`, `/stations`, `/stations/autocomplete`, `/tracks` |
| Other | `/meta` (data window, credits), `/health` |

User stories: *El meu tren* = departures → search by train number → `/trains/{id}` + trail + `/live/events`;
*Fiabilitat* = reliability; service / province / line filters = `/live/positions` parameters; active incidents and
delay charts = `/incidents/active`, `/stats/delay`.

## Does it work? (evidence)

- 72 automated tests (`docker compose exec backend pytest`) and a smoke test of every endpoint
  (`docker compose exec backend python -m scripts.smoke`, 37 checks).
- The API returns exactly what is stored: 219 lines, 412 stations, 219 trains at 07:00Z on 5-nov,
  21 / 514 / 113 incidents (= `data/README.md`), reliability of 03062 = 9 trips, 6 late.
- Cached answers are 3–10× faster than PostgreSQL; live endpoints answer in 2–7 ms (whole map included).

Full details: `backend/docs/testing.md` (every method with recorded results) and `backend/docs/performance.md`
(measurements and `EXPLAIN ANALYZE`).

## More documentation (in the repository)

- `backend/README.md`: every endpoint, robustness, tests, code layout
- `backend/docs/design.md`: design and decisions
- `redis/docs/modelo-de-claves.md`, `redis/docs/recetario-backend.md`: the Redis keys and how they are read

(Until PRs #14–#18 are merged these files are on the branch `feature/KAN-19-hardening`.)

Train data: *Origen de los datos: Renfe Operadora* (CC BY 4.0) · FGC (CC BY 4.0) · © OpenStreetMap contributors (ODbL).
