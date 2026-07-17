# Graylog Docker Setup

Graylog log management system with OpenSearch and MongoDB running on Docker.

## Stack

- **Graylog** 7.0.6 - Log management and analysis (3GB RAM allocated)
- **OpenSearch** 2.11.0 - Search engine (5GB RAM allocated)
- **MongoDB** 7.0 - Metadata storage (~200MB RAM)
- **Timezone** - Asia/Bangkok (UTC+7)

## Requirements

- Docker & Docker Compose
- **16GB RAM** (recommended for production)
- 100GB+ disk space (currently using ~700GB for 93 days of logs)
- Linux kernel with `vm.max_map_count=262144`

## Current System Status (Updated: Jul 17, 2026)

```
✅ System RAM: 16GB
✅ OpenSearch: 5GB RAM (healthy, cluster: GREEN)
✅ Graylog: 3GB RAM (healthy)
✅ MongoDB: ~200MB RAM (healthy)
✅ Data Retention: 100 days (93 indices currently)
✅ Disk Usage: 664GB / 2TB (35%)
```

## Quick Start

### 1. System Setup

```bash
# Set kernel parameter for OpenSearch
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf

# Set timezone to Asia/Bangkok (UTC+7)
sudo timedatectl set-timezone Asia/Bangkok

# Add user to docker group (optional)
sudo usermod -aG docker $USER
newgrp docker
```

### 2. Configure Environment

```bash
# Copy example environment file
cp .env.example .env

# Generate password secret (64 characters)
cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 64 | head -n 1

# Generate password hash (for password: admin)
echo -n "admin" | sha256sum | cut -d" " -f1

# Edit .env and paste the generated values
nano .env
```

### 3. Start Services

```bash
docker compose up -d
```

### 4. Access Graylog

- **URL**: http://your-server-ip:9000
- **Username**: `admin`
- **Password**: The password you hashed in step 2

## Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 9000 | TCP | Graylog Web Interface |
| 12201 | UDP | GELF Input (Linux logs) |
| 5044 | TCP | Beats Input (Windows/Filebeat) |
| 1514 | UDP | Syslog Input |

## Common Commands

```bash
# View status
docker compose ps

# View logs
docker compose logs graylog -f

# Restart services
docker compose restart

# Stop services
docker compose down

# Stop and remove volumes (⚠️ deletes all data)
docker compose down -v
```

## Configuration

### Timezone

All services use `Asia/Bangkok (UTC+7)` via `TZ=Asia/Bangkok` environment variable set in `docker-compose.yml`. The host system timezone is also set to `Asia/Bangkok`.

To verify:
```bash
# Host
timedatectl

# Containers
docker exec graylog-docker-graylog-1 date
docker exec graylog-docker-mongodb-1 date
docker exec graylog-docker-opensearch-1 date
```

### Adjust RAM Allocation

Current configuration (Updated: Jul 17, 2026):

Edit `docker-compose.yml`:

```yaml
# OpenSearch (current: 5GB - optimized for 16GB system)
- "OPENSEARCH_JAVA_OPTS=-Xms5g -Xmx5g"

# Graylog (current: 3GB - optimized for 16GB system)
- GRAYLOG_SERVER_JAVA_OPTS=-Xms3g -Xmx3g
```

**Note**: These values are optimized for a 16GB RAM system with 100 days of data retention.

### Data Retention Settings

Current retention configuration (Updated: Jul 17, 2026):

- **Retention Period**: 100 days (max 100 indices)
- **Rotation**: Daily (1 index per day)
- **Current Indices**: 93 indices (~93 days of logs)
- **Storage Used**: ~700GB for 93 days
- **Compliance**: Meets 90-day legal requirement (พรบ.) with 10-day buffer

To change retention settings via API:

```bash
# Check current retention
curl -s -u admin:admin "http://localhost:9000/api/system/indices/index_sets" | python3 -m json.tool

# Current indices count
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cat/indices/graylog_*" | wc -l
```

### Setup Inputs

1. Go to `System` → `Inputs`
2. Select input type (GELF UDP, Syslog UDP, Beats)
3. Click "Launch new input"
4. Configure and save

## Sending Logs

### Syslog

```bash
logger -n your-server-ip -P 1514 "Test message"
```

### Docker Container

```yaml
services:
  myapp:
    logging:
      driver: gelf
      options:
        gelf-address: "udp://your-server-ip:12201"
        tag: "myapp"
```

### Python (GELF)

```python
import logging
import graypy

logger = logging.getLogger('app')
handler = graypy.GELFUDPHandler('your-server-ip', 12201)
logger.addHandler(handler)
logger.info('Test message')
```

## Troubleshooting

### Container unhealthy

```bash
# Check logs
docker compose logs graylog --tail 50

# Restart service
docker compose restart graylog
```

### Can't access web UI

```bash
# Check firewall
sudo ufw allow 9000/tcp

# Verify container is running
docker compose ps
```

### High memory usage

Reduce RAM allocation in `docker-compose.yml` (see Configuration section)

## Backup

```bash
# Create backup directory
mkdir -p backup

# Backup volumes
docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/graylog_backup.tar.gz /data
```

## Security Notes

- ⚠️ Change default admin password after first login
- ⚠️ Never commit `.env` file with real credentials
- ⚠️ Use strong passwords in production
- ⚠️ Consider enabling HTTPS for production use
- ⚠️ Security plugins are disabled for simplicity (enable for production)

## Documentation

- [Graylog Documentation](https://docs.graylog.org/)
- [OpenSearch Documentation](https://opensearch.org/docs/)
- [Installation Summary](./INSTALLATION_SUMMARY.md) (detailed setup notes)

## License

This setup is provided as-is for personal and educational use.
