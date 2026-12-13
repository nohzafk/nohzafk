# nohz.afk

I learn by building. My interests move across programming languages, developer
tools, human–agent systems, and experiments that turn an idea into something I
can test. I write about what I learn by building, measuring, and using things in
practice.

**Focus & stack:** Rust · TypeScript · Common Lisp (SBCL) · Python · Bend 2 ·
Emacs Lisp · Gleam  
[Blog](https://nohzafk.github.io/)

## Selected work

- **[bend-emit-cl](https://github.com/nohzafk/bend-emit-cl)** — Compiles pure
  [Bend 2](https://github.com/bendlang/bend) packages with machine-checked
  proofs into zero-dependency, statically typed Common Lisp that SBCL compiles
  directly to native machine code inside a live Lisp image (no FFI, no C
  runtime). Demonstrated with a proved 512×512 falling-sand physics kernel
  running at 120 FPS with 0 bytes allocated per frame.
- **[bend-ldd](https://github.com/nohzafk/bend-ldd)** — Law-driven development
  workflow and agent skill for writing proved Bend 2 cores: state invariants as
  laws, falsify candidates on concrete instances
  ([bend-falsify](https://github.com/nohzafk/bend-falsify)), prove them, and
  check every proof against targeted mutants.
- **[emacs-egui](https://github.com/nohzafk/emacs-egui)** — Framework for
  hosting GPU-accelerated Rust/egui applications compiled to WebAssembly inside
  Emacs via `xwidget-webkit`. Powers
  [emacs-workspace-hud](https://github.com/nohzafk/emacs-workspace-hud) (Git,
  LSP, and diagnostics card) and
  [emacs-parquet-explorer](https://github.com/nohzafk/emacs-parquet-explorer)
  (low-memory interactive Parquet browser and query UI).
- **[omarchy-macbookpro-t1](https://github.com/nohzafk/omarchy-macbookpro-t1)**
  — Linux on Apple T1 MacBook Pro (2016–2017 Touch Bar): working Touch Bar,
  CS8409 audio, a +26 dB 5 GHz Wi-Fi signal fix, two driver bug fixes, and the
  ESP/T1 firmware rule that governs hardware bring-up.

## Projects

### Agentic systems

- **[memhub](https://github.com/nohzafk/memhub)** — One shared long-term memory
  store (`memo`) across machines and coding agents, avoiding drifting per-repo
  memory files.
- **[bend-ldd](https://github.com/nohzafk/bend-ldd)**,
  **[bend-falsify](https://github.com/nohzafk/bend-falsify)** &
  **[bend-statechart](https://github.com/nohzafk/bend-statechart)** — Agent
  skills and verification tooling for proved Bend 2 code: law falsification,
  mutant checking, and bounded-BFS state machine verification with Mermaid
  output.
- **[ClaudePad](https://github.com/nohzafk/claude-pad)** &
  **[agent-shell-hud](https://github.com/nohzafk/agent-shell-hud)** — Interfaces
  for directing and observing coding agents (a WezTerm side-pane controller for
  Claude Code, and a floating status overlay for Emacs) without breaking flow.

### Compilers, formal verification & runtimes

- **[bend-emit-cl](https://github.com/nohzafk/bend-emit-cl)** &
  **[bend-emit](https://github.com/nohzafk/bend-emit)** — Compilers that lower
  pure, proved Bend 2 cores into native-compiled Common Lisp (SBCL) or typed
  TypeScript/ES modules, with
  **[bend-schema](https://github.com/nohzafk/bend-schema)** as a JSON schema
  checker proved correct rather than only tested.
- **[cl-cordis](https://github.com/nohzafk/cl-cordis)** &
  **[cl-scope](https://github.com/nohzafk/cl-scope)** — Common Lisp (SBCL)
  runtime infrastructure: a live-image dynamic component meta-framework with
  Bend-proved cores and reversible side-effect ledgers, and zero-dependency
  structured concurrency on OS threads with waker-based cancellation and live
  failure parking.
- **[tree-sitter-elle](https://github.com/nohzafk/tree-sitter-elle)** — Concrete
  syntax tree grammar for Elle Lisp enabling structural search and rewriting
  with `ast-grep`.
- **Gleam libraries** —
  **[gtransducer](https://hex.pm/packages/gtransducer)** (Hex package fusing
  map/filter/reduce into one pass with optional parallel reduction),
  **[gjson-parser](https://github.com/nohzafk/gjson-parser)** (parser-combinator
  JSON parser), and
  **[the_gleam_learner](https://github.com/nohzafk/the_gleam_learner)** (port of
  *The Little Learner*, deep learning from first principles).

### Developer tools & native/WASM UI

- **[emacs-egui](https://github.com/nohzafk/emacs-egui)**,
  **[emacs-workspace-hud](https://github.com/nohzafk/emacs-workspace-hud)** &
  **[emacs-parquet-explorer](https://github.com/nohzafk/emacs-parquet-explorer)**
  — Rust/egui WebAssembly UI apps embedded in Emacs for workspace telemetry and
  large Parquet dataset exploration.
- **[consult-snapfile](https://github.com/nohzafk/consult-snapfile)**,
  **[emacs-anywhere](https://github.com/nohzafk/emacs-anywhere)** &
  **[cli2eli](https://github.com/nohzafk/cli2eli)** — Everyday workflow tools:
  Rust-backed instant file finding, system-wide macOS text editing in Emacs, and
  wrapping any CLI tool into Emacs commands.
- **[devcontainer-feature-emacs-lsp-bridge](https://github.com/nohzafk/devcontainer-feature-emacs-lsp-bridge)**
  — Dev Container feature for running Emacs with `lsp-bridge` and language
  servers.

### Systems & writing

- **[omarchy-macbookpro-t1](https://github.com/nohzafk/omarchy-macbookpro-t1)**
  — Hardware bring-up, kernel/driver fixes, and firmware documentation for Linux
  on T1 MacBook Pros.
- **[Bend 2, from zero](https://github.com/nohzafk/bend2-from-zero)** —
  Experiment-driven tutorial book covering affine values, CPU/GPU parallelism,
  and machine-checked proofs with measurements behind every performance claim
  ([read online](https://nohzafk.github.io/bend2-from-zero/)).
- **[Blog](https://nohzafk.github.io/)** — Technical writing on systems,
  languages, tools, and lessons from building and measuring in practice.

## Open-source contributions

- **[Elle](https://github.com/elle-lisp/elle)** — my
  [merged contributions](https://github.com/elle-lisp/elle/pulls?q=is%3Apr+is%3Amerged+author%3Anohzafk)
  span compiler correctness, region-inference performance, standard-library
  caching, stack safety, cross-thread ownership, and macOS support.
- **[Bend](https://github.com/bendlang/bend)** — the
  [issues I filed](https://github.com/bendlang/bend/issues?q=is%3Aissue+author%3Anohzafk)
  found bugs in the compiler and its diagnostics, the law and proof system, package
  resolution, and the macOS runtime; several are fixed upstream.
- **[lsp-bridge](https://github.com/manateelazycat/lsp-bridge)** — a fast LSP
  client for Emacs. I built its Dev Container integration and
  [contributed language-server support and concurrency fixes](https://github.com/manateelazycat/lsp-bridge/pulls?q=is%3Apr+is%3Amerged+author%3Anohzafk).

## GitHub activity

<!-- Generated weekly by lowlighter/metrics. -->
<picture>
  <img src="/github-metrics.svg" alt="GitHub language activity" width="480">
</picture>
