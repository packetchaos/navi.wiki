# Skills

Skills are the connective tissue between an AI and the navi engine. They encode the *correct* way
to use each part of navi — the right selectors, the safe patterns, the gotchas — so a model
orchestrates expert workflows instead of guessing at flags.

A skill is a packaged set of instructions an AI loads when a task matches. With navi's skills
installed, an agent driving the [[MCP Server]] knows how to tag by CISA KEV, calibrate ACR for a
business tier, export risk-by-tag, or run [[The Hounds]] — correctly, the first time.

## The catalog

| Skill | Covers |
|-------|--------|
| `navi` | Router + natural-language index into everything below |
| `navi-core` | Install, API keys, sync, `navi.db` schema, scale tuning |
| `navi-mcp` | Conventions for driving navi through the MCP tools |
| `navi-explore` | Querying and searching your data |
| `navi-enrich` | Asset tagging (plugin, CVE, CPE, KEV, port, SQL, and more) |
| `navi-acr` | Asset Criticality Rating calibration for Tenable One |
| `navi-export` | CSV exports, including risk-by-tag with ACR + AES |
| `navi-scan` | Create, launch, stop, and evaluate scans |
| `navi-was` | Web Application Scanning (DAST) |
| `navi-action` | Delete, rotate keys, encrypt, cancel exports |
| `navi-mail` | Emailing reports and files (double-gated) |
| `navi-remote-exec` | Remote command & file push over SSH (double-gated) |
| `navi-troubleshooting` | Fixing sync errors, DB locks, empty results |
| `the-hounds` | The playbook for the whole pack |

## How skills, the MCP, and the Hounds relate

- **Skills** teach the AI *how* to use navi correctly.
- **The [[MCP Server]]** gives the AI the actual tools to call.
- **[[The Hounds]]** are complete hunts that use both — the hunt logic from the `the-hounds` skill,
  the tool mechanics from the core skills, all grounded in `navi.db`.

Together they realize the [[Deterministic Agentic Engine]]: the skills and Hounds provide the
agentic know-how, and navi provides the deterministic data and actions underneath.

## Where skills live

When running the [[MCP Server]], skills are unpacked to the directory named by `NAVI_SKILL_DIR` so
that `navi://skill/...` resources resolve. See [[MCP Server]] for the environment setup.

## See also

- [[MCP Server]] — the tools skills drive
- [[The Hounds]] — skills applied to real exposure hunts
- [[CLI Reference]] — the underlying commands
