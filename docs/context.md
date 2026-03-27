# Context

## Overview

`instructd` is a local system service that exposes a Linux machine to agents through a controlled execution interface.

It acts as a **policy-enforced execution layer** between agents and the operating system.

The project explores a separation of concerns:

- agents perform reasoning
- instructd performs execution

## Motivation

Most current agent systems mix:

- reasoning (LLM loop)
- execution (commands, file system, APIs)
- permissions and security

This coupling leads to:

- duplicated implementations across frameworks
- weak or inconsistent security models
- difficulty reasoning about system boundaries

`instructd` introduces a clear boundary:

> execution is delegated to a dedicated system service

## Core Idea

Instead of agents executing actions directly, they call a service:

```
Agent => instructd => Linux
```

This enables:

- centralized policy enforcement
- auditable actions
- consistent system access model
- reuse across multiple agent frameworks

## Scope

`instructd` is:

- local-first (single machine)
- minimal and composable
- execution-focused (not an agent framework)

It is **not**:

- a full orchestration system
- a chat interface
- a workflow engine

## Relation to MCP

`instructd` is designed to integrate with the Model Context Protocol (MCP).

- MCP defines how tools are exposed to agents
- instructd implements the execution backend for such tools

`instructd` may expose:

- MCP interface (primary)
- CLI interface (local usage)
- optional HTTP / socket APIs

## Target Usage

- local agent development
- secure execution backend for agent frameworks
- experimentation with agent-system boundaries

## Non-Goals (v0)

- distributed execution
- multi-user environments
- complex permission languages
- container orchestration
- messaging integrations (Telegram, WhatsApp, etc.)
