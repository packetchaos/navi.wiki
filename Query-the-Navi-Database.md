# Query the Navi Database

navi stores everything it syncs from Tenable in a local SQLite database, `navi.db`. Querying it is
the heart of the [[Deterministic Agentic Engine]] — real, reproducible answers straight from your
data. There is no SQL correction, so be precise with your queries.

## Display results of a query

```bash
navi explore data query "<your query>"
```

## Export results of a query to CSV

```bash
navi export query "<your query>"
```

## Tables

**Vulns table — `vulns`**

```
navi_id integer PRIMARY KEY
asset_ip text
asset_uuid text
asset_hostname text
first_found text
last_found text
output text
plugin_id text
plugin_name text
plugin_family text
port text
protocol text
severity text
scan_completed text
scan_started text
scan_uuid text
schedule_id text
state text
cves text
score text
exploit text
xrefs text
synopsis text
see_also text
solution text
version text
description text
cvss3_base_score text
cvss3_temporal_score text
cvss_base_score text
cvss_temporal_score text
OSes text
```

**Assets table — `assets`**

```
ip_address text
hostname text
fqdn text
uuid text PRIMARY KEY
first_found text
last_found text
operating_system text
mac_address text
agent_uuid text
last_licensed_scan_date text
network text
acr text
aes text
aws_id text
aws_ec2_instance_state text
aws_ec2_name text
aws_ec2_region text
aws_availability_zone text
gcp_instance_id text
gcp_project_id text
gcp_zone text
```

**Tags table — `tags`**

```
tag_id integer PRIMARY KEY
asset_uuid text
asset_ip
tag_key text
tag_uuid text
tag_value text
tag_added_date text
```

**Compliance table — `compliance`**

```
asset_uuid text
actual_value text
audit_file text
check_id text
check_info text
check_name text
expected_value text
first_seen text
last_seen text
plugin_id text
reference text
see_also text
solution text
status text
```

**WAS table — `apps`**

```
name text
uuid text PRIMARY KEY
target text
scan_completed_time text
pages_audited text
pages_crawled text
requests_made text
critical_count text
high_count text
medium_count text
low_count text
info_count text
owasp text
tech_list text
config_id text
```

## Query examples

Everything in the assets table:

```bash
navi explore data query "select * from assets;"
navi export query "select * from assets;"
```

Everything in the vulns table:

```bash
navi explore data query "select * from vulns;"
navi export query "select * from vulns;"
```

IP, MAC, FQDN by plugin ID 19506 (join vulns to assets):

```bash
navi explore data query "SELECT vulns.asset_ip, assets.fqdn, assets.mac_address
FROM vulns
LEFT OUTER JOIN assets
ON assets.ip_address = vulns.asset_ip where vulns.plugin_id='19506';"
```

Then export it — columns follow the order of your SELECT:

```bash
navi export query "SELECT vulns.asset_ip, assets.fqdn, assets.mac_address
FROM vulns
LEFT OUTER JOIN assets
ON assets.ip_address = vulns.asset_ip where vulns.plugin_id='19506';"
```

The same, excluding plugin 11219:

```bash
navi explore data query "SELECT vulns.asset_ip, assets.fqdn, assets.mac_address
FROM vulns
LEFT OUTER JOIN assets
ON assets.ip_address = vulns.asset_ip where vulns.plugin_id='19506'
AND NOT vulns.plugin_id='11219';"
```

FQDN and all compliance for a given UUID:

```bash
navi export query "SELECT assets.fqdn, compliance.*
FROM compliance
LEFT OUTER JOIN assets
ON assets.uuid = compliance.asset_uuid
where asset_uuid='<uuid>';"
```

Count assets and non-informational vulnerabilities:

```bash
navi explore data query "select count(uuid) from assets;"
navi explore data query "select count(*) from vulns where severity !='info';"
```

## See also

- [[CLI Reference]] · [[navi explore]] · [[navi export]]
