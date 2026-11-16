# Data dictionary

Every column of every file in `data/`, generated from `data/schema.csv`. Key = part of the file's natural key (the columns that identify a row). Links to = the file and column this ID points at. Empty values mean unknown.

Files: [network/stations.csv.gz](#networkstationscsvgz) · [network/routes.csv](#networkroutescsv) · [network/trips.csv.gz](#networktripscsvgz) · [network/stop_times.csv.gz](#networkstop_timescsvgz) · [network/shapes.csv.gz](#networkshapescsvgz) · [network/tracks.csv.gz](#networktrackscsvgz) · [realtime/positions/*.csv.gz](#realtimepositionscsvgz) · [realtime/trip_delays.csv.gz](#realtimetrip_delayscsvgz) · [realtime/stop_arrivals.csv.gz](#realtimestop_arrivalscsvgz) · [realtime/cancellations.csv](#realtimecancellationscsv) · [realtime/alerts.csv](#realtimealertscsv) · [realtime/alert_targets.csv](#realtimealert_targetscsv) · [realtime/occupancy.csv.gz](#realtimeoccupancycsvgz) · [events/stops.csv.gz](#eventsstopscsvgz) · [events/incidents.csv](#eventsincidentscsv) · [events/data_issues.csv.gz](#eventsdata_issuescsvgz)

## network/stations.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `station_id` | text |  | yes |  | Station id, operator-prefixed (`renfe:...` or `fgc:...`). RENFE uses its 5-digit code, FGC its 2-letter code. |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `code` | text |  |  |  | The operator's own station code, without prefix. |
| `name` | text |  |  |  | Station name from the operator's timetable (GTFS stops.txt). |
| `lat` | double precision | degrees |  |  | Latitude, WGS84 (SRID 4326), 6 decimals. |
| `lon` | double precision | degrees |  |  | Longitude, WGS84 (SRID 4326), 6 decimals. |
| `municipality` | text |  |  |  | Municipality from RENFE's station list (estaciones.csv). Empty when unknown, always for FGC. |
| `province` | text |  |  |  | Province from RENFE's station list (estaciones.csv). Empty when unknown, always for FGC. |
| `interchange_id` | text |  |  |  | Shared by stations of different operators that are the same place (same normalised name, within 300 m). Empty when there is no counterpart. |
| `source` | text |  |  |  | Timetable file the station comes from: `renfe_gtfs` or `fgc_gtfs`. |

## network/routes.csv

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `route_id` | text |  | yes |  | Route (line) id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `service` | text |  |  |  | `rodalies`, `regional`, `long_distance` or `fgc`. |
| `short_name` | text |  |  |  | Public line name, for example `R1`, `S1` or `REGIONAL`. |
| `long_name` | text |  |  |  | Route description, usually its end stations. |
| `color` | text |  |  |  | Line colour as 6 hex digits without `#`. |

## network/trips.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `trip_id` | text |  | yes |  | Run id `<operator>:<raw trip id>@<service date>`. Raw timetable ids repeat on several days, so the service date is part of the id. |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `route_id` | text |  |  | `routes.route_id` | Route (line) id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `service_date` | date |  |  |  | Madrid calendar date the timetable runs on. |
| `train_number` | text |  |  |  | Public train number (RENFE). Empty for FGC. |
| `headsign` | text |  |  |  | Destination shown on the train. |
| `direction_id` | integer |  |  |  | GTFS direction, 0 or 1. |
| `shape_id` | text |  |  | `shapes.shape_id` | Route shape. Empty when the timetable has none (RENFE long distance has no shapes). |
| `timetable_snapshot` | date |  |  |  | Date of the GTFS snapshot used (the same day as service_date). |
| `source_trip_id` | text |  |  |  | Trip id exactly as in the operator's GTFS trips.txt, without prefix or date. |
| `feed` | text |  |  |  | Timetable file: `cercanias` (RENFE Cercanias GTFS), `ld` (RENFE long/medium distance GTFS) or `fgc`. |

## network/stop_times.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `trip_id` | text |  | yes | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `stop_sequence` | integer |  | yes |  | Order of the stop within the trip (GTFS stop_sequence, increasing, not always 1, 2, 3). |
| `station_id` | text |  |  | `stations.station_id` | Station id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `arrival_time` | timestamptz |  |  |  | Timetabled arrival, UTC, ISO 8601 with Z. Converted from GTFS local time, including times after 24:00. |
| `departure_time` | timestamptz |  |  |  | Timetabled departure, UTC, ISO 8601 with Z. |
| `inside_boundary` | boolean |  |  |  | true when the station lies inside the buffered Catalonia boundary. |

## network/shapes.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `shape_id` | text |  | yes |  | Shape id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `geometry_wkt` | text |  |  |  | WKT LINESTRING or MULTILINESTRING, lon lat order, SRID 4326. |

## network/tracks.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `way_id` | text |  | yes |  | OpenStreetMap way id, `osm:<id>`. |
| `railway` | text |  |  |  | OpenStreetMap railway tag: `rail`, `narrow_gauge`, `subway` or `tram`. |
| `name` | text |  |  |  | Line name from OpenStreetMap. |
| `infrastructure_operator` | text |  |  |  | OpenStreetMap operator tag: who manages the track (for example Adif or FGC), not the train operator. Replaces the spec's `operator` column to avoid that confusion. |
| `gauge` | text | mm |  |  | Track gauge as tagged, for example `1668`; can list several values separated by `;`. |
| `electrified` | text |  |  |  | OpenStreetMap electrified tag, for example `contact_line` or `no`. |
| `voltage` | text | V |  |  | Electrification voltage as tagged. |
| `maxspeed_kmh` | integer | km/h |  |  | Speed limit as tagged. |
| `usage` | text |  |  |  | OpenStreetMap usage tag: `main`, `branch`, `industrial`, `freight` or `tourism`. |
| `geometry_wkt` | text |  |  |  | WKT LINESTRING, lon lat order, SRID 4326. |

## realtime/positions/*.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `time` | timestamptz |  | yes |  | Minute of the observation, UTC, ISO 8601 with Z. |
| `train_id` | text |  | yes |  | Train: Rodalies `renfe:<trip>` (one running train), long distance `renfe:<train number>`, FGC `fgc:<record id>` (one run of the timetable, not a physical unit). With time, the natural key. |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `vehicle_id` | text |  |  |  | Vehicle as published: RENFE vehicle id, FGC unit (`ut`). Empty when not published. |
| `trip_id` | text |  |  | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `other_trip_ids` | text |  |  |  | Long distance only: other trip ids the same train was published under in the same minute, `;`-separated. |
| `route_id` | text |  |  | `routes.route_id` | Route (line) id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `lat` | double precision | degrees |  |  | Latitude, WGS84 (SRID 4326), 6 decimals. |
| `lon` | double precision | degrees |  |  | Longitude, WGS84 (SRID 4326), 6 decimals. |
| `movement` | text |  |  |  | `moving`, `stopped_station` (still within the station radius) or `stopped_line` (still between stations). |
| `station_id` | text |  |  | `stations.station_id` | Station the train is stopped at; only when movement is `stopped_station`. |
| `next_station_id` | text |  |  | `stations.station_id` | Next station as published by the feed. It can lag behind the train. |
| `delay_s` | integer | s |  |  | Delay of the trip in this minute (positive = late). Empty when not reported. |
| `speed_kmh` | double precision | km/h |  |  | Average speed since the train's previous observed position. Empty when the row is not a new observation or starts a track (the train's first row, after more than 10 min absent, or at a `track_split` in data_issues). |
| `position_fixed` | boolean |  |  |  | true when cleaning corrected this position; the original is in data_issues. |
| `carried_forward` | boolean |  |  |  | true when the row repeats the previous minute's state because the feed did not change or could not be fetched. |
| `feed` | text |  |  |  | Realtime feed the train comes from: `rodalies` (RENFE Cercanias/Rodalies feed, which also carries the regional lines), `ld` (RENFE long and medium distance feed) or `fgc` (FGC positions). |
| `raw_trip_id` | text |  |  |  | Trip id exactly as the realtime feed published it (long distance ids embed a date that can differ from the timetable's). |

## realtime/trip_delays.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `time` | timestamptz |  | yes |  | Minute, UTC, ISO 8601 with Z. |
| `trip_id` | text |  | yes | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). Long-distance trips missing from the Catalan timetable keep the same id form but have no trips row. |
| `delay_s` | integer | s |  |  | Delay, positive = late. Empty for `fgc_flag` rows. |
| `source` | text |  |  |  | `renfe_trip` (RENFE trip delay), `renfe_stop` (RENFE stop delay), `fgc_computed` (FGC predicted minus timetabled time at the next stop) or `fgc_flag` (only FGC's on-time flag). |
| `on_time` | boolean |  |  |  | FGC on-time flag (`en_hora`), only on `fgc_flag` rows. |

## realtime/stop_arrivals.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `trip_id` | text |  | yes | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `stop_sequence` | integer |  | yes |  | Stop order, as in stop_times. |
| `station_id` | text |  |  | `stations.station_id` | Station id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `scheduled_arrival` | timestamptz |  |  |  | Timetabled arrival, UTC, ISO 8601 with Z. |
| `observed_arrival` | timestamptz |  |  |  | Last prediction published before the train passed the stop, UTC, ISO 8601 with Z. |
| `delay_s` | integer | s |  |  | observed_arrival minus scheduled_arrival. |
| `skipped` | boolean |  |  |  | true when the feed marked the stop as skipped. |

## realtime/cancellations.csv

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `trip_id` | text |  | yes | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `service_date` | date |  |  |  | Madrid calendar date of the trip. |
| `scope` | text |  |  |  | `trip` (whole trip) or `partial` (some stops skipped). |
| `first_seen` | timestamptz |  |  |  | First minute the feed reported it, UTC, ISO 8601 with Z. Empty for `not_reported`. |
| `last_seen` | timestamptz |  |  |  | Last minute the feed reported it, UTC, ISO 8601 with Z. Empty for `not_reported`. |
| `evidence` | text |  |  |  | `feed_canceled` (the feed said so), `stops_skipped` (the feed skipped at least one stop) or `not_reported` (timetabled but never seen in any feed: low confidence). |

## realtime/alerts.csv

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `alert_id` | text |  | yes |  | Alert id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `first_seen` | timestamptz |  |  |  | First minute the alert was in the feed, UTC, ISO 8601 with Z. |
| `last_seen` | timestamptz |  |  |  | Last minute the alert was in the feed, UTC, ISO 8601 with Z. |
| `active_start` | timestamptz |  |  |  | Start of the period the alert says it applies to, UTC, ISO 8601 with Z. |
| `active_end` | timestamptz |  |  |  | End of that period, UTC, ISO 8601 with Z. Empty when open. |
| `header` | text |  |  |  | Alert title. RENFE publishes none. |
| `description` | text |  |  |  | Alert text. |
| `language` | text |  |  |  | Language of header and description: `ca` or `es`. |
| `live` | boolean |  |  |  | false for RENFE alerts first seen before 2026-11-04T16:49Z, when that feed was frozen. |

## realtime/alert_targets.csv

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `alert_id` | text |  |  | `alerts.alert_id` | Alert. |
| `route_id` | text |  |  | `routes.route_id` | Route (line) id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `station_id` | text |  |  | `stations.station_id` | Station id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `trip_id` | text |  |  | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |

## realtime/occupancy.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `time` | timestamptz |  | yes |  | Minute, UTC, ISO 8601 with Z. |
| `train_id` | text |  | yes | `positions.train_id` | Train id as in positions.train_id (Rodalies: the trip; long distance: the train number; FGC: the run). Not unique per day: group by trip_id for one run. |
| `car` | text |  | yes |  | FGC car position code: `mi`, `ri`, `m1` or `m2`. |
| `occupancy_pct` | integer | % |  |  | Occupancy of the car. |
| `level` | integer |  |  |  | FGC occupancy band (`tram`), 1 = low to 3 = high. |

## events/stops.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `stop_event_id` | text |  | yes |  | `<train_id>:<start>`. |
| `train_id` | text |  |  | `positions.train_id` | Train id as in positions.train_id (Rodalies: the trip; long distance: the train number; FGC: the run). Not unique per day: group by trip_id for one run. |
| `trip_id` | text |  |  | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `kind` | text |  |  |  | `station` (within the station radius) or `line` (between stations). |
| `station_id` | text |  |  | `stations.station_id` | Station, when kind is `station`. |
| `start` | timestamptz |  |  |  | First minute stopped, UTC, ISO 8601 with Z. |
| `end` | timestamptz |  |  |  | Last minute stopped, UTC, ISO 8601 with Z. `end` is a reserved word in SQL: write "end". |
| `duration_s` | integer | s |  |  | end minus start. |
| `lat` | double precision | degrees |  |  | Latitude, WGS84 (SRID 4326), 6 decimals. |
| `lon` | double precision | degrees |  |  | Longitude, WGS84 (SRID 4326), 6 decimals. |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `feed` | text |  |  |  | Realtime feed the train comes from: `rodalies` (RENFE Cercanias/Rodalies feed, which also carries the regional lines), `ld` (RENFE long and medium distance feed) or `fgc` (FGC positions). |

## events/incidents.csv

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `incident_id` | text |  | yes |  | `<type>:<n>`. |
| `type` | text |  |  |  | `unexpected_stop`, `cancellation` or `alert`. Alerts: every RENFE alert and FGC `INCIDENCE_*`; FGC `OBSERVATIONS_*` timetable notes are only in alerts. |
| `start` | timestamptz |  |  |  | Start, UTC, ISO 8601 with Z. Cancellations: the timetabled start of the trip. |
| `end` | timestamptz |  |  |  | End, UTC, ISO 8601 with Z. Cancellations: the timetabled end, which can be after the 5-day window. `end` is a reserved word in SQL: write "end". |
| `operator` | text |  |  |  | Train operator: `renfe` or `fgc`. |
| `route_id` | text |  |  | `routes.route_id` | Route (line) id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `trip_id` | text |  |  | `trips.trip_id` | Run of a timetabled trip, `<operator>:<raw trip id>@<service date>` (see trips.trip_id). |
| `train_id` | text |  |  | `positions.train_id` | Train id as in positions.train_id (Rodalies: the trip; long distance: the train number; FGC: the run). Not unique per day: group by trip_id for one run. |
| `station_id` | text |  |  | `stations.station_id` | Station id, operator-prefixed (`renfe:...` or `fgc:...`). |
| `lat` | double precision | degrees |  |  | Latitude, WGS84 (SRID 4326), 6 decimals. |
| `lon` | double precision | degrees |  |  | Longitude, WGS84 (SRID 4326), 6 decimals. |
| `details` | text |  |  |  | Human-readable explanation. |
| `related_alert_id` | text |  |  | `alerts.alert_id` | A live alert that matches the incident; for alerts, the alert itself. |
| `evidence` | text |  |  |  | Why it is an incident: `positions` (unexpected stops), `feed_canceled` or `stops_skipped` (cancellations), `live` or `not_live` (alerts). |

## events/data_issues.csv.gz

| Column | Type | Unit | Key | Links to | Description |
|---|---|---|---|---|---|
| `time` | timestamptz |  | yes |  | Minute, UTC, ISO 8601 with Z. |
| `train_id` | text |  | yes | `positions.train_id` | Train id as in positions.train_id (Rodalies: the trip; long distance: the train number; FGC: the run). Not unique per day: group by trip_id for one run. Empty for `failed_minute`. |
| `issue` | text |  | yes |  | `station_fallback`, `spike`, `frozen`, `unexplained_jump`, `duplicate_merged`, `track_split` (the train reappeared too far away to be the same run: a new track starts, position kept) or `failed_minute`. |
| `original_lat` | double precision | degrees |  |  | Latitude as published. |
| `original_lon` | double precision | degrees |  |  | Longitude as published. |
| `fixed_lat` | double precision | degrees |  |  | Latitude after fixing (as in positions). Empty when the row was dropped. |
| `fixed_lon` | double precision | degrees |  |  | Longitude after fixing. Empty when the row was dropped. |
| `note` | text |  |  |  | Explanation for `duplicate_merged`, `track_split` and `failed_minute`. |
| `feed` | text |  |  |  | Realtime feed the train comes from: `rodalies` (RENFE Cercanias/Rodalies feed, which also carries the regional lines), `ld` (RENFE long and medium distance feed) or `fgc` (FGC positions). For `failed_minute`, the raw feed that could not be fetched. |
