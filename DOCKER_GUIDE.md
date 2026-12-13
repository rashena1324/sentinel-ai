# Docker Guide for Complete Beginners

This guide uses SENTINEL AI as the example. All commands are for **Windows PowerShell**.

## Part 1: The ideas

**The problem Docker solves.** A program needs the right Python version, the right packages, the right settings. On another computer something is always different. Docker packs the program **and** everything it needs into one box that runs the same everywhere.

| Word | Meaning | Everyday comparison |
|---|---|---|
| **Image** | Read-only package with the program and its tools | A recipe with all ingredients measured |
| **Container** | A running copy of an image | A dish cooked from the recipe |
| **Dockerfile** | Text file with the steps to build an image | The written recipe |
| **Docker Compose** | Starts several containers together from `docker-compose.yml` | A menu that orders a whole meal |
| **Volume** | A folder stored outside the container that survives deletion | A fridge that keeps food after the plate is gone |
| **Network** | Private connection so containers can talk by name | An internal phone line |
| **Port mapping** | `5173:5173` = your computer's port 5173 leads to the container's port 5173 | A door from outside into a room |
| **Health check** | A command Docker runs to ask "are you OK?" | A nurse checking a pulse |

## Part 2: Install and check

1. Install **Docker Desktop for Windows** and start it. Wait for **Engine running**.
2. Open PowerShell and check:
```powershell
docker --version
docker compose version
docker run hello-world
```
`hello-world` printing "Hello from Docker!" means Docker works.

If you see `failed to connect to the docker API`, Docker Desktop is not running. Start it and wait.

## Part 3: What is in this project

```
docker-compose.yml        orders the whole system
backend/Dockerfile        recipe for the Python API image
frontend/Dockerfile       recipe for the website image
frontend/nginx.conf       tells the web server to forward /api to the backend
.dockerignore             files Docker must not copy into images
.env.example              optional settings (ports, log level)
```

### backend/Dockerfile (two stages)
1. **builder stage**: starts from `python:3.12-slim`, creates a virtual environment, installs `requirements.txt`.
2. **runtime stage**: starts from a fresh `python:3.12-slim`, copies only the finished environment and our code, creates a non-root user, adds a health check and the start script.

Why two stages? The final image is smaller and safer because build tools are left behind.

The start script (`docker-entrypoint.sh`) checks the model volume. If there is no trained model yet, it generates the dataset and trains the model (about a minute). Then it starts the API.

### frontend/Dockerfile (two stages)
1. **build stage**: Node installs packages and builds the React app into plain files.
2. **runtime stage**: `nginx` serves those files on port 5173. Node is not in the final image.

### docker-compose.yml
- Two services: `backend` and `frontend`.
- `depends_on: condition: service_healthy` makes the frontend wait until the backend reports healthy.
- `restart: unless-stopped` restarts a container if it crashes.
- Two named volumes: `sentinel-db` (SQLite history) and `sentinel-ml` (dataset, model, metrics).
- One network `sentinel-net`. Inside it the frontend reaches the backend at `http://backend:8000`.
- Environment variables set the database path, model folder and allowed origins.

## Part 4: Step by step

### Step 1: Go to the project folder
```powershell
cd path\to\sentinel-ai
```

### Step 2: Build and start
```powershell
docker compose up --build
```
- `--build` builds the images first.
- Keep this window open; it shows the logs. Press `Ctrl + C` to stop.
- To run in the background use `docker compose up --build -d`.

First run is slow because Docker downloads base images and packages. Watch for:
```
sentinel-backend  | [entrypoint] No trained model found ... Training now...
sentinel-backend  | [entrypoint] Starting API server on port 8000...
```

### Step 3: Check the containers
Open a **second** PowerShell window:
```powershell
docker compose ps
```
Both services should show `running` and, after a short time, `healthy`. `starting` means the health check has not passed yet (the backend needs up to about 3 minutes on first run).

### Step 4: Test the backend
```powershell
Invoke-RestMethod http://localhost:8000/health
```
You should see `status : healthy`, `model_loaded : True`.

Send a prediction:
```powershell
$body = @{ machine_type="L"; air_temperature_k=301; process_temperature_k=309; rotational_speed_rpm=1300; torque_nm=62; tool_wear_min=245 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://localhost:8000/api/predict -ContentType "application/json" -Body $body
```

### Step 5: Open the website
http://localhost:5173 (dashboard) and http://localhost:8000/docs (API documentation).

### Step 6: Prove the data is saved (volumes)
```powershell
docker compose down        # removes the containers
docker compose up -d       # creates new ones
```
Open the **Prediction history** page: your earlier predictions are still there, because they live in the `sentinel-db` volume.

### Step 7: Look inside
```powershell
docker compose logs backend          # backend log
docker compose exec backend ls /app/storage/artifacts     # files on the model volume
docker volume ls                     # list volumes
docker images                        # list images
```

### Step 8: Clean up
```powershell
docker compose down          # stop, keep data
docker compose down -v       # stop and delete data volumes
docker image rm sentinel-ai-backend sentinel-ai-frontend    # delete the images
```

## Part 5: Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `failed to connect to the docker API` | Docker Desktop not running | Start Docker Desktop, wait for "Engine running" |
| `port is already allocated` | Another program uses 5173 or 8000 | `Copy-Item .env.example .env`, change `FRONTEND_PORT` / `BACKEND_PORT`, run again |
| Frontend page loads but data says "Cannot reach backend" | Backend still starting or unhealthy | `docker compose ps`, then `docker compose logs backend` |
| Backend stays `unhealthy` | Model not loaded or crash | Read `docker compose logs backend`; try `docker compose down -v` then `up --build` |
| `exec ... docker-entrypoint.sh: no such file` | Script saved with Windows line endings | Already handled in the Dockerfile; rebuild with `docker compose build --no-cache backend` |
| Build is very slow | First download | Wait; later builds use the cache |
| Changed code but nothing changed | Old image | `docker compose up --build` |
| Want a fresh model | Old model on volume | `$env:FORCE_RETRAIN="true"; docker compose up -d backend` or `docker compose down -v` |

## Part 6: Commands to remember

| Command | What it does |
|---|---|
| `docker compose up --build` | Build and start everything |
| `docker compose up -d` | Start in the background |
| `docker compose ps` | Show containers and health |
| `docker compose logs -f backend` | Follow the backend log |
| `docker compose exec backend bash` | Open a shell inside the backend |
| `docker compose down` | Stop and remove containers (data stays) |
| `docker compose down -v` | Also delete volumes (data is lost) |
| `docker compose restart backend` | Restart one service |
