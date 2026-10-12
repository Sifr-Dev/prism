# Prism Roadmap — Phased Implementation Plan

> **Note:** Prism depends on UBL's BGSP (Build Graph Server Protocol). UBL must implement the BGSP server (Phase 8) before Prism can fully function.

---

## Phase 0 — Scaffolding (3-5 days)

**Goal:** Project skeleton, CI setup, BGSP protocol definition.

### Tasks
- [ ] Create Rust workspace with `prism-editor`, `prism-bgsp`, `prism-analyzer`, `prism-security`
- [ ] Write BGSP protocol definition (`.proto` or JSON schema)
- [ ] Set up `.opencode/` configuration
- [ ] Write all documentation: `AGENTS.md`, `ARCHITECTURE.md`, `INNOVATIONS.md`, `ROADMAP.md`, `DESIGN_DECISIONS.md`
- [ ] Set up CI (lint, typecheck, test)
- [ ] Choose UI framework (Tauri + web frontend for v1)

---

## Phase 1 — BGSP Client (1 week)

**Goal:** Prism can connect to UBL daemon and query/build.

### Tasks
- [ ] `prism-bgsp/src/`:
  - [ ] WebSocket client implementation
  - [ ] Connection lifecycle (connect, reconnect, timeout)
  - [ ] BGSP message types (protobuf generated types)
  - [ ] `subscribe_file_events(paths)` → stream
  - [ ] `subscribe_build_events()` → stream
  - [ ] `query_deps(path)` → DepResponse
  - [ ] `query_action(hash)` → ActionDetails
  - [ ] `trigger_build(targets)` → build ID

---

## Phase 2 — Action Graph Visualization (2 weeks)

**Goal:** Interactive DAG explorer.

### Tasks
- [ ] Graph rendering (Canvas/WebGPU)
- [ ] DAG layout (dagre or custom hierarchical layout)
- [ ] Node/edge rendering with color coding
- [ ] Filtering (by mnemonic, status, language)
- [ ] Drill-down panel (action details, inputs, outputs, timing)
- [ ] Search (by file, symbol, target)
- [ ] Timeline view (chronological action execution)
- [ ] Export (image, HTML)

---

## Phase 3 — Build Prediction (1 week)

**Goal:** Show predicted build impact before save.

### Tasks
- [ ] BGSP `simulate_build` endpoint integration
- [ ] Editor buffer change detection (unsaved changes)
- [ ] Gutter annotation rendering
- [ ] Build prediction docked panel
- [ ] Cache hit rate visualization
- [ ] Critical path highlighting

---

## Phase 4 — Cross-Language Refactoring (3 weeks)

**Goal:** Rename symbols across language boundaries.

### Tasks
- [ ] Tree-sitter integration for 40+ languages
- [ ] FFI pattern detection (scanning for `#[no_mangle]`, `ctypes.CDLL`, etc.)
- [ ] Cross-language symbol index
- [ ] Rename scope computation (find all FFI edges for a symbol)
- [ ] Rename preview dialog (show all affected files)
- [ ] Rename application (modify all source files)
- [ ] LSP rename integration (delegate per-language rename to LSP)
- [ ] Cross-language symbol search ("find all callers of this C function from Python")

---

## Phase 5 — Live Dependency Security (1 week)

**Goal:** Real-time vulnerability scanning of dependencies.

### Tasks
- [ ] OSV.dev API integration
- [ ] Dependency extraction from build graph (content hash → package version)
- [ ] Reachability analysis (is the vulnerable code path actually used?)
- [ ] Inline gutter annotations (red/yellow/green for vulnerability status)
- [ ] Security panel (list all vulnerabilities, sorted by severity)
- [ ] Notification on new vulnerability discovery
- [ ] Fix suggestion (bump dependency version)

---

## Phase 6 — Test Impact Analysis (1 week)

**Goal:** Show exactly which tests are affected by a change.

### Tasks
- [ ] BGSP `simulate_test_impact` endpoint integration
- [ ] Affected test panel (grouped by source change)
- [ ] One-click run affected tests
- [ ] Test coverage overlay (show which tests cover which code)
- [ ] Historical test results (test pass/fail trend per file)

---

## Phase 7 — Cross-Language Debugging (2 weeks)

**Goal:** Launch correct debugger; navigate mixed stack traces.

### Tasks
- [ ] Debugger registry (map file extension → debugger)
- [ ] Multiple debugger process management
- [ ] Cross-language stack trace parsing (normalize frame format)
- [ ] Stack frame navigation across languages
- [ ] Debugger switching at FFI boundaries
- [ ] Variable inspection across languages

---

## Phase 8 — Collaborative Features (2 weeks)

**Goal:** PR build impact, multi-user editing, shared build cache.

### Tasks
- [ ] Git provider integration (GitHub, GitLab, local)
- [ ] PR build impact view (show build effects alongside diff)
- [ ] Shared build cache visualization (see what teammates have built)
- [ ] Remote development mode (connect to remote UBL daemon)
- [ ] Collaborative editing (co-author aware build impact)
