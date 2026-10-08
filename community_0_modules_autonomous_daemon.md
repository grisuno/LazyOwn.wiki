# modules: autonomous_daemon

*Community 0 | 142 files | cohesion 0.65*

## Definition

This community groups 142 file(s) rooted at `modules` with dominant language py (cohesion 0.65). Central symbols: `ACIEngine`, `ACIGoal`, `ACIPlan`, `ACIPlanner`, `ACIReflector`, `AIExploitChainer`, `AIResult`, `AVBlockedMatcher`. Core file: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) (132 symbols). Documented purpose: Automation command set — credential reuse, conditional hooks, operator profiles.  Provides CLI commands for managing the credential reuse engine, conditional ho.

## Files

### `modules` (56 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/ai_exploit_chain.py) | py | utility | 11 | yes |
| [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/ai_fallback.py) | py | utility | 8 | yes |

### `tests` (28 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/tests/integration_autonomous_flow.py) | py | testing | 1 | no |
| [`tests/test_aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/tests/test_aci_planner.py) | py | testing | 95 | yes |

### `skills` (27 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/aci_planner.py) | py | utility | 42 | yes |
| [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) | py | utility | 132 | yes |

### `skills/tests` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/tests/test_autonomous_daemon.py) | py | testing | 88 | yes |
| [`skills/tests/test_facts.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/tests/test_facts.py) | py | testing | 37 | yes |

### `cli/commands` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py) | py | utility | 13 | yes |
| [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py) | py | utility | 21 | yes |

### `contrib/legacy` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyaddon_creator.py) | py | utility | 14 | yes |
| [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyhoneypot.py) | py | utility | 15 | yes |

### `modules/integrations` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/integrations/__init__.py) | py | utility | 0 | yes |
| [`modules/integrations/misp_export.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/integrations/misp_export.py) | py | utility | 38 | yes |

### `core` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/executor.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/executor.py) | py | utility | 6 | yes |
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/logging.py) | py | infrastructure | 12 | yes |

### `lazyc2/blueprints` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/beacon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/blueprints/beacon.py) | py | presentation | 7 | yes |
| [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/blueprints/phishing.py) | py | presentation | 7 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazy_sentinel4.py) | py | utility | 47 | no |

### `lazyc2/extensions` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/short_urls.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/extensions/short_urls.py) | py | infrastructure | 5 | yes |

*... and 122 more files in this community.*


## Key Symbols

- `AutomationCommandSet` (class, [`cli/commands/automation.py:17`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L17)) `class AutomationCommandSet(LazyOwnCommandSet)` - Automation & operator workflow commands.
- `do_cred_reuse` (method, [`cli/commands/automation.py:24`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L24)) `def do_cred_reuse(self, line)` - Analyze captured credentials and suggest spray targets.
- `do_cred_mark_failed` (method, [`cli/commands/automation.py:57`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L57)) `def do_cred_mark_failed(self, line)` - Mark a credential as failed against a host.
- `do_hooks_list` (method, [`cli/commands/automation.py:78`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L78)) `def do_hooks_list(self, line)` - List all conditional hook rules.
- `do_hooks_enable` (method, [`cli/commands/automation.py:101`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L101)) `def do_hooks_enable(self, line)` - Enable or disable a hook rule.
- `do_hooks_add` (method, [`cli/commands/automation.py:129`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L129)) `def do_hooks_add(self, line)` - Add a new conditional hook rule (JSON string).
- `do_hooks_remove` (method, [`cli/commands/automation.py:150`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L150)) `def do_hooks_remove(self, line)` - Remove a hook rule by name.
- `do_hooks_fire` (method, [`cli/commands/automation.py:172`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L172)) `def do_hooks_fire(self, line)` - Manually fire a hook event for testing.
- `do_operators` (method, [`cli/commands/automation.py:202`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L202)) `def do_operators(self, line)` - List all operator profiles.
- `do_operator_create` (method, [`cli/commands/automation.py:229`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L229)) `def do_operator_create(self, line)` - Create a new operator profile.
- `do_operator_load` (method, [`cli/commands/automation.py:264`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L264)) `def do_operator_load(self, line)` - Load effective config for an operator (team baseline + overrides).
- `do_operator_delete` (method, [`cli/commands/automation.py:292`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L292)) `def do_operator_delete(self, line)` - Delete an operator profile.
- `do_hooks` (method, [`cli/commands/automation.py:314`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py#L314)) `def do_hooks(self, line)` - Conditional hooks management — list, enable, disable, add, remove rules.
- `_resolve_manager` (function, [`cli/commands/caldera.py:49`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L49)) `def _resolve_manager()`
- `_resolve_coverage` (function, [`cli/commands/caldera.py:53`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L53)) `def _resolve_coverage()`
- `_resolve_planner` (function, [`cli/commands/caldera.py:59`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L59)) `def _resolve_planner(shell)`
- `CalderaCommandSet` (class, [`cli/commands/caldera.py:66`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L66)) `class CalderaCommandSet(LazyOwnCommandSet)` - Operation lifecycle, TTP coverage, and fact-based planner.
- `_shell` (method, [`cli/commands/caldera.py:72`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L72)) `def _shell(self)`
- `do_op_list` (method, [`cli/commands/caldera.py:80`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L80)) `def do_op_list(self, line)` - List all operations.
- `do_op_create` (method, [`cli/commands/caldera.py:96`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L96)) `def do_op_create(self, line)` - Create a new planned operation.
- `do_op_plan` (method, [`cli/commands/caldera.py:114`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L114)) `def do_op_plan(self, line)` - Populate operation steps from a playbook YAML or via MITRE derive.
- `do_op_start` (method, [`cli/commands/caldera.py:141`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L141)) `def do_op_start(self, line)` - Start (or resume) an operation.
- `do_op_pause` (method, [`cli/commands/caldera.py:166`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L166)) `def do_op_pause(self, line)` - Pause a running operation.
- `do_op_resume` (method, [`cli/commands/caldera.py:183`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L183)) `def do_op_resume(self, line)` - Resume a paused operation.
- `do_op_stop` (method, [`cli/commands/caldera.py:200`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L200)) `def do_op_stop(self, line)` - Stop a running operation.
- `do_op_status` (method, [`cli/commands/caldera.py:217`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L217)) `def do_op_status(self, line)` - Show the status of an operation.
- `do_op_timeline` (method, [`cli/commands/caldera.py:249`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L249)) `def do_op_timeline(self, line)` - Show the event timeline of an operation.
- `do_op_report` (method, [`cli/commands/caldera.py:272`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L272)) `def do_op_report(self, line)` - Generate a full report for an operation.
- `do_ttp_matrix` (method, [`cli/commands/caldera.py:290`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L290)) `def do_ttp_matrix(self, line)` - Render the MITRE ATT&CK coverage matrix across all operations.
- `do_ttp_rebuild` (method, [`cli/commands/caldera.py:299`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py#L299)) `def do_ttp_rebuild(self, line)` - Re-walk the operations directory to refresh the coverage matrix.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 830
- Cross-boundary resolved imports (EXTRACTED): 251

## Connections

- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/logging.py.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/chain_mode.py imports core/logging.py.
- [EXTRACTED] depends_on community 0 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/pwn.py imports modules/autonomous_exploit_engine.py.
- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/recon.py imports modules/intelligence_engine.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/logging.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/enum.py) via `subprocess` (3 hops)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/utils.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_replay.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/pipeline_engine.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/detection_oracle.py) -> [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/detection_feed.py) -> [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/detection_oracle.py)
- [cycle] [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_llm.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)
- [cycle] [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/autonomous_daemon.py)

## Open Questions

- Why do 5 file(s) lack file-level docs (e.g. [`contrib/legacy/lazyssh.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyssh.py))? What purpose do they serve?
- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in modules: autonomous_daemon changed?
- Should modules: autonomous_daemon be split, given cohesion 0.65?

## Sources

- [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/automation.py)
- [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/caldera.py)
- [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/collaboration.py)
- [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/enum.py)
- [`cli/commands/estorides.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/estorides.py)
- [`cli/commands/exploitgym.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/cli/commands/exploitgym.py)
- [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyaddon_creator.py)
- [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyhoneypot.py)
- [`contrib/legacy/lazyopenssh77enum2.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyopenssh77enum2.py)
- [`contrib/legacy/lazysearch_bot.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazysearch_bot.py)
- [`contrib/legacy/lazyssh.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/contrib/legacy/lazyssh.py)
- [`core/executor.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/executor.py)
- [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/logging.py)
- [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/scheduler.py)
- [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/core/security.py)
- [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazy_sentinel4.py)
- [`lazyc2/blueprints/beacon.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/blueprints/beacon.py)
- [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/blueprints/phishing.py)
- [`lazyc2/extensions/short_urls.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/lazyc2/extensions/short_urls.py)
- [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/f0e78f0b33bbc9a192f986ccd01823fae2daa07e/modules/ai_exploit_chain.py)
- *... and 122 more*
