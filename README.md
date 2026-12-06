# Agent Security

Product research and plan for building an MCP-focused agent security suite.

## TL;DR

A three-piece suite targeting the MCP protocol:

1. **Static Scanner** — detects 5 categories of risk (tool description as instruction, unbounded extraction, command concatenation, unlocked dependencies, over-permissioned tools).
2. **Runtime Interceptor** — a proxy sitting between the agent and MCP servers, blocking high-severity `tools/call` events and logging everything.
3. **Audit Report** — same data rendered three ways: for engineers (issue list + fix), for managers (risk level + blast radius), for compliance (evidence chain + timestamps).

**Positioning:** Build the **ruler** (taxonomy + benchmark), not the gate. The gatekeeper layer is already taken (Zenity → F5).

## Why This First

- Proven market: Zenity $125M Series C → F5 acquisition; HiddenLayer $100M Series B; Snyk open-sourced mcp-scan.
- Technical fit: static analysis + rules engine — well within compiler / low-level patch experience.
- 6-month evidence path: open-source repo → census of 100 public MCP servers → 3 CVEs → public benchmark → NLnet grant application.

## Documents

| File | Description |
|---|---|
| [`agent-security.md`](./agent-security.md) | Full product plan — benchmarks, taxonomy, architecture, 7-day MVP, 6-month roadmap |

## Quick Spec

- **Language:** Python
- **Parsing:** AST + regex hybrid
- **Storage:** SQLite (logs) + JSON (rules)
- **Distribution:** CLI first, then Docker
- **7-day MVP:** 50 rules across 5 categories, proxy interceptor, HTML report, 10 real MCP servers scanned

All content in this repository is written in English and released publicly.
