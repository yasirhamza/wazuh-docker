# Custom Firewalla Dashboards

**Implementation Date:** 2024-12-26
**Status:** Complete

## Overview

Created a comprehensive Wazuh dashboard for visualizing Firewalla MSP security events, including flow data, threat intelligence matches, and alarm distributions.

## Access

**URL:** https://localhost:443/app/dashboards#/view/firewalla-security-dashboard

**Credentials:** `admin` / `55uF3wo466JMScZV`

**Navigation:** Menu (☰) → OpenSearch Dashboards → Dashboard → "Firewalla Security Dashboard"

## Dashboard Layout

```
┌─────────────────┬─────────────────┬─────────────────────────────────┐
│  Total Events   │  Threat Intel   │        Alert Timeline           │
│    (metric)     │    Count        │     (stacked histogram)         │
├─────────────────┴─────────────────┼────────────────┬────────────────┤
│         Top Devices               │   Blocked vs   │  Traffic by    │
│     (horizontal bar)              │    Allowed     │   Country      │
│                                   │   (donut)      │   (donut)      │
├───────────────────────────────────┼────────────────┴────────────────┤
│       Top Destinations            │     Threat Intel Matches        │
│      (horizontal bar)             │         (data table)            │
├──────────────────┬────────────────┴─────────────────────────────────┤
│   Alarm Types    │           Events by Severity                     │
│    (donut)       │             (histogram)                          │
└──────────────────┴──────────────────────────────────────────────────┘
```

## Visualizations (10 total)

| ID | Title | Type | Description |
|----|-------|------|-------------|
| firewalla-total-events | Total Events | Metric | Count of all Firewalla events |
| firewalla-threat-count | Threat Intel Count | Metric | Count of C2 connection matches |
| firewalla-alert-timeline | Alert Timeline | Histogram | Time series by rule group |
| firewalla-top-devices | Top Devices | Horizontal Bar | Most active devices (srcuser) |
| firewalla-top-destinations | Top Destinations | Horizontal Bar | Most connected hosts (url) |
| firewalla-blocked-allowed | Blocked vs Allowed | Pie/Donut | Traffic disposition |
| firewalla-traffic-country | Traffic by Country | Pie/Donut | Destination countries |
| firewalla-threat-intel-table | Threat Intel Matches | Table | Device → C2 IP connections |
| firewalla-alarm-types | Alarm Types | Pie/Donut | Alarm type distribution |
| firewalla-severity-dist | Events by Severity | Histogram | Rule level distribution |

## Files Created

**Dashboard Definition:**
```
dashboards/firewalla-dashboard.ndjson
```

This NDJSON file contains all visualizations and the dashboard configuration. It can be re-imported if needed.

## Queries Used

| Visualization | Query (KQL) |
|---------------|-------------|
| All Firewalla events | `rule.groups: firewalla` |
| Flow events | `rule.groups: firewalla_flow` |
| Alarms only | `rule.groups: firewalla_alarm` |
| Threat intel matches | `rule.groups: threat_intel` |
| With device name | `rule.groups: firewalla AND data.srcuser: *` |
| With country data | `rule.groups: firewalla_flow AND data.flow.country: *` |

## Key Fields Visualized

| Field | Description | Example |
|-------|-------------|---------|
| `data.srcuser` | Device name | "Gaming-PC", "iPhone" |
| `data.srcip` | Source IP | 192.168.1.100 |
| `data.dstip` | Destination IP | 1.2.3.4 |
| `data.url` | Destination hostname | "example.com" |
| `data.flow.country` | Destination country | "US", "CN" |
| `data.flow.blocked` | Was traffic blocked | true/false |
| `data.flow.bytes_total` | Total bytes transferred | 18620 |
| `data.alarm_type` | Firewalla alarm type | "ALARM_LARGE_UPLOAD" |
| `rule.level` | Wazuh alert severity | 3-12 |
| `rule.groups` | Rule categories | ["firewalla", "threat_intel"] |

## Customization

### Modify Time Range
- Default: Last 24 hours
- Adjust using time picker in top-right corner
- Dashboard remembers time range setting

### Add New Visualizations
1. Menu → OpenSearch Dashboards → Visualize
2. Create new visualization
3. Use query: `rule.groups: firewalla`
4. Save and add to dashboard

### Export/Backup Dashboard
```bash
curl -sk -u admin:55uF3wo466JMScZV \
  "https://localhost:443/api/saved_objects/_export" \
  -H "osd-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{"type":"dashboard","objects":[{"type":"dashboard","id":"firewalla-security-dashboard"}],"includeReferencesDeep":true}' \
  > firewalla-dashboard-backup.ndjson
```

### Re-import Dashboard
```bash
curl -sk -u admin:55uF3wo466JMScZV \
  -X POST "https://localhost:443/api/saved_objects/_import?overwrite=true" \
  -H "osd-xsrf: true" \
  -F "file=@dashboards/firewalla-dashboard.ndjson"
```

## Index Pattern

The dashboard uses the default Wazuh index pattern: `wazuh-alerts-*`

This matches all Wazuh alert indices (e.g., `wazuh-alerts-4.x-2025.12.26`).
