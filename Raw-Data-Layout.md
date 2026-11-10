## Raw data layout

This page describes the raw files exactly as the collector saved them. Nothing in this folder is ever modified. Cleaning writes to a separate folder.

### Folder tree

```
data/raw/
├── rt/                                   realtime snapshots
│   ├── renfe/<feed>/YYYY-MM-DD/HH/YYYYMMDDTHHMMSSZ.pb
│   └── fgc/<feed>/YYYY-MM-DD/HH/YYYYMMDDTHHMMSSZ.pb|.json
├── static/                               one folder per day
│   ├── renfe/YYYY-MM-DD/  fomento_transit.zip, google_transit.zip, estaciones.csv
│   ├── fgc/YYYY-MM-DD/    gtfs/*.txt, lineas-red-fgc.geojson, codigo-estaciones.csv
│   └── status/YYYY-MM-DD/complete        empty marker: that day's snapshot finished
├── osm/20261030T194003Z-catalonia-rail.json
├── manifest/YYYY-MM-DD.jsonl             one line per fetch attempt
└── state/last_hashes.json                collector's last SHA-256 per feed
```

- Every date and time in folder and file names is **UTC**. For example `rt/renfe/vehicle_positions/2026-11-05/12/20261105T120000Z.pb` is the 12:00 UTC (13:00 Madrid) snapshot of 5 Nov.
- The file name is the minute the collector **fetched** it, not the feed's own timestamp (see [Data quality](Data-Quality) for why these differ).

### The manifest

Each line of `manifest/YYYY-MM-DD.jsonl` is one JSON object per attempt. There are 55,220 lines in total.

| Field | Meaning |
|---|---|
| `time` | Minute of the attempt, UTC |
| `feed` | For example `renfe/vehicle_positions` or `static/renfe/fomento_transit.zip` |
| `result` | `stored` (new file written), `unchanged` (same content as the last stored file, nothing written) or `failed` |
| `http` | HTTP status, or `null` if the connection failed |
| `bytes` | Size of the response |
| `latency_ms` | Response time |
| `rate_remaining` | FGC API calls left today (`null` for RENFE) |
| `sha256` | Hash of the content |
| `path` | Stored file, only when `result` is `stored` |
| `error` | Error message, only when `result` is `failed` |

Examples:

```json
{"time": "2026-10-30T19:42:00Z", "feed": "renfe/trip_updates", "http": 200, "bytes": 24166, "latency_ms": 97, "rate_remaining": null, "sha256": "6d00…c9", "result": "stored", "path": "rt/renfe/trip_updates/2026-10-30/19/20261030T194200Z.pb"}
{"time": "2026-10-30T19:43:00Z", "feed": "renfe/alerts", "http": 200, "bytes": 42788, "latency_ms": 95, "rate_remaining": null, "sha256": "9ead…cc", "result": "unchanged"}
{"time": "2026-11-04T04:49:00Z", "feed": "renfe/trip_updates_LD", "http": null, "bytes": 0, "latency_ms": 4060, "rate_remaining": null, "result": "failed", "error": "[Errno 104] Connection reset by peer"}
```

| `result` | Count (whole collection) |
|---|---|
| `stored` | 44,640 |
| `unchanged` | 10,578 |
| `failed` | 2 |

> **Important for anyone reading the data:** an `unchanged` minute has no file, but it is **not** a gap. The state at that minute equals the last stored file. A loader must carry that state forward, or trains will seem to disappear and reappear. Only `failed` minutes are real gaps.

### What is inside each realtime feed

GTFS-RT files decode with the official bindings (`pip install gtfs-realtime-bindings`). The counts below come from the 2026-11-05 12:00Z snapshot.

| Feed | GTFS-RT version | Entities | Main fields | Example IDs |
|---|---|---|---|---|
| `renfe/vehicle_positions` | 2.0 | 389 | `trip_id`, lat/lon, `current_status` (`STOPPED_AT`, `IN_TRANSIT_TO`…), `stop_id`, vehicle `label`, `timestamp` | entity `VP_C1-23537`, trip `3008J23537C1`, label `C1-23537` |
| `renfe/trip_updates` | 2.0 | 397 | `trip_id`, trip-level `delay` (s), per-stop `arrival.delay`, cancellations | `TUUPDATE_3008J23537C1` (delay 960 s) |
| `renfe/alerts` | 2.0 | 68 | `informed_entity` (route), `active_period`, Spanish `description_text` | `AVISO_523988` |
| `renfe/vehicle_positions_LD` | 2.0 | 142 | `trip_id`, lat/lon, `vehicle.id`. **No per-vehicle timestamp.** | trip `1586212026-11-04` (date suffix) |
| `renfe/trip_updates_LD` | 2.0 | 183 | `trip_id`, `delay`, cancellations | trip `0019012026-11-05` (delay 660 s) |
| `fgc/vehicle_positions` | 2.0 | 52 | `trip_id`, lat/lon, `stop_id`, `occupancy_status` | trip `6c4bdae3…\|6a2dc6e202`, stop `PR2` |
| `fgc/trip_updates` | **1.0** | 57 | absolute arrival and departure times per stop (no `delay` field) | `S\|20261105\|…` |
| `fgc/alerts` | **1.0** | 331 | `informed_entity` (trip and stop), Catalan `header_text` | `OBSERVATIONS_M0095_CG` |

`fgc/posicionament` is JSON: `{"total_count": 53, "results": [ … ]}`, one record per train:

| Field | Meaning | Note |
|---|---|---|
| `id`, `ut`, `tipus_unitat` | Train and unit identifiers, unit type | |
| `lin`, `dir` | Line, direction | |
| `geo_point_2d` | `{lon, lat}` | |
| `origen`, `desti` | Origin and destination stations | |
| `properes_parades` | Next stops | A JSON **string** inside the JSON, which needs a second parse |
| `estacionat_a` | Station where the train is stopped | |
| `en_hora` | On time | The string `"True"`/`"False"`, not a boolean |
| `ocupacio_{mi,ri,m1,m2}_{percent,tram}` | Occupancy per car | Strings |

### Static files

| Source | Files per day | Notes |
|---|---|---|
| RENFE `fomento_transit.zip` | agency, calendar, routes, **shapes**, stops, stop_times (288 MB), transfers, trips | Cercanías, all of Spain |
| RENFE `google_transit.zip` | agency, calendar, calendar_dates, routes, stops, stop_times, trips | Long and medium distance. Lines are **padded with spaces to a fixed width**, so values must be trimmed. No shapes. |
| RENFE `estaciones.csv` | 1 | **Latin-1 (ISO-8859-1)**, `;` separator, every field quoted, CRLF |
| FGC `gtfs/` | agency, calendar_dates, feed_info, routes, **shapes**, stops, stop_times, trips | No `calendar.txt`, only `calendar_dates.txt` |
| FGC `codigo-estaciones.csv` | 1 | UTF-8 **with BOM**, `;` separator, numbers written as floats (`1.0`) |
| FGC `lineas-red-fgc.geojson` | 1 | 21 features, **all with empty geometry** |

Timetables change during the week, so every day was saved. Which day's file to use is decided by the date the realtime data belongs to.

| Snapshot day | Cercanías calendar covers | Long distance covers (from) | FGC version |
|---|---|---|---|
| 2026-11-02 | 1 Nov → 30 Nov | 31 Oct | 2026-10-27 |
| 2026-11-03 | 2 Nov → 1 Dec | 1 Nov | 2026-11-02 |
| 2026-11-04 | 4 Nov → 3 Dec | 3 Nov | 2026-11-02 |
| 2026-11-05 | 5 Nov → 4 Dec | 4 Nov | 2026-11-02 |
| 2026-11-06 | 5 Nov → 4 Dec | 5 Nov | 2026-11-02 |

- Over the 8 snapshot days, the Cercanías file had 6 different versions. `estaciones.csv` never changed.
- RENFE sometimes republished the previous day's file unchanged (on 2 Nov and 6 Nov).
- A file does not always cover days before its own date (the 4 Nov file starts on 4 Nov), so **always use the snapshot from the same day as the realtime data**.

### OpenStreetMap file
- Overpass JSON with base timestamp 2026-10-30T19:38:57Z, containing 9,774 elements, all `way`.
- Each way has its full geometry (a list of lat/lon points), bounds and tags. For example: `railway=rail`, `gauge=1668`, `electrified=contact_line`, `voltage=3000`, `maxspeed=140`, `operator=Adif`, `name=FFCC Cerbère - Barcelona`.
