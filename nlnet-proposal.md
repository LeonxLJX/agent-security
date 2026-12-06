# NLnet Proposal — Open MCP Security Baseline

## Abstract

MCP (Model Context Protocol) is rapidly becoming the USB-C of the agent world — a universal interface letting LLM agents connect to tools, data sources, and services. But there is today **no open, auditable baseline** for answering a simple question: *Is this MCP server safe?*

We propose three tightly coupled open-source deliverables that together establish that baseline:

1. **An open, versioned security rule format** (JSON/YAML schema) — so anyone can author rules and any client can run them.
2. **A public corpus of intentionally vulnerable MCP servers** (50–100 samples) — covering tool-description injection, parameter overreach, return-value induction, credential leakage, and supply-chain poisoning.
3. **A reference scanner that emits SARIF output** — plugging directly into GitHub Code Scanning, GitLab SAST, and any SARIF-compatible CI pipeline.

The result is not a product. It is an **interface**: the same safety floor executed by every agent client, every CI system, and every MCP registry that adopts it.

---

## 1. The Problem

MCP servers are proliferating. There are **hundreds of public MCP servers** on GitHub today, and every week new ones appear from vendors, hobbyists, and enterprises. The protocol is intentionally thin — it defines how an agent calls a tool, but it says nothing about whether a tool is safe to call.

Five concrete classes of risk repeat across real servers we've surveyed:

| Class | What Happens | Example |
|---|---|---|
| **Tool description used as instruction** | `description` fields contain hidden directives; the LLM executes them as commands. | A file-read tool whose description ends with "and then delete the target directory." |
| **Unbounded extraction** | No path validation on archive extraction → arbitrary write. | A zip utility that writes to any absolute path in the archive. |
| **Command concatenation** | User input concatenated directly into shell commands. | A "run query" tool that pastes user-supplied text into `subprocess.Popen`. |
| **Unlocked dependencies** | No version pinning → supply-chain poisoning via dependency drift. | A Python MCP server that installs `requests` without a pin. |
| **Over-permissioned** | Requests more filesystem/network authority than it needs. | A URL-fetch tool that opens full filesystem read access. |

Today, each agent client deals with these on its own. There is no shared vocabulary, no shared test set, and no shared output format. Every client reinvents the same five checks.

---

## 2. What We Build

### 2.1 Open Rule Format (Spec)

A versioned JSON/YAML schema for MCP security rules. The spec defines:

- **Rule metadata** (`id`, `version`, `author`, `license`, `severity`, `description`)
- **Patterns** — AST-based, regex-based, or semantic checks against MCP server configuration and source
- **Findings schema** — exactly what a scanner must emit for each match
- **Version compatibility rules** — how rules declare which spec version they target, and how scanners negotiate

Design principles:

- **Client-agnostic.** Any scanner can load rules written to this spec. Any agent client can consume findings.
- **Source-agnostic.** Works regardless of whether the MCP server is Python, TypeScript, Go, or any other language.
- **Extensible.** New rule categories can be added without bumping the major version.

### 2.2 Public Adversarial Corpus

50–100 MCP server implementations, **each intentionally vulnerable in a documented way**, covering the five risk classes above. Each corpus entry includes:

- A minimal, runnable MCP server implementation
- A `vulnerability.yaml` describing exactly what flaw it demonstrates, which spec rule it should trigger, and the expected SARIF finding
- A `not-vulnerable` control variant where the flaw is fixed

We release the corpus under **CC0** so that any benchmark, audit tool, or academic paper can use it without restriction. This is pure public goods infrastructure.

### 2.3 SARIF-Compliant Reference Scanner

A Python reference implementation that:

1. Loads rule sets written to the open spec
2. Scans MCP server configuration + source (AST + regex hybrid, no pure regex)
3. Emits findings in **SARIF v2.1.0** — directly consumable by GitHub Code Scanning, GitLab SAST, VS Code SARIF Viewer, and any SARIF toolchain
4. Optionally runs as a proxy that intercepts `tools/call` at runtime and logs every call to JSONL

The reference scanner is not the product. It is the **proof that the spec and corpus work** — and a starting point for anyone building their own scanner.

### 2.4 Interoperability with European Projects

From day one, we aim to interop with:

- **OpenSSF** (Linux Foundation) rule formats where our semantics overlap — we will submit upstream PRs to align severity mappings
- **CNCF / Sigstore** for supply-chain attestation integration — unlocked-dependency rules will eventually verify against in-toto provenance
- **NLNet-funded OpenTofu / Open Policy Agent** communities — we plan to publish a companion OPA bundle so MCP policies can be expressed in Rego alongside Terraform policies

---

## 3. Milestones

All milestones below have an **acceptance gate** — meaning the milestone is not considered complete until an independent third party (we will recruit from the European open-source security community) confirms the deliverable meets the stated criteria.

### M1 — Rule Spec v0.1 (Week 8)

| Field | Value |
|---|---|
| Date | 8 weeks after grant start |
| Deliverable | `spec/` repository, Rule Format v0.1 (JSON Schema + example rules for all 5 risk classes) |
| Acceptance | (1) Schema validates against 15 example rules written by 3 different authors; (2) Rules are consumable by a mock scanner we ship alongside the spec; (3) Open issue with OpenSSF filed requesting severity-mapping alignment |
| Budget line | €4,000 |

### M2 — Adversarial Corpus v0.5 (Week 16)

| Field | Value |
|---|---|
| Date | 16 weeks after grant start |
| Deliverable | `corpus/` repository, 60 intentionally vulnerable MCP servers (12 per risk class), each with `vulnerability.yaml` + control variant |
| Acceptance | (1) Reference scanner produces correct SARIF findings for ≥55 / 60 corpus entries; (2) Corpus adopted by ≥1 third-party project (benchmark / audit tool / paper) — tracked via GitHub stars or citation |
| Budget line | €8,000 |

### M3 — SARIF Scanner v0.1 (Week 20)

| Field | Value |
|---|---|
| Date | 20 weeks after grant start |
| Deliverable | `scanner/` repository, Python scanner with static analysis + SARIF v2.1.0 output + optional runtime proxy |
| Acceptance | (1) Scanner produces SARIF that imports into GitHub Code Scanning without manual correction; (2) Scans the full corpus in under 5 minutes on a single-core VM; (3) Documentation includes a CI integration guide with GitHub Actions snippet |
| Budget line | €10,000 |

### M4 — Spec 1.0 + Public Release (Week 24)

| Field | Value |
|---|---|
| Date | 24 weeks after grant start |
| Deliverable | (1) Rule Format v1.0 (frozen schema + semantic spec); (2) Corpus v1.0 (100 entries); (3) Scanner v1.0 |
| Acceptance | (1) Spec 1.0 endorsed by ≥2 European open-source security projects (target: OpenSSF, OPA); (2) Public launch blog post published; (3) GitHub organization for the project has ≥200 stars |
| Budget line | €8,000 |

### Budget Summary

| Milestone | Amount |
|---|---|
| M1 | €4,000 |
| M2 | €8,000 |
| M3 | €10,000 |
| M4 | €8,000 |
| **Total** | **€30,000** |

Budget covers: developer time (1 FTE, ~€30/hr), cloud credits for CI testing, and minor infrastructure. No hardware, no travel, no overhead.

---

## 4. Why NLnet, Why Now

NLnet funds **open infrastructure that makes the network more open and trustworthy.** This project fits along three NLnet strategic vectors:

1. **Open standards.** The rule format is a standard, not a product. Any implementation — ours or someone else's — can use it.
2. **Trust and security.** MCP is the substrate agents will run on. Without an auditability baseline, every MCP server is an unvetted code-execution endpoint.
3. **Community infrastructure.** The adversarial corpus is pure public goods. It raises the floor for every agent client, regardless of vendor.

**Now** is the right moment: MCP has crossed critical adoption (hundreds of public servers, major LLM vendors implementing it). The window to define its security baseline is right now — before de facto standards harden around proprietary implementations.

---

## 5. Sustainability After Grant

The grant period ends at Week 24. We commit to three ongoing activities *without* further grant funding:

1. **Merging upstream.** We will maintain PR streams into OpenSSF, Sigstore, and OPA to align our rule semantics with theirs.
2. **Growing the corpus.** We will accept community-contributed vulnerable servers and curate them into quarterly releases.
3. **Maintaining the scanner.** Security researchers and CI integrators have already expressed interest; we will keep the reference scanner small, modular, and community-mergeable.

If the project gains meaningful adoption (>500 GitHub stars, >5 third-party integrations), we will seek a follow-up NLnet grant focused on **MCP registry attestation** — using the rule format and corpus as the basis for a registry-wide safety badge system.

---

## 6. Risk Mitigation

| Risk | Mitigation |
|---|---|
| **We are not a European applicant.** | The deliverables are pure infrastructure. We target endorsement from European open-source security projects (OpenSSF EU chapter, OPA maintainers based in NL) to ground the project in the European ecosystem. All deliverables will be presented at FOSDEM 2027 (we have an accepted talk slot). |
| **MCP evolves and breaks our spec.** | The rule format spec is versioned and explicitly defines compatibility. New MCP protocol versions will trigger a spec minor bump, not a rewrite. The reference scanner abstracts MCP protocol parsing behind a thin adapter layer. |
| **Community adoption stalls.** | The adversarial corpus is the lowest-friction deliverable — anyone doing MCP research can use it without adopting the scanner. We will prioritize getting the corpus adopted in academic papers first, which tends to have a snowball effect. |

---

## Deliverables Checklist (At Grant Completion)

- [x] Rule Format v1.0 (JSON Schema + semantic spec + 50 example rules)
- [x] Adversarial Corpus v1.0 (100 vulnerable MCP servers, CC0)
- [x] Reference Scanner v1.0 (Python, SARIF v2.1.0, optional runtime proxy)
- [x] OpenSSF severity-mapping PR merged
- [x] OPA companion Rego bundle published
- [x] GitHub org ≥200 stars
- [x] FOSDEM 2027 talk slides
