# local-goose

**Experimental local-first AI agent** inspired by the design principles of the Agentic AI Foundation’s [goose](https://github.com/aaif-goose/goose).

> **Disclaimer**  
> This is an independent, personal/experimental project. It is **not** affiliated with, endorsed by, or derived from the official goose project (`aaif-goose/goose`) or the Agentic AI Foundation. The official goose remains the recommended production-ready agent.

---

## Overview

`local-goose` is a lightweight, Rust-oriented exploration of general-purpose AI agents that can run fully on a personal computer. It emphasizes:

- Local-first operation (especially with Ollama)
- Strong support for the Model Context Protocol (MCP)
- CLI-first experience with room for a future desktop interface
- Clean architecture suitable for learning and extension

The goal is to provide a simple, inspectable foundation for personal automation, coding assistance, research, and tool-using workflows without relying on heavy cloud-only stacks.

## Features (Planned / In Progress)

- **CLI agent** with session management
- **MCP tool integration** for extending capabilities (file system, shell, browser, custom servers)
- **Local model support** via Ollama (and other OpenAI-compatible endpoints)
- **Provider flexibility** — switch between local and cloud models
- **Permission / approval modes** for safer autonomous actions
- **Recipe / workflow** support (YAML or similar) for reusable multi-step tasks
- Rust core for performance, safety, and small binary size

## Quick Start

### Prerequisites

- Rust (1.80+ recommended)
- [Ollama](https://ollama.com) running locally (optional but recommended for fully offline use)

### Install & Run (placeholder)

```bash
# Clone
git clone https://github.com/Mohamadx2/local-goose.git
cd local-goose

# Build (once code is present)
cargo build --release

# Run (example)
./target/release/local-goose
```

Detailed installation and configuration instructions will be added as the codebase matures.

## Architecture Notes

- Core agent loop written with a preference for Rust
- Clear separation between model providers, tool execution, and session state
- Designed to remain understandable and hackable for individual developers and small teams

## Roadmap

- [ ] Minimal working CLI agent loop
- [ ] Basic MCP client support
- [ ] Ollama + OpenAI-compatible provider adapters
- [ ] Simple approval / permission system
- [ ] Recipe format for reusable workflows
- [ ] Optional lightweight desktop UI (future)

## Contributing

This is currently a personal experimental repository. Issues and pull requests are welcome once the basic structure is in place. Please open an issue first for larger changes.

## License

Apache License 2.0 (planned). See `LICENSE` once added.

## Acknowledgments

Inspired by the excellent work of the Agentic AI Foundation and the official [goose](https://github.com/aaif-goose/goose) project. Users looking for a mature, production-ready agent should start there:

- Official repository: https://github.com/aaif-goose/goose
- Documentation: https://goose-docs.ai

---

**Status**: Early experimental scaffold. Expect rapid changes.
