# Decisions

## D1 — Separate execution from agents

Execution is not handled by the agent runtime.

Rationale:
- improves security boundaries
- reduces duplication across frameworks
- enables reuse across multiple agents

---

## D2 — Local-first architecture

`instructd` runs on a single machine.

Rationale:
- simplifies design
- aligns with terminal-like usage
- reduces security surface

---

## D3 — MCP as primary interface

`instructd` exposes capabilities through MCP.

Rationale:
- standard protocol for agent-tool interaction
- enables compatibility with multiple agent frameworks
- avoids custom protocol design

---

## D4 — Minimal initial capability set

v0 exposes only a small set of tools:

- command execution
- file read/write
- directory listing

Rationale:
- focus on validating architecture
- avoid premature complexity

---

## D5 — Policy-first execution

All actions go through explicit policy checks.

Rationale:
- enforce safety by default
- make execution auditable
- prepare for future extensions

---

## D6 — No shell by default

Commands are executed without shell interpretation unless explicitly enabled.

Rationale:
- avoid injection risks
- maintain predictable behavior

---

## D7 — Structured logging

All actions are logged in a structured format.

Rationale:
- enable auditability
- support debugging and analysis
