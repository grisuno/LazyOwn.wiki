# Subsystem: tests (page 3 of 13)
Previous: [KB_tests_p2.md](Agent-KB_tests_p2)

## tests/test_c2_autostart.py
- Doc: Tests for the auto_loop C2 autostart wiring in modules.lazy_runner.
- Layer: testing
- Language: py
- Symbols:
  - `runner` (function, line 19) `def runner()`
  - `_allow_pytest_call` (function, line 25) `def _allow_pytest_call(monkeypatch)`
  - `TestEndpoint` (class, line 37) `class TestEndpoint`
  - `TestMaybeStartC2` (class, line 56) `class TestMaybeStartC2`
  - `TestC2HealthProbe` (class, line 184) `class TestC2HealthProbe`
  - `TestHostCandidates` (class, line 234) `class TestHostCandidates`
  - `test_bind_address_wins` (method, line 38) `def test_bind_address_wins(self, runner)`
  - `test_wildcard_maps_to_loopback` (method, line 42) `def test_wildcard_maps_to_loopback(self, runner)`
  - `test_port_fallback` (method, line 46) `def test_port_fallback(self, runner)`
  - `test_bad_port_falls_back` (method, line 51) `def test_bad_port_falls_back(self, runner)`
  - `test_flag_off_is_noop` (method, line 57) `def test_flag_off_is_noop(self, runner, monkeypatch)`
  - `test_already_listening_skips_spawn` (method, line 65) `def test_already_listening_skips_spawn(self, runner, monkeypatch)`
  - `test_spawn_and_wait_success` (method, line 74) `def test_spawn_and_wait_success(self, runner, monkeypatch, tmp_path)`
  - `test_spawn_never_listening_warns` (method, line 103) `def test_spawn_never_listening_warns(self, runner, monkeypatch)`
  - `test_pytest_guard_blocks_spawn` (method, line 133) `def test_pytest_guard_blocks_spawn(self, runner, monkeypatch)`
  - `test_never_raises_on_spawn_failure` (method, line 140) `def test_never_raises_on_spawn_failure(self, runner, monkeypatch)`
  - `test_tip_when_handoff_off` (method, line 151) `def test_tip_when_handoff_off(self, runner, monkeypatch)`
  - `test_no_tip_when_handoff_on` (method, line 161) `def test_no_tip_when_handoff_on(self, runner, monkeypatch)`
  - `test_occupied_non_c2_port_is_reported` (method, line 172) `def test_occupied_non_c2_port_is_reported(self, runner, monkeypatch)`
  - `test_tcp_alone_is_not_enough` (method, line 185) `def test_tcp_alone_is_not_enough(self, runner, monkeypatch)`
  - `test_health_json_body_marks_live_c2` (method, line 190) `def test_health_json_body_marks_live_c2(self, runner, monkeypatch)`
  - `test_foreign_http_body_is_rejected` (method, line 211) `def test_foreign_http_body_is_rejected(self, runner, monkeypatch)`
  - `test_loopback_always_probed` (method, line 235) `def test_loopback_always_probed(self, runner)`
  - `test_existing_loopback_c2_blocks_spawn_when_lhost_set` (method, line 241) `def test_existing_loopback_c2_blocks_spawn_when_lhost_set(self, runner, monkeypatch)`
  - `fake_alive` (function, line 81) `def fake_alive(host, port)`
  - `_fast_deadline` (function, line 113) `def _fast_deadline()`
  - `_fake_popen` (function, line 122) `def _fake_popen(argv)`
  - `raising` (function, line 143) `def raising()`
  - `_Response` (class, line 191) `class _Response`
  - `_Connection` (class, line 195) `class _Connection`
  - `_Response` (class, line 212) `class _Response`
  - `_Connection` (class, line 216) `class _Connection`
  - `read` (method, line 192) `def read(self, _limit)`
  - `__init__` (method, line 196) `def __init__(self)`
  - `request` (method, line 199) `def request(self)`
  - `getresponse` (method, line 202) `def getresponse(self)`
  - `close` (method, line 205) `def close(self)`
  - `read` (method, line 213) `def read(self, _limit)`
  - `__init__` (method, line 217) `def __init__(self)`
  - `request` (method, line 220) `def request(self)`
  - `getresponse` (method, line 223) `def getresponse(self)`
  - `close` (method, line 226) `def close(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_c2_boot_parity.py
- Doc: C2 boot-path parity contract tests.
- Layer: testing
- Language: py
- Symbols:
  - `app` (function, line 42) `def app()`
  - `test_all_blueprints_mounted` (function, line 67) `def test_all_blueprints_mounted(app)`
  - `test_security_headers_parity` (function, line 73) `def test_security_headers_parity(app)`
  - `test_csp_header_matches_shared_constant` (function, line 81) `def test_csp_header_matches_shared_constant(app)`
  - `test_monolith_uses_shared_csp_constant` (function, line 87) `def test_monolith_uses_shared_csp_constant()`
  - `test_secret_key_is_stable` (function, line 92) `def test_secret_key_is_stable(app)`
  - `test_secret_key_fails_closed` (function, line 96) `def test_secret_key_fails_closed(tmp_path, monkeypatch)`
  - `test_socketio_cors_is_never_a_wildcard` (function, line 105) `def test_socketio_cors_is_never_a_wildcard()`
  - `test_csrf_flow_is_wired` (function, line 116) `def test_csrf_flow_is_wired(app)`
  - `test_register_blueprints_fails_closed_on_broken_blueprint` (function, line 122) `def test_register_blueprints_fails_closed_on_broken_blueprint(monkeypatch)`
  - `test_session_cookie_flags_follow_tls` (function, line 133) `def test_session_cookie_flags_follow_tls(app)`
  - `_BrokenApp` (class, line 125) `class _BrokenApp`
  - `register_blueprint` (method, line 126) `def register_blueprint(self, blueprint)`
- Depends on: [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/app_factory.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/__init__.py), [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/constants.py), [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/cors.py)

## tests/test_c2_campaign.py
- Doc: C2 Campaign timeline API: routing, auth, SSE replay and confinement.
- Layer: testing
- Language: py
- Symbols:
  - `_Operator` (class, line 14) `class _Operator`
  - `sessions` (function, line 19) `def sessions(tmp_path)`
  - `client` (function, line 26) `def client(sessions, monkeypatch)`
  - `seeded` (function, line 37) `def seeded(sessions)`
  - `test_new_routes_are_mounted` (function, line 57) `def test_new_routes_are_mounted(client)`
  - `test_events_filters_and_caps` (function, line 71) `def test_events_filters_and_caps(client, seeded)`
  - `test_stream_replays_and_closes` (function, line 81) `def test_stream_replays_and_closes(client, seeded)`
  - `test_stream_rejects_when_disabled` (function, line 91) `def test_stream_rejects_when_disabled(client, seeded, monkeypatch)`
  - `test_index_manifest_and_missing` (function, line 98) `def test_index_manifest_and_missing(sessions, client)`
  - `test_diff_and_graph_time_travel` (function, line 105) `def test_diff_and_graph_time_travel(client, seeded)`
  - `test_file_viewer_still_rejects_traversal` (function, line 117) `def test_file_viewer_still_rejects_traversal(client, sessions)`
  - `test_unauthenticated_request_redirects` (function, line 125) `def test_unauthenticated_request_redirects(sessions, monkeypatch)`
  - `test_timeline_page_is_mounted` (function, line 145) `def test_timeline_page_is_mounted(client)`
  - `test_timeline_assets_are_vendored_offline` (function, line 150) `def test_timeline_assets_are_vendored_offline()`
  - `test_timeline_javascript_parses` (function, line 164) `def test_timeline_javascript_parses()`
  - `test_export_case_file` (function, line 176) `def test_export_case_file(client, seeded)`
  - `test_events_tail_returns_newest_in_order` (function, line 195) `def test_events_tail_returns_newest_in_order(client, seeded)`
  - `test_graph_colours_access_from_spine_events` (function, line 201) `def test_graph_colours_access_from_spine_events(client, seeded)`
  - `test_graph_ignores_failed_access` (function, line 214) `def test_graph_ignores_failed_access(client, seeded)`
  - `test_status_reports_sealed_sources` (function, line 223) `def test_status_reports_sealed_sources(client, sessions)`
  - `test_stream_resumes_from_last_event_id` (function, line 231) `def test_stream_resumes_from_last_event_id(client, seeded)`
  - `test_timeline_offers_fast_speeds_and_narrator` (function, line 241) `def test_timeline_offers_fast_speeds_and_narrator()`
  - `test_oracle_endpoint_reads_confined_weights` (function, line 249) `def test_oracle_endpoint_reads_confined_weights(client, sessions)`
  - `login` (function, line 134) `def login()`
- Depends on: [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/campaign.py), [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/session_auth.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_store.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)

## tests/test_c2_credential_bootstrap.py
- Doc: C2 boot credential contract: file, console and RBAC registration.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeUser` (class, line 21) `class _FakeUser`
  - `_FakeStore` (class, line 29) `class _FakeStore`
  - `test_credentials_file_written_owner_only` (function, line 66) `def test_credentials_file_written_owner_only(tmp_path)`
  - `test_register_cli_user_updates_existing` (function, line 74) `def test_register_cli_user_updates_existing(tmp_path)`
  - `test_register_cli_user_creates_when_new` (function, line 82) `def test_register_cli_user_creates_when_new(tmp_path)`
  - `test_register_cli_user_skips_unreadable_store` (function, line 89) `def test_register_cli_user_skips_unreadable_store()`
  - `test_register_cli_user_never_touches_other_accounts` (function, line 96) `def test_register_cli_user_never_touches_other_accounts(tmp_path)`
  - `_resolve` (function, line 108) `def _resolve(user, password, rotate)`
  - `test_resolve_rotates_insecure_credentials` (function, line 119) `def test_resolve_rotates_insecure_credentials()`
  - `test_resolve_keeps_strong_credentials` (function, line 125) `def test_resolve_keeps_strong_credentials()`
  - `test_resolve_on_boot_flag_wins_over_strong_creds` (function, line 131) `def test_resolve_on_boot_flag_wins_over_strong_creds()`
  - `test_boot_block_applies_rotation_flag` (function, line 137) `def test_boot_block_applies_rotation_flag()`
  - `test_revshell_listener_is_not_login_gated` (function, line 145) `def test_revshell_listener_is_not_login_gated()`
  - `test_boot_block_writes_file_and_registers_cli_user` (function, line 150) `def test_boot_block_writes_file_and_registers_cli_user()`
  - `test_prune_removes_stale_generated_operators` (function, line 160) `def test_prune_removes_stale_generated_operators()`
  - `test_prune_never_touches_human_accounts` (function, line 172) `def test_prune_never_touches_human_accounts()`
  - `test_prune_skips_unreadable_store` (function, line 183) `def test_prune_skips_unreadable_store()`
  - `test_boot_starts_revshell_listener_thread` (function, line 188) `def test_boot_starts_revshell_listener_thread()`
  - `test_revshell_listener_accepts_multiple_sessions` (function, line 195) `def test_revshell_listener_accepts_multiple_sessions()`
  - `__init__` (method, line 22) `def __init__(self, username, password_hash, role)`
  - `__init__` (method, line 30) `def __init__(self, users, unreadable)`
  - `find_by_username` (method, line 36) `def find_by_username(self, username)`
  - `save` (method, line 44) `def save(self, user)`
  - `create_user` (method, line 47) `def create_user(self, username, password_hash, role)`
  - `load_all` (method, line 53) `def load_all(self)`
  - `delete_user` (method, line 58) `def delete_user(self, user_id)`
- Depends on: [`lazyc2/security/cli_credentials.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/cli_credentials.py)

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
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/server.c)

## tests/test_c2_keyring_kdf.py
- Doc: Tests for the salted scrypt key-encryption key in the C2 keyring.
- Layer: testing
- Language: py
- Symbols:
  - `_master_password` (function, line 15) `def _master_password(monkeypatch)`
  - `_archive_rows` (function, line 19) `def _archive_rows(sessions_dir)`
  - `test_scrypt_salt_file_created_0600` (function, line 29) `def test_scrypt_salt_file_created_0600(tmp_path)`
  - `test_key_archived_with_new_kdf_is_readable` (function, line 38) `def test_key_archived_with_new_kdf_is_readable(tmp_path)`
  - `test_legacy_sha256_sealed_row_still_decrypts` (function, line 52) `def test_legacy_sha256_sealed_row_still_decrypts(tmp_path)`
  - `test_client_pin_survives_reseal` (function, line 77) `def test_client_pin_survives_reseal(tmp_path)`
  - `test_candidate_keys_keeps_current_key` (function, line 89) `def test_candidate_keys_keeps_current_key(tmp_path)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/__init__.py)

## tests/test_c2_loop_console.py
- Doc: Loop Console surfaces: routes, engine mode and prompt overrides.
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 12) `def _app()`
  - `test_loop_console_pages_are_mounted` (function, line 20) `def test_loop_console_pages_are_mounted()`
  - `test_loop_console_api_routes_are_mounted` (function, line 37) `def test_loop_console_api_routes_are_mounted()`
  - `test_archive_path_rejects_outside_store` (function, line 67) `def test_archive_path_rejects_outside_store(tmp_path, monkeypatch)`
  - `test_archive_path_accepts_inside_store` (function, line 76) `def test_archive_path_accepts_inside_store(tmp_path, monkeypatch)`
  - `test_prompt_override_roundtrip` (function, line 85) `def test_prompt_override_roundtrip(tmp_path, monkeypatch)`
  - `test_prompt_override_rejects_unknown_lane` (function, line 97) `def test_prompt_override_rejects_unknown_lane(tmp_path, monkeypatch)`
  - `test_wrapup_override_roundtrip` (function, line 106) `def test_wrapup_override_roundtrip(tmp_path, monkeypatch)`
  - `test_effective_prompt_honours_override` (function, line 116) `def test_effective_prompt_honours_override(tmp_path, monkeypatch)`
  - `test_loop_engine_mode_defaults_to_harness` (function, line 127) `def test_loop_engine_mode_defaults_to_harness(monkeypatch)`
  - `test_retest_gate_refuses_out_of_scope` (function, line 139) `def test_retest_gate_refuses_out_of_scope(monkeypatch)`
  - `test_retest_gate_allows_in_scope` (function, line 152) `def test_retest_gate_allows_in_scope(monkeypatch)`
  - `test_retest_gate_fails_closed_when_guard_raises` (function, line 164) `def test_retest_gate_fails_closed_when_guard_raises(monkeypatch)`
  - `_BrokenGuard` (class, line 168) `class _BrokenGuard`
  - `__init__` (method, line 169) `def __init__(self, _task_id)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/loop_console.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/paths.py)

## tests/test_c2_loop_surfaces.py
- Doc: C2 loop surfaces are mounted and validate their inputs.
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 10) `def _app()`
  - `test_loop_surface_routes_are_mounted` (function, line 16) `def test_loop_surface_routes_are_mounted()`
  - `test_unknown_control_action_is_rejected` (function, line 27) `def test_unknown_control_action_is_rejected()`
- Depends on: [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/loop_api.py)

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
- Depends on: [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_profile_engine.py)

## tests/test_c2_route_auth.py
- Doc: Guard the C2 route-level auth boundaries.
- Layer: testing
- Language: py
- Symbols:
  - `_route_decorators` (function, line 85) `def _route_decorators()`
  - `routes` (function, line 116) `def routes()`
  - `test_protected_endpoints_require_auth` (function, line 120) `def test_protected_endpoints_require_auth(routes)`
  - `test_public_endpoints_stay_open` (function, line 125) `def test_public_endpoints_stay_open(routes)`
  - `test_dual_channel_endpoints_guard_anonymous_uploads` (function, line 130) `def test_dual_channel_endpoints_guard_anonymous_uploads()`
  - `test_all_protected_endpoints_exist` (function, line 158) `def test_all_protected_endpoints_exist(routes)`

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
- Depends on: [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py), [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_surfaces.py)

## tests/test_campaign_distill.py
- Layer: testing
- Language: py
- Symbols:
  - `_seed_task` (function, line 7) `def _seed_task(root, task)`
  - `test_distill_campaign_writes_overlays` (function, line 30) `def test_distill_campaign_writes_overlays(tmp_path)`
  - `test_distill_campaign_missing_task` (function, line 58) `def test_distill_campaign_missing_task(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_campaign_export.py
- Doc: Unit tests for the campaign case-file renderers.
- Layer: testing
- Language: py
- Symbols:
  - `test_render_json_envelope` (function, line 20) `def test_render_json_envelope()`
  - `test_render_markdown_escapes_cells` (function, line 28) `def test_render_markdown_escapes_cells()`
  - `test_render_rejects_unknown_format` (function, line 42) `def test_render_rejects_unknown_format()`
- Depends on: [`modules/campaign_export.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_export.py)

## tests/test_campaign_ledger.py
- Doc: Unit tests for the campaign ledger reader and normalisers.
- Layer: testing
- Language: py
- Symbols:
  - `_write` (function, line 13) `def _write(path, rows)`
  - `tree` (function, line 19) `def tree(tmp_path)`
  - `store` (function, line 111) `def store(tmp_path)`
  - `_ledger` (function, line 118) `def _ledger(sessions, store)`
  - `test_source_for_classifies_families` (function, line 122) `def test_source_for_classifies_families(tmp_path)`
  - `test_sync_normalizes_every_family` (function, line 130) `def test_sync_normalizes_every_family(tree, store)`
  - `test_sync_is_idempotent` (function, line 162) `def test_sync_is_idempotent(tree, store)`
  - `test_append_reads_only_new_lines` (function, line 171) `def test_append_reads_only_new_lines(tree, store)`
  - `test_truncation_resets_offset_and_keeps_dedupe` (function, line 181) `def test_truncation_resets_offset_and_keeps_dedupe(tree, store)`
  - `test_corrupt_line_counts_error` (function, line 192) `def test_corrupt_line_counts_error(tree, store)`
  - `test_encrypted_file_is_skipped_without_decryptor` (function, line 199) `def test_encrypted_file_is_skipped_without_decryptor(tmp_path)`
  - `test_encrypted_file_reads_with_injected_decryptor` (function, line 211) `def test_encrypted_file_reads_with_injected_decryptor(tmp_path)`
  - `test_max_events_stops_mid_file_and_resumes` (function, line 225) `def test_max_events_stops_mid_file_and_resumes(tree, store)`
- Depends on: [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_ledger.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_store.py)

## tests/test_campaign_oracle.py
- Doc: Unit tests for the bounded oracle-weight summary.
- Layer: testing
- Language: py
- Symbols:
  - `test_summarize_ranks_caps_and_parses` (function, line 8) `def test_summarize_ranks_caps_and_parses()`
  - `test_summarize_tolerates_garbage` (function, line 24) `def test_summarize_tolerates_garbage()`
- Depends on: [`modules/campaign_oracle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_oracle.py)

## tests/test_campaign_prior_invariant.py
- Doc: Prior campaign memory never satisfies a current-campaign evidence gate.
- Layer: testing
- Language: py
- Symbols:
  - `_event` (function, line 9) `def _event(provenance)`
  - `test_prior_event_never_becomes_a_finding` (function, line 24) `def test_prior_event_never_becomes_a_finding()`
  - `test_prior_confirmed_row_never_satisfies_access_gates` (function, line 31) `def test_prior_confirmed_row_never_satisfies_access_gates()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/findings.py)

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
- Depends on: [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_store.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/boundary.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_memory.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_guardrails.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py), [`modules/session_cortex.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/session_cortex.py)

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
  - `test_artifacts_upsert` (function, line 97) `def test_artifacts_upsert(store)`
  - `test_prune_removes_old_rows` (function, line 109) `def test_prune_removes_old_rows(store)`
  - `test_prune_days_uses_clock` (function, line 117) `def test_prune_days_uses_clock(tmp_path)`
  - `test_read_only_missing_database_is_empty` (function, line 126) `def test_read_only_missing_database_is_empty(tmp_path)`
  - `test_query_tail_returns_newest_rows_in_order` (function, line 134) `def test_query_tail_returns_newest_rows_in_order(store)`
  - `test_schema_migrates_v1_database` (function, line 140) `def test_schema_migrates_v1_database(tmp_path)`
- Depends on: [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_store.py)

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
- Depends on: [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_ledger.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_store.py), [`modules/campaign_stream.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_stream.py)

## tests/test_capability_honesty.py
- Doc: Invariants for C2 surfaces and capability claims.
- Layer: testing
- Language: py
- Symbols:
  - `_decorator_names` (function, line 13) `def _decorator_names(node)`
  - `_socket_handlers` (function, line 23) `def _socket_handlers(path)`
  - `TestSocketInvariants` (class, line 40) `class TestSocketInvariants`
  - `TestConfigRouteInvariant` (class, line 51) `class TestConfigRouteInvariant`
  - `TestCapabilityClaims` (class, line 60) `class TestCapabilityClaims`
  - `test_every_socket_handler_requires_login_and_mfa` (method, line 41) `def test_every_socket_handler_requires_login_and_mfa(self)`
  - `test_config_json_requires_authentication` (method, line 52) `def test_config_json_requires_authentication(self)`
  - `test_readme_has_no_unbacked_superlative` (method, line 61) `def test_readme_has_no_unbacked_superlative(self)`
  - `test_matrix_paths_exist` (method, line 65) `def test_matrix_paths_exist(self)`
  - `test_native_capabilities_have_detection` (method, line 69) `def test_native_capabilities_have_detection(self)`
  - `test_contract_flags_native_without_detection` (method, line 73) `def test_contract_flags_native_without_detection(self)`
  - `test_lint_flags_a_bare_claim` (method, line 83) `def test_lint_flags_a_bare_claim(self)`
  - `test_lint_accepts_linked_evidence` (method, line 87) `def test_lint_accepts_linked_evidence(self)`
- Depends on: [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py)

## tests/test_capability_manifest.py
- Doc: Capability-proof contract: schema, validation, matrix and discovery.
- Layer: testing
- Language: py
- Symbols:
  - `_addon` (function, line 13) `def _addon(directory, name, capability, extra)`
  - `addon_dir` (function, line 44) `def addon_dir(tmp_path)`
  - `test_matrix_reads_declared_proofs` (function, line 50) `def test_matrix_reads_declared_proofs(addon_dir)`
  - `test_platforms_inherit_addon_os` (function, line 66) `def test_platforms_inherit_addon_os(addon_dir)`
  - `test_invalid_proofs_are_reported` (function, line 87) `def test_invalid_proofs_are_reported(addon_dir, capability, needle)`
  - `test_duplicate_capability_ids_are_reported` (function, line 93) `def test_duplicate_capability_ids_are_reported(addon_dir)`
  - `test_require_declaration_flags_missing_proofs` (function, line 100) `def test_require_declaration_flags_missing_proofs(addon_dir, monkeypatch)`
  - `test_discover_filters_by_capability` (function, line 112) `def test_discover_filters_by_capability(addon_dir)`
  - `test_extra_vocabularies_come_from_config` (function, line 128) `def test_extra_vocabularies_come_from_config(addon_dir, monkeypatch)`
  - `test_export_matrix_is_atomic_and_configurable` (function, line 145) `def test_export_matrix_is_atomic_and_configurable(addon_dir, monkeypatch, tmp_path)`
  - `test_shipped_catalogue_proofs_are_valid` (function, line 166) `def test_shipped_catalogue_proofs_are_valid()`
  - `test_mcp_tool_declares_and_dispatches` (function, line 172) `def test_mcp_tool_declares_and_dispatches(monkeypatch)`
  - `Ctx` (class, line 180) `class Ctx`
  - `text` (method, line 181) `def text(self, name, content)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)


Next: [KB_tests_p4.md](Agent-KB_tests_p4)
