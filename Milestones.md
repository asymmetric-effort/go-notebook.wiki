# Milestones

## Overview

The first version is delivered in ten milestones, M0 to M9, each building only on milestones before it. The Typst engine comes early, in M2, because SVG conversion and PDF output both depend on it.

| Milestone | Delivers | Depends on |
| --- | --- | --- |
| M0 Repository foundation | Repository, Makefile, linters, hooks, CI, test environments | None |
| M1 Core library and CLI | Parser, checker, generator, formatter; `gobook check`, `gen`, `generate`, `run`, `fmt`, `vet` | M0 |
| M2 Typst engine | Embedded Typst on wazero; SVG-to-PNG conversion | M0 |
| M3 Report binary: Markdown and HTML | `gobook build`, the report binary, images, security rules | M1, M2 |
| M4 Charts | `ctx.Chart`, the chart renderer and the chart script | M3 |
| M5 Encryption and signing | Passphrase and recipient modes, `keygen`, `verify` | M3 |
| M6 PDF backend | `--format pdf` | M2, M3, M4 |
| M7 Notebook server | `gobook serve` and the SpecifyJS editor | M1, M4, M5 |
| M8 Language server proxy | `gobook lsp` | M1, M7 |
| M9 VSCode extension | Highlighting and language server connection in VSCode | M8 |

### Exit criteria for every milestone

A milestone is complete only when all of these hold:

- [ ] Every feature in scope is fully implemented: no stubs, TODOs or placeholders.
- [ ] Every feature was built test-first and has at least one happy-path and one sad-path end-to-end test.
- [ ] Line coverage is at least 98% across all code the milestone touches.
- [ ] `make lint` and `make test` pass.
- [ ] `govulncheck` reports no findings, or each has an owner-approved exception.
- [ ] Every new dependency passed the license audit.
- [ ] Every feature has documentation of its usage and theory of operation, linked from `README.md`.

Each milestone below lists its scope, its own exit criteria in addition to these, and the risks it retires.

## M0 Repository foundation

M0 sets up the repository so every later milestone is built under the engineering standards from its first commit.

**Scope**

- Go module declaring `go 1.27.4`, MIT `LICENSE`, `README.md` and `docs/`
- `Makefile` with `Makefile.d/*.mk`: `clean`, `lint`, `test`, `build`, `release`, `hooks`
- Every linter in the Engineering standards table wired into `make lint`, including the repository's own Go linter for JSON
- The pre-commit hook as a compiled Go program, installed by `make hooks`
- `govulncheck` in the hook and in CI, with the exceptions file
- `tools/testenv`: the Go program that creates and tears down Docker test environments, including Docker-in-Docker
- Test harness packages: the CLI test driver (stdin, stdout, stderr, files), golden-file helpers, and coverage reporting with the 98% floor enforced
- Docker test images with Node.js, `tsc`, playwright-go's driver and browsers, and `xmllint` preinstalled
- CI on Linux amd64 and arm64, macOS arm64, and Windows amd64, with cgo enabled (macOS amd64 and Windows arm64 excluded due to runner scarcity)

**Milestone exit criteria**

- [ ] A deliberately failing lint, test or coverage check blocks a commit through the hook, and fails CI.
- [ ] A planted known-vulnerable dependency is reported by `govulncheck` and blocks the commit.
- [ ] `tools/testenv` starts and removes a test environment, with its own tests passing.
- [ ] CI is green on every platform in the matrix.

**Risks retired**

- Whether yamlfmt's lint mode fails without modifying files. If it does not, the Go YAML linter is built here.

## M1 Core library and CLI

M1 makes a notebook runnable from the command line in notebook mode.

**Scope**

- **Parser:** extraction of `go:defs`, `go:notebook` and `output` blocks with positions, including fences nested in lists and blockquotes; the info-string grammar
- **Checker:** rules 1 to 10, 14 and 15 (cells, `go:defs`, files, serializability, `//go:embed`, `//go:generate`)
- **Generator:** cell structs and `run<Cell>` functions with the deferred result and panic recovery; `//line` directives and the source map; import pruning; extraction for ad hoc runs; `//go:embed` file copying; generated marshal methods
- **Formatter** and `gobook fmt`
- **Runtime core:** `Context` with `Open`, `Create` and `Display` for `text/markdown`; `CellError` and `PanicError`
- **Kernel:** a process per cell over a Unix socket; the cache, staleness and failure rules; cell timeouts; output blocks written back into the Markdown
- **Commands:** `gobook check`, `gen`, `generate`, `run`, `fmt`, `vet`, with human-readable errors and exit status 1

**Milestone exit criteria**

- [ ] The sales example notebook runs end to end with `gobook run`, and its output blocks are written back.
- [ ] Each of checker rules 1 to 10, 14 and 15 has a passing and a failing fixture, with golden error text.
- [ ] The parser and info-string grammar are fuzzed.
- [ ] Every Markdown position maps to Go and back to itself.
- [ ] No error path prints a stack trace.

**Risks retired**

- The compile cost of `go run` per cell, measured on the example notebooks.
- Extraction: one cell runs while another cell has a type error.

## M2 Typst engine

M2 embeds Typst in Go and proves the known issues before anything depends on it. It can run in parallel with M1.

**Scope**

- The Typst module, built from typst-as-lib for `wasm32-wasip1` by a Go build program, with Rust as a build-time requirement only
- A Go package that runs the module on wazero, with a single compile entry point
- Embedded fonts whose licenses permit embedding
- SVG-to-PNG conversion through the module, used for every SVG that enters a notebook

**Milestone exit criteria**

- [ ] The module compiles a Typst document to PDF and renders an SVG to PNG from Go, with no cgo in the engine package.
- [ ] An SVG containing external references and scripts converts to a PNG with neither resolved nor run, proven by a test that records zero network and file access.
- [ ] Compile latency, memory per compile, and the module's size in a binary are measured and recorded in `docs/`.
- [ ] The license audit of the module's Rust crates and the fonts is complete.

**Risks retired**

- Every Typst known issue in Accepted risks and known issues: PNG export, no external references in SVG, and font licensing.
- Whether the measured cost of Typst is acceptable for report binaries. If it is not, the PDF and SVG decisions are revisited before M3.

## M3 Report binary: Markdown and HTML

M3 produces the first standalone report binary, rendering Markdown and HTML from live data.

**Scope**

- `gobook build`: the build-mode `main`, the error check after each cell, partial reports on failure, deep copy by serialization round trip, and `GOOS`, `GOARCH` and `CGO_ENABLED` handling
- The report binary's cobra root command with `--format md|html`, `-o` and `--cell-timeout`
- The document model and the Markdown and HTML backends, including the full CommonMark renderer
- `data=live` cells and `reads(name:runtime)` files; embedded data waits for M5, because it must be encrypted
- **Images:** every accepted format, conversion to PNG (SVG through the M2 engine), web images downloaded once into the assets directory, and embedding
- **Security rules:** the HTML and XML allowlist, stylesheet embedding, the Content-Security-Policy, and no external references
- Download timeouts and checker rules 16 to 21

**Milestone exit criteria**

- [ ] Every example notebook passes the parity test between notebook mode and build mode.
- [ ] Every fixture's HTML output loads in the headless browser with zero network requests.
- [ ] The hostile-input corpus is blocked in full.
- [ ] Visual regression passes for Markdown and for HTML at desktop and mobile viewports.
- [ ] The allowlist and SVG intake are fuzzed.

**Risks retired**

- The size of the zero-dependency CommonMark renderer, the largest single component.

## M4 Charts

M4 adds `ctx.Chart`, so authors pass data and get charts with no graphics programming.

**Scope**

- The `nb` chart types: line, area, bar, scatter, histogram (with automatic binning), pie and heatmap, with defaults for axes, scales, colors, legends and tooltips
- Run-time validation of chart data, with human-readable errors
- The chart renderer: escaped SVG for HTML and, later, PDF; PNG for Markdown output and for the notebook's output blocks
- The chart script in TypeScript, compiled with `tsc` and built with SpecifyJS: hover values, zoom and series toggling, inlined once per HTML file and permitted by its hash in the Content-Security-Policy

**Milestone exit criteria**

- [ ] Every chart type has golden SVG and PNG output.
- [ ] Hostile labels and values in the corpus never reach the output as markup or code.
- [ ] Hover, zoom and series toggling pass browser tests.
- [ ] Visual regression passes for every chart type in Markdown and in HTML at desktop and mobile viewports.
- [ ] The chart script meets the 98% coverage floor.

**Risks retired**

- Whether a self-written chart script built on SpecifyJS reaches the needed interactivity without third-party charting code.

## M5 Encryption and signing

M5 protects embedded data and secrets in both key modes, and lets recipients verify who built a report.

**Scope**

- `secrets(...)` and `ctx.Secret`, with checker rules 11 and 12 (secrets read only through `ctx.Secret` when declared; no exported value flowing from `ctx.Secret`); `data=embedded` cells and `reads(name:embed)` files, encrypted
- The payload format: Argon2id, HKDF, AES-256-GCM, authenticated payload names, and the versioned header with algorithm identifiers
- **Passphrase mode:** `--passphrase` (prompt without echo through `golang.org/x/term`) and `--passphrase-file`, mutually exclusive; the 12-character minimum (checker rule 13) and confirmation prompt at build; required only when payloads exist
- **Recipient mode:** `gobook keygen` identities (X-Wing encryption and ML-DSA-65 signing, owner-only private key files with optional passphrase protection, fingerprints); `--recipient` at build; `--key-file` in the report binary
- **Signing:** `gobook build --sign-key` writing a detached `.sig`; `gobook verify`
- **Secret sources** for notebook mode and `gobook build`: environment variables, the local secrets file with its permission check, and the terminal prompt, in that order

**Milestone exit criteria**

- [ ] Round trips pass in both key modes, including several recipients.
- [ ] Wrong passphrases and keys, flipped bits, swapped payloads, altered headers and tampered signatures all fail with a human-readable error and exit status 1.
- [ ] Payload decryption is fuzzed.
- [ ] Checker rules 11 and 12 each have a passing and a failing fixture, with golden error text.
- [ ] The full sender-and-recipient workflow in Key modes passes end to end.
- [ ] Argon2id cost is benchmarked on the CI platforms.

**Risks retired**

- Change in the draft X-Wing format, handled by the algorithm identifier in the header.

## M6 PDF backend

M6 adds `--format pdf`, converting the document model to Typst markup and compiling it with the M2 engine.

**Scope**

- Conversion of every document-model element to Typst markup: prose, display output, images and error blocks
- Charts drawn as tool-generated vector SVG in the PDF
- Partial reports on failure, in PDF as in the other formats

**Milestone exit criteria**

- [ ] Every example notebook renders to PDF.
- [ ] Visual regression passes for PDF, including every chart type.
- [ ] Every Markdown feature the HTML backend supports renders in PDF, or is documented as unsupported.

**Risks retired**

- Gaps between CommonMark and Typst formatting, found and documented.

## M7 Notebook server

M7 adds `gobook serve`: the browser editor for working in a notebook interactively.

**Scope**

- The server: it runs cell processes through the M1 kernel, holds the cache, and streams display output and charts to the browser over its own protocol
- The SpecifyJS editor, in TypeScript: cell bodies with their `name`, `exported`, `reads`, `writes`, `secrets`, `data` and `timeout` attributes as fields; prose editing; run one cell or all; stale-cell marking; interactive charts
- Errors shown in the editor as human-readable messages at the cell and Markdown line
- Raw SVG never served to the editor, and the Content-Security-Policy applied to editor pages
- The editor's masked secret prompt, replacing the M5 terminal prompt as the third secret source, with values held in memory only

**Milestone exit criteria**

- [ ] Editing, running and rerunning cells in the browser changes the `.md` file exactly as the same actions through the CLI do.
- [ ] Editor workflows pass browser tests, including failures and timeouts.
- [ ] Visual regression passes for the editor at desktop and mobile viewports.

**Risks retired**

- Editor responsiveness, given a compile per ad hoc cell run.

## M8 Language server proxy

M8 adds `gobook lsp`, giving editors completion, hover and diagnostics inside notebook cells.

**Scope**

- The proxy over stdio: it keeps the generated package on disk, translates positions in both directions with the generator's source map, and forwards requests to gopls
- Incremental regeneration on every edit
- Connection from the M7 browser editor

**Milestone exit criteria**

- [ ] Completion, hover, go-to-definition and diagnostics return correct Markdown positions in cells and in `go:defs`.
- [ ] The proxy is tested against a pinned gopls version.
- [ ] Regeneration latency per edit is measured and recorded.

**Risks retired**

- Whether regeneration and remapping are fast enough for typing.

## M9 VSCode extension

M9 brings notebooks into VSCode, the late-stage milestone in the build order.

**Scope**

- An extension in TypeScript that highlights `go:notebook` and `go:defs` blocks as Go inside Markdown
- Connection to `gobook lsp` for completion, hover and diagnostics

**Milestone exit criteria**

- [ ] Highlighting and language features work in VSCode on every CI platform.
- [ ] The extension passes its own lint, test and coverage requirements.

## After the first version

- **Diagram blocks:** rendering `mermaid`, `dot` and similar blocks to embedded images, deferred to the next version.
- **Secret managers:** 1Password and OpenBao as secret sources.
