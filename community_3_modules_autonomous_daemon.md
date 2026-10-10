# modules: autonomous_daemon

*Community 3 | 71 files | cohesion 0.47*

## Definition

This community groups 71 file(s) rooted at `modules` with dominant language py (cohesion 0.47). Central symbols: `ADCSCertipyWrapper`, `Anchor`, `AssetGraph`, `AssetNode`, `BinaryAttacker`, `BinaryFinder`, `BridgeFallbackResolver`, `BridgeSelector`. Core file: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) (148 symbols). Documented purpose: Caldera-style command set — operation lifecycle, TTP coverage, and planner.  Wires the new ``modules/operation``, ``modules/planner``, and ``modules/ttp_coverag.

## Files

### `modules` (30 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/__init__.py) | py | utility | 0 | no |
| [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/adcs_attacks.py) | py | utility | 14 | yes |
| [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/asset_graph.py) | py | utility | 17 | yes |

### `tests` (22 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/conftest.py) | py | testing | 1 | yes |
| [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_autonomous_ops.py) | py | testing | 17 | yes |
| [`tests/test_autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_autonomous_replay.py) | py | testing | 18 | yes |

### `cli/commands` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py) | py | utility | 21 | yes |
| [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py) | py | data_access | 16 | yes |
| [`cli/commands/estorides.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/estorides.py) | py | utility | 9 | yes |

### `contrib/legacy` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyaddon_creator.py) | py | utility | 14 | yes |
| [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazypwn.py) | py | utility | 15 | no |

### `skills` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) | py | utility | 148 | yes |
| [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) | py | utility | 19 | yes |

### `cli` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/killchain.py) | py | utility | 4 | yes |
| [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/ops_commands.py) | py | utility | 53 | yes |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazygui/__init__.py) | py | utility | 0 | yes |
| [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazygui/version.py) | py | utility | 0 | yes |

### `modules/integrations` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/integrations/nuclei_bridge.py) | py | utility | 29 | yes |
| [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/integrations/nuclei_parser.py) | py | utility | 17 | yes |

### `skills/tests` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/tests/test_autonomous_daemon.py) | py | testing | 88 | yes |

*... and 51 more files in this community.*


## Key Symbols

- `_resolve_manager` (function, [`cli/commands/caldera.py:49`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L49)) `def _resolve_manager()`
- `_resolve_coverage` (function, [`cli/commands/caldera.py:53`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L53)) `def _resolve_coverage()`
- `_resolve_planner` (function, [`cli/commands/caldera.py:59`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L59)) `def _resolve_planner(shell)`
- `CalderaCommandSet` (class, [`cli/commands/caldera.py:66`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L66)) `class CalderaCommandSet(LazyOwnCommandSet)` - Operation lifecycle, TTP coverage, and fact-based planner.
- `_shell` (method, [`cli/commands/caldera.py:72`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L72)) `def _shell(self)`
- `do_op_list` (method, [`cli/commands/caldera.py:80`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L80)) `def do_op_list(self, line)` - List all operations.
- `do_op_create` (method, [`cli/commands/caldera.py:96`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L96)) `def do_op_create(self, line)` - Create a new planned operation.
- `do_op_plan` (method, [`cli/commands/caldera.py:114`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L114)) `def do_op_plan(self, line)` - Populate operation steps from a playbook YAML or via MITRE derive.
- `do_op_start` (method, [`cli/commands/caldera.py:141`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L141)) `def do_op_start(self, line)` - Start (or resume) an operation.
- `do_op_pause` (method, [`cli/commands/caldera.py:166`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L166)) `def do_op_pause(self, line)` - Pause a running operation.
- `do_op_resume` (method, [`cli/commands/caldera.py:183`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L183)) `def do_op_resume(self, line)` - Resume a paused operation.
- `do_op_stop` (method, [`cli/commands/caldera.py:200`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L200)) `def do_op_stop(self, line)` - Stop a running operation.
- `do_op_status` (method, [`cli/commands/caldera.py:217`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L217)) `def do_op_status(self, line)` - Show the status of an operation.
- `do_op_timeline` (method, [`cli/commands/caldera.py:249`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L249)) `def do_op_timeline(self, line)` - Show the event timeline of an operation.
- `do_op_report` (method, [`cli/commands/caldera.py:272`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L272)) `def do_op_report(self, line)` - Generate a full report for an operation.
- `do_ttp_matrix` (method, [`cli/commands/caldera.py:290`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L290)) `def do_ttp_matrix(self, line)` - Render the MITRE ATT&CK coverage matrix across all operations.
- `do_ttp_rebuild` (method, [`cli/commands/caldera.py:299`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L299)) `def do_ttp_rebuild(self, line)` - Re-walk the operations directory to refresh the coverage matrix.
- `do_ttp_show` (method, [`cli/commands/caldera.py:309`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L309)) `def do_ttp_show(self, line)` - Show details for a single MITRE technique.
- `do_plan` (method, [`cli/commands/caldera.py:336`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L336)) `def do_plan(self, line)` - Pick the next best technique to run for a target.
- `do_plan_detail` (method, [`cli/commands/caldera.py:364`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L364)) `def do_plan_detail(self, line)` - Show the full ranked plan (all candidates) for a target.
- `do_plan_apply` (method, [`cli/commands/caldera.py:391`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py#L391)) `def do_plan_apply(self, line)` - Run the planner, then auto-create and start an operation.
- `DatabaseCommandSet` (class, [`cli/commands/database.py:27`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L27)) `class DatabaseCommandSet(LazyOwnCommandSet)` - Database commands for campaign state management.
- `_get_db` (method, [`cli/commands/database.py:33`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L33)) `def _get_db(self)`
- `_active_workspace` (method, [`cli/commands/database.py:41`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L41)) `def _active_workspace(self)`
- `do_db_init` (method, [`cli/commands/database.py:58`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L58)) `def do_db_init(self, line)` - Initialize the database (creates schema if not exists).
- `do_db_workspace` (method, [`cli/commands/database.py:76`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L76)) `def do_db_workspace(self, line)` - Manage workspaces (list, create, switch, delete).
- `do_db_hosts` (method, [`cli/commands/database.py:125`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L125)) `def do_db_hosts(self, line)` - List or add hosts in the active workspace.
- `do_db_services` (method, [`cli/commands/database.py:186`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L186)) `def do_db_services(self, line)` - List all services in the active workspace.
- `do_db_vulns` (method, [`cli/commands/database.py:214`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L214)) `def do_db_vulns(self, line)` - List or add vulnerabilities.
- `do_retest` (method, [`cli/commands/database.py:268`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py#L268)) `def do_retest(self, line)` - Re-verify a finding in an isolated session (ARTEX retester).

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 256
- Cross-boundary resolved imports (EXTRACTED): 273

## Connections

- [EXTRACTED] depends_on community 5 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/killchain.py.
- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 3 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports modules/ttp_coverage.py.

## Risks

- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/pipeline_engine.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py)
- [dataflow UNCHECKED_ALLOC] [`modules/estorides_importer.py:694`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/estorides_importer.py#L694) `_import_to_scope` `cfg`: Result of allocator stored in `cfg` is never checked against NULL.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazypwn.py))? What purpose do they serve?
- Can the cycle [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_replay.py) be broken with an interface?
- What would break if the most connected file in modules: autonomous_daemon changed?
- Should modules: autonomous_daemon be split, given cohesion 0.47?

## Sources

- [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/caldera.py)
- [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/database.py)
- [`cli/commands/estorides.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/estorides.py)
- [`cli/commands/exploit_migrated.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/exploit_migrated.py)
- [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/pwn.py)
- [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/killchain.py)
- [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/ops_commands.py)
- [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyaddon_creator.py)
- [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazypwn.py)
- [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyvsftp.py)
- [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/sql.py)
- [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazygui/__init__.py)
- [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazygui/version.py)
- [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/__init__.py)
- [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/adcs_attacks.py)
- [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/asset_graph.py)
- [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/dashboard_engine.py)
- [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/db.py)
- [`modules/engage_summary.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/engage_summary.py)
- [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/enrich.py)
- *... and 51 more*
