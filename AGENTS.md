# Prism — AI Coordination Context

> **Absolute Mandate:** All code is production-grade, flawless, zero-compromise. Every design decision must outperform every equivalent IDE system in the world. No hacks, no shortcuts, no "good enough".
>
> **License:** Proprietary. Prism is the closed-source IDE counterpart to UBL (MIT open-source). Prism depends on UBL's Build Graph Server Protocol (BGSP).

## The North Star

Prism is not "an IDE with build integration." It is an IDE **built on top of a content-addressed build graph** — a fundamentally different category of development tool. Every feature that makes Prism revolutionary requires the action graph + CAS that only UBL provides.

**10 killer features that no other IDE can replicate:**

| # | Feature | What It Does | Moat |
|---|---------|-------------|------|
| 1 | **"What rebuilds?" before save** | Gutter annotations showing which files trigger rebuilds | **Killer** |
| 2 | **Cross-language refactoring** | Rename Rust `extern "C"` → update Python ctypes callers | **Killer** |
| 3 | **Build prediction** | "Saving this file will rebuild 12 actions (~8s)" | **Killer** |
| 4 | **Test impact analysis** | Of 5000 tests, only 47 affected by your change | **Killer** |
| 5 | **Unified error river** | Errors from rustc, gcc, javac, mypy in one normalized view | Strong |
| 6 | **Action graph explorer** | Interactive DAG: drill into any action | Strong |
| 7 | **Build performance trends** | Per-action timing across commits | Strong |
| 8 | **Live dependency security** | Check transitive deps against OSV.dev on every change | Strong |
| 9 | **Cross-language debug** | Launch correct debugger per file; navigate mixed stacks | Strong |
| 10 | **PR build impact** | PR review shows "42 actions rebuild, +15% build time" | **Killer** |

## Architecture

```
prism-editor/           # The IDE core (editor, UI, file management)
prism-bgsp/             # Build Graph Server Protocol client (communicates with UBL daemon)
prism-analyzer/         # Cross-language analysis (semantic indexing, FFI tracking)
prism-lsp/              # Language Server Protocol integration (per-language LSP clients)
prism-security/         # Real-time dependency vulnerability scanning (OSV.dev integration)
prism-collab/           # Collaborative editing and PR review integration
```

## How Prism Integrates with UBL

```
Prism IDE
    │
    │── BGSP (Build Graph Server Protocol) ──→ UBL Daemon
    │                                             │
    │   • Subscribe to file change events          │── filesystem watcher
    │   • Query action graph                        │── action graph
    │   • Query cache status                        │── CAS store
    │   • Request build prediction                  │── cache simulation
    │   • Get build performance data                │── historical data
    │   • Trigger builds                            │── scheduler
    │
    │── LSP ──→ Language Servers (rust-analyzer, pyright, gopls, etc.)
    │
    │── DAP ──→ Debug Adapters (lldb, gdb, python-debug, node-debug, etc.)
```

The key insight: **LSP provides per-language intelligence. BGSP provides cross-language, build-aware intelligence.** Prism combines both.

## Conventions

Same zero-compromise rules as UBL (see `RULES.md`), adapted for TypeScript/TypeScript + Rust:

- **No `any` types** in TypeScript — use proper types
- **No `// @ts-ignore`** — fix the type error
- **No `unwrap()`** in Rust library code
- **No `#[allow(dead_code)]`** — delete dead code
- **All public APIs documented**
- **All error paths handled**, not swallowed
- **Every unsafe block has `// Safety:` comment**
- **All tests pass before commit**

## Current status

### Completed
- Extensive research on IDE innovations powered by build graph
- Architecture design: BGSP protocol, feature prioritization

### In progress
- Repo scaffolding (Phase 0)
- AGENTS.md, ARCHITECTURE.md, INNOVATIONS.md, ROADMAP.md, DESIGN_DECISIONS.md

### Pending
- Phase 0: Project skeleton, CI setup
- Phase 1: BGSP client (communicate with UBL daemon)
- Phase 2: Action graph visualization
- Phase 3: Build prediction (cache simulation)
- Phase 4: Cross-language refactoring
- Phase 5: Live dependency security scanning
- Phase 6: Test impact analysis
- Phase 7: Cross-language debugging
- Phase 8: Collaborative features

## Key files

| File | Purpose |
|------|---------|
| `prism-bgsp/src/` | BGSP client implementation |
| `prism-editor/src/` | IDE core (editor, UI, file management) |
| `prism-analyzer/src/` | Cross-language analysis and FFI tracking |
| `prism-security/src/` | Dependency vulnerability scanning |
| `AGENTS.md` | AI coordination context (this file) |
| `ARCHITECTURE.md` | Full technical architecture |
| `INNOVATIONS.md` | The 10 killer features in detail |
| `ROADMAP.md` | Phased implementation plan |
| `DESIGN_DECISIONS.md` | Every design choice justified |
| `RULES.md` | Zero-compromise rules |
