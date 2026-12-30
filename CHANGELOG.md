# Changelog

All notable changes to `graphviz_dot` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Error & Determinism Foundation (`error.blood`):**
  - Structured `DotError { kind, message, line, col, byte_offset }` with 12 diagnostic categories (`DotErrorKind`), 1-based UTF-8 line/column tracking, human-readable `DotError.format()`, `MAX_DEPTH = 64` guard, and pure deterministic `std.SecureMap` (`SipKey`) constructors.
- **Official Graphviz DOT AST (`ast.blood`):**
  - Complete AST covering `IdKind` (`Ident`, `Number`, `Quoted`, `Html`), `Id`, `CompassPt` (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`, `C`, `Underscore`), `Port`, `NodeId`, `Attr`, `AttrTarget`, `Subgraph`, `EdgeEndpoint`, `Stmt`, `DotGraph`, and DOT semantic equality (`DotGraph.semantic_eq`).
- **Complete DOT Lexer (`lexer.blood`):**
  - Supports all 4 official `ID` kinds including UTF-8 non-ASCII bytes (`\200-\377`), numerals, double-quoted strings (`\"`, `\\`, `\<newline>` line continuation), and HTML-like `<...>` strings with tag/angle-bracket nesting depth guards (`MAX_DEPTH = 64`), `<!-- ... -->` comments, and quoted tag attributes.
  - Supports C (`/* ... */`), C++ (`// ...`), and start-of-line `# ...` preprocessor comments, UTF-8 BOM stripping, case-insensitive keywords, and all DOT operators/punctuation.
- **DOT Parser (`parser.blood`):**
  - `parse`, `parse_many`, and `parse_bytes` supporting `"a" + "b"` string concatenation, ports & compass points, merged `[...][...]` attribute lists with optional `,`/`;` separators, edge chains, subgraph edge endpoints, strict `->` vs `--` validation, and `MAX_DEPTH = 64` subgraph nesting guard.
- **Resolved Graph Model & Static Analyzer (`graph.blood`):**
  - `ResolvedGraph.from_dot` expanding edge chains and subgraph Cartesian products (`{ a b } -> { c d }`), resolving lexically scoped `node`/`edge`/`graph` default attributes, deduplicating edges under `strict`, and extracting cluster (`cluster*`) metadata and hierarchy.
  - Deterministic, stack-safe iterative graph algorithms: `node_count`, `edge_count`, `in_degree`, `out_degree`, `neighbors`, `predecessors`, `roots`, `leaves`, `clusters`, `has_cycle`, `find_cycle`, Kahn `topological_sort`, iterative Tarjan `strongly_connected_components`, BFS `reachable_from`, and `shortest_path`.
- **Exporters (`format.blood`):**
  - Canonical DOT formatter (`format_dot`, `format_dot_with_indent`) with minimal safe quoting, HTML preservation, lossless escaping, and AST-equivalent idempotent round-trip.
  - Direct Mermaid flowchart exporter (`to_mermaid`) preserving `rankdir`, subgraphs, node shapes/labels, edge styles (`-->`, `-.->`, `==>`, `---`, `-.-`, `===`, `~~~`, `<-->`), and safe keyword/collision sanitization.
  - RFC 8259 JSON exporters (`to_json`, `resolved_to_json`) built with `std.json.Writer`.
- **Verification Suite:** 27 Blood tests covering Graphviz gallery graphs (`fsm.dot`, `cluster.dot`, HTML record tables), all lexical/parser rules, all analyzer algorithms (including 400-node iterative stack-safety tests), round-trip formatting, Mermaid/JSON export, and `std.Tape` property & fuzz suites.
