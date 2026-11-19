# Go Notebook Specification

Nov 18, 2026 · Sam Caldwell

## Overview

A Go notebook is a Markdown document whose Go cells run iteratively during authoring and compile into a standalone report binary for distribution. Go is both the cell language and the implementation language of the platform.

The system supports two modes from one source file:

1. **Notebook mode.** The author runs cells ad hoc. Each cell runs as its own process via `go run`, and values pass between cells through the kernel.
2. **Build mode.** `gobook build` compiles the whole notebook into one binary with `go build`. Running the binary renders the report to Markdown, HTML or PDF, using embedded data or live data sources as each cell specifies.

Design goals:

- **Parity.** A cell behaves the same in both modes. Every rule below that restricts state, mutation or file access exists to keep this true.
- **No hidden state.** Values move between cells only through declared exports. There is no package-level state except the cells themselves and the contents of `go:defs`.
- **Plain Go.** Cell bodies are ordinary Go. The surrounding function, types and wiring are generated, so standard tooling (gofmt, go vet, gopls) applies through the generated code.
- **Standalone output.** A report binary needs nothing installed where it runs, including for PDF output.
- **Protected data.** Embedded data and secrets are encrypted in the binary and unlocked at render time with a passphrase or the recipient's private key.

Cgo is permitted. Some data-source drivers require it, and a notebook that uses one inherits its build requirements.

## Notebook file format

The notebook is a single CommonMark Markdown file and is the only source of truth. Generated Go is derived from it and is never edited by hand.

The file contains three kinds of content:

| Content | Marker | Role |
| --- | --- | --- |
| Prose | Any non-cell Markdown | Becomes the body of the rendered report, in document order |
| Definitions | Fenced block with info string `go:defs` | Notebook-wide imports, constants, types and functions |
| Cells | Fenced block with info string `go:notebook` | Executable cell bodies |

Fenced blocks with any other info string, including plain `go`, are prose. They are rendered as code and never executed.

### Cell info string

Everything after the opening fence is the cell's info string. CommonMark treats it as free-form text, so the notebook defines its grammar. An info string may not contain a backtick when the fence uses backticks.

| Attribute | Form | Meaning |
| --- | --- | --- |
| `name` | `name=load` | The cell's identity. Required for any cell that exports values or is referenced by another cell. |
| `exported` | `exported(rows []Row, total float64)` | Typed outputs, written as Go parameter declarations. Requires `name`. |
| `reads` | `reads(sales.csv:embed, regions.csv:runtime)` | Files the cell may open through `ctx.Open`, with an embedding mode per file. |
| `writes` | `writes(chart.png)` | Files the cell may create through `ctx.Create`. |
| `secrets` | `secrets(db)` | Secrets the cell may read through `ctx.Secret`. |
| `data` | `data=embedded` or `data=live` | Whether the cell's exported values are captured at build time or fetched at render time. |
| `timeout` | `timeout=2m` | The cell's time limit, overriding the default (see Timeouts). |

Example:

````markdown
```go:notebook name=load exported(rows []Row) reads(sales.csv:embed) data=embedded
f, err := ctx.Open("sales.csv")
```
````

Renderers such as GitHub do not syntax-highlight `go:notebook` and `go:defs` blocks, because they read the whole first word of the info string as the language name, and `go:notebook` is not a known language. This is accepted. A VSCode extension, planned as a late-stage milestone (see Tooling), adds highlighting inside the IDE.

### Order

Document order is execution order. A cell may reference only named cells that appear above it. Prose and display output render in document order.

### Cell outputs

A cell's display output is written back into the Markdown as a generated block directly after the cell:

````markdown
```go:notebook name=totals exported(byRegion map[string]float64, grand float64)
...
```

```output name=totals
- East: 120400.00 USD (41.2%)
```
````

- **The file reads as a finished report.** Viewed on GitHub or in any Markdown viewer, the notebook shows its last results.
- **Generated, not authored.** The parser treats `output` blocks as generated: it never executes them and replaces each one when its cell reruns.
- **Unnamed cells.** An unnamed cell's output block is tied to it by position, directly after the cell.
- **Display output only.** Output blocks hold `ctx.Display` output. Exported values stay in the kernel cache.
- **Diffs.** Every run that changes output changes the source file, so output changes appear in version control.
- **Stripped at build.** `gobook build` removes all `output` blocks before compiling, so none are embedded in the binary. The report renders only the output produced when the binary runs. The only exception is embedded data: exported values of `data=embedded` cells and `reads(name:embed)` files are embedded, encrypted, as File and data access describes.

### Images

Prose may reference images with standard Markdown syntax, `![alt text](diagrams/flow.svg)`, and every referenced image is embedded in the report binary.

- **Resolution.** Paths are relative to the `.md` file's directory, in both notebook mode and build mode.
- **Portability.** A path must stay inside the notebook's directory tree. A path that leaves it (`../`) or is absolute is a build error, so a notebook and its images can be moved together.
- **Formats.** Common image formats are accepted: PNG, JPEG (`.jpg` or `.jpeg`), GIF, WebP, BMP, TIFF and SVG. The binary embeds only PNG, JPEG and GIF.
  - PNG, JPEG and GIF are embedded as they are.
  - WebP, BMP and TIFF are converted to PNG when the tooling first loads them.
  - SVG is converted to PNG as soon as it enters the notebook, because SVG is XML that can carry external references and scripts. Raw SVG is never served to the editor, written into output, or embedded in the binary. The rasterizer resolves no external references and runs no scripts.
  - The user's original files on disk are left unchanged; converted PNGs live in the tooling's cache.
- **Embedding.** `gobook build` collects every image the prose references and embeds it in the binary. Images are report content, so they are not encrypted.
- **Web images.** An image referenced by URL (`![chart](https://example.com/chart.png)`) is downloaded the first time the tooling loads the reference, and stored with the notebook in an assets directory next to the `.md` file, keyed by its URL. Every later run and build uses the stored copy, so each image is downloaded at most once, and `gobook build` embeds it like a local file. A download that fails, or returns an unsupported format, is a human-readable error naming the Markdown line. The built binary never fetches it.
- **Missing files.** A reference to a missing or unsupported file is a human-readable build error naming the Markdown line.
- **Rendering.** HTML output inlines each image as a data URI, so the HTML file stands alone. PDF output passes the image to Typst. Markdown output writes the images to a directory next to the output file and links to them there.

### Diagram blocks

Rendering diagram blocks (fenced blocks whose info string names a diagram language, such as `mermaid` or `dot`) is deferred to the next version. In this version a diagram block is an ordinary fenced code block: it is shown as code, never executed or converted. Diagrams can be included as image files.

### No external references

For security, a built report binary contains no external references. The only outside connections it may make are to the data sources of `data=live` cells, at render time. The same holds for notebook execution, where only cells, and the one-time downloads of referenced web resources, may connect out.

- Every resource the report uses (images, fonts, styles, the Typst module) is embedded in the binary.
- Rendered output references nothing outside itself. HTML output loads no external stylesheets, scripts, fonts or images.
- **Hyperlinks are allowed.** A link such as `[source](https://example.com)` may point outside, because following it takes a user action.
- **Nothing loads on open.** The rule exists to prevent tracking simply by opening a report. Nothing in the output may fetch a resource automatically when it is viewed: no remote images, fonts, stylesheets, scripts, frames or prefetch hints.
- **Raw HTML in prose.** CommonMark allows raw HTML. Non-threatening HTML is allowed, checked against an allowlist of tags and attributes rather than a blocklist, so an unknown tag is refused by default.
  - **`<img>`** is treated exactly like a Markdown image: its `src` (and any `srcset`) is resolved, downloaded at most once if it is a URL, converted to PNG if it is SVG, and embedded.
  - **Stylesheets.** `<style>` blocks and `<link rel="stylesheet">` are allowed. A linked stylesheet, local or a URL, is downloaded at most once into the assets directory and embedded in the binary. Every resource the CSS itself references through `url()` or `@import`, such as images and fonts, is resolved and embedded the same way, so the output carries the styles inline and references nothing outside.
  - **Refused tags.** `<script>`, `<iframe>`, `<frame>`, `<object>`, `<embed>`, `<base>`, `<meta>`, `<link>` with any `rel` other than `stylesheet` (such as `prefetch` or `preconnect`), and any other tag that runs code or loads a resource when the report is opened are a build error naming the Markdown line.
  - **Refused attributes.** Event handlers (`onload`, `onerror` and every other `on*` attribute) and `javascript:` URLs are a build error. `url()` references in `style` attributes are embedded like stylesheet resources.
  - **Allowed.** Formatting and layout tags such as `<b>`, `<i>`, `<sub>`, `<sup>`, `<br>`, `<span>`, `<div>`, `<table>`, `<details>` and `<summary>`, and `<a href>` links.
- **Defense in depth.** HTML output carries a Content-Security-Policy meta tag that blocks all remote loads, so a missed reference still cannot fetch anything when the file is opened in a browser. The policy permits exactly one script, the embedded chart script, identified by its content hash.
- **Embedded XML.** XML that reaches the report, such as inline `<svg>` or `<math>` in prose, follows the same allowlist rules as HTML.
  - Inline `<svg>` is rasterized to PNG like an SVG file.
  - `<!DOCTYPE>` and entity declarations are refused, which blocks external entities and entity-expansion attacks.
  - `XInclude`, `xlink:href` and `<?xml-stylesheet?>` references to outside resources are refused, or resolved and embedded where the HTML rules would embed the same resource.
  - Anything not on the allowlist is a build error naming the Markdown line.

## Cell model

A cell is a Go code block; the notebook supplies its signature, and the generator wraps it in a generated function that returns the cell's struct. The author writes only the body.

### Named cells

- A named cell is a struct whose fields are its exported values plus the implicit `err`.
- Other cells read its values by name, for example `load.rows`.
- Exported values are declared explicitly with `exported(...)`. `err` is the only implicit output: it is always present and always accessible.

### Unnamed cells

- An unnamed cell cannot export values. `exported(...)` without `name` is a generation error.
- Unnamed cells are display-only. They may read named cells and call `ctx.Display`.
- An unnamed cell's identity is its position, so it is never cached across runs.

### Cell body rules

1. **Exported values are locals.** Each exported value and `err` is declared by the generator in the same block as the body. The body assigns to them, for example `rows = append(rows, row)`.
2. **Bare return only.** The body may exit with a bare `return`. `return x` is a compile error by construction.
3. **No shadowing of exports.** The body sits in the same block as the generated declarations, so `val := 5` for an exported `val` fails with "no new variables on left side of :=". A multi-variable form such as `f, err := ctx.Open(...)` reuses the generated `err`.
4. **`ctx` is always in scope.** It provides `Open`, `Create`, `Secret` and `Display`.
5. **Upstream errors are not visible.** A cell runs only when every cell it references has a nil `err`, so bodies never check upstream errors.

### Package-level state

The only package-level declarations are the cells themselves and the contents of `go:defs`. A `go:defs` block may contain only `import`, `const`, `type` and `func` declarations. `var` declarations and `func init()` are rejected.

One exception: a `var` is allowed in `go:defs` when a `//go:embed` directive sits directly above it and its type is `string` or `embed.FS`. Both are read-only, so they are static assets, not state. `[]byte` is rejected, because a cell could change its contents.

Global state inside imported packages (for example `http.DefaultClient`) is allowed. It is not checked or warned about.

### Example

````markdown
```go:defs
import (
    "encoding/csv"
    "fmt"
    "maps"
    "slices"
    "strconv"
)

const currency = "USD"

type Row struct {
    Month   string
    Region  string
    Revenue float64
}

func parseRow(r []string) (Row, error) {
    v, err := strconv.ParseFloat(r[2], 64)
    return Row{Month: r[0], Region: r[1], Revenue: v}, err
}
```

```go:notebook name=load exported(rows []Row) reads(sales.csv:embed)
f, err := ctx.Open("sales.csv")
if err != nil {
    return
}
defer f.Close()

records, err := csv.NewReader(f).ReadAll()
if err != nil {
    return
}
for _, rec := range records[1:] {
    row, perr := parseRow(rec)
    if perr != nil {
        err = perr
        return
    }
    rows = append(rows, row)
}
```

```go:notebook name=totals exported(byRegion map[string]float64, grand float64)
byRegion = make(map[string]float64)
for _, r := range load.rows {
    byRegion[r.Region] += r.Revenue
    grand += r.Revenue
}
```

```go:notebook
for _, region := range slices.Sorted(maps.Keys(totals.byRegion)) {
    v := totals.byRegion[region]
    ctx.Display("text/markdown", fmt.Sprintf("- %s: %.2f %s (%.1f%%)",
        region, v, currency, 100*v/totals.grand))
}
```
````

## Inter-cell data flow

The implicit inputs to a cell are the named cells it references, and the dependency graph is derived statically from those references.

- **Edges.** The checker resolves every selector whose base is a named cell (`load.rows`) using `go/types`. Each resolved reference is a graph edge.
- **Scope.** A cell may reference only named cells above it in the document. A reference to a cell below it, or to an unknown name, is an error at edit time.
- **Name collisions.** Two cells may export fields with the same name, because each field is qualified by its cell name.
- **Typing.** Exported values are typed in `exported(...)`, so a type mismatch between cells is a compile error in build mode and an edit-time error in the notebook.

### Passing values

An upstream cell arrives as a by-value parameter of the generated function, not as a shared package-level variable. In build mode, `main` passes a deep copy of each upstream cell. In notebook mode, the generated `main` deserializes the upstream cell from the kernel cache.

The deep copy is a serialize-and-deserialize round trip through the cell's generated marshal methods, the same path notebook mode uses. Parity therefore holds by construction: anything that crosses cells in notebook mode crosses them identically in the binary. Each consuming cell gets its own copy. Generated per-type clone functions may be added later as an optimization, only for types where measurement shows the round trip is too costly.

### Mutation

Downstream cells must not change upstream values, because a change would be visible to later cells in build mode but not in notebook mode.

- **Direct writes are rejected.** Assigning to another cell's field (`foo.val = 7`) or taking its address is a checker error.
- **Aliased writes are prevented by deep copy.** A write through shared memory, such as `foo.items[0] = x` on a slice or map, cannot be caught statically. Deep-copying every upstream value in build mode removes the divergence at a runtime cost.

### Serializability

Every exported value must be serializable in both modes, even though build mode could pass it in memory. This keeps a notebook that works as a binary from failing interactively. The following cannot be exported:

- channels
- functions
- open files and network connections
- mutexes
- pointers whose identity matters

The generator owns each cell struct, so it emits a marshal method per cell. It does not rely on `encoding/gob` or `encoding/json`, which, transmit only exported (capitalized) struct fields. Cell fields such as `val` are lowercase. A faster path, such as Arrow IPC, may be added for large values chosen per type.

The same limit applies inside nested types. [gob](https://pkg.go.dev/encoding/gob) encodes only exported struct fields and silently ignores struct fields of chan or func type, so a value whose type has unexported fields would lose data without an error. The checker therefore rejects an exported value whose type, at any depth, has unexported fields or chan or func fields. The exception is a type that implements its own encoding (`GobEncoder` or `encoding.BinaryMarshaler`).

`err` crosses process boundaries as its message plus an optional sentinel identity, because its concrete type usually cannot be reconstructed in another process.

## Code generation

The generator turns each named cell into a struct type and a `run<Cell>` function whose named result is filled by a deferred function on every exit path. The output is an ordinary Go package.

### Generated cell

```go
type loadCell struct {
    err  error
    rows []Row
}

func runLoad(ctx *nb.Context) (out loadCell) {
    var err error
    var rows []Row
    defer func() {
        if r := recover(); r != nil {
            err = nb.PanicError(r)
        }
        out = loadCell{err: err, rows: rows}
    }()
//line sales.md:28:1
    // cell body, inserted in this same block
}

func runTotals(ctx *nb.Context, load loadCell) (out totalsCell) { /* same shape */ }

func runCell3(ctx *nb.Context, totals totalsCell) { /* display only, no result */ }
```

- **Results on every path.** A deferred function assigns the named result after a bare `return`, after falling off the end of the body, and after a recovered panic. A panic becomes `err` instead of crashing the process.
- **Upstream cells as parameters.** Each referenced named cell is a by-value parameter. There is no `var load loadCell` at package level.
- **Unnamed cells** become functions with no result.

### Line directives

The generator emits `//line notebook.md:LINE:COL` directives before each body. Compiler errors, vet output and panic locations then point at Markdown lines without a separate mapping layer. gopls ignores `//line` directives by design ([Go issue 55043](https://golang.org/issue/55043)), so the language server proxy cannot rely on them. The generator also emits a source map of Markdown-to-Go positions, and the proxy translates positions with it.

Requirement: every gobook tool honors `//line` directives the way the Go toolchain does. Diagnostics from `check`, `vet`, `run` and `build`, runtime errors and panic locations all report Markdown positions, never generated-file positions.

### Imports

Imports declared in `go:defs` are notebook-wide. The generator prunes unused imports per generated file, because Go rejects unused imports and an extracted single cell rarely uses all of them.

### Extraction for ad hoc runs

A notebook-mode run of one cell must not fail because a different cell has a type error. For each ad hoc run, the generator extracts only the target cell, the cell structs it references and the `go:defs` declarations it uses into a temporary package. The whole notebook must compile only for `go build`.

### Module

All cells and the report binary share one `go.mod`. Otherwise each cell's `go run` could resolve dependency versions that differ from the unified `go build`, and the binary would behave differently from the notebook.

### Go version

The project builds with Go 1.27.4 or later ([released 2026-11-10](https://go.dev/doc/devel/release)). The gobook module and every generated notebook module declare `go 1.27.4` in `go.mod`.

### //go:embed and go generate

Notebooks support both directives, placed in `go:defs` only, because cells are function bodies and the directives work only at package level.

**`//go:embed`**

- Embeds static assets such as templates, logos and fonts as plain bytes, under the `var` exception in Cell model.
- Data is still embedded with `reads(name:embed)`, because only that path is encrypted.
- Embed patterns resolve relative to the package directory and cannot use `..`, so the generator copies the matched files from beside the `.md` file into the generated package, for both `go run` and `go build`.
- The generator copies files; it never symlinks them, because embed patterns cannot match symbolic links ([embed package](https://pkg.go.dev/embed)).
- A `string` variable takes one pattern matching exactly one file. Use `embed.FS` for several files or a directory.

**`go generate`**

- `//go:generate` directives run with `gobook generate`.
- Commands run from the `.md` file's directory, so relative paths mean what the author expects, not paths inside the generated package.
- Generated files are build inputs. They are written to a directory next to the notebook, which the generator includes in the package.
- `gobook generate` runs the directives itself instead of calling `go generate`, because `go generate` runs each generator in the package's source directory ([cmd/go](https://pkg.go.dev/cmd/go#hdr-Generate_Go_files_by_processing_source)), which would be the generated package.
- It sets the same environment variables `go generate` does, mapped to the notebook: `$GOFILE` is the `.md` file name and `$GOLINE` is the directive's Markdown line. `$GOPACKAGE`, `$GOARCH`, `$GOOS`, `$GOROOT`, `$DOLLAR` and `$PATH` follow Go's definitions.
- Like `go build`, `gobook build` never runs generators automatically. They must be run explicitly.

## Notebook mode execution

In notebook mode every cell runs as its own process via `go run`, and the kernel holds the results that pass between them.

### Running a cell

1. The generator extracts the cell into a temporary package with a generated `main`.
2. The kernel starts the process with `go run` and connects to it over a Unix socket.
3. The process fetches each referenced upstream cell from the kernel cache and deserializes it.
4. The process runs the cell function and streams `ctx.Display` output to the kernel.
5. The process serializes the cell's result, including `err`, and sends it to the kernel before exiting.

Interrupting a cell is killing its process.

### Cache

The kernel caches each named cell's result. The cache key is a hash of:

- the cell's source
- the cached results of the cells it references
- the content of every file it reads

Including file hashes prevents a stale result after an input file changes.

When a cell or a file it reads changes, the kernel marks that cell and everything downstream of it as stale.

The cache does not persist across kernel restarts. It lives only for the life of the kernel, so after a restart every cell reruns to rebuild its values. The output blocks written into the Markdown are unaffected and still show the last results.

### Failure

- **Run-all** stops at the first cell whose result has a non-nil `err`.
- **Ad hoc runs** are refused when any referenced cell has a non-nil `err` in the cache. The message names that cell.
- A cell never runs with a failed upstream, so cell bodies never check upstream errors.

### Costs

Every ad hoc run pays a compile. Go's build cache should keep reruns of a cell with unchanged imports quick; cgo cells will be slower. These costs have not been measured.

## Build mode and report binary execution

`gobook build` compiles the notebook into one binary whose generated `main` runs the cells in document order, checks each cell's `err` and stops at the first failure.

```go
func run(ctx *nb.Context) error {
    load := runLoad(ctx)
    if load.err != nil {
        ctx.RenderUntil("load", load.err)
        return nb.CellError("load", load.err)
    }
    totals := runTotals(ctx, nb.DeepCopy(load))
    if totals.err != nil {
        ctx.RenderUntil("totals", totals.err)
        return nb.CellError("totals", totals.err)
    }
    runCell3(ctx, nb.DeepCopy(totals))
    return ctx.Render(prose)
}
```

The cobra root command built by the `nb` runtime calls `run` and exits with status 1 when it returns an error.

**Target platforms.** `gobook build` behaves like `go build`: it honors `GOOS`, `GOARCH` and `CGO_ENABLED`, and cross-compilation with cgo cells has the same constraints as any Go program that uses cgo.

- **Error check per cell.** The generator inserts the `err` check after every named cell call. No wrapper type is needed.
- **Deferred cleanup runs.** `run` returns the error instead of calling `os.Exit` itself, so deferred cleanup runs.
- **Error location.** `nb.CellError` carries the cell name, which maps to its Markdown line.
- **Embedded cells are skipped.** A cell marked `data=embedded` is not called; its decrypted embedded result is used instead (see File and data access).

### Partial report on failure

When a cell fails, the binary renders the report up to that cell:

- the prose and display output above the failing cell
- an error block at the failing cell's position
- no prose or output after it

The binary still exits with status 1, so a scheduled job knows the run failed even though a partial report was written.

## File and data access

File access is declared per cell, and `ctx` is the only way to reach files, so each mode can resolve paths, embed data and invalidate caches correctly.

### Reading files

A cell lists the files it reads in `reads(...)`, each with a mode, and opens them with `ctx.Open`. `ctx.Open` sits on an `fs.FS` supplied per mode.

| Mode | Notebook mode | Report binary |
| --- | --- | --- |
| `name:embed` | Resolved relative to the `.md` file's directory | Embedded in the binary at build time, encrypted |
| `name:runtime` | Resolved relative to the `.md` file's directory | Resolved relative to the binary's working directory at run time |

- **Allowlist.** Opening an undeclared file is an error in notebook mode, so a missing declaration fails while iterating, not in the shipped binary.
- **No path override.** The report binary does not accept file paths on the command line. A report that needs different data needs a rebuilt binary or a data-source cell.
- **Encryption.** Embedded files are encrypted with the same key as embedded data and secrets, so the binary never holds plaintext source files next to encrypted query results.

### Writing files

A cell that writes files declares them in `writes(...)` and creates them with `ctx.Create`. In notebook mode they go to an output directory. In the binary they go relative to the `-o` output location.

A cell with `writes` always reruns and is never served from the cache, matching Jupyter, which re-executes every cell it runs. Its files are written fresh on every run.

### Data sources: embedded or live

Each data-loading cell declares how its data reaches the report:

````markdown
```go:notebook name=load exported(rows []Row) secrets(db) data=embedded
conn, err := sql.Open("pgx", ctx.Secret("db"))
```
````

| Mode | At `gobook build` | In the report binary |
| --- | --- | --- |
| `data=embedded` | The cell runs against the live source. Its exported values are serialized, encrypted and embedded. | The cell does not run. Its embedded values are decrypted and passed downstream. |
| `data=live` | The cell is compiled only. | The cell runs at render time against the source, using its embedded secrets. |

- **Loaded once means at build time.** `gobook build` always reruns embedded cells fresh. It never embeds cached notebook results, which could be stale.
- **The notebook decides.** The report binary has no flag to switch between embedded and live data.
- **Drivers.** Database drivers are third-party packages, and some require cgo (for example mattn/go-sqlite3).

### Cache invalidation

A cell's cache key includes the content hash of every file it reads. Without it, editing `sales.csv` would leave the cached `load` result in place.

### Bypassing ctx

The checker reports direct calls to `os.Open`, `os.ReadFile`, `os.Create` and similar functions in cells as errors. It cannot detect file access inside third-party packages; this limitation is documented, not enforced.

### Timeouts

Every download and every live data connection has a timeout.

- **Downloads.** Image, stylesheet and other resource downloads during build or notebook execution time out after 30 seconds by default.
- **Cells.** `ctx` carries a deadline, and cells pass it to their data-source calls (for example `QueryContext`). A cell's limit is set with a `timeout=` attribute, such as `timeout=2m`, and defaults to 5 minutes.
- **Enforcement.** In notebook mode the kernel kills a cell process that exceeds its limit. In a report binary, a watchdog renders the report up to the timed-out cell and exits with status 1.
- **Errors.** A timeout is a human-readable error naming the cell or the resource and the limit that was exceeded.
- **Configuration.** Both defaults are configurable. A cell's `timeout=` attribute overrides the cell default. `--download-timeout` on gobook commands and `--cell-timeout` on gobook commands and report binaries override the defaults for a run.

## Secrets and encryption

Everything sensitive in the report binary is encrypted with AES-256-GCM and unlocked at render time, either by a passphrase chosen at `gobook build` or by the recipient's post-quantum private key.

### What is encrypted

- secrets of `data=live` cells, declared with `secrets(...)` and read with `ctx.Secret`
- exported values of `data=embedded` cells
- files declared as `reads(name:embed)`

Secrets of `data=embedded` cells are not shipped, because those cells never run in the binary. This limits what a leaked passphrase or private key exposes.

### Secret sources

In notebook mode and at `gobook build`, `ctx.Secret` reads each declared secret from the first source that has it:

1. **Environment variable** `GOBOOK_SECRET_<NAME>`, where `<NAME>` is the secret's name in upper case.
2. **Local secrets file** next to the notebook (`<notebook>.secrets`), owned by the user and readable only by them. A file with wider permissions is refused with a human-readable error. `gobook` adds it to `.gitignore` so it is never committed.
3. **Prompt** on the terminal, with echo disabled, when stdin is a terminal.

**In `gobook serve`,** the browser session has no terminal, so the third source is a prompt in the editor instead: a masked input field. The value goes to the kernel over the server's local connection, is held in memory only for the life of the kernel, and is never written to the notebook, its output blocks, the cache on disk or logs.

A secret found in no source is a human-readable error naming the secret and the three ways to supply it. In the report binary, secrets of `data=live` cells come only from the encrypted payload.

Integration with 1Password and OpenBao as secret sources is planned after version 1.

### Format

Payloads are encrypted with a construction of our own. Interoperability with gpg or other external tools is out of scope.

1. **Key derivation.** `gobook build` generates a random 16-byte salt and derives a master key with Argon2id ([golang.org/x/crypto/argon2](https://pkg.go.dev/golang.org/x/crypto/argon2)). The parameters are RFC 9106's lower-memory option: time 3, memory 64 MiB, threads 4.
2. **Per-payload keys.** HKDF (`crypto/hkdf`) derives a separate key for each payload from the master key and the payload's name, so nonces cannot collide across payloads.
3. **Encryption.** Each payload is sealed with AES-256-GCM (`crypto/aes`, `crypto/cipher`) and a random 96-bit nonce. The authenticated data is the payload's name plus the format version, so a payload cannot be swapped for another undetected.
4. **Header.** The header holds the format version, the Argon2id parameters and the salt, so the parameters can be raised later without breaking existing binaries.
5. **At render time.** The report binary runs Argon2id once at startup and decrypts only the payloads it needs.

The only added dependency is `golang.org/x/crypto`, for Argon2id; the standard library has no Argon2.

**Post-quantum.** Passphrase mode is entirely symmetric, and NIST states that current applications can continue to use AES with 128-, 192- or 256-bit keys. Recipient mode involves public-key cryptography, so it uses post-quantum algorithms only (see Key modes).

### Key modes

The user chooses one of two modes per build.

| Mode | Build input | Unlock at render time |
| --- | --- | --- |
| Passphrase | A passphrase (Argon2id, as above) | The same passphrase |
| Recipient | The recipient's gobook public key | The recipient's gobook private key file |

Recipient mode uses post-quantum algorithms only. SSH keys, X.509 certificates and other classical key types are not accepted.

**Keys.** `gobook keygen` creates a gobook identity: a public key file to share and a private key file to keep. Each identity holds two post-quantum key pairs:

- **Encryption:** ML-KEM-768 with X25519 (X-Wing), via `crypto/hpke` `MLKEM768X25519()`
- **Signing:** ML-DSA-65, via `crypto/mldsa`

The private key file is written with owner-only permissions and can be protected with a passphrase. `gobook keygen` prints each public key's fingerprint.

**Construction.** A random data key per build replaces the Argon2id master key. The HKDF and AES-256-GCM steps are unchanged. The data key is wrapped once per recipient with HPKE X-Wing, so a build may name several recipients. The header records the algorithm identifier, because X-Wing comes from the draft-ietf-hpke-pq draft and its format may change.

**Signing.** `gobook build --sign-key` signs the report binary with the sender's ML-DSA key and writes a detached signature file. The recipient verifies it with `gobook verify`, outside the binary, because a binary that checks its own signature can have the check removed.

**Workflow**

1. The recipient runs `gobook keygen -o alice` and sends `alice.pub` to the sender.
2. The sender runs `gobook keygen -o bob` once, for a signing identity.
3. The sender runs `gobook build sales.md --recipient alice.pub --sign-key bob.key -o report`, which writes `report` and `report.sig`.
4. The sender sends `report`, `report.sig` and `bob.pub` to the recipient.
5. The recipient runs `gobook verify report --signature report.sig --signer bob.pub`.
6. The recipient runs `./report --key-file alice.key --format pdf -o sales.pdf`.

**Out of scope.** Key handling (how public keys are exchanged, stored, trusted and revoked) is the users' responsibility, not gobook's.

**Limits**

- Anyone can run the binary. Without the recipient's private key, decryption fails with a human-readable error and exit status 1.
- A wrapped data key identifies its recipient's public key, so a binary reveals who it is for.
- Only payloads are encrypted. The report's prose and the compiled cell code are plaintext in the binary. Encrypting the final report content is out of scope.

### Passphrase input

The same two flags apply to `gobook build` and to the report binary. They are mutually exclusive, enforced with cobra's `MarkFlagsMutuallyExclusive` (cobra v1.5.0 and later).

| Flag | Behavior |
| --- | --- |
| `--passphrase` | Takes no value. Prompts on stdin with echo disabled. |
| `--passphrase-file <filepath>` | Reads the passphrase from the file, for unattended use. |

- **No passphrase on the command line.** Arguments are visible through `ps` and `/proc/<pid>/cmdline` and are saved in shell history.
- **Non-terminal stdin.** When `--passphrase` is given and stdin is not a terminal, the program fails with a message pointing to `--passphrase-file`.
- **Echo.** The prompt uses [golang.org/x/term](https://pkg.go.dev/golang.org/x/term): `term.IsTerminal` checks that stdin is a terminal, and `term.ReadPassword` reads the passphrase without local echo.
- **Prompt only when needed.** In passphrase mode, a report binary asks for the passphrase only when it contains embedded data, embedded files or secrets.

### Passphrase strength

- `gobook build` rejects a passphrase shorter than 12 characters.
- Length is counted in Unicode code points (`utf8.RuneCountInString`), not bytes.
- When prompting, `gobook build` asks for the passphrase twice and rejects a mismatch.
- The report binary does not check length. A wrong passphrase fails to decrypt.

### Leak prevention

The checker rejects an exported field whose value flows from `ctx.Secret`, so a secret cannot reach exported values or the cell cache that holds them. This catches direct leaks, not every indirect one, so it is a best-effort guard. Display output is not checked; see Accepted risks and known issues.

## Report binary command-line interface

Every report binary uses cobra, with a root command built by the `nb` runtime and the flags below.

```
report [--format md|html|pdf] [-o file] [--passphrase | --passphrase-file path | --key-file path]
       [--cell-timeout duration]
```

| Flag | Meaning |
| --- | --- |
| `--format md\|html\|pdf` | Output format of the rendered report |
| `-o <file>` | Output file. Files declared in `writes(...)` are written relative to its location. |
| `--passphrase` | Prompt for the passphrase on stdin |
| `--passphrase-file <filepath>` | Read the passphrase from a file |
| `--key-file <filepath>` | The recipient's gobook private key file, for binaries built in recipient mode |
| `--cell-timeout <duration>` | Default time limit for cells that set no timeout= attribute (default 5 minutes) |

The generated `main` only registers the notebook's cells and embedded payloads with the runtime's root command. There are no flags for choosing embedded or live data, or for overriding file paths: both are decided by the notebook.

When `--format` is omitted, the report renders as HTML.

### Missing passphrase or key

When a report binary contains encrypted payloads, it requires the matching unlock flag: `--passphrase` or `--passphrase-file` in passphrase mode, `--key-file` in recipient mode. `gobook build` likewise requires a passphrase flag or at least one `--recipient` when the notebook has secrets or embedded data. The generated root command enforces this with cobra's `MarkFlagsOneRequired`, applied only when encrypted payloads exist. If the flag is missing, the program prints a human-readable error and exits with status 1, for example:

```
error: this report contains encrypted data and needs a passphrase.
Run it again with --passphrase to be prompted, or --passphrase-file <path>.
```

## Error reporting

Every error and warning from gobook and from report binaries is human-readable and tells the user what to do next. No stack traces, Go runtime output or command usage dumps are shown.

Raw Go panic output never reaches the user. gobook, the `nb` runtime and generated code never call `panic` for error handling; they return errors. A panic raised by cell code or by a dependency is recovered and shown only as the formatted message described below.

- **Message content.** Each message states what failed, where (cell name, Markdown line, file or flag), and the action that resolves it.
- **Exit status.** Any error ends the program with exit status 1. The one exception is a Go runtime fatal error, which exits with status 2 (see Limitation below).
- **Cobra output.** Every command sets `SilenceUsage` and `SilenceErrors`, so cobra prints neither usage text nor its own error line. The runtime prints one formatted message instead.
- **Panics in cells.** The generated deferred function recovers the panic and turns it into the cell's `err`. The message names the cell and the Markdown line where the panic occurred.
- **Panics outside cells.** `main` recovers any other panic and reports it the same way.
- **Limitation.** Go runtime fatal errors, such as concurrent map writes or running out of memory, cannot be recovered. Tested on Go 1.24.7, because 1.27.4 could not be downloaded in the test environment: `debug.SetTraceback("none")` called inside the program had no effect, and the full stack trace still printed. Setting `GOTRACEBACK=none` in the environment omits the stack traces, but Go still prints its one-line error (for example `fatal error: concurrent map writes`) and exits with status 2. Setting `GOTRACEBACK` with `os.Setenv` inside the program also had no effect. Decision, for now: this default is accepted. On these rare crashes the user sees Go's error line and stack trace, and the process exits with status 2. The documentation recommends running gobook and report binaries with `GOTRACEBACK=none` set in the environment, which reduces the output to Go's one-line error. The test should be repeated on Go 1.27.4.
- **Panics in cell goroutines.** A goroutine started by cell code runs outside the cell's recover, so its panic cannot be caught. Cell code is the author's code and may panic; this case is the author's responsibility. The tooling's own guarantee is that gobook, the `nb` runtime and generated code never panic.

Example of a cell failure:

```
error: cell "load" failed at sales.md:31
  open sales.csv: no such file or directory
Check that sales.csv exists next to sales.md and is declared in the cell's reads(...).
```

## Rendering and output formats

The report renders through one intermediate document model with a backend per format, and PDF is produced by Typst running inside the binary on wazero.

### Document model

The document model holds the prose segments, each cell's display output at its position, and any error block. `ctx.Display` accepts only a fixed set of MIME types, so every backend can render every output:

- `text/markdown`
- `image/png`, `image/jpeg` and `image/gif`, passed through
- `image/webp`, `image/bmp`, `image/tiff` and `image/svg+xml`, converted to PNG

`ctx.Display` accepts `image/svg+xml` but converts it to PNG immediately, in the cell process, before the output reaches the kernel, the Markdown output blocks or the renderer. No backend ever receives raw SVG.

Charts from `ctx.Chart` are a separate kind of display output. The document model stores the chart data, and each backend draws it (see Data visualization). Chart output is generated by the tooling, so the image rules above do not apply to it.

### Backends

| Format | Approach | Main work |
| --- | --- | --- |
| Markdown | Prose passes through; display output is inlined; images are written to a directory next to the output file | Small |
| HTML | Prose rendered by a CommonMark renderer; display output embedded | A full CommonMark renderer, the largest zero-dependency piece of the project |
| PDF | Document model converted to Typst markup, compiled to PDF by an embedded Typst module | Typst markup generation and module build |

### PDF via Typst on wazero

Decision: build a Typst module ourselves with typst-as-lib for the `wasm32-wasip1` target, embed it in the `nb` runtime, and run it with wazero.

This approach has been demonstrated without cgo or external binaries by [typst-go-wasm](https://github.com/varunbpatil/typst-go-wasm). That library builds its module from Rust with typst-as-lib, embeds it with `//go:embed`, and depends on `github.com/tetratelabs/wazero` v1.12.0. [wazero](https://wazero.io) has zero dependencies and does not use cgo.

typst-go-wasm is a reference, not a dependency. It is young (26 stars, 7 commits) and pulls in pdfcpu and its dependencies.

Consequences:

- **Toolchain.** Rust becomes a requirement for building the `gobook` tool. Notebook authors and report binaries do not need it.
- **Memory.** typst-go-wasm reports about 48 MB of linear memory per compile, released when the call returns.
- **Fonts.** The module embeds no fonts, so the `nb` runtime must embed fonts whose licenses permit embedding.
- **Reproducibility.** Rust WASM builds are not reproducible, so a rebuilt module may differ byte for byte. This matters for supply-chain verification.
- **Unmeasured.** Compile latency and the module's size in each report binary are not documented. Measuring both is part of the Typst engine milestone (M2).

### Options rejected

| Option | Reason |
| --- | --- |
| Our own PDF layout backend | Months of layout, line-breaking and pagination work to approach Typst's quality |
| A Go PDF library | Layout from the document model would still be ours to write |
| Headless Chrome | Requires Chrome where the report runs, which breaks the standalone binary |

## Data visualization

`ctx.Chart` turns data into a chart with no graphics programming: the author computes the data, passes it in, and the tooling draws it, as with Jupyter or R.

### API

A cell passes a typed chart value. Only the data is required; axes, scales, ticks, colors, legends and tooltips have sensible defaults, and titles and labels are optional.

```go
ctx.Chart(nb.Bar{
    Title:  "Revenue by region",
    Labels: regions,
    Series: []nb.Series{{Name: "Revenue", Values: revenue}},
})

ctx.Chart(nb.Histogram{Values: orderSizes}) // bins chosen automatically
```

Chart types in the first version:

| Type | Data the author passes |
| --- | --- |
| `nb.Line` | X values and one or more series |
| `nb.Area` | X values and one or more series, optionally stacked |
| `nb.Bar` | Category labels and one or more series, grouped or stacked |
| `nb.Scatter` | X and Y values, with optional groups |
| `nb.Histogram` | Raw values; bins are computed automatically unless given |
| `nb.Pie` | Category labels and values |
| `nb.Heatmap` | Row labels, column labels and a matrix of values |

### Rendering

The cell passes data, not drawing. The runtime records the chart as data, and each output draws it its own way:

| Output | Rendering |
| --- | --- |
| Notebook editor | Interactive SVG with tool-generated JavaScript: hover values, zoom, toggle series |
| HTML report | The same interactive chart, with the chart script inlined once per file |
| PDF | Tool-generated SVG passed to Typst, so the chart stays vector graphics |
| Markdown | An embedded PNG image drawn from the same chart, because Markdown viewers do not run scripts. In the notebook's own output blocks, the PNG is stored in the assets directory and linked like any other image |

**Validation.** Chart data is checked when `ctx.Chart` is called, because it exists only at run time. Mismatched series and label lengths, a heatmap matrix that does not match its row and column labels, or negative pie values are a human-readable error naming the cell and the Markdown line, like any other cell error.

### Trust model

The ban on SVG and scripts applies to content the tooling did not produce. SVG and JavaScript generated by the runtime's chart renderer are trusted. SVG from users or files, and raw `<script>` in prose, are still converted or refused as described under Images and No external references.

- **Data is always data.** Labels and values can come from live sources, so they are untrusted. The renderer escapes every string into SVG text and passes data to the script as JSON. It never builds script code or markup from data.
- **One embedded script.** The chart script is our own code, written in TypeScript, compiled with tsc and built with [SpecifyJS](https://github.com/asymmetric-effort/specifyjs) (MIT-licensed, owned by Asymmetric Effort) where a framework helps. It ships inside the `nb` runtime and is inlined into the output; nothing is fetched.
- **Content-Security-Policy.** HTML output allows only the chart script, identified by its content hash. Any other script still cannot run.

## Tooling

The tooling is one Go core library with three thin front ends, so the CLI, the notebook server and editor support enforce identical rules.

![Tooling architecture: 3 front ends, 1 core library, 2 modes](images/tooling-architecture.png)

The notebook server drives notebook mode; `gobook build` produces the report binary, which carries the `nb` runtime.

### Core library (`nb/core`)

| Component | Responsibility |
| --- | --- |
| Parser | Extracts `go:defs` and `go:notebook` blocks with their info strings and source positions. Keeps prose as segments for the report. Handles fences nested in lists and blockquotes, and longer fences that contain shorter ones. |
| Checker | Enforces every rule in Checker rules. Type-checks with `go/types` against generated code, mapping errors back to Markdown lines. |
| Generator | Emits cell structs and `run<Cell>` functions, per-cell notebook-mode `main` programs for extracted ad hoc runs, and the build-mode `main`. Writes `//line` directives and prunes imports per file. |
| Formatter | gofmt cannot format a bare body, so the formatter wraps each body in its generated function, formats it, strips the wrapper and reindents. |

### Runtime (`nb` package)

Generated code imports the runtime, so it ships inside every report binary. It provides:

- `Context` with `Open`, `Create`, `Secret` and `Display`
- `DeepCopy`, `CellError` and `PanicError`
- the cobra root command for report binaries
- decryption of embedded payloads
- the document model and the Markdown, HTML and PDF backends, including the embedded Typst module
- the chart renderer, the `nb` chart types and the embedded chart script

### Front ends

**CLI (`gobook`).** Built with cobra.

```
gobook
├── check     <notebook.md>
├── gen       <notebook.md> [--out dir]
├── generate  <notebook.md>
├── run       <notebook.md> [cell]      # no cell = run all
├── build     <notebook.md> [-o report]
│            [--passphrase | --passphrase-file path | --recipient key.pub ...]
│            [--sign-key key]
├── fmt       <notebook.md>
├── vet       <notebook.md>
├── keygen    [-o name]                 # post-quantum identity
├── verify    <binary> --signature file --signer key.pub
├── serve     <notebook.md|dir> [--addr]
└── lsp                                 # stdio, for editors
```

**`gobook fmt` and `gobook vet`.** Both are required tooling and give `go fmt` and `go vet` behavior for notebooks.

- **`gobook fmt`** formats every `go:notebook` body and `go:defs` block in place in the `.md` file, using the Formatter. Prose and `output` blocks are left untouched.
- **`gobook vet`** generates the package and runs `go vet` on it. The `//line` directives map each finding to its Markdown line.
- **Vet-clean generated code.** The generated wrappers must produce no vet findings of their own, so every finding points at code the author wrote.
- **Same rule as build.** Vet type-checks the whole package, so a type error in any cell stops vet for the notebook, as it does for `gobook build`.

**Notebook server (`gobook serve`).**

- runs each cell's process and holds the cache
- streams `ctx.Display` output to the browser
- marks cells stale when a cell or file they depend on changes
- serves a SpecifyJS editor that shows each cell's body with its `name`, `exported`, `reads`, `writes`, `secrets``, data and timeout` attributes as fields

The server uses its own protocol. Jupyter wire-protocol compatibility is not a goal, because the file format and kernel are both our own.

**Language server proxy (`gobook lsp`).** gopls understands Go files, not Markdown. The proxy keeps the generated package on disk, translates positions between Markdown and Go in both directions, and forwards requests to gopls. This gives completion, hover and diagnostics in the browser editor and in any LSP editor. It is the hardest front end, because every edit must be regenerated and remapped fast enough for typing.

### Build order

The delivery sequence, dependencies and exit criteria are in [[Milestones]].

## Checker rules

Every rule below is an error that stops generation, reported at its Markdown line, or at the command-line flag for rule 13.

| # | Rule | Reason |
| --- | --- | --- |
| 1 | `exported(...)` requires `name` | An unnamed cell cannot be referenced |
| 2 | `go:defs` contains only `import`, `const`, `type` and `func` | No package-level state |
| 3 | No `func init()` in `go:defs` | Init sets up package state as a side effect |
| 4 | Cell bodies use only a bare `return` | Results are always produced by the generated deferred function |
| 5 | References only to named cells above the referencing cell | Document order is execution order |
| 6 | No assignment to another cell's field, and no taking its address | Mutation would diverge between modes |
| 7 | Exported values must be serializable | Values cross process boundaries in notebook mode |
| 8 | Files opened only through `ctx.Open` and only if declared in `reads` | Correct resolution, embedding and cache invalidation |
| 9 | Files created only through `ctx.Create` and only if declared in `writes` | Output location |
| 10 | Direct `os.Open`, `os.ReadFile`, `os.Create` and similar calls in cells are rejected | Enforces rules 8 and 9 within notebook code |
| 11 | Secrets read only through `ctx.Secret` and only if declared in `secrets` | Secrets are embedded only when declared |
| 12 | No exported field whose value flows from `ctx.Secret` | Secrets must not reach exported values or the cache (best effort) |
| 13 | `gobook build` passphrase of at least 12 Unicode code points | Minimum passphrase strength |
| 14 | A var in go:defs only directly under //go:embed, typed string or embed.FS | Read-only static assets, not state |
| 15 | //go:embed and //go:generate only in go:defs | Both work only at package level |
| 16 | Image paths stay inside the notebook's directory tree: no ../ and no absolute paths | Notebooks move with their images |
| 17 | Every referenced image exists, or downloads, and is an accepted image format | Everything the report shows is embedded |
| 18 | Raw HTML and XML use only allowlisted tags and attributes: no script, iframe, event handlers or javascript: URLs | No code runs when a report is opened |
| 19 | No DOCTYPE or entity declarations in embedded XML | Blocks external entities and entity expansion |
| 20 | Every resource that would load on open (images, stylesheets, fonts) is embedded; anything that cannot be embedded is refused | No tracking by opening a report |
| 21 | SVG converts to PNG successfully | Raw SVG never reaches output |

Global state inside imported packages is allowed and not reported.

## Engineering standards

These standards apply to all code in the repository, including tools and tests.

### Process

1. **Test-driven development.** Every change starts with a failing test, then the implementation, then the test passing.
2. **Definition of done.** A feature is done only when it is fully implemented and its tests pass. Stubs, TODOs and placeholders are not done.
3. **Vulnerability scanning.** `govulncheck` runs on all code in the pre-commit hook and in CI. Every finding is resolved, or the project owner grants an explicit exception, recorded in a file in the repository.
4. **Pre-commit hook.** The hook runs `make lint` and `make test` (unit and integration tests), and both must pass. The hook is a compiled Go program installed by `make hooks`, not a shell script.

### Linters

`make lint` runs a linter on every file of these types:

| File type | Linter |
| --- | --- |
| `.go` | `go vet`, plus `gofmt -l` for formatting |
| `.md` | markdownlint-cli2 |
| `Makefile`, `.mk` | checkmake |
| `.json` | a Go linter in the repository that checks parsing and canonical formatting |
| `.xml`, `.svg` | `xmllint` (libxml2) |
| `.yaml`, `.yml` | yamlfmt in lint mode; replaced by a Go linter in the repository if lint mode cannot fail without modifying files |
| `.ts`, `.js` | ESLint with typescript-eslint, plus `tsc --noEmit` with strict settings |

### Code

- **TypeScript over JavaScript.** Browser code is written in TypeScript, compiled with `tsc`, and built with SpecifyJS where a framework helps. Shipped JavaScript is always compiled from TypeScript.
- **Strong typing** wherever the language allows it.
- **No magic numbers or magic values.** Literals with meaning are named constants.
- **Meaningful names** for variables and everything else.
- **Documented code.** Every code file is documented so a reader understands its intended behavior.

### Automation

- **Makefile.** Common deterministic tasks run through `make`: `make clean`, `make lint`, `make test`, `make build`, `make release`, `make hooks` and others. The Makefile may be split into smaller files in `Makefile.d/*.mk` for readability.
- **Go programs, not Python or shell.** Automation is written as Go programs run with `go run` or compiled. Make recipes call these programs rather than containing shell logic. The programs are tested with `go test`, separately from the core application code.

### Documentation

- Documentation starts at `README.md` in the repository root and links to `docs/*.md`.
- Every feature has documentation covering its usage and its theory of operation.

## Testing strategy

Testing is organized around the properties this specification promises, with parity between notebook mode and build mode as the central test.

### Coverage requirements

- **Line coverage.** At least 98% for all code, including the chart script; the goal is 100%.
- **Feature coverage.** End-to-end tests cover 100% of features. Every feature has at least one happy-path and one sad-path test.
- **Traceability.** Each feature in this specification maps to the end-to-end tests that cover it, so a feature with no test is visible.

### Test layers

1. **Parity.** Every example notebook runs in notebook mode and build mode, and exported values and display output are compared byte for byte. Any difference fails.
2. **Unit and golden files.** Parser, checker, generator, formatter, renderers and chart renderer are tested against golden files (`.md` in; expected `.go`, HTML or chart SVG out), so regressions appear as readable diffs.
3. **Checker rules.** Each rule has a passing and a failing fixture, and its error text is compared against a golden copy.
4. **Fuzzing.** Go's built-in fuzzing (`go test -fuzz`) covers every component that handles untrusted input: the Markdown parser, the info-string grammar, the HTML and XML allowlist, SVG intake, chart-label escaping and payload decryption.
5. **Hostile-input corpus.** A fixed set of attacks must all be blocked: script injection in chart labels, SVG with scripts or external references, XML external entities, and tracking pixels in raw HTML and CSS.
6. **No external references.** Every fixture is rendered to HTML and loaded in a headless browser, which must record zero network requests; the Content-Security-Policy must be present.
7. **Cryptography.** Round trips in both key modes; wrong passphrase or key; flipped payload bits; swapped payloads; altered header parameters; tampered signatures. Every failure must produce a human-readable error and exit status 1.
8. **Error paths.** Every error case asserts exit status 1 and no panic output or stack trace on stderr.
9. **End-to-end CLI.** Go test programs run the built `gobook` and report binaries and interact with them through stdin, stdout, stderr and files, using only standard `go test` tooling and no third-party test frameworks.
10. **Position mapping.** Every Markdown position maps to Go and back to itself.
11. **Visual regression.** Markdown, HTML and PDF output are rendered to images and compared with reference images within a tolerance. HTML is captured at a desktop or laptop viewport and at mobile viewports. Markdown output is rendered by a pinned CommonMark renderer in the headless browser before capture.
12. **Benchmarks.** Compile latency, Typst rendering and Argon2id cost.
13. **Charts.** Golden SVG and PNG output for every chart type; hostile labels and values in the attack corpus; interactive behavior (hover, zoom, series toggle) in the browser; visual regression for every chart type in Markdown, HTML and PDF, at desktop and mobile viewports; and validation errors for malformed chart data.

### Tools

- **Browser testing.** Visual regression, the no-external-references test and interactive chart tests use a headless browser driven by Playwright through [playwright-go](https://github.com/playwright-community/playwright-go) (MIT), so browser tests run under `go test`. Its version is pinned, because each version requires a matching Playwright driver, and the driver and browsers are installed into the test Docker images ahead of time, so test runs download nothing. Test-only tools may be BSD-licensed.
- **No shell scripts.** Build, test and CI tasks are written as Go programs (run with `go run`), not shell scripts.
- **Controlled environments.** Tests run in Docker containers, using Docker-in-Docker where a test needs to build or run containers, with a Go program (`go run ./tools/testenv`), built on Docker's Go SDK and tested with `go test`, to create and tear down the test environments. Most tests run quickly in Linux containers; macOS and Windows builds are tested on native CI machines.
- **CI matrix.** Linux amd64 and arm64, macOS arm64, and Windows amd64, always with cgo enabled, because the project requires cgo. macOS amd64 and Windows arm64 are excluded due to runner scarcity.

## Licensing

gobook itself is released under the MIT License, with a `LICENSE` file in the repository root.

Dependencies must be under MIT or a compatible license, so gobook and the report binaries never carry an obligation to disclose our own source code. Accepted: MIT, Apache-2.0 and MPL-2.0. BSD is accepted only in limited cases where no MIT, Apache-2.0 or MPL-2.0 alternative exists, such as the Go project's golang.org/x packages. MPL-2.0's obligation applies only to MPL-licensed files we modify, not to our code. Not accepted: GPL, AGPL, LGPL and other copyleft licenses.

- **Scope.** The rule covers gobook itself and everything compiled or embedded into report binaries: the `nb` runtime, the chart script, the Typst module with its Rust dependencies, and the embedded fonts.
- **Audit.** Every dependency's license is checked before it is added, including transitive dependencies. The Rust crates inside the Typst module are audited as part of the Typst engine milestone (M2).
- **Notebook authors' own dependencies** are their responsibility, not gobook's.
- **Development tools.** Tools used only during development, testing and CI, such as linters, may be under any license, including GPL, as long as they are never linked, embedded or distributed with gobook or report binaries.
- **Approved BSD exceptions.** `golang.org/x/crypto` (Argon2id), `golang.org/x/term` (passphrase prompt) and `golang.org/x/image` (decoding WebP, BMP and TIFF), approved by the project owner.

## Accepted risks and known issues

Some risks are left to the report designer.

| Item | Status |
| --- | --- |
| `ctx.Display` output produced at render time, including from live data, is not run through the HTML and XML allowlist (charts from ctx.Chart are excluded, because their output is escaped by construction) | Accepted risk, for now |
| A cell can display a secret, which then reaches the Markdown output blocks and the rendered report; the leak guard covers exported values only | Accepted risk, for now |
| Each payload is sealed in one piece with AES-256-GCM, so a large embedded dataset must fit in memory while it is decrypted | Accepted risk |
| gobook does not sandbox cells: running a notebook or report runs its code with the user's permissions, and a valid signature identifies the author, not safety | Accepted fact |
| Typst's WebAssembly build must be confirmed to export PNG (for SVG conversion), to resolve no external references in SVG, to ship fonts licensed for embedding, and to accept GIF images | Known issue, resolved in the Typst engine milestone (M2) |

## References

Entries marked † were cited from prior knowledge and not opened while writing this specification.

- Anson, D. (n.d.). *markdownlint-cli2* \[Computer software\]. GitHub. https://github.com/DavidAnson/markdownlint-cli2
- checkmake contributors. (n.d.). *checkmake* \[Computer software\]. GitHub. https://github.com/checkmake/checkmake
- † CommonMark. (n.d.). *CommonMark spec*. https://spec.commonmark.org
- GitHub. (n.d.-a). *Creating and highlighting code blocks*. GitHub Docs. https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks
- GitHub. (n.d.-b). *GitHub Flavored Markdown spec*. https://github.github.com/gfm/
- † Go Authors. (n.d.-a). *Command compile*. https://pkg.go.dev/cmd/compile
- Go Authors. (n.d.-b). *Command go*. https://pkg.go.dev/cmd/go
- Go Authors. (n.d.-c). *Package argon2*. https://pkg.go.dev/golang.org/x/crypto/argon2
- Go Authors. (n.d.-d). *Package crypto*. https://pkg.go.dev/crypto
- Go Authors. (n.d.-e). *Package debug*. https://pkg.go.dev/runtime/debug
- Go Authors. (n.d.-f). *Package embed*. https://pkg.go.dev/embed
- Go Authors. (n.d.-g). *Package gob*. https://pkg.go.dev/encoding/gob
- Go Authors. (n.d.-h). *Package hpke*. https://pkg.go.dev/crypto/hpke
- Go Authors. (n.d.-i). *Package json*. https://pkg.go.dev/encoding/json
- Go Authors. (n.d.-j). *Package maps*. https://pkg.go.dev/maps
- Go Authors. (n.d.-k). *Package mldsa*. https://pkg.go.dev/crypto/mldsa
- Go Authors. (n.d.-l). *Package runtime*. https://pkg.go.dev/runtime
- Go Authors. (n.d.-m). *Package slices*. https://pkg.go.dev/slices
- Go Authors. (n.d.-n). *Package term*. https://pkg.go.dev/golang.org/x/term
- Go Authors. (n.d.-o). *Package webp*. https://pkg.go.dev/golang.org/x/image/webp
- Go Authors. (n.d.-p). *Release history*. https://go.dev/doc/devel/release
- † Go Authors. (n.d.-q). *The Go programming language specification*. https://go.dev/ref/spec
- Go Authors. (n.d.-r). *x/tools/gopls: Ignore line directives* (Issue 55043). GitHub. https://golang.org/issue/55043
- Google. (n.d.). *yamlfmt* \[Computer software\]. GitHub. https://github.com/google/yamlfmt
- † Knuth, D. E. (1984). Literate programming. *The Computer Journal, 27*(2), 97–111.
- NIST PQC Forum. (n.d.). *\[Thread on AES key sizes after the post-quantum transition\]* \[Online forum thread\]. https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/XoCyHLnObuQ
- Patil, V. B. (2026). *typst-go-wasm* \[Computer software\]. GitHub. https://github.com/varunbpatil/typst-go-wasm
- playwright-community. (2026). *playwright-go* (Version 0.6000.0) \[Computer software\]. https://github.com/playwright-community/playwright-go
- spf13. (n.d.). *cobra* \[Computer software\]. https://pkg.go.dev/github.com/spf13/cobra
- typescript-eslint contributors. (n.d.). *typescript-eslint* \[Computer software\]. GitHub. https://github.com/typescript-eslint/typescript-eslint
- Valsorda, F. (n.d.-a). *age* \[Computer software\]. GitHub. https://github.com/FiloSottile/age
- Valsorda, F. (n.d.-b). *Quantum computers are not a threat to 128-bit symmetric keys*. https://words.filippo.io/128-bits/
- wazero authors. (n.d.). *wazero: The zero dependency WebAssembly runtime for Go developers*. https://wazero.io
