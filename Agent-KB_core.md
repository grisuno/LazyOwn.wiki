# Subsystem: core (page 1 of 2)
Pages: [KB_core.md](Agent-KB_core), [KB_core_p2.md](Agent-KB_core_p2)

## core/__init__.py
- Doc: Core primitives for the LazyOwn framework.
- Layer: utility
- Language: py
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/dependencies.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py), [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py), [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py), [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/parsers.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py)
- Imported by: [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_guard.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cli_auth.py), [`tests/test_adb_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_adb_surface.py), [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_auto_crypto_fallback.py), [`tests/test_c2_keyring_kdf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_keyring_kdf.py), [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_defaults.py), [`tests/test_credential_file_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_credential_file_repair.py), [`tests/test_credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_credential_vault.py), [`tests/test_crypto_keyring_quiet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_crypto_keyring_quiet.py), [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_budget.py), [`tests/test_single_implementation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_single_implementation.py)

## core/addon_args.py
- Doc: Generic pass-through arguments for lazyaddons: ``--argN`` to ``{argN}``.
- Layer: utility
- Language: py
- Symbols:
  - `is_arg_name` (function, line 41) `def is_arg_name(name)`
  - `extract_cli_args` (function, line 56) `def extract_cli_args(tokens)`
  - `render_command` (function, line 98) `def render_command(template, ctx, cli_args, defaults, quote_classic)`
  - `_resolve` (function, line 140) `def _resolve(name)`
  - `_sub_double` (function, line 146) `def _sub_double(match)`
  - `_sub_single` (function, line 151) `def _sub_single(match)`
  - `_drop_unresolved` (function, line 162) `def _drop_unresolved(tokens)`
- Imported by: [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_registration.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/addon_creator.py), [`lazyc2/tools_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/tools_registry.py), [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/plugin_loader.py), [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args.py), [`tests/test_addon_args_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args_contract.py), [`tests/test_addon_migration_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_migration_parity.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_placeholder_coverage.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api.py), [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_authz.py), [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_v1.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_api.py)

## core/atomic_store.py
- Doc: Shared atomic file primitives for the loop's small JSON and blob stores.
- Layer: data_access
- Language: py
- Symbols:
  - `_unique_tmp` (function, line 36) `def _unique_tmp(path)`
  - `_ensure_parent` (function, line 42) `def _ensure_parent(path)`
  - `_fsync_directory` (function, line 52) `def _fsync_directory(directory)`
  - `write_bytes_atomic` (function, line 66) `def write_bytes_atomic(path, data)`
  - `write_text_atomic` (function, line 92) `def write_text_atomic(path, text)`
  - `file_lock` (function, line 106) `def file_lock(path, timeout)`
  - `update_json` (function, line 176) `def update_json(path, mutate, default)`
  - `_restrict_file` (function, line 210) `def _restrict_file(path)`
  - `save_json` (function, line 218) `def save_json(path, payload)`
  - `load_json` (function, line 239) `def load_json(path, default)`
  - `append_jsonl` (function, line 262) `def append_jsonl(path, rows)`
  - `read_jsonl` (function, line 284) `def read_jsonl(path, limit)`
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/auto_crypto.py), [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/service.py), [`lazyc2/beacons/store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/store.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py), [`modules/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_creator.py), [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_history.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/capability_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/capability_manifest.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_feed.py), [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evidence_store.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guard_rules.py), [`modules/lazy_feeds/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/http.py), [`modules/lazy_feeds/store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/store.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_promptpacks.py), [`modules/lazybeacon_server.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazybeacon_server.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_batch.py), [`modules/loop/action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/action_tools.py), [`modules/loop/codemode_lessons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/codemode_lessons.py), [`modules/loop/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence_store.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/operator_questions.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_records.py), [`modules/loop/traffic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/traffic.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_attribution.py), [`modules/session_cortex.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_cortex.py), [`modules/stub_template_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/stub_template_sync.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py), [`modules/wire_capture.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/wire_capture.py), [`tests/test_file_lock_timeout.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_file_lock_timeout.py)

## core/autonomous.py
- Doc: Autonomous-run mode for the loop engine.
- Layer: utility
- Language: py
- Symbols:
  - `is_autonomous` (function, line 35) `def is_autonomous()`
  - `_guarded_input` (function, line 40) `def _guarded_input(prompt)`
  - `autonomous_mode` (function, line 60) `def autonomous_mode()`
- Imported by: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mcp_bridge.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`tests/test_atomic_headless.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_atomic_headless.py), [`tests/test_cli_command_sets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_command_sets.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## core/c2_keyring.py
- Doc: Encrypted SQLite key history and per-beacon key affinity.
- Layer: utility
- Language: py
- Symbols:
  - `_sessions_dir` (function, line 53) `def _sessions_dir(sessions_dir)`
  - `_db_path` (function, line 65) `def _db_path(sessions_dir)`
  - `_connect` (function, line 77) `def _connect(sessions_dir)`
  - `_vault_salt` (function, line 104) `def _vault_salt(sessions_dir)`
  - `_scrypt_key` (function, line 140) `def _scrypt_key(password, salt)`
  - `_raw_vault_key` (function, line 160) `def _raw_vault_key(directory)`
  - `_vault_keys` (function, line 189) `def _vault_keys(sessions_dir)`
  - `_vault_key` (function, line 219) `def _vault_key(sessions_dir)`
  - `key_id` (function, line 234) `def key_id(key)`
  - `_seal_key` (function, line 246) `def _seal_key(key, vault)`
  - `_open_key` (function, line 260) `def _open_key(ciphertext, vault)`
  - `_open_key_with` (function, line 277) `def _open_key_with(ciphertext, vaults)`
  - `remember_key` (function, line 294) `def remember_key(key, sessions_dir)`
  - `candidate_keys` (function, line 335) `def candidate_keys(current_key, sessions_dir, extra_keys)`
  - `remember_client_key` (function, line 384) `def remember_client_key(client_id, key, sessions_dir)`
  - `client_key` (function, line 420) `def client_key(client_id, sessions_dir)`
  - `forget_client_key` (function, line 462) `def forget_client_key(client_id, sessions_dir)`
- Depends on: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py)
- Imported by: [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/e2e_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/e2e_beacon.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py)

## core/claims.py
- Doc: Capability-claim lint: no superlative without linked evidence.
- Layer: utility
- Language: py
- Symbols:
  - `find_unbacked_claims` (function, line 51) `def find_unbacked_claims(text)`
  - `find_absolute_claims` (function, line 94) `def find_absolute_claims(text)`
  - `_first_match` (function, line 107) `def _first_match(patterns, line)`
  - `check_matrix_paths` (function, line 116) `def check_matrix_paths(text, exists)`
  - `_matrix_rows` (function, line 137) `def _matrix_rows(text)`
  - `check_matrix_contract` (function, line 153) `def check_matrix_contract(text, exists)`
- Imported by: [`scripts/check_claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_claims.py), [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py)

## core/cli_session.py
- Doc: Persisted CLI operator session: the identity of the logged-in operator.
- Layer: utility
- Language: py
- Symbols:
  - `read_cli_session` (function, line 24) `def read_cli_session()`
  - `current_operator` (function, line 40) `def current_operator()`
  - `write_cli_session_raw` (function, line 52) `def write_cli_session_raw(data)`
  - `clear_cli_session` (function, line 68) `def clear_cli_session()`
- Imported by: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py)

## core/command_scope.py
- Doc: Single source for the targets a rendered command touches.
- Layer: utility
- Language: py
- Symbols:
  - `operator_side_values` (function, line 47) `def operator_side_values(command)`
  - `_clean_url` (function, line 89) `def _clean_url(raw)`
  - `extract_scope_targets` (function, line 94) `def extract_scope_targets(command)`
  - `command_scope_refusal` (function, line 141) `def command_scope_refusal(command, check_host, check_network)`
  - `payload_scope_refusal` (function, line 179) `def payload_scope_refusal(command)`
  - `_check_host` (function, line 210) `def _check_host(host)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/loop/beacon_itinerary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/beacon_itinerary.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_gating.py), [`tests/test_command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_scope.py)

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
  - `load_and_validate` (function, line 416) `def load_and_validate(path)`
  - `_payload_write_lock` (function, line 468) `def _payload_write_lock(target)`
  - `_env_only_keys` (function, line 504) `def _env_only_keys(payload, previous)`
  - `save_payload` (function, line 533) `def save_payload(payload, path)`
  - `_rat_key_is_valid` (function, line 629) `def _rat_key_is_valid(value)`
  - `ensure_rat_key` (function, line 642) `def ensure_rat_key(config_obj)`
  - `__init__` (method, line 226) `def __init__(self, config_dict, sessions_dir)`
  - `__getattr__` (method, line 235) `def __getattr__(self, name)`
  - `__getitem__` (method, line 238) `def __getitem__(self, key)`
  - `as_params` (method, line 241) `def as_params(self)`
  - `overridden_keys` (method, line 251) `def overridden_keys(self)`
- Depends on: [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/aliases.py), [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/defaults.py), [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dns_exfil.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_poc.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mcp_bridge.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/persist.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pivoting.py), [`cli/commands/purple_team.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/purple_team.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/security.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py), [`cli/commands/ux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ux.py), [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/engagement_hooks.py), [`cli/orchestrator_assets_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_config.py), [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_shell.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/ad_training_lab.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ad_training_lab.py), [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_fallback.py), [`modules/askpass.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/askpass.py), [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/executor.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/session_manager.py), [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_purple.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_config_builder.py), [`modules/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_creator.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/beacon_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_registry.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_profile_engine.py), [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_loop.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cli_auth.py), [`modules/config_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/config_store.py), [`modules/ctf_signalman.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ctf_signalman.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/e2e_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/e2e_beacon.py), [`modules/external_labs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_labs.py), [`modules/goal_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/goal_gate.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guard_rules.py), [`modules/gym_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_cleanup.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/harness.py), [`modules/lab_artifacts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_artifacts.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_agent.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cli_bridge.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/lazy_installer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_installer.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/lazy_sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_sandbox.py), [`modules/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazybox.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_batch.py), [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py), [`modules/loop/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/configurator.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/skills.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/skills.py), [`modules/loop/target_os.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/target_os.py), [`modules/loop/triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triggered_agent.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`modules/macos_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/macos_gym.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py), [`modules/mrhyde_deploy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mrhyde_deploy.py), [`modules/operator_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operator_profiles.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/opsec_scorer.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/payload_native.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/php2shell_rce.py), [`modules/purple_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/purple_sync.py), [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/beacon_dispatch.py), [`modules/webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/webshell_session.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/winbox_gym.py), [`modules/yaml_generator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/yaml_generator.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/facade.py), [`sdk/lazymode/_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/_bootstrap.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/conftest.py), [`tests/test_aes_key_propagation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_aes_key_propagation.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_atomic_exploit_bridge.py), [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_audit_remediation.py), [`tests/test_beacon_lateral.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_lateral.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py), [`tests/test_c2_loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_loop_console.py), [`tests/test_cli_assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_assign.py), [`tests/test_cli_command_sets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_command_sets.py), [`tests/test_command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_scope.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core.py), [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_config.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py), [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_guardrails.py), [`tests/test_gym_cleanup_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_gym_cleanup_policy.py), [`tests/test_gym_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_gym_lifecycle.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_improvements_spec.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_agent.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_orchestrator.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py), [`tests/test_local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_local_llm_profile.py), [`tests/test_loop_action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_action_tools.py), [`tests/test_loop_apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_apt_distil.py), [`tests/test_loop_artex_ports.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_artex_ports.py), [`tests/test_loop_codemode_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_codemode_repair.py), [`tests/test_loop_configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_configurator.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_decision_log.py), [`tests/test_loop_destructive.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_destructive.py), [`tests/test_loop_deterministic_first.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deterministic_first.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deterministic_mode.py), [`tests/test_loop_goal_proof.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_goal_proof.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness.py), [`tests/test_loop_lazymode_first.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lazymode_first.py), [`tests/test_loop_llm_profile_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_profile_surface.py), [`tests/test_loop_llm_rotation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_rotation.py), [`tests/test_loop_model_retry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_model_retry.py), [`tests/test_loop_planner_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_planner_contract.py), [`tests/test_loop_planner_dedupe.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_planner_dedupe.py), [`tests/test_loop_skill_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_skill_registry.py), [`tests/test_loop_supervision.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_supervision.py), [`tests/test_loop_technique_deterministic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_technique_deterministic.py), [`tests/test_loop_text_tool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_text_tool.py), [`tests/test_mrhyde_deploy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mrhyde_deploy.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_yaml.py), [`tests/test_payload_write_lock.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_payload_write_lock.py), [`tests/test_php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_php2shell_rce.py), [`tests/test_planner_initial_access.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_planner_initial_access.py), [`tests/test_rendered_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_rendered_commands.py), [`tests/test_session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_secrets.py), [`tests/test_shell_params_seeding.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_params_seeding.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py), [`tests/test_target_os.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_target_os.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
- Imported by: [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_explorer.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py), [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/orchestration.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/security.py), [`cli/commands/ux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ux.py), [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/config_status.py), [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/contextual_help.py), [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/doctor.py), [`cli/exploit_advisor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/exploit_advisor.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/exploration_view.py), [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/protips.py), [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_shell.py), [`cli/session_resumer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/session_resumer.py), [`cli/shell_scripts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/shell_scripts.py), [`cli/splash.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/splash.py), [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/surface_tui.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/toast_bus.py), [`cli/tutorial.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tutorial.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/error_advice.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py), [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`core/safe_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/advisory_feeds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/advisory_feeds.py), [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_playbooks.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py), [`modules/ia_code_analysis.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ia_code_analysis.py), [`modules/ia_logs_analysis.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ia_logs_analysis.py), [`modules/ia_network_analysis.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ia_network_analysis.py), [`modules/lilsplunky.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lilsplunky.py), [`modules/listener_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/listener_manager.py), [`modules/llm_yaml_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_yaml_repair.py), [`modules/loop/gym_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/gym_context.py), [`modules/loop/launch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/launch.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py), [`modules/privesc_predictor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/privesc_predictor.py), [`scripts/key.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/key.py), [`tests/test_console_stdio.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_console_stdio.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core.py), [`tests/test_exploration_and_addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploration_and_addons.py), [`tests/test_lazy_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_parity.py), [`tests/test_loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_progress.py), [`tests/test_scope_guard_integration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_scope_guard_integration.py), [`tests/test_session_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_brief.py), [`tests/test_toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_toast_bus.py), [`tests/test_tui_splash.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_tui_splash.py), [`tests/test_tui_style.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_tui_style.py), [`tests/test_tui_themes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_tui_themes.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
  - `is_sealed_value` (function, line 142) `def is_sealed_value(value)`
  - `read_credentials_file` (function, line 154) `def read_credentials_file(path, repair)`
  - `unseal_soft` (function, line 198) `def unseal_soft(sealed, key)`
  - `_unseal_keys` (function, line 226) `def _unseal_keys(key)`
  - `unseal_strict` (function, line 256) `def unseal_strict(sealed, key)`
  - `seal_payload` (function, line 291) `def seal_payload(payload, key)`
  - `unseal_payload` (function, line 314) `def unseal_payload(payload, key)`
  - `rotate_aes_key` (function, line 336) `def rotate_aes_key(payload, current_key)`
  - `generate_secure_defaults` (function, line 365) `def generate_secure_defaults()`
- Depends on: [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`cli/commands/scan.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/scan.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/security.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`tests/test_credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_credential_vault.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_handoff.py)

## core/crypto.py
- Doc: Symmetric primitives used by the framework.
- Layer: utility
- Language: py
- Symbols:
  - `_warn_once` (function, line 39) `def _warn_once(tag, message)`
  - `_read_secret_file` (function, line 47) `def _read_secret_file(path)`
  - `_write_secret_file` (function, line 59) `def _write_secret_file(path, value)`
  - `_ensure_secret_backup` (function, line 74) `def _ensure_secret_backup(secret_path, value)`
  - `machine_secret` (function, line 85) `def machine_secret(sessions_dir, create)`
  - `_keyring_secret` (function, line 171) `def _keyring_secret(create)`
  - `resolve_master_password` (function, line 208) `def resolve_master_password(sessions_dir)`
  - `candidate_master_passwords` (function, line 268) `def candidate_master_passwords(sessions_dir)`
  - `legacy_master_password` (function, line 311) `def legacy_master_password(operator)`
  - `generate_salt` (function, line 330) `def generate_salt(length)`
  - `derive_key` (function, line 342) `def derive_key(password, salt)`
  - `derive_key_legacy` (function, line 373) `def derive_key_legacy(password, salt)`
  - `xor_encrypt_decrypt` (function, line 404) `def xor_encrypt_decrypt(data, key)`
  - `generate_xor_key` (function, line 420) `def generate_xor_key(length)`
  - `AESencrypt` (function, line 434) `def AESencrypt(plaintext, key)`
  - `AESdecrypt` (function, line 458) `def AESdecrypt(data, key)`
  - `dropFile` (function, line 490) `def dropFile(key, ciphertext)`
- Depends on: [`core/cli_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/auto_crypto.py), [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/channel_secrets.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/phishing_orchestrator.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_auto_crypto_fallback.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

## core/cve_ids.py
- Doc: Canonical CVE identifier pattern.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_cve` (function, line 17) `def normalize_cve(value)`
  - `is_cve_id` (function, line 30) `def is_cve_id(value)`
  - `extract_cve_ids` (function, line 42) `def extract_cve_ids(text)`
- Imported by: [`modules/lazy_feeds/intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/intel.py), [`modules/lazy_feeds/parsers/attack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/attack.py), [`modules/lazy_feeds/parsers/epss.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/epss.py), [`modules/lazy_feeds/parsers/exploitdb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/exploitdb.py), [`modules/lazy_feeds/parsers/kev.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/kev.py), [`modules/lazy_feeds/parsers/metasploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/metasploit.py), [`modules/lazy_feeds/parsers/nuclei.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/nuclei.py), [`modules/lazy_feeds/parsers/osv.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/osv.py), [`modules/lazy_feeds/parsers/pocgithub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/pocgithub.py), [`modules/lazy_feeds/parsers/vulhub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/vulhub.py), [`modules/lazy_feeds/stock.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/stock.py)

## core/deadline.py
- Doc: Hard wall-clock deadline around a blocking call.
- Layer: utility
- Language: py
- Symbols:
  - `bounded_call` (function, line 16) `def bounded_call(call, timeout_sec)`
  - `_runner` (function, line 28) `def _runner()`
- Imported by: [`modules/lazy_feeds/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/http.py)

## core/defaults.py
- Doc: Build-time default constants loaded from `[`config/defaults.toml`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/config/defaults.toml)`.
- Layer: utility
- Language: py
- Symbols:
  - `load_defaults` (function, line 23) `def load_defaults(path)`
  - `clear_cache` (function, line 46) `def clear_cache()`
  - `get` (function, line 51) `def get(section, key, default)`
  - `default_lport` (function, line 65) `def default_lport()`
  - `default_rport` (function, line 74) `def default_rport()`
  - `rockyou_wordlist` (function, line 83) `def rockyou_wordlist()`
  - `common_wordlists` (function, line 92) `def common_wordlists()`
  - `sessions_dir` (function, line 102) `def sessions_dir()`
- Imported by: [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cred.py), [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/defaults.py), [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_engine/execution.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hash_cracker.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/payload_native.py), [`tests/test_security_codeql_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_codeql_batch.py)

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
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`modules/advisory_feeds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/advisory_feeds.py), [`tests/test_dependencies.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_dependencies.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)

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
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py)
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evidence_store.py), [`modules/lab_artifacts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_artifacts.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_hardening_round.py)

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
- Depends on: [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py), [`core/tls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/tls.py)
- Imported by: [`cli/commands/android.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py), [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py), [`cli/commands/lateral.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lateral.py), [`cli/commands/nethelpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/nethelpers.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/persist.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pivoting.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/compliance.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/compliance.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/behavior_id.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/behavior_id.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/domain_dominance.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/domain_dominance.py), [`modules/lazy_findings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_findings.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_proxy.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/channel_secrets.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/phishing_orchestrator.py), [`modules/scan_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/scan_brief.py), [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/beacon_dispatch.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/winbox_gym.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/devtools/core_smoke.py), [`skills/claude_md_orchestrator/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/claude_md_orchestrator/validators.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_host_policy.py), [`tests/test_security_alerts_fix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_alerts_fix.py), [`tests/test_security_hardening_v3.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_hardening_v3.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_semantics.py), [`tests/test_winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_winbox_gym.py)

## core/history.py
- Doc: Persistent cmd2 shell history: one path resolver and one reader.
- Layer: utility
- Language: py
- Symbols:
  - `history_path` (function, line 27) `def history_path()`
  - `read_history` (function, line 45) `def read_history(path, max_entries)`
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/professional_report.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/professional_report.py), [`tests/test_cli_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_history.py)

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
- Imported by: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_consumers.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_surface_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_surface_diff.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_sanitize.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_finding_integrity.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_host_policy.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)
- Imported by: [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`modules/CVE-2023-28432.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/CVE-2023-28432.py), [`modules/web_state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/web_state.py)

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
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`skills/mcp_tools/get_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/get_llm_budget.py), [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_budget.py)


Next: [KB_core_p2.md](Agent-KB_core_p2)
