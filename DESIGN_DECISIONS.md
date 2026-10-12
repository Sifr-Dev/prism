# Prism Design Decisions — Every Choice Justified

---

## D1. BGSP in addition to BSP (not replacement)

**Status:** ✅ Chosen

**Decision:** Prism uses both BSP (Build Server Protocol) for basic build actions (compile, test, run) and BGSP (Build Graph Server Protocol) for advanced action graph features.

**Why not just BSP:**
- BSP is designed for traditional build tools — it doesn't expose action graph data
- Cannot query: "what rebuilds if I change this file?", "what are the FFI edges for this symbol?"
- BSP is a v1 protocol aimed at basic IDE integration (import project, compile, test, debug)
- BGSP fills the gap: it's the action graph introspection API

**Why not skip BSP entirely:**
- BSP has existing tooling and IDE support (IntelliJ, Metals, Bloop)
- We can use BSP for basic operations while building BGSP for advanced features
- Avoids reinventing the wheel for basic build lifecycle

---

## D2. WebSocket for BGSP transport (not HTTP REST)

**Status:** ✅ Chosen

**Decision:** Real-time features (build events, file watching) require a streaming connection, not request-response.

**Why WebSocket over HTTP:**
- Subscribe to build events, file changes — these are streaming, not query-based
- WebSocket provides bidirectional streaming with low latency
- Single connection for all BGSP features (reduces complexity vs multiple HTTP connections)
- HTTP/2 Server-Sent Events (SSE) could work for server→client streaming, but client→server is unidirectional

**Why WebSocket over Unix socket:**
- Unix sockets are local-only — WebSocket enables remote development scenarios
- Prism may have a remote mode (connecting to a build farm)
- WebSocket over TLS is standard and secure

---

## D3. Prism Editor: Custom-built (not VS Code fork, not IntelliJ plugin)

**Status:** ✅ Chosen

**Decision:** Prism is a ground-up IDE built with a modern editor framework.

**Why not VS Code fork:**
- VS Code is Electron-based — memory heavy, not native
- Extension API limits what we can do (cannot deeply integrate with the editor's UI)
- Cannot create truly novel UI paradigms (action graph explorer, build prediction panel)
- VS Code's extension model is asynchronous and limited in scope

**Why not IntelliJ plugin:**
- IntelliJ is JVM-based — memory heavy, slow startup
- Plugin API has constraints (cannot modify core UI components)
- JetBrains owns the platform — we'd be at their mercy for API changes
- The Bazel IntelliJ plugin exists but is basic — evidence that plugin APIs limit deep integration

**Why custom-built:**
- Full control over every aspect of the IDE
- Can deeply integrate BGSP features into the core editor UI
- Can build novel UI paradigms (action graph explorer, build prediction panel)
- Performance: can be built with a native framework (Tauri, egui, or custom)
- Technology choice: Rust frontend (Tauri/egui) matches UBL's Rust core

**Framework options:**
- **Tauri** (Rust + web frontend): Cross-platform, small binary, web-based UI for rapid development
- **egui** (pure Rust immediate-mode): Very fast, native feel, but limited widget library
- **Custom**: Maximum control, maximum effort

**Recommendation:** Tauri for v1 (fast development with web UI), egui for v2 (native performance).

---

## D4. Cross-Language Indexing: Tree-sitter (not language servers)

**Status:** ✅ Chosen

**Decision:** Prism uses tree-sitter for cross-language analysis (FFI detection, symbol references) and language servers (LSP) for per-language intelligence (completion, diagnostics, hover).

**Why tree-sitter + LSP (not just LSP):**
- LSP is single-language — cannot cross-reference symbols across languages
- Tree-sitter provides error-tolerant, incremental parsing for 40+ languages
- Prism uses tree-sitter to build a cross-language symbol index
- LSP handles per-language features (completion, hover, go-to-definition within a language)
- Tree-sitter handles cross-language features (FFI edge detection, cross-language references)

---

## D5. Security Scanning: OSV.dev (not Snyk, not Dependabot)

**Status:** ✅ Chosen

**Decision:** Prism uses the open OSV.dev API for vulnerability scanning.

**Why OSV.dev:**
- Free, open API — no vendor lock-in
- Query by commit hash, package version, or ecosystem
- Covers all major ecosystems (npm, PyPI, crates.io, Go, Maven, NuGet, RubyGems, etc.)
- Google-maintained, continuously updated
- No account required — works offline with local mirrors

**Why not Snyk/Dependabot/GitHub Advisories:**
- Snyk is a paid product — we don't want Prism to depend on a paid service
- Dependabot is GitHub-only — Prism should work with any Git provider
- OSV.dev provides the same data through a free API

---

## D6. Performance Analytics: Store in CAS (not external database)

**Status:** ✅ Chosen

**Decision:** Build performance data is stored as content-addressed artifacts in UBL's CAS, not in an external database.

**Why CAS:**
- Content-addressed = immutable and verifiable
- Historical data is never lost or corrupted
- Performance data is a build artifact like any other — it gets the same durability guarantees
- Enables "time-travel build" — retrieve exact performance data for any past build
- No separate infrastructure (no Prometheus, no Grafana, no external database)

**Tradeoff:** Querying trends requires scanning multiple historical entries. With SQLite metadata, this is fast (<100ms for 10k entries).

---

## D7. IDE Licensing: Proprietary (not open-source)

**Status:** ✅ Chosen

**Rationale:**
- Prism's killer features require UBL's action graph — but the IDE is the monetization layer
- UBL is MIT open-source: anyone can build on it
- Prism is proprietary: the value proposition is deep BGSP integration that no other IDE can replicate
- The moat is not the code — it's the build-graph-aware UX
- Clean boundary: UBL has zero Prism dependencies. Prism depends only on BGSP, which is an open protocol
