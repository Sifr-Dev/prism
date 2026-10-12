# Prism Innovations — The 10 Killer Features

> **No existing IDE can replicate any of these features** because they all require access to UBL's content-addressed action graph. Prism's moat is the build graph, not the editor.

---

## Killer #1: "What Rebuilds?" Before Save

**The problem:** Developers change a file and have no idea what will rebuild, how long it will take, or whether it will fail. They guess.

**The Prism solution:** Gutter annotations on every file show the build impact before save:

```
src/parser.rs                  🔴 42 actions rebuild (~8s)
src/main.rs                    🟡 12 actions rebuild (~2s)
src/lib.rs                     🟢 No rebuild impact
src/utils/helpers.rs           🟡 5 actions rebuild (~1s)
```

**How it works:**
1. Prism monitors the editor buffer (unsaved changes)
2. BGSP `simulate_build(file_path, content_hash)` → UBL computes affected subgraph
3. Result streamed to the IDE in <50ms
4. Annotations update in real-time as the user types

**No existing IDE does this.** VS Code gutter shows git blame. IntelliJ gutter shows VCS status. Neither shows build impact.

---

## Killer #2: Cross-Language Refactoring

**The problem:** Renaming a Rust `extern "C"` function requires manually finding and updating every `ctypes.CDLL("lib.so").old_name` in Python, every `extern "C" { fn old_name }` in C, every `//export old_name` in Go, etc. No IDE supports this today.

**The Prism solution:**
```
Right-click on rust_add in Rust source → Refactor → Rename
  "rust_add will be renamed in 4 files:
   • src/ffi.rs (Rust) — #[no_mangle] pub extern "C" fn rust_add
   • src/bridge.py (Python) — lib.rust_add(42)
   • include/ffi.h (C) — extern int rust_add(int);
   • src/caller.go (Go) — C.rust_add(42)"
  [Preview] [Apply]
```

**How it works:**
1. UBL's action graph has FFI edges tracking every cross-language symbol reference
2. Prism's analyzer builds a cross-language symbol index from these edges
3. Rename → find all FFIImport/FFIExport edges for that symbol
4. Open each file at the correct position → apply rename

**Gortex** (2025-2026) is the closest prior art: a CLI tool for AI agents that supports cross-language rename in 257 languages via a code knowledge graph. But Gortex uses static analysis (tree-sitter), NOT the action graph. It cannot answer build-graph-specific questions. And it's a CLI tool for AI agents, not an IDE feature.

---

## Killer #3: Build Prediction

**The problem:** Developers don't know if their change will take 2 seconds or 2 minutes to build until they save and run `ubl build`.

**The Prism solution:**
```
Docked panel showing predicted build impact before saving:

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

**How it works:**
1. UBL computes action_hash for each affected action using the new content hash
2. Checks local + remote cache for hit/miss status
3. Sums historical execution time for cache misses to estimate duration
4. Finds critical path through the affected subgraph
5. Returns BuildPrediction via BGSP

**No existing tool does this.** Bazel's aquery shows the action graph but doesn't simulate cache status. Nx's `nx affected` works at the project level, not the action level. BuildXL's cache miss analysis is post-hoc, not predictive.

---

## Killer #4: Test Impact Analysis

**The problem:** Running all 5000 tests on every change wastes CI time. Running none risks missing regressions. Current "affected tests" tools use file-path heuristics (e.g., "changed under tests/") which miss cross-module impacts.

**The Prism solution:**
```
After changing src/parser.rs:

Test Impact:
  ✅ 47 tests affected by your change
  ❌ 4,953 tests NOT affected (skipped)
  
  Affected tests:
  ┌────────────────────────────────────────────┐
  │ tests/test_parser.rs  → 22 tests           │
  │ tests/test_compiler.rs → 15 tests          │
  │ tests/integration/      → 10 tests          │
  └────────────────────────────────────────────┘
```

**How it works:**
1. Action graph tracks every test action and its transitive input dependencies
2. When a file changes, UBL finds all test actions whose input set includes this file
3. Only those tests are marked for execution
4. Result: 47 tests run instead of 5000. Same correctness guarantee.

**No existing tool does this with action-graph accuracy.** Pants has `--changed-since=main` but it's file-path based, not dependency-graph based. Nx `affected` is project-level. Bazel can test specific targets but requires the user to specify them.

---

## Killer #5: Unified Error River

**The problem:** Errors from different languages live in different panels. A type error in Python caused by a Rust struct change shows in two places. Developers must manually correlate them.

**The Prism solution:**
```
Unified Error View (across all languages):

┌────────────────────────────────────────────┐
│ 🔴 3 errors   🟡 5 warnings                │
│                                            │
│ 🔴 src/ffi.rs:42:5                         │
│     E0308: mismatched types                │
│     expected `i32`, found `u64`            │
│                                            │
│ 🔴 src/bridge.py:12:18                     │
│     TypeError: ctypes argument must be     │
│     integer (found float) [caused by       │
│     src/ffi.rs:42 → i32→u64 change]       │
│                                            │
│ 🟡 src/parser.rs:88:3                      │
│     warning: unused variable `result`      │
└────────────────────────────────────────────┘
```

**How it works:**
1. UBL streams build errors via BGSP
2. Prism normalizes errors from all languages into a common format
3. The action graph provides cross-file context (e.g., "this Python error is caused by this Rust change")
4. Clicking an error navigates to the exact file:line in the correct language

**No existing IDE can correlate errors across languages** because no IDE has the action graph showing which language artifacts depend on which.

---

## Killer #6: Action Graph Explorer

**The problem:** When builds are slow, developers have no insight into why. They guess: "maybe it's the linker?"

**The Prism solution:**
```
Interactive DAG Explorer:

┌────────────────────────────────────────────┐
│ [Zoom] [Filter] [Search] [Export]          │
│                                            │
│   main.py ──→ compile ──→ main.pyc         │
│                 │                          │
│                 ▼                          │
│   lib.rs ──→ compile ──→ lib.o ──→ link   │
│                 │               │          │
│   helper.c ──→ compile ────────┘          │
│                                            │
│   (Click lib.o)                            │
│   ┌────────────────────────────────────┐  │
│   │ Action: CppCompile(helper.c)        │  │
│   │ Status: CACHED (0.2s)               │  │
│   │ Cache key: a3f5c2...               │  │
│   │ Inputs: helper.c, helper.h          │  │
│   │ Command: gcc -c helper.c -o helper.o│  │
│   └────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

**No existing IDE has this.** Bazel can output GraphViz DOT files. Buck2 has BXL for queries. Neither has an interactive graph explorer built into the IDE.

---

## Killer #7: Build Performance Trends

**The problem:** "The build suddenly got slower" — developers notice this days or weeks after the regression, with no way to trace it to a specific commit.

**The Prism solution:**
```
Build Performance Timeline:

  Action: RustCompile(parser.rs)
  ┌────────────────────────────────────────────┐
  │ Duration (s)                               │
  │ 3.5 ┤                ●                     │
  │ 3.0 ┤          ●──────────●               │
  │ 2.5 ┤────●────                              │
  │ 2.0 ┤                                        │
  │     └───┬───┬───┬───┬───┬───┬───┬───┬───   │
  │        Mon Tue Wed Thu Fri Sat Sun Mon       │
  │                                              │
  │ Regression detected: +40% on commit a3f5c2   │
  │ "Added debug logging to hot path"            │
  └────────────────────────────────────────────┘
```

**How it works:**
1. Every action execution records duration in the CAS (historical data is content-addressed too)
2. Prism queries `query_performance(action_hash, since=timestamp)` for trend data
3. Regression detection: compare moving averages, flag >2σ deviations
4. Annotate commits on the timeline — find the one that caused the regression

---

## Killer #8: Live Dependency Security

**The problem:** Dependabot/Snyk scan manifests on schedule, but developers don't see vulnerability info inline during development. By the time they're notified, the vulnerable code may already be committed.

**The Prism solution:**
```
Cargo.toml
  serde = "1.0.188"    🔴 CVE-2024-XXX (HIGH) — DoS via recursive deserialization
                       Reachable from your code via src/parser.rs:42
  tokio = "1.35.0"     🟢 No known vulnerabilities

requirements.txt
  requests = "2.31.0"  🟢 No known vulnerabilities
  numpy = "1.24.0"     🟡 CVE-2023-YYY (LOW) — not reachable from your code
```

**How it works:**
1. UBL's CAS tracks every external dependency by content hash
2. Prism checks content hashes against OSV.dev API
3. For each vulnerability: check if the vulnerable code path is reachable (using FFI edges)
4. Inline gutter annotations show status at a glance

---

## Killer #9: Cross-Language Debugging

**The problem:** Debugging a Python → C → Rust call chain requires switching between three debuggers manually. Stack traces stop at language boundaries.

**The Prism solution:**
```
#1 Frame: main.py:42  "result = lib.process(data)"    [Python]
#2 Frame: lib.c:156  "out = rust_transform(in)"       [C/gdb]
#3 Frame: ffi.rs:88  "fn transform(input: &[u8])..."  [Rust/lldb]

→ Click any frame → Prism launches the correct debugger at the correct location
→ Step over at boundary → automatically switches debugger context
→ Variable inspection works across languages
```

**How it works:**
1. UBL's action graph maps each artifact to its debug information
2. Prism tracks which debugger can handle each source file
3. At FFI boundaries (tracked by the action graph), Prism pauses all active debuggers
4. When stepping across, Prism transfers control to the appropriate debugger

---

## Killer #10: PR Build Impact

**The problem:** Code reviewers see a diff but have no idea about the build implications. Is this a safe change or will it break the build for everyone?

**The Prism solution:**
```
PR #142: Refactor parser error handling

  Files changed: 7
  Actions to rebuild: 42
  Estimated CI time: 3m 12s
  Cache hit rate: 67%
  Tests newly affected: 47
  New vulnerabilities: 1 (left-pad@1.3.0, CVE-2024-XXX)
  Build time regression: +15% (parser.rs: compile time 3.2s → 4.5s)
  Generated code changes: 3 files affected (view diff)
  
  [Approve] [Request Changes] [View Build Impact Details]
```

**No existing code review tool does this.** GitHub shows the diff. GitLab shows the diff. Neither shows build impact.
