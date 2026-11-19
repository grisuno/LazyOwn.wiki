# modules: world_model

*Community 7 | 84 files | cohesion 0.42*

## Definition

This community groups 84 file(s) rooted at `tests` with dominant language py (cohesion 0.42). Central symbols: `AddonCatalog`, `AddonEntry`, `AdvancePhaseSingleWriterSpec`, `BinaryAttacker`, `BinaryFinder`, `BuildReconPlanContractSpec`, `CVEMapper`, `CalderaCommandSet`. Core file: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) (70 symbols). Documented purpose: Command chain registry: explicit prerequisites and dynamic next steps.  The chain answers two questions for both the human operator and the AI:  1. ``prev(cmd)`.

## Files

### `tests` (22 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_command_chain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_command_chain.py) | py | testing | 21 | yes |
| [`tests/test_daemon_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_daemon_loop.py) | py | testing | 30 | yes |

### `modules` (20 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/compliance.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/compliance.py) | py | utility | 26 | yes |
| [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/dashboard_engine.py) | py | utility | 16 | yes |

### `cli` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py) | py | utility | 22 | yes |
| [`cli/dashboard_layout.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/dashboard_layout.py) | py | presentation | 3 | yes |

### `skills/mcp_tools` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/command_next.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/mcp_tools/command_next.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/command_prev.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/mcp_tools/command_prev.py) | py | utility | 1 | yes |

### `skills/hermes-lazyown` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/hermes-lazyown/claudemd_rules.py) | py | business_logic | 14 | yes |
| [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/hermes-lazyown/config_bridge.py) | py | infrastructure | 16 | yes |

### `modules/integrations` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/integrations/__init__.py) | py | utility | 0 | yes |
| [`modules/integrations/misp_export.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/integrations/misp_export.py) | py | utility | 39 | yes |

### `cli/commands` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py) | py | utility | 21 | yes |
| [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/orchestration.py) | py | utility | 15 | yes |

### `contrib/legacy` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/lazypwn.py) | py | utility | 15 | no |
| [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/lazyvsftp.py) | py | utility | 3 | no |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazygui/__init__.py) | py | utility | 0 | yes |
| [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazygui/version.py) | py | utility | 0 | yes |

### `modules/loop` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/planner_bridge.py) | py | utility | 4 | yes |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/sinks/world_model.py) | py | business_logic | 1 | yes |

*... and 64 more files in this community.*


## Key Symbols

- `ChainConfig` (class, [`cli/command_chain.py:123`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L123)) `class ChainConfig` - Centralised constants for the command chain module.
- `NextStep` (class, [`cli/command_chain.py:132`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L132)) `class NextStep` - A single recommended next command, with provenance for the operator.
- `to_dict` (method, [`cli/command_chain.py:139`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L139)) `def to_dict(self)` - Return a JSON-friendly representation of the step.
- `_normalise` (function, [`cli/command_chain.py:145`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L145)) `def _normalise(name)` - Strip an optional ``do_`` prefix and lowercase the verb.
- `PrerequisiteRegistry` (class, [`cli/command_chain.py:156`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L156)) `class PrerequisiteRegistry` - Static prev-map registry. One reason to change: the prerequisite table.
- `__init__` (method, [`cli/command_chain.py:159`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L159)) `def __init__(self, config)` - Store the configuration that owns the prerequisite table.
- `prerequisites` (method, [`cli/command_chain.py:164`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L164)) `def prerequisites(self, cmd)` - Return the ordered list of prerequisite commands for ``cmd``.
- `StaticNextRegistry` (class, [`cli/command_chain.py:171`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L171)) `class StaticNextRegistry` - Wrapper over the legacy ``_KILL_CHAIN_NEXT`` map (shared source).
- `next_for` (method, [`cli/command_chain.py:174`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L174)) `def next_for(self, cmd)` - Return the deterministic kill-chain successors of ``cmd``.
- `phase_priority` (method, [`cli/command_chain.py:180`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L180)) `def phase_priority(self, phase)` - Return the phase-priority verbs used as a fallback.
- `ServiceNextResolver` (class, [`cli/command_chain.py:187`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L187)) `class ServiceNextResolver` - Map nmap-discovered services to follow-up verbs.
- `__init__` (method, [`cli/command_chain.py:190`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L190)) `def __init__(self, config)` - Store the configuration providing the service follow-up table.
- `followups` (method, [`cli/command_chain.py:195`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L195)) `def followups(self, services)` - Return ``(verb, reason)`` pairs for every triggered follow-up.
- `DynamicNextResolver` (class, [`cli/command_chain.py:213`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L213)) `class DynamicNextResolver` - Compose static, service, and exploration signals into an ordered list.
- `__init__` (method, [`cli/command_chain.py:216`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L216)) `def __init__(self, config, static_registry, service_resolver, exploration_engine` - Wire collaborators together. All arguments are injectable for tests.
- `resolve` (method, [`cli/command_chain.py:230`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L230)) `def resolve(self, cmd, params, target, phase, limit)` - Return the ordered, de-duplicated next-step recommendations.
- `_ensure_engine` (method, [`cli/command_chain.py:302`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L302)) `def _ensure_engine(self, params)`
- `_append` (method, [`cli/command_chain.py:312`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L312)) `def _append(steps, seen, name, source, reason, history)`
- `CommandChain` (class, [`cli/command_chain.py:329`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L329)) `class CommandChain` - Facade exposing prev + next to CLI, MCP, and future TUI widgets.
- `__init__` (method, [`cli/command_chain.py:332`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L332)) `def __init__(self, config, prerequisites, next_resolver)` - Wire collaborators together using the supplied configuration.
- `prev` (method, [`cli/command_chain.py:344`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L344)) `def prev(self, cmd)` - Return the ordered prerequisite commands for ``cmd``.
- `next` (method, [`cli/command_chain.py:349`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py#L349)) `def next(self, cmd, params, target, phase, limit)` - Return ordered next-step recommendations. See :meth:`DynamicNextResolver.resolve`.
- `_resolve_manager` (function, [`cli/commands/caldera.py:49`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L49)) `def _resolve_manager()`
- `_resolve_coverage` (function, [`cli/commands/caldera.py:53`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L53)) `def _resolve_coverage()`
- `_resolve_planner` (function, [`cli/commands/caldera.py:59`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L59)) `def _resolve_planner(shell)`
- `CalderaCommandSet` (class, [`cli/commands/caldera.py:66`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L66)) `class CalderaCommandSet(LazyOwnCommandSet)` - Operation lifecycle, TTP coverage, and fact-based planner.
- `_shell` (method, [`cli/commands/caldera.py:72`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L72)) `def _shell(self)`
- `do_op_list` (method, [`cli/commands/caldera.py:80`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L80)) `def do_op_list(self, line)` - List all operations.
- `do_op_create` (method, [`cli/commands/caldera.py:96`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L96)) `def do_op_create(self, line)` - Create a new planned operation.
- `do_op_plan` (method, [`cli/commands/caldera.py:114`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py#L114)) `def do_op_plan(self, line)` - Populate operation steps from a playbook YAML or via MITRE derive.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 204
- Cross-boundary resolved imports (EXTRACTED): 324

## Connections

- [EXTRACTED] depends_on community 7 <-> 8 (strength 0.9): Extracted import edge crosses communities: cli/command_chain.py imports cli/reactive_hints.py.
- [EXTRACTED] depends_on community 11 <-> 7 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/killchain.py.
- [EXTRACTED] depends_on community 7 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.

## Risks

- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/hardening.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/credential_vault.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/cli_auth.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/engagement_hooks.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/hardening.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/cli_auth.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [dataflow UNCHECKED_ALLOC] [`cli/lazynmap_post.py:243`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/lazynmap_post.py#L243) `_emit_event` `fd`: Result of allocator stored in `fd` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`modules/estorides_importer.py:811`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/estorides_importer.py#L811) `_import_to_scope` `cfg`: Result of allocator stored in `cfg` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`modules/estorides_importer.py:863`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/estorides_importer.py#L863) `get_combined_surface` `cfg`: Result of allocator stored in `cfg` is never checked against NULL.

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/lazypwn.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/hardening.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/credential_vault.py) be broken with an interface?
- What would break if the most connected file in modules: world_model changed?
- Should modules: world_model be split, given cohesion 0.42?

## Sources

- [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_chain.py)
- [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/caldera.py)
- [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/orchestration.py)
- [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/pwn.py)
- [`cli/dashboard_layout.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/dashboard_layout.py)
- [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/dashboard_tui.py)
- [`cli/exploration.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/exploration.py)
- [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/killchain.py)
- [`cli/lazynmap_post.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/lazynmap_post.py)
- [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/ops_commands.py)
- [`cli/reasoning_stream.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/reasoning_stream.py)
- [`cli/recommendation.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/recommendation.py)
- [`cli/recommendation_signals.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/recommendation_signals.py)
- [`cli/recon_plan.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/recon_plan.py)
- [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/lazypwn.py)
- [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/lazyvsftp.py)
- [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/contrib/legacy/sql.py)
- [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazygui/__init__.py)
- [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazygui/version.py)
- [`modules/compliance.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/compliance.py)
- *... and 64 more*
