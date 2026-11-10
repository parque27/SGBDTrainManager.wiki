## Data quality

Known problems in the raw data, and how cleaning must treat each one. The numbers come from samples (Friday 30 Oct evening and Thursday 5 Nov 12:00Z). The *Data cleaning* page will give exact counts over the whole window.

**Ground rules for cleaning**
1. **The raw files are never changed.** Cleaning reads them and writes new files.
2. **Flag, don't delete.** A suspicious row gets a quality flag and stays in the clean data. The app decides what to hide, and we can always count what was flagged.
3. **A train that does not move is real data.** Trains stop at stations, wait at signals, break down or are held during incidents. A stopped train is exactly what an incident looks like, so it must never be removed as "noise".

### Positions

| Problem | Evidence | How cleaning treats it |
|---|---|---|
| **GPS jumps** | 0.5% of Cercanías and 3–4% of long-distance one-minute moves imply more than 350 km/h. Some jump over 100 km and come back a minute later. | A point is a GPS jump only if **both** are true: (1) the speed from the last good point is impossible (over 350 km/h; the fastest trains in Spain run at about 300–310 km/h), and (2) the train **returns** next to its previous path afterwards (a spike out and back). Such points are flagged `gps_jump` and not drawn on the map. A big move that does not come back (for example after a long gap) is flagged `relocated` and kept. |
| **Stopped trains** | About a third of Cercanías trains (123 of 390) did not move at all over 11 minutes on a Friday evening. | **Kept as valid.** A run of identical positions is recorded as a stop with a start, end and duration. Only `IN_TRANSIT_TO` with no movement for a long time is worth marking as a *possible* incident, and only together with other evidence (delay growing, alert, cancellation). |
| **Lagging `stop_id`** | Cercanías train R1-25785 stayed `IN_TRANSIT_TO` the stop it had just left for 4 minutes. | Trust the coordinates for where the train is. Use `stop_id` and status as hints only. |
| **Missing positions** | 380/383 Cercanías and 241/241 long-distance vehicles had coordinates. | Rows without coordinates are kept for status and delay, but are not drawn. |

### Repeated data

There are three different kinds of repetition. They must not be confused.

| Kind | What it is | How cleaning treats it |
|---|---|---|
| **Unchanged minutes** | The feed content was identical to the previous minute, so no file was stored (manifest `unchanged`). | Carry the last state forward for that minute, marked as carried forward. Never treat it as "train disappeared". |
| **Duplicate long-distance trains** | One physical train appears under 2–3 `trip_id`s at the same position (223 rows were 164 trains). | Count trains by `vehicle.id`, not by row: one row per vehicle per minute, keeping the list of its `trip_id`s. |
| **Same position minute after minute** | The train really did not move. | **Not a duplicate.** Keep it: it is a stop (see above). |

### Time

| Problem | Evidence | How cleaning treats it |
|---|---|---|
| **Long-distance clock offset** | The `vehicle_positions_LD` header timestamp runs about **1 hour behind** the other feeds, and its vehicles have **no** timestamp of their own. | Use the minute the file was fetched (its file name) as the observation time for long-distance positions, not the feed header. |
| **Frozen RENFE alerts** | `renfe/alerts` was stuck on the same content (header about 23.5 days old) until **2026-11-04 16:49Z**, then changed almost every minute. | Alerts before that moment are kept, but marked as not live. Alert analysis only uses data after it. FGC alerts are not affected. |
| **FGC update rate** | `posicionament` changed on only about 40–47% of one-minute polls, so it updates about every 2 minutes. | Carry the last position forward between updates. Speeds are computed between real updates, not between minutes. |
| **Two failed minutes** | `trip_updates_LD` at 2026-11-04 04:49Z and 2026-11-05 07:40Z. | Real gaps: carry the previous state forward and mark them. |

### Identifiers and joins

| Problem | Evidence | How cleaning treats it |
|---|---|---|
| Placeholder stop | Cercanías `stop_id` `00000` | Treat as "no stop". |
| Date inside long-distance `trip_id` | `0518112026-10-29` = train `05181` + date | Split it into train number and service date. |
| Line inside Cercanías `vehicle.label` | `C1-23537-PLATF.(3)` = line C1, train 23537, platform 3 | Parse line, train number and platform. |
| Long-distance stops that don't match | Only 204/241 stop IDs match the timetable | Fall back to the nearest station by coordinates. |
| Timetables change by day | The Cercanías file had 6 versions in 8 days | Join each minute to the timetable snapshot of the same day. See [Raw data layout](Raw-Data-Layout). |

### File formats

| File | Problem |
|---|---|
| RENFE `estaciones.csv` | Latin-1 encoding, `;` separator, all fields quoted |
| RENFE `google_transit.zip` | Lines padded with spaces to a fixed width. `calendar.txt` and `trips.txt` have exactly the same size by coincidence; their content is different. |
| FGC `codigo-estaciones.csv` | UTF-8 with BOM; integers written as `1.0` |
| FGC `posicionament` JSON | `properes_parades` is JSON inside a string; `en_hora` and occupancy values are strings |
| FGC `lineas-red-fgc.geojson` | Every geometry is empty, so use FGC `shapes.txt` instead |
| FGC GTFS-RT | `trip_updates` and `alerts` use GTFS-RT 1.0. Trip updates give absolute times, not delays. |

### Context: cancellations
`trip_updates_LD` marked 657 of 906 long-distance trips as cancelled (30 Oct sample). This follows the recent RENFE accident and is **real**, not a data error.
