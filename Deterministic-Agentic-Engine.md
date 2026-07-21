# Deterministic Agentic Engine

navi is a **Deterministic Agentic Engine** for exposure management. This page explains what that
means and why it matters.

## The problem with "just an AI agent"

Most AI agents guess. They summarize, approximate, and occasionally invent an asset or a CVE that
was never there. That's acceptable for a chat. It is **not** acceptable for security work, where a
wrong answer means an unpatched host, a missed exposure, or a bad decision made with confidence.

If you ask a generic LLM "which of my assets have a known-exploited vulnerability?", it will
produce something that *looks* like an answer. You have no way to know whether it's real.

## navi's answer: separate orchestration from truth

navi splits the problem in two:

- **The facts are deterministic.** Every answer and every action is a real, reproducible tool call
  — against a local mirror of *your* Tenable data (`navi.db`) or the Tenable API directly. Ask the
  same question twice and you get the same answer. There is no hallucinated finding, no fabricated
  asset, no fuzzy summary standing in for ground truth.
- **The orchestration is agentic.** An AI (or you) decides *what* to hunt, *how* to tag, *when* to
  scan, *what* to remediate — and then calls navi's tools to do it. The intelligence is in the
  decisions; the data is never invented.

That separation is the whole point: agentic flexibility on top of deterministic truth.

## `navi.db` — ground truth on disk

The engine syncs Tenable VM, Tenable One, and Tenable WAS into `navi.db`, a local SQLite database
you can query in milliseconds. Because it is real, structured data:

- Queries return the same result every time — they're reproducible and auditable.
- An agent can explore millions of assets without paging through an API or a UI.
- Nothing an agent reports can drift from what Tenable actually holds; if it isn't in your data, it
  isn't in the answer.

See [[Query the Navi Database]] for the schema and example queries.

## How it fits together

```mermaid
flowchart LR
    T[Tenable VM / One / WAS] -->|sync| N[navi engine]
    N <-->|SQL| DB[(navi.db)]
    N -->|API writes| T
    subgraph Agent side
      C[Claude / any MCP client] --> M[navi-mcp server]
      SK[Skills] -.guides.-> C
      HO[The Hounds] -.playbooks.-> C
    end
    M -->|deterministic tool calls| N
```

- **[[CLI Reference|CLI Reference]]** — the engine itself, usable directly at a terminal.
- **[[MCP Server]]** — exposes the engine to an AI as typed tools, behind a write-gate.
- **[[Skills]]** — teach the AI the correct way to use each tool.
- **[[The Hounds]]** — pre-built hunts grounded in exact navi selectors.

## Why this beats a generic agent

| | Generic LLM agent | navi (deterministic agentic) |
|---|---|---|
| Source of facts | The model's guess | `navi.db` / Tenable API |
| Same question, same answer? | Not guaranteed | Always |
| Can it invent an asset/CVE? | Yes | No |
| Auditable | Rarely | Every action is a real tool call |
| Safe by default | Depends | Reads are free; writes are gated |

Continue to [[The Hounds]] to see the concept applied to real exposure hunts, or [[MCP Server]] to
give your own AI access.
