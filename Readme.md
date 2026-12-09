# KodeLens
![Built with Kode]([[https://ecocee.in/kode/built-with-kode.s)g]](https://kode.ecocee.in/showcase)

A portable, single-binary codebase scanner, visual dependency X-Ray, and context-aware AI architect written in [**Kode**](https://github.com/ecocee/Kode) — Ecocee's statically typed, concurrency-first compiled language.

Built as a flagship showcase for Kode v0.3.6: small native binaries, instant startup, lightweight concurrency (`spawn` + `Channel<T>`), and a built-in HTTP server and JSON/HTTP client with zero external dependencies.

## Features

- **Parallel Codebase Scanner (`scanner.kode`, `analyzer.kode`)**
  - Recursively scans a target directory while skipping `.git`, `node_modules`, `target`, `dist`, and `__pycache__`.
  - Uses `spawn` and typed `Channel<string>` workers to analyze files concurrently.
  - Extracts language type, lines of code (LOC), blank/comment lines, byte size, `TODO` counts, and import/dependency statements.
  - Reports scan duration (`ms`), file count, language breakdown, and peak RSS memory (`KB`), with `--json` output for scripting.

- **Visual X-Ray Web UI (`server.kode`, `web/index.html`)**
  - Powered by Kode's built-in `Router` and `serve`.
  - Serves a self-contained, zero-CDN frontend showing an interactive force-directed dependency graph, complexity hotspots, file inspector, and live scan/binary metrics.

- **Context-Aware AI Architect (`ai_client.kode`)**
  - Uses Kode's native `http` client and `json` module to send codebase summaries and relevant file snippets to either:
    - **Local Ollama** (`http://localhost:11434/api/generate`) by default, or
    - **Cloud OpenAI-compatible APIs** when `LLM_API_KEY` is set.

## Project Structure

```text
kodelens/
├── kode.toml            # Package manifest
├── src/
│   ├── main.kode        # CLI entry point, flags, timing & RSS benchmarks
│   ├── scanner.kode     # Parallel directory walker (spawn & Channel<string>)
│   ├── analyzer.kode    # Language detection, LOC/TODO counter, import parser
│   ├── server.kode      # HTTP Router serving /, /api/graph, and /api/chat
│   └── ai_client.kode   # Codebase context builder & Ollama/LLM HTTP client
└── web/
    └── index.html       # Single-file interactive dependency graph + AI chat UI