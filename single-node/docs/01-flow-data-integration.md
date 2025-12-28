# Flow Data Integration

**Implementation Date:** 2024-12-26
**Status:** Complete

## Overview

Extended the MSP poller to collect network flow data from the Firewalla MSP API and forward it to Wazuh for analysis and alerting.

## Changes Made

### 1. MSP Poller Updates (`msp-poller/msp_poller.py`)

Added flow data collection to the existing alarm/device poller:

- New endpoint: `GET /v2/boxes/{gid}/flows`
- Polling interval: 300 seconds (configurable via `POLL_INTERVAL_FLOWS`)
- Output file: `/logs/firewalla-flows.json`

**Flow Data Format:**
```json
{
  "timestamp": "2024-12-26T12:00:00Z",
  "source": "firewalla-msp",
  "event_type": "flow",
  "srcip": "192.168.1.100",
  "srcport": 54321,
  "srcuser": "Device-Name",
  "dstip": "1.2.3.4",
  "dstport": 443,
  "protocol": "tcp",
  "url": "example.com",
  "flow": {
    "srcmac": "aa:bb:cc:dd:ee:ff",
    "srctype": "Phone",
    "domain": "example.com",
    "bytes_in": 15000,
    "bytes_out": 3000,
    "bytes_total": 18000,
    "duration": 45,
    "blocked": false,
    "blocked_by": "",
    "category": "streaming",
    "country": "US",
    "network": "Home",
    "flow_ts": 1703592000
  }
}
```

### 2. Wazuh Manager Configuration (`config/wazuh_cluster/wazuh_manager.conf`)

Added localfile entry for flow log ingestion:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/ossec/logs/msp/firewalla-flows.json</location>
</localfile>
```

### 3. Detection Rules (`msp-poller/wazuh-config/rules/firewalla_rules.xml`)

Added flow-specific detection rules:

| Rule ID | Level | Description |
|---------|-------|-------------|
| 100400 | 3 | Base rule for flow events |
| 100410 | 5 | Blocked traffic |
| 100411 | 3 | Ad/tracker blocked |
| 100412 | 8 | Security block (non-ad) |
| 100420 | 4 | High bandwidth flow (>1MB) |
| 100421 | 5 | Uncategorized external connection |

### 4. Docker Compose Updates (`docker-compose.yml`)

- Added `msp_logs` volume mount to Wazuh manager
- Flow logs shared between msp-poller and wazuh.manager containers

## Field Mapping Fix

**Issue:** Initial implementation had incorrect field mappings:
- `dstuser` contained the full hostname
- `url` contained only the root domain

**Fix:**
- `url` now contains full hostname from `dest.name`
- `flow.domain` contains root domain
- Removed `dstuser` field (redundant)

## Verification

Test with wazuh-logtest:
```bash
echo '{"timestamp":"2024-12-26T12:00:00Z","source":"firewalla-msp","event_type":"flow","srcip":"192.168.1.100","srcuser":"Test-PC","dstip":"1.2.3.4","dstport":443,"protocol":"tcp","url":"test.com","flow":{"blocked":false}}' | \
docker exec -i single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```

Expected output: Rule 100400 match (Firewalla Flow event).
