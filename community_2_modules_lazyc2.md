# modules: lazyc2

*Community 2 | 142 files | cohesion 0.47*

## Definition

This community groups 142 file(s) rooted at `tests` with dominant language py (cohesion 0.47). Central symbols: `AESKeyManager`, `ActionCategory`, `AddonUpdateResult`, `ApprovalDecision`, `ApprovalGate`, `ApprovalOutcome`, `ApprovalRequest`, `AutoRecommender`. Core file: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2.py) (325 symbols). Documented purpose: Automation command set — credential reuse, conditional hooks, operator profiles.  Provides CLI commands for managing the credential reuse engine, conditional ho.

## Files

### `tests` (39 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/integration_autonomous_flow.py) | py | testing | 1 | no |
| [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_addon_creator.py) | py | testing | 86 | yes |

### `modules` (37 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/addon_updater.py) | py | utility | 10 | yes |
| [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/beacon_history.py) | py | utility | 7 | yes |

### `lazyc2/security` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/security/__init__.py) | py | utility | 0 | no |
| [`lazyc2/security/cli_credentials.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/security/cli_credentials.py) | py | utility | 3 | yes |

### `lazyc2/blueprints` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/__init__.py) | py | utility | 0 | yes |
| [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/addons.py) | py | presentation | 14 | yes |

### `contrib/legacy` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py) | py | utility | 14 | yes |
| [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli_unified.py) | py | utility | 29 | yes |

### `skills/mcp_tools` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/campaign.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/mcp_tools/campaign.py) | py | utility | 2 | yes |

### `skills` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/daemon_health.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/daemon_health.py) | py | utility | 16 | yes |

### `core` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/executor.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/executor.py) | py | utility | 6 | yes |

### `lazyc2/extensions` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/extensions/__init__.py) | py | infrastructure | 0 | yes |

### `lazyc2` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/__init__.py) | py | utility | 0 | no |

### `modules/sinks` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/sinks/campaign_db.py) | py | utility | 1 | yes |

### `static/js` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/socket.io-4.0.0.min.js`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/static/js/socket.io-4.0.0.min.js) | js | utility | 32 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2.py) | py | presentation | 325 | no |

### `browser_sync_extension` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js) | js | infrastructure | 7 | no |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py) | py | utility | 13 | yes |

*... and 122 more files in this community.*


## Key Symbols

- `config` (function, [`browser_sync_extension/background.js:8`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L8))
- `domainAllowed` (function, [`browser_sync_extension/background.js:18`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L18))
- `highEntropyHints` (function, [`browser_sync_extension/background.js:30`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L30))
- `sanitizeHeader` (function, [`browser_sync_extension/background.js:64`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L64))
- `collectProfile` (function, [`browser_sync_extension/background.js:68`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L68))
- `syncNow` (function, [`browser_sync_extension/background.js:94`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L94))
- `armAlarm` (function, [`browser_sync_extension/background.js:123`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js#L123))
- `AutomationCommandSet` (class, [`cli/commands/automation.py:17`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L17)) `class AutomationCommandSet(LazyOwnCommandSet)` - Automation & operator workflow commands.
- `do_cred_reuse` (method, [`cli/commands/automation.py:24`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L24)) `def do_cred_reuse(self, line)` - Analyze captured credentials and suggest spray targets.
- `do_cred_mark_failed` (method, [`cli/commands/automation.py:57`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L57)) `def do_cred_mark_failed(self, line)` - Mark a credential as failed against a host.
- `do_hooks_list` (method, [`cli/commands/automation.py:78`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L78)) `def do_hooks_list(self, line)` - List all conditional hook rules.
- `do_hooks_enable` (method, [`cli/commands/automation.py:101`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L101)) `def do_hooks_enable(self, line)` - Enable or disable a hook rule.
- `do_hooks_add` (method, [`cli/commands/automation.py:129`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L129)) `def do_hooks_add(self, line)` - Add a new conditional hook rule (JSON string).
- `do_hooks_remove` (method, [`cli/commands/automation.py:150`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L150)) `def do_hooks_remove(self, line)` - Remove a hook rule by name.
- `do_hooks_fire` (method, [`cli/commands/automation.py:172`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L172)) `def do_hooks_fire(self, line)` - Manually fire a hook event for testing.
- `do_operators` (method, [`cli/commands/automation.py:202`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L202)) `def do_operators(self, line)` - List all operator profiles.
- `do_operator_create` (method, [`cli/commands/automation.py:229`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L229)) `def do_operator_create(self, line)` - Create a new operator profile.
- `do_operator_load` (method, [`cli/commands/automation.py:264`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L264)) `def do_operator_load(self, line)` - Load effective config for an operator (team baseline + overrides).
- `do_operator_delete` (method, [`cli/commands/automation.py:292`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L292)) `def do_operator_delete(self, line)` - Delete an operator profile.
- `do_hooks` (method, [`cli/commands/automation.py:314`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py#L314)) `def do_hooks(self, line)` - Conditional hooks management — list, enable, disable, add, remove rules.
- `signal_handler` (function, [`contrib/legacy/lazygptcli.py:66`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L66)) `def signal_handler(sig, frame)`
- `show_help` (function, [`contrib/legacy/lazygptcli.py:73`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L73)) `def show_help(message)`
- `check_api_key` (function, [`contrib/legacy/lazygptcli.py:77`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L77)) `def check_api_key()`
- `configure_logging` (function, [`contrib/legacy/lazygptcli.py:83`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L83)) `def configure_logging(debug)`
- `parse_args` (function, [`contrib/legacy/lazygptcli.py:87`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L87)) `def parse_args()`
- `create_complex_prompt` (function, [`contrib/legacy/lazygptcli.py:94`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L94)) `def create_complex_prompt(base_prompt, history, knowledge_base, error_message)`
- `execute_command` (function, [`contrib/legacy/lazygptcli.py:108`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L108)) `def execute_command(command)`
- `load_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:118`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L118)) `def load_knowledge_base(file_path)`
- `save_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:124`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L124)) `def save_knowledge_base(knowledge_base, file_path)`
- `add_to_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:128`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py#L128)) `def add_to_knowledge_base(prompt, command, file_path)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 415
- Cross-boundary resolved imports (EXTRACTED): 398

## Connections

- [EXTRACTED] depends_on community 5 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/logging.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/chain_mode.py imports core/logging.py.
- [EXTRACTED] depends_on community 2 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/logging.py) via `subprocess` (2 hops)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/config.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/autonomous_daemon.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/swan_agent.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/hive_mind.py)
- [cycle] [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/autonomous_daemon.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/swan_agent.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/lazyown_groq_agents.py)
- [cycle] [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/detection_oracle.py) -> [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/detection_feed.py) -> [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/detection_oracle.py)
- [layer strict] [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/operations.py) (presentation) -> [`lazyc2/extensions/storage.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/extensions/storage.py) (data_access)
- [layer strict] [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/integration_autonomous_flow.py) (testing) -> [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/moe_router.py) (presentation)
- [layer strict] [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_addon_creator.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/addons.py) (presentation)
- [layer strict] [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_api_v1.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_api_v1.py) (testing) -> [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/api_v1.py) (presentation)
- [layer strict] [`tests/test_collab_and_onboarding.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_collab_and_onboarding.py) (testing) -> [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/collab_bp.py) (presentation)
- [layer strict] [`tests/test_collab_and_onboarding.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_collab_and_onboarding.py) (testing) -> [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/collab_bp.py) (presentation)
- [layer strict] [`tests/test_collab_and_onboarding.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/tests/test_collab_and_onboarding.py) (testing) -> [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/collab_bp.py) (presentation)

## Open Questions

- Why do 13 file(s) lack file-level docs (e.g. [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/modules/db.py) be broken with an interface?
- What would break if the most connected file in modules: lazyc2 changed?
- Should modules: lazyc2 be split, given cohesion 0.47?

## Sources

- [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/browser_sync_extension/background.js)
- [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/cli/commands/automation.py)
- [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli.py)
- [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazygptcli_unified.py)
- [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazyhoneypot.py)
- [`contrib/legacy/lazyopenssh77enum2.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazyopenssh77enum2.py)
- [`contrib/legacy/lazyproxy.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazyproxy.py)
- [`contrib/legacy/lazysearch_bot.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazysearch_bot.py)
- [`contrib/legacy/lazyseo.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazyseo.py)
- [`contrib/legacy/lazysmbrelay.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazysmbrelay.py)
- [`contrib/legacy/lazyssh.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/contrib/legacy/lazyssh.py)
- [`core/executor.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/executor.py)
- [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/logging.py)
- [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/scheduler.py)
- [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/security.py)
- [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/core/session_secrets.py)
- [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2.py)
- [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/__init__.py)
- [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/app_factory.py)
- [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/lazyc2/blueprints/__init__.py)
- *... and 122 more*
