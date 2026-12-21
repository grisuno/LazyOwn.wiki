# modules: orchestrator_config

*Community 11 | 65 files | cohesion 0.41*

## Definition

This community groups 65 file(s) rooted at `tests` with dominant language py (cohesion 0.41). Central symbols: `AllowedPeersSpec`, `Artifact`, `Audit`, `BlockRecord`, `CampaignCommandSet`, `CampaignEvent`, `CampaignLedger`, `CampaignMemory`. Core file: [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) (80 symbols). Documented purpose: Campaign export/import commands — portable engagement packages.  Package a full campaign (database, sessions, world model, credentials, notes, loot) into a sing.

## Files

### `tests` (30 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_c2_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_campaign.py) | py | testing | 24 | yes |
| [`tests/test_c2_health_probe.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_health_probe.py) | py | testing | 5 | yes |
| [`tests/test_campaign_export.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_export.py) | py | testing | 3 | yes |
| [`tests/test_campaign_import_safety.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_import_safety.py) | py | testing | 14 | yes |

### `modules` (23 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/campaign_export.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_export.py) | py | utility | 7 | yes |
| [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py) | py | utility | 42 | yes |
| [`modules/campaign_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_oracle.py) | py | utility | 2 | yes |
| [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py) | py | data_access | 26 | yes |

### `cli/commands` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py) | py | utility | 11 | yes |
| [`cli/commands/prompt_packs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py) | py | utility | 3 | yes |
| [`cli/commands/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/voidbox_gym.py) | py | utility | 2 | yes |

### `core` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py) | py | utility | 13 | yes |
| [`core/safe_import.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py) | py | utility | 4 | yes |
| [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/security.py) | py | utility | 2 | yes |

### `lazyc2/blueprints` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py) | py | presentation | 27 | yes |
| [`lazyc2/blueprints/promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/promptpacks.py) | py | presentation | 7 | yes |

### `modules/loop` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/prompt_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/prompt_store.py) | py | data_access | 15 | yes |
| [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py) | py | utility | 8 | no |

### `lazyc2/extensions` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/masquerade.py) | py | infrastructure | 15 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_opencode.py) | py | utility | 8 | yes |

*... and 45 more files in this community.*


## Key Symbols

- `CampaignCommandSet` (class, [`cli/commands/campaign.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L38)) `class CampaignCommandSet(LazyOwnCommandSet)` - Export and import full campaign packages as portable archives.
- `do_campaign` (method, [`cli/commands/campaign.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L45)) `def do_campaign(self, line)` - Export or import an entire campaign as a portable package.
- `_gather_campaign_manifest` (method, [`cli/commands/campaign.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L94)) `def _gather_campaign_manifest(self, name)` - Build a manifest describing the current campaign state.
- `_campaign_export` (method, [`cli/commands/campaign.py:130`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L130)) `def _campaign_export(self, name)` - Package the current campaign into a portable .zip archive.
- `_campaign_import` (method, [`cli/commands/campaign.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L179)) `def _campaign_import(self, package_path)` - Restore a campaign from an exported .zip archive.
- `_campaign_list` (method, [`cli/commands/campaign.py:300`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L300)) `def _campaign_list(self)` - List exported campaign packages.
- `_campaign_status` (method, [`cli/commands/campaign.py:332`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L332)) `def _campaign_status(self)` - Print the live shared campaign state (no export, read-only).
- `do_lazy_campaign` (method, [`cli/commands/campaign.py:356`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L356)) `def do_lazy_campaign(self, line)` - Index and query the campaign timeline spine.
- `_campaign_int_flag` (method, [`cli/commands/campaign.py:439`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L439)) `def _campaign_int_flag(args, flag)` - Parse one integer flag, ignoring invalid values.
- `_campaign_float_flag` (method, [`cli/commands/campaign.py:450`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L450)) `def _campaign_float_flag(args, flag)` - Parse one float flag, ignoring invalid values.
- `do_lazy_cortex` (method, [`cli/commands/campaign.py:461`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py#L461)) `def do_lazy_cortex(self, line)` - Catalogue and fuse the campaign evidence into memory.
- `_manager` (function, [`cli/commands/prompt_packs.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py#L24)) `def _manager()`
- `PromptPackCommandSet` (class, [`cli/commands/prompt_packs.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py#L30)) `class PromptPackCommandSet(LazyOwnCommandSet)` - Manage reversible prompt packs in AI-client memory files.
- `do_lazypack` (method, [`cli/commands/prompt_packs.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py#L37)) `def do_lazypack(self, line)` - Manage reversible prompt packs (AGENTS.md/CLAUDE.md memory blocks).
- `VoidBoxGymCommandSet` (class, [`cli/commands/voidbox_gym.py:17`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/voidbox_gym.py#L17)) `class VoidBoxGymCommandSet(LazyOwnCommandSet)` - VoidBox behavioural-analysis gym control plane.
- `do_voidbox` (method, [`cli/commands/voidbox_gym.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/voidbox_gym.py#L24)) `def do_voidbox(self, line)` - VoidBox gym control plane.
- `MasqueradeProfile` (class, [`core/masquerade_profiles.py:113`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L113)) `class MasqueradeProfile` - One fake-stack presentation.
- `strips_server` (method, [`core/masquerade_profiles.py:147`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L147)) `def strips_server(self)` - Return whether the profile suppresses the ``Server`` header.
- `resolve_profile` (function, [`core/masquerade_profiles.py:214`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L214)) `def resolve_profile(name)` - Return the profile catalogue entry for ``name``.
- `profile_names` (function, [`core/masquerade_profiles.py:230`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L230)) `def profile_names()` - Return every declared profile key.
- `shape_headers` (function, [`core/masquerade_profiles.py:235`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L235)) `def shape_headers(profile, headers, keep_handled)` - Reshape an app header list into the profile presentation.
- `render_error_body` (function, [`core/masquerade_profiles.py:290`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L290)) `def render_error_body(profile, status)` - Return the profile error body for ``status``.
- `http_date` (function, [`core/masquerade_profiles.py:308`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L308)) `def http_date(when)` - Return an RFC 1123 date string, locale-safe.
- `status_text` (function, [`core/masquerade_profiles.py:327`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L327)) `def status_text(status)` - Return the HTTP reason phrase for ``status``.
- `render_raw_response` (function, [`core/masquerade_profiles.py:332`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L332)) `def render_raw_response(profile, status, extra_headers, body, when, head_only)` - Render a complete raw HTTP/1.1 response in the profile presentation.
- `server_ssl_context` (function, [`core/masquerade_profiles.py:381`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L381)) `def server_ssl_context(profile, certfile, keyfile)` - Build a server TLS context shaped by the profile.
- `ssl_cipher_list` (function, [`core/masquerade_profiles.py:436`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L436)) `def ssl_cipher_list(profile)` - Return the OpenSSL cipher string of the profile.
- `tls_min_version` (function, [`core/masquerade_profiles.py:448`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L448)) `def tls_min_version(profile)` - Return the minimum TLS protocol version attribute name.
- `profile_summary` (function, [`core/masquerade_profiles.py:460`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L460)) `def profile_summary(profile)` - Return a JSON-safe summary of one profile.
- `is_safe_identifier` (function, [`core/safe_import.py:20`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py#L20)) `def is_safe_identifier(name)` - Return True when ``name`` is a bare SQL identifier.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 138
- Cross-boundary resolved imports (EXTRACTED): 229

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py) -> [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- [cycle] [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- [cycle] [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py) -> [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- [cycle] [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- [layer strict] [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py) (presentation) -> [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py) (data_access)
- [layer strict] [`tests/test_c2_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_campaign.py) (testing) -> [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py) (presentation)
- [layer strict] [`tests/test_c2_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_campaign.py) (testing) -> [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py) (presentation)
- [layer strict] [`tests/test_c2_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_campaign.py) (testing) -> [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py) (presentation)
- [layer strict] [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py) (testing) -> [`modules/decoy_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/decoy_api.py) (presentation)
- [layer strict] [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py) (testing) -> [`modules/decoy_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/decoy_api.py) (presentation)

## Open Questions

- Why do 2 file(s) lack file-level docs (e.g. [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py))? What purpose do they serve?
- Can the cycle [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py) -> [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py) -> [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py) be broken with an interface?
- What would break if the most connected file in modules: orchestrator_config changed?
- Should modules: orchestrator_config be split, given cohesion 0.41?

## Sources

- [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py)
- [`cli/commands/prompt_packs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py)
- [`cli/commands/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/voidbox_gym.py)
- [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py)
- [`core/safe_import.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py)
- [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/security.py)
- [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py)
- [`lazyc2/blueprints/promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/promptpacks.py)
- [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/masquerade.py)
- [`modules/campaign_export.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_export.py)
- [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py)
- [`modules/campaign_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_oracle.py)
- [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py)
- [`modules/campaign_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_stream.py)
- [`modules/closedloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/closedloop.py)
- [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py)
- [`modules/decoy_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/decoy_api.py)
- [`modules/defense_eval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/defense_eval.py)
- [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/defense_stages.py)
- [`modules/external_labs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_labs.py)
- *... and 45 more*
