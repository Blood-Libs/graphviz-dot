# Third-Party Notices and Specification References

`graphviz_dot` (`github:Blood-Libs/graphviz-dot`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero `extern service`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. Graphviz DOT Language Specification
- **Reference:** Graphviz — *The DOT Language* (<https://graphviz.org/doc/info/lang.html>)
- **Scope:**
  - Full official BNF grammar (`graph`, `stmt_list`, `stmt`, `attr_stmt`, `attr_list`, `a_list`, `edge_stmt`, `edgeRHS`, `node_stmt`, `node_id`, `port`, `subgraph`, `compass_pt`).
  - All 4 official `ID` lexical categories: alphanumeric identifiers including UTF-8 non-ASCII bytes (`\200-\377`), numerals (`[-]?(.[0-9]+ | [0-9]+(.[0-9]*)?)`), double-quoted strings (`\"`, `\\`, `\<newline>` continuation, `"a" + "b"` concatenation), and HTML-like strings (`<...>` with tag/bracket nesting tracking, HTML comments `<!-- ... -->`, quoted tag attributes, and depth guard `MAX_DEPTH = 64`).
  - C (`/* ... */`), C++ (`// ...`), and start-of-line C-preprocessor (`# ...`) comments, plus case-insensitive keywords (`strict`, `graph`, `digraph`, `node`, `edge`, `subgraph`).
  - Strict edge-operator validation (`->` in `digraph`, `--` in `graph`), subgraph edge endpoints with Cartesian product edge expansion, lexical attribute inheritance (`node [...]`, `edge [...]`, `graph [...]`), `strict` edge deduplication with attribute merging, and cluster (`cluster*`) subgraphs.
  - Official Graphviz gallery examples (`fsm.dot`, `cluster.dot`, and HTML-like record tables) used as conformance test fixtures.

### 2. Graph Algorithms & Output Formats
- **Tarjan's Strongly Connected Components:** R. E. Tarjan, *Depth-first search and linear graph algorithms*, SIAM Journal on Computing, 1(2):146–160, 1972 (implemented iteratively without recursion).
- **Kahn's Topological Sorting:** A. B. Kahn, *Topological sorting of large networks*, Communications of the ACM, 5(11):558–562, 1962.
- **Mermaid Flowchart Syntax:** Mermaid — *Flowchart Syntax* (<https://mermaid.js.org/syntax/flowchart.html>).
- **RFC 8259 JSON:** IETF RFC 8259 (*The JavaScript Object Notation (JSON) Data Interchange Format*), serialized via Blood `std.json.Writer`.

## Trademarks

Graphviz is a project of AT&T Labs Research and the Graphviz contributors (Eclipse Public License 1.0). Mermaid is a project of the Mermaid.js contributors (MIT License). All trademarks belong to their respective owners. This project is an independent clean-room implementation and is not affiliated with or endorsed by those organizations.
