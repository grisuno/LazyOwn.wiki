# scripts: top_tier_check

*Community 28 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `scripts` with dominant language py (cohesion 1.00). Central symbols: `canonical_command_count`, `check_doc_counts`, `check_release_inputs`, `check_tracked_secrets`, `check_versions`, `count_addons`, `count_cli_commands`, `count_mcp_tools`. Core file: [`scripts/top_tier_check.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py) (10 symbols). Documented purpose: Sync documentation numbers with the live codebase — single source of truth.  Counts are measured from the code itself and rewritten into the docs so the README,.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/sync_doc_stats.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py) | py | utility | 7 | yes |
| [`scripts/top_tier_check.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py) | py | utility | 10 | yes |

## Key Symbols

- `canonical_command_count` (function, [`scripts/sync_doc_stats.py:108`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L108)) `def canonical_command_count(root)` - Read the canonical command count from the committed command index.
- `project_version` (function, [`scripts/sync_doc_stats.py:121`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L121)) `def project_version(root)` - Read the package version from pyproject.toml, ``0.0.0`` when absent.
- `generated_mcp_tool_count` (function, [`scripts/sync_doc_stats.py:130`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L130)) `def generated_mcp_tool_count(root)` - Count generated ``lazyown_*`` MCP tool entries from their AST.
- `measure_stats` (function, [`scripts/sync_doc_stats.py:164`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L164)) `def measure_stats(root)` - Measure every published count from the live tree.
- `render` (function, [`scripts/sync_doc_stats.py:197`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L197)) `def render(template, stats)` - Format one replacement template with the measured stats.
- `sync` (function, [`scripts/sync_doc_stats.py:202`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L202)) `def sync(check, stats, root)` - Apply or verify every replacement; return the list of stale spots.
- `main` (function, [`scripts/sync_doc_stats.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py#L226)) `def main()` - CLI entry point.
- `fail` (function, [`scripts/top_tier_check.py:25`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L25)) `def fail(message)`
- `ok` (function, [`scripts/top_tier_check.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L30)) `def ok(message)`
- `count_cli_commands` (function, [`scripts/top_tier_check.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L34)) `def count_cli_commands()` - Count canonical CLI commands from the committed command index.
- `count_mcp_tools` (function, [`scripts/top_tier_check.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L44)) `def count_mcp_tools()` - Count every advertised MCP tool (curated, registry and generated).
- `count_addons` (function, [`scripts/top_tier_check.py:54`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L54)) `def count_addons()`
- `check_versions` (function, [`scripts/top_tier_check.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L58)) `def check_versions()`
- `check_doc_counts` (function, [`scripts/top_tier_check.py:76`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L76)) `def check_doc_counts(commands, mcp, addons)`
- `check_tracked_secrets` (function, [`scripts/top_tier_check.py:87`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L87)) `def check_tracked_secrets()`
- `check_release_inputs` (function, [`scripts/top_tier_check.py:114`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L114)) `def check_release_inputs()`
- `main` (function, [`scripts/top_tier_check.py:122`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py#L122)) `def main()`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 2
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in scripts: top_tier_check changed?
- Should scripts: top_tier_check be split, given cohesion 1.00?

## Sources

- [`scripts/sync_doc_stats.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py)
- [`scripts/top_tier_check.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py)
