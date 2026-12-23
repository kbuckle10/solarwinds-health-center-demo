# SolarWinds Health Center — Portfolio Demonstration (v4.3.0)

An independent, interactive demonstration of an enterprise network monitoring health assessment dashboard.

**All data is synthetic.** The example contains 240 fictional nodes, six fictional polling engines and 96 fabricated TCP connection streams. It contains no production data, credentials, collector scripts, SQL access or real packet captures. IP addresses are documentation-only examples.

## Explore

- Independent polling engine heartbeat, completion, uptime freshness and operational health
- Sync eligibility (SNMP, WMI or Agent with PolledStatus = 1), missing uptime timestamps and explicit percentage denominators
- Registered versus management IP, DNS resolution, configured addresses and independent TCP probe outcomes
- Interactive TCP handshake explorer with fictional SYN, SYN-ACK, ACK, FIN, RST and retransmission evidence; filter by poller, address, port, outcome, closure or packet type
- Network Intelligence: synthetic interface instability, parent-outage correlation, utilization/error/discard rankings, device resource rankings and hourly telemetry explorer
- Response time, CPU, memory and interface sample coverage
- CMDB readiness, fictional inventory, alerts and selected platform diagnostics
- Search, sorting, filtered CSV exports and light/dark themes

Open [index.html](index.html) locally after downloading it, or visit the [GitHub Pages demo](https://kbuckle10.github.io/solarwinds-health-center-demo/). The dashboard is self-contained and has no network dependencies.

This is a portfolio demo, not a live monitoring system. The packet sequences and connection results are fabricated; no DNS lookup, capture or TCP connection was performed. Some technical sections are intentionally unmodeled. No live SQL queries are performed. Not affiliated with SolarWinds or BMC.

Network Stability Analytics adds interactive market and poller rankings, reboot groupings, event trends, recovery rankings and a drilldown inspector. All example data is fictional.

Phase 2/3 demo includes fictional capacity trajectories, coverage gates, performance anomalies, logical assignments and explicit synthetic relationship/dependency records. No actual device, CMDB or SolarWinds integration is performed.

Native relationship and sensor examples are fabricated; no actual native database metadata, neighbor records or production identifiers are included.

The trend, diagnostic and recommended action views use fictional evidence only.

Status-aware packet loss, grouped investigations, data quality and fixed-cohort capacity snapshots are demonstrated using fabricated examples. The local range filters reflect available synthetic history only.

Chart labels, interpretation and four selectable market event heatmaps use synthetic data only.

- Poller Outage Impact Analytics: synthetic stale heartbeat, graph interruption, selectable uptime-age comparison, potential monitoring scope, transport evidence and investigation guidance.

### v4.2.5 — Event collection coverage and poller recommendations

In the private collector, when the event cap is exceeded, live collection attempts up to two shorter windows (from 72, 24, 6 hours, strictly below the request). The report labels requested and collected windows, retry counts, and retention uncertainty. If retries fail or still exceed the cap, cycle analytics remain withheld. Set -NetworkEventLimit 20000 to expand the bounded cap; historical telemetry is unaffected. Prescriptive Analytics now prioritizes independent engine outage, graph-gap, management TCP and DNS investigations and collection failures. Engine IDs are grouped separately from node IDs.

### v4.2.6 — Synchronization Analytics

Descriptive Analytics → Nodes not synchronizing — analytics groups the original synchronization evidence with an inventory-derived selectable 1/2/4/8/24-hour comparison (default 1h; configured threshold retained). Native dashboard SWQL is not verified. Filter by method and engine, compare assigned and eligible denominators, and export stale details. Missing and future-dated timestamps are distinct observations; future values do not establish freshness. Graph coverage remains separate. Raw heartbeat statuses including Suspected Down are red. The private collector additionally retries shorter event windows after a timeout, subject to the existing bounded retry policy.

### v4.2.7 — Synchronization community details

The selectable stale-node table includes SNMP version and Community, also in its filtered CSV. The collector includes community values only for sync-eligible SNMP inventory rows aged at least 1 hour (the shortest supported threshold), preserving the existing default masking and explicit -ShowCommunity policy. Older inventory caches cannot recover uncollected communities; rerun a live collection. Unmasked HTML, Excel, CSV and collection artifacts must remain private. The public demo uses fabricated strings only.

### v4.2.8 — Dashboard synchronization reconciliation

15 minutes is the dashboard-comparison default; set local settings SyncHours=0.25 and GraphHours=1 explicitly when upgrading older configurations. Configured SQL-derived detail, rollups and exports then share that cutoff. The primary comparison shows stale SNMP/WMI/Agent nodes with PolledStatus=1 over all SNMP/WMI/Agent nodes (irrespective of eligibility); the additional eligible and assigned percentages remain separately labeled. This is an empirically matched approximation until native widget definitions are provided. Graph freshness defaults to one hour; heartbeat and graph observation timestamps are snapshot evidence, not live state. Historical threshold choices remain available. The demo is fictional and may retain an 8-hour configured baseline to illustrate comparison.

### v4.2.9 — Native SWQL widget rules

Native dashboard reconciliation is separate from independent PolledStatus diagnostics. The supplied method/detail widgets exclude ICMP and statuses 0,2,9,12 and require engine and custom-property joins; strictly older than 30 minutes. Total uses the same joins/status filter without age. Percentage uses all non-ICMP nodes without joins and counts status-filtered stale nodes. Per-poller numerator uses the status/age/method filter without the custom-property join; denominator is all assigned nodes. Graph gaps use MAX(DateTime) over retained ResponseTime history for status-filtered nodes with history. SQL translations use ServerName rather than SWQL DisplayName and the discovered dbo.ResponseTime view; validate against live SWQL, query failures remain not assessed. Native rule is fixed regardless of -SyncHours or -GraphHours. Community remains opt-in unmasked; the dashboard SNMP version is the vendor community-presence heuristic alongside recorded SNMPVersion. Older caches lack native evidence.

### v4.3.0 — Synchronization at a glance

The Overview and Nodes Not Synchronizing views start with native 30-minute synchronization KPI cards, a percentage-population bar, a method distribution donut with clickable legend, a top-eight poller ranking by stale count (bar = stale / assigned), and a graph-gap/heartbeat evidence table. The percentage denominator includes all non-ICMP nodes; the status-filtered Total is a separate widget population and the complement is not labeled healthy. Missing collections remain not assessed and valid empty results show zero. All visuals support the original evidence drilldowns; no new database queries are required.
