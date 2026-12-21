# Subsystem: tests (page 7 of 39)
Previous: [KB_tests_p6.md](Agent-KB_tests_p6)

## tests/test_c2_dns_server.py
- Doc: Tests for lazyc2/dns_server.py - C2 DNS zone resolver and TCP bridge.
- Layer: testing
- Language: py
- Symbols:
  - `_request` (function, line 21) `def _request(name, qtype)`
  - `_txt_answers` (function, line 25) `def _txt_answers(reply)`
  - `_resolver` (function, line 29) `def _resolver()`
  - `_encoded` (function, line 33) `def _encoded(command)`
  - `TestCommandDNSResolver` (class, line 37) `class TestCommandDNSResolver`
  - `TestLogBindFailure` (class, line 65) `class TestLogBindFailure`
  - `TestStartDnsServer` (class, line 82) `class TestStartDnsServer`
  - `TestTcpBridge` (class, line 126) `class TestTcpBridge`
  - `test_allowed_exec_command` (method, line 38) `def test_allowed_exec_command(self)`
  - `test_refused_exec_command` (method, line 42) `def test_refused_exec_command(self)`
  - `test_multi_label_command_decodes` (method, line 46) `def test_multi_label_command_decodes(self)`
  - `test_unknown_command_family` (method, line 52) `def test_unknown_command_family(self)`
  - `test_fixed_zone_answer_uses_lhost` (method, line 56) `def test_fixed_zone_answer_uses_lhost(self)`
  - `test_unknown_domain_is_nxdomain` (method, line 60) `def test_unknown_domain_is_nxdomain(self)`
  - `test_permission_denied` (method, line 66) `def test_permission_denied(self, caplog)`
  - `test_address_in_use` (method, line 71) `def test_address_in_use(self, caplog)`
  - `test_generic_errno` (method, line 76) `def test_generic_errno(self, caplog)`
  - `_deps` (method, line 83) `def _deps(self)`
  - `test_disabled_never_probes` (method, line 95) `def test_disabled_never_probes(self)`
  - `test_wildcard_refused` (method, line 103) `def test_wildcard_refused(self)`
  - `test_probe_failure` (method, line 106) `def test_probe_failure(self)`
  - `test_success_starts_server` (method, line 109) `def test_success_starts_server(self, monkeypatch)`
  - `test_wildcard_bind_refused` (method, line 127) `def test_wildcard_bind_refused(self, caplog)`
  - `_FakeServer` (class, line 112) `class _FakeServer`
  - `__init__` (method, line 113) `def __init__(self, resolver, port, address)`
  - `start` (method, line 118) `def start(self)`
- Depends on: [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/__init__.py)

## tests/test_c2_emulation_routes.py
- Doc: Emulation blueprint: routes are mounted and delegate to the facade.
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 10) `def _app()`
  - `test_emulation_routes_are_mounted` (function, line 17) `def test_emulation_routes_are_mounted()`
  - `test_unknown_action_is_rejected` (function, line 30) `def test_unknown_action_is_rejected()`
- Depends on: [`lazyc2/blueprints/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/emulation.py)

## tests/test_c2_graphs_blueprint.py
- Doc: Unit tests for the graph/intel blueprint payload pipeline.
- Layer: testing
- Language: py
- Symbols:
  - `app` (function, line 17) `def app()`
  - `test_requested_layout_sanitised` (function, line 36) `def test_requested_layout_sanitised(app, raw, expected)`
  - `test_stage_degrades_on_error` (function, line 41) `def test_stage_degrades_on_error()`
  - `test_graph_payload_composes_all_stages` (function, line 46) `def test_graph_payload_composes_all_stages(app, monkeypatch)`
  - `test_graph_payload_without_summary` (function, line 69) `def test_graph_payload_without_summary(app, monkeypatch)`
  - `test_graph_payload_builder_failure_degrades` (function, line 83) `def test_graph_payload_builder_failure_degrades(app, monkeypatch)`
  - `test_bundle_payload_composes` (function, line 100) `def test_bundle_payload_composes(app, monkeypatch)`
  - `_summary` (function, line 55) `def _summary(graph, sessions_dir)`
  - `_boom` (function, line 90) `def _boom(sessions)`
- Depends on: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py), [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intel_fusion.py)

## tests/test_c2_health_probe.py
- Doc: The C2 health probe must see through the masquerade TLS profile.
- Layer: testing
- Language: py
- Symbols:
  - `_self_signed` (function, line 12) `def _self_signed(tmp_path)`
  - `_HealthHandler` (class, line 44) `class _HealthHandler(BaseHTTPRequestHandler)`
  - `test_probe_handshakes_with_masquerade_tls` (function, line 57) `def test_probe_handshakes_with_masquerade_tls(tmp_path)`
  - `do_GET` (method, line 45) `def do_GET(self)`
  - `log_message` (method, line 53) `def log_message(self)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/backdoor/server.c)

## tests/test_c2_keyring_kdf.py
- Doc: Tests for the salted scrypt key-encryption key in the C2 keyring.
- Layer: testing
- Language: py
- Symbols:
  - `_master_password` (function, line 15) `def _master_password(monkeypatch)`
  - `_archive_rows` (function, line 19) `def _archive_rows(sessions_dir)`
  - `test_scrypt_salt_file_created_0600` (function, line 27) `def test_scrypt_salt_file_created_0600(tmp_path)`
  - `test_key_archived_with_new_kdf_is_readable` (function, line 36) `def test_key_archived_with_new_kdf_is_readable(tmp_path)`
  - `test_legacy_sha256_sealed_row_is_rejected` (function, line 50) `def test_legacy_sha256_sealed_row_is_rejected(tmp_path)`
  - `test_client_pin_survives_reseal` (function, line 77) `def test_client_pin_survives_reseal(tmp_path)`
  - `test_candidate_keys_keeps_current_key` (function, line 89) `def test_candidate_keys_keeps_current_key(tmp_path)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py)

## tests/test_c2_loop_console.py
- Doc: Loop Console surfaces: routes, engine mode and prompt overrides.
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 12) `def _app()`
  - `test_loop_console_pages_are_mounted` (function, line 20) `def test_loop_console_pages_are_mounted()`
  - `test_loop_console_api_routes_are_mounted` (function, line 37) `def test_loop_console_api_routes_are_mounted()`
  - `test_archive_path_rejects_outside_store` (function, line 78) `def test_archive_path_rejects_outside_store(tmp_path, monkeypatch)`
  - `test_archive_path_accepts_inside_store` (function, line 87) `def test_archive_path_accepts_inside_store(tmp_path, monkeypatch)`
  - `test_prompt_override_roundtrip` (function, line 96) `def test_prompt_override_roundtrip(tmp_path, monkeypatch)`
  - `test_prompt_override_rejects_unknown_lane` (function, line 108) `def test_prompt_override_rejects_unknown_lane(tmp_path, monkeypatch)`
  - `test_wrapup_override_roundtrip` (function, line 117) `def test_wrapup_override_roundtrip(tmp_path, monkeypatch)`
  - `test_effective_prompt_honours_override` (function, line 127) `def test_effective_prompt_honours_override(tmp_path, monkeypatch)`
  - `test_loop_engine_mode_defaults_to_harness` (function, line 138) `def test_loop_engine_mode_defaults_to_harness(monkeypatch)`
  - `test_retest_gate_refuses_out_of_scope` (function, line 150) `def test_retest_gate_refuses_out_of_scope(monkeypatch)`
  - `test_retest_gate_allows_in_scope` (function, line 163) `def test_retest_gate_allows_in_scope(monkeypatch)`
  - `test_retest_gate_fails_closed_when_guard_raises` (function, line 175) `def test_retest_gate_fails_closed_when_guard_raises(monkeypatch)`
  - `_BrokenGuard` (class, line 179) `class _BrokenGuard`
  - `__init__` (method, line 180) `def __init__(self, _task_id)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py)

## tests/test_c2_loop_surfaces.py
- Doc: C2 loop surfaces are mounted and validate their inputs.
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 10) `def _app()`
  - `test_loop_surface_routes_are_mounted` (function, line 16) `def test_loop_surface_routes_are_mounted()`
  - `test_unknown_control_action_is_rejected` (function, line 27) `def test_unknown_control_action_is_rejected()`
  - `test_loops_start_forwards_auto_loop_options` (function, line 33) `def test_loops_start_forwards_auto_loop_options(monkeypatch)`
  - `_Manager` (class, line 44) `class _Manager`
  - `start` (method, line 45) `def start(self, spec, operator)`
- Depends on: [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/loops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loops.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py)

## tests/test_c2_operations_blueprints.py
- Doc: Regression tests for the extracted C2 dashboard blueprints.
- Layer: testing
- Language: py
- Symbols:
  - `_basic` (function, line 28) `def _basic(user, password)`
  - `operator_app` (function, line 34) `def operator_app(monkeypatch)`
  - `rendered` (function, line 44) `def rendered(monkeypatch)`
  - `TestOperationsRendering` (class, line 57) `class TestOperationsRendering`
  - `phishing_app` (function, line 113) `def phishing_app(tmp_path, monkeypatch)`
  - `TestStageFileServing` (class, line 127) `class TestStageFileServing`
  - `_capture` (function, line 47) `def _capture(template)`
  - `test_tasks_page_receives_groups_and_noise` (method, line 58) `def test_tasks_page_receives_groups_and_noise(self, operator_app, rendered, monkeypatch)`
  - `test_view_note_passes_note_object` (method, line 68) `def test_view_note_passes_note_object(self, operator_app, rendered, monkeypatch)`
  - `test_notes_post_saves_and_refreshes_session_state` (method, line 74) `def test_notes_post_saves_and_refreshes_session_state(self, operator_app, monkeypatch)`
  - `test_event_config_post_persists_full_event` (method, line 86) `def test_event_config_post_persists_full_event(self, operator_app, monkeypatch)`
  - `_register` (method, line 128) `def _register(self, registry, sessions, filename, active)`
  - `test_registered_allowed_extension_served` (method, line 134) `def test_registered_allowed_extension_served(self, phishing_app)`
  - `test_registered_disallowed_extension_blocked` (method, line 139) `def test_registered_disallowed_extension_blocked(self, phishing_app)`
  - `test_inactive_registration_blocked` (method, line 144) `def test_inactive_registration_blocked(self, phishing_app)`
  - `test_unregistered_session_file_blocked` (method, line 149) `def test_unregistered_session_file_blocked(self, phishing_app)`
  - `test_fixed_stage_file_served` (method, line 154) `def test_fixed_stage_file_served(self, phishing_app)`
  - `test_traversal_rejected` (method, line 159) `def test_traversal_rejected(self, phishing_app)`
  - `test_webserver_report_requires_auth` (method, line 163) `def test_webserver_report_requires_auth(self, phishing_app)`
- Depends on: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py), [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/__init__.py), [`modules/session_state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_state.py)

## tests/test_c2_process_smoke.py
- Doc: Real-process smoke test: spawn lazyc2.py and drive it over HTTP.
- Layer: testing
- Language: py
- Symbols:
  - `_free_port` (function, line 35) `def _free_port()`
  - `_wait_port` (function, line 41) `def _wait_port(port, proc, timeout)`
  - `c2_server` (function, line 55) `def c2_server(tmp_path)`
  - `TestRealC2Process` (class, line 127) `class TestRealC2Process`
  - `test_health_remote_shape` (method, line 128) `def test_health_remote_shape(self, c2_server)`
  - `test_login_then_csrf_command_flow` (method, line 137) `def test_login_then_csrf_command_flow(self, c2_server)`
  - `test_cli_basic_channel_without_token` (method, line 173) `def test_cli_basic_channel_without_token(self, c2_server)`

## tests/test_c2_profile_engine.py
- Doc: Tests for modules/c2_profile_engine.py — TlsProfile, DnsProfile, SmbProfile, WebSocketProfile...
- Layer: testing
- Language: py
- Symbols:
  - `TestTlsProfile` (class, line 34) `class TestTlsProfile`
  - `TestDnsProfile` (class, line 99) `class TestDnsProfile`
  - `TestSmbProfile` (class, line 154) `class TestSmbProfile`
  - `TestWebSocketProfile` (class, line 183) `class TestWebSocketProfile`
  - `TestProfileRotator` (class, line 214) `class TestProfileRotator`
  - `TestProfileValidator` (class, line 291) `class TestProfileValidator`
  - `TestProfileEngine` (class, line 397) `class TestProfileEngine`
  - `test_default_construction` (method, line 35) `def test_default_construction(self)`
  - `test_get_cipher_suites_returns_library_defaults` (method, line 44) `def test_get_cipher_suites_returns_library_defaults(self)`
  - `test_get_cipher_suites_returns_custom_when_set` (method, line 50) `def test_get_cipher_suites_returns_custom_when_set(self)`
  - `test_get_cipher_suites_unknown_library_falls_back_to_generic` (method, line 55) `def test_get_cipher_suites_unknown_library_falls_back_to_generic(self)`
  - `test_get_ja3_hash_produces_stable_output` (method, line 61) `def test_get_ja3_hash_produces_stable_output(self)`
  - `test_get_ja3_hash_with_grease_produces_variable_output` (method, line 72) `def test_get_ja3_hash_with_grease_produces_variable_output(self)`
  - `test_serialization_roundtrip` (method, line 77) `def test_serialization_roundtrip(self)`
  - `test_from_dict_empty` (method, line 90) `def test_from_dict_empty(self)`
  - `test_disabled_profile` (method, line 94) `def test_disabled_profile(self)`
  - `test_default_construction` (method, line 100) `def test_default_construction(self)`
  - `test_build_query_subdomain_base64` (method, line 107) `def test_build_query_subdomain_base64(self)`
  - `test_build_query_subdomain_base32` (method, line 113) `def test_build_query_subdomain_base32(self)`
  - `test_build_query_subdomain_hex` (method, line 119) `def test_build_query_subdomain_hex(self)`
  - `test_build_query_subdomain_truncates_to_max_length` (method, line 124) `def test_build_query_subdomain_truncates_to_max_length(self)`
  - `test_build_query_subdomain_ttl_cache_bypass_disabled` (method, line 130) `def test_build_query_subdomain_ttl_cache_bypass_disabled(self)`
  - `test_serialization_roundtrip` (method, line 135) `def test_serialization_roundtrip(self)`
  - `test_from_dict_empty` (method, line 148) `def test_from_dict_empty(self)`
  - `test_default_construction` (method, line 155) `def test_default_construction(self)`
  - `test_serialization_roundtrip` (method, line 161) `def test_serialization_roundtrip(self)`
  - `test_from_dict_empty` (method, line 178) `def test_from_dict_empty(self)`
  - `test_default_construction` (method, line 184) `def test_default_construction(self)`
  - `test_serialization_roundtrip` (method, line 191) `def test_serialization_roundtrip(self)`
  - `test_from_dict_empty` (method, line 208) `def test_from_dict_empty(self)`
  - `test_requires_at_least_one_slot` (method, line 215) `def test_requires_at_least_one_slot(self)`
  - `test_single_slot_always_active` (method, line 219) `def test_single_slot_always_active(self)`
  - `test_rotation_cycles_through_slots` (method, line 226) `def test_rotation_cycles_through_slots(self)`
  - `test_rotation_skips_cooldown_slots` (method, line 238) `def test_rotation_skips_cooldown_slots(self)`
  - `test_rotation_resets_all_cooldowns_when_all_busy` (method, line 252) `def test_rotation_resets_all_cooldowns_when_all_busy(self)`
  - `test_list_slots` (method, line 263) `def test_list_slots(self)`
  - `test_is_available_fresh_slot` (method, line 274) `def test_is_available_fresh_slot(self)`
  - `test_is_available_after_touch` (method, line 278) `def test_is_available_after_touch(self)`
  - `test_current_slot_identity` (method, line 283) `def test_current_slot_identity(self)`
  - `test_validate_tls_valid` (method, line 292) `def test_validate_tls_valid(self)`
  - `test_validate_tls_disabled_skips` (method, line 297) `def test_validate_tls_disabled_skips(self)`
  - `test_validate_tls_invalid_version` (method, line 302) `def test_validate_tls_invalid_version(self)`
  - `test_validate_tls_missing_key_with_cert` (method, line 308) `def test_validate_tls_missing_key_with_cert(self)`
  - `test_validate_tls_unknown_library` (method, line 318) `def test_validate_tls_unknown_library(self)`
  - `test_validate_dns_enabled_missing_domain` (method, line 327) `def test_validate_dns_enabled_missing_domain(self)`
  - `test_validate_dns_invalid_encoding` (method, line 333) `def test_validate_dns_invalid_encoding(self)`
  - `test_validate_dns_disabled_skips` (method, line 339) `def test_validate_dns_disabled_skips(self)`
  - `test_validate_dns_invalid_domain_format` (method, line 344) `def test_validate_dns_invalid_domain_format(self)`
  - `test_validate_smb_missing_pipe_name` (method, line 350) `def test_validate_smb_missing_pipe_name(self)`
  - `test_validate_smb_disabled_skips` (method, line 356) `def test_validate_smb_disabled_skips(self)`
  - `test_validate_smb_username_without_domain` (method, line 361) `def test_validate_smb_username_without_domain(self)`
  - `test_validate_websocket_invalid_protocol` (method, line 372) `def test_validate_websocket_invalid_protocol(self)`
  - `test_validate_websocket_disabled_skips` (method, line 378) `def test_validate_websocket_disabled_skips(self)`
  - `test_validate_all_returns_dict` (method, line 383) `def test_validate_all_returns_dict(self)`
  - `test_default_engine_has_http_slot` (method, line 398) `def test_default_engine_has_http_slot(self)`
  - `test_engine_with_all_transports` (method, line 402) `def test_engine_with_all_transports(self)`
  - `test_engine_validate_returns_errors_for_invalid_dns` (method, line 412) `def test_engine_validate_returns_errors_for_invalid_dns(self)`
  - `test_engine_rotate_through_transports` (method, line 420) `def test_engine_rotate_through_transports(self)`
  - `test_engine_get_active_profile_dict` (method, line 427) `def test_engine_get_active_profile_dict(self)`
  - `test_engine_get_all_profiles_dict` (method, line 433) `def test_engine_get_all_profiles_dict(self)`
  - `test_engine_from_dict` (method, line 442) `def test_engine_from_dict(self)`
  - `test_engine_from_payload` (method, line 455) `def test_engine_from_payload(self)`
  - `test_engine_empty_payload_falls_back_to_defaults` (method, line 465) `def test_engine_empty_payload_falls_back_to_defaults(self)`
- Depends on: [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_profile_engine.py)

## tests/test_c2_route_auth.py
- Doc: Guard the C2 route-level auth boundaries.
- Layer: testing
- Language: py
- Symbols:
  - `_blueprint_guarded` (function, line 96) `def _blueprint_guarded(tree)`
  - `_route_decorators` (function, line 104) `def _route_decorators()`
  - `routes` (function, line 142) `def routes()`
  - `test_protected_endpoints_require_auth` (function, line 146) `def test_protected_endpoints_require_auth(routes)`
  - `test_public_endpoints_stay_open` (function, line 155) `def test_public_endpoints_stay_open(routes)`
  - `test_dual_channel_endpoints_guard_anonymous_uploads` (function, line 160) `def test_dual_channel_endpoints_guard_anonymous_uploads()`
  - `test_all_protected_endpoints_exist` (function, line 188) `def test_all_protected_endpoints_exist(routes)`

## tests/test_c2_shell_lazy.py
- Doc: The C2 must not build the CLI shell at module load.
- Layer: testing
- Language: py
- Symbols:
  - `_module_tree` (function, line 21) `def _module_tree()`
  - `_load_proxy_class` (function, line 25) `def _load_proxy_class()`
  - `TestNoEagerCliBuild` (class, line 58) `class TestNoEagerCliBuild`
  - `TestLazyShellProxy` (class, line 92) `class TestLazyShellProxy`
  - `_FakeShell` (class, line 36) `class _FakeShell`
  - `_init_shell` (function, line 47) `def _init_shell()`
  - `test_no_lazyown_import_at_top_level` (method, line 59) `def test_no_lazyown_import_at_top_level(self)`
  - `test_no_eager_shell_build` (method, line 71) `def test_no_eager_shell_build(self)`
  - `test_lazy_accessor_with_boot_sequence` (method, line 81) `def test_lazy_accessor_with_boot_sequence(self)`
  - `test_reads_forward_and_share_target` (method, line 93) `def test_reads_forward_and_share_target(self)`
  - `test_writes_forward` (method, line 100) `def test_writes_forward(self)`
  - `test_shell_output_attribute` (method, line 107) `def test_shell_output_attribute(self)`
  - `__init__` (method, line 37) `def __init__(self)`
  - `one_cmd` (method, line 41) `def one_cmd(self, command)`

## tests/test_c2_short_urls.py
- Doc: Tests for the phishing short-URL surfaces.
- Layer: testing
- Language: py
- Symbols:
  - `_basic` (function, line 27) `def _basic(user, password)`
  - `surface` (function, line 33) `def surface(tmp_path, monkeypatch)`
  - `TestIsValidUrl` (class, line 66) `class TestIsValidUrl`
  - `TestCreateShortUrl` (class, line 86) `class TestCreateShortUrl`
  - `TestTrackAndRedirect` (class, line 109) `class TestTrackAndRedirect`
  - `TestUpdateShortUrl` (class, line 133) `class TestUpdateShortUrl`
  - `_save` (function, line 38) `def _save(data)`
  - `test_web_url` (method, line 67) `def test_web_url(self, surface)`
  - `test_contained_file` (method, line 70) `def test_contained_file(self, surface)`
  - `test_escaped_file` (method, line 76) `def test_escaped_file(self, surface)`
  - `test_invalid_scheme` (method, line 82) `def test_invalid_scheme(self, surface)`
  - `test_requires_auth` (method, line 87) `def test_requires_auth(self, surface)`
  - `test_creates_entries` (method, line 92) `def test_creates_entries(self, surface)`
  - `test_rejects_invalid_url` (method, line 103) `def test_rejects_invalid_url(self, surface)`
  - `_seed` (method, line 110) `def _seed(self, store)`
  - `test_track_page_logs_click` (method, line 113) `def test_track_page_logs_click(self, surface)`
  - `test_redirect_http_target` (method, line 121) `def test_redirect_http_target(self, surface)`
  - `test_unknown_link_404` (method, line 128) `def test_unknown_link_404(self, surface)`
  - `test_update_requires_auth` (method, line 134) `def test_update_requires_auth(self, surface)`
  - `test_update_toggles_active` (method, line 139) `def test_update_toggles_active(self, surface)`
  - `test_update_missing_404` (method, line 146) `def test_update_missing_404(self, surface)`
  - `test_delete_removes_entry` (method, line 150) `def test_delete_removes_entry(self, surface)`
- Depends on: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/__init__.py), [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/__init__.py)

## tests/test_c2_surfaces.py
- Doc: C2 dashboard surfaces fed by the autonomous loop and APT chains.
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 23) `def _sandbox(tmp_path)`
  - `test_publish_banner_dedupes` (function, line 30) `def test_publish_banner_dedupes(tmp_path)`
  - `test_publish_cve_validates_and_dedupes` (function, line 42) `def test_publish_cve_validates_and_dedupes(tmp_path)`
  - `test_append_note_never_clobbers` (function, line 56) `def test_append_note_never_clobbers(tmp_path)`
  - `test_register_loot_event_dedupes_and_rejects_traversal` (function, line 66) `def test_register_loot_event_dedupes_and_rejects_traversal(tmp_path)`
  - `test_group_tasks_unique_hits` (function, line 77) `def test_group_tasks_unique_hits(tmp_path)`
  - `test_record_outcome_feeds_c2_surfaces` (function, line 95) `def test_record_outcome_feeds_c2_surfaces(tmp_path, monkeypatch)`
  - `test_lazyreport_errors_are_actionable` (function, line 128) `def test_lazyreport_errors_are_actionable(monkeypatch)`
  - `_StubWM` (class, line 103) `class _StubWM`
  - `_refused` (function, line 138) `def _refused()`
  - `_slow` (function, line 147) `def _slow()`
  - `update_from_findings` (method, line 104) `def update_from_findings(self, findings)`
- Depends on: [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazydeepseekcli.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_surfaces.py)

## tests/test_c2_tools_registry.py
- Doc: Tests for the custom tool registry and its management blueprint.
- Layer: testing
- Language: py
- Symbols:
  - `registry` (function, line 15) `def registry(tmp_path)`
  - `test_save_get_and_list_roundtrip` (function, line 19) `def test_save_get_and_list_roundtrip(registry)`
  - `test_invalid_names_rejected` (function, line 32) `def test_invalid_names_rejected(registry, name)`
  - `test_missing_tool_raises` (function, line 37) `def test_missing_tool_raises(registry)`
  - `test_corrupt_document_is_skipped_and_unreadable` (function, line 44) `def test_corrupt_document_is_skipped_and_unreadable(registry)`
  - `test_delete_removes_only_the_target` (function, line 54) `def test_delete_removes_only_the_target(registry)`
  - `test_render_command_substitutes_known_placeholders` (function, line 63) `def test_render_command_substitutes_known_placeholders()`
  - `app` (function, line 69) `def app(tmp_path)`
  - `client` (function, line 80) `def client(app, monkeypatch)`
  - `_headers` (function, line 85) `def _headers()`
  - `test_blueprint_create_update_delete_flow` (function, line 89) `def test_blueprint_create_update_delete_flow(app, client)`
  - `test_blueprint_rejects_unsafe_name_and_missing_tool` (function, line 112) `def test_blueprint_rejects_unsafe_name_and_missing_tool(client)`
- Depends on: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py), [`lazyc2/tools_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/tools_registry.py)

## tests/test_campaign_distill.py
- Layer: testing
- Language: py
- Symbols:
  - `_seed_task` (function, line 7) `def _seed_task(root, task)`
  - `test_distill_campaign_writes_overlays` (function, line 42) `def test_distill_campaign_writes_overlays(tmp_path)`
  - `test_distill_campaign_missing_task` (function, line 70) `def test_distill_campaign_missing_task(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_campaign_export.py
- Doc: Unit tests for the campaign case-file renderers.
- Layer: testing
- Language: py
- Symbols:
  - `test_render_json_envelope` (function, line 50) `def test_render_json_envelope()`
  - `test_render_markdown_escapes_cells` (function, line 58) `def test_render_markdown_escapes_cells()`
  - `test_render_rejects_unknown_format` (function, line 72) `def test_render_rejects_unknown_format()`
- Depends on: [`modules/campaign_export.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_export.py)

## tests/test_campaign_import_safety.py
- Doc: Campaign import trust boundaries hold against hostile packages.
- Layer: testing
- Language: py
- Symbols:
  - `_make_evil_zip` (function, line 27) `def _make_evil_zip(path)`
  - `TestZipSlip` (class, line 35) `class TestZipSlip`
  - `TestColumnFiltering` (class, line 55) `class TestColumnFiltering`
  - `TestCopyTree` (class, line 80) `class TestCopyTree`
  - `TestCampaignRoutesThroughHelpers` (class, line 96) `class TestCampaignRoutesThroughHelpers`
  - `test_evil_members_skipped` (method, line 36) `def test_evil_members_skipped(self, tmp_path)`
  - `test_legit_tree_extracted` (method, line 46) `def test_legit_tree_extracted(self, tmp_path)`
  - `test_identifier_policy` (method, line 56) `def test_identifier_policy(self)`
  - `test_unknown_and_hostile_dropped` (method, line 62) `def test_unknown_and_hostile_dropped(self)`
  - `test_order_preserved` (method, line 67) `def test_order_preserved(self)`
  - `test_filtered_insert_roundtrip` (method, line 70) `def test_filtered_insert_roundtrip(self, tmp_path)`
  - `test_symlinks_not_followed` (method, line 81) `def test_symlinks_not_followed(self, tmp_path)`
  - `test_no_raw_extractall_on_import` (method, line 97) `def test_no_raw_extractall_on_import(self)`
  - `test_uses_safe_helpers` (method, line 106) `def test_uses_safe_helpers(self)`
- Depends on: [`core/safe_import.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py)

## tests/test_campaign_ledger.py
- Doc: Unit tests for the campaign ledger reader and normalisers.
- Layer: testing
- Language: py
- Symbols:
  - `_write` (function, line 13) `def _write(path, rows)`
  - `tree` (function, line 19) `def tree(tmp_path)`
  - `store` (function, line 186) `def store(tmp_path)`
  - `_ledger` (function, line 193) `def _ledger(sessions, store)`
  - `test_source_for_classifies_families` (function, line 197) `def test_source_for_classifies_families(tmp_path)`
  - `test_sync_normalizes_every_family` (function, line 205) `def test_sync_normalizes_every_family(tree, store)`
  - `test_sync_is_idempotent` (function, line 237) `def test_sync_is_idempotent(tree, store)`
  - `test_append_reads_only_new_lines` (function, line 246) `def test_append_reads_only_new_lines(tree, store)`
  - `test_truncation_resets_offset_and_keeps_dedupe` (function, line 256) `def test_truncation_resets_offset_and_keeps_dedupe(tree, store)`
  - `test_corrupt_line_counts_error` (function, line 267) `def test_corrupt_line_counts_error(tree, store)`
  - `test_encrypted_file_is_skipped_without_decryptor` (function, line 274) `def test_encrypted_file_is_skipped_without_decryptor(tmp_path)`
  - `test_encrypted_file_reads_with_injected_decryptor` (function, line 286) `def test_encrypted_file_reads_with_injected_decryptor(tmp_path)`
  - `test_max_events_stops_mid_file_and_resumes` (function, line 300) `def test_max_events_stops_mid_file_and_resumes(tree, store)`
- Depends on: [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py)

## tests/test_campaign_oracle.py
- Doc: Unit tests for the bounded oracle-weight summary.
- Layer: testing
- Language: py
- Symbols:
  - `test_summarize_ranks_caps_and_parses` (function, line 8) `def test_summarize_ranks_caps_and_parses()`
  - `test_summarize_tolerates_garbage` (function, line 24) `def test_summarize_tolerates_garbage()`
- Depends on: [`modules/campaign_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_oracle.py)

## tests/test_campaign_prior_invariant.py
- Doc: Prior campaign memory never satisfies a current-campaign evidence gate.
- Layer: testing
- Language: py
- Symbols:
  - `_event` (function, line 9) `def _event(provenance)`
  - `test_prior_event_never_becomes_a_finding` (function, line 24) `def test_prior_event_never_becomes_a_finding()`
  - `test_prior_confirmed_row_never_satisfies_access_gates` (function, line 31) `def test_prior_confirmed_row_never_satisfies_access_gates()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/findings.py)

## tests/test_campaign_retrieval.py
- Doc: Campaign-scoped retrieval: worker recall, planner context and fencing.
- Layer: testing
- Language: py
- Symbols:
  - `_Host` (class, line 10) `class _Host(WorkerMemoryMixin)`
  - `_FakeMemory` (class, line 20) `class _FakeMemory`
  - `_seed_campaign` (function, line 30) `def _seed_campaign(tmp_path, monkeypatch)`
  - `test_worker_recall_merges_task_and_campaign_memory` (function, line 56) `def test_worker_recall_merges_task_and_campaign_memory(tmp_path, monkeypatch)`
  - `_context` (function, line 70) `def _context(tmp_path, monkeypatch)`
  - `test_planner_context_fences_campaign_memory` (function, line 81) `def test_planner_context_fences_campaign_memory(tmp_path, monkeypatch)`
  - `test_worker_view_does_not_duplicate_campaign_memory` (function, line 96) `def test_worker_view_does_not_duplicate_campaign_memory(tmp_path, monkeypatch)`
  - `test_worker_recall_is_fenced` (function, line 107) `def test_worker_recall_is_fenced(tmp_path, monkeypatch)`
  - `__init__` (method, line 11) `def __init__(self)`
  - `_target_for` (method, line 16) `def _target_for(self, intent)`
  - `__init__` (method, line 21) `def __init__(self, text)`
  - `recall` (method, line 25) `def recall(self, query, k)`
- Depends on: [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/session_cortex.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_cortex.py)

## tests/test_campaign_store.py
- Doc: Unit tests for the campaign spine store.
- Layer: testing
- Language: py
- Symbols:
  - `_event` (function, line 10) `def _event(event_id)`
  - `store` (function, line 29) `def store(tmp_path)`
  - `test_default_db_path_honours_env` (function, line 36) `def test_default_db_path_honours_env(monkeypatch, tmp_path)`
  - `test_insert_events_is_idempotent` (function, line 41) `def test_insert_events_is_idempotent(store)`
  - `test_insert_events_rejects_identityless_rows` (function, line 47) `def test_insert_events_rejects_identityless_rows(store)`
  - `test_query_filters_order_and_types` (function, line 54) `def test_query_filters_order_and_types(store)`
  - `test_query_rejects_unknown_filter_and_order` (function, line 71) `def test_query_rejects_unknown_filter_and_order(store)`
  - `test_offsets_roundtrip` (function, line 78) `def test_offsets_roundtrip(store)`
  - `test_world_frames_are_deduped_and_parsed` (function, line 87) `def test_world_frames_are_deduped_and_parsed(store)`
  - `test_artifacts_upsert` (function, line 104) `def test_artifacts_upsert(store)`
  - `test_prune_removes_old_rows` (function, line 116) `def test_prune_removes_old_rows(store)`
  - `test_prune_days_uses_clock` (function, line 124) `def test_prune_days_uses_clock(tmp_path)`
  - `test_read_only_missing_database_is_empty` (function, line 133) `def test_read_only_missing_database_is_empty(tmp_path)`
  - `test_query_tail_returns_newest_rows_in_order` (function, line 141) `def test_query_tail_returns_newest_rows_in_order(store)`
  - `test_schema_migrates_v1_database` (function, line 147) `def test_schema_migrates_v1_database(tmp_path)`
- Depends on: [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py)

## tests/test_campaign_stream.py
- Doc: Unit tests for the campaign SSE stream and tailer.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeLedger` (class, line 12) `class _FakeLedger`
  - `_store` (function, line 23) `def _store(tmp_path)`
  - `test_sse_frame_allowlists_event_name` (function, line 35) `def test_sse_frame_allowlists_event_name()`
  - `test_event_frames_replays_then_stops` (function, line 42) `def test_event_frames_replays_then_stops(tmp_path)`
  - `test_event_frames_resumes_after_seq_and_filters` (function, line 50) `def test_event_frames_resumes_after_seq_and_filters(tmp_path)`
  - `test_event_frames_emits_heartbeats_until_deadline` (function, line 60) `def test_event_frames_emits_heartbeats_until_deadline(tmp_path)`
  - `test_tailer_runs_once_and_stops` (function, line 87) `def test_tailer_runs_once_and_stops()`
  - `test_shared_tailer_is_a_singleton` (function, line 101) `def test_shared_tailer_is_a_singleton(tmp_path)`
  - `__init__` (method, line 13) `def __init__(self)`
  - `sync` (method, line 17) `def sync(self)`
  - `clock` (function, line 65) `def clock()`
  - `sleep` (function, line 68) `def sleep(seconds)`
- Depends on: [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py), [`modules/campaign_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_stream.py)


Next: [KB_tests_p8.md](Agent-KB_tests_p8)
