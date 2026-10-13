# modules: autonomous_daemon

*Community 2 | 118 files | cohesion 0.53*

## Definition

This community groups 118 file(s) rooted at `modules` with dominant language py (cohesion 0.53). Central symbols: `AIExploitChainer`, `AVBlockedMatcher`, `AbstractReader`, `AbstractSelector`, `AbstractSignalMatcher`, `ActionCategory`, `Anchor`, `ApprovalDecision`. Core file: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) (148 symbols). Documented purpose: Caldera-style command set — operation lifecycle, TTP coverage, and planner.  Wires the new ``modules/operation``, ``modules/planner``, and ``modules/ttp_coverag.

## Files

### `modules` (39 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/ai_exploit_chain.py) | py | utility | 11 | yes |
| [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/apt_playbooks.py) | py | utility | 15 | yes |
| [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/asset_graph.py) | py | utility | 17 | yes |

### `tests` (34 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/tests/integration_autonomous_flow.py) | py | testing | 1 | no |
| [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/tests/test_autonomous_ops.py) | py | testing | 17 | yes |

### `skills` (21 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) | py | utility | 148 | yes |
| [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_replay.py) | py | utility | 19 | yes |

### `skills/tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/tests/test_autonomous_daemon.py) | py | testing | 88 | yes |
| [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/tests/test_harness_e2e.py) | py | testing | 10 | yes |

### `cli/commands` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py) | py | utility | 21 | yes |
| [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py) | py | utility | 8 | yes |

### `cli` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/graph_advisor.py) | py | utility | 52 | yes |
| [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/ops_commands.py) | py | utility | 53 | yes |

### `contrib/legacy` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/lazypwn.py) | py | utility | 15 | no |
| [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/lazyvsftp.py) | py | utility | 3 | no |

### `modules/integrations` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/integrations/__init__.py) | py | utility | 0 | yes |
| [`modules/integrations/misp_export.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/integrations/misp_export.py) | py | utility | 38 | yes |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/lazygui/__init__.py) | py | utility | 0 | yes |
| [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/lazygui/version.py) | py | utility | 0 | yes |

### `scripts` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/lazy_opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/scripts/lazy_opencode_config.py) | py | infrastructure | 6 | yes |

*... and 98 more files in this community.*


## Key Symbols

- `_resolve_manager` (function, [`cli/commands/caldera.py:49`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L49)) `def _resolve_manager()`
- `_resolve_coverage` (function, [`cli/commands/caldera.py:53`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L53)) `def _resolve_coverage()`
- `_resolve_planner` (function, [`cli/commands/caldera.py:59`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L59)) `def _resolve_planner(shell)`
- `CalderaCommandSet` (class, [`cli/commands/caldera.py:66`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L66)) `class CalderaCommandSet(LazyOwnCommandSet)` - Operation lifecycle, TTP coverage, and fact-based planner.
- `_shell` (method, [`cli/commands/caldera.py:72`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L72)) `def _shell(self)`
- `do_op_list` (method, [`cli/commands/caldera.py:80`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L80)) `def do_op_list(self, line)` - List all operations.
- `do_op_create` (method, [`cli/commands/caldera.py:96`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L96)) `def do_op_create(self, line)` - Create a new planned operation.
- `do_op_plan` (method, [`cli/commands/caldera.py:114`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L114)) `def do_op_plan(self, line)` - Populate operation steps from a playbook YAML or via MITRE derive.
- `do_op_start` (method, [`cli/commands/caldera.py:141`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L141)) `def do_op_start(self, line)` - Start (or resume) an operation.
- `do_op_pause` (method, [`cli/commands/caldera.py:166`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L166)) `def do_op_pause(self, line)` - Pause a running operation.
- `do_op_resume` (method, [`cli/commands/caldera.py:183`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L183)) `def do_op_resume(self, line)` - Resume a paused operation.
- `do_op_stop` (method, [`cli/commands/caldera.py:200`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L200)) `def do_op_stop(self, line)` - Stop a running operation.
- `do_op_status` (method, [`cli/commands/caldera.py:217`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L217)) `def do_op_status(self, line)` - Show the status of an operation.
- `do_op_timeline` (method, [`cli/commands/caldera.py:249`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L249)) `def do_op_timeline(self, line)` - Show the event timeline of an operation.
- `do_op_report` (method, [`cli/commands/caldera.py:272`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L272)) `def do_op_report(self, line)` - Generate a full report for an operation.
- `do_ttp_matrix` (method, [`cli/commands/caldera.py:290`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L290)) `def do_ttp_matrix(self, line)` - Render the MITRE ATT&CK coverage matrix across all operations.
- `do_ttp_rebuild` (method, [`cli/commands/caldera.py:299`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L299)) `def do_ttp_rebuild(self, line)` - Re-walk the operations directory to refresh the coverage matrix.
- `do_ttp_show` (method, [`cli/commands/caldera.py:309`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L309)) `def do_ttp_show(self, line)` - Show details for a single MITRE technique.
- `do_plan` (method, [`cli/commands/caldera.py:336`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L336)) `def do_plan(self, line)` - Pick the next best technique to run for a target.
- `do_plan_detail` (method, [`cli/commands/caldera.py:364`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L364)) `def do_plan_detail(self, line)` - Show the full ranked plan (all candidates) for a target.
- `do_plan_apply` (method, [`cli/commands/caldera.py:391`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py#L391)) `def do_plan_apply(self, line)` - Run the planner, then auto-create and start an operation.
- `DaemonControlCommandSet` (class, [`cli/commands/daemon_ctl.py:17`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L17)) `class DaemonControlCommandSet(LazyOwnCommandSet)` - Autonomous daemon control commands.
- `do_daemon_mode` (method, [`cli/commands/daemon_ctl.py:24`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L24)) `def do_daemon_mode(self, line)` - Switch the autonomous daemon between auto, approval and paused modes.
- `do_daemon_pause` (method, [`cli/commands/daemon_ctl.py:63`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L63)) `def do_daemon_pause(self, line)` - Pause the autonomous daemon before its next step.
- `do_daemon_resume` (method, [`cli/commands/daemon_ctl.py:82`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L82)) `def do_daemon_resume(self, line)` - Resume the autonomous daemon (switch mode to auto).
- `do_daemon_veto` (method, [`cli/commands/daemon_ctl.py:97`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L97)) `def do_daemon_veto(self, line)` - Add or clear vetoed command first-tokens for the autonomous daemon.
- `do_daemon_focus` (method, [`cli/commands/daemon_ctl.py:141`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L141)) `def do_daemon_focus(self, line)` - Restrict the autonomous daemon to a set of focus targets.
- `do_daemon_approve` (method, [`cli/commands/daemon_ctl.py:175`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L175)) `def do_daemon_approve(self, line)` - Approve or veto the daemon's currently-pending action.
- `do_gatecheck` (method, [`cli/commands/daemon_ctl.py:224`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py#L224)) `def do_gatecheck(self, line)` - Dry-run the safety gate against one command line.
- `EnumCommandSet` (class, [`cli/commands/enum.py:31`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py#L31)) `class EnumCommandSet(LazyOwnCommandSet)` - Enumeration phase commands.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 709
- Cross-boundary resolved imports (EXTRACTED): 360

## Connections

- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/killchain.py.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 10 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/database.py imports skills/autonomous_daemon.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/exploit_migrated.py imports modules/exploit_recommender.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/help_ui.py imports cli/ops_commands.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py) via `subprocess` (3 hops)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/pipeline_engine.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/detection_oracle.py) -> [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/detection_feed.py) -> [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/detection_oracle.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_llm.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/autonomous_daemon.py)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/lazypwn.py))? What purpose do they serve?
- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in modules: autonomous_daemon changed?
- Should modules: autonomous_daemon be split, given cohesion 0.53?

## Sources

- [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/caldera.py)
- [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/daemon_ctl.py)
- [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/enum.py)
- [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/pwn.py)
- [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/session_ops.py)
- [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/graph_advisor.py)
- [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/ops_commands.py)
- [`cli/recommendation.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/recommendation.py)
- [`cli/recommendation_signals.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/recommendation_signals.py)
- [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/lazypwn.py)
- [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/lazyvsftp.py)
- [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/contrib/legacy/sql.py)
- [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/lazygui/__init__.py)
- [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/lazygui/version.py)
- [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/ai_exploit_chain.py)
- [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/apt_playbooks.py)
- [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/asset_graph.py)
- [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/atomic_enricher.py)
- [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/auto_pivot.py)
- [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/autonomous_exploit_engine.py)
- *... and 98 more*
