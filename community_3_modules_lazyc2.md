# modules: lazyc2

*Community 3 | 179 files | cohesion 0.50*

## Definition

This community groups 179 file(s) rooted at `modules` with dominant language py (cohesion 0.50). Central symbols: `AESKeyManager`, `AccessFact`, `AddonUpdateResult`, `AdvancePhaseSingleWriterSpec`, `ApiAuthzConfig`, `ApiKey`, `ApiKeyStore`, `AutoRecommender`. Core file: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2.py) (330 symbols). Documented purpose: Automation command set — credential reuse, conditional hooks, operator profiles.  Provides CLI commands for managing the credential reuse engine, conditional ho.

## Files

### `modules` (51 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/addon_updater.py) | py | utility | 10 | yes |
| [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_history.py) | py | utility | 6 | yes |

### `tests` (49 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_addon_creator.py) | py | testing | 86 | yes |
| [`tests/test_addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_addon_updater.py) | py | testing | 13 | yes |

### `lazyc2/security` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/__init__.py) | py | utility | 0 | no |

### `lazyc2/blueprints` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/__init__.py) | py | utility | 0 | yes |

### `contrib/legacy` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazydeepseekcli.py) | py | presentation | 16 | yes |

### `core` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) | py | presentation | 31 | yes |

### `skills/mcp_tools` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/campaign.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/mcp_tools/campaign.py) | py | utility | 2 | yes |

### `skills` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/daemon_health.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/daemon_health.py) | py | utility | 16 | yes |

### `lazyc2/extensions` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/extensions/__init__.py) | py | infrastructure | 0 | yes |

### `modules/integrations` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/integrations/__init__.py) | py | utility | 0 | yes |

### `cli/commands` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py) | py | utility | 13 | yes |

### `lazyc2` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/__init__.py) | py | utility | 0 | no |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2.py) | py | presentation | 330 | no |

### `modules/loop` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/control_plane.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/control_plane.py) | py | utility | 1 | yes |

### `modules/sinks` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/campaign_db.py) | py | utility | 2 | yes |

### `static/js` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/socket.io-4.0.0.min.js`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/static/js/socket.io-4.0.0.min.js) | js | utility | 32 | yes |

### `browser_sync_extension` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js) | js | infrastructure | 7 | no |

### `skills/tests` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_facts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/tests/test_facts.py) | py | testing | 37 | yes |

*... and 159 more files in this community.*


## Key Symbols

- `config` (function, [`browser_sync_extension/background.js:8`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L8))
- `domainAllowed` (function, [`browser_sync_extension/background.js:18`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L18))
- `highEntropyHints` (function, [`browser_sync_extension/background.js:30`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L30))
- `sanitizeHeader` (function, [`browser_sync_extension/background.js:64`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L64))
- `collectProfile` (function, [`browser_sync_extension/background.js:68`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L68))
- `syncNow` (function, [`browser_sync_extension/background.js:94`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L94))
- `armAlarm` (function, [`browser_sync_extension/background.js:123`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js#L123))
- `AutomationCommandSet` (class, [`cli/commands/automation.py:17`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L17)) `class AutomationCommandSet(LazyOwnCommandSet)` - Automation & operator workflow commands.
- `do_cred_reuse` (method, [`cli/commands/automation.py:24`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L24)) `def do_cred_reuse(self, line)` - Analyze captured credentials and suggest spray targets.
- `do_cred_mark_failed` (method, [`cli/commands/automation.py:57`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L57)) `def do_cred_mark_failed(self, line)` - Mark a credential as failed against a host.
- `do_hooks_list` (method, [`cli/commands/automation.py:78`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L78)) `def do_hooks_list(self, line)` - List all conditional hook rules.
- `do_hooks_enable` (method, [`cli/commands/automation.py:101`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L101)) `def do_hooks_enable(self, line)` - Enable or disable a hook rule.
- `do_hooks_add` (method, [`cli/commands/automation.py:129`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L129)) `def do_hooks_add(self, line)` - Add a new conditional hook rule (JSON string).
- `do_hooks_remove` (method, [`cli/commands/automation.py:150`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L150)) `def do_hooks_remove(self, line)` - Remove a hook rule by name.
- `do_hooks_fire` (method, [`cli/commands/automation.py:172`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L172)) `def do_hooks_fire(self, line)` - Manually fire a hook event for testing.
- `do_operators` (method, [`cli/commands/automation.py:202`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L202)) `def do_operators(self, line)` - List all operator profiles.
- `do_operator_create` (method, [`cli/commands/automation.py:229`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L229)) `def do_operator_create(self, line)` - Create a new operator profile.
- `do_operator_load` (method, [`cli/commands/automation.py:264`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L264)) `def do_operator_load(self, line)` - Load effective config for an operator (team baseline + overrides).
- `do_operator_delete` (method, [`cli/commands/automation.py:292`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L292)) `def do_operator_delete(self, line)` - Delete an operator profile.
- `do_hooks` (method, [`cli/commands/automation.py:314`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py#L314)) `def do_hooks(self, line)` - Conditional hooks management — list, enable, disable, add, remove rules.
- `OpsecCleanupCommandSet` (class, [`cli/commands/opsec_cleanup.py:19`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L19)) `class OpsecCleanupCommandSet(LazyOwnCommandSet)` - OPSEC scoring, log tampering, forensic cleaning, timestomping, memory/network OPSEC.
- `do_opsec_score` (method, [`cli/commands/opsec_cleanup.py:25`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L25)) `def do_opsec_score(self, line)` - Real-time OPSEC risk assessment with contextual action gating (v2).
- `do_log_tamper` (method, [`cli/commands/opsec_cleanup.py:97`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L97)) `def do_log_tamper(self, line)` - Cross-platform log clearing commands.
- `do_forensic_clean` (method, [`cli/commands/opsec_cleanup.py:162`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L162)) `def do_forensic_clean(self, line)` - Clean forensic artifacts — Prefetch, Shimcache, Amcache, Jump Lists, etc.
- `do_timestomp` (method, [`cli/commands/opsec_cleanup.py:219`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L219)) `def do_timestomp(self, line)` - Manipulate file MACB timestamps to evade forensic timeline analysis.
- `do_memory_clean` (method, [`cli/commands/opsec_cleanup.py:288`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L288)) `def do_memory_clean(self, line)` - Clean memory artifacts — Kerberos tickets, clipboard, env vars, credentials.
- `do_network_opsec` (method, [`cli/commands/opsec_cleanup.py:342`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L342)) `def do_network_opsec(self, line)` - Network OPSEC — proxy chains, DoH, canary detection, traffic analysis.
- `do_auditd_disable` (method, [`cli/commands/opsec_cleanup.py:445`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L445)) `def do_auditd_disable(self, line)` - Generate commands to disable Linux auditd.
- `do_sysmon_disable` (method, [`cli/commands/opsec_cleanup.py:468`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py#L468)) `def do_sysmon_disable(self, line)` - Generate commands to disable Windows Sysmon.
- `SecurityCommandSet` (class, [`cli/commands/security.py:20`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/security.py#L20)) `class SecurityCommandSet(LazyOwnCommandSet)` - OPSEC scoring, credential vault, and hash cracking commands.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 461
- Cross-boundary resolved imports (EXTRACTED): 415

## Connections

- [EXTRACTED] depends_on community 6 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports skills/lazyown_facts.py.
- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/logging.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/logging.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/__init__.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/__init__.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/__init__.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/hub.py) -> [`modules/mediation/telemetry_mediator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/telemetry_mediator.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop_ai_bridge.py) -> [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/opsec_scorer.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py)
- [layer strict] [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/operations.py) (presentation) -> [`lazyc2/extensions/storage.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/extensions/storage.py) (data_access)
- [layer strict] [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_addon_creator.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/addons.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py) (presentation)

## Open Questions

- Why do 13 file(s) lack file-level docs (e.g. [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/__init__.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/db.py) be broken with an interface?
- What would break if the most connected file in modules: lazyc2 changed?
- Should modules: lazyc2 be split, given cohesion 0.50?

## Sources

- [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/browser_sync_extension/background.js)
- [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/automation.py)
- [`cli/commands/opsec_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/opsec_cleanup.py)
- [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/security.py)
- [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazydeepseekcli.py)
- [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazygptcli.py)
- [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazygptcli_unified.py)
- [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyhoneypot.py)
- [`contrib/legacy/lazyopenssh77enum2.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyopenssh77enum2.py)
- [`contrib/legacy/lazyproxy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyproxy.py)
- [`contrib/legacy/lazysearch_bot.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazysearch_bot.py)
- [`contrib/legacy/lazyseo.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyseo.py)
- [`contrib/legacy/lazysmbrelay.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazysmbrelay.py)
- [`contrib/legacy/lazyssh.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyssh.py)
- [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py)
- [`core/executor.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/executor.py)
- [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/host_policy.py)
- [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/logging.py)
- [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/scheduler.py)
- [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/security.py)
- *... and 159 more*
