# The Hounds

The Hounds are a pack of exposure-management agents that run over navi (`navi.db` + the Tenable
API). Each Hound is a focused hunter with its own detection logic, tag scheme, and exact navi
selectors — not generic advice, but a repeatable hunt grounded in your data.

Run one by name, or **release the whole pack**.

## The pack

| Hound | Hunts for |
|-------|-----------|
| **Laelaps** | CISA KEV — known-exploited vulnerabilities |
| **Certania** | Certificates — expiry, weak crypto, trust issues |
| **Heimdall** | Post-quantum readiness |
| **Fenrir** | Attack paths |
| **Cerberus** | IoT / OT exposure |
| **Pythia** | AI / ML inventory |
| **Atlas** | Asset ownership and accountability |
| **Mimir** | Software inventory |
| **Charon** | End-of-life / unsupported software |
| **Anubis** | ACR calibration |
| **Chronos** | Scan health and coverage |
| **Sirius** | Agent groups |
| **Garmr** | Stale tag cleanup |
| **Orthrus** | MITRE ATT&CK mapping |
| **Argus** | Custom / homegrown apps |
| **Argos** | Single-asset deep dive |
| **Sphinx** | Environment overview ("On the Scent") |
| **Covenant** | The AI Contract — guardrails for the whole pack |

## How the Hounds work

Each Hound follows the same deterministic pattern:

1. **Detect** — query `navi.db` (or the Tenable API) with the Hound's specific selectors to find
   the exposure it hunts.
2. **Tag** — apply a consistent, named tag scheme so the findings are visible in Tenable and
   reusable by other workflows.
3. **Report** — summarize what it found, grounded entirely in real data.
4. **Act (optional, gated)** — where appropriate, drive remediation through navi's action tools.

Because every step is a real navi tool call, a Hound's output is reproducible and auditable — the
[[Deterministic Agentic Engine]] principle applied to a specific class of exposure.

## Running the Hounds

The Hounds run through an MCP-capable AI (such as Claude) with the navi tools and the `the-hounds`
skill available. You can:

- **Run one Hound by name** — e.g. "run Laelaps" to hunt CISA KEV exposure, or "run Certania" for
  certificate issues.
- **Release the pack** — "release the hounds" runs the full set for a broad exposure sweep.
- **Start with the overview** — Sphinx ("On the Scent") gives a fast environment overview and is a
  good first run.

The Hounds always use the navi tool mechanics from the core skills ([[Skills]]) — they supply the
hunt logic; navi supplies the deterministic data and actions.

## Guardrails: the AI Contract

**Covenant** encodes the guardrails the pack operates under — the rules that keep an agentic run
safe and predictable. Combined with navi's write-gate (see [[MCP Server]]), it ensures the Hounds
can look freely but only *act* when you've explicitly allowed it.

## See also

- [[Deterministic Agentic Engine]] — the principle behind the pack
- [[MCP Server]] — how an AI gets access to navi
- [[Skills]] — the playbooks that drive the tools
