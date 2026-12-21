# modules: world_model

*Community 4 | 166 files | cohesion 0.44*

## Definition

This community groups 166 file(s) rooted at `modules` with dominant language py (cohesion 0.44). Central symbols: `ACEntry`, `ACLTarget`, `AdvancePhaseSingleWriterSpec`, `ApiAuthzConfig`, `ApiKey`, `ApiKeyStore`, `AutoNucleiEngine`, `AutoNucleiRequest`. Core file: [`tests/test_collab_and_onboarding.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_collab_and_onboarding.py) (91 symbols). Documented purpose: Automation command set — credential reuse, conditional hooks, operator profiles.  Provides CLI commands for managing the credential reuse engine, conditional ho.

## Files

### `modules` (56 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/attack_surface3d.py) | py | utility | 11 | yes |
| [`modules/auto_nuclei.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_nuclei.py) | py | utility | 29 | yes |

### `tests` (55 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) | py | testing | 50 | yes |
| [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_v1.py) | py | testing | 13 | yes |

### `modules/sinks` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/__init__.py) | py | utility | 0 | yes |
| [`modules/sinks/attack_graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/attack_graph.py) | py | utility | 1 | yes |

### `cli/commands` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py) | py | utility | 13 | yes |
| [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py) | py | utility | 8 | yes |

### `skills/mcp_tools` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/collab_publish.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/collab_publish.py) | py | utility | 1 | yes |

### `cli` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/dashboard_layout.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_layout.py) | py | presentation | 3 | yes |

### `lazyc2/blueprints` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api.py) | py | presentation | 10 | yes |

### `contrib/legacy` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazypwn.py) | py | utility | 15 | no |

### `core` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) | py | presentation | 32 | yes |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__init__.py) | py | utility | 0 | yes |

### `modules/integrations` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/integrations/nuclei_bridge.py) | py | utility | 32 | yes |

### `lazyc2/beacons` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/service.py) | py | presentation | 30 | yes |

### `modules/loop` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/scan_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/scan_ingest.py) | py | utility | 14 | yes |

### `scripts` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/pwntomate.py) | py | utility | 3 | yes |

### `scripts/devtools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/devtools/core_smoke.py) | py | utility | 4 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/toposwarm_autonomous.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py) | py | utility | 15 | yes |

*... and 146 more files in this community.*


## Key Symbols

- `AutomationCommandSet` (class, [`cli/commands/automation.py:17`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L17)) `class AutomationCommandSet(LazyOwnCommandSet)` - Automation & operator workflow commands.
- `do_cred_reuse` (method, [`cli/commands/automation.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L24)) `def do_cred_reuse(self, line)` - Analyze captured credentials and suggest spray targets.
- `do_cred_mark_failed` (method, [`cli/commands/automation.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L57)) `def do_cred_mark_failed(self, line)` - Mark a credential as failed against a host.
- `do_hooks_list` (method, [`cli/commands/automation.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L78)) `def do_hooks_list(self, line)` - List all conditional hook rules.
- `do_hooks_enable` (method, [`cli/commands/automation.py:101`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L101)) `def do_hooks_enable(self, line)` - Enable or disable a hook rule.
- `do_hooks_add` (method, [`cli/commands/automation.py:129`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L129)) `def do_hooks_add(self, line)` - Add a new conditional hook rule (JSON string).
- `do_hooks_remove` (method, [`cli/commands/automation.py:150`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L150)) `def do_hooks_remove(self, line)` - Remove a hook rule by name.
- `do_hooks_fire` (method, [`cli/commands/automation.py:172`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L172)) `def do_hooks_fire(self, line)` - Manually fire a hook event for testing.
- `do_operators` (method, [`cli/commands/automation.py:202`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L202)) `def do_operators(self, line)` - List all operator profiles.
- `do_operator_create` (method, [`cli/commands/automation.py:229`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L229)) `def do_operator_create(self, line)` - Create a new operator profile.
- `do_operator_load` (method, [`cli/commands/automation.py:264`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L264)) `def do_operator_load(self, line)` - Load effective config for an operator (team baseline + overrides).
- `do_operator_delete` (method, [`cli/commands/automation.py:292`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L292)) `def do_operator_delete(self, line)` - Delete an operator profile.
- `do_hooks` (method, [`cli/commands/automation.py:314`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py#L314)) `def do_hooks(self, line)` - Conditional hooks management — list, enable, disable, add, remove rules.
- `CollaborationCommandSet` (class, [`cli/commands/collaboration.py:20`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L20)) `class CollaborationCommandSet(LazyOwnCommandSet)` - Multi-operator collaboration commands for the CLI.
- `_get_collab` (method, [`cli/commands/collaboration.py:26`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L26)) `def _get_collab(self)` - Lazy-load collaboration singletons from modules.collab_bp.
- `_resolve_target` (method, [`cli/commands/collaboration.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L38)) `def _resolve_target(self, target)` - Resolve a target argument: explicit IP or rhost from payload.
- `do_lock_target` (method, [`cli/commands/collaboration.py:48`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L48)) `def do_lock_target(self, line)` - Acquire an advisory lock on a target to prevent tool collisions.
- `do_unlock_target` (method, [`cli/commands/collaboration.py:89`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L89)) `def do_unlock_target(self, line)` - Release an advisory lock on a target.
- `do_team_status` (method, [`cli/commands/collaboration.py:114`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L114)) `def do_team_status(self, line)` - Show active operators and target locks.
- `do_team_chat` (method, [`cli/commands/collaboration.py:169`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L169)) `def do_team_chat(self, line)` - Send a message to all connected operators.
- `do_share_finding` (method, [`cli/commands/collaboration.py:199`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py#L199)) `def do_share_finding(self, line)` - Share a finding or credential discovery with the team.
- `DatabaseCommandSet` (class, [`cli/commands/database.py:26`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L26)) `class DatabaseCommandSet(LazyOwnCommandSet)` - Database commands for campaign state management.
- `_get_db` (method, [`cli/commands/database.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L32)) `def _get_db(self)`
- `_active_workspace` (method, [`cli/commands/database.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L40)) `def _active_workspace(self)`
- `do_db_init` (method, [`cli/commands/database.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L57)) `def do_db_init(self, line)` - Initialize the database (creates schema if not exists).
- `do_db_workspace` (method, [`cli/commands/database.py:75`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L75)) `def do_db_workspace(self, line)` - Manage workspaces (list, create, switch, delete).
- `do_db_hosts` (method, [`cli/commands/database.py:124`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L124)) `def do_db_hosts(self, line)` - List or add hosts in the active workspace.
- `do_db_services` (method, [`cli/commands/database.py:185`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L185)) `def do_db_services(self, line)` - List all services in the active workspace.
- `do_db_vulns` (method, [`cli/commands/database.py:213`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L213)) `def do_db_vulns(self, line)` - List or add vulnerabilities.
- `do_retest` (method, [`cli/commands/database.py:267`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py#L267)) `def do_retest(self, line)` - Re-verify a finding in an isolated session (LAZY retester).

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 468
- Cross-boundary resolved imports (EXTRACTED): 537

## Connections

- [EXTRACTED] depends_on community 15 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports modules/dacl_abuse.py.

## Risks

- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py) -> [`modules/lazy_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_ledger.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- [layer strict] [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/service.py) (presentation) -> [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py) (data_access)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py) (presentation)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazypwn.py))? What purpose do they serve?
- Can the cycle [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py) -> [`modules/lazy_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_ledger.py) be broken with an interface?
- What would break if the most connected file in modules: world_model changed?
- Should modules: world_model be split, given cohesion 0.44?

## Sources

- [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py)
- [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py)
- [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py)
- [`cli/commands/estorides.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/estorides.py)
- [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploit.py)
- [`cli/commands/privilege_escalation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/privilege_escalation.py)
- [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py)
- [`cli/commands/scan.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/scan.py)
- [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py)
- [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/surface.py)
- [`cli/dashboard_layout.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_layout.py)
- [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py)
- [`cli/exploit_advisor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/exploit_advisor.py)
- [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/killchain.py)
- [`cli/lazynmap_post.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazynmap_post.py)
- [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/ops_commands.py)
- [`cli/session_resumer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/session_resumer.py)
- [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazypwn.py)
- [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyvsftp.py)
- [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/sql.py)
- *... and 146 more*
