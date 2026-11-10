## RENFE vs FGC

Catalonia has two main rail operators with open data. They publish different things, so the app uses **both**. Neither is missing positions: every train in both sources has coordinates.

### Comparison

| | RENFE Rodalies (Cercanías) | RENFE long and medium distance | FGC |
|---|---|---|---|
| Trains in Catalonia at once | about 95–100 | about 35 | about 53–55 |
| Position | every minute | every minute, with frequent GPS errors | `posicionament` about every 2 min; GTFS-RT every 5 min |
| Position timestamp | yes | **no** (feed header runs 1 h behind) | yes |
| Train status at a stop | `STOPPED_AT` / `IN_TRANSIT_TO` + `stop_id` | `stop_id` given, but only 204/241 match the timetable | `estacionat_a` + next stops |
| Delay | seconds, per trip and per stop | seconds, per trip and per stop | absolute times (delay = prediction − timetable); `posicionament` only says on time or late |
| Cancellations | yes | yes (657 of 906 trips cancelled in the 30 Oct sample, after the recent RENFE accident) | not checked yet |
| Alerts | Spanish, per route; **frozen until 4 Nov 16:49Z** | no separate feed (only the single RENFE `alerts` feed) | Catalan, per trip and per stop, **live all week** |
| Occupancy per car | no | no | **yes** |
| Origin, destination, next stops | from the timetable | from the timetable | given directly in the feed |
| Matches the timetable (GTFS) | trips 382/383, stops 381/383 | trips 241/241, stops 204/241 | **trips 52/52, stops 100%** |
| Line shapes for the map | `shapes.txt` | **none**, use OpenStreetMap tracks | `shapes.txt` (the lines GeoJSON has no geometry) |
| Main problems | `stop_id` lags behind; a third of trains report no movement | duplicate trains, GPS jumps, 1 h offset, no timestamp | updates only about every 2 min |

Counts come from samples on 30 Oct (evening) and 5 Nov (12:00Z). The *Data cleaning* page will give exact counts for the whole window.

### What each source adds to the app
- **RENFE Rodalies:** the core of the map. It has the most trains, positions every minute, exact delays and good links to the timetable.
- **RENFE long distance:** AVE, Alvia, Avant and MD trains crossing Catalonia. Useful, but it is the messiest source and needs the most cleaning.
- **FGC:** the cleanest source. It is the only one with **occupancy per car** and live alerts for the whole week, and its realtime IDs match its timetable perfectly.

### Linking the sources
- Each operator has its **own** GTFS timetable and its own station codes. A station served by both (for example Barcelona Plaça Catalunya) appears twice, with different IDs.
- Linking stations across operators is a cleaning step (by name and distance). It is not given by the data.
- FGC's trip IDs look scrambled (`6c4bdae3…|6a2dc6e202`), but they are simply FGC's own IDs, and they match FGC's `trips.txt` exactly.
