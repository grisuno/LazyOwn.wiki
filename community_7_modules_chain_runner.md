# modules: chain_runner

*Community 7 | 90 files | cohesion 0.58*

## Definition

This community groups 90 file(s) rooted at `tests` with dominant language py (cohesion 0.58). Central symbols: `ActionDecision`, `AdaptiveFallbackArbiter`, `AdversarySelector`, `Alternative`, `AptPlaybook`, `AptPlaybookEngine`, `AtomicResolver`, `AtomicSelector`. Core file: [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_runner.py) (49 symbols). Documented purpose: Parsing, printing and replanning support for the ``apt_chain`` CLI.  Keeps ``cli.commands.command_and_control`` thin: argument parsing, step selection, checkpoi.

## Files

### `tests` (44 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_apt_chain_admin.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_apt_chain_admin.py) | py | testing | 30 | yes |
| [`tests/test_apt_chain_integration.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_apt_chain_integration.py) | py | testing | 6 | yes |
| [`tests/test_atomic_headless.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_atomic_headless.py) | py | testing | 8 | yes |
| [`tests/test_atomic_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_atomic_loop.py) | py | testing | 22 | yes |
| [`tests/test_atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_atomic_resolver.py) | py | testing | 9 | yes |

### `modules` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/apt_playbooks.py) | py | utility | 17 | yes |
| [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/atomic_cli.py) | py | utility | 13 | yes |
| [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/atomic_resolver.py) | py | utility | 27 | yes |
| [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/campaign_blacklist.py) | py | utility | 4 | yes |
| [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_approval.py) | py | utility | 18 | yes |

### `modules/selection` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/__init__.py) | py | utility | 0 | yes |
| [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/_phase_categories.py) | py | utility | 1 | yes |
| [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/adversary.py) | py | utility | 6 | yes |
| [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/atomic.py) | py | utility | 2 | yes |
| [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/base.py) | py | utility | 4 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/command_and_control.py) | py | utility | 41 | yes |
| [`cli/commands/lazy_adaptive.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/lazy_adaptive.py) | py | utility | 4 | yes |

### `cli` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py) | py | utility | 29 | yes |

### `core` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/autonomous.py) | py | utility | 3 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/ttp_chain.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/mcp_tools/ttp_chain.py) | py | utility | 1 | yes |

*... and 70 more files in this community.*


## Key Symbols

- `_apply_limit` (function, [`cli/apt_chain_support.py:46`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L46)) `def _apply_limit(args, value)` - Parse one ``--limit`` integer into the args, erroring loudly.
- `_parse_admin_flags` (function, [`cli/apt_chain_support.py:54`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L54)) `def _parse_admin_flags(args, tokens)` - Split admin tokens into positionals, valued flags and plain flags.
- `_token_name_ok` (function, [`cli/apt_chain_support.py:82`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L82)) `def _token_name_ok(name)` - True when a name matches the chain token grammar.
- `ChainArgs` (class, [`cli/apt_chain_support.py:88`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L88)) `class ChainArgs` - Parsed ``apt_chain`` invocation.
- `parse_chain_args` (function, [`cli/apt_chain_support.py:114`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L114)) `def parse_chain_args(line)` - Parse one ``apt_chain`` command line into structured args.
- `_set_value` (function, [`cli/apt_chain_support.py:180`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L180)) `def _set_value(args, flag, value)` - Assign one valued option onto the args struct.
- `_synth_from_playbook` (function, [`cli/apt_chain_support.py:205`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L205)) `def _synth_from_playbook(playbook, target)` - Lower one named APT playbook into a written chain; admin payload.
- `resolve_invocation` (function, [`cli/apt_chain_support.py:234`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L234)) `def resolve_invocation(positionals, target_seed, preset_target, playbook_engine,` - Classify positional tokens into chain, target and playbook override.
- `chain_file_exists` (function, [`cli/apt_chain_support.py:275`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L275)) `def chain_file_exists(name)` - True when chains/<name>.yaml exists, even if disabled.
- `resolve_admin` (function, [`cli/apt_chain_support.py:322`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L322)) `def resolve_admin(args)` - Execute an admin action against the registry and checkpoint store.
- `select_step_ids` (function, [`cli/apt_chain_support.py:457`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L457)) `def select_step_ids(chain, args)` - Resolve --step/--from-step/--to-step into one id set.
- `adversarial_continue` (function, [`cli/apt_chain_support.py:489`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L489)) `def adversarial_continue(chain)` - Return a copy of the chain where every step continues on error.
- `render_result` (function, [`cli/apt_chain_support.py:497`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L497)) `def render_result(result)` - Render one chain result as operator lines (JSON mode prints dict).
- `render_admin` (function, [`cli/apt_chain_support.py:538`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L538)) `def render_admin(payload, action)` - Render an ``apt_chain`` admin payload as severity-tagged operator lines.
- `build_cli_approver` (function, [`cli/apt_chain_support.py:627`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L627)) `def build_cli_approver(printer, input_fn)` - Return an approver baked for interactive operators.
- `approve` (function, [`cli/apt_chain_support.py:635`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L635)) `def approve(step_id, command)`
- `_step_from_alternative` (function, [`cli/apt_chain_support.py:649`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L649)) `def _step_from_alternative(alternative, outcome, target)` - Build one safe replan step from an adaptive fallback alternative.
- `_observed_conditions` (function, [`cli/apt_chain_support.py:666`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L666)) `def _observed_conditions(target)` - Read observed services and credential evidence for one host.
- `build_adaptive_replanner` (function, [`cli/apt_chain_support.py:687`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L687)) `def build_adaptive_replanner()` - Return a replanner driven by ``modules.lazy_fallback``.
- `replan` (function, [`cli/apt_chain_support.py:700`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L700)) `def replan(context)`
- `compose_replanners` (function, [`cli/apt_chain_support.py:725`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L725)) `def compose_replanners(replanners)` - Return one replanner running every non-None replanner in order.
- `composed` (function, [`cli/apt_chain_support.py:738`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L738)) `def composed(context)`
- `build_reactive_replanner` (function, [`cli/apt_chain_support.py:745`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L745)) `def build_reactive_replanner()` - Return a replanner driven by ``modules.reactive_engine``.
- `replan` (function, [`cli/apt_chain_support.py:748`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L748)) `def replan(context)`
- `_decision_command` (function, [`cli/apt_chain_support.py:770`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L770)) `def _decision_command(decision)` - Extract one actionable command from a reactive decision.
- `_step_from_decision` (function, [`cli/apt_chain_support.py:779`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L779)) `def _step_from_decision(command, outcome, executed_count)` - Build one safe replan step from a suggested command.
- `_recent_changes_block` (function, [`cli/apt_chain_support.py:801`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L801)) `def _recent_changes_block(target)` - Recent world changes on the target for one LLM recovery prompt.
- `build_llm_recovery_chain` (function, [`cli/apt_chain_support.py:829`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L829)) `def build_llm_recovery_chain(result, target, task_id)` - Ask the LLM pool for a temporary recovery chain after a failed run.
- `_platform` (function, [`cli/apt_chain_support.py:903`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py#L903)) `def _platform()` - Guess the loop platform from the payload configuration.
- `CommandAndControlCommandSet` (class, [`cli/commands/command_and_control.py:64`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/command_and_control.py#L64)) `class CommandAndControlCommandSet(LazyOwnCommandSet)` - Command & Control phase commands (migrate ``do_*`` here one at a time).

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 255
- Cross-boundary resolved imports (EXTRACTED): 188

## Connections

- [EXTRACTED] depends_on community 7 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/auto_registry.py.
- [EXTRACTED] depends_on community 7 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports skills/lazyown_facts.py.
- [EXTRACTED] depends_on community 7 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 7 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/guardrails/__init__.py.
- [EXTRACTED] depends_on community 7 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 7 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control.py imports modules/atomic_exploit_bridge.py.

## Risks

- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) -> [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) -> [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py) -> [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py) -> [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_family.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) -> [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py) -> [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py) -> [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_family.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) -> [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py) -> [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py) -> [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_family.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)
- [cycle] [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/lazyown_parquet_db.py) -> [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/parquet.py) -> [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/lazyown_parquet_db.py)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/edb.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) -> [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py) be broken with an interface?
- What would break if the most connected file in modules: chain_runner changed?
- Should modules: chain_runner be split, given cohesion 0.58?

## Sources

- [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/apt_chain_support.py)
- [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/command_and_control.py)
- [`cli/commands/lazy_adaptive.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/lazy_adaptive.py)
- [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/autonomous.py)
- [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/apt_playbooks.py)
- [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/atomic_cli.py)
- [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/atomic_resolver.py)
- [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/campaign_blacklist.py)
- [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_approval.py)
- [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_distill.py)
- [`modules/chain_facts.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_facts.py)
- [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_loop.py)
- [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_match.py)
- [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_registry.py)
- [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_runner.py)
- [`modules/chain_state.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_state.py)
- [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_synth.py)
- [`modules/chain_tokens.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/chain_tokens.py)
- [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/failure_verdict.py)
- [`modules/gym_matrix_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/gym_matrix_runner.py)
- *... and 70 more*
