# forja

[![CI](https://github.com/bzsanti/forja/actions/workflows/ci.yml/badge.svg)](https://github.com/bzsanti/forja/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/forja_core.svg)](https://crates.io/crates/forja_core)
[![docs.rs](https://docs.rs/forja_core/badge.svg)](https://docs.rs/forja_core)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A provider-agnostic AI agent orchestration framework for Rust. Type-safe, async-first, built for production.

> **Early development** — APIs are unstable and will change.

## Crates

| Crate | Description | Status |
|-------|-------------|--------|
| [`forja_core`](./crates/forja_core) | Agent traits, workflow engine, middleware | Under development |
| [`forja_mcp`](./crates/forja_mcp) | Model Context Protocol integration | Under development |
| [`forja_a2a`](./crates/forja_a2a) | Agent-to-Agent protocol | Under development |
| [`forja_azure`](./crates/forja_azure) | Provider: Azure AI Foundry | Under development |
| [`forja_openai`](./crates/forja_openai) | Provider: OpenAI | Under development |
| [`forja_anthropic`](./crates/forja_anthropic) | Provider: Anthropic | Under development |

## Architecture

```
                    ┌─────────────────────────┐
                    │       forja_core        │
                    │  Agent, ModelClient,     │
                    │  Workflow, Middleware     │
                    └────────┬────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────┴───┐  ┌──────┴─────┐  ┌─────┴──────┐
     │  forja_mcp │  │  forja_a2a │  │  Providers  │
     │  (rmcp)    │  │            │  │             │
     └────────────┘  └────────────┘  ├─────────────┤
                                     │ forja_azure │
                                     │ forja_openai│
                                     │forja_anthro.│
                                     └─────────────┘
```

**Core** defines the traits and orchestration engine. **Protocols** (MCP, A2A) provide standard interoperability. **Providers** implement `ModelClient` for specific AI platforms.

## Why Rust?

| Metric | Rust | Python | Advantage |
|--------|------|--------|-----------|
| Peak memory (agent) | ~1 GB | ~5.7 GB | 5.5x less |
| Cold start | 4 ms | 62 ms | 15x faster |
| CPU usage | 29% | 64% | 2.2x less |
| 50 instances | ~51 GB | ~279 GB | 5x lower infra cost |

*Source: [Benchmarking AI Agent Frameworks 2026](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)*

## Roadmap

### v0.1.0 (Current)
- [x] Project structure and CI
- [ ] `Agent` and `ModelClient` traits in `forja_core`
- [ ] Basic agent loop (single-turn)
- [ ] Azure AI Foundry provider (`forja_azure`)

## Related Projects

- [`azure-ai-foundry`](https://github.com/bzsanti/azure-ai-foundry) — Rust SDK for Azure AI Foundry REST APIs (used by `forja_azure`)
- [`rmcp`](https://github.com/modelcontextprotocol/rust-sdk) — Official MCP SDK for Rust (used by `forja_mcp`)
- [`a2a-rs`](https://github.com/EmilLindfors/a2a-rs) — A2A protocol implementation for Rust

## License

This project is licensed under the [MIT License](LICENSE).

## Disclaimer

This is an independent community project. It is not affiliated with, endorsed by, or sponsored by Microsoft, OpenAI, or Anthropic. All trademarks belong to their respective owners.
