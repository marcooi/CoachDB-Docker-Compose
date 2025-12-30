# CouchDB Docker Setup

Production-ready CouchDB 3.5.1 Docker Compose configuration.

## Quick Start

```bash
# 1. Copy environment template
cp .env.example .env

# 2. Edit .env with your credentials
# Generate secret: openssl rand -hex 32

# 3. Start CouchDB
docker compose up -d

# 4. Check status
docker ps
```

## Access

| Service | URL |
|---------|-----|
| CouchDB API | http://localhost:5984 |
| Fauxton UI | http://localhost:5984/_utils |

Login with credentials from `.env` file.

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `COUCHDB_USER` | Admin username | - |
| `COUCHDB_PASSWORD` | Admin password | - |
| `COUCHDB_SECRET` | Cookie auth secret | - |
| `COUCHDB_NODENAME` | Node name | `couchdb` |
| `COUCHDB_PORT` | Exposed port | `5984` |

### Data Storage

Data is stored on host filesystem:

| Directory | Contents |
|-----------|----------|
| `./data/` | Database files |
| `./config/` | Configuration |
| `./logs/` | Log files |

## Production Features

- ✅ Auto-restart on failure
- ✅ Health checks
- ✅ Log rotation (10MB × 3 files)
- ✅ Resource limits (2GB RAM, 1 CPU)
- ✅ Persistent host storage
- ✅ External network for reverse proxy

## Commands

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker logs couchdb

# Follow logs
docker logs -f couchdb

# Restart
docker compose restart

# Check health
curl http://localhost:5984/_up
```

## Backup

```bash
# Backup data directory
tar -czvf couchdb-backup-$(date +%Y%m%d).tar.gz ./data
```

## Reverse Proxy

This setup uses `proxy_network` (external). Create it if not exists:

```bash
docker network create proxy_network
```

Then configure your reverse proxy (Nginx, Traefik, etc.) to forward to `couchdb:5984`.
