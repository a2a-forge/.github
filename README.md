# A2A Forge

**A modular, framework-independent PHP SDK for building interoperable AI agents with Google's Agent2Agent (A2A) protocol.**

A2A Forge provides the protocol infrastructure that allows independently built AI agents to communicate, exchange messages, manage tasks, and collaborate across application and framework boundaries.

Our goal is to make A2A integration straightforward for PHP applications while keeping the architecture modular, extensible, and independent of specific AI providers or frameworks.

## What is A2A Forge?

The [Agent2Agent (A2A) protocol](https://a2a-protocol.org/) enables AI agents to discover one another and communicate through a standardized interface.

A2A Forge brings this protocol to the PHP ecosystem.

It provides building blocks for:

- **Agent communication** — Connect PHP agents with other A2A-compatible agents.
- **Task management** — Handle task lifecycles, states, messages, and artifacts.
- **Streaming** — Support streaming interactions and incremental responses.
- **Persistence** — Store and retrieve task state through pluggable storage implementations.
- **Framework integration** — Integrate A2A capabilities into existing PHP applications.
- **Validation** — Work with structured protocol data and meaningful validation errors.

## Modular architecture

A2A Forge is organized as a collection of independent Composer packages.

| Package | Responsibility |
|---|---|
| `a2a-forge/core` | Protocol models, contracts, and core functionality |
| `a2a-forge/client-http` | HTTP transport infrastructure |
| `a2a-forge/client` | A2A client implementation |
| `a2a-forge/storage-sqlite` | SQLite-based task persistence |
| `a2a-forge/mezzio` | Mezzio framework integration |

The modular design keeps the protocol core independent of HTTP transports, persistence implementations, and application frameworks.

## Independent of AI providers

A2A Forge focuses on A2A protocol communication and execution infrastructure. It does not require a particular LLM, model provider, or agent framework.

Applications provide their own execution logic through the agent execution contracts. This can be deterministic business logic, an external service, an LLM-powered implementation, or another execution system.

## Technology

- PHP 8.3+
- Composer
- Modular package architecture
- PSR-oriented integration
- MIT License

## Get started

Explore the source code, examples, documentation, and development setup in the main repository:

**[A2A Forge — PHP SDK](https://github.com/a2a-forge/php-sdk)**

## Project

A2A Forge is an open-source project focused on bringing standardized agent interoperability to the PHP ecosystem.

- [Source code](https://github.com/a2a-forge/php-sdk)
- [A2A Protocol](https://a2a-protocol.org/)
- [Issues and contributions](https://github.com/a2a-forge/php-sdk/issues)

**Build agents. Connect systems. Enable interoperability.**
