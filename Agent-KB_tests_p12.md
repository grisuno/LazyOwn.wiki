# Subsystem: tests (page 12 of 39)
Previous: [KB_tests_p11.md](Agent-KB_tests_p11)

## tests/test_credential_file_repair.py
- Doc: Credentials file repair after AES key rotation.
- Layer: testing
- Language: py
- Symbols:
  - `test_orphaned_sealed_lines_are_removed_and_file_rewritten` (function, line 11) `def test_orphaned_sealed_lines_are_removed_and_file_rewritten(tmp_path)`
  - `test_decryptable_sealed_lines_are_preserved_verbatim` (function, line 26) `def test_decryptable_sealed_lines_are_preserved_verbatim(tmp_path)`
  - `test_is_sealed_value_distinguishes_plaintext` (function, line 41) `def test_is_sealed_value_distinguishes_plaintext(tmp_path)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py)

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
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py)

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
- Depends on: [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cred.py)

## tests/test_crypto_keyring_quiet.py
- Doc: A missing OS keyring backend must not flood the C2 log on every read.
- Layer: testing
- Language: py
- Symbols:
  - `_BrokenKeyring` (class, line 11) `class _BrokenKeyring(SimpleNamespace)`
  - `test_keyring_backend_failure_is_cached_without_warning` (function, line 19) `def test_keyring_backend_failure_is_cached_without_warning(monkeypatch, caplog)`
  - `get_password` (method, line 12) `def get_password(self, service, account)`
  - `set_password` (method, line 15) `def set_password(self, service, account, value)`
- Depends on: [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/__init__.py)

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
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py)

## tests/test_csrf_cookie_flags.py
- Doc: Contract: CSRF cookie hardening (HttpOnly key, JS-readable token, Secure).
- Layer: testing
- Language: py
- Symbols:
  - `_app` (function, line 12) `def _app(secure_fn)`
  - `_login` (function, line 30) `def _login(client)`
  - `_set_cookie_headers` (function, line 36) `def _set_cookie_headers(response)`
  - `test_key_cookie_httponly_token_cookie_readable` (function, line 40) `def test_key_cookie_httponly_token_cookie_readable()`
  - `test_plain_http_no_secure_flag` (function, line 53) `def test_plain_http_no_secure_flag()`
  - `test_secure_fn_adds_secure_flag` (function, line 61) `def test_secure_fn_adds_secure_flag()`
  - `test_https_request_adds_secure_flag_without_fn` (function, line 71) `def test_https_request_adds_secure_flag_without_fn()`
  - `test_lazyc2_passes_secure_fn` (function, line 81) `def test_lazyc2_passes_secure_fn()`
  - `index` (function, line 24) `def index()`
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py)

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
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py)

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
- Depends on: [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_ctf_signalman.py
- Doc: Signalman contracts: a sweep never erases an already-captured vector.
- Layer: testing
- Language: py
- Symbols:
  - `test_collect_preserves_existing_capture` (function, line 11) `def test_collect_preserves_existing_capture(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_cve_local.py
- Doc: CVE local snapshot tests: sync, search, service context, status.
- Layer: testing
- Language: py
- Symbols:
  - `db` (function, line 15) `def db(tmp_path)`
  - `_fake_nvd_page` (function, line 19) `def _fake_nvd_page(start_index, count, total)`
  - `TestSync` (class, line 55) `class TestSync`
  - `TestSearch` (class, line 102) `class TestSearch`
  - `TestServiceContext` (class, line 148) `class TestServiceContext`
  - `TestShared` (class, line 173) `class TestShared`
  - `test_nvd_sync_pages_into_rows` (method, line 56) `def test_nvd_sync_pages_into_rows(self, db, monkeypatch)`
  - `test_nvd_sync_offline_keeps_empty` (method, line 72) `def test_nvd_sync_offline_keeps_empty(self, db)`
  - `test_exploitdb_sync_parses_cves` (method, line 80) `def test_exploitdb_sync_parses_cves(self, db)`
  - `test_exploitdb_offline_reports_zero` (method, line 95) `def test_exploitdb_offline_reports_zero(self, db)`
  - `test_exact_cve_and_description` (method, line 103) `def test_exact_cve_and_description(self, db)`
  - `test_version_filter` (method, line 109) `def test_version_filter(self, db)`
  - `test_exploit_ids_attached` (method, line 114) `def test_exploit_ids_attached(self, db)`
  - `test_search_empty_keyword` (method, line 144) `def test_search_empty_keyword(self, db)`
  - `test_store_and_read_context` (method, line 149) `def test_store_and_read_context(self, db)`
  - `test_ttl_expiry` (method, line 159) `def test_ttl_expiry(self, db)`
  - `test_unknown_host_empty` (method, line 166) `def test_unknown_host_empty(self, db)`
  - `test_empty_host_noop` (method, line 169) `def test_empty_host_noop(self, db)`
  - `test_shared_status` (method, line 174) `def test_shared_status(self, monkeypatch, tmp_path)`
  - `test_schema_has_indexes` (method, line 179) `def test_schema_has_indexes(self, db)`
  - `fetcher` (function, line 60) `def fetcher(url, headers)`
  - `fetcher` (function, line 73) `def fetcher(url, headers)`
  - `fetcher` (function, line 87) `def fetcher(url, headers)`
  - `fetcher` (function, line 96) `def fetcher(url, headers)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/cve_local.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cve_local.py)

## tests/test_cve_pipeline.py
- Doc: CVE pipeline tests: loop/apt_chain findings must reach the intel graph.
- Layer: testing
- Language: py
- Symbols:
  - `_graph_payload` (function, line 11) `def _graph_payload(nodes)`
  - `test_extract_hosts_captures_services_versions_and_cves` (function, line 16) `def test_extract_hosts_captures_services_versions_and_cves()`
  - `_StubWorld` (class, line 38) `class _StubWorld`
  - `test_pull_to_world_model_writes_services_and_cves` (function, line 64) `def test_pull_to_world_model_writes_services_and_cves(tmp_path, monkeypatch)`
  - `test_intel_graph_exposes_cve_nodes_with_heat` (function, line 97) `def test_intel_graph_exposes_cve_nodes_with_heat()`
  - `__init__` (method, line 41) `def __init__(self)`
  - `add_host` (method, line 44) `def add_host(self, ip)`
  - `set_os_hint` (method, line 47) `def set_os_hint(self, ip, hint)`
  - `add_service` (method, line 51) `def add_service(self, ip, port, name, version, protocol)`
  - `add_vulnerability` (method, line 55) `def add_vulnerability(self, description, host, cve, severity)`
  - `snapshot` (method, line 60) `def snapshot(self)`
- Depends on: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intel_fusion.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_bridge.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## tests/test_daemon_control.py
- Doc: Unit tests for skills.daemon_control.
- Layer: testing
- Language: py
- Symbols:
  - `sessions_dir` (function, line 46) `def sessions_dir(tmp_path)`
  - `test_default_state_roundtrip` (function, line 52) `def test_default_state_roundtrip(sessions_dir)`
  - `test_set_mode_persists_and_normalises_invalid` (function, line 63) `def test_set_mode_persists_and_normalises_invalid(sessions_dir)`
  - `test_state_from_dict_sanitises_unknown_mode` (function, line 74) `def test_state_from_dict_sanitises_unknown_mode()`
  - `test_state_from_dict_preserves_pending` (function, line 80) `def test_state_from_dict_preserves_pending()`
  - `test_pause_resume_round_trip` (function, line 102) `def test_pause_resume_round_trip(sessions_dir)`
  - `test_add_remove_clear_veto` (function, line 112) `def test_add_remove_clear_veto(sessions_dir)`
  - `test_add_veto_rejects_empty_token` (function, line 128) `def test_add_veto_rejects_empty_token(sessions_dir)`
  - `test_is_vetoed_uses_first_token` (function, line 135) `def test_is_vetoed_uses_first_token(sessions_dir)`
  - `test_set_focus_replaces_list` (function, line 143) `def test_set_focus_replaces_list(sessions_dir)`
  - `test_target_in_focus_defaults_to_true_when_no_focus` (function, line 153) `def test_target_in_focus_defaults_to_true_when_no_focus(sessions_dir)`
  - `test_propose_decide_consume_cycle` (function, line 163) `def test_propose_decide_consume_cycle(sessions_dir)`
  - `test_decide_rejects_invalid_decision` (function, line 183) `def test_decide_rejects_invalid_decision(sessions_dir)`
  - `test_decide_with_unknown_id_returns_none` (function, line 191) `def test_decide_with_unknown_id_returns_none(sessions_dir)`
  - `test_consume_expires_overdue_pending` (function, line 198) `def test_consume_expires_overdue_pending(sessions_dir)`
  - `test_pending_action_is_expired_only_when_still_pending` (function, line 209) `def test_pending_action_is_expired_only_when_still_pending()`
  - `test_wait_for_decision_returns_approved` (function, line 221) `def test_wait_for_decision_returns_approved(sessions_dir)`
  - `test_wait_for_decision_expires_after_ttl` (function, line 237) `def test_wait_for_decision_expires_after_ttl(sessions_dir)`
  - `test_wait_for_decision_polls_until_decided` (function, line 252) `def test_wait_for_decision_polls_until_decided(sessions_dir)`
  - `test_wait_until_unpaused_returns_true_when_already_running` (function, line 274) `def test_wait_until_unpaused_returns_true_when_already_running(sessions_dir)`
  - `test_wait_until_unpaused_returns_false_after_max_wait` (function, line 288) `def test_wait_until_unpaused_returns_false_after_max_wait(sessions_dir)`
  - `test_wait_until_unpaused_returns_true_after_resume` (function, line 310) `def test_wait_until_unpaused_returns_true_after_resume(sessions_dir)`
  - `test_save_writes_atomic_file_with_restricted_mode` (function, line 331) `def test_save_writes_atomic_file_with_restricted_mode(sessions_dir)`
  - `test_load_returns_defaults_on_invalid_json` (function, line 342) `def test_load_returns_defaults_on_invalid_json(sessions_dir)`
  - `test_concurrent_save_serialised_by_lock` (function, line 352) `def test_concurrent_save_serialised_by_lock(sessions_dir)`
  - `_sleep` (function, line 257) `def _sleep(_seconds)`
  - `_now` (function, line 293) `def _now()`
  - `_sleep` (function, line 296) `def _sleep(_seconds)`
  - `_sleep` (function, line 315) `def _sleep(_seconds)`
- Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/daemon_control.py)

## tests/test_daemon_ctl_command_set.py
- Doc: Daemon command set extraction tests.
- Layer: testing
- Language: py
- Symbols:
  - `_add_repo_root_to_syspath` (function, line 28) `def _add_repo_root_to_syspath()`
  - `DaemonSuiteConfig` (class, line 34) `class DaemonSuiteConfig`
  - `_methods_of` (function, line 53) `def _methods_of(path, class_name)`
  - `test_target_is_active_command_set` (function, line 65) `def test_target_is_active_command_set()`
  - `test_target_exposes_full_daemon_cluster` (function, line 74) `def test_target_exposes_full_daemon_cluster()`
  - `test_target_phase_metadata` (function, line 81) `def test_target_phase_metadata()`
  - `test_source_no_longer_defines_cluster` (function, line 87) `def test_source_no_longer_defines_cluster()`
  - `test_registry_registers_target` (function, line 93) `def test_registry_registers_target()`
  - `test_no_command_collisions_with_source` (function, line 100) `def test_no_command_collisions_with_source()`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py), [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/daemon_ctl.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py)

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
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/obs_parser.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py)

## tests/test_daemon_reward_contract.py
- Doc: Contract tests for the extracted daemon RL reward module.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeTrainer` (class, line 26) `class _FakeTrainer`
  - `test_failure_returns_failure_reward` (function, line 54) `def test_failure_returns_failure_reward()`
  - `test_real_shell_reaches_shell_tier` (function, line 58) `def test_real_shell_reaches_shell_tier()`
  - `test_novelty_penalty_lowers_repeated_command` (function, line 63) `def test_novelty_penalty_lowers_repeated_command()`
  - `test_record_rl_feedback_uses_distinct_states` (function, line 69) `def test_record_rl_feedback_uses_distinct_states()`
  - `test_record_rl_feedback_carries_ema_forward` (function, line 93) `def test_record_rl_feedback_carries_ema_forward()`
  - `__init__` (method, line 29) `def __init__(self)`
  - `encode_state` (method, line 34) `def encode_state(self, task_type, engagement_phase, recent_reward_ema)`
  - `update` (method, line 38) `def update(self, state, action, reward, next_state, candidates, detection_prob)`
  - `save` (method, line 50) `def save(self)`
- Depends on: [`modules/loop/daemon_reward.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/daemon_reward.py)

## tests/test_daemon_shell_detector.py
- Doc: Contract: the daemon shell detector agrees with the canonical detector.
- Layer: testing
- Language: py
- Symbols:
  - `_Narrator` (class, line 25) `class _Narrator`
  - `_detector` (function, line 35) `def _detector()`
  - `test_real_shell_signals_detected` (function, line 57) `def test_real_shell_signals_detected()`
  - `test_benign_output_is_not_a_shell` (function, line 63) `def test_benign_output_is_not_a_shell()`
  - `test_matches_canonical_detector_exactly` (function, line 69) `def test_matches_canonical_detector_exactly()`
  - `test_narrates_on_positive_only` (function, line 75) `def test_narrates_on_positive_only()`
  - `__init__` (method, line 28) `def __init__(self)`
  - `narrate` (method, line 31) `def narrate(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## tests/test_daemon_step_reward.py
- Doc: Contract: the daemon step reward grants the shell tier via the canonical detector.
- Layer: testing
- Language: py
- Symbols:
  - `_reward` (function, line 25) `def _reward(output, phase)`
  - `test_real_shell_reaches_shell_tier` (function, line 29) `def test_real_shell_reaches_shell_tier()`
  - `test_msf_session_banner_reaches_shell_tier` (function, line 34) `def test_msf_session_banner_reaches_shell_tier()`
  - `test_benign_banner_below_shell_tier` (function, line 39) `def test_benign_banner_below_shell_tier()`
  - `test_failed_step_is_penalized` (function, line 44) `def test_failed_step_is_penalized()`
- Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## tests/test_dashboard_routes.py
- Doc: Integration tests for dashboard_bp loot and timeline routes.
- Layer: testing
- Language: py
- Symbols:
  - `_TestUser` (class, line 16) `class _TestUser(UserMixin)`
  - `client` (function, line 22) `def client(tmp_path)`
  - `_write_credentials_file` (function, line 45) `def _write_credentials_file(sessions_dir, filename, lines)`
  - `_write_hashes_file` (function, line 49) `def _write_hashes_file(sessions_dir, filename, lines)`
  - `_write_loot_file` (function, line 53) `def _write_loot_file(sessions_dir, rel_path, content)`
  - `_write_csv_report` (function, line 60) `def _write_csv_report(sessions_dir, rows)`
  - `_write_events_jsonl` (function, line 69) `def _write_events_jsonl(sessions_dir, events)`
  - `TestLootRoute` (class, line 75) `class TestLootRoute`
  - `TestTimelineRoute` (class, line 180) `class TestTimelineRoute`
  - `TestDashboardIndexRoute` (class, line 391) `class TestDashboardIndexRoute`
  - `__init__` (method, line 17) `def __init__(self, user_id)`
  - `load_user` (function, line 34) `def load_user(user_id)`
  - `test_loot_route_returns_200_with_data` (method, line 78) `def test_loot_route_returns_200_with_data(self, client)`
  - `test_loot_empty_returns_200` (method, line 107) `def test_loot_empty_returns_200(self, client)`
  - `test_loot_skips_comment_lines` (method, line 117) `def test_loot_skips_comment_lines(self, client)`
  - `test_loot_respects_max_entries` (method, line 148) `def test_loot_respects_max_entries(self, client)`
  - `test_loot_multiple_credential_files` (method, line 165) `def test_loot_multiple_credential_files(self, client)`
  - `test_timeline_route_returns_200_with_data` (method, line 183) `def test_timeline_route_returns_200_with_data(self, client)`
  - `test_timeline_empty_returns_200` (method, line 230) `def test_timeline_empty_returns_200(self, client)`
  - `test_timeline_sorted_newest_first` (method, line 238) `def test_timeline_sorted_newest_first(self, client)`
  - `test_timeline_handles_csv_tool_column` (method, line 266) `def test_timeline_handles_csv_tool_column(self, client)`
  - `test_timeline_csv_without_timestamp` (method, line 278) `def test_timeline_csv_without_timestamp(self, client)`
  - `test_timeline_respects_max_rows` (method, line 296) `def test_timeline_respects_max_rows(self, client)`
  - `test_timeline_normalizes_iso_timestamps` (method, line 318) `def test_timeline_normalizes_iso_timestamps(self, client)`
  - `test_timeline_only_events_no_csv` (method, line 339) `def test_timeline_only_events_no_csv(self, client)`
  - `test_timeline_only_csv_no_events` (method, line 360) `def test_timeline_only_csv_no_events(self, client)`
  - `test_timeline_handles_malformed_jsonl` (method, line 375) `def test_timeline_handles_malformed_jsonl(self, client)`
  - `test_dashboard_index_returns_200` (method, line 394) `def test_dashboard_index_returns_200(self, client)`
  - `test_dashboard_api_data_returns_json` (method, line 401) `def test_dashboard_api_data_returns_json(self, client)`
- Depends on: [`modules/dashboard_bp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dashboard_bp.py)

## tests/test_dashboard_tui.py
- Doc: Tests for cli/dashboard_tui.py.
- Layer: testing
- Language: py
- Symbols:
  - `TestReadJson` (class, line 29) `class TestReadJson`
  - `TestCountLinesInGlob` (class, line 44) `class TestCountLinesInGlob`
  - `TestReadRecentCommands` (class, line 65) `class TestReadRecentCommands`
  - `TestKillChainPhases` (class, line 117) `class TestKillChainPhases`
  - `TestGraphHints` (class, line 131) `class TestGraphHints`
  - `test_research_tab_renders_apt_verification_and_blindspots` (function, line 148) `def test_research_tab_renders_apt_verification_and_blindspots(tmp_path, monkeypatch)`
  - `test_reads_valid_file` (method, line 30) `def test_reads_valid_file(self, tmp_path)`
  - `test_missing_file_returns_empty_dict` (method, line 35) `def test_missing_file_returns_empty_dict(self, tmp_path)`
  - `test_invalid_json_returns_empty_dict` (method, line 38) `def test_invalid_json_returns_empty_dict(self, tmp_path)`
  - `test_counts_non_empty_lines` (method, line 45) `def test_counts_non_empty_lines(self, tmp_path)`
  - `test_empty_file_returns_zero` (method, line 51) `def test_empty_file_returns_zero(self, tmp_path)`
  - `test_no_matching_files_returns_zero` (method, line 56) `def test_no_matching_files_returns_zero(self, tmp_path)`
  - `test_multiple_files_summed` (method, line 59) `def test_multiple_files_summed(self, tmp_path)`
  - `_make_transcript` (method, line 66) `def _make_transcript(self, tmp_path, rows)`
  - `test_reads_recent_commands` (method, line 77) `def test_reads_recent_commands(self, tmp_path)`
  - `test_missing_file_returns_empty` (method, line 89) `def test_missing_file_returns_empty(self, tmp_path)`
  - `test_empty_file_returns_empty` (method, line 93) `def test_empty_file_returns_empty(self, tmp_path)`
  - `test_respects_window_limit` (method, line 98) `def test_respects_window_limit(self, tmp_path)`
  - `test_skips_empty_tool_rows` (method, line 105) `def test_skips_empty_tool_rows(self, tmp_path)`
  - `test_all_phases_present` (method, line 118) `def test_all_phases_present(self)`
  - `test_phases_ordered` (method, line 125) `def test_phases_ordered(self)`
  - `test_returns_list_when_advisor_unavailable` (method, line 132) `def test_returns_list_when_advisor_unavailable(self)`
  - `test_returns_list_on_exception` (method, line 137) `def test_returns_list_on_exception(self)`
  - `test_returns_labels_from_advisor` (method, line 142) `def test_returns_labels_from_advisor(self)`
  - `_Table` (class, line 155) `class _Table`
  - `_Static` (class, line 169) `class _Static`
  - `__init__` (method, line 156) `def __init__(self)`
  - `clear` (method, line 160) `def clear(self, columns)`
  - `add_columns` (method, line 163) `def add_columns(self)`
  - `add_row` (method, line 166) `def add_row(self)`
  - `__init__` (method, line 170) `def __init__(self)`
  - `update` (method, line 173) `def update(self, value)`
- Depends on: [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py)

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
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db_writer.py)


Next: [KB_tests_p13.md](Agent-KB_tests_p13)
