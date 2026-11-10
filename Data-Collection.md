## Data collection

RENFE's and FGC's realtime feeds only publish the **current** state of the network, and no historical archive exists. To show "any train at any moment", we recorded the feeds ourselves, minute by minute, for a fixed period. The app works on that fixed recording, and does not fetch data while it runs.

Sources, URLs and licences are on [Data sources](Data-Sources). The file layout is on [Raw data layout](Raw-Data-Layout), and known problems with the data are on [Data quality](Data-Quality).

### Collection window

| | Madrid time (CET) | UTC |
|---|---|---|
| **Official window start** | Mon 2 Nov 2026, 00:00 | 2026-11-01T23:00Z |
| **Official window end** (exclusive) | Sat 7 Nov 2026, 00:00 | 2026-11-06T23:00Z |
| Length | 5 days = 7,200 minutes | |
| First file collected (test runs) | Fri 30 Oct 2026, 20:42 | 2026-10-30T19:42Z |
| Last file collected | Sat 7 Nov 2026, 00:19 | 2026-11-06T23:19Z |

**Why 5 days of weekdays, every minute?**
- One snapshot per minute is enough to follow a train between stations and to spot incidents (stops, delays, cancellations), and it keeps the dataset small enough for a minimal MVP.
- 5 weekdays give a full working-week pattern (rush hours, nights) while keeping the database at about 1–1.5 million position rows for Catalonia.
- The weekend before the window was used to test the collector. Its data is kept as an extra sample, but it has gaps (the PC was not on the whole time), so the app uses the official window only.

### Timeline

| Date (2026) | Step |
|---|---|
| Fri 30 Oct | Sources surveyed and measured. Collector built and tested. OpenStreetMap tracks downloaded. First files at 19:42Z. |
| Sat 31 Oct – Sun 1 Nov | Trial runs: restarts, FGC rate limit and disk use checked. Window shortened from 7 to 5 days. |
| Mon 2 Nov – Fri 6 Nov | **Official window.** The collector runs continuously as a background service. A health check runs daily. |
| Wed 4 Nov, 16:49Z | RENFE's `alerts` feed comes back to life after being frozen for about 23 days (see [Data quality](Data-Quality)). |
| Sat 7 Nov, 00:19 local | Collection stopped. |

### How the collector works

The collector is a small Python program (standard library only) that runs as a background service in WSL2. It **only saves raw files**. It never parses, filters or loads data into a database, so a bug in later stages can never damage the recording.

```
every minute (aligned to the clock)
 ├─ fetch each feed that is due        (RENFE + FGC posicionament: every 60 s, FGC GTFS-RT: every 300 s)
 ├─ compare its SHA-256 with the last stored copy
 │    ├─ different → write the file:  rt/<source>/<feed>/<day>/<hour>/<UTC time>.pb|json
 │    └─ identical → write nothing (result "unchanged")
 └─ append one line per attempt to manifest/<day>.jsonl
once a day   → download the static files (GTFS, stations)
once         → download OpenStreetMap track geometry
```

| Rule | Why |
|---|---|
| All times are UTC, and files are stored exactly as received | No time zone or parsing mistakes at collection time |
| Write to a temporary file, then rename | A crash can never leave a half-written file |
| One manifest line for **every** attempt (time, feed, HTTP status, bytes, SHA-256, latency, path, error) | We can prove coverage, and tell "nothing changed" apart from "fetch failed" |
| Identical content is not stored again | Frozen feeds don't waste disk space (about 10,600 attempts were "unchanged") |
| All feeds are fetched in parallel, with a 20 s timeout | One slow server can't delay the others |
| A failed fetch is retried once after 5 s | Absorbs short network errors |
| Non-200 answers and empty bodies are logged, not stored | Bad responses never enter the data |
| FGC feeds pause below 200 remaining API calls | FGC allows **5,000 calls per day** (reset 00:00 UTC). The schedule used about 2,300 a day; the lowest remaining count seen was 2,684. |
| FGC file URL looked up again after a 404 | FGC's GTFS-RT files move to new URLs |
| Static snapshot runs when today's copy is missing (normally 04:00Z), with an hourly retry | Timetables change from day to day |
| `check` command: per-feed success rate, gaps, unchanged count, FGC calls left, free disk | Daily health check during the window |

### Results

Inside the official window:

| Measure | Value |
|---|---|
| Realtime fetch attempts | **47,520** (7,200 for each 60 s feed, 1,440 for each 300 s feed) |
| Failed attempts | **2**, both `trip_updates_LD` (connection reset, 2026-11-04 04:49Z and 2026-11-05 07:40Z) |
| Missing minutes in any other feed | **0** |
| Files stored | 38,680 realtime files, 744 MiB |
| Attempts with unchanged content | 8,838 |
| Daily static snapshots | 1 per day, every day, all complete |

Whole collection, including the trial weekend:

| Part | Files | Size on disk |
|---|---|---|
| `rt/` realtime snapshots | 44,536 | 928 MB |
| `static/` daily timetables and stations | 112 | 187 MB |
| `manifest/` attempt log | 8 | 16 MB |
| `osm/` track geometry | 1 | 8.9 MB |
| **Total** | **44,658** | **1.1 GB** (about 71 MB compressed with zstd) |

Per feed:

| Feed | Files (whole collection) | Files in window | Size | Note |
|---|---|---|---|---|
| `renfe/vehicle_positions` | 8,351 | 7,200 | 210 MB | Changes every minute |
| `renfe/trip_updates` | 8,351 | 7,200 | 183 MB | Changes every minute |
| `renfe/trip_updates_LD` | 8,339 | 7,188 | 115 MB | 2 failed minutes |
| `renfe/vehicle_positions_LD` | 7,982 | 6,831 | 88 MB | Sometimes unchanged for a minute |
| `renfe/alerts` | 3,262 | 3,241 | 99 MB | Frozen until 4 Nov 16:49Z |
| `fgc/posicionament` | 3,457 | 2,916 | 125 MB | Changes about every 2 minutes |
| `fgc/alerts` | 1,599 | 1,369 | 72 MB | Every 5 minutes |
| `fgc/trip_updates` | 1,597 | 1,367 | 30 MB | Every 5 minutes |
| `fgc/vehicle_positions` | 1,598 | 1,368 | 11 MB | Every 5 minutes |

A feed with fewer files than minutes is **not** missing data: the manifest records those minutes as "unchanged", so the state at that minute equals the last stored file.

### Where the data is
- The raw data is kept outside the code repository by the data owner. It is the only copy of the recording and can never be collected again, so it is treated as read-only.
- How the team gets a copy (download link or archive) is still to be decided.
- The collector itself is not part of the app repository. It was a one-off tool, and the data owner keeps it. Ask in the group if you need to re-run it.

### Next step
Cleaning, filtering to Catalonia and loading into PostgreSQL/PostGIS will be documented on a separate *Data cleaning* page once that stage is built.
