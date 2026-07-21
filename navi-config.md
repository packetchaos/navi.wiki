# `navi config`

Configure permissions, scan-groups, users, user-groups, networks, sla, smtp, resend, routes, mail, keys and update the navi database

```text
Usage: navi config [OPTIONS] COMMAND [ARGS]...

  Configure permissions, scan-groups, users, user-groups, networks, sla, smtp,
  resend, routes, mail, keys and update the navi database

Options:
  --help  Show this message and exit.

Commands:
  agent         Perform common tasks against Agents and Agent Groups
  certificates  Parse plugin 10863(certificate information) into it's own...
  epss          Populate Navi DB with EPSS data
  exclude       Create or delete exclusions
  keys          Enter or Reset your Keys
  network       Create a new network, Change TTL in a network, move...
  optimize      Optimize the Database for Large environments
  permissions   Change Access Control Permissions
  resend        Enter or Overwrite your Resend information - the default...
  routes        Import custom route rules from a json file for vuln routing.
  scan          Create a Scanner Group
  sla           Set, Reset and Calculate SLAs
  smtp          Enter or Overwrite your SMTP information
  software      Parse the 3 software plugins and stuff the software into...
  ssh           Enter a ssh service account User Name, Password and/or...
  update        Update the local Navi DB, Change Base URL, and update EPSS
  url           Change the Base URL for Navi
  user          Enable, Disable or add users
```

## Subcommands

| Command | Description |
|---------|-------------|
| [[navi config agent]] | Perform common tasks against Agents and Agent Groups |
| [[navi config certificates]] | Parse plugin 10863(certificate information) into it's own table in the database |
| [[navi config epss]] | Populate Navi DB with EPSS data |
| [[navi config exclude]] | Create or delete exclusions |
| [[navi config keys]] | Enter or Reset your Keys |
| [[navi config network]] | Create a new network, Change TTL in a network, move assets or scanners |
| [[navi config optimize]] | Optimize the Database for Large environments |
| [[navi config permissions]] | Change Access Control Permissions |
| [[navi config resend]] | Enter or Overwrite your Resend information - the default email transport. |
| [[navi config routes]] | Import custom route rules from a json file for vuln routing. |
| [[navi config scan]] | Create a Scanner Group |
| [[navi config sla]] | Set, Reset and Calculate SLAs |
| [[navi config smtp]] | Enter or Overwrite your SMTP information |
| [[navi config software]] | Parse the 3 software plugins and stuff the software into a table called software |
| [[navi config ssh]] | Enter a ssh service account User Name, Password and/or private key path |
| [[navi config update]] | Update the local Navi DB, Change Base URL, and update EPSS |
| [[navi config url]] | Change the Base URL for Navi |
| [[navi config user]] | Enable, Disable or add users |

↩ [[CLI Reference]]
