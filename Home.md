# Kraits Wiki

**Kraits** combines a `llama.cpp` Apple Silicon plugin for running large mixture-of-experts models on a 16 GB Mac with **`kraits-adaptor`** (`v0.6.28`) — a zero-dependency AST indexer, KV-prefix lock proxy, and loop-guarded coding-agent harness tested in front of `llama-server` (`--jinja`).

## Pages

- **[[Getting Started|Getting-Started]]** — Building `kraits-adaptor`, running `serve` against `llama-server --jinja`, CLI commands, and HTTP / Web UI endpoints.
- **[[Loop Gates & Benchmarks|Loop-Gates-and-Benchmarks]]** — How the 6 deterministic harness gates eliminate agent loops, plus full `v0.6.28` signed benchmark numbers and known limits (`4/4` signed planted bugs, `23/26` across builds, `0/7` multi-file / open issues).

## Quick Links

- **Latest Release:** [Kraits v0.6.28 — Repo Adaptor](https://github.com/1picassoai/kraits/releases/tag/v0.6.28) (signed tag `v0.6.28` at commit `e522287`, Windows binary SHA-256 `EE9F71CB7B6EE21B647A9B8401EB26FAF35D750BF15CF12D8CBAE8851EB41E3C`)
- **Adaptor Docs:** [`kraits-adaptor/README.md`](https://github.com/1picassoai/kraits/blob/main/kraits-adaptor/README.md)
- **macOS Plugin Build Notes:** [`BUILD.md`](https://github.com/1picassoai/kraits/blob/main/BUILD.md)
