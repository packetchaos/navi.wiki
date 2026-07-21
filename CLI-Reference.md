# CLI Reference

navi is organized into command groups. Every command is a real, deterministic operation against
`navi.db` or the Tenable API — see [[Deterministic Agentic Engine]].

```
navi <group> <command> [options]
```

The pages below are generated from navi's actual `--help` output — one page per command, with every
option and default. Check your installed version with `navi explore info version`.

## Command groups

| Group | What it does |
|-------|--------------|
| [[navi config]] | Keys, data sync, networks, users, SSH and email setup |
| [[navi explore]] | Query and search your data (`navi.db` and the Tenable API) |
| [[navi enrich]] | Tag assets and calibrate ACR |
| [[navi export]] | Export data to CSV |
| [[navi scan]] | Create and control scans |
| [[navi was]] | Web Application Scanning (DAST) |
| [[navi action]] | Automation: mail, remote push, delete, rotate, encrypt, and more |

Each group page lists its subcommands and links to a full page for each one.

## Featured guides

Some commands have a deeper how-to guide:

- [[Emailing Reports]] — `navi action mail` (Resend, SMTP, HTML bodies)
- [[Remote Execution]] — `navi action push` (multi-host, key auth, reboots, retries)
- [[Query the Navi Database]] — the `navi.db` schema and example SQL

## Driving navi from an AI

Every group is also available through the [[MCP Server]] as typed tools, guided by the [[Skills]]
and orchestrated by [[The Hounds]].
