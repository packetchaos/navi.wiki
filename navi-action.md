# `navi action`

Add Agents to groups, Deploy Navi Services, Mail Commands/files, CnC using push, cancel asset/vuln exports and delete tags, users, scans etc

```text
Usage: navi action [OPTIONS] COMMAND [ARGS]...

  Add Agents to groups, Deploy Navi Services, Mail Commands/files, CnC using
  push, cancel asset/vuln exports and delete tags, users, scans etc

Options:
  --help  Show this message and exit.

Commands:
  automate  Automate Navi tasks from a Spreadsheet
  cancel    Choose your export type --> assets: '-a' or vulns: '-v' with...
  decrypt   Decrypt a File encrypted by Navi
  delete    Delete objects from Tenable Vulnerability Management
  deploy    Deploy Navi Services using prebuilt Docker Containers
  encrypt   Encrypt an file for save transfer
  mail      Mail yourself a Report - uses Resend when a key is configured
  plan      Create/Update or Run your Navi Tag Plan
  push      Push a command or file to one or more Linux targets over SSH
  rotate    Rotate a Users API keys
```

## Subcommands

| Command | Description |
|---------|-------------|
| [[navi action automate]] | Automate Navi tasks from a Spreadsheet |
| [[navi action cancel]] | Choose your export type --> assets: '-a' or vulns: '-v' with the corresponding UUID |
| [[navi action decrypt]] | Decrypt a File encrypted by Navi |
| [[navi action delete]] | Delete objects from Tenable Vulnerability Management |
| [[navi action deploy]] | Deploy Navi Services using prebuilt Docker Containers |
| [[navi action encrypt]] | Encrypt an file for save transfer |
| [[navi action mail]] | Mail yourself a Report - uses Resend when a key is configured |
| [[navi action plan]] | Create/Update or Run your Navi Tag Plan |
| [[navi action push]] | Push a command or file to one or more Linux targets over SSH |
| [[navi action rotate]] | Rotate a Users API keys |

↩ [[CLI Reference]]
