# Roadmap

## Phase 0 - Foundations

- define the architecture and constraints
- draft the documentation
- define the minimal capability set
- write the tests for the minimal capabilities

---

## Phase 1 - Minimal daemon

- implement core service
- implement command execution
- implement file operations
- implement logging

Deliverable:

- local CLI + daemon interaction

---

## Phase 2 - MCP interface

- implement MCP server
- expose tools:
  - run_command
  - read_file
  - write_file
  - list_directory

Deliverable:

- MCP-compatible instructd

---

## Phase 3 - Policy system

- allowlist for commands
- path restrictions
- timeouts and output limits

Deliverable:

- enforceable execution policy

---

## Phase 4 - OpenClaw integration (thin)

- implement adapter layer
- demonstrate external execution via instructd

Deliverable:

- OpenClaw => instructd interaction

---

## Phase 5 - Hardening

- improve logging
- improve error handling
- refine policy model

---

## Phase 6 - Extensions (optional)

- multi-user support
- container isolation
- remote execution
- richer capability system
