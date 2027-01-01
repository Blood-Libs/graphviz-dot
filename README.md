# `graphviz_dot` — Pure Blood Graphviz DOT Parser, Graph Analyzer & Exporters

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/graphviz-dot/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/graphviz-dot/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/graphviz-dot@v0.1.0 --name graphviz_dot`
> **Docs & Benchmarks:** [blood-libs.github.io/graphviz-dot/](https://blood-libs.github.io/graphviz-dot/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.425 ms | 0.880 ms | **Blood 2.07× faster** |
| WASM32 `Oz` gz | 18.2 KiB | 12.2 KiB | +50% |
| Native ELF / RSS | 181.8 KiB / 1904 KiB | 320.2 KiB / 2428 KiB | -43% ELF |
| LLVM Tests | 27/27 passed (1.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of the official [Graphviz DOT Language Specification](https://graphviz.org/doc/info/lang.html), paired with a flattened graph resolver, deterministic stack-safe graph analysis engine, canonical DOT formatter, Mermaid flowchart converter, and RFC 8259 JSON exporter.

- **100% Pure:** `caps: []`, `0 unsafe`, `0 extern service`, zero OS/disk I/O, zero external dependencies (uses `std` and `std.json` only).
- **Portable:** Runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Complete Official DOT Grammar:** All 4 `ID` kinds (alphanumeric + UTF-8 `\200-\377`, numerals, double-quoted strings with escapes/line continuation/`+` concatenation, and HTML-like `<...>` strings with tag/bracket nesting guards and `<!-- ... -->` comments), C/C++/`#` comments, case-insensitive keywords, ports + all 10 compass points, subgraph edge endpoints, strict `->`/`--` validation, and multi-graph `parse_many`.
- **Resolved Graph & Static Analyzer:** Expands edge chains and subgraph Cartesian products (`{ a b } -> { c d }`), applies lexically scoped `node`/`edge`/`graph` attribute inheritance, deduplicates edges under `strict`, preserves `cluster*` hierarchy, and runs iterative (stack-safe) cycle detection, Kahn topological sort, iterative Tarjan SCC, and BFS reachability/shortest path using deterministic `std.SecureMap`.
- **Canonical DOT, Mermaid & JSON Exporters:** Round-trip AST-equivalent canonical DOT formatter with minimal safe quoting, direct `DotGraph -> Mermaid flowchart` converter (`rankdir`, subgraphs, shapes, labels, `-->`/`-.->`/`==>` styles), and RFC 8259 JSON export via `std.json.Writer`.

## Installation

Add `graphviz_dot` to your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "graphviz_dot"
            source: .Git { url: "https://github.com/Blood-Libs/graphviz-dot.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Parse, Analyze & Export a DOT Graph

```blood
let src: str = """
digraph Pipeline {
  rankdir=LR;
  node [shape=box];
  subgraph cluster_ingest {
    label="Ingest";
    fetch -> parse [label="raw"];
  }
  parse -> { index; validate } -> serve [style=dashed];
}
"""

let ast: graphviz_dot.DotGraph = graphviz_dot.parse(src)?
let g: graphviz_dot.ResolvedGraph = graphviz_dot.ResolvedGraph.from_dot(ast)

assert g.node_count() == 5u64
assert g.edge_count() == 5u64
assert !g.has_cycle()
let order: Option<Vec<str>> = g.topological_sort()
let path: Option<Vec<str>> = g.shortest_path("fetch", "serve")
let sccs: Vec<Vec<str>> = g.strongly_connected_components()
let clusters: Vec<graphviz_dot.ResolvedCluster> = g.clusters()

// Canonical round-trip DOT, Mermaid flowchart, and RFC 8259 JSON
let canonical: str = graphviz_dot.format_dot(ast)
let mermaid: str = graphviz_dot.to_mermaid(ast)
let ast_json: str = graphviz_dot.to_json(ast)
let resolved_json: str = graphviz_dot.resolved_to_json(g)
```

### Multiple Graphs in One File

```blood
let graphs: Vec<graphviz_dot.DotGraph> = graphviz_dot.parse_many("digraph A { a -> b } strict graph B { x -- y }")?
assert graphs.len() == 2u64
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `DotErrorKind`, `DotError { kind, message, line, col, byte_offset }`, `DotError.format`, `MAX_DEPTH = 64`, deterministic `std.SecureMap` (`SipKey`) helpers |
| `ast.blood` | Official DOT AST: `IdKind`, `Id`, `CompassPt`, `Port`, `NodeId`, `Attr`, `AttrTarget`, `Subgraph`, `EdgeEndpoint`, `Stmt`, `DotGraph`, semantic AST equality (`semantic_eq`) |
| `lexer.blood` | Full DOT lexer (`tokenize`, `is_dot_keyword`, `is_valid_dot_ident`, `is_valid_dot_number`), UTF-8 non-ASCII IDs, numerals, quoted strings (`\"`, `\\`, `\<newline>`), HTML `<...>` strings with `<!-- ... -->` & depth guard, C/C++/`#` comments |
| `parser.blood` | Recursive-descent DOT parser (`parse`, `parse_many`, `parse_bytes`), `"a" + "b"` concatenation, ports/compass points, merged `[...][...]` attr lists, strict `->`/`--` checks, subgraph depth guard (`64`) |
| `graph.blood` | `ResolvedGraph.from_dot`, edge-chain & subgraph Cartesian product expansion, lexical attribute inheritance, `strict` edge dedup, clusters, degrees/neighbors/roots/leaves, iterative `has_cycle`/`find_cycle`, deterministic Kahn `topological_sort`, iterative Tarjan `strongly_connected_components`, BFS `reachable_from`/`shortest_path` |
| `format.blood` | `format_dot`, `format_dot_with_indent` (minimal safe quoting + exact lossless escaping), `to_mermaid`, `to_json`, `resolved_to_json` (`std.json.Writer`) |

## Specification Coverage

| Feature | Status | Notes |
|---|---|---|
| Alphanumeric IDs (`[a-zA-Z\200-\377_][a-zA-Z\200-\377_0-9]*`) | Supported | Full UTF-8 non-ASCII identifiers + BOM stripping |
| Numeral IDs (`[-]?(.[0-9]+\|[0-9]+(.[0-9]*)?)`) | Supported | Leading-dot (`.5`, `-.5`) and trailing-dot (`10.`) numerals |
| Double-quoted strings (`"..."`) | Supported | `\"`, `\\`, `\<LF>`/`\<CR><LF>` continuation, `"a" + "b"` concatenation, Graphviz escapes (`\n`, `\l`, `\r`) preserved |
| HTML-like strings (`<...>`) | Supported | Tag & angle-bracket nesting (`MAX_DEPTH = 64`), `<!-- ... -->` comments, quoted attributes with `<`/`>`, void tags (`<br>`, `<hr>`, `<vr>`, `<img>`) |
| Comments (`/* */`, `//`, `#`) | Supported | `#` recognized at start of line (with optional leading horizontal whitespace) |
| Case-insensitive keywords | Supported | `strict`, `graph`, `digraph`, `node`, `edge`, `subgraph` |
| Ports & all 10 compass points | Supported | `:port`, `:compass`, `:port:compass` (`n`, `ne`, `e`, `se`, `s`, `sw`, `w`, `nw`, `c`, `_`) |
| Edge chains & subgraph endpoints | Supported | `a -> b -> { c; d } [attrs]` with Cartesian product expansion in `ResolvedGraph` |
| Strict `->` vs `--` enforcement | Supported | Enforced across top-level graphs and nested subgraphs |
| Multi-graph files (`parse_many`) | Supported | Zero or more graphs per source string |
| Static graph analyzer | Supported | Iterative DFS cycle detection, Kahn toposort, iterative Tarjan SCC, BFS shortest path & reachability |
| Exporters | Supported | Canonical DOT (round-trip), Mermaid `flowchart`, RFC 8259 JSON (`to_json` / `resolved_to_json`) |

## Known Limitations

- **Layout engine out of scope:** `graphviz_dot` parses, analyzes, formats, and exports DOT graphs in pure Blood; it does not compute 2D geometric node/spline coordinates (dot/neato/fdp layout).
- **Strict grammar attributes:** Per the official DOT BNF (`a_list : ID '=' ID ...`), attribute assignments require an explicit `= value`; non-standard Graphviz boolean shorthand attributes without `=` are rejected.
- **Nesting guard:** Subgraph nesting and HTML-like tag/bracket nesting are capped at `MAX_DEPTH = 64` to guarantee bounded execution on untrusted inputs.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `layout-rs` 0.1.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`5991436478143988936`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 87-graphviz-dot Benchmark Workload (Graphviz DOT Lexing, Parsing & AST Traversal)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.425 ms/call | 0.880 ms/call | **Blood 2.07× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1904 KiB | 2428 KiB | -22% |
| **Native ELF binary** (stripped release) | 181.8 KiB | 320.2 KiB | -43% |
| **Release build time** (cold) | 5.0s | 6.2s | 1.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.959 ms/call | 1.275 ms/call | **Blood 1.33× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 62.2 KiB / **22.7 KiB** | 40.0 KiB / 14.2 KiB | +60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 41.9 KiB / **18.2 KiB** | 26.9 KiB / 12.2 KiB | +50% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (1.13s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.07× faster natively** (`0.425 ms` vs `0.880 ms`) and **Blood is 1.33× faster in WASM32** (+50% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -22% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
