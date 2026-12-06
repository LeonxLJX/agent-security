# Direction One: Agent Security (Do This First)

## Why This First

Three reasons, all valid:

- **There are existing templates to copy from.** This market has already been validated in 2025–2026: Zenity raised a $125M Series C and was then acquired by F5, HiddenLayer raised a $100M Series B, and Snyk acquired Invariant Labs and open-sourced mcp-scan. **The path is already paved — you don't need to prove the market exists.**
- **The technical barrier is well within your capability.** A scanner is static analysis plus a rules engine. You've written compilers and low-level patches — this is a step down in complexity for you.
- **You can produce verifiable evidence in 6 months.** Open-source repos, scan reports, CVEs, articles — none of these depend on customers, only on you doing the work.

**Do this first not because it's worth more, but because it's the only one that doesn't require anyone else's approval.**

---

## Who to Copy, What to Copy, What Not to Copy

| Benchmark | Copy This | Do NOT Copy This |
|---|---|---|
| **Zenity** | Product layering: Discover → Assess → Runtime Protection — three progressive layers | Their sales playbook. They sell to CISOs, which requires a decade of connections you don't have. |
| **mcp-scan** (Snyk open-source, Apache 2.0) | Scanner shape, proxy real-time interception implementation, report structure | Its rule set. Rules are their asset — copying them is plagiarism. You grow your own. |
| **HiddenLayer** | The category term "Agentic Runtime Security" is taken — use different words | Model file scanning. That's a different tech stack, irrelevant to you. |
| **Cisco mcp-scanner** | CLI tool interaction design | Their enterprise distribution channels |

**Key judgment: Zenity being acquired by F5 means the "gatekeeper" layer is already taken.**

So you don't build a gate — you build a **ruler** — benchmark, test suite, taxonomy. See below for reasons.

---

## Four Things You Can Copy Directly

These four items don't need originality. Take them and adapt:

1. **Scanner input/output format** — what the JSON report looks like, how fields are arranged. Directly benchmark.
2. **Proxy interception implementation** — intercepting the `tools/call` layer in the MCP protocol. Open-source implementations are already clear.
3. **Report templates** — what sections an audit report should have. Copy the structure, not the text.
4. **Pricing structure** — per-seat, per-scan, annual subscription. See how others slice it.

**Copying these is not embarrassing — it's industry practice. Your originality lives in the taxonomy and evaluation standards.**

---

## The Product: Three-Piece Suite

### 1. Scanner (Static)

Takes an MCP server's configuration or code as input; outputs a risk list.

**What it checks (this is your taxonomy — five categories):**

| Category | Typical Issue |
|---|---|
| Tool description used as instruction | Instructions hidden in `description` fields; the model executes them as commands |
| Unbounded extraction | Extraction path not validated — arbitrary write location (Zip Slip) |
| Command concatenation | User input directly concatenated into shell |
| Unlocked dependencies | No version locking — supply chain can be poisoned |
| Over-permissioned | Requests unnecessary file/network permissions |

**Output format:** Each finding includes `Severity / Location / Evidence / Fix Suggestion / Reference CVE`.

### 2. Interceptor (Runtime)

A proxy sitting between the Agent and the MCP server, checking `tools/call` in real time.

- Hit a high-severity rule → block and log
- Hit a medium-severity rule → allow but alert
- All calls are logged and replayable

**This layer is the physical implementation of "auditability" — and what distinguishes you from a pure scanner.**

### 3. Report (Deliverable)

A PDF or web page, designed for three audiences:

- For engineers: issue list + fix code
- For managers: risk level + blast radius
- For compliance: evidence chain + timestamps

**Same data, three presentations. This is a product, not a script.**

---

## Technical Architecture

```
MCP Server Config / Code
        │
        ▼
  ┌─────────────┐
  │ Static Scan │──→ Risk List (JSON)
  └─────────────┘
        │
        ▼
  ┌─────────────┐
  │ Proxy Inter │──→ Real-time Log (JSONL)
  └─────────────┘
        │
        ▼
  ┌─────────────┐
  │Report Gen   │──→ PDF / HTML
  └─────────────┘
```

- Language: Python (you know it best; the ecosystem is richest)
- Parsing: AST + regex hybrid — not pure regex
- Storage: SQLite (logs) + JSON (rules)
- Distribution: CLI first, then Docker

---

## What to Do in 7 Days

| Day | Task | Deliverable |
|---|---|---|
| 1 | Define the five-category taxonomy; write rule format | `rules/` directory with 20 rule skeletons |
| 2 | Static scanner core | Can scan one MCP config and output JSON |
| 3 | Expand rules to 50 | 10 per category across all 5 |
| 4 | Proxy interceptor | Can intercept `tools/call` and write logs |
| 5 | Report generator | One HTML report |
| 6 | Run 10 real MCP servers through it | 10 real findings |
| 7 | Write README + publish to GitHub | Public repo |

**Day 6 is critical — you must find real issues, not self-created samples.**

---

## 6-Month Evidence Roadmap

Don't chase revenue. Chase "being cited":

- **Month 1:** Open-source repo + first technical article (on the five-category taxonomy)
- **Month 2:** Scan 100 public MCP servers; publish an industry census report
- **Month 3:** Submit 3 CVEs (real vulnerabilities, go through the official disclosure process)
- **Month 4:** Release benchmark (public samples + runner + leaderboard)
- **Month 5:** Apply for NLnet (with code, that's a 15–25% shot)
- **Month 6:** Be cited, be starred, be discussed

**The output of this path is "others' citations," not "customers' money."**

---

## One Sentence

**This path doesn't need anyone's approval — it just needs you to start building. So start here first.**

**But remember: you are building a "ruler," not a "gate." The gate position is already taken.**
