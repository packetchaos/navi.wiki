# Getting Started

This page takes you from a fresh install to your first useful navi commands. For the concept
behind navi, see [[Deterministic Agentic Engine]]; for install details, see [[Install Navi]] and
[[Docker Deployment]].

## 1. Install

navi needs **Python 3.9+** (3.12 recommended).

```bash
pip install navi-pro
```

## 2. Add your Tenable API keys

Keys are stored locally in `navi.db` and never echoed to the screen.

```bash
navi config keys --a <ACCESS_KEY> --s <SECRET_KEY>
```

To check they went in correctly:

```bash
navi explore data query "select * from keys;"
```

## 3. First sync

This pulls your Tenable data into `navi.db`. On large tenants it is long-running — run it on the
CLI, not through an MCP tool call.

```bash
navi config update full
```

## 4. Explore and act

```bash
# See what navi sees
navi explore info assets
navi explore data query "select ip_address, fqdn from assets limit 10;"

# Tag every asset with a CISA KEV finding
navi enrich tag --cisa

# Export risk by business segment (includes ACR + AES)
navi export bytag

# Calibrate criticality for your crown jewels
navi enrich acr --tag "Tier:Production" --mod set --acr 9 --reason business
```

## Where to go next

- [[CLI Reference]] — the full command surface
- [[The Hounds]] — pre-built exposure hunts
- [[MCP Server]] — give an AI deterministic access to navi
- [[Query the Navi Database]] — the `navi.db` schema and example SQL
- [[Troubleshooting]] — sync errors, DB locks, memory tuning
