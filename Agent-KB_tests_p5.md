# Subsystem: tests (page 5 of 13)
Previous: [KB_tests_p4.md](Agent-KB_tests_p4)

## tests/test_core_config.py
- Doc: Tests for core.config — Config wrapper, load_payload, save_payload, load_and_validate.
- Layer: testing
- Language: py
- Symbols:
  - `TestLoadPayload` (class, line 15) `class TestLoadPayload`
  - `TestSavePayload` (class, line 76) `class TestSavePayload`
  - `TestConfig` (class, line 99) `class TestConfig`
  - `TestLoadAndValidate` (class, line 149) `class TestLoadAndValidate`
  - `test_returns_dict_with_expected_keys` (method, line 18) `def test_returns_dict_with_expected_keys(self, tmp_path)`
  - `test_roundtrips_values_correctly` (method, line 29) `def test_roundtrips_values_correctly(self, tmp_path)`
  - `test_handles_malformed_json` (method, line 45) `def test_handles_malformed_json(self, tmp_path)`
  - `test_copies_from_example_when_payload_missing` (method, line 54) `def test_copies_from_example_when_payload_missing(self, tmp_path)`
  - `test_raises_when_both_payload_and_example_missing` (method, line 67) `def test_raises_when_both_payload_and_example_missing(self, tmp_path)`
  - `test_atomic_write_no_leftover_tmp` (method, line 79) `def test_atomic_write_no_leftover_tmp(self, tmp_path)`
  - `test_creates_parent_directories` (method, line 90) `def test_creates_parent_directories(self, tmp_path)`
  - `test_attribute_access_for_known_keys` (method, line 102) `def test_attribute_access_for_known_keys(self)`
  - `test_item_access_for_known_keys` (method, line 111) `def test_item_access_for_known_keys(self)`
  - `test_unknown_key_returns_none` (method, line 118) `def test_unknown_key_returns_none(self)`
  - `test_as_params_returns_shallow_copy` (method, line 126) `def test_as_params_returns_shallow_copy(self)`
  - `test_aes_key_is_resolved_and_hex` (method, line 137) `def test_aes_key_is_resolved_and_hex(self)`
  - `test_returns_validation_results_dict` (method, line 152) `def test_returns_validation_results_dict(self, tmp_path)`
  - `test_missing_required_fields_reported_as_errors` (method, line 169) `def test_missing_required_fields_reported_as_errors(self, tmp_path)`
  - `test_invalid_types_reported_as_warnings` (method, line 180) `def test_invalid_types_reported_as_warnings(self, tmp_path)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py)

## tests/test_cors_behavior.py
- Doc: BDD behavior scenarios for the CORS policy contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_given_wildcard_in_prod_when_resolving_then_raises` (function, line 16) `def test_given_wildcard_in_prod_when_resolving_then_raises()`
  - `test_given_empty_in_dev_when_resolving_then_falls_back_to_lhost` (function, line 23) `def test_given_empty_in_dev_when_resolving_then_falls_back_to_lhost()`
  - `test_given_unknown_origin_when_handshake_then_denied` (function, line 31) `def test_given_unknown_origin_when_handshake_then_denied()`
  - `test_given_matching_origin_when_handshake_then_allowed` (function, line 41) `def test_given_matching_origin_when_handshake_then_allowed()`
- Depends on: [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/cors.py)

## tests/test_cors_policy.py
- Doc: TDD tests for the CORS policy contract.
- Layer: testing
- Language: py
- Symbols:
  - `TestResolveOrigins` (class, line 24) `class TestResolveOrigins`
  - `TestIsAllowed` (class, line 88) `class TestIsAllowed`
  - `TestFlaskSocketIOIntegration` (class, line 117) `class TestFlaskSocketIOIntegration`
  - `test_wildcard_is_rejected` (method, line 27) `def test_wildcard_is_rejected(self)`
  - `test_wildcard_in_csv_is_dropped` (method, line 31) `def test_wildcard_in_csv_is_dropped(self)`
  - `test_prod_empty_allowlist_raises` (method, line 42) `def test_prod_empty_allowlist_raises(self)`
  - `test_dev_empty_allowlist_falls_back_to_lhost` (method, line 46) `def test_dev_empty_allowlist_falls_back_to_lhost(self)`
  - `test_dev_fallback_includes_local_interface_addresses` (method, line 52) `def test_dev_fallback_includes_local_interface_addresses(self, monkeypatch)`
  - `test_csv_is_split_and_trimmed` (method, line 62) `def test_csv_is_split_and_trimmed(self)`
  - `test_list_input_is_preserved` (method, line 71) `def test_list_input_is_preserved(self)`
  - `test_empty_entries_in_csv_are_skipped` (method, line 79) `def test_empty_entries_in_csv_are_skipped(self)`
  - `test_exact_match_is_allowed` (method, line 91) `def test_exact_match_is_allowed(self)`
  - `test_non_matching_origin_is_denied` (method, line 95) `def test_non_matching_origin_is_denied(self)`
  - `test_empty_origin_is_denied` (method, line 99) `def test_empty_origin_is_denied(self)`
  - `test_other_port_on_allowed_host_is_denied` (method, line 103) `def test_other_port_on_allowed_host_is_denied(self)`
  - `test_scheme_mismatch_is_denied` (method, line 112) `def test_scheme_mismatch_is_denied(self)`
  - `test_origins_for_socketio` (method, line 120) `def test_origins_for_socketio(self)`
  - `test_origins_for_socketio_dev_fallback` (method, line 130) `def test_origins_for_socketio_dev_fallback(self)`
- Depends on: [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/cors.py)

## tests/test_credential_vault.py
- Doc: Tests for core/credential_vault.py
- Layer: testing
- Language: py
- Symbols:
  - `TestCheckDefaults` (class, line 23) `class TestCheckDefaults`
  - `TestSealUnseal` (class, line 61) `class TestSealUnseal`
  - `TestSecureDefaults` (class, line 159) `class TestSecureDefaults`
  - `test_one_orphaned_sealed_key_does_not_block_other_keys` (function, line 172) `def test_one_orphaned_sealed_key_does_not_block_other_keys(monkeypatch)`
  - `test_default_values_detected` (method, line 24) `def test_default_values_detected(self)`
  - `test_clean_payload_no_warnings` (method, line 29) `def test_clean_payload_no_warnings(self)`
  - `test_empty_keys_flagged` (method, line 44) `def test_empty_keys_flagged(self)`
  - `test_changeme_variants` (method, line 49) `def test_changeme_variants(self)`
  - `test_roundtrip` (method, line 62) `def test_roundtrip(self)`
  - `test_empty_string_passthrough` (method, line 69) `def test_empty_string_passthrough(self)`
  - `test_plaintext_passthrough` (method, line 73) `def test_plaintext_passthrough(self)`
  - `test_different_key_fails` (method, line 77) `def test_different_key_fails(self)`
  - `test_plaintext_passes_through_and_unmarked_strict_raises` (method, line 87) `def test_plaintext_passes_through_and_unmarked_strict_raises(self)`
  - `test_strict_unseals_valid_value` (method, line 92) `def test_strict_unseals_valid_value(self)`
  - `test_soft_roundtrip` (method, line 97) `def test_soft_roundtrip(self)`
  - `test_soft_plaintext_passthrough` (method, line 102) `def test_soft_plaintext_passthrough(self)`
  - `test_soft_degrades_to_empty_on_wrong_key` (method, line 106) `def test_soft_degrades_to_empty_on_wrong_key(self)`
  - `test_soft_skips_orphaned_credential_line` (method, line 111) `def test_soft_skips_orphaned_credential_line(self)`
  - `test_payload_roundtrip` (method, line 123) `def test_payload_roundtrip(self)`
  - `test_sensitive_keys_encrypted` (method, line 141) `def test_sensitive_keys_encrypted(self)`
  - `test_non_sensitive_keys_untouched` (method, line 150) `def test_non_sensitive_keys_untouched(self)`
  - `test_generates_random_values` (method, line 160) `def test_generates_random_values(self)`
  - `test_api_key_is_longer` (method, line 167) `def test_api_key_is_longer(self)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/__init__.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/credential_vault.py)

## tests/test_credentials_rotation.py
- Doc: Tests for CredMigratedCommandSet._rotate_existing_credentials.
- Layer: testing
- Language: py
- Symbols:
  - `in_tmp_sessions` (function, line 32) `def in_tmp_sessions(tmp_path, monkeypatch)`
  - `test_missing_file_returns_none` (function, line 38) `def test_missing_file_returns_none(in_tmp_sessions)`
  - `test_existing_file_is_backed_up_by_username` (function, line 42) `def test_existing_file_is_backed_up_by_username(in_tmp_sessions)`
  - `test_empty_file_uses_fallback_username` (function, line 51) `def test_empty_file_uses_fallback_username(in_tmp_sessions)`
  - `test_line_without_colon_uses_whole_token` (function, line 58) `def test_line_without_colon_uses_whole_token(in_tmp_sessions)`
  - `test_race_on_rename_is_swallowed` (function, line 65) `def test_race_on_rename_is_swallowed(in_tmp_sessions, monkeypatch)`
  - `test_oserror_on_rename_is_swallowed` (function, line 76) `def test_oserror_on_rename_is_swallowed(in_tmp_sessions, monkeypatch)`
  - `_boom` (function, line 69) `def _boom()`
  - `_boom` (function, line 80) `def _boom()`
- Depends on: [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/cred.py)

## tests/test_crypto_keyring_quiet.py
- Doc: A missing OS keyring backend must not flood the C2 log on every read.
- Layer: testing
- Language: py
- Symbols:
  - `_BrokenKeyring` (class, line 11) `class _BrokenKeyring(SimpleNamespace)`
  - `test_keyring_backend_failure_is_cached_without_warning` (function, line 19) `def test_keyring_backend_failure_is_cached_without_warning(monkeypatch, caplog)`
  - `get_password` (method, line 12) `def get_password(self, service, account)`
  - `set_password` (method, line 15) `def set_password(self, service, account, value)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/__init__.py)

## tests/test_csrf_behavior.py
- Doc: BDD behavior scenarios for the CSRF contract.
- Layer: testing
- Language: py
- Symbols:
  - `_Request` (class, line 8) `class _Request`
  - `test_given_authenticated_post_without_token_then_rejected` (function, line 16) `def test_given_authenticated_post_without_token_then_rejected()`
  - `test_given_authenticated_post_with_valid_token_then_allowed` (function, line 23) `def test_given_authenticated_post_with_valid_token_then_allowed()`
  - `test_given_login_path_without_token_then_allowed` (function, line 35) `def test_given_login_path_without_token_then_allowed()`
  - `test_given_get_request_then_always_allowed` (function, line 42) `def test_given_get_request_then_always_allowed()`
  - `__init__` (method, line 9) `def __init__(self, method, path, headers, form)`
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf.py)

## tests/test_csrf_flow_e2e.py
- Doc: End-to-end tests for the CSRF token flow of the LazyOwn C2 dashboard.
- Layer: testing
- Language: py
- Symbols:
  - `_build_app` (function, line 30) `def _build_app(csrf_enabled)`
  - `_login` (function, line 76) `def _login(client)`
  - `_read_token_cookie` (function, line 82) `def _read_token_cookie(client)`
  - `TestDashboardFlow` (class, line 86) `class TestDashboardFlow`
  - `TestCliChannel` (class, line 160) `class TestCliChannel`
  - `TestGateToggle` (class, line 182) `class TestGateToggle`
  - `TestSessionKeyBinding` (class, line 192) `class TestSessionKeyBinding`
  - `index` (function, line 50) `def index()`
  - `requires_auth_or_session` (function, line 55) `def requires_auth_or_session(view)`
  - `issue_command` (function, line 70) `def issue_command()`
  - `test_authenticated_post_without_token_is_403` (method, line 87) `def test_authenticated_post_without_token_is_403(self)`
  - `test_authenticated_post_with_echoed_token_is_200` (method, line 95) `def test_authenticated_post_with_echoed_token_is_200(self)`
  - `test_hidden_form_field_fallback_is_200` (method, line 109) `def test_hidden_form_field_fallback_is_200(self)`
  - `test_get_renders_token_into_template` (method, line 121) `def test_get_renders_token_into_template(self)`
  - `test_token_is_stable_across_requests` (method, line 129) `def test_token_is_stable_across_requests(self)`
  - `test_anonymous_visitor_gets_no_token_and_is_rejected` (method, line 139) `def test_anonymous_visitor_gets_no_token_and_is_rejected(self)`
  - `test_wrong_token_is_403` (method, line 147) `def test_wrong_token_is_403(self)`
  - `test_basic_auth_post_without_token_is_allowed` (method, line 161) `def test_basic_auth_post_without_token_is_allowed(self)`
  - `test_basic_auth_with_wrong_password_is_rejected` (method, line 171) `def test_basic_auth_with_wrong_password_is_rejected(self)`
  - `test_disabled_gate_allows_tokenless_post` (method, line 183) `def test_disabled_gate_allows_tokenless_post(self)`
  - `test_ensure_session_key_is_stable` (method, line 193) `def test_ensure_session_key_is_stable(self)`
  - `test_lazyc2_wires_the_real_flow` (method, line 203) `def test_lazyc2_wires_the_real_flow(self)`
  - `wrapper` (function, line 57) `def wrapper()`
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf_flow.py)

## tests/test_csrf_policy.py
- Doc: TDD tests for the CSRF policy contract.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeRequest` (class, line 26) `class _FakeRequest`
  - `TestTokenIssuance` (class, line 34) `class TestTokenIssuance`
  - `TestTokenValidation` (class, line 56) `class TestTokenValidation`
  - `TestExemptions` (class, line 81) `class TestExemptions`
  - `TestRequestExtraction` (class, line 96) `class TestRequestExtraction`
  - `TestCheckRequest` (class, line 123) `class TestCheckRequest`
  - `__init__` (method, line 27) `def __init__(self, headers, form, path, method)`
  - `test_issue_returns_string` (method, line 37) `def test_issue_returns_string(self)`
  - `test_issue_is_deterministic_for_same_session` (method, line 43) `def test_issue_is_deterministic_for_same_session(self)`
  - `test_issue_is_unique_across_sessions` (method, line 49) `def test_issue_is_unique_across_sessions(self)`
  - `test_valid_token_passes` (method, line 59) `def test_valid_token_passes(self)`
  - `test_missing_token_fails` (method, line 64) `def test_missing_token_fails(self)`
  - `test_unknown_session_fails` (method, line 70) `def test_unknown_session_fails(self)`
  - `test_wrong_token_fails` (method, line 75) `def test_wrong_token_fails(self)`
  - `test_exempt_path_passes_without_token` (method, line 84) `def test_exempt_path_passes_without_token(self)`
  - `test_non_exempt_path_fails_check` (method, line 90) `def test_non_exempt_path_fails_check(self)`
  - `test_extract_header` (method, line 99) `def test_extract_header(self)`
  - `test_extract_form` (method, line 104) `def test_extract_form(self)`
  - `test_extract_header_takes_precedence` (method, line 109) `def test_extract_header_takes_precedence(self)`
  - `test_extract_returns_none_when_missing` (method, line 117) `def test_extract_returns_none_when_missing(self)`
  - `test_safe_methods_bypass` (method, line 126) `def test_safe_methods_bypass(self)`
  - `test_mutating_without_token_fails` (method, line 131) `def test_mutating_without_token_fails(self)`
  - `test_mutating_with_valid_token_passes` (method, line 136) `def test_mutating_with_valid_token_passes(self)`
  - `test_exempt_path_with_no_token_still_passes` (method, line 146) `def test_exempt_path_with_no_token_still_passes(self)`
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf.py)

## tests/test_ctf_capture.py
- Doc: CTF capture checker contracts: evidence must be bound and unspoofable.
- Layer: testing
- Language: py
- Symbols:
  - `test_http_headers_and_staged_paths_are_not_credentials` (function, line 13) `def test_http_headers_and_staged_paths_are_not_credentials()`
  - `test_real_credential_pair_is_captured` (function, line 26) `def test_real_credential_pair_is_captured()`
  - `test_generated_headers_do_not_credit_apache_trace` (function, line 30) `def test_generated_headers_do_not_credit_apache_trace(tmp_path)`
  - `test_apache_trace_binds_to_http_trace` (function, line 41) `def test_apache_trace_binds_to_http_trace(tmp_path)`
  - `test_vnc_info_binds_to_vnc_checker` (function, line 52) `def test_vnc_info_binds_to_vnc_checker(tmp_path)`
  - `test_smbclient_machine_listing_is_captured` (function, line 59) `def test_smbclient_machine_listing_is_captured(tmp_path)`
  - `test_rid_cycling_has_portable_lookupsid_fallback` (function, line 72) `def test_rid_cycling_has_portable_lookupsid_fallback()`
  - `test_nfs_export_list_is_captured` (function, line 79) `def test_nfs_export_list_is_captured(tmp_path)`
  - `test_smtp_vrfy_250_is_captured` (function, line 90) `def test_smtp_vrfy_250_is_captured(tmp_path)`
  - `test_unbound_vector_never_borrows_shell_evidence` (function, line 101) `def test_unbound_vector_never_borrows_shell_evidence()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_ctf_signalman.py
- Doc: Signalman contracts: a sweep never erases an already-captured vector.
- Layer: testing
- Language: py
- Symbols:
  - `test_collect_preserves_existing_capture` (function, line 11) `def test_collect_preserves_existing_capture(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_daemon_loop.py
- Doc: BDD tests for the integrated autonomous loop in the daemon.
- Layer: testing
- Language: py
- Symbols:
  - `_Phase` (class, line 25) `class _Phase`
  - `_World` (class, line 31) `class _World`
  - `_Parser` (class, line 51) `class _Parser`
  - `_Strategy` (class, line 59) `class _Strategy`
  - `_EmptyPlanner` (class, line 75) `class _EmptyPlanner`
  - `_patch` (function, line 81) `def _patch(monkeypatch, tmp_path)`
  - `_events` (function, line 103) `def _events(tmp_path)`
  - `_run` (function, line 111) `def _run(monkeypatch, tmp_path, objective, commands, planner, world, max_steps)`
  - `test_loop_ends_when_no_new_direction` (function, line 136) `def test_loop_ends_when_no_new_direction(monkeypatch, tmp_path)`
  - `test_loop_skips_unapproved_gated_command` (function, line 144) `def test_loop_skips_unapproved_gated_command(monkeypatch, tmp_path)`
  - `test_loop_stops_when_objective_proven` (function, line 174) `def test_loop_stops_when_objective_proven(monkeypatch, tmp_path)`
  - `test_loop_skips_duplicate_success` (function, line 182) `def test_loop_skips_duplicate_success(monkeypatch, tmp_path)`
  - `test_decompose_goal_splits_compound` (function, line 229) `def test_decompose_goal_splits_compound(tmp_path)`
  - `test_marker_helpers_extract_real_output` (function, line 249) `def test_marker_helpers_extract_real_output()`
  - `__init__` (method, line 26) `def __init__(self, value)`
  - `__init__` (method, line 32) `def __init__(self, state)`
  - `get_phase` (method, line 36) `def get_phase(self)`
  - `snapshot` (method, line 40) `def snapshot(self)`
  - `update_from_findings` (method, line 44) `def update_from_findings(self, _findings)`
  - `update_host` (method, line 47) `def update_host(self, _target)`
  - `parse` (method, line 52) `def parse(self, _output, host, tool)`
  - `__init__` (method, line 60) `def __init__(self, commands)`
  - `next_command` (method, line 65) `def next_command(self, target, phase, services, os_hint, goal)`
  - `register_output` (method, line 71) `def register_output(self, _output, _command, platform, success)`
  - `plan` (method, line 76) `def plan(self, _target, max_candidates)`
  - `_fake_os` (function, line 89) `def _fake_os(_target, _loop)`
  - `_fake_get_db` (function, line 97) `def _fake_get_db(db_path)`
  - `_RepeatPlanner` (class, line 186) `class _RepeatPlanner`
  - `__init__` (method, line 187) `def __init__(self)`
  - `plan` (method, line 191) `def plan(self, target, max_candidates)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/obs_parser.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/planner.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_objective.py)

## tests/test_db.py
- Doc: Tests for modules.db — LazyOwnDB SQLite layer.
- Layer: testing
- Language: py
- Symbols:
  - `fresh_db` (function, line 20) `def fresh_db()`
  - `TestLazyOwnDB` (class, line 28) `class TestLazyOwnDB`
  - `test_initial_schema` (method, line 29) `def test_initial_schema(self, fresh_db)`
  - `test_workspace_create_and_list` (method, line 46) `def test_workspace_create_and_list(self, fresh_db)`
  - `test_duplicate_workspace_returns_negative_one` (method, line 54) `def test_duplicate_workspace_returns_negative_one(self, fresh_db)`
  - `test_host_crud` (method, line 60) `def test_host_crud(self, fresh_db)`
  - `test_host_upsert_updates_existing` (method, line 73) `def test_host_upsert_updates_existing(self, fresh_db)`
  - `test_service_crud` (method, line 82) `def test_service_crud(self, fresh_db)`
  - `test_credential_storage` (method, line 94) `def test_credential_storage(self, fresh_db)`
  - `test_csv_export` (method, line 105) `def test_csv_export(self, fresh_db)`
  - `test_nmap_xml_import` (method, line 114) `def test_nmap_xml_import(self, fresh_db, tmp_path)`
  - `test_workspace_delete` (method, line 144) `def test_workspace_delete(self, fresh_db)`
  - `test_loot_and_notes` (method, line 151) `def test_loot_and_notes(self, fresh_db)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py)

## tests/test_db_writer.py
- Doc: Tests for the single-writer asynchronous database queue.
- Layer: testing
- Language: py
- Symbols:
  - `_make_db` (function, line 11) `def _make_db(tmp_path)`
  - `test_async_submit_persists_via_single_writer` (function, line 15) `def test_async_submit_persists_via_single_writer(tmp_path)`
  - `test_submit_never_blocks_when_queue_full` (function, line 36) `def test_submit_never_blocks_when_queue_full(tmp_path)`
  - `test_failing_op_is_isolated` (function, line 59) `def test_failing_op_is_isolated(tmp_path)`
  - `test_synchronous_mode_applies_inline` (function, line 85) `def test_synchronous_mode_applies_inline(tmp_path)`
  - `test_singleton_submit_roundtrip` (function, line 95) `def test_singleton_submit_roundtrip(tmp_path)`
  - `_blocking` (function, line 40) `def _blocking(_db)`
  - `_boom` (function, line 65) `def _boom(_db)`
  - `_ok` (function, line 70) `def _ok(db)`
  - `_write` (function, line 23) `def _write(db, host)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py), [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db_writer.py)

## tests/test_detection_calibration.py
- Layer: testing
- Language: py
- Symbols:
  - `test_oracle_default_unchanged` (function, line 11) `def test_oracle_default_unchanged()`
  - `test_oracle_calibration_can_raise_but_never_lower_risk` (function, line 20) `def test_oracle_calibration_can_raise_but_never_lower_risk()`
  - `test_oracle_weight_is_clamped` (function, line 33) `def test_oracle_weight_is_clamped()`
  - `test_technique_for_rules` (function, line 38) `def test_technique_for_rules()`
  - `test_feed_adjust_v1_and_v2` (function, line 44) `def test_feed_adjust_v1_and_v2(tmp_path)`
  - `test_feed_without_feedback_is_noop` (function, line 66) `def test_feed_without_feedback_is_noop(tmp_path)`
  - `test_opsec_oracle_prior_raises_gate` (function, line 72) `def test_opsec_oracle_prior_raises_gate()`
  - `test_opsec_prior_below_threshold_keeps_gate` (function, line 79) `def test_opsec_prior_below_threshold_keeps_gate()`
  - `test_coverage_gap` (function, line 85) `def test_coverage_gap()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_feed.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_oracle.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/opsec_scorer.py)

## tests/test_detection_map.py
- Doc: Every capability maps to an existing detection artefact.
- Layer: testing
- Language: py
- Symbols:
  - `test_every_capability_detection_file_exists` (function, line 18) `def test_every_capability_detection_file_exists()`
  - `test_command_keywords_route_to_the_right_rule` (function, line 23) `def test_command_keywords_route_to_the_right_rule()`
  - `test_unknown_capability_is_empty` (function, line 30) `def test_unknown_capability_is_empty()`
  - `test_vector_detection_defaults_to_exploitation` (function, line 34) `def test_vector_detection_defaults_to_exploitation()`
  - `test_step_outcome_serializes_detection` (function, line 42) `def test_step_outcome_serializes_detection()`
  - `_Vec` (class, line 35) `class _Vec`
- Depends on: [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py), [`modules/detection_map.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_map.py)

## tests/test_doctor.py
- Doc: tests/test_doctor.py  Tests for the preflight environment health check in ``cli.doctor``.
- Layer: testing
- Language: py
- Symbols:
  - `TestPythonVersion` (class, line 32) `class TestPythonVersion`
  - `TestVirtualEnv` (class, line 51) `class TestVirtualEnv`
  - `TestPackages` (class, line 72) `class TestPackages`
  - `TestFileChecks` (class, line 107) `class TestFileChecks`
  - `TestSecListsAndTools` (class, line 129) `class TestSecListsAndTools`
  - `TestReportAggregation` (class, line 155) `class TestReportAggregation`
  - `TestGatherAndRun` (class, line 184) `class TestGatherAndRun`
  - `test_supported_version_is_ok` (method, line 33) `def test_supported_version_is_ok(self)`
  - `test_exact_minimum_is_ok` (method, line 37) `def test_exact_minimum_is_ok(self)`
  - `test_old_version_fails` (method, line 41) `def test_old_version_fails(self)`
  - `test_uses_live_interpreter_by_default` (method, line 46) `def test_uses_live_interpreter_by_default(self)`
  - `test_active_venv_is_ok` (method, line 52) `def test_active_venv_is_ok(self, tmp_path)`
  - `test_inactive_with_env_dir_warns_to_activate` (method, line 56) `def test_inactive_with_env_dir_warns_to_activate(self, tmp_path)`
  - `test_no_venv_anywhere_warns_to_install` (method, line 62) `def test_no_venv_anywhere_warns_to_install(self, tmp_path)`
  - `test_none_base_prefix_collapses_to_prefix` (method, line 67) `def test_none_base_prefix_collapses_to_prefix(self, tmp_path)`
  - `test_present_required_package_is_ok` (method, line 73) `def test_present_required_package_is_ok(self)`
  - `test_missing_required_package_fails` (method, line 78) `def test_missing_required_package_fails(self)`
  - `test_missing_optional_package_warns` (method, line 84) `def test_missing_optional_package_warns(self)`
  - `test_finder_exception_treated_as_missing` (method, line 89) `def test_finder_exception_treated_as_missing(self)`
  - `test_default_registry_has_core_packages` (method, line 97) `def test_default_registry_has_core_packages(self)`
  - `test_import_name_differs_from_pip_name_where_expected` (method, line 101) `def test_import_name_differs_from_pip_name_where_expected(self)`
  - `test_payload_present_is_ok` (method, line 108) `def test_payload_present_is_ok(self, tmp_path)`
  - `test_payload_missing_fails` (method, line 112) `def test_payload_missing_fails(self, tmp_path)`
  - `test_certificates_present_is_ok` (method, line 117) `def test_certificates_present_is_ok(self, tmp_path)`
  - `test_certificates_partial_warns` (method, line 122) `def test_certificates_partial_warns(self, tmp_path)`
  - `test_seclists_found_is_ok` (method, line 130) `def test_seclists_found_is_ok(self)`
  - `test_seclists_missing_warns` (method, line 135) `def test_seclists_missing_warns(self)`
  - `test_external_tools_present_and_missing` (method, line 139) `def test_external_tools_present_and_missing(self)`
  - `test_overall_status_ok_when_all_ok` (method, line 156) `def test_overall_status_ok_when_all_ok(self)`
  - `test_overall_status_warn_with_warnings_only` (method, line 161) `def test_overall_status_warn_with_warnings_only(self)`
  - `test_overall_status_fail_trips_healthy` (method, line 171) `def test_overall_status_fail_trips_healthy(self)`
  - `test_gather_report_populates_all_sections` (method, line 185) `def test_gather_report_populates_all_sections(self, tmp_path)`
  - `test_run_returns_report_without_raising` (method, line 194) `def test_run_returns_report_without_raising(self, tmp_path)`
  - `boom` (function, line 90) `def boom(name)`
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/__init__.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/wizard.py)

## tests/test_e2e_beacon_tls.py
- Doc: The beacon E2E harness honours the same c2_tls_verify modes as operators.
- Layer: testing
- Language: py
- Symbols:
  - `test_auto_mode_pins_the_repository_certificate` (function, line 15) `def test_auto_mode_pins_the_repository_certificate()`
  - `test_true_mode_uses_the_system_store` (function, line 22) `def test_true_mode_uses_the_system_store()`
  - `test_false_mode_is_an_explicit_opt_out` (function, line 27) `def test_false_mode_is_an_explicit_opt_out()`
  - `test_custom_bundle_path_is_honoured` (function, line 33) `def test_custom_bundle_path_is_honoured(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_emulation_runner.py
- Doc: Emulation runner BDD contract: resolve, execute, normalize, publish.
- Layer: testing
- Language: py
- Symbols:
  - `FakeTest` (class, line 19) `class FakeTest`
  - `FakeResolver` (class, line 30) `class FakeResolver`
  - `test_runner_executes_normalizes_and_publishes` (function, line 40) `def test_runner_executes_normalizes_and_publishes(tmp_path)`
  - `test_runner_dry_run_never_calls_executor` (function, line 64) `def test_runner_dry_run_never_calls_executor(tmp_path)`
  - `test_runner_skips_manual_tests_by_default` (function, line 81) `def test_runner_skips_manual_tests_by_default(tmp_path)`
  - `test_runner_resolves_playbook_techniques` (function, line 96) `def test_runner_resolves_playbook_techniques(tmp_path)`
  - `test_runner_requires_techniques` (function, line 114) `def test_runner_requires_techniques(tmp_path)`
  - `test_run_steps_handles_dry_run_and_failures` (function, line 121) `def test_run_steps_handles_dry_run_and_failures()`
  - `test_bridge_emulate_delegates_to_runner` (function, line 140) `def test_bridge_emulate_delegates_to_runner(monkeypatch, tmp_path)`
  - `test_engine_prefers_yaml_command_chain` (function, line 162) `def test_engine_prefers_yaml_command_chain(monkeypatch)`
  - `test_run_steps_dry_run_never_publishes` (function, line 187) `def test_run_steps_dry_run_never_publishes()`
  - `test_outcome_metadata_uses_scan_dir` (function, line 197) `def test_outcome_metadata_uses_scan_dir(tmp_path)`
  - `test_resolver_errors_are_reported_not_hidden` (function, line 210) `def test_resolver_errors_are_reported_not_hidden(tmp_path)`
  - `__init__` (method, line 33) `def __init__(self, tests)`
  - `list_for_technique` (method, line 36) `def list_for_technique(self, technique, platform)`
  - `executor` (function, line 45) `def executor(command)`
  - `executor` (function, line 130) `def executor(command)`
  - `_Runner` (class, line 146) `class _Runner`
  - `Broken` (class, line 213) `class Broken(FakeResolver)`
  - `__init__` (method, line 147) `def __init__(self)`
  - `run` (method, line 150) `def run(self, target)`
  - `list_for_technique` (method, line 214) `def list_for_technique(self, technique, platform)`
- Depends on: [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/apt_playbooks.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/autonomous_exploit_engine.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/emulation_runner.py)

## tests/test_engage_gates.py
- Doc: BDD tests for gates and transcripts in the live engage path.
- Layer: testing
- Language: py
- Symbols:
  - `_ScriptedRunner` (class, line 23) `class _ScriptedRunner`
  - `_RecorderNarrator` (class, line 44) `class _RecorderNarrator`
  - `_approved_gate` (function, line 56) `def _approved_gate()`
  - `temp_sessions` (function, line 62) `def temp_sessions(tmp_path, monkeypatch)`
  - `_orch` (function, line 73) `def _orch(target, scripted, plan, guard)`
  - `test_denied_command_never_executes` (function, line 87) `def test_denied_command_never_executes(temp_sessions)`
  - `test_duplicate_success_is_skipped` (function, line 109) `def test_duplicate_success_is_skipped(temp_sessions)`
  - `test_scan_step_skipped_when_scan_held` (function, line 125) `def test_scan_step_skipped_when_scan_held(temp_sessions)`
  - `test_executed_steps_leave_transcript_and_evidence` (function, line 142) `def test_executed_steps_leave_transcript_and_evidence(temp_sessions)`
  - `test_notify_journal_written_for_findings` (function, line 158) `def test_notify_journal_written_for_findings(temp_sessions)`
  - `test_no_new_direction_when_world_unchanged` (function, line 168) `def test_no_new_direction_when_world_unchanged(temp_sessions, monkeypatch)`
  - `test_planner_intent_executes_mapped_verb` (function, line 178) `def test_planner_intent_executes_mapped_verb(temp_sessions, monkeypatch)`
  - `test_planner_fallback_pushes_forward` (function, line 197) `def test_planner_fallback_pushes_forward(temp_sessions, monkeypatch)`
  - `test_latest_hint_renders_newest_event` (function, line 222) `def test_latest_hint_renders_newest_event(tmp_path)`
  - `test_engage_summary_counts_ran_and_skipped` (function, line 246) `def test_engage_summary_counts_ran_and_skipped(temp_sessions, monkeypatch)`
  - `__init__` (method, line 26) `def __init__(self, scripted)`
  - `run` (method, line 31) `def run(self, command, timeout)`
  - `name` (method, line 39) `def name(self)`
  - `__init__` (method, line 47) `def __init__(self)`
  - `narrate` (method, line 51) `def narrate(self, kind)`
  - `_Dispatcher` (class, line 184) `class _Dispatcher`
  - `_EmptyPlanner` (class, line 205) `class _EmptyPlanner`
  - `_Dispatcher` (class, line 210) `class _Dispatcher`
  - `_Narrator` (class, line 252) `class _Narrator(_RecorderNarrator)`
  - `suggest` (method, line 185) `def suggest(self)`
  - `plan` (method, line 206) `def plan(self, target, max_candidates)`
  - `suggest` (method, line 211) `def suggest(self)`
  - `narrate` (method, line 253) `def narrate(self, kind, message)`
- Depends on: [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intercept.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/planner.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py)

## tests/test_evidence_bindings.py
- Doc: Evidence snapshots survive traffic rotation and re-bind idempotently.
- Layer: testing
- Language: py
- Symbols:
  - `test_preserve_fetch_and_has` (function, line 8) `def test_preserve_fetch_and_has(tmp_path)`
  - `test_rebinding_same_digest_does_not_rewrite` (function, line 18) `def test_rebinding_same_digest_does_not_rewrite(tmp_path)`
  - `test_unsafe_digest_is_rejected` (function, line 28) `def test_unsafe_digest_is_rejected(tmp_path)`
- Depends on: [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/evidence_store.py)

## tests/test_exploit_engine_target_io.py
- Doc: Post-exploitation checks must run on the target, never the operator host.
- Layer: testing
- Language: py
- Symbols:
  - `_PrivescEngine` (class, line 11) `class _PrivescEngine(ExploitPrivescMixin)`
  - `_PivotEngine` (class, line 16) `class _PivotEngine(ExploitPivotMixin)`
  - `_profile` (function, line 21) `def _profile(ip)`
  - `_forbid_local_exec` (function, line 25) `def _forbid_local_exec(monkeypatch)`
  - `test_privesc_uses_the_target_session` (function, line 34) `def test_privesc_uses_the_target_session(monkeypatch)`
  - `test_privesc_refuses_without_a_live_session` (function, line 47) `def test_privesc_refuses_without_a_live_session(monkeypatch)`
  - `test_pivot_discovery_reads_the_target` (function, line 58) `def test_pivot_discovery_reads_the_target(monkeypatch)`
  - `test_pivot_discovery_refuses_without_a_session` (function, line 71) `def test_pivot_discovery_refuses_without_a_session(monkeypatch)`
  - `_apply_stealth_delay` (method, line 12) `def _apply_stealth_delay(self)`
  - `_get_os_type` (method, line 17) `def _get_os_type(self, profile)`
  - `_boom` (function, line 28) `def _boom()`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit/session_manager.py), [`modules/exploit_engine/pivot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploit_engine/pivot.py), [`modules/exploit_engine/privesc.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploit_engine/privesc.py)

## tests/test_external_assets.py
- Layer: testing
- Language: py
- Symbols:
  - `_addon` (function, line 4) `def _addon(path, name)`
  - `test_addon_dirs_primary_first` (function, line 11) `def test_addon_dirs_primary_first(monkeypatch, tmp_path)`
  - `test_corpus_campaign_dirs` (function, line 26) `def test_corpus_campaign_dirs(monkeypatch, tmp_path)`
  - `test_addon_dirs_deduplicate` (function, line 35) `def test_addon_dirs_deduplicate(monkeypatch, tmp_path)`
  - `test_verb_catalog_sees_external_addon` (function, line 47) `def test_verb_catalog_sees_external_addon(monkeypatch, tmp_path)`
  - `test_verb_manifest_merges_external` (function, line 62) `def test_verb_manifest_merges_external(monkeypatch, tmp_path)`
  - `test_apt_playbook_engine_loads_external` (function, line 80) `def test_apt_playbook_engine_loads_external(monkeypatch, tmp_path)`
  - `test_integrity_policy_allows_unlisted_files` (function, line 95) `def test_integrity_policy_allows_unlisted_files(tmp_path)`
  - `test_integrity_policy_pins_listed_files` (function, line 102) `def test_integrity_policy_pins_listed_files(tmp_path)`
  - `test_verb_manifest_skips_poisoned_overlay` (function, line 114) `def test_verb_manifest_skips_poisoned_overlay(monkeypatch, tmp_path)`
  - `test_apt_playbook_engine_skips_poisoned_overlay` (function, line 133) `def test_apt_playbook_engine_skips_poisoned_overlay(monkeypatch, tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_fallback_overlay.py
- Layer: testing
- Language: py
- Symbols:
  - `_overlay` (function, line 5) `def _overlay(tmp_path, body)`
  - `test_overlay_parses_and_drops_unknown` (function, line 11) `def test_overlay_parses_and_drops_unknown(tmp_path)`
  - `test_overlay_malformed_is_empty` (function, line 37) `def test_overlay_malformed_is_empty(tmp_path)`
  - `test_arbiter_uses_overlay_after_curated` (function, line 43) `def test_arbiter_uses_overlay_after_curated(tmp_path)`
  - `test_default_arbiter_unchanged_without_overlay` (function, line 66) `def test_default_arbiter_unchanged_without_overlay(monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/failure_verdict.py)


Next: [KB_tests_p6.md](Agent-KB_tests_p6)
