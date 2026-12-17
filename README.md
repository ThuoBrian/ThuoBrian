# Brian Thuo

Rust and AI engineer in Nairobi (UTC+3). I build systems tools, backend services, and local LLM pipelines for data that shouldn't leave the machine.

I also run IT for 200+ staff across East Africa, so I write software that someone else has to install, run and trust.

## Projects

### Rust

| Project | Stack | Notes |
| --- | --- | --- |
| [lime-ad-blocker](https://github.com/ThuoBrian/lime-ad-blocker) | clap, ureq, thiserror | Hosts-file ad blocker for Linux, macOS and Windows. Downloads and parsing run unprivileged; a small privileged path rewrites the hosts file atomically and backs it up first. `unsafe` forbidden, clippy pedantic. |
| [model-downloader](https://github.com/ThuoBrian/model-downloader) | egui, tokio, reqwest | Desktop app for fetching GGUF models on Windows and macOS. Streams multi-GB files with resume and SHA-256 verification; platform code via `windows-sys` and `libc`. |
| [disk-scavenger](https://github.com/ThuoBrian/disk-scavenger) | clap, rayon, walkdir | Finds large files, duplicates and cache folders with a parallel scan. Moves files to the trash instead of deleting them. |
| [pr-context-builder](https://github.com/ThuoBrian/pr-context-builder) | git2, tokio, reqwest | Builds a structured review briefing from a local commit range or a GitHub PR. Emits JSON on its own, or passes the context to a local Ollama model or an OpenAI-compatible API. |
| [Laptop Inventory API](https://github.com/ThuoBrian/Laptop_Inventory_CLI) | Actix-web, PostgreSQL, SQLx | Tracks hardware assignments. Compile-time checked queries and versioned migrations. |

### AI / Python

| Project | Stack | Notes |
| --- | --- | --- |
| [finance-pii-redactor](https://github.com/ThuoBrian/finance-pii-redactor) | Presidio, spaCy, PyMuPDF, Streamlit | Replaces names in Excel, PDF and Word files with stable ID codes. Runs locally; CI runs lint, type checks and tests. |
| [AI-support-chatbot](https://github.com/ThuoBrian/AI-support-chatbot) | FastAPI, ChromaDB, Ollama | Local RAG for IT support, with SSE streaming. |

## How I write Rust

- Edition 2024 with a pinned `rust-version`.
- `thiserror` for library errors, `anyhow` at the binary edge.
- `unsafe_code = "forbid"` unless a platform API needs it, and clippy pedantic on.
- CI runs clippy with `-D warnings` and the test suite on every target OS; tagged releases are built by GitHub Actions.

## Now

A Postgres-backed job queue in Rust: retries, crash recovery, dead-letter queue.

## Contact

[thuogachau@gmail.com](mailto:thuogachau@gmail.com) · [LinkedIn](https://www.linkedin.com/in/brian-thuo-gachau)
