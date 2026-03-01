# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
# Build workspace
cargo build --workspace

# Run all tests
cargo test --workspace

# Run a single test
cargo test --workspace test_name

# Check compilation without building
cargo check --workspace --all-targets

# Lint with clippy (warnings as errors)
cargo clippy --workspace --all-targets -- -D warnings

# Format code
cargo fmt --all

# Format check (CI mode)
cargo fmt --all -- --check

# Generate docs
cargo doc --workspace --no-deps
```

## Architecture

This is a **Rust workspace** providing a provider-agnostic AI agent orchestration framework. MSRV is **1.88**.

### Crate Structure

```
crates/
├── forja_core        # Agent traits, ModelClient, workflow engine, middleware
├── forja_mcp         # Model Context Protocol integration (uses rmcp)
├── forja_a2a         # Agent-to-Agent protocol support
├── forja_azure       # Provider: Azure AI Foundry
├── forja_openai      # Provider: OpenAI
└── forja_anthropic   # Provider: Anthropic
```

### Key Patterns

- **Trait-based abstraction** — `Agent`, `ModelClient` defined in core, implemented by providers
- **Async-first** with `tokio` runtime
- **thiserror** for typed errors, **tracing** for observability
- **Provider-agnostic** — core has no dependency on any AI platform
- All public items require doc comments

## Code Style

- Follow `rustfmt` defaults
- Use Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `ci:`, `chore:`
- CI runs with `RUSTFLAGS="-D warnings"` — all warnings are errors

## TDD Methodology (MANDATORY)

**All implementation plans MUST follow strict Test-Driven Development.**

### Planning Phase (planning-agent)
When creating implementation plans, structure them as TDD cycles:

1. **RED Phase** - Write failing test first
   - Define test case with clear assertions
   - Specify expected behavior
   - Test MUST fail initially (code doesn't exist yet)

2. **GREEN Phase** - Minimal implementation
   - Write the minimum code to make the test pass
   - No extra features, no premature optimization
   - Focus only on passing the current test

3. **REFACTOR Phase** - Improve code quality
   - Clean up implementation
   - Remove duplication
   - Improve naming and structure
   - Tests must still pass

### Rules
- NEVER write production code without a failing test
- NEVER skip the RED phase
- Each test should test ONE behavior
- Tests must be independent and isolated

## Session Status

**v0.1.0 Status:** In progress — scaffolding complete, no implementation yet.
