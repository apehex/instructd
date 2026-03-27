# Invariants

These constraints must hold across all implementations.

## I1 - No direct agent => system execution

Agents must not execute system commands directly.

All execution goes through `instructd`.

---

## I2 - Explicit capability exposure

Only declared capabilities are accessible.

No implicit access to:

- filesystem
- processes
- network

---

## I3 - Deterministic command execution

Commands must be:

- explicitly defined (argv-based)
- bounded (timeouts, output limits)

---

## I4 - Policy enforcement is mandatory

No execution bypasses policy checks.

---

## I5 - Full audit trail

Every action must be logged with:

- timestamp
- input
- result
- exit status

---

## I6 - Fail-safe defaults

If a policy or configuration is unclear: deny execution.

---

## I7 - Stateless execution interface

Each execution request is independent unless explicitly scoped.

---

## I8 - Minimal trusted surface

The core of `instructd` should remain small and auditable.
