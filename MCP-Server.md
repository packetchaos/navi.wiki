# MCP Server

`navi-mcp` exposes the navi engine to any MCP-capable AI (Claude and others) as typed tools. The
AI orchestrates; navi supplies deterministic data and actions. Reads are always safe; anything that
changes state is gated.

The server lives in the [`navi-mcp-suite/`](https://github.com/packetchaos/navi) folder of the navi
repo and speaks the streamable HTTP transport on port `8000`.

## Quickstart (Docker)

```bash
# Build the image (from the repo root)
docker build -f navi-mcp-suite/Dockerfile -t navi-mcp:latest .

# Store keys + do the first sync into a persistent volume
docker run --rm -v navi-data:/data navi-mcp:latest navi config keys --a <ACCESS> --s <SECRET>
docker run --rm -v navi-data:/data navi-mcp:latest navi config update full

# Serve over HTTP on :8000
docker run -d -p 8000:8000 -v navi-data:/data navi-mcp:latest
```

> **First sync is long-running.** Run `navi config update full` on the CLI (as above), not through
> an MCP tool call — a full sync of a large tenant will exceed the MCP tool-call timeout. See
> [[Troubleshooting]].

## Environment variables

**Core runtime** — where the server finds navi and its data:

| Variable | Purpose |
|----------|---------|
| `NAVI_WORKDIR` | Where `navi.db` and CSV exports live (mount a volume). |
| `NAVI_BIN` | Absolute path to the `navi` binary. |
| `NAVI_SKILL_DIR` | Unpacked skills, so `navi://skill/...` resources resolve. |

**Capability gates** — every one defaults to *off*; set to `1` to unlock the tools it guards:

| Variable | Unlocks |
|----------|---------|
| `NAVI_MCP_ALLOW_WRITES` | State-changing tools at all (tagging, ACR, scan, delete). Required before any gate below has effect. |
| `NAVI_EMAIL` | Emailing reports/files (`navi_action_mail`). Second gate on top of writes. |
| `NAVI_REMOTE_CODE_EXECUTION` | Remote command & file push over SSH (`navi_action_push`). Second gate on top of writes. |

**Integration keys** — for the agent and delivery layers:

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Powers the Claude-driven orchestration layer that runs the Hounds and natural-language workflows. |
| `RESEND_API_KEY` | Resend key for emailing reports without an SMTP server (see [[Emailing Reports]]). |
| `HOUNDS_FROM` | Verified sender address for emailed reports. |

> Tenable API keys are **not** environment variables — set them once into the mounted volume with
> `navi config keys --a <ACCESS> --s <SECRET>` so they live in `navi.db`, never in the process
> environment or an image layer.

## The write-gate

Reads are always safe. Anything that changes state is **double-guarded**:

1. The server must be started with `NAVI_MCP_ALLOW_WRITES=1`.
2. Each write call must pass `confirm=True`.

The two most sensitive actions raise the bar further — **emailing** (`NAVI_EMAIL=1`) and **remote
command execution** (`NAVI_REMOTE_CODE_EXECUTION=1`) each need their own dedicated flag on top of
the write-gate. An agent can look all day; it can only *act* when you've explicitly let it.

## Tool surface

The server exposes navi's capabilities as typed tools, including:

- **Explore** — query and search `navi.db` (`navi_explore_query`, `navi_explore_data`,
  `navi_explore_info`, `navi_explore_api`).
- **Enrich** — tagging and ACR (`navi_enrich_tag`, `navi_enrich_acr`, `navi_enrich_add`).
- **Export** — CSV exports (`navi_export`).
- **Scan** — scan control (`navi_scan`).
- **WAS** — web application scanning (`navi_was`).
- **Action** — delete, rotate, encrypt/decrypt, cancel, and the double-gated mail and push
  (`navi_action_*`).
- **Config** — read and update configuration (`navi_config`, `navi_config_update`).

Some CLI commands are intentionally **not** exposed through MCP; see the [[Skills]] (`navi-mcp`) for
the full list and conventions.

## See also

- [[Deterministic Agentic Engine]] — why the data is trustworthy
- [[Skills]] — how the AI learns to drive the tools
- [[The Hounds]] — pre-built hunts that run on top of the MCP
