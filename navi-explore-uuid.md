# `navi explore uuid`

Get Asset details based on IP or UUID

```text
Usage: navi explore uuid [OPTIONS] IPADDR

  Get Asset details based on IP or UUID

Options:
  --plugin_id, --plugin TEXT  Find Details on a particular plugin ID
  -p, -patch                  Patch Information - 66334
  -t, -tracert                Trace Route - 10287
  -o, -processes              Process Information - 70329
  -c, -connections            Connection Information - 64582
  -s, -services               Services Running - 22964
  -r, -firewall               Local Firewall Rules - 56310
  -patches                    Missing Patches - 38153
  -d                          Scan Detail: 19506 plugin output
  -apps, -software            Find software installed on Unix(22869) of
                              windows(20811) hosts
  -e, -exploit                Display Solution, Description for each Exploit
  -critical                   Display Plugin Output for each Critical Vuln
  -details                    Details on an Asset: IP, UUID, Vulns, etc
  -vulns                      Display all vulnerabilities and their plugin IDs
  -informational, -info       Display all info plugins and their IDs
  -cves                       Display all cves found on the asset
  -compliance, -audits        Display all Compliance info for a given asset
                              UUID
  --help                      Show this message and exit.
```

↩ [[navi explore]]
