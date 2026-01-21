# Data Ingestion

Bright supports automatic data synchronization from external data sources through ingresses. Ingresses continuously sync data from your source database to Bright search indexes.

## Supported Sources

- [PostgreSQL](PostgreSQL-Ingress) - Sync data from PostgreSQL tables

## How It Works

1. Create a search index in Bright
2. Create an ingress pointing to your data source
3. Bright automatically syncs data to keep your index up-to-date

Ingresses support:
- **Initial full sync** - Imports all existing data
- **Incremental sync** - Captures changes (inserts, updates, deletes)
- **Automatic recovery** - Catches up on changes after downtime

## Ingress API

All ingress operations are scoped to an index:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/indexes/:id/ingresses` | List all ingresses for an index |
| POST | `/indexes/:id/ingresses` | Create a new ingress |
| GET | `/indexes/:id/ingresses/:ingressId` | Get ingress details and status |
| PATCH | `/indexes/:id/ingresses/:ingressId` | Update ingress or change state |
| DELETE | `/indexes/:id/ingresses/:ingressId` | Delete an ingress |

## Ingress States

Control ingress behavior using the PATCH endpoint with `{"state": "..."}`:

| State | Description |
|-------|-------------|
| `running` | Resume a paused ingress |
| `paused` | Temporarily stop synchronization |
| `resyncing` | Trigger a full resync from scratch |

## Common Response Format

```json
{
  "id": "pg-products",
  "index_id": "products",
  "type": "postgres",
  "status": "running",
  "config": { ... },
  "statistics": {
    "last_sync_at": "2024-01-20T10:30:00Z",
    "documents_synced": 15420,
    "documents_deleted": 42,
    "full_sync_complete": true,
    "last_error": "",
    "error_count": 0
  }
}
```

### Status Values

| Status | Description |
|--------|-------------|
| `stopped` | Ingress is not running |
| `starting` | Ingress is initializing |
| `running` | Ingress is active and listening for changes |
| `syncing` | Ingress is actively syncing data |
| `paused` | Ingress is temporarily paused |
| `failed` | Ingress encountered an error |
