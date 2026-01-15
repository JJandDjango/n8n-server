# n8n Server

Self-hosted n8n instance for workflow automation.

## Prerequisites

Create the shared Docker network (one-time setup):

```bash
docker network create shared-services
```

## Quick Start

1. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your values
   ```

2. **Start n8n:**
   ```bash
   docker compose up -d
   ```

3. **Access the UI:**
   ```
   http://your-server-ip:5678
   ```
   Login with credentials from your `.env` file.

## Webhook Configuration

For Telegram (and other webhook-based triggers) to work, n8n must be publicly accessible.

**Option A: Direct access (simple)**
- Open port 5678 on your firewall
- Set `WEBHOOK_URL=http://your.server.ip:5678/`

**Option B: Reverse proxy (recommended for production)**
- Put n8n behind nginx/Caddy with SSL
- Set `WEBHOOK_URL=https://n8n.yourdomain.com/`
- Set `N8N_HOST=n8n.yourdomain.com`
- Set `N8N_PROTOCOL=https`

## Connecting to Other Services

This n8n instance uses the `shared-services` Docker network. Other containers on this network are accessible by container name.

Example: To connect to `second_brain_db`:
- Host: `second_brain_db`
- Port: `5432`

## Common Commands

```bash
# View logs
docker compose logs -f n8n

# Restart
docker compose restart

# Stop
docker compose down

# Update to latest version
docker compose pull
docker compose up -d
```

## Backup

n8n data (workflows, credentials) is stored in `./n8n_data/`. Back this up regularly:

```bash
tar -czvf n8n_backup_$(date +%Y%m%d).tar.gz n8n_data/
```
