## Data sources

OCEMT uses open data from three providers: **RENFE** (Rodalies/Cercanías, long and medium distance), **FGC** (Ferrocarrils de la Generalitat de Catalunya) and **OpenStreetMap** (track geometry). Everything was downloaded as raw files during a fixed collection window. See [Data collection](Data-Collection).

### Realtime feeds

All RENFE feeds are [GTFS-Realtime](https://gtfs.org/documentation/realtime/reference/) Protocol Buffers (`.pb`), with no authentication. FGC feeds come from FGC's open data portal (Opendatasoft Explore API v2.1).

| Provider | Feed | Content | Format | Polled every | URL |
|---|---|---|---|---|---|
| RENFE | `vehicle_positions` | Rodalies/Cercanías train positions | GTFS-RT `.pb` | 60 s | `https://gtfsrt.renfe.com/vehicle_positions.pb` |
| RENFE | `trip_updates` | Rodalies/Cercanías delays and cancellations | GTFS-RT `.pb` | 60 s | `https://gtfsrt.renfe.com/trip_updates.pb` |
| RENFE | `alerts` | Service alerts (incidents, works) | GTFS-RT `.pb` | 60 s | `https://gtfsrt.renfe.com/alerts.pb` |
| RENFE | `vehicle_positions_LD` | Long and medium distance positions (AVE, Alvia, Avant, MD…) | GTFS-RT `.pb` | 60 s | `https://gtfsrt.renfe.com/vehicle_positions_LD.pb` |
| RENFE | `trip_updates_LD` | Long and medium distance delays and cancellations | GTFS-RT `.pb` | 60 s | `https://gtfsrt.renfe.com/trip_updates_LD.pb` |
| FGC | `posicionament-dels-trens` | Train positions with line, destination, next stops, on-time flag and occupancy per car | JSON | 60 s | [dataset](https://dadesobertes.fgc.cat/explore/dataset/posicionament-dels-trens/) |
| FGC | `vehicle-positions-gtfs_realtime` | Train positions | GTFS-RT `.pb` | 300 s | [dataset](https://dadesobertes.fgc.cat/explore/dataset/vehicle-positions-gtfs_realtime/) |
| FGC | `trip-updates-gtfs_realtime` | Predicted arrival and departure times | GTFS-RT `.pb` | 300 s | [dataset](https://dadesobertes.fgc.cat/explore/dataset/trip-updates-gtfs_realtime/) |
| FGC | `alerts-gtfs_realtime` | Service alerts, in Catalan | GTFS-RT `.pb` | 300 s | [dataset](https://dadesobertes.fgc.cat/explore/dataset/alerts-gtfs_realtime/) |

RENFE publishes each feed as `.pb` and `.json` with the same content. We stored `.pb` because it is about 5 times smaller.

FGC's GTFS-RT files are not at a fixed URL: a records lookup on the dataset returns the current file URL, which the collector then downloads.

### Static data (downloaded once per day)

| Provider | File | Content | Size | URL |
|---|---|---|---|---|
| RENFE | `fomento_transit.zip` | Cercanías GTFS timetable, with route shapes | 16.5 MB zip, 313 MB unzipped | `https://ssl.renfe.com/ftransit/Fichero_CER_FOMENTO/fomento_transit.zip` |
| RENFE | `google_transit.zip` | Long and medium distance GTFS timetable, **no shapes** | 0.9 MB zip, 41 MB unzipped | `https://ssl.renfe.com/gtransit/Fichero_AV_LD/google_transit.zip` |
| RENFE | `estaciones.csv` | 1,033 stations with coordinates | 142 KB | `https://ssl.renfe.com/ftransit/Fichero_estaciones/estaciones.csv` |
| FGC | `gtfs/*.txt` (8 files) | FGC GTFS timetable, with route shapes | 7 MB | [gtfs_zip dataset](https://dadesobertes.fgc.cat/explore/dataset/gtfs_zip/) |
| FGC | `lineas-red-fgc.geojson` | FGC lines (route attributes only, geometry is empty) | 6 KB | [dataset](https://dadesobertes.fgc.cat/explore/dataset/lineas-red-fgc/) |
| FGC | `codigo-estaciones.csv` | Station codes per line | 6 KB | [dataset](https://dadesobertes.fgc.cat/explore/dataset/codigo-estaciones/) |

### Track geometry

| Provider | Query | Result |
|---|---|---|
| OpenStreetMap, through the [Overpass API](https://overpass-api.de/) | Every `way` tagged `railway=rail\|narrow_gauge\|light_rail\|subway\|tram` inside the area `ISO3166-2=ES-CT` (Catalonia), with tags and geometry | 9,774 ways, 8.8 MB JSON, downloaded once on 2026-10-30 |

### Sources reviewed but not used

| Source | Why not |
|---|---|
| RENFE SOAP timetable service (`ram.renfe.es`) | Repeats the GTFS data, and its response fields are undocumented. |
| [NAP](https://nap.transportes.gob.es/) and [datos.gob.es](https://datos.gob.es/) | Catalogues that point back to the same RENFE and FGC datasets. Kept as a fallback only. |
| Older RENFE datasets (2020–2021): passengers per time band, punctuality, train fact sheets | Outdated and not linked to the realtime data. |
| [OpenRailwayMap](https://openrailwaymap.app/) | A map viewer built on OpenStreetMap data, which we query directly instead. |

No historical archive of the realtime feeds was found. They only publish the current state, so **history starts when our collection started**.

### Licences and attribution

| Provider | Licence | What we must do |
|---|---|---|
| RENFE | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), terms at [data.renfe.com/legal](https://data.renfe.com/legal) | Credit the source as **"Origen de los datos: Renfe Operadora"**, with the last update date when there is one. Keep update metadata intact. Do not distort the data's meaning or imply that RENFE endorses the project. RENFE does not guarantee accuracy or continuity. Commercial reuse is allowed. |
| FGC | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (stated in each dataset's metadata on [dadesobertes.fgc.cat](https://dadesobertes.fgc.cat/)) | Credit FGC as the source. |
| OpenStreetMap | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) | Credit **"© OpenStreetMap contributors"**. If we share a database derived from OSM data, it must be shared under the ODbL too (share-alike). |

The app must show these credits, for example in the map footer and an "About" page. Any archive of the data that we share must include a licence note.

### References
- GTFS Schedule reference: <https://gtfs.org/documentation/schedule/reference/>
- GTFS Realtime reference: <https://gtfs.org/documentation/realtime/reference/>
- RENFE open data catalogue: <https://data.renfe.com/dataset> (CKAN API at `/api/3/action/package_search`)
- RENFE vehicle locations dataset: <https://data.renfe.com/dataset/ubicacion-vehiculos>
- FGC open data portal: <https://dadesobertes.fgc.cat/>
- Overpass API: <https://wiki.openstreetmap.org/wiki/Overpass_API>
