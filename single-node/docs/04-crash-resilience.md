# Crash Resilience Configuration

**Implementation Date:** 2024-12-26
**Status:** Complete

## Overview

Configured Docker and Wazuh settings to minimize data loss during system crashes, power failures, or unexpected restarts.

## Changes Made

### 1. OpenSearch Graceful Shutdown (`docker-compose.yml`)

Added `stop_grace_period` to the Wazuh Indexer service:

```yaml
wazuh.indexer:
  image: wazuh/wazuh-indexer:4.14.1
  hostname: wazuh.indexer
  restart: always
  stop_grace_period: 60s  # Added
```

This gives OpenSearch 60 seconds to flush pending writes and close indices cleanly during shutdown.

## Existing Protections

### Container Restart Policy
All services have `restart: always`:
- Containers automatically restart after crashes
- Containers restart on system reboot (if Docker daemon starts)

### OpenSearch Translog Durability
Verified that OpenSearch uses the safest durability setting:

```
translog.durability: request
```

This means every write is fsynced to disk before acknowledging. Maximum data loss on hard power failure is minimal (only in-flight requests).

### Docker Volumes
All critical data uses named Docker volumes:

| Volume | Contents | Risk Level |
|--------|----------|------------|
| `wazuh-indexer-data` | All indexed alerts | Low |
| `wazuh_logs` | Wazuh log files | Low |
| `wazuh_queue` | Pending events | Low |
| `msp_state` | Poller state files | Low |
| `msp_logs` | JSON log files | Low |
| `threat_intel_lists` | CDB threat lists | Low |

Volumes persist across container restarts and survive Docker daemon restarts.

## Recommended Additional Hardening

### Enable Docker Live-Restore

Keeps containers running during Docker daemon restarts (e.g., Docker updates):

```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "live-restore": true
}
EOF
sudo systemctl restart docker
```

### Enable Docker on Boot

Ensure Docker starts automatically after system reboot:

```bash
sudo systemctl enable docker
```

### UPS for Power Protection

For production deployments, use a UPS to prevent hard power loss. The main data loss risk is power failure during write operations.

## Data Loss Scenarios

| Scenario | Data at Risk | Protection |
|----------|--------------|------------|
| Container crash | None | `restart: always` |
| Docker daemon crash | None | Volumes persist, live-restore |
| Graceful shutdown | None | `stop_grace_period: 60s` |
| Kernel panic | Last ~5s of writes | UPS |
| Hard power loss | Last ~5s of writes | UPS |
| OOM kill | In-flight events | Restart policy recovers |

## Backup Recommendations

### Manual Volume Backup
```bash
# Backup indexer data
docker run --rm \
  -v single-node_wazuh-indexer-data:/data \
  -v /backup:/backup \
  alpine tar czf /backup/indexer-$(date +%Y%m%d).tar.gz /data

# Backup all Wazuh volumes
for vol in wazuh_etc wazuh_logs msp_state; do
  docker run --rm \
    -v single-node_${vol}:/data \
    -v /backup:/backup \
    alpine tar czf /backup/${vol}-$(date +%Y%m%d).tar.gz /data
done
```

### Automated Backup Script
Create a cron job for regular backups:

```bash
# /etc/cron.daily/wazuh-backup
#!/bin/bash
BACKUP_DIR=/backup/wazuh
mkdir -p $BACKUP_DIR
docker run --rm \
  -v single-node_wazuh-indexer-data:/data \
  -v $BACKUP_DIR:/backup \
  alpine tar czf /backup/indexer-$(date +%Y%m%d).tar.gz /data
# Keep last 7 days
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete
```

## Verification

Check current settings:
```bash
# Verify restart policies
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' single-node-wazuh.manager-1

# Check OpenSearch durability
curl -sk -u admin:55uF3wo466JMScZV \
  "https://localhost:9200/wazuh-alerts-*/_settings?flat_settings=true" | \
  python3 -c "import sys,json; print(json.load(sys.stdin))"
```
