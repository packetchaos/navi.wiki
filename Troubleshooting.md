# Troubleshooting

Common issues running navi, and how to resolve them.

## The Docker container keeps getting "Killed"

navi uses threading to speed up downloads — it pulls 50-asset chunks across 10 threads, and since
vulnerabilities per asset vary, memory can spike above 2 GB. Increase Docker's memory to **4 GB**
for under 10,000 assets and **8 GB** for larger asset counts.

- [Directions for Mac](https://docs.docker.com/docker-for-mac/#memory)
- [Directions for Windows](https://docs.docker.com/docker-for-windows/#advanced)

## Database is locked

Reduce navi to a single thread to avoid SQLite lock contention. More RAM and running navi on an SSD
also help.

```bash
navi config update full --threads 1
```

## The first sync / a long sync times out through MCP

A full sync of a large tenant can exceed the MCP tool-call timeout. Run long syncs on the **CLI**,
not through an MCP tool:

```bash
navi config update full
```

## Empty results / missing assets

Make sure the sync completed and your keys are valid. Re-check your keys:

```bash
navi explore data query "select * from keys;"
# or re-enter and view them on screen:
navi config keys -clear
```

If a recent sync looks incomplete, re-run `navi config update full` and watch for errors.

## What navi version am I on?

```bash
navi explore info version
```

## Scale and performance

navi has been tested against a tenant with **1.5M+ assets and 160M+ vulnerabilities** — roughly
30 minutes for Tenable to prepare the export, ~60 minutes to download and parse into an ~80 GB
`navi.db`, with plugin queries returning in ~2 seconds.

Query performance improvements in 6.2.3+ include: three indexes to reduce vuln query time, export
chunks reduced to 50 assets, SQLite synchronous mode off during downloads, and DB cache raised to
10,000.

## More help

- [[Getting Started]] · [[Install Navi]] · [[Query the Navi Database]]
- [DeepWiki](https://deepwiki.com/packetchaos/navi) — ask questions about the codebase
