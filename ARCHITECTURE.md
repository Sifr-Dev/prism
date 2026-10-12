# Prism Architecture — Complete Technical Specification

> **Purpose:** This document describes how Prism integrates with UBL to deliver features that no other IDE can replicate.

---

## Table of Contents

1. [Build Graph Server Protocol (BGSP)](#1-build-graph-server-protocol-bgsp)
2. [Action Graph Visualization](#2-action-graph-visualization)
3. [Build Prediction](#3-build-prediction)
4. [Cross-Language Refactoring](#4-cross-language-refactoring)
5. [Unified Error River](#5-unified-error-river)
6. [Live Dependency Security](#6-live-dependency-security)
7. [Test Impact Analysis](#7-test-impact-analysis)
8. [Cross-Language Debugging](#8-cross-language-debugging)
9. [Build Performance Trends](#9-build-performance-trends)
10. [PR Build Impact](#10-pr-build-impact)

---

## 1. Build Graph Server Protocol (BGSP)

### 1.1 Overview

BGSP is a protocol (protobuf or JSON over WebSocket/Unix socket) that UBL's daemon implements and Prism consumes. It exposes the action graph, CAS, and build event stream to the IDE.

**This is the foundation for every Prism feature.**

### 1.2 BGSP Endpoints

```
// File watching
subscribe(paths: [Path]) → stream<FileEvent>
  FileEvent { path, kind: Created|Modified|Deleted|Renamed, timestamp }

// Action graph queries
query_deps(path: Path) → DepResponse
  DepResponse { direct_actions: [ActionNode], transitive_actions: [ActionNode] }

query_action(action_hash: Hash) → ActionDetails
  ActionDetails { mnemonic, inputs: [Artifact], outputs: [Artifact], 
                   status, duration_ms, cache_hit, command }

query_reverse_deps(action_hash: Hash) → [ActionNode]

query_ffi_edges(path: Path) → [FFIEdge]
  FFIEdge { source_path, target_path, edge_type: Export|Import, symbol_name }

// Cache queries
simulate_build(changed_files: [Path]) → BuildPrediction
  BuildPrediction { actions_affected: int, estimated_duration_ms, 
                     cache_hit_rate, critical_path: [ActionNode] }

// Build events (streaming)
subscribe_build_events() → stream<BuildEvent>
  BuildEvent { kind: Started|ActionCached|ActionExecuting|ActionCompleted|Failed,
               action_hash?, duration_ms?, error? }

// Performance
query_performance(action_hash: Hash, since: Timestamp) → PerformanceHistory
  PerformanceHistory { entries: [{ commit, duration_ms, cache_hit }] }

// Security
query_dependency_security(digests: [Hash]) → SecurityReport
  SecurityReport { entries: [{ digest, package_name, vulnerabilities: [CVE] }] }
```

### 1.3 Transport

- **Local**: Unix domain socket (`/var/run/ubl/ubl.sock`) or TCP (`localhost:0`, auto-assigned)
- **Remote**: WebSocket over TLS (for remote development scenarios)
- **Serialization**: protobuf (preferred) or JSON (for debugging)

### 1.4 Authentication

- Local: Unix socket permissions (only same user can connect)
- Remote: TLS client certificates or OAuth2 token

---

## 2. Action Graph Visualization

### 2.1 Overview

An interactive, zoomable, filterable DAG of the build graph, built into the IDE.

### 2.2 Features

- **Node types**: Actions (color-coded by mnemonic), files (source/generated), artifacts
- **Edge types**: Input dependency, output dependency, FFI boundary (cross-language edges highlighted)
- **Filter by**: mnemonic, target, status (cached/pending/running/failed), language
- **Drill-down**: Click any action node → show inputs, outputs, command, timing, cache status
- **Timeline view**: Actions displayed chronologically — see the critical path
- **Search**: Search by file path, symbol name, target name
- **Export**: Share graph as image or as interactive HTML

### 2.3 Implementation

- **Renderer**: WebGPU or Canvas-based (e.g., using a DAG layout library like `dagre`)
- **Data source**: BGSP `query_deps`, `query_action`, `query_ffi_edges`
- **Layout**: Hierarchical top-down layout (DAG-aware) with collapsible subgraphs
- **Performance**: Handles 10,000+ nodes with viewport culling

---

## 3. Build Prediction

### 3.1 Overview

Before the user saves a file, Prism shows what will rebuild, how long it will take, and the cache hit rate.

### 3.2 How It Works

1. User edits a file (unsaved changes detected in the editor buffer)
2. Prism sends the file path to UBL via BGSP `simulate_build`
3. UBL computes the affected subgraph:
   - Find all actions that depend on this input file
   - For each action: compute new action_hash with current content hash
   - Check cache: count hits vs misses
   - Estimate time from historical execution data for each action
   - Sum critical path to estimate total build time
4. Prism displays the result in the gutter and a docked panel

### 3.3 Display

```
Gutter icon (per file):
  🟢 "No rebuild on save" (no consuming actions)
  🟡 "12 actions will rebuild (~8s)" (non-critical)
  🔴 "42 actions will rebuild (~30s, on critical path)" (significant)

Docked panel:
  ┌────────────────────────────────────────────┐
  │ Build Prediction                           │
  │                                            │
  │ Changing src/parser.rs will cause:          │
  │   • 12 actions to rebuild                   │
  │   • Estimated time: 8.2s                    │
  │   • Cache hit rate: 67% (8/12 cached)       │
  │   • 4 tests newly affected                   │
  │   • Critical path:                           │
  │     ├─ Compile parser.rs → 3.2s             │
  │     ├─ Link libcore.so → 1.8s               │
  │     └─ Compile main.rs → 3.2s               │
  └────────────────────────────────────────────┘
```

---

## 4. Cross-Language Refactoring

### 4.1 Overview

Rename a Rust `extern "C"` function and have Prism update all Python ctypes callers, C header declarations, and Go cgo invocations.

### 4.2 How It Works

1. User renames a symbol (e.g., `rust_add` → `rust_add_v2`)
2. Prism's analyzer finds all FFI edges connected to this symbol via the action graph:
   - `#[no_mangle] pub extern "C" fn rust_add` → FFIExport
   - `ctypes.CDLL("libfoo.so").rust_add` → FFIImport  
   - `extern "C" { fn rust_add ... }` → FFIImport
   - `cbindgen` generated header with `rust_add` → FFIExport
3. Prism computes the rename scope across all languages
4. Prism shows a preview: "Rename rust_add → rust_add_v2 in 4 files (Rust, Python, C, C++)"
5. User confirms → Prism applies the rename in all source files
6. UBL rebuilds affected targets

### 4.3 Language Support

Requires per-language semantic indexers (tree-sitter based) that understand:
- **Rust**: `#[no_mangle]`, `extern "C"`, `#[pyfunction]`
- **Python**: `ctypes.CDLL`, `cffi`, `ctypes.c_int` etc.
- **C/C++**: Header declarations, `extern` blocks
- **Go**: `import "C"`, `//export` comments
- **Java**: JNI `native` declarations
- **More languages**: As drivers are added

---

## 5. Unified Error River

### 5.1 Overview

A single, normalized view of errors from all languages — rustc, gcc, javac, mypy, tsc — with cross-file navigation.

### 5.2 How It Works

1. UBL build completes (or fails)
2. Prism receives build error events via BGSP
3. Errors are normalized into a common format:
   ```json
   {
     "severity": "error" | "warning" | "note",
     "message": "...",
     "file": "src/parser.rs:42:5",
     "language": "rust",
     "action": "RustCompile(parser)",
     "code": "E0308"
   }
   ```
4. Errors are displayed in a unified panel, grouped by file (with inline gutter markers)
5. Clicking an error file:lines navigates to the exact position
6. Cross-language navigation: a type error in Python with cause in a Rust struct shows both locations

---

## 6. Live Dependency Security

### 6.1 Overview

Every dependency's content hash is checked against the OSV.dev vulnerability database on every change. Inline gutter annotations show vulnerability status.

### 6.2 How It Works

1. UBL's CAS tracks every external dependency by content hash
2. Prism queries UBL via BGSP `query_dependency_security` for each dependency
3. Prism checks the content hash against OSV.dev API:
   ```
   POST /v1/query {"commit": "...", "package": {"name": "serde", "ecosystem": "crates.io"}}
   ```
4. Results are shown inline:
   ```
   Cargo.toml
   serde = "1.0.188"    🔴 CVE-2024-XXX (HIGH) — reachable from your code
   tokio = "1.35.0"     🟢 No known vulnerabilities
   ```

---

## 7. Test Impact Analysis

### 7.1 Overview

Of 5000 tests in the project, Prism shows exactly which ones are affected by a change — before running them.

### 7.2 How It Works

1. Action graph tracks which test actions depend on which source files
2. When a file changes, UBL computes the reverse transitive closure of test actions
3. Prism displays affected tests grouped by source file change
4. Only affected tests are run in the next build cycle
5. Coverage: action graph edges provide exact dependency tracking (unlike file-path heuristics)

---

## 8. Cross-Language Debugging

### 8.1 Overview

Launch the correct debugger for any file; navigate stack traces across language boundaries.

### 8.2 How It Works

1. UBL's action graph tracks which compiler/debugger was used for each artifact
2. Prism uses this to auto-select the debugger:
   - `.rs` files → LLDB (with rust-lldb)
   - `.c`/`.cpp` files → GDB or LLDB
   - `.py` files → Python debugger (debugpy)
   - `.go` files → Delve (dlv)
   - `.js`/`.ts` files → Node inspector
3. Mixed stack traces: UBL's FFI edge tracking maps cross-language call stacks
4. Debugger transitions automatically when stepping across language boundaries

---

## 9. Build Performance Trends

### 9.1 Overview

Per-action timing visualized across commits. Detect regressions before they hit production.

### 9.2 How It Works

1. Every action execution records duration in the CAS
2. Prism queries `query_performance` for historical data
3. Display: flame graph of action times, treemap of cache hit rates, timing trend charts
4. Regression detection: "Build time regressed 40% — this action took 2x longer than last week"

---

## 10. PR Build Impact

### 10.1 Overview

When a pull request is reviewed, Prism shows the build impact alongside the diff.

### 10.2 Display

```
PR Build Impact:
  • Files changed: 7
  • Actions to rebuild: 42
  • Estimated CI time: 3m 12s
  • Cache hit rate: 67%
  • Tests newly affected: 47
  • New vulnerabilities introduced: 1 (left-pad@1.3.0, CVE-2024-XXX)
  • Build time regression: +15%
  • Generated code changes: (3 files affected, view diff)
```
