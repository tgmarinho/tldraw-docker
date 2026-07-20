# Tldraw Docker with Persistent Storage

Self-hosted tldraw whiteboard with SQLite backend for persistent storage across containers and computers.

## Features

- **Persistent Storage**: All drawings saved to SQLite database
- **Shared Across Computers**: Access your work from any computer
- **Auto-save**: Changes automatically saved every second
- **Docker Volume**: Data persists across container rebuilds without creating a repo-local database file
- **Lightweight**: Uses SQLite instead of heavy databases

## Setup

```bash
docker compose up -d --build
```

Open **http://localhost:5173**

## How It Works

### Storage Architecture

1. **Frontend** (React + Tldraw): Creates and edits drawings
2. **Backend** (Node.js + Express): Serves static files + REST API
3. **Database** (SQLite): Stores document snapshots in `/data/tldraw.db` inside Docker
4. **Docker Volume**: Database persists in the `tldraw-docker_tldraw-data` volume

```
User Browser → Single Node.js Server (port 5173) → SQLite DB
               ├─ Serves static files                ↓
               └─ REST API (/api/*)           Docker volume
```

### Data Persistence

- Drawings are stored in a SQLite database file at `/data/tldraw.db`
- The database file lives in a Docker volume, not in the repo directory
- Rebuilding or replacing the container keeps the data as long as the volume is not deleted

## Configuration

**Change port** — if port 5173 is in use:
```yaml
ports:
  - "8080:80"
```

## Data Management

### Backup Your Data

Your database is stored in the Docker volume `tldraw-docker_tldraw-data`.

```bash
# Backup the database file from the Docker volume
docker run --rm -v tldraw-docker_tldraw-data:/data -v "$PWD":/backup alpine \
  cp /data/tldraw.db /backup/tldraw-backup.db
```

### Move to Another Computer

Copy the project folder and restore the database backup into the Docker volume.

```bash
# On the new computer, from the project directory
docker compose up -d --build
docker compose stop
docker run --rm -v tldraw-docker_tldraw-data:/data -v "$PWD":/backup alpine \
  cp /backup/tldraw-backup.db /data/tldraw.db
docker compose up -d
```

### Reset All Data

```bash
docker compose down -v
docker compose up -d --build
```

## Architecture

```
├── Dockerfile              # Single container build
├── docker-compose.yml      # App container + Docker volume
├── server.js               # Serves static files + REST API
├── src/
│   ├── App.jsx             # Tldraw with backend sync
│   ├── main.jsx
│   └── utils.js            # Throttle helper
├── package.json            # All dependencies
└── vite.config.js
```

## API Endpoints

- `GET /api/document/:id` - Load document snapshot
- `POST /api/document/:id` - Save document snapshot
- `GET /api/documents` - List all documents
- `GET /health` - Backend health check
