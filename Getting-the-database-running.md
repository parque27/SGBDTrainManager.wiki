# Getting the database running

This puts all the files of `data/` into a local PostgreSQL + PostGIS database running in Docker. You only need Docker and a copy of the repository.

## 1. Install Docker

- **Windows:** install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and **start it** before running the script (wait until it says the engine is running). If you work inside WSL, turn on WSL integration in Docker Desktop's settings.
- **Linux:** install Docker Engine and make sure your user can run `docker ps`.
- **macOS:** install Docker Desktop and start it.

## 2. Get the data

```bash
git clone git@github.com:parque27/SGBDTrainManager.git
cd SGBDTrainManager
git checkout feature/data-etl      # until the data is merged into main
```

## 3. Load it

From the repository folder:

```powershell
powershell -ExecutionPolicy Bypass -File data\load\load.ps1     # Windows PowerShell
```

```bash
bash data/load/load.sh                                          # Linux, macOS, WSL
```

The script:

1. starts a container called `ocemt-pg` (image `postgis/postgis:18-3.7`);
2. creates a schema `import` with one table per file (`import.stations`, `import.positions`, ...);
3. loads every file and checks each table's row count against `data/manifest.csv`.

It takes a few minutes. It ends with `Done.` and every table matching the manifest.

## 4. Connect

| | |
|---|---|
| Host | `localhost` |
| Port | `5432` |
| User | `postgres` |
| Password | `ocemt` |
| Database | `postgres` |

Use any SQL client (DBeaver, pgAdmin, DataGrip, VS Code), or the prompt inside the container:

```bash
docker exec -it ocemt-pg psql -U postgres
```

```sql
SELECT count(*) FROM import.positions;   -- 978960
```

The port only listens on your own machine, so nobody else on your network can reach it. The password is fixed because this is a throwaway local database.

## Everyday commands

| What | Command |
|---|---|
| Start it again after a reboot | `docker start ocemt-pg` |
| Stop it | `docker stop ocemt-pg` |
| Delete it, data included | `docker rm -fv ocemt-pg` |
| Reload the data | run the load script again |

**Port 5432 already in use** (for example, you have PostgreSQL installed): delete the container, then choose another port before loading.

```powershell
$env:OCEMT_PG_PORT = "5433"; powershell -ExecutionPolicy Bypass -File data\load\load.ps1
```

```bash
OCEMT_PG_PORT=5433 bash data/load/load.sh
```

**Your own PostgreSQL server instead of Docker:** set `PGHOST` (and `PGPORT`, `PGUSER`, `PGDATABASE`, `PGPASSWORD` if needed) before running the script. It then loads with your own `psql`. The server needs PostGIS.

## The `import` schema is raw material

The `import` tables are a landing zone: typed columns, no keys, no indexes, no geometry columns. They are not our final design. Our own schema (keys, foreign keys, PostGIS geometry, indexes) is built on top of them with `INSERT ... SELECT`. See "What you need to decide" in `data/README.md` and the [Data dictionary](Data-Dictionary).

Never edit the CSV files. If something looks wrong, report it and the files are regenerated.
