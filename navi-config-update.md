# `navi config update`

Update the local Navi DB, Change Base URL, and update EPSS

```text
Usage: navi config update [OPTIONS] COMMAND [ARGS]...

  Update the local Navi DB, Change Base URL, and update EPSS

Options:
  --help  Show this message and exit.

Commands:
  agents      Create and Update the Agent table for more advanced Agent...
  assets      Update the Asset Table
  compliance  Update the Compliance data
  everything  Update Everything:Assets, Vulns, Audits, Agents, Fixed,...
  fixed       Update Navi DB with Fixed data for SLA processing
  full        Perform a full update (30d Vulns / 90d Assets); Delete the...
  paths       Divide routes by Paths found in the plugin output
  plugins     Populate the Plugin database with All of Tenable's plugins
  route       Group Plugins by Application/Operating system for routing...
  tone        TONE
  vulns       Update the vulns Table
  was         Update the Navi DB with WAS data
  zipper      Create a zipper table for merging EPSS data with Plugins
```

## Subcommands

| Command | Description |
|---------|-------------|
| [[navi config update agents]] | Create and Update the Agent table for more advanced Agent use-cases |
| [[navi config update assets]] | Update the Asset Table |
| [[navi config update compliance]] | Update the Compliance data |
| [[navi config update everything]] | Update Everything:Assets, Vulns, Audits, Agents, Fixed, EPSS, WAS, Software and Certs |
| [[navi config update fixed]] | Update Navi DB with Fixed data for SLA processing |
| [[navi config update full]] | Perform a full update (30d Vulns / 90d Assets); Delete the current Database |
| [[navi config update paths]] | Divide routes by Paths found in the plugin output |
| [[navi config update plugins]] | Populate the Plugin database with All of Tenable's plugins |
| [[navi config update route]] | Group Plugins by Application/Operating system for routing vulns |
| [[navi config update tone]] | TONE |
| [[navi config update vulns]] | Update the vulns Table |
| [[navi config update was]] | Update the Navi DB with WAS data |
| [[navi config update zipper]] | Create a zipper table for merging EPSS data with Plugins |

↩ [[navi config]]
