# Prism — The Build-Graph-Aware IDE

**Prism is an IDE built on UBL's content-addressed build graph.** It delivers features that no other IDE can replicate because they require the action graph + CAS that only UBL provides.

## Killer Features

| Feature | What It Does | Competitive Moat |
|---------|-------------|------------------|
| **"What rebuilds?" before save** | Gutter annotations showing build impact | **Killer** |
| **Cross-language refactoring** | Rename across Rust↔Python↔C↔Go boundaries | **Killer** |
| **Build prediction** | Estimated rebuild time before you save | **Killer** |
| **Test impact analysis** | Only affected tests run | **Killer** |
| **Action graph explorer** | Interactive DAG of the entire build | Strong |
| **Build performance trends** | Per-action timing across commits | Strong |
| **Live dependency security** | Real-time CVE checking via OSV.dev | Strong |
| **Cross-language debugging** | Auto-debugger selection, mixed stacks | Strong |
| **PR build impact** | Build effects shown alongside code review | **Killer** |

## How It Works

```
Prism IDE
    │
    │── BGSP (Build Graph Server Protocol) ──→ UBL Daemon
    │── LSP ──→ Language Servers (per-language)
    │── DAP ──→ Debug Adapters
```

**BGSP** is the innovation. It exposes UBL's action graph, CAS, and build event stream to the IDE. LSP provides per-language intelligence. BGSP provides cross-language, build-aware intelligence. Prism combines both.

## Architecture

```
prism-editor/      # IDE core (Tauri + web frontend)
prism-bgsp/        # BGSP client
prism-analyzer/    # Cross-language analysis (tree-sitter based)
prism-lsp/         # LSP integration
prism-security/    # Dependency vulnerability scanning
prism-collab/      # Collaborative features
```

## License

Proprietary. Prism is the closed-source IDE counterpart to UBL (MIT open-source).

## Project Status

**Phase 0 (Scaffolding):** Complete. Ready for implementation.
**Phases 1-8:** See `ROADMAP.md`.
