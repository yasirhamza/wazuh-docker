# Threat Intelligence Integration

**Implementation Date:** 2024-12-26
**Status:** Complete

## Overview

Implemented automated threat intelligence feed ingestion using Wazuh CDB (Constant Database) lists. A dedicated container downloads C2 IP feeds and formats them for Wazuh rule matching.

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Feodo Tracker  │────▶│  threat-intel    │────▶│  Wazuh Manager  │
│  ThreatFox      │     │  container       │     │  CDB Lists      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                              │                         │
                              ▼                         ▼
                        threat_intel_lists       Rule matching on
                        Docker volume            flow destination IPs
```

## Components Created

### 1. Threat Intel Container (`threat-intel/`)

**Dockerfile:**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY threat_intel.py .
CMD ["python", "-u", "threat_intel.py"]
```

**requirements.txt:**
```
requests>=2.28.0
```

**threat_intel.py:**
- Downloads feeds every 24 hours (configurable via `UPDATE_INTERVAL`)
- Parses CSV feeds and extracts IPs
- Outputs Wazuh CDB format: `ip:tag`

### 2. Threat Feeds Configured

| Feed | URL | Description | IPs |
|------|-----|-------------|-----|
| Feodo Tracker | feodotracker.abuse.ch/downloads/ipblocklist.csv | Banking trojan C2 (Emotet, Dridex, TrickBot, QakBot) | ~4 |
| ThreatFox | threatfox.abuse.ch/export/csv/ip-port/recent/ | Broad malware C2 coverage | ~222 |

**Total:** ~226 C2 IPs

### 3. Docker Compose Service (`docker-compose.yml`)

```yaml
threat-intel:
  build: ./threat-intel
  container_name: single-node-threat-intel
  hostname: threat-intel
  restart: always
  dns:
    - 8.8.8.8
    - 1.1.1.1
  environment:
    - UPDATE_INTERVAL=86400
    - CDB_DIR=/lists
  volumes:
    - threat_intel_lists:/lists
```

**Note:** External DNS configured to avoid Docker network DNS resolution issues.

### 4. Wazuh Manager Configuration

**Volume Mount (`docker-compose.yml`):**
```yaml
- threat_intel_lists:/var/ossec/etc/lists/threat-intel
```

**Important:** Volume must NOT be read-only (`:ro`). Wazuh needs write access to compile CDB lists (creates `.cdb` files).

**CDB List Registration (`wazuh_manager.conf`):**
```xml
<ruleset>
  <!-- Threat Intel CDB Lists -->
  <list>etc/lists/threat-intel/feodo-ips</list>
  <list>etc/lists/threat-intel/threatfox-ips</list>
</ruleset>
```

### 5. Detection Rules (`firewalla_rules.xml`)

```xml
<!-- Feodo Tracker C2 Detection -->
<rule id="100450" level="12">
  <if_sid>100400</if_sid>
  <list field="dstip" lookup="address_match_key">etc/lists/threat-intel/feodo-ips</list>
  <description>Firewalla: Connection to Feodo Tracker C2 IP - $(srcuser) to $(dstip)</description>
  <group>firewalla_flow,threat_intel,c2,banking_trojan,</group>
</rule>

<!-- ThreatFox C2 Detection -->
<rule id="100451" level="10">
  <if_sid>100400</if_sid>
  <list field="dstip" lookup="address_match_key">etc/lists/threat-intel/threatfox-ips</list>
  <description>Firewalla: Connection to ThreatFox C2 IP - $(srcuser) to $(dstip)</description>
  <group>firewalla_flow,threat_intel,c2,</group>
</rule>
```

**Design Decision:** No MITRE ATT&CK mapping on these rules. MITRE techniques describe adversary behaviors, not IP reputation matches. The rule groups (`threat_intel`, `c2`, `banking_trojan`) convey the threat nature.

## CDB File Format

Wazuh CDB lists use `key:value` format:
```
15.204.219.215:feodo-c2
162.243.103.246:feodo-c2
167.86.75.145:feodo-c2
1.52.68.101:threatfox-c2
1.94.108.127:threatfox-c2
```

After manager restart, Wazuh compiles these to binary `.cdb` files for fast lookup.

## Verification

**Check CDB lists exist:**
```bash
docker exec single-node-wazuh.manager-1 ls -la /var/ossec/etc/lists/threat-intel/
```

**Test detection:**
```bash
echo '{"timestamp":"2024-12-26T18:30:00Z","source":"firewalla-msp","event_type":"flow","srcip":"192.168.1.100","srcuser":"Test-PC","dstip":"15.204.219.215","dstport":443,"protocol":"tcp","url":"malware.example.com","flow":{"blocked":false}}' | \
docker exec -i single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```

Expected output: Rule 100450 match (Feodo Tracker C2).

## Feeds Not Included

| Feed | Reason |
|------|--------|
| SSLBL | Deprecated as of 2025-01-03 |
| Spamhaus DROP | CIDR format not compatible with Wazuh CDB `address_match_key` |
| URLhaus | High noise, Firewalla already blocks malicious URLs |

## Maintenance

- Feeds update automatically every 24 hours
- Monitor container logs: `docker logs single-node-threat-intel`
- Manual update: `docker restart single-node-threat-intel`
