# Mòdul de Base de Dades i PostGIS (`public` schema)

Aquest mòdul s'encarrega de transformar les dades en brut obtingudes de l'esquema d'importació (`import`) en un model relacional i geoespacial optimitzat per a la seva explotació al backend i visualització al frontend.

## 🚀 Guia ràpida per al Backend / Equip tècnic

Si estàs clonant el repositori i necessites disposar de la base de dades a la teva màquina local per començar a programar el teu codi en Python (FastAPI):

1. **Assegura't de tenir Docker actiu** al teu ordinador.
2. **Executa l'script de càrrega inicial** del projecte des de l'arrel del repositori per crear el contenidor `ocemt-pg` amb PostgreSQL + PostGIS (consulta l'arrel del repo si necessites canviar el port per conflictes, per exemple a `5433`).
3. **Executa l'script de transformació a l'esquema `public`** que trobaràs en aquesta carpeta (`setup_public_schema.sql`). Aquest script s'encarregarà de:
   - Crear taules definitives amb claus primàries i claus foranes (`routes`, `trips`, `stations`, `shapes`, `positions`, `trip_delays`, `tracks`, `incidents`).
   - Convertir automàticament les coordenades lat/lon i els textos WKT en **geometries reals de PostGIS** (`GEOMETRY(Point, 4326)`, `LINESTRING`, etc.).
   - Generar **índexs espacials (GIST)** i temporals per garantir que les consultes de temps real i mapes vagin de manera instantània.

---

## 📦 Estructura de la Base de Dades Creada (`public`)

* **`public.stations`**: Estacions de RENFE i FGC amb la seva geometria en format Punt.
* **`public.routes`**: Línies de transport (R1, R4, S1, etc.).
* **`public.shapes`**: Traçats geogràfics de les línies en format LineString/MultiLineString.
* **`public.trips`**: Viatges programats enllaçats amb les línies i traçats.
* **`public.positions`**: Posicions històriques dels trens minut a minut (prop de 1 milió de registres amb índex espacial i temporal).
* **`public.trip_delays`**: Històric de retards per a les analítiques i gràfics.
* **`public.tracks`**: Vies d'OpenStreetMap.
* **`public.incidents`**: Incidències i alertes registrades.

---

## 🔌 Exemple de Consulta per al Backend (FastAPI)

El backend pot extreure directament les dades preparades per enviar-les en format **GeoJSON** al Frontend (MapLibre) mitjançant consultes espacials eficients com aquesta:

```sql
SELECT json_build_object(
    'type', 'FeatureCollection',
    'features', json_agg(
        json_build_object(
            'type', 'Feature',
            'geometry', ST_AsGeoJSON(geom)::json,
            'properties', json_build_object(
                'id', train_id,
                'linia', route_id,
                'retard', delay_s,
                'moviment', movement
            )
        )
    )
) AS geojson_trens
FROM public.positions
WHERE time = '2026-11-02 08:00:00+00'
  AND geom IS NOT NULL;
```

📦 [Descarregar l'script mestre de configuració (setup_public_schema.sql)](https://github.com/parque27/SGBDTrainManager/files/35056547/setup_public_schema.sql)
[setup_public_schema.sql](https://github.com/user-attachments/files/35089476/setup_public_schema.sql)
