# Audit Report

*Project: LazyOwn | 2026-12-21 | offline, deterministic*

## Confidence Trail

Every edge is tagged. Extracted means parsed from source; inferred means derived heuristically; ambiguous is reported, never hidden.

| Confidence | Count | Meaning |
|------------|-------|---------|
| EXTRACTED | 9118 | Resolved import edges parsed from source |
| EXTRACTED | 20273 | Raw import statements (may include externals) |
| INFERRED | 5 | Surprising cross-community bridges |
| AMBIGUOUS | 0 | No uncertain edges are emitted by the static scanner |

## Coverage

- Files: 2260, communities: 32
- File doc coverage: 2086/2260
- Orphans (no docs at any level): 128
- Layers detected: 6
- Security findings: 0
- Large files (>256KB, maybe generated): 6 (mcp_generated_tools.py, 3d-force-graph-1.73.4.min.js, html2pdf.bundle.min.js, vis-network-9.1.2.min.js, vis-network.min.js)

## Limits

- Python uses the ast module; all other languages use regex parsers.
- No dataflow or runtime tracing; taint follows the import graph only.
- Symbol docs come from adjacent comments; missing docs are listed, not invented.
- Centrality scores count every scanned file equally, including checked-in build artifacts; verify large files before refactoring.

## Token Benchmark

- Wiki index plus community pages estimate: ~1259801 tokens (chars/4).
- Full re-read of every source file would cost strictly more on any non-trivial project; this wiki is the cheaper entry point.
- Generation cost: $0, offline, no network calls.

## Reproduce

```
readmenator . --rebuild
readmenator . wiki
```
