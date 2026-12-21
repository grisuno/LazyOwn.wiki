# Subsystem: core (page 2 of 2)
Previous: [KB_core.md](Agent-KB_core)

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
- Imported by: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`tests/test_llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_key_pool.py)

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
- Imported by: [`cli/commands/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/masquerade.py), [`core/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/security.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/masquerade.py), [`modules/decoy_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/decoy_api.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/tarpit_maze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tarpit_maze.py), [`tests/test_c2_health_probe.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_health_probe.py), [`tests/test_masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_masquerade_profiles.py), [`tests/test_masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_masquerade_proxy.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)
- Imported by: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py)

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
- Depends on: [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py)
- Imported by: [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_orchestrator.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/addon_creator.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`skills/mcp_tools/create_param.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/create_param.py), [`skills/mcp_tools/delete_param.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/delete_param.py), [`skills/mcp_tools/list_params.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/list_params.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_orchestrator.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_php2shell_addon.py), [`tests/test_php2shell_poc_addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_php2shell_poc_addons.py)

## core/parsers.py
- Doc: Shared text kernel for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `strip_ansi` (function, line 15) `def strip_ansi(text)`
- Imported by: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py), [`lazyc2/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/bots.py), [`modules/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_audit.py), [`slack_c2_bot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py), [`telegram_c2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/telegram_c2.py), [`telegram_hermes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/telegram_hermes.py), [`tests/test_single_implementation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_single_implementation.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
- Depends on: [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cred.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evidence_store.py), [`modules/lab_artifacts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_artifacts.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py), [`modules/llm_yaml_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_yaml_repair.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`modules/session_index.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_index.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_hardening_round.py)

## core/payload_schema.py
- Doc: Declarative schema and validation for `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)`.
- Layer: utility
- Language: py
- Symbols:
  - `FieldKind` (class, line 96) `class FieldKind(StrEnum)`
  - `Severity` (class, line 115) `class Severity(StrEnum)`
  - `FieldSpec` (class, line 124) `class FieldSpec`
  - `ValidationIssue` (class, line 166) `class ValidationIssue`
  - `_validate_string` (function, line 189) `def _validate_string(value)`
  - `_validate_int` (function, line 195) `def _validate_int(value)`
  - `_validate_port` (function, line 209) `def _validate_port(value)`
  - `_validate_bool` (function, line 219) `def _validate_bool(value)`
  - `_validate_ip` (function, line 236) `def _validate_ip(value)`
  - `_validate_hostname` (function, line 244) `def _validate_hostname(value)`
  - `_validate_url` (function, line 256) `def _validate_url(value)`
  - `_validate_path` (function, line 264) `def _validate_path(value)`
  - `_validate_interface` (function, line 270) `def _validate_interface(value)`
  - `_value_preview` (function, line 278) `def _value_preview(value, limit)`
  - `_validate_hex` (function, line 283) `def _validate_hex(value)`
  - `_validate_os_id` (function, line 291) `def _validate_os_id(value)`
  - `_validate_json_blob` (function, line 297) `def _validate_json_blob(value)`
  - `_validate_list` (function, line 309) `def _validate_list(value)`
  - `_coerce_list` (function, line 334) `def _coerce_list(raw)`
  - `_validate_opaque` (function, line 348) `def _validate_opaque(_value)`
  - `_validate_fraction` (function, line 352) `def _validate_fraction(value)`
  - `_validate_c2_tls_verify` (function, line 371) `def _validate_c2_tls_verify(value)`
  - `_coerce_int` (function, line 411) `def _coerce_int(raw)`
  - `_coerce_bool` (function, line 426) `def _coerce_bool(raw)`
  - `_spec` (function, line 446) `def _spec(name, kind, default, description)`
  - `register_specs` (function, line 2891) `def register_specs(specs)`
  - `unregister_specs` (function, line 2914) `def unregister_specs(keys)`
  - `field_for` (function, line 2932) `def field_for(key)`
  - `coerce_value` (function, line 2937) `def coerce_value(key, raw)`
  - `validate_value` (function, line 2960) `def validate_value(key, value)`
  - `validate_payload` (function, line 3034) `def validate_payload(payload)`
  - `format_issue` (function, line 3069) `def format_issue(issue)`
  - `default_payload` (function, line 3087) `def default_payload()`
  - `categories` (function, line 3095) `def categories()`
  - `_load_operator_specs` (function, line 3107) `def _load_operator_specs()`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py)
- Imported by: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/addon_creator.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/chain_lint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_lint.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/devtools/core_smoke.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/facade.py), [`skills/mcp_tools/set_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/set_config.py), [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_key_resolution.py), [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_audit_remediation.py), [`tests/test_auto_pwn_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_auto_pwn_config.py), [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_config.py), [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_defaults.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_infra_disposable.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_param_registry.py), [`tests/test_payload_native.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_payload_native.py), [`tests/test_payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_payload_schema.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_placeholder_coverage.py), [`tests/test_shell_params_seeding.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_params_seeding.py)

## core/platforms.py
- Doc: Shared target-platform vocabulary.
- Layer: utility
- Language: py
- Imported by: [`cli/exploration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/exploration.py), [`modules/capability_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/capability_manifest.py)

## core/process.py
- Doc: Process and subprocess utilities for the LazyOwn framework.
- Layer: business_logic
- Language: py
- Symbols:
  - `check_go_tool_installed` (function, line 34) `def check_go_tool_installed(tool_name)`
  - `is_binary_present` (function, line 54) `def is_binary_present(binary_name)`
  - `handle_multiple_rhosts` (function, line 68) `def handle_multiple_rhosts(func)`
  - `check_sudo` (function, line 97) `def check_sudo()`
  - `is_package_installed` (function, line 108) `def is_package_installed(package_name)`
  - `_print_run_command_status` (function, line 124) `def _print_run_command_status(command, elapsed, exit_code)`
  - `run_command` (function, line 148) `def run_command(command, timeout)`
  - `register_command_observer` (function, line 235) `def register_command_observer(observer)`
  - `_notify_command_observers` (function, line 261) `def _notify_command_observers(command, exit_code)`
  - `ensure_tmux_session` (function, line 277) `def ensure_tmux_session(session_name)`
  - `activate_server` (function, line 295) `def activate_server(httpd, url, lhost)`
  - `wrapper` (function, line 82) `def wrapper(self)`
  - `_record` (function, line 195) `def _record(line)`
  - `_drain_stderr` (function, line 200) `def _drain_stderr()`
  - `_unsubscribe` (function, line 251) `def _unsubscribe()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py)
- Imported by: [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/caldera.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mobile_macos.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_purple.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`modules/lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exploit.py), [`modules/lazy_verify.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_verify.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/facade.py), [`static/js/particles.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/particles.js), [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/vis-network.min.js), [`tests/test_lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_exploit.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

## core/profiles.py
- Doc: Runtime profiles: ``light`` vs ``full`` installations.
- Layer: utility
- Language: py
- Symbols:
  - `active_profile` (function, line 40) `def active_profile()`
  - `is_light` (function, line 59) `def is_light()`
  - `specs_for_profile` (function, line 64) `def specs_for_profile(specs)`
- Imported by: [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/doctor.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`tests/test_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_profiles.py)

## core/prompt.py
- Doc: Prompt builder for LazyOwn CLI and C2 dashboard banner.
- Layer: utility
- Language: py
- Symbols:
  - `_load_prompt_payload` (function, line 17) `def _load_prompt_payload()`
  - `get_git_info` (function, line 35) `def get_git_info()`
  - `get_venv_info` (function, line 60) `def get_venv_info()`
  - `get_kernel` (function, line 68) `def get_kernel()`
  - `get_terminal_size` (function, line 78) `def get_terminal_size()`
  - `get_local_ips` (function, line 87) `def get_local_ips()`
  - `copy2clip` (function, line 109) `def copy2clip(text)`
  - `getprompt` (function, line 127) `def getprompt()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- Imported by: [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py)

## core/protocols.py
- Doc: Stable structural interfaces (PEP 544 ``Protocol``) for high-level orchestration.
- Layer: utility
- Language: py
- Symbols:
  - `Selector` (class, line 18) `class Selector(Protocol)`
  - `LLMBackend` (class, line 38) `class LLMBackend(Protocol)`
  - `MemoryStore` (class, line 52) `class MemoryStore(Protocol)`
  - `BridgeCatalog` (class, line 63) `class BridgeCatalog(Protocol)`
  - `OutcomeEvaluator` (class, line 71) `class OutcomeEvaluator(Protocol)`
  - `C2Message` (class, line 85) `class C2Message`
  - `C2Channel` (class, line 100) `class C2Channel(Protocol)`
  - `suggest` (method, line 28) `def suggest(self, target, phase, context)`
  - `complete` (method, line 41) `def complete(self, system, user, max_tokens, temperature)`
  - `put` (method, line 55) `def put(self, key, value)`
  - `get` (method, line 57) `def get(self, key, default)`
  - `search` (method, line 59) `def search(self, query, k)`
  - `filter` (method, line 66) `def filter(self, phase, os_id)`
  - `evaluate` (method, line 74) `def evaluate(self, command, output, target, phase)`
  - `send` (method, line 110) `def send(self, text)`
  - `poll` (method, line 113) `def poll(self)`
- Imported by: [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_channels/base.py), [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_channels/discord.py), [`modules/c2_channels/slack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_channels/slack.py), [`modules/c2_channels/telegram.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_channels/telegram.py), [`tests/_c2_channel_fakes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/_c2_channel_fakes.py), [`tests/test_c2_channels.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_channels.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core.py)

## core/safe_console.py
- Doc: Terminal-safe Rich console factory.
- Layer: utility
- Language: py
- Symbols:
  - `supports_unicode` (function, line 33) `def supports_unicode()`
  - `get_console` (function, line 42) `def get_console()`
  - `panel_box` (function, line 52) `def panel_box()`
  - `milestone_glyph` (function, line 57) `def milestone_glyph(state)`
  - `progress_bar` (function, line 67) `def progress_bar(ratio, width)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/autosuggest.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/ops_commands.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tips_engine.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_progress.py), [`tests/test_safe_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_safe_console.py)

## core/safe_exec.py
- Doc: Centralized safe command execution for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `_new_session_enabled` (function, line 37) `def _new_session_enabled()`
  - `CommandInjectionError` (class, line 67) `class CommandInjectionError(PermissionError)`
  - `UrlValidationError` (class, line 71) `class UrlValidationError(PermissionError)`
  - `needs_shell` (function, line 75) `def needs_shell(command)`
  - `safe_system` (function, line 92) `def safe_system(command)`
  - `_kill_process_tree` (function, line 129) `def _kill_process_tree(process, group)`
  - `_drain_pipe` (function, line 162) `def _drain_pipe(stream, deadline)`
  - `_communicate_group_managed` (function, line 202) `def _communicate_group_managed(process, timeout, input_data, group)`
  - `safe_run_argv` (function, line 242) `def safe_run_argv(argv)`
  - `resolve_shell_policy` (function, line 311) `def resolve_shell_policy(command)`
  - `safe_run_shell` (function, line 349) `def safe_run_shell(command)`
  - `safe_clear_screen` (function, line 407) `def safe_clear_screen()`
  - `validate_url` (function, line 422) `def validate_url(url)`
  - `safe_git_clone` (function, line 449) `def safe_git_clone(repo_url, target_dir)`
  - `safe_ip_show` (function, line 483) `def safe_ip_show(interface)`
  - `safe_find_tool` (function, line 520) `def safe_find_tool(name)`
  - `safe_file_read` (function, line 536) `def safe_file_read(path)`
- Imported by: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py), [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_registration.py), [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud.py), [`cli/commands/edr.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/edr.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_poc.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/shellsys.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py), [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api_v1.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/ad_training_lab.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ad_training_lab.py), [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/executor.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/session_manager.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_resolver.py), [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py), [`modules/beacon_mutation/sandbox_linux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox_linux.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/command_executor.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/conditional_hooks.py), [`modules/dns_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dns_beacon.py), [`modules/doh_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/doh_beacon.py), [`modules/edr_targets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/edr_targets.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_engine/execution.py), [`modules/lab_artifacts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_artifacts.py), [`modules/lazy_feeds/stock.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/stock.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/lazy_osinfer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_osinfer.py), [`modules/lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyshortener.py), [`modules/loop/beacon_pivot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/beacon_pivot.py), [`modules/macos_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/macos_gym.py), [`modules/metasploitable_migrations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/metasploitable_migrations.py), [`modules/mrhyde_deploy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mrhyde_deploy.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/payload_native.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/php2shell_rce.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ttpscope_bridge.py), [`modules/virtualbox_migrations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/virtualbox_migrations.py), [`modules/websocket_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/websocket_beacon.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/winbox_gym.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_atomic_exploit_bridge.py), [`tests/test_executor_kernel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_executor_kernel.py), [`tests/test_exploit_engine_target_io.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploit_engine_target_io.py), [`tests/test_group_kill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_group_kill.py), [`tests/test_mrhyde_deploy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mrhyde_deploy.py), [`tests/test_reference_corpus_hygiene.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_reference_corpus_hygiene.py), [`tests/test_safe_shell_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_safe_shell_policy.py), [`tests/test_security_hardening_v4.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_hardening_v4.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_semantics.py)

## core/safe_import.py
- Doc: Fail-closed import of attacker-supplied campaign packages.
- Layer: utility
- Language: py
- Symbols:
  - `is_safe_identifier` (function, line 20) `def is_safe_identifier(name)`
  - `filter_columns` (function, line 32) `def filter_columns(src_columns, dest_columns)`
  - `safe_extract_zip` (function, line 51) `def safe_extract_zip(archive, dest)`
  - `safe_copy_tree` (function, line 93) `def safe_copy_tree(src, dest)`
- Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py), [`tests/test_campaign_import_safety.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_import_safety.py)

## core/safe_subprocess.py
- Doc: Safe subprocess runner for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `ShellNotAllowedError` (class, line 40) `class ShellNotAllowedError(PermissionError)`
  - `SafeRunResult` (class, line 45) `class SafeRunResult`
  - `SafeRunner` (class, line 61) `class SafeRunner`
  - `__init__` (method, line 77) `def __init__(self, audit_log_path)`
  - `run` (method, line 86) `def run(self, argv)`
  - `run_shell` (method, line 118) `def run_shell(self, command)`
  - `_audit` (method, line 189) `def _audit(self, record)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py)
- Imported by: [`tests/test_safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_safe_subprocess.py), [`tests/test_safe_subprocess_behavior.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_safe_subprocess_behavior.py), [`tests/test_security_hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_hardening.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

## core/scheduler.py
- Doc: Centralized task scheduler for the LazyOwn framework.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_TaskInfo` (class, line 41) `class _TaskInfo`
  - `TaskScheduler` (class, line 50) `class TaskScheduler`
  - `get_scheduler` (function, line 285) `def get_scheduler()`
  - `__init__` (method, line 61) `def __init__(self)`
  - `instance` (method, line 73) `def instance(cls)`
  - `start` (method, line 81) `def start(self)`
  - `stop` (method, line 100) `def stop(self)`
  - `schedule_task` (method, line 123) `def schedule_task(self, name, interval_seconds, func)`
  - `schedule_once` (method, line 157) `def schedule_once(self, name, delay_seconds, func)`
  - `cancel_task` (method, line 192) `def cancel_task(self, name)`
  - `list_tasks` (method, line 205) `def list_tasks(self)`
  - `_cancel_internal` (method, line 224) `def _cancel_internal(self, name)`
  - `_schedule_recurring_stdlib` (method, line 238) `def _schedule_recurring_stdlib(self, info)`
  - `_run_once_wrapper` (method, line 254) `def _run_once_wrapper(self, name, func)`
  - `_run_stdlib_loop` (method, line 268) `def _run_stdlib_loop(self)`
  - `_wrapper` (function, line 241) `def _wrapper()`
  - `_wrapper` (function, line 257) `def _wrapper()`
- Depends on: [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/browser_sync_extension/background.js)

## core/scope_guard.py
- Doc: Authorization scope guard for offensive command execution.
- Layer: utility
- Language: py
- Symbols:
  - `ScopeMode` (class, line 90) `class ScopeMode(StrEnum)`
  - `ScopeDecision` (class, line 125) `class ScopeDecision`
  - `build_offensive_commands` (function, line 147) `def build_offensive_commands(command_categories)`
  - `normalize_scope` (function, line 163) `def normalize_scope(entries)`
  - `_parse_ip` (function, line 195) `def _parse_ip(value)`
  - `_parse_network` (function, line 202) `def _parse_network(value)`
  - `_hostname_match` (function, line 209) `def _hostname_match(target, entry)`
  - `target_in_scope` (function, line 218) `def target_in_scope(target, entries)`
  - `target_in_deny` (function, line 254) `def target_in_deny(target, entries)`
  - `network_in_scope` (function, line 271) `def network_in_scope(network, entries)`
  - `network_denied` (function, line 289) `def network_denied(network, entries)`
  - `ScopeGuard` (class, line 314) `class ScopeGuard`
  - `from_value` (method, line 105) `def from_value(cls, value)`
  - `__init__` (method, line 323) `def __init__(self, scope_entries, mode, is_offensive, deny_entries)`
  - `evaluate` (method, line 347) `def evaluate(self, command, target)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pivoting.py), [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_guard.py), [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_shell.py), [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`skills/mcp_tools/auto_pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/auto_pwn.py)

## core/secret_env.py
- Doc: Secret environment isolation for agent shell subprocesses.
- Layer: infrastructure
- Language: py
- Symbols:
  - `is_secret_env_name` (function, line 57) `def is_secret_env_name(name)`
  - `secret_env_names_in` (function, line 78) `def secret_env_names_in(environment)`
  - `scrubbed_environment` (function, line 94) `def scrubbed_environment(environment, keep)`
- Imported by: [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`tests/test_secret_env.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_secret_env.py)

## core/secrets.py
- Doc: Secret storage, sealing and credential environment handling.
- Layer: utility
- Language: py
- Symbols:
  - `require_encryption_key` (function, line 25) `def require_encryption_key(env_key, secret_file)`
  - `build_sshpass_command` (function, line 53) `def build_sshpass_command(password, ssh_args)`
  - `set_sshpass_env` (function, line 82) `def set_sshpass_env(password)`
  - `store_secret_owner_only` (function, line 101) `def store_secret_owner_only(path, text)`
  - `_seal_key` (function, line 136) `def _seal_key(sessions_dir)`
  - `seal_secret` (function, line 150) `def seal_secret(plaintext)`
  - `unseal_secret` (function, line 185) `def unseal_secret(stored)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py)
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/auto_crypto.py), [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py), [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/c2_session.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/persist.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/phishing_wizard.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/addons.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/services.py), [`lazyc2/security/token_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/token_gate.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/session_manager.py), [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_pivot.py), [`modules/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_creator.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`modules/beacon_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_protocol.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/browser_sync.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_agent.py), [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_approval.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cli_auth.py), [`modules/dga.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dga.py), [`modules/e2e_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/e2e_beacon.py), [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evasion_engine.py), [`modules/gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_registry.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py), [`modules/lab_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_runtime.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_oob.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py), [`modules/lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_sentinel.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/php2shell_rce.py), [`modules/webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/webshell_session.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/aci_planner.py), [`skills/lazyown_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_campaign.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py), [`tests/test_aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_aci_planner.py), [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_auto_crypto_fallback.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_hardening_round.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

## core/security.py
- Doc: Security helpers for LazyOwn — anti-debug, certificate generation.
- Layer: utility
- Language: py
- Symbols:
  - `anti_debug` (function, line 18) `def anti_debug()`
  - `generate_certificates` (function, line 58) `def generate_certificates(output_dir)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py)

## core/session_secrets.py
- Doc: Session-scoped secret rotation.
- Layer: utility
- Language: py
- Symbols:
  - `rotate_session_secrets` (function, line 38) `def rotate_session_secrets(config_obj, sessions_dir)`
  - `_rekey_sealed_credentials` (function, line 78) `def _rekey_sealed_credentials(payload, old_key, new_key)`
  - `ensure_session_secrets` (function, line 118) `def ensure_session_secrets(config_obj, rotate, sessions_dir)`
  - `_valid_session_token` (function, line 152) `def _valid_session_token(value, hex_len)`
  - `_mirror` (function, line 161) `def _mirror(config_obj, aes_hex, rat_key, session_magic)`
- Depends on: [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/shellsys.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_agent.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`tests/test_session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_secrets.py)

## core/terminal_guard.py
- Doc: Terminal state guard for interactive automation.
- Layer: utility
- Language: py
- Symbols:
  - `_tty_fd` (function, line 33) `def _tty_fd()`
  - `emit_restore_sequences` (function, line 44) `def emit_restore_sequences()`
  - `apply_stty_sane` (function, line 65) `def apply_stty_sane()`
  - `TerminalGuard` (class, line 76) `class TerminalGuard`
  - `__init__` (method, line 88) `def __init__(self)`
  - `__enter__` (method, line 94) `def __enter__(self)`
  - `__exit__` (method, line 107) `def __exit__(self)`
  - `restore` (method, line 111) `def restore(self)`
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## core/text.py
- Doc: Text hardening: HTML escaping, emoji detection and secret redaction.
- Layer: utility
- Language: py
- Symbols:
  - `escape_html_content` (function, line 58) `def escape_html_content(value)`
  - `escape_powershell_single_quoted` (function, line 70) `def escape_powershell_single_quoted(value)`
  - `_is_emoji_codepoint` (function, line 82) `def _is_emoji_codepoint(code)`
  - `contains_emoji` (function, line 90) `def contains_emoji(text)`
  - `iter_emoji_spans` (function, line 105) `def iter_emoji_spans(text)`
  - `redact_text` (function, line 121) `def redact_text(text)`
  - `redact_secrets` (function, line 143) `def redact_secrets(text)`
  - `redact_command_line` (function, line 164) `def redact_command_line(text)`
  - `_mask` (function, line 132) `def _mask(match)`
- Imported by: [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/phishing_wizard.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py), [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/doctor.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/exploration_view.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_orchestrator.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/ops_commands.py), [`cli/orchestrator_assets_chains.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_chains.py), [`cli/orchestrator_assets_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_config.py), [`cli/orchestrator_assets_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_playbooks.py), [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/protips.py), [`cli/purple_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/purple_tui.py), [`cli/session_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/session_brief.py), [`cli/splash.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/splash.py), [`cli/style.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/style.py), [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/surface_tui.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/toast_bus.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyhoneypot.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py), [`modules/lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exploit.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_progress.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/phishing_orchestrator.py), [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/app.py), [`static/js/bootstrap-4.5.2.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js), [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/html2pdf.bundle.min.js), [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/jquery-3.5.1.slim.min.js), [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/select2-4.1.0.min.js), [`tests/test_tui_themes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_tui_themes.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

## core/text_utils.py
- Doc: Shared text helpers for terminal surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `truncate_text` (function, line 10) `def truncate_text(value, max_len, marker)`
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/autosuggest.py), [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/graph_overlay.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette_command.py), [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette_overlay.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/toast_bus.py)

## core/tls.py
- Doc: TLS context policies for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `tls_secure_context` (function, line 24) `def tls_secure_context(extra_ca)`
  - `tls_lab_unverified_allowed` (function, line 46) `def tls_lab_unverified_allowed(host)`
  - `tls_lab_fallback_context` (function, line 73) `def tls_lab_fallback_context()`
- Imported by: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)

## core/urls.py
- Doc: URL validation for network-only fetches.  :func:`core.safe_exec.validate_url` is deliberately...
- Layer: utility
- Language: py
- Symbols:
  - `validate_fetch_url` (function, line 18) `def validate_fetch_url(url)`
- Imported by: [`modules/lazy_feeds/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/http.py), [`modules/lazy_feeds/spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/spec.py)

## core/validators.py
- Doc: Input validators for runtime configuration values.
- Layer: utility
- Language: py
- Symbols:
  - `check_rhost` (function, line 26) `def check_rhost(rhost)`
  - `check_lhost` (function, line 40) `def check_lhost(lhost)`
  - `check_lport` (function, line 54) `def check_lport(lport)`
  - `check_port` (function, line 64) `def check_port(port, name)`
  - `require_rhost` (function, line 77) `def require_rhost(params)`
  - `require_lhost` (function, line 94) `def require_lhost(params)`
  - `require_lport` (function, line 107) `def require_lport(params)`
  - `require_rport` (function, line 120) `def require_rport(params)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py)
- Imported by: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/active_directory.py), [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mobile_macos.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_host_policy.py), [`tests/test_input_fuzz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_input_fuzz.py), [`tests/test_require_guards.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_require_guards.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

