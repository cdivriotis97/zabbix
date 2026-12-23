# zabbix

Zabbix configuration as code: templates and dashboards, imported by the platform's import script.

```
templates/    Template exports (YAML, Zabbix 7.0 format)
dashboards/   Global dashboard exports
```

## Templates

### `templates/skyhigh_swg_snmp.yaml` — Skyhigh SWG by SNMP

Basic monitoring of Skyhigh Secure Web Gateway (formerly McAfee Web Gateway). Standalone, no linked templates.
Numeric OIDs only, so no MIB file is needed on the Zabbix server or proxy containers.

**Host setup**

1. On the appliance: enable SNMP (v2c or v3) and allow the Zabbix server/proxy IP.
2. In Zabbix: create the host with an SNMP interface and link `Skyhigh SWG by SNMP`.
3. Set the macros below on the host if the defaults do not match.

**Macros**

| Macro | Default | Purpose |
|---|---|---|
| `{$SWG.OID.BASE}` | `.1.3.6.1.4.1.59732.2.7` | MIB root. Use `.1.3.6.1.4.1.1230.2.7` for releases older than 12.2.2 |
| `{$SWG.PROXY.PORT}` | `9090` | Proxy listener port |
| `{$SWG.PROBE.URL}` | `http://www.example.com/` | URL fetched through the proxy |
| `{$SWG.PROBE.EXPECTED_CODE}` | `200` | Expected HTTP code from the probe |
| `{$SWG.PROBE.TIMEOUT}` | `10s` | Probe timeout |
| `{$SWG.PROBE.NODATA}` | `5m` | Probe silence before alerting |
| `{$SWG.MIB.NODATA}` | `10m` | SWG MIB silence before alerting |
| `{$SWG.CPU.UTIL.MAX}` | `90` | CPU warning threshold (%) |
| `{$SWG.MEMORY.UTIL.MAX}` | `90` | Memory warning threshold (%) |
| `{$SNMP.TIMEOUT}` | `5m` | SNMP availability window |
| `{$ICMP_LOSS_WARN}` | `20` | ICMP loss warning threshold (%) |

**Collected data**

- Availability: ICMP ping/loss/latency, SNMP agent availability
- Proxy: TCP check on the proxy port, end-to-end HTTP probe through the proxy
- System: name, uptime, CPU and memory utilization (vendor MIB)
- Product: name, version
- Load: connected clients, open sockets, HTTP/HTTPS requests/s and traffic, transaction time, DNS resolution time
- Security: legitimate / blocked connections/s, malware detected/s

**Triggers**

| Trigger | Severity |
|---|---|
| Unavailable by ICMP ping | High |
| Proxy port is down | High |
| Proxy probe failed (no response) | High |
| Proxy probe returned unexpected HTTP code | Average |
| No SNMP data collection | Warning |
| No data from the SWG MIB | Warning |
| High ICMP ping loss | Warning |
| High CPU / memory utilization | Warning |
| Host has been restarted | Info |
| Product version has changed | Info |

Dependencies: SNMP, port and loss triggers depend on ICMP; probe triggers depend on the port trigger;
the SWG MIB trigger depends on SNMP.

**Validation**

Before linking, check the OID root answers:

```
snmpwalk -v2c -c <community> -On <swg_ip> .1.3.6.1.4.1.59732.2.7.2.5
```

If the proxy requires user authentication, the probe will return `407`: either whitelist the Zabbix
server/proxy IP in the SWG policy or set `{$SWG.PROBE.EXPECTED_CODE}` to `407`.
