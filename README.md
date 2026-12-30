# `graphviz_dot` — Pure Blood Graphviz DOT Parser, Graph Analyzer & Exporters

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
