# Data

Five weekdays of real train activity in Catalonia (Monday 2 to Friday 6 November 2026), minute by minute, from the open feeds of RENFE and FGC. The clean files are in the repository's [`data/`](https://github.com/parque27/SGBDTrainManager/tree/feature/data-etl/data) folder. Every column is described in the [Data dictionary](Data-Dictionary). To load it into PostgreSQL, see [Getting the database running](Getting-the-database-running).

## Part 1: how the data was obtained

### Sources

| Source | What we took | Licence |
|---|---|---|
| RENFE ([data.renfe.com](https://data.renfe.com), [gtfsrt.renfe.com](https://gtfsrt.renfe.com)) | Realtime feeds (GTFS-RT): positions, trip updates, alerts, for Rodalies and for long/medium distance. Timetables (GTFS) and the station list. | CC BY 4.0 |
| FGC ([dadesobertes.fgc.cat](https://dadesobertes.fgc.cat)) | Its own positions feed (with occupancy per car), its GTFS-RT feeds and its timetable. | CC BY 4.0 |
| OpenStreetMap | Railway track geometry and the Catalonia boundary. | ODbL |

### Recording

- Window: Monday 2 November 00:00 to Saturday 7 November 00:00, Madrid time (`2026-11-01T23:00Z` to `2026-11-06T23:00Z`).
- A collector program downloaded every feed once a minute (the FGC GTFS-RT feeds every 5 minutes) and saved the raw files without changing them.
- The feeds only show the current moment. There is no archive, so the history exists only because we recorded it.
- Coverage: 47,520 downloads in the window, 2 failed (2 missing minutes of one RENFE feed). No other gaps.
- The recording covers all of Spain. The clean data keeps Catalonia plus a 10 km border.

### Problems found and how they were fixed

| Problem | Fix |
|---|---|
| GPS errors: trains jumping to a station far away, or out and back in one minute | Detected by speed (limits: Rodalies 220 km/h, long distance 350, FGC 160), corrected and flagged with `position_fixed`. The original value is kept in `data_issues`. |
| Slow refresh: the long-distance feed updates a train only every few minutes, FGC about every 2 minutes | Frozen positions that then jump are smoothed. Repeated minutes are flagged `carried_forward`, so they are not mistaken for stops. |
| Duplicates: one long-distance train under 2 or 3 trip ids, regional trains in both RENFE feeds | Merged into one train; the long-distance copy of regional trains is dropped. |
| Frozen alerts: the RENFE alerts feed showed a weeks-old snapshot until 4 November 16:49 UTC | Those alerts are kept with `live = false`. |
| Same raw trip id on different days | `trip_id` includes the date: `renfe:<id>@2026-11-03`. |
| RENFE delays near midnight computed against the wrong day | Shifted by one day; impossible values left empty. |

### All of Spain vs Catalonia

| | All of Spain (recorded) | Catalonia (in `data/`) |
|---|---:|---:|
| Train positions (one per train per minute) | 3,011,484 | 978,960 |
| Rodalies trains | 20,501 | 4,493 |
| Long-distance trains | 1,034 | 289 |
| FGC runs | 3,670 | 3,670 |
| Positions fixed: Rodalies | 3.5% | 2.1% |
| Positions fixed: long distance | 16.9% | 14.5% |
| Positions fixed: FGC | 0.3% | 0.3% |

Positions linked to a timetabled trip in Catalonia: Rodalies 99.97%, FGC 99.8%, long distance 97.1%.

### Credits

- RENFE: *Origen de los datos: Renfe Operadora*, CC BY 4.0.
- FGC: Ferrocarrils de la Generalitat de Catalunya, CC BY 4.0.
- Tracks and boundary: © OpenStreetMap contributors, ODbL 1.0.

The data has been cleaned and transformed. The sources do not endorse this project and do not guarantee accuracy.

## Part 2: the `data/` folder

```
data/
├── README.md            start here
├── schema.csv           every column: type, unit, meaning, links
├── manifest.csv         rows, size and checksum of each file
├── catalonia.geojson    the boundary used, for maps
├── LICENSE-DATA.md
├── load/                scripts to load everything into PostGIS
├── network/             stations, routes, trips, stop_times, shapes, tracks
├── realtime/            positions (one file per day), trip_delays, stop_arrivals,
│                        cancellations, alerts, alert_targets, occupancy
└── events/              stops, incidents, data_issues
```

| File | Rows | What it is |
|---|---:|---|
| `network/stations` | 412 | RENFE and FGC stations |
| `network/routes` | 219 | Lines |
| `network/trips` | 19,667 | Timetabled runs, 2 to 6 November |
| `network/stop_times` | 231,602 | Timetabled stops of each trip |
| `network/shapes` | 75 | Line shapes from the timetables |
| `network/tracks` | 9,774 | Railway tracks from OpenStreetMap |
| `realtime/positions/<day>` | 978,960 | One row per train per minute (5 files, about 196,000 rows each) |
| `realtime/trip_delays` | 1,197,132 | Delay of each trip per minute |
| `realtime/stop_arrivals` | 172,351 | Observed arrival at each stop |
| `realtime/cancellations` | 5,758 | Cancelled or partly cancelled trips |
| `realtime/alerts` | 494 | Service alerts |
| `realtime/alert_targets` | 2,123 | What each alert applies to |
| `realtime/occupancy` | 337,874 | FGC occupancy per car per minute |
| `events/stops` | 55,787 | Every time a train stood still for 2 minutes or more |
| `events/incidents` | 648 | Unexpected stops, cancellations and alerts |
| `events/data_issues` | 28,100 | Every position the cleaning changed, with the original values |

### Conventions

- Plain CSV, most files gzipped. Times are UTC (`2026-11-05T07:00:00Z`). Madrid is UTC+1 in November.
- Empty means unknown. There are no 0 or -1 placeholders.
- IDs are text with the operator in front: `renfe:...` or `fgc:...`.
- `trip_id` is one run on one day: `<operator>:<raw id>@<service date>`.
- `train_id`: Rodalies, the running train; long distance, the train number (it repeats every day); FGC, one run of the timetable, not a physical unit (the unit is `vehicle_id`).
- Coordinates are WGS84 (`lat`, `lon`); lines are WKT text.

### How the files link

```mermaid
erDiagram
    routes ||--o{ trips : route_id
    trips ||--o{ stop_times : trip_id
    stations ||--o{ stop_times : station_id
    trips ||--o{ positions : trip_id
    trips ||--o{ trip_delays : trip_id
    trips ||--o{ stop_arrivals : trip_id
    trips ||--o{ cancellations : trip_id
    alerts ||--o{ alert_targets : alert_id
    positions }o--o{ stops : train_id
    positions }o--o{ incidents : train_id
    positions }o--o{ occupancy : train_id
```

The full diagram is in `data/README.md`.

### Three columns worth knowing

- **`position_fixed`** (positions): the cleaning corrected this position because the original was impossible. The original is in `events/data_issues`.
- **`movement`** (positions): `moving`, `stopped_station` (still for 2 minutes or more near a station; `station_id` says which) or `stopped_line` (still between stations).
- **Incidents** (`events/incidents`) are our interpretation, with an `evidence` column. 648 in total:
  - 21 unexpected stops: a stop of 5 minutes or more between stations, not explained by a stale feed, a usual waiting point or a daily pattern;
  - 514 cancellations, reported by the feed or seen as skipped stops;
  - 113 alerts that announce a disruption.

  Delays are not incidents: they are data in `trip_delays`, `stop_arrivals` and `positions.delay_s`.

More surprises, such as the long-distance feed marking most trips as cancelled, are listed in `data/README.md` under "Things that will surprise you".
