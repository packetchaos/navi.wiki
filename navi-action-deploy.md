# `navi action deploy`

Deploy Navi Services using prebuilt Docker Containers

```text
Usage: navi action deploy [OPTIONS] COMMAND [ARGS]...

  Deploy Navi Services using prebuilt Docker Containers

Options:
  --help  Show this message and exit.

Commands:
  agent-group-tags         Tag each asset by the agent group membership
  all-tags                 Deploy the All tags solution.
  critical-tags            Deploy Navi Critical Tags Docker solution
  dependency-scan          Deploy Navi Dependency Scan solution
  discovery-then-vulnscan  Deploy Navi Discovery then Vuln Scan solution
  mitre-tags               Deploy Navi Mitre Tags Docker solution
  port-tagging             Tag each asset by the ports found open
  scan-tags                Deploy Navi Scantime Tagging solution
  tag-center               Deploy navi enrich tag Center using a Docker...
  user-tags                Deploy the User Tags solution
  was-reporter             Deploy Navi Was Reporter using a Docker...
```

## Subcommands

| Command | Description |
|---------|-------------|
| [[navi action deploy agent-group-tags]] | Tag each asset by the agent group membership |
| [[navi action deploy all-tags]] | Deploy the All tags solution. |
| [[navi action deploy critical-tags]] | Deploy Navi Critical Tags Docker solution |
| [[navi action deploy dependency-scan]] | Deploy Navi Dependency Scan solution |
| [[navi action deploy discovery-then-vulnscan]] | Deploy Navi Discovery then Vuln Scan solution |
| [[navi action deploy mitre-tags]] | Deploy Navi Mitre Tags Docker solution |
| [[navi action deploy port-tagging]] | Tag each asset by the ports found open |
| [[navi action deploy scan-tags]] | Deploy Navi Scantime Tagging solution |
| [[navi action deploy tag-center]] | Deploy navi enrich tag Center using a Docker container: navigate to http://localhost:5000 |
| [[navi action deploy user-tags]] | Deploy the User Tags solution |
| [[navi action deploy was-reporter]] | Deploy Navi Was Reporter using a Docker container: navigate to http://localhost:5004 |

↩ [[navi action]]
