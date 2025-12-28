# Firewalla MSP + Wazuh Integration Overview

**Last Updated:** 2024-12-26

## Architecture

```
┌──────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Firewalla MSP   │────▶│   msp-poller    │────▶│  Wazuh Manager  │
│      API         │     │   container     │     │                 │
└──────────────────┘     └─────────────────┘     └────────┬────────┘
                                                          │
┌──────────────────┐     ┌─────────────────┐              │
│  Threat Intel    │────▶│  threat-intel   │──────────────┤
│  Feeds           │     │   container     │              │
└──────────────────┘     └─────────────────┘              │
                                                          ▼
                                                ┌─────────────────┐
                                                │  Wazuh Indexer  │
                                                │  (OpenSearch)   │
                                                └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │ Wazuh Dashboard │
                                                │  + Firewalla    │
                                                │   Dashboard     │
                                                └─────────────────┘
```

## Components

| Component | Container | Purpose |
|-----------|-----------|---------|
| Wazuh Manager | wazuh.manager | Log analysis, rule matching, alerting |
| Wazuh Indexer | wazuh.indexer | Alert storage (OpenSearch) |
| Wazuh Dashboard | wazuh.dashboard | Web UI for viewing alerts |
| MSP Poller | msp-poller | Fetches Firewalla alarms, devices, flows |
| Threat Intel | threat-intel | Downloads C2 IP feeds for CDB matching |

## Data Flow

1. **MSP Poller** polls Firewalla MSP API every 5 minutes
2. Events written to JSON files in `msp_logs` volume
3. **Wazuh Manager** reads JSON files via localfile config
4. Events decoded and matched against rules
5. Alerts indexed to **Wazuh Indexer**
6. View in **Wazuh Dashboard** or custom Firewalla dashboard

## Implementation Documents

| Document | Description |
|----------|-------------|
| [01-flow-data-integration.md](01-flow-data-integration.md) | Network flow collection and rules |
| [02-threat-intelligence-integration.md](02-threat-intelligence-integration.md) | C2 IP feed integration |
| [03-custom-dashboards.md](03-custom-dashboards.md) | Firewalla Security Dashboard |
| [04-crash-resilience.md](04-crash-resilience.md) | Data durability configuration |

## Quick Reference

### Access Points

| Service | URL | Credentials |
|---------|-----|-------------|
| Wazuh Dashboard | https://localhost:443 | admin / 55uF3wo466JMScZV |
| Firewalla Dashboard | https://localhost:443/app/dashboards#/view/firewalla-security-dashboard | Same |
| Wazuh API | https://localhost:55000 | wazuh-wui / MyS3cr37P450r.*- |
| Indexer API | https://localhost:9200 | admin / 55uF3wo466JMScZV |

### Key Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Service definitions |
| `.env` | MSP_DOMAIN and MSP_TOKEN |
| `config/wazuh_cluster/wazuh_manager.conf` | Wazuh configuration |
| `msp-poller/msp_poller.py` | MSP API polling script |
| `msp-poller/wazuh-config/rules/firewalla_rules.xml` | Detection rules |
| `msp-poller/wazuh-config/decoders/firewalla_decoders.xml` | JSON decoder |
| `threat-intel/threat_intel.py` | Threat feed updater |
| `dashboards/firewalla-dashboard.ndjson` | Dashboard export |

### Detection Rules Summary

| Rule Range | Category |
|------------|----------|
| 100200-100299 | Firewalla alarms (new device, bandwidth, threats) |
| 100300-100399 | Device change events |
| 100400-100449 | Flow events (blocked, high bandwidth) |
| 100450-100499 | Threat intelligence matches |

### Common Commands

```bash
# Start all services
docker compose up -d

# View logs
docker logs -f single-node-msp-poller
docker logs -f single-node-threat-intel

# Test rule matching
echo '{"timestamp":"...","source":"firewalla-msp",...}' | \
  docker exec -i single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest

# Restart after config changes
docker compose restart wazuh.manager

# Check threat intel lists
docker exec single-node-wazuh.manager-1 ls -la /var/ossec/etc/lists/threat-intel/

# Reset poller state (re-fetch all alarms)
docker exec single-node-msp-poller rm -f /state/last_alarm_ts.txt
docker restart single-node-msp-poller
```

## Lessons Learned

See `CLAUDE.md` in the repository root for detailed lessons learned about:
- Wazuh rule chaining with JSON logs
- File permissions for mounted configs
- Firewalla API timestamp formats
- MITRE mapping considerations
- Testing and debugging techniques
