# Subsystem: core (page 1 of 2)
Pages: [KB_core.md](Agent-KB_core), [KB_core_p2.md](Agent-KB_core_p2)

## core/__init__.py
- Doc: Core primitives for the LazyOwn framework.
- Layer: utility
- Language: py
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/crypto.py), [`core/dependencies.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/dependencies.py), [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/errors.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/http.py), [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/network.py), [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/parsers.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/validators.py)
- Imported by: [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_crypto_fallback.py), [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_defaults.py), [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_budget.py), [`tests/test_single_implementation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_single_implementation.py)

## core/addon_args.py
- Doc: Generic pass-through arguments for lazyaddons: ``--argN`` to ``{argN}``.
- Layer: utility
- Language: py
- Symbols:
  - `is_arg_name` (function, line 41) `def is_arg_name(name)`
  - `extract_cli_args` (function, line 56) `def extract_cli_args(tokens)`
  - `render_command` (function, line 98) `def render_command(template, ctx, cli_args, defaults, quote_classic)`
  - `_resolve` (function, line 137) `def _resolve(name)`
  - `_sub_double` (function, line 143) `def _sub_double(match)`
  - `_sub_single` (function, line 148) `def _sub_single(match)`
  - `_drop_unresolved` (function, line 159) `def _drop_unresolved(tokens)`
- Imported by: [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/command_registration.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazyops.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/addon_creator.py), [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/poc_tui/plugin_loader.py), [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_addon_args.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_placeholder_coverage.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/api_authz.py
- Doc: Tenant-bound API authorization for the LazyOwn C2 dashboard.
- Layer: presentation
- Language: py
- Symbols:
  - `ApiAuthzConfig` (class, line 57) `class ApiAuthzConfig`
  - `ApiKey` (class, line 78) `class ApiKey`
  - `_warn_legacy_pruned` (function, line 148) `def _warn_legacy_pruned()`
  - `_hash_secret` (function, line 159) `def _hash_secret(secret)`
  - `_verify_secret` (function, line 181) `def _verify_secret(secret, stored_hash)`
  - `_generate_token_bytes` (function, line 211) `def _generate_token_bytes(nbytes)`
  - `ApiKeyStore` (class, line 225) `class ApiKeyStore`
  - `require_api_auth` (function, line 445) `def require_api_auth(store, permissions, require_tenant)`
  - `create_api_token` (function, line 520) `def create_api_token(store, tenant_id, label, permissions, expires_in_days)`
  - `to_dict` (method, line 97) `def to_dict(self)`
  - `from_dict` (method, line 110) `def from_dict(cls, data)`
  - `is_expired` (method, line 122) `def is_expired(self)`
  - `is_retired` (method, line 127) `def is_retired(self)`
  - `has_permission` (method, line 130) `def has_permission(self, permission)`
  - `has_all_permissions` (method, line 133) `def has_all_permissions(self, permissions)`
  - `__init__` (method, line 235) `def __init__(self, config)`
  - `config` (method, line 241) `def config(self)`
  - `_read` (method, line 245) `def _read(self)`
  - `_write` (method, line 260) `def _write(self, data)`
  - `_grace_deadline` (method, line 266) `def _grace_deadline(self, retired_at)`
  - `_prune_retired` (method, line 270) `def _prune_retired(self, records)`
  - `list_keys` (method, line 286) `def list_keys(self, tenant_id)`
  - `find_by_hash` (method, line 298) `def find_by_hash(self, key_hash)`
  - `create_key` (method, line 307) `def create_key(self, tenant_id, label, permissions, expires_in_days)`
  - `revoke_key` (method, line 342) `def revoke_key(self, label, tenant_id)`
  - `validate_key` (method, line 356) `def validate_key(self, plaintext)`
  - `rotate_key` (method, line 389) `def rotate_key(self, label, tenant_id)`
  - `_prune_record` (method, line 423) `def _prune_record(self, key_hash)`
  - `_touch_last_used` (method, line 431) `def _touch_last_used(self, key_hash)`
  - `_extract_key` (function, line 473) `def _extract_key(request_obj)`
  - `decorator` (function, line 485) `def decorator(f)`
  - `decorated` (function, line 487) `def decorated()`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/app_factory.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/api.py), [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_api_authz.py), [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_api_v1.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_api.py)

## core/atomic_store.py
- Doc: Shared atomic file primitives for the loop's small JSON and blob stores.
- Layer: data_access
- Language: py
- Symbols:
  - `_unique_tmp` (function, line 34) `def _unique_tmp(path)`
  - `_ensure_parent` (function, line 40) `def _ensure_parent(path)`
  - `write_bytes_atomic` (function, line 50) `def write_bytes_atomic(path, data)`
  - `write_text_atomic` (function, line 72) `def write_text_atomic(path, text)`
  - `file_lock` (function, line 86) `def file_lock(path)`
  - `update_json` (function, line 128) `def update_json(path, mutate, default)`
  - `_restrict_file` (function, line 162) `def _restrict_file(path)`
  - `save_json` (function, line 170) `def save_json(path, payload)`
  - `load_json` (function, line 191) `def load_json(path, default)`
  - `append_jsonl` (function, line 214) `def append_jsonl(path, rows)`
  - `read_jsonl` (function, line 236) `def read_jsonl(path, limit)`
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/auto_crypto.py), [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/evidence_store.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/guard_rules.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/paths.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/stores.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_attribution.py), [`modules/stub_template_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/stub_template_sync.py), [`modules/wire_capture.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/wire_capture.py)

## core/autonomous.py
- Doc: Autonomous-run mode for the loop engine.
- Layer: utility
- Language: py
- Symbols:
  - `is_autonomous` (function, line 35) `def is_autonomous()`
  - `_guarded_input` (function, line 40) `def _guarded_input(prompt)`
  - `autonomous_mode` (function, line 60) `def autonomous_mode()`
- Imported by: [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exploit.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mcp_bridge.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_cli.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`tests/test_atomic_headless.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_headless.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py)

## core/config.py
- Doc: Configuration loader and Config wrapper.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_apply_env_overrides` (function, line 77) `def _apply_env_overrides(payload)`
  - `_coerce_env_value` (function, line 110) `def _coerce_env_value(raw, existing)`
  - `_mask_if_sensitive` (function, line 135) `def _mask_if_sensitive(key, value)`
  - `_log_config_change` (function, line 153) `def _log_config_change(key, old_value, new_value)`
  - `_calling_frame` (function, line 175) `def _calling_frame()`
  - `_collect_validation_warnings` (function, line 189) `def _collect_validation_warnings(payload)`
  - `Config` (class, line 213) `class Config`
  - `_migrate_keys` (function, line 256) `def _migrate_keys(config_dict)`
  - `resolve_aes_key` (function, line 268) `def resolve_aes_key(config_dict)`
  - `_rescue_foreign_owned_payload` (function, line 312) `def _rescue_foreign_owned_payload(target)`
  - `_load_raw_payload` (function, line 353) `def _load_raw_payload(path)`
  - `load_payload` (function, line 382) `def load_payload(path)`
  - `load_and_validate` (function, line 412) `def load_and_validate(path)`
  - `_payload_write_lock` (function, line 464) `def _payload_write_lock(target)`
  - `_env_only_keys` (function, line 500) `def _env_only_keys(payload, previous)`
  - `save_payload` (function, line 529) `def save_payload(payload, path)`
  - `_rat_key_is_valid` (function, line 625) `def _rat_key_is_valid(value)`
  - `ensure_rat_key` (function, line 638) `def ensure_rat_key(config_obj)`
  - `__init__` (method, line 226) `def __init__(self, config_dict, sessions_dir)`
  - `__getattr__` (method, line 235) `def __getattr__(self, name)`
  - `__getitem__` (method, line 238) `def __getitem__(self, key)`
  - `as_params` (method, line 241) `def as_params(self)`
  - `overridden_keys` (method, line 251) `def overridden_keys(self)`
- Depends on: [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/aliases.py), [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/bof_registry.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/defaults.py), [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/dns_exfil.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/help_ui.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_poc.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mcp_bridge.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/misc.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/params_ops.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/persist.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pivoting.py), [`cli/commands/purple_team.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/purple_team.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pwn.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/security.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/session_ops.py), [`cli/commands/ux.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/ux.py), [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/engagement_hooks.py), [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/orchestrator_assets_tabs.py), [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/scope_shell.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/prompt.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/session_secrets.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/api.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ai_fallback.py), [`modules/askpass.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/askpass.py), [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/executor.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/session_manager.py), [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_purple.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_config_builder.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_loop.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_profile_engine.py), [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_loop.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/cli_auth.py), [`modules/config_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/config_store.py), [`modules/ctf_signalman.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ctf_signalman.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/db.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/guard_rules.py), [`modules/gym_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gym_cleanup.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/harness.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_agent.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cli_bridge.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_handoff.py), [`modules/lazy_installer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_installer.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/lazy_sandbox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_sandbox.py), [`modules/loop/target_os.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/target_os.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_lazymode.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_ai_bridge.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/masquerade_proxy.py), [`modules/operator_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/operator_profiles.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/opsec_scorer.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/payload_native.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/php2shell_rce.py), [`modules/purple_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/purple_sync.py), [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/beacon_dispatch.py), [`modules/webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/webshell_session.py), [`modules/yaml_generator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/yaml_generator.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/facade.py), [`sdk/lazymode/_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/lazymode/_bootstrap.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/conftest.py), [`tests/test_aes_key_propagation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_aes_key_propagation.py), [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_audit_remediation.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bloodhound_ingest.py), [`tests/test_cli_assign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_cli_assign.py), [`tests/test_cli_command_sets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_cli_command_sets.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core.py), [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_config.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_deception_layers.py), [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_guardrails.py), [`tests/test_gym_cleanup_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cleanup_policy.py), [`tests/test_gym_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_lifecycle.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_improvements_spec.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_agent.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_loop.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_first.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_first.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_mode.py), [`tests/test_loop_lazymode_first.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_lazymode_first.py), [`tests/test_loop_supervision.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_supervision.py), [`tests/test_loop_technique_deterministic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_technique_deterministic.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_yaml.py), [`tests/test_payload_write_lock.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_payload_write_lock.py), [`tests/test_php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_rce.py), [`tests/test_planner_initial_access.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_planner_initial_access.py), [`tests/test_session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_secrets.py), [`tests/test_shell_params_seeding.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_params_seeding.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_t0027_regressions.py), [`tests/test_target_os.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_target_os.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/console.py
- Doc: ANSI color constants and console output helpers.
- Layer: utility
- Language: py
- Symbols:
  - `_sanitize` (function, line 93) `def _sanitize(text)`
  - `colors_enabled` (function, line 98) `def colors_enabled()`
  - `_paint` (function, line 114) `def _paint(code, text)`
  - `format_line` (function, line 121) `def format_line(prefix, message, glyph)`
  - `print_error` (function, line 137) `def print_error(error)`
  - `print_msg` (function, line 143) `def print_msg(msg)`
  - `print_warn` (function, line 149) `def print_warn(warn)`
  - `print_succ` (function, line 155) `def print_succ(msg)`
  - `ensure_blocking_stdio` (function, line 161) `def ensure_blocking_stdio()`
  - `write_stdout` (function, line 180) `def write_stdout(text)`
  - `_emit` (function, line 208) `def _emit(line)`
- Imported by: [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/command_explorer.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/help_ui.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/misc.py), [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/orchestration.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/security.py), [`cli/commands/ux.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/ux.py), [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/config_status.py), [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/contextual_help.py), [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/doctor.py), [`cli/exploit_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/exploit_advisor.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/exploration_view.py), [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/protips.py), [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/scope_shell.py), [`cli/session_resumer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/session_resumer.py), [`cli/splash.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/splash.py), [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/surface_tui.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/toast_bus.py), [`cli/tutorial.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/tutorial.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/wizard.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/error_advice.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/error_advice.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/http.py), [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/network.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`core/safe_console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_console.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/validators.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/advisory_feeds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/advisory_feeds.py), [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/apt_playbooks.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_cli.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/deception_alerts.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/honeytokens.py), [`modules/ia_code_analysis.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ia_code_analysis.py), [`modules/ia_logs_analysis.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ia_logs_analysis.py), [`modules/ia_network_analysis.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ia_network_analysis.py), [`modules/lilsplunky.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lilsplunky.py), [`modules/listener_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/listener_manager.py), [`modules/llm_yaml_repair.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_yaml_repair.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/masquerade_proxy.py), [`modules/privesc_predictor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/privesc_predictor.py), [`scripts/key.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/scripts/key.py), [`tests/test_console_stdio.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_console_stdio.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core.py), [`tests/test_exploration_and_addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_exploration_and_addons.py), [`tests/test_lazy_parity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_parity.py), [`tests/test_loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_progress.py), [`tests/test_scope_guard_integration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_scope_guard_integration.py), [`tests/test_session_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_brief.py), [`tests/test_toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_toast_bus.py), [`tests/test_tui_splash.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_tui_splash.py), [`tests/test_tui_style.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_tui_style.py), [`tests/test_tui_themes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_tui_themes.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/credential_vault.py
- Doc: Credential vault — AES-256-GCM encryption for sensitive config values.
- Layer: utility
- Language: py
- Symbols:
  - `CredentialVaultError` (class, line 38) `class CredentialVaultError(RuntimeError)`
  - `check_dangerous_defaults` (function, line 68) `def check_dangerous_defaults(payload)`
  - `_get_aes_key` (function, line 84) `def _get_aes_key(payload)`
  - `seal_value` (function, line 98) `def seal_value(plaintext, key)`
  - `unseal_value` (function, line 117) `def unseal_value(sealed, key)`
  - `unseal_strict` (function, line 138) `def unseal_strict(sealed, key)`
  - `seal_payload` (function, line 168) `def seal_payload(payload, key)`
  - `unseal_payload` (function, line 191) `def unseal_payload(payload, key)`
  - `rotate_aes_key` (function, line 213) `def rotate_aes_key(payload, current_key)`
  - `generate_secure_defaults` (function, line 242) `def generate_secure_defaults()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/crypto.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`cli/commands/scan.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/scan.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/security.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/session_secrets.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_handoff.py), [`tests/test_credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_credential_vault.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_handoff.py)

## core/crypto.py
- Doc: Symmetric primitives used by the framework.
- Layer: utility
- Language: py
- Symbols:
  - `_warn_once` (function, line 37) `def _warn_once(tag, message)`
  - `machine_secret` (function, line 45) `def machine_secret(sessions_dir, create)`
  - `_keyring_secret` (function, line 103) `def _keyring_secret(create)`
  - `resolve_master_password` (function, line 135) `def resolve_master_password(sessions_dir)`
  - `candidate_master_passwords` (function, line 196) `def candidate_master_passwords(sessions_dir)`
  - `legacy_master_password` (function, line 232) `def legacy_master_password(operator)`
  - `generate_salt` (function, line 251) `def generate_salt(length)`
  - `derive_key` (function, line 263) `def derive_key(password, salt)`
  - `derive_key_legacy` (function, line 294) `def derive_key_legacy(password, salt)`
  - `xor_encrypt_decrypt` (function, line 325) `def xor_encrypt_decrypt(data, key)`
  - `generate_xor_key` (function, line 341) `def generate_xor_key(length)`
  - `AESencrypt` (function, line 355) `def AESencrypt(plaintext, key)`
  - `AESdecrypt` (function, line 379) `def AESdecrypt(data, key)`
  - `dropFile` (function, line 411) `def dropFile(key, ciphertext)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/cli_auth.py)
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/auto_crypto.py), [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exfiltration.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/session_secrets.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/db.py), [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/channel_secrets.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/phishing_orchestrator.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_crypto_fallback.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/defaults.py
- Doc: Build-time default constants loaded from `[`config/defaults.toml`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/config/defaults.toml)`.
- Layer: utility
- Language: py
- Symbols:
  - `load_defaults` (function, line 21) `def load_defaults(path)`
  - `clear_cache` (function, line 44) `def clear_cache()`
  - `get` (function, line 49) `def get(section, key, default)`
  - `default_lport` (function, line 63) `def default_lport()`
  - `default_rport` (function, line 72) `def default_rport()`
  - `rockyou_wordlist` (function, line 81) `def rockyou_wordlist()`
  - `common_wordlists` (function, line 90) `def common_wordlists()`
  - `sessions_dir` (function, line 100) `def sessions_dir()`
- Imported by: [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/cred.py), [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/defaults.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/api.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/execution.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/hash_cracker.py), [`tests/test_security_codeql_batch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_codeql_batch.py)

## core/dependencies.py
- Doc: Graceful optional-import handling for heavy third-party dependencies.
- Layer: utility
- Language: py
- Symbols:
  - `MissingDependencyError` (class, line 37) `class MissingDependencyError(ImportError)`
  - `DependencySpec` (class, line 66) `class DependencySpec`
  - `_DeferredImport` (class, line 101) `class _DeferredImport`
  - `_spec_for` (function, line 157) `def _spec_for(import_name, pip_package, feature)`
  - `optional_import` (function, line 183) `def optional_import(import_name)`
  - `optional_attr` (function, line 209) `def optional_attr(import_name, attr)`
  - `DependencyStatus` (class, line 253) `class DependencyStatus`
  - `DependencyReport` (class, line 268) `class DependencyReport`
  - `probe_python_dependency` (function, line 288) `def probe_python_dependency(spec)`
  - `collect_dependency_report` (function, line 312) `def collect_dependency_report()`
  - `format_report` (function, line 323) `def format_report(report)`
  - `main` (function, line 368) `def main()`
  - `__init__` (method, line 45) `def __init__(self, import_name, pip_package, feature)`
  - `__init__` (method, line 115) `def __init__(self, spec)`
  - `_raise` (method, line 123) `def _raise(self)`
  - `__getattr__` (method, line 132) `def __getattr__(self, _name)`
  - `__call__` (method, line 136) `def __call__(self)`
  - `__getitem__` (method, line 140) `def __getitem__(self, _key)`
  - `__iter__` (method, line 144) `def __iter__(self)`
  - `__len__` (method, line 148) `def __len__(self)`
  - `__bool__` (method, line 152) `def __bool__(self)`
  - `missing` (method, line 278) `def missing(self)`
  - `ok` (method, line 283) `def ok(self)`
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`modules/advisory_feeds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/advisory_feeds.py), [`tests/test_dependencies.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_dependencies.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/error_advice.py
- Doc: Actionable error advice with fix command and documentation link.
- Layer: utility
- Language: py
- Symbols:
  - `ErrorAdviceConfig` (class, line 16) `class ErrorAdviceConfig`
  - `ErrorAdvice` (class, line 27) `class ErrorAdvice`
  - `get_advice` (function, line 74) `def get_advice(key)`
  - `render_advice` (function, line 86) `def render_advice(key, config)`
  - `docs_url` (method, line 35) `def docs_url(self, config)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py)

## core/errors.py
- Doc: Error taxonomy for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `SecurityViolation` (class, line 10) `class SecurityViolation(PermissionError)`
  - `ErrorCode` (class, line 14) `class ErrorCode(IntEnum)`
  - `LazyOwnError` (class, line 62) `class LazyOwnError(Exception)`
  - `ConfigError` (class, line 82) `class ConfigError(LazyOwnError)`
  - `TargetError` (class, line 89) `class TargetError(LazyOwnError)`
  - `AuthError` (class, line 96) `class AuthError(LazyOwnError)`
  - `ToolError` (class, line 103) `class ToolError(LazyOwnError)`
  - `PayloadError` (class, line 110) `class PayloadError(LazyOwnError)`
  - `DatabaseError` (class, line 117) `class DatabaseError(LazyOwnError)`
  - `NetworkError` (class, line 124) `class NetworkError(LazyOwnError)`
  - `PermissionError` (class, line 131) `class PermissionError(LazyOwnError)`
  - `ValidationError` (class, line 138) `class ValidationError(LazyOwnError)`
  - `__init__` (method, line 65) `def __init__(self, message, error_code)`
  - `to_dict` (method, line 70) `def to_dict(self)`
  - `__str__` (method, line 78) `def __str__(self)`
  - `__init__` (method, line 85) `def __init__(self, message, error_code)`
  - `__init__` (method, line 92) `def __init__(self, message, error_code)`
  - `__init__` (method, line 99) `def __init__(self, message, error_code)`
  - `__init__` (method, line 106) `def __init__(self, message, error_code)`
  - `__init__` (method, line 113) `def __init__(self, message, error_code)`
  - `__init__` (method, line 120) `def __init__(self, message, error_code)`
  - `__init__` (method, line 127) `def __init__(self, message, error_code)`
  - `__init__` (method, line 134) `def __init__(self, message, error_code)`
  - `__init__` (method, line 141) `def __init__(self, message, error_code)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/enum.py)
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/paths.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hardening_round.py)

## core/hardening.py
- Doc: Centralized security hardening utilities for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `reject_option_injection` (function, line 99) `def reject_option_injection(argv)`
  - `terminal_env` (function, line 118) `def terminal_env(base)`
  - `safe_subprocess_run` (function, line 140) `def safe_subprocess_run(argv)`
  - `safe_clipboard_copy` (function, line 197) `def safe_clipboard_copy(content)`
  - `validate_network_cidr` (function, line 233) `def validate_network_cidr(cidr)`
  - `validate_port_spec` (function, line 245) `def validate_port_spec(ports)`
  - `validate_host` (function, line 261) `def validate_host(host)`
  - `defused_xml_parse` (function, line 281) `def defused_xml_parse(source)`
- Depends on: [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/errors.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/host_policy.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/paths.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_exec.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/text.py), [`core/tls.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/tls.py)
- Imported by: [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/anti_forensics.py), [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/cloud.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exfiltration.py), [`cli/commands/lateral.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lateral.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_poc.py), [`cli/commands/nethelpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/nethelpers.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/persist.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pivoting.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/http.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_subprocess.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyc2/blueprints/compliance.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/compliance.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/phishing/campaigns.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_cli.py), [`modules/behavior_id.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/behavior_id.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/db.py), [`modules/domain_dominance.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/domain_dominance.py), [`modules/lazy_findings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_findings.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_proxy.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/channel_secrets.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/phishing_orchestrator.py), [`modules/scan_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/scan_brief.py), [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/beacon_dispatch.py), [`modules/websocket_beacon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/websocket_beacon.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/winbox_gym.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/scripts/devtools/core_smoke.py), [`skills/claude_md_orchestrator/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/claude_md_orchestrator/validators.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_host_policy.py), [`tests/test_security_alerts_fix.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_alerts_fix.py), [`tests/test_security_hardening_v3.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_hardening_v3.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_semantics.py), [`tests/test_winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_winbox_gym.py)

## core/host_policy.py
- Doc: Single source of truth for host and network shape validation.
- Layer: business_logic
- Language: py
- Symbols:
  - `rejects_shell_meta` (function, line 41) `def rejects_shell_meta(value)`
  - `is_valid_cidr` (function, line 53) `def is_valid_cidr(value)`
  - `is_valid_host` (function, line 69) `def is_valid_host(value)`
  - `is_file_like` (function, line 94) `def is_file_like(value)`
  - `is_engagement_target` (function, line 112) `def is_engagement_target(value)`
  - `is_world_host` (function, line 136) `def is_world_host(value)`
  - `parse_network` (function, line 164) `def parse_network(value)`
  - `hostname_match` (function, line 179) `def hostname_match(target, entry)`
  - `target_in_scope` (function, line 198) `def target_in_scope(target, entries)`
  - `network_in_scope` (function, line 238) `def network_in_scope(network, entries)`
- Imported by: [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/scope_guard.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/validators.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_consumers.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_surface_diff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_surface_diff.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/command_sanitize.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_finding_integrity.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_host_policy.py)

## core/http.py
- Doc: HTTP and API utilities for the LazyOwn framework.
- Layer: presentation
- Language: py
- Symbols:
  - `_LabTLSAdapter` (class, line 19) `class _LabTLSAdapter(HTTPAdapter)`
  - `lab_tolerant_request` (function, line 47) `def lab_tolerant_request(method, url)`
  - `lab_tolerant_get` (function, line 85) `def lab_tolerant_get(url)`
  - `generate_http_req` (function, line 98) `def generate_http_req(host, port, uri, custom_header, cmd)`
  - `get_banner` (function, line 130) `def get_banner(host, port)`
  - `get_command` (function, line 149) `def get_command(url, lhost)`
  - `send_command` (function, line 167) `def send_command(cmd, url, lhost)`
  - `exploitalert` (function, line 186) `def exploitalert(content)`
  - `packetstormsecurity` (function, line 205) `def packetstormsecurity(content)`
  - `nvddb` (function, line 223) `def nvddb(content)`
  - `scrape_news` (function, line 254) `def scrape_news()`
  - `display_news` (function, line 278) `def display_news(titles, links, scores)`
  - `inject_payloads` (function, line 291) `def inject_payloads(urls, payload_url, request_timeout)`
  - `__init__` (method, line 27) `def __init__(self, ssl_context)`
  - `init_poolmanager` (method, line 36) `def init_poolmanager(self)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py)
- Imported by: [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/session_ops.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`modules/CVE-2023-28432.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/CVE-2023-28432.py), [`modules/web_state.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/web_state.py)

## core/llm_budget.py
- Doc: LLM budget cap and per call token counter.
- Layer: utility
- Language: py
- Symbols:
  - `BudgetExceeded` (class, line 54) `class BudgetExceeded(RuntimeError)`
  - `LLMBackendLike` (class, line 58) `class LLMBackendLike(Protocol)`
  - `ModelPrice` (class, line 69) `class ModelPrice`
  - `BudgetConfig` (class, line 103) `class BudgetConfig`
  - `LedgerEntry` (class, line 132) `class LedgerEntry`
  - `_today_utc` (function, line 150) `def _today_utc(now)`
  - `_now_iso` (function, line 163) `def _now_iso(now)`
  - `BudgetLedger` (class, line 176) `class BudgetLedger`
  - `TokenEstimator` (class, line 268) `class TokenEstimator`
  - `BudgetGuard` (class, line 310) `class BudgetGuard`
  - `BudgetedBackend` (class, line 408) `class BudgetedBackend`
  - `default_model_prices` (function, line 442) `def default_model_prices()`
  - `default_sessions_dir` (function, line 461) `def default_sessions_dir()`
  - `_coerce_bool` (function, line 476) `def _coerce_bool(value, default)`
  - `_coerce_price_table` (function, line 496) `def _coerce_price_table(value)`
  - `_coerce_positive_float` (function, line 520) `def _coerce_positive_float(value, default)`
  - `_coerce_positive_int` (function, line 536) `def _coerce_positive_int(value, default)`
  - `load_budget_config` (function, line 552) `def load_budget_config(payload, sessions_dir)`
  - `read_budget_status` (function, line 585) `def read_budget_status(payload, sessions_dir)`
  - `format_budget_status` (function, line 616) `def format_budget_status(config, ledger)`
  - `_has_required_methods` (function, line 642) `def _has_required_methods(backend)`
  - `wrap_backend_with_budget` (function, line 657) `def wrap_backend_with_budget(backend, config, estimator, model, ledger)`
  - `generate` (method, line 61) `def generate(self, prompt)`
  - `stream_generate` (method, line 63) `def stream_generate(self, prompt)`
  - `complete` (method, line 65) `def complete(self, system, user, max_tokens, temperature)`
  - `from_mapping` (method, line 81) `def from_mapping(cls, data)`
  - `_empty_state` (method, line 189) `def _empty_state(self)`
  - `_load` (method, line 193) `def _load(self)`
  - `_save` (method, line 215) `def _save(self, state)`
  - `_state` (method, line 226) `def _state(self)`
  - `record` (method, line 232) `def record(self, entry)`
  - `spent_today` (method, line 251) `def spent_today(self)`
  - `calls_today` (method, line 256) `def calls_today(self)`
  - `reset` (method, line 261) `def reset(self)`
  - `__init__` (method, line 278) `def __init__(self, encoding_name)`
  - `_load_encoding` (method, line 283) `def _load_encoding(encoding_name)`
  - `count` (method, line 292) `def count(self, text)`
  - `__init__` (method, line 319) `def __init__(self, config, estimator, ledger)`
  - `price_for` (method, line 329) `def price_for(self, model)`
  - `estimate_cost` (method, line 343) `def estimate_cost(self, model, input_tokens, output_tokens)`
  - `estimate_and_check` (method, line 356) `def estimate_and_check(self, prompt, model, output_tokens)`
  - `__init__` (method, line 417) `def __init__(self, inner, guard, model)`
  - `generate` (method, line 422) `def generate(self, prompt)`
  - `stream_generate` (method, line 430) `def stream_generate(self, prompt)`
  - `complete` (method, line 435) `def complete(self, system, user, max_tokens, temperature)`
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/ai.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`skills/mcp_tools/get_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/get_llm_budget.py), [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_budget.py)

## core/llm_key_pool.py
- Doc: Per-backend LLM API key pool with round-robin rotation and quota cooldown.  sapper-v2 keeps a...
- Layer: utility
- Language: py
- Symbols:
  - `_is_real_key` (function, line 39) `def _is_real_key(value)`
  - `_dedupe` (function, line 55) `def _dedupe(keys)`
  - `KeyPool` (class, line 67) `class KeyPool`
  - `_pool_entries` (function, line 179) `def _pool_entries(raw)`
  - `build_from_config` (function, line 208) `def build_from_config(config, pool)`
  - `get_key_pool` (function, line 238) `def get_key_pool()`
  - `refresh_from_config` (function, line 243) `def refresh_from_config(config)`
  - `resolve_pooled_key` (function, line 249) `def resolve_pooled_key(backend, config, fallback)`
  - `note_quota_error` (function, line 274) `def note_quota_error(backend, key)`
  - `__init__` (method, line 76) `def __init__(self, cooldown_sec)`
  - `set_keys` (method, line 88) `def set_keys(self, backend, keys)`
  - `has_pool` (method, line 107) `def has_pool(self, backend)`
  - `size` (method, line 112) `def size(self, backend)`
  - `next_key` (method, line 117) `def next_key(self, backend, now)`
  - `mark_exhausted` (method, line 149) `def mark_exhausted(self, backend, key, now)`
  - `available` (method, line 163) `def available(self, backend, now)`
  - `reset` (method, line 171) `def reset(self)`
- Imported by: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`tests/test_llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_key_pool.py)

## core/masquerade_profiles.py
- Doc: Masquerade profile catalogue: fake-stack behavioral presentation.
- Layer: utility
- Language: py
- Symbols:
  - `MasqueradeProfile` (class, line 113) `class MasqueradeProfile`
  - `resolve_profile` (function, line 214) `def resolve_profile(name)`
  - `profile_names` (function, line 230) `def profile_names()`
  - `shape_headers` (function, line 235) `def shape_headers(profile, headers, keep_handled)`
  - `render_error_body` (function, line 290) `def render_error_body(profile, status)`
  - `http_date` (function, line 308) `def http_date(when)`
  - `status_text` (function, line 327) `def status_text(status)`
  - `render_raw_response` (function, line 332) `def render_raw_response(profile, status, extra_headers, body, when, head_only)`
  - `server_ssl_context` (function, line 381) `def server_ssl_context(profile, certfile, keyfile)`
  - `ssl_cipher_list` (function, line 436) `def ssl_cipher_list(profile)`
  - `tls_min_version` (function, line 448) `def tls_min_version(profile)`
  - `profile_summary` (function, line 460) `def profile_summary(profile)`
  - `strips_server` (method, line 147) `def strips_server(self)`
- Imported by: [`cli/commands/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/masquerade.py), [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/security.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/masquerade.py), [`modules/decoy_api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/decoy_api.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/masquerade_proxy.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py), [`modules/tarpit_maze.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/tarpit_maze.py), [`tests/test_masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_masquerade_profiles.py), [`tests/test_masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_masquerade_proxy.py)

## core/network.py
- Doc: Network primitives for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `parse_ip_mac` (function, line 19) `def parse_ip_mac(input_string)`
  - `create_arp_packet` (function, line 34) `def create_arp_packet(src_mac, src_ip, dst_ip, dst_mac)`
  - `send_packet` (function, line 67) `def send_packet(packet, iface)`
  - `parse_proc_net_file` (function, line 79) `def parse_proc_net_file(file_path)`
  - `get_open_ports` (function, line 106) `def get_open_ports()`
  - `is_port_in_use` (function, line 121) `def is_port_in_use(port, host)`
  - `get_banner` (function, line 135) `def get_banner(ip, port)`
  - `get_network_info` (function, line 155) `def get_network_info()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py)
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py)

## core/param_registry.py
- Doc: Operator-managed parameter registry.
- Layer: utility
- Language: py
- Symbols:
  - `OperatorParam` (class, line 116) `class OperatorParam`
  - `registry_path` (function, line 160) `def registry_path(root)`
  - `normalise_kind` (function, line 174) `def normalise_kind(kind)`
  - `effective_value` (function, line 189) `def effective_value(entry)`
  - `_entry_to_param` (function, line 206) `def _entry_to_param(name, entry)`
  - `load_entries` (function, line 228) `def load_entries(root)`
  - `list_params` (function, line 258) `def list_params(root, include_builtin, keyword)`
  - `create_param` (function, line 293) `def create_param(name, kind, default, description, category, root)`
  - `update_param` (function, line 343) `def update_param(name, default, description, kind, category, root)`
  - `delete_param` (function, line 389) `def delete_param(name, root)`
  - `param_value` (function, line 413) `def param_value(name, root)`
  - `operator_specs` (function, line 427) `def operator_specs(root)`
  - `apply_to_schema` (function, line 439) `def apply_to_schema(root)`
  - `sync_shell_params` (function, line 461) `def sync_shell_params(shell, root)`
  - `_write` (function, line 484) `def _write(entries, root)`
  - `as_entry` (method, line 135) `def as_entry(self)`
  - `to_spec` (method, line 144) `def to_spec(self)`
- Depends on: [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py)
- Imported by: [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/params_ops.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_orchestrator.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/addon_creator.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`skills/mcp_tools/create_param.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/create_param.py), [`skills/mcp_tools/delete_param.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/delete_param.py), [`skills/mcp_tools/list_params.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_params.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_addon.py), [`tests/test_php2shell_poc_addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_poc_addons.py)

## core/parsers.py
- Doc: Shared text kernel for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `strip_ansi` (function, line 15) `def strip_ansi(text)`
- Imported by: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/banner_config.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/discord_c2.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`modules/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_audit.py), [`slack_c2_bot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py), [`telegram_c2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/telegram_c2.py), [`telegram_hermes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/telegram_hermes.py), [`tests/test_single_implementation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_single_implementation.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/paths.py
- Doc: Filesystem path hardening for untrusted inputs.
- Layer: utility
- Language: py
- Symbols:
  - `realpath_within_base` (function, line 31) `def realpath_within_base(base_dir, user_path)`
  - `realpath_contained` (function, line 58) `def realpath_contained(user_path, base_dir)`
  - `safe_path_join` (function, line 82) `def safe_path_join(base_dir, user_path)`
  - `validate_upstream_path` (function, line 103) `def validate_upstream_path(path)`
  - `is_safe_path_segment` (function, line 132) `def is_safe_path_segment(segment)`
  - `is_safe_dir_path` (function, line 153) `def is_safe_dir_path(raw)`
  - `is_safe_yaml_name` (function, line 179) `def is_safe_yaml_name(name)`
  - `safe_join_under` (function, line 198) `def safe_join_under(base_dir, user_path)`
  - `_open_flags` (function, line 225) `def _open_flags(mode)`
  - `safe_open_under` (function, line 249) `def safe_open_under(base_dir, user_path, mode)`
  - `sanitize_filename` (function, line 270) `def sanitize_filename(filename, max_length)`
- Depends on: [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/errors.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_rbac.py), [`modules/llm_yaml_repair.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_yaml_repair.py), [`modules/session_index.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/session_index.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hardening_round.py)


Next: [KB_core_p2.md](Agent-KB_core_p2)
