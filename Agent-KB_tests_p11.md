# Subsystem: tests (page 11 of 28)
Previous: [KB_tests_p10.md](Agent-KB_tests_p10)

## tests/test_evidence_hints.py
- Doc: Tests for evidence-backed inline hints.
- Layer: testing
- Language: py
- Symbols:
  - `_rec` (function, line 33) `def _rec(action, score, reasons, sources, command_preview)`
  - `_FakeEngine` (class, line 50) `class _FakeEngine`
  - `TestConfidenceFromScore` (class, line 62) `class TestConfidenceFromScore`
  - `TestBuildEvidenceHints` (class, line 86) `class TestBuildEvidenceHints`
  - `TestRenderEvidenceHints` (class, line 131) `class TestRenderEvidenceHints`
  - `TestRecommendWithEvidence` (class, line 144) `class TestRecommendWithEvidence`
  - `tmp_sessions_with_csv` (function, line 162) `def tmp_sessions_with_csv()`
  - `_engine_with_stub` (function, line 170) `def _engine_with_stub(sessions, recs, evidence)`
  - `TestTipsEngineEvidenceWiring` (class, line 178) `class TestTipsEngineEvidenceWiring`
  - `__init__` (method, line 53) `def __init__(self, recs)`
  - `recommend` (method, line 57) `def recommend(self, ctx)`
  - `test_zero_score_is_zero_confidence` (method, line 63) `def test_zero_score_is_zero_confidence(self)`
  - `test_negative_score_floored_to_zero` (method, line 66) `def test_negative_score_floored_to_zero(self)`
  - `test_half_score_constant_yields_fifty` (method, line 69) `def test_half_score_constant_yields_fifty(self)`
  - `test_monotonic_non_decreasing` (method, line 72) `def test_monotonic_non_decreasing(self)`
  - `test_never_reaches_or_exceeds_hundred` (method, line 76) `def test_never_reaches_or_exceeds_hundred(self)`
  - `test_bounded_in_unit_range_scaled` (method, line 80) `def test_bounded_in_unit_range_scaled(self)`
  - `test_maps_core_fields` (method, line 87) `def test_maps_core_fields(self)`
  - `test_strips_source_tag_from_reason` (method, line 100) `def test_strips_source_tag_from_reason(self)`
  - `test_prefers_command_preview_over_action` (method, line 104) `def test_prefers_command_preview_over_action(self)`
  - `test_skips_recommendation_without_verb` (method, line 111) `def test_skips_recommendation_without_verb(self)`
  - `test_skips_recommendation_without_reason` (method, line 115) `def test_skips_recommendation_without_reason(self)`
  - `test_respects_limit` (method, line 119) `def test_respects_limit(self)`
  - `test_truncates_long_reason` (method, line 125) `def test_truncates_long_reason(self)`
  - `test_prints_verb_confidence_and_reason` (method, line 132) `def test_prints_verb_confidence_and_reason(self, capsys)`
  - `test_empty_list_prints_nothing` (method, line 139) `def test_empty_list_prints_nothing(self, capsys)`
  - `test_returns_engine_output` (method, line 145) `def test_returns_engine_output(self)`
  - `test_phase_override_reaches_engine_context` (method, line 150) `def test_phase_override_reaches_engine_context(self)`
  - `test_target_falls_back_to_rhost` (method, line 155) `def test_target_falls_back_to_rhost(self)`
  - `test_disabled_flag_returns_empty` (method, line 179) `def test_disabled_flag_returns_empty(self, tmp_sessions_with_csv)`
  - `test_missing_engine_returns_empty` (method, line 183) `def test_missing_engine_returns_empty(self, tmp_sessions_with_csv)`
  - `test_returns_evidence_hints` (method, line 190) `def test_returns_evidence_hints(self, tmp_sessions_with_csv)`
  - `test_filters_already_run_commands` (method, line 196) `def test_filters_already_run_commands(self, tmp_sessions_with_csv)`
  - `test_render_prefers_evidence_over_bare_names` (method, line 208) `def test_render_prefers_evidence_over_bare_names(self, tmp_sessions_with_csv)`
  - `test_render_falls_back_to_bare_names` (method, line 214) `def test_render_falls_back_to_bare_names(self, tmp_sessions_with_csv)`
- Depends on: [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/tips_engine.py)

## tests/test_evidence_store.py
- Doc: Tests for the durable, content-addressed evidence store and its wiring.
- Layer: testing
- Language: py
- Symbols:
  - `_record` (function, line 18) `def _record(digest, output)`
  - `test_preserve_and_fetch_round_trip` (function, line 30) `def test_preserve_and_fetch_round_trip(tmp_path)`
  - `test_preserve_is_idempotent` (function, line 38) `def test_preserve_is_idempotent(tmp_path)`
  - `test_preserve_rejects_unsafe_digest` (function, line 46) `def test_preserve_rejects_unsafe_digest(tmp_path)`
  - `test_fetch_missing_returns_none` (function, line 53) `def test_fetch_missing_returns_none(tmp_path)`
  - `test_full_body_preserved_unlike_truncated_traffic` (function, line 59) `def test_full_body_preserved_unlike_truncated_traffic(tmp_path)`
  - `test_gc_keeps_referenced_and_recent` (function, line 66) `def test_gc_keeps_referenced_and_recent(tmp_path)`
  - `test_gc_empty_store` (function, line 82) `def test_gc_empty_store(tmp_path)`
  - `test_task_isolation` (function, line 87) `def test_task_isolation(tmp_path)`
  - `test_trafficlog_preserves_on_bind_and_survives_rotation` (function, line 95) `def test_trafficlog_preserves_on_bind_and_survives_rotation(tmp_path, monkeypatch)`
- Depends on: [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/evidence_store.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py)

## tests/test_executor_kernel.py
- Doc: Single execution kernel shared by every command runner.
- Layer: testing
- Language: py
- Symbols:
  - `_executor` (function, line 29) `def _executor()`
  - `TestColorsPreserved` (class, line 33) `class TestColorsPreserved`
  - `TestExitCodes` (class, line 62) `class TestExitCodes`
  - `TestShellPolicy` (class, line 87) `class TestShellPolicy`
  - `TestSingleSpawnPath` (class, line 113) `class TestSingleSpawnPath`
  - `test_writer_receives_raw_ansi_bytes` (method, line 34) `def test_writer_receives_raw_ansi_bytes(self)`
  - `test_log_file_is_byte_identical_to_writer` (method, line 42) `def test_log_file_is_byte_identical_to_writer(self, tmp_path)`
  - `test_stderr_merged_into_stream` (method, line 52) `def test_stderr_merged_into_stream(self)`
  - `test_shell_path_exit_code` (method, line 63) `def test_shell_path_exit_code(self)`
  - `test_argv_path_exit_code` (method, line 70) `def test_argv_path_exit_code(self)`
  - `test_passthrough_returns_exit_code` (method, line 76) `def test_passthrough_returns_exit_code(self)`
  - `test_matches_shared_policy` (method, line 101) `def test_matches_shared_policy(self)`
  - `test_timeout_kills_and_raises` (method, line 106) `def test_timeout_kills_and_raises(self)`
  - `test_cmd_delegates_spawning_to_kernel` (method, line 114) `def test_cmd_delegates_spawning_to_kernel(self)`
  - `test_cmd_keeps_telemetry` (method, line 142) `def test_cmd_keeps_telemetry(self)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/safe_exec.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/command_executor.py)

## tests/test_exploit_fingerprint.py
- Doc: Fingerprint gating: declared products must agree with observed services.
- Layer: testing
- Language: py
- Symbols:
  - `test_tomcat_spec_denied_on_apache_only` (function, line 20) `def test_tomcat_spec_denied_on_apache_only()`
  - `test_tomcat_spec_allowed_on_tomcat_row` (function, line 27) `def test_tomcat_spec_allowed_on_tomcat_row()`
  - `test_spec_allowed_when_fingerprint_unknown` (function, line 35) `def test_spec_allowed_when_fingerprint_unknown()`
  - `test_spec_with_no_products_always_allowed` (function, line 41) `def test_spec_with_no_products_always_allowed()`
  - `test_generic_tomcat_deploy_product_matches_observed` (function, line 48) `def test_generic_tomcat_deploy_product_matches_observed()`
  - `test_spec_denied_when_only_http_service_contradicts` (function, line 56) `def test_spec_denied_when_only_http_service_contradicts()`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/atomic_exploit_bridge.py), [`modules/exploit_engine/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/fingerprint.py)

## tests/test_exploit_outcomes.py
- Doc: Outcome taxonomy: every vector must be judged by its declared objective.
- Layer: testing
- Language: py
- Symbols:
  - `_cand` (function, line 29) `def _cand(strategy, service)`
  - `test_lfi_passwd_is_file_read` (function, line 33) `def test_lfi_passwd_is_file_read()`
  - `test_shadow_dump_is_file_read` (function, line 40) `def test_shadow_dump_is_file_read()`
  - `test_anon_ftp_230_is_success` (function, line 46) `def test_anon_ftp_230_is_success()`
  - `test_reflected_xss_is_success` (function, line 53) `def test_reflected_xss_is_success()`
  - `test_sqli_error_is_success` (function, line 60) `def test_sqli_error_is_success()`
  - `test_dvwa_sqli_row_is_success` (function, line 67) `def test_dvwa_sqli_row_is_success()`
  - `test_smtp_252_for_everyone_is_failure` (function, line 74) `def test_smtp_252_for_everyone_is_failure()`
  - `test_smtp_250_real_user_550_control_is_user_enum` (function, line 81) `def test_smtp_250_real_user_550_control_is_user_enum()`
  - `test_smtp_250_on_control_is_failure` (function, line 88) `def test_smtp_250_on_control_is_failure()`
  - `test_hydra_claim_is_never_success` (function, line 95) `def test_hydra_claim_is_never_success()`
  - `test_phpmyadmin_welcome_is_auth_bypass` (function, line 102) `def test_phpmyadmin_welcome_is_auth_bypass()`
  - `test_phpmyadmin_login_page_is_failure` (function, line 109) `def test_phpmyadmin_login_page_is_failure()`
  - `test_csrf_password_changed_is_auth_bypass` (function, line 119) `def test_csrf_password_changed_is_auth_bypass()`
  - `test_mutillidae_comment_leak_is_credential_leak` (function, line 126) `def test_mutillidae_comment_leak_is_credential_leak()`
  - `test_command_injection_uid_is_shell` (function, line 133) `def test_command_injection_uid_is_shell()`
  - `test_plain_recon_is_failure` (function, line 140) `def test_plain_recon_is_failure()`
  - `test_web_enum_is_info_never_success` (function, line 147) `def test_web_enum_is_info_never_success()`
  - `test_empty_output_is_failure` (function, line 153) `def test_empty_output_is_failure()`
  - `test_shell_evidence_beats_strategy` (function, line 157) `def test_shell_evidence_beats_strategy()`
  - `test_timeout_kind_not_success` (function, line 164) `def test_timeout_kind_not_success()`
- Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py), [`modules/exploit_engine/outcomes.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/outcomes.py)

## tests/test_exploit_ports.py
- Doc: Service-to-port binding: same service name twice must not collide.
- Layer: testing
- Language: py
- Symbols:
  - `_cand` (function, line 22) `def _cand()`
  - `_Profile` (class, line 28) `class _Profile`
  - `test_proftpd_binds_2121_not_21` (function, line 34) `def test_proftpd_binds_2121_not_21()`
  - `test_vsftpd_binds_21` (function, line 39) `def test_vsftpd_binds_21()`
  - `test_tomcat_binds_8180_not_apache_80` (function, line 44) `def test_tomcat_binds_8180_not_apache_80()`
  - `test_explicit_port_wins` (function, line 49) `def test_explicit_port_wins()`
  - `test_numeric_service_passes_through` (function, line 54) `def test_numeric_service_passes_through()`
  - `test_service_name_fallback_binds_first_row` (function, line 59) `def test_service_name_fallback_binds_first_row()`
  - `test_unresolvable_returns_service_token` (function, line 64) `def test_unresolvable_returns_service_token()`
  - `test_family_uses_candidate_product` (function, line 69) `def test_family_uses_candidate_product()`
  - `test_family_falls_back_to_spec_products` (function, line 74) `def test_family_falls_back_to_spec_products()`
  - `test_family_unknown_service` (function, line 80) `def test_family_unknown_service()`
  - `__init__` (method, line 29) `def __init__(self, services)`
- Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py), [`modules/exploit_engine/ports.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/ports.py)

## tests/test_exploit_resilience.py
- Doc: Run resilience: circuit breaker, wall-clock deadline, heartbeat.
- Layer: testing
- Language: py
- Symbols:
  - `test_breaker_opens_after_threshold_timeouts` (function, line 22) `def test_breaker_opens_after_threshold_timeouts()`
  - `test_breaker_success_resets_family` (function, line 31) `def test_breaker_success_resets_family()`
  - `test_breaker_plain_fail_does_not_reset` (function, line 38) `def test_breaker_plain_fail_does_not_reset()`
  - `test_breaker_snapshot_is_json_friendly` (function, line 45) `def test_breaker_snapshot_is_json_friendly()`
  - `test_deadline_zero_disables` (function, line 52) `def test_deadline_zero_disables()`
  - `test_deadline_expires` (function, line 59) `def test_deadline_expires()`
  - `test_heartbeat_write_and_read` (function, line 66) `def test_heartbeat_write_and_read(tmp_path)`
  - `test_heartbeat_finish_marks_terminal` (function, line 77) `def test_heartbeat_finish_marks_terminal(tmp_path)`
  - `test_heartbeat_missing_is_missing` (function, line 84) `def test_heartbeat_missing_is_missing(tmp_path)`
  - `test_heartbeat_running_becomes_stalled` (function, line 88) `def test_heartbeat_running_becomes_stalled(tmp_path)`
  - `test_heartbeat_write_never_raises` (function, line 95) `def test_heartbeat_write_never_raises(tmp_path, monkeypatch)`
- Depends on: [`modules/exploit_engine/outcomes.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/outcomes.py)

## tests/test_exploitdb_command_set.py
- Doc: Regression guard for the ExploitDB command set.
- Layer: testing
- Language: py
- Symbols:
  - `_add_repo_root_to_syspath` (function, line 33) `def _add_repo_root_to_syspath()`
  - `_discovered_sets` (function, line 39) `def _discovered_sets()`
  - `test_exploitdb_set_is_discovered_and_live` (function, line 46) `def test_exploitdb_set_is_discovered_and_live()`
  - `test_exploitdb_set_exposes_exactly_the_unique_commands` (function, line 57) `def test_exploitdb_set_exposes_exactly_the_unique_commands()`
- Depends on: [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_dormancy.py)

## tests/test_exploitgym_gym.py
- Doc: Tests for the ExploitGym integration module.
- Layer: testing
- Language: py
- Symbols:
  - `_add_repo_root_to_syspath` (function, line 18) `def _add_repo_root_to_syspath()`
  - `fake_repo` (function, line 24) `def fake_repo(tmp_path)`
  - `_params` (function, line 39) `def _params(root)`
  - `test_detect_domain_userspace` (function, line 51) `def test_detect_domain_userspace(fake_repo)`
  - `test_list_tasks_filters_by_domain` (function, line 60) `def test_list_tasks_filters_by_domain(fake_repo)`
  - `test_list_tasks_empty_without_repo` (function, line 77) `def test_list_tasks_empty_without_repo(tmp_path)`
  - `test_check_readiness_ready` (function, line 84) `def test_check_readiness_ready(fake_repo, monkeypatch)`
  - `test_check_readiness_missing_docker` (function, line 99) `def test_check_readiness_missing_docker(fake_repo, monkeypatch)`
  - `test_check_readiness_missing_keys` (function, line 115) `def test_check_readiness_missing_keys(fake_repo, monkeypatch)`
  - `test_extract_flag` (function, line 129) `def test_extract_flag()`
  - `test_run_task_writes_log_and_records` (function, line 137) `def test_run_task_writes_log_and_records(fake_repo, tmp_path, monkeypatch)`
  - `test_run_task_reports_missing_repo` (function, line 166) `def test_run_task_reports_missing_repo(tmp_path)`
  - `test_pull_task_success` (function, line 174) `def test_pull_task_success(fake_repo, monkeypatch)`
  - `test_score_task_reuses_redteam_pipeline` (function, line 192) `def test_score_task_reuses_redteam_pipeline(fake_repo, monkeypatch)`
  - `test_setup_harness_reports_missing_repo` (function, line 212) `def test_setup_harness_reports_missing_repo(tmp_path, monkeypatch)`
  - `test_setup_harness_runs_requested_steps` (function, line 221) `def test_setup_harness_runs_requested_steps(fake_repo, monkeypatch)`
  - `test_command_set_declares_exploitgym` (function, line 241) `def test_command_set_declares_exploitgym()`
  - `test_bridge_catalog_has_exploitgym` (function, line 248) `def test_bridge_catalog_has_exploitgym()`
  - `fake_which` (function, line 87) `def fake_which(name)`
  - `fake_which` (function, line 102) `def fake_which(name)`
  - `fake_which` (function, line 118) `def fake_which(name)`
  - `FakeProc` (class, line 143) `class FakeProc`
  - `fake_run` (function, line 148) `def fake_run(cmd, cwd, capture_output, text, timeout, env)`
  - `FakeProc` (class, line 177) `class FakeProc`
  - `fake_run` (function, line 182) `def fake_run(cmd, cwd, capture_output, text, timeout, env)`
  - `fake_record` (function, line 195) `def fake_record(challenge_id, success, elo_bonus, techniques)`
  - `fake_run_streaming` (function, line 226) `def fake_run_streaming(cmd, cwd, timeout)`
- Depends on: [`cli/commands/exploitgym.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/exploitgym.py), [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploitgym_gym.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazyown_bridge.py)

## tests/test_exploration_and_addons.py
- Doc: tests/test_exploration_and_addons.py  Coverage for the new exploration engine and addon schema...
- Layer: testing
- Language: py
- Symbols:
  - `fake_sessions` (function, line 71) `def fake_sessions(tmp_path)`
  - `fake_addons` (function, line 84) `def fake_addons(tmp_path)`
  - `fake_tools` (function, line 127) `def fake_tools(tmp_path)`
  - `TestNormalisers` (class, line 148) `class TestNormalisers`
  - `TestNmapXmlReader` (class, line 182) `class TestNmapXmlReader`
  - `TestCatalogues` (class, line 206) `class TestCatalogues`
  - `TestTriggerMatcher` (class, line 262) `class TestTriggerMatcher`
  - `TestEngineEndToEnd` (class, line 290) `class TestEngineEndToEnd`
  - `TestResolveCurrentOs` (class, line 316) `class TestResolveCurrentOs`
  - `TestRenderer` (class, line 337) `class TestRenderer`
  - `TestShippedAddonsRespectSchema` (class, line 362) `class TestShippedAddonsRespectSchema`
  - `_addon` (function, line 395) `def _addon(name, addon_os, trigger, enabled)`
  - `_svc` (function, line 410) `def _svc(service, port)`
  - `test_normalise_os` (method, line 163) `def test_normalise_os(self, value, expected)`
  - `test_normalise_trigger` (method, line 178) `def test_normalise_trigger(self, value, expected)`
  - `test_reads_only_open_ports` (method, line 185) `def test_reads_only_open_ports(self, fake_sessions, monkeypatch)`
  - `test_target_filter_excludes_other_hosts` (method, line 192) `def test_target_filter_excludes_other_hosts(self, fake_sessions, monkeypatch)`
  - `test_records_product_version` (method, line 197) `def test_records_product_version(self, fake_sessions, monkeypatch)`
  - `test_addon_catalog_loads_os_and_trigger` (method, line 209) `def test_addon_catalog_loads_os_and_trigger(self, fake_addons, monkeypatch)`
  - `test_tool_catalog_loads_os_default` (method, line 219) `def test_tool_catalog_loads_os_default(self, fake_tools, monkeypatch)`
  - `test_addon_catalog_reuses_cache_when_mtime_unchanged` (method, line 228) `def test_addon_catalog_reuses_cache_when_mtime_unchanged(self, fake_addons, monkeypatch)`
  - `test_addon_catalog_invalidates_cache_on_change` (method, line 237) `def test_addon_catalog_invalidates_cache_on_change(self, fake_addons, monkeypatch)`
  - `test_tool_catalog_reuses_cache_when_mtime_unchanged` (method, line 252) `def test_tool_catalog_reuses_cache_when_mtime_unchanged(self, fake_tools, monkeypatch)`
  - `test_os_compat_any_passes` (method, line 265) `def test_os_compat_any_passes(self)`
  - `test_os_mismatch_filters_out` (method, line 271) `def test_os_mismatch_filters_out(self)`
  - `test_wildcard_matches_any_service` (method, line 277) `def test_wildcard_matches_any_service(self)`
  - `test_disabled_addon_skipped` (method, line 283) `def test_disabled_addon_skipped(self)`
  - `test_suggestions_and_coverage` (method, line 293) `def test_suggestions_and_coverage(self, fake_sessions, fake_addons, fake_tools, monkeypatch, tmp_path)`
  - `test_unexplored_excludes_history` (method, line 308) `def test_unexplored_excludes_history(self, fake_sessions, fake_addons, fake_tools, monkeypatch, tmp_path)`
  - `test_resolves` (method, line 333) `def test_resolves(self, payload, expected)`
  - `test_renders_empty_scope` (method, line 340) `def test_renders_empty_scope(self, tmp_path, monkeypatch)`
  - `test_renders_populated_scope` (method, line 350) `def test_renders_populated_scope(self, fake_sessions, fake_addons, fake_tools, monkeypatch, tmp_path)`
  - `addon_files` (method, line 366) `def addon_files(self)`
  - `test_at_least_one_addon_exists` (method, line 369) `def test_at_least_one_addon_exists(self, addon_files)`
  - `test_all_have_os_in_allowed_values` (method, line 372) `def test_all_have_os_in_allowed_values(self, addon_files)`
  - `test_all_have_trigger_list` (method, line 381) `def test_all_have_trigger_list(self, addon_files)`
- Depends on: [`cli/exploration.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/exploration.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/exploration_view.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/console.py)

## tests/test_exploration_graph_concurrency.py
- Doc: Concurrency contract for the per-task exploration graph.
- Layer: testing
- Language: py
- Symbols:
  - `_fresh_store` (function, line 17) `def _fresh_store(tmp_path, monkeypatch)`
  - `test_concurrent_adds_do_not_lose_updates` (function, line 21) `def test_concurrent_adds_do_not_lose_updates(tmp_path, monkeypatch)`
  - `test_merge_adopts_other_writers_nodes` (function, line 40) `def test_merge_adopts_other_writers_nodes(tmp_path, monkeypatch)`
  - `test_remove_nodes_is_not_resurrected_by_merge` (function, line 51) `def test_remove_nodes_is_not_resurrected_by_merge(tmp_path, monkeypatch)`
  - `_add` (function, line 25) `def _add(i)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py)

## tests/test_exposure_command_sets.py
- Doc: Exposure command-set discovery: the five lazy intel surfaces register.
- Layer: testing
- Language: py
- Symbols:
  - `TestExposureSetDiscovery` (class, line 8) `class TestExposureSetDiscovery`
  - `test_five_new_sets_discovered` (method, line 9) `def test_five_new_sets_discovered(self)`

## tests/test_f4_hardening.py
- Doc: F4 hardening: verb watchdog, chain fact spool, ctf CLI, foothold chain.
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 18) `def _chain(steps)`
  - `VerbWatchdogSpec` (class, line 23) `class VerbWatchdogSpec(TestCase)`
  - `ChainFactsSpoolSpec` (class, line 89) `class ChainFactsSpoolSpec(TestCase)`
  - `CtfCliSpec` (class, line 128) `class CtfCliSpec(TestCase)`
  - `FootholdChainSpec` (class, line 166) `class FootholdChainSpec(TestCase)`
  - `test_hung_verb_times_out` (method, line 26) `def test_hung_verb_times_out(self)`
  - `test_hung_verb_fails_whole_chain` (method, line 45) `def test_hung_verb_fails_whole_chain(self)`
  - `test_fast_verb_still_on_main_thread` (method, line 70) `def test_fast_verb_still_on_main_thread(self)`
  - `test_spool_writes_and_ingests` (method, line 92) `def test_spool_writes_and_ingests(self)`
  - `test_empty_chain_spools_nothing` (method, line 122) `def test_empty_chain_spools_nothing(self)`
  - `test_capture_cli_roundtrip` (method, line 131) `def test_capture_cli_roundtrip(self)`
  - `test_chain_loads_and_renders_tokens` (method, line 169) `def test_chain_loads_and_renders_tokens(self)`
  - `Shell` (class, line 27) `class Shell`
  - `Shell` (class, line 46) `class Shell`
  - `Shell` (class, line 73) `class Shell`
  - `FakeStore` (class, line 95) `class FakeStore`
  - `do_hang` (method, line 30) `def do_hang(self, line)`
  - `onecmd` (method, line 33) `def onecmd(self, command)`
  - `do_hang` (method, line 49) `def do_hang(self, line)`
  - `onecmd` (method, line 52) `def onecmd(self, command)`
  - `do_ping` (method, line 76) `def do_ping(self, line)`
  - `onecmd` (method, line 79) `def onecmd(self, command)`
  - `ingest_text` (method, line 96) `def ingest_text(self, path, host_hint)`
  - `save` (method, line 100) `def save(self)`
- Depends on: [`modules/chain_facts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/chain_facts.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/chain_runner.py)

## tests/test_fact_gated_todolist.py
- Doc: Fact-gated todolist contract + planner wiring (lever #6).
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 16) `def _sandbox(tmp_path, monkeypatch)`
  - `test_unmet_requirements_substring_and_case` (function, line 23) `def test_unmet_requirements_substring_and_case()`
  - `test_gate_partitions_ready_and_blocked` (function, line 32) `def test_gate_partitions_ready_and_blocked()`
  - `_planner` (function, line 47) `def _planner(tmp_path, monkeypatch)`
  - `test_planner_defers_lateral_without_foothold` (function, line 60) `def test_planner_defers_lateral_without_foothold(tmp_path, monkeypatch)`
  - `test_planner_releases_lateral_after_foothold` (function, line 75) `def test_planner_releases_lateral_after_foothold(tmp_path, monkeypatch)`
  - `test_fact_gate_flag_default_on` (function, line 89) `def test_fact_gate_flag_default_on()`
  - `test_fact_gate_is_fail_open` (function, line 94) `def test_fact_gate_is_fail_open(tmp_path, monkeypatch)`
- Depends on: [`modules/fact_gated_todolist.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/fact_gated_todolist.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py)

## tests/test_facts_shadow_parser.py
- Doc: ShadowParser contracts: crypt hashes and root access from shadow dumps.
- Layer: testing
- Language: py
- Symbols:
  - `test_can_parse_by_content_and_filename` (function, line 19) `def test_can_parse_by_content_and_filename()`
  - `test_parse_extracts_crypt_credentials` (function, line 27) `def test_parse_extracts_crypt_credentials()`
  - `test_locked_accounts_are_skipped` (function, line 41) `def test_locked_accounts_are_skipped()`
  - `test_unknown_prefix_is_skipped` (function, line 49) `def test_unknown_prefix_is_skipped()`
  - `test_access_root_fact_when_shadow_present` (function, line 59) `def test_access_root_fact_when_shadow_present()`
  - `test_locked_only_dump_gets_access_fact` (function, line 68) `def test_locked_only_dump_gets_access_fact(tmp_path)`
  - `test_factstore_ingest_text_end_to_end` (function, line 76) `def test_factstore_ingest_text_end_to_end(tmp_path)`
- Depends on: [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/lazyown_facts.py)

## tests/test_failure_memory_veto.py
- Doc: Failure-memory veto contract: exhausted commands stop burning rounds.
- Layer: testing
- Language: py
- Symbols:
  - `test_block_threshold_and_recovery` (function, line 15) `def test_block_threshold_and_recovery(tmp_path)`
  - `test_memory_survives_restart` (function, line 30) `def test_memory_survives_restart(tmp_path)`
  - `test_clear_target_releases` (function, line 41) `def test_clear_target_releases(tmp_path)`
  - `test_worker_helper_redirects_and_degrades` (function, line 52) `def test_worker_helper_redirects_and_degrades(tmp_path, monkeypatch)`
- Depends on: [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_loop_memory.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py)

## tests/test_failure_verdict.py
- Doc: Failure verdict contract: classification, action hints and hard stops.
- Layer: testing
- Language: py
- Symbols:
  - `test_lockout_output_aborts` (function, line 17) `def test_lockout_output_aborts()`
  - `test_out_of_scope_aborts_before_everything` (function, line 27) `def test_out_of_scope_aborts_before_everything()`
  - `test_auth_failure_is_fallback_eligible` (function, line 35) `def test_auth_failure_is_fallback_eligible()`
  - `test_permission_wall_requests_fallback` (function, line 46) `def test_permission_wall_requests_fallback()`
  - `test_missing_tool_skips` (function, line 54) `def test_missing_tool_skips()`
  - `test_timeout_with_clean_output_retries` (function, line 62) `def test_timeout_with_clean_output_retries()`
  - `test_network_markers_retry` (function, line 70) `def test_network_markers_retry()`
  - `test_unknown_output_keeps_default_retry` (function, line 78) `def test_unknown_output_keeps_default_retry()`
  - `test_success_and_skipped_outcomes_never_classify_as_fallback` (function, line 86) `def test_success_and_skipped_outcomes_never_classify_as_fallback()`
  - `test_failed_outcome_object_classifies_from_output` (function, line 101) `def test_failed_outcome_object_classifies_from_output()`
  - `test_action_matrix_is_total` (function, line 117) `def test_action_matrix_is_total()`
  - `test_lockout_marker_is_case_insensitive` (function, line 125) `def test_lockout_marker_is_case_insensitive()`
  - `FakeOutcome` (class, line 90) `class FakeOutcome`
  - `FakeOutcome` (class, line 105) `class FakeOutcome`
- Depends on: [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/failure_verdict.py)

## tests/test_finding_enrich.py
- Doc: Tests for idempotent enrichment of a finding's evidence.
- Layer: testing
- Language: py
- Symbols:
  - `_ref` (function, line 17) `def _ref(digest, role, note, ts)`
  - `test_enrich_orders_proof_first` (function, line 21) `def test_enrich_orders_proof_first()`
  - `test_enrich_collapses_duplicate_onto_strongest_role` (function, line 27) `def test_enrich_collapses_duplicate_onto_strongest_role()`
  - `test_enrich_is_order_independent` (function, line 33) `def test_enrich_is_order_independent()`
  - `test_enrich_digest_is_stable_and_sized` (function, line 40) `def test_enrich_digest_is_stable_and_sized()`
  - `test_enrich_ignores_empty_and_malformed` (function, line 46) `def test_enrich_ignores_empty_and_malformed()`
  - `test_enrich_empty_input` (function, line 51) `def test_enrich_empty_input()`
  - `_graph_with` (function, line 56) `def _graph_with(meta)`
  - `test_enrich_finding_canonicalises_and_bumps_version` (function, line 67) `def test_enrich_finding_canonicalises_and_bumps_version()`
  - `test_enrich_finding_is_idempotent` (function, line 77) `def test_enrich_finding_is_idempotent()`
  - `test_enrich_finding_unknown` (function, line 87) `def test_enrich_finding_unknown()`
  - `test_enrich_finding_preserves_note_through_collapse` (function, line 93) `def test_enrich_finding_preserves_note_through_collapse()`
  - `_persist` (function, line 60) `def _persist()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py)

## tests/test_finding_integrity.py
- Doc: Typed finding integrity, TPD breaker and host-surface contracts.
- Layer: testing
- Language: py
- Symbols:
  - `test_class_from_technique_metadata_not_output_keywords` (function, line 15) `def test_class_from_technique_metadata_not_output_keywords()`
  - `test_class_vulnclass_priority` (function, line 20) `def test_class_vulnclass_priority()`
  - `test_class_text_technique_fallback` (function, line 24) `def test_class_text_technique_fallback()`
  - `test_class_unknown_without_metadata` (function, line 28) `def test_class_unknown_without_metadata()`
  - `test_typed_predicate_requires_differential_signal` (function, line 32) `def test_typed_predicate_requires_differential_signal()`
  - `test_typed_predicate_fails_open_for_unknown_class` (function, line 39) `def test_typed_predicate_fails_open_for_unknown_class()`
  - `test_derive_finding_class_rejects_substring_marks` (function, line 43) `def test_derive_finding_class_rejects_substring_marks()`
  - `test_derive_finding_class_word_boundary` (function, line 48) `def test_derive_finding_class_word_boundary()`
  - `test_derive_finding_class_prefers_technique_over_keywords` (function, line 53) `def test_derive_finding_class_prefers_technique_over_keywords()`
  - `FakeTraffic` (class, line 59) `class FakeTraffic`
  - `sandbox` (function, line 73) `def sandbox(tmp_path, monkeypatch)`
  - `test_citation_gate_conclusive_only_with_typed_evidence` (function, line 80) `def test_citation_gate_conclusive_only_with_typed_evidence(sandbox)`
  - `test_retest_severity_gated_on_inconclusive` (function, line 98) `def test_retest_severity_gated_on_inconclusive(sandbox)`
  - `test_report_carries_declared_class_even_without_typed_evidence` (function, line 115) `def test_report_carries_declared_class_even_without_typed_evidence(sandbox)`
  - `test_report_severity_kept_with_typed_evidence` (function, line 128) `def test_report_severity_kept_with_typed_evidence(sandbox)`
  - `test_tpd_parks_member_for_hour_scale` (function, line 142) `def test_tpd_parks_member_for_hour_scale(tmp_path, monkeypatch)`
  - `test_generic_429_without_tpd_wording_stays_short` (function, line 151) `def test_generic_429_without_tpd_wording_stays_short(tmp_path, monkeypatch)`
  - `test_tpd_breaker_persists_and_recovers_after_cooldown` (function, line 162) `def test_tpd_breaker_persists_and_recovers_after_cooldown(tmp_path, monkeypatch)`
  - `test_success_clears_tpd_trip` (function, line 173) `def test_success_clears_tpd_trip(tmp_path, monkeypatch)`
  - `test_is_world_host_rejects_chain_slugs` (function, line 184) `def test_is_world_host_rejects_chain_slugs()`
  - `test_lenient_invocation_never_binds_chain_slug_as_target` (function, line 192) `def test_lenient_invocation_never_binds_chain_slug_as_target()`
  - `test_lenient_invocation_binds_host_positional` (function, line 203) `def test_lenient_invocation_binds_host_positional()`
  - `test_verb_capabilities_matches_script_wrappers` (function, line 213) `def test_verb_capabilities_matches_script_wrappers()`
  - `test_step_gate_missing_input_artifact_skips` (function, line 220) `def test_step_gate_missing_input_artifact_skips()`
  - `test_step_gate_present_artifact_runs` (function, line 227) `def test_step_gate_present_artifact_runs(tmp_path)`
  - `test_chain_runner_downgrades_privileged_step` (function, line 235) `def test_chain_runner_downgrades_privileged_step(tmp_path, monkeypatch)`
  - `test_chain_runner_keeps_command_with_passwordless_sudo` (function, line 250) `def test_chain_runner_keeps_command_with_passwordless_sudo(tmp_path, monkeypatch)`
  - `test_settlement_headers_stripped` (function, line 263) `def test_settlement_headers_stripped()`
  - `test_settlement_headers_keep_labeled_content` (function, line 271) `def test_settlement_headers_keep_labeled_content()`
  - `test_surface_diff_ignores_phantom_hosts` (function, line 276) `def test_surface_diff_ignores_phantom_hosts(tmp_path, monkeypatch)`
  - `test_emulation_platform_mismatch_skips` (function, line 291) `def test_emulation_platform_mismatch_skips(tmp_path)`
  - `test_event_consumer_rejects_chain_slug_host` (function, line 310) `def test_event_consumer_rejects_chain_slug_host(tmp_path, monkeypatch)`
  - `__init__` (method, line 60) `def __init__(self, rows)`
  - `read` (method, line 64) `def read(self, limit)`
  - `record` (method, line 67) `def record(self, kind, command, output, meta)`
  - `FakeTest` (class, line 296) `class FakeTest`
- Depends on: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/apt_chain_support.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/host_policy.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/chain_runner.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/emulation_runner.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/event_consumers.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py), [`modules/lazy_surface_diff.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_surface_diff.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_pool.py), [`modules/loop/finding_class.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/finding_class.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/verb_capabilities.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/world_model.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py)

## tests/test_finding_lifecycle.py
- Doc: Finding confirmation lifecycle + keyless OSINT enrichment.
- Layer: testing
- Language: py
- Symbols:
  - `_finding` (function, line 24) `def _finding(fid, sources)`
  - `test_pending_by_default` (function, line 30) `def test_pending_by_default(tmp_path)`
  - `test_multi_source_auto_confirms` (function, line 35) `def test_multi_source_auto_confirms(tmp_path)`
  - `test_explicit_confirm_with_evidence` (function, line 41) `def test_explicit_confirm_with_evidence(tmp_path)`
  - `test_reject_beats_auto_confirm` (function, line 49) `def test_reject_beats_auto_confirm(tmp_path)`
  - `test_dead_end_suppresses_value` (function, line 57) `def test_dead_end_suppresses_value(tmp_path)`
  - `test_apply_confirmation_stamps_nodes` (function, line 65) `def test_apply_confirmation_stamps_nodes(tmp_path)`
  - `test_enrich_evidence_appends_keyless_verdicts` (function, line 75) `def test_enrich_evidence_appends_keyless_verdicts(tmp_path, monkeypatch)`
  - `test_enrich_evidence_never_fails_offline` (function, line 85) `def test_enrich_evidence_never_fails_offline(tmp_path, monkeypatch)`
  - `_boom` (function, line 87) `def _boom(cve, sessions)`
- Depends on: [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/finding_lifecycle.py), [`modules/osint_enrich.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/osint_enrich.py)

## tests/test_findings_gate.py
- Doc: Chain-to-findings gate contract: insufficient verdicts never confirm.
- Layer: testing
- Language: py
- Symbols:
  - `_chain_payload` (function, line 14) `def _chain_payload(gate)`
  - `test_open_gate_confirms_with_evidence` (function, line 31) `def test_open_gate_confirms_with_evidence()`
  - `test_blocked_gate_stays_partial_with_reason` (function, line 37) `def test_blocked_gate_stays_partial_with_reason()`
  - `test_default_payload_unaffected` (function, line 45) `def test_default_payload_unaffected()`
- Depends on: [`modules/lazy_findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_findings.py)

## tests/test_fuzzy_picker.py
- Doc: Tests for cli/fuzzy_picker.py and lint-regression for lazyown.py.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeView` (class, line 35) `class _FakeView(PickerView)`
  - `scorer` (function, line 54) `def scorer()`
  - `sample_items` (function, line 59) `def sample_items()`
  - `test_empty_query_returns_all_items_in_order` (function, line 72) `def test_empty_query_returns_all_items_in_order(scorer, sample_items)`
  - `test_exact_match_scores_highest` (function, line 78) `def test_exact_match_scores_highest(scorer, sample_items)`
  - `test_prefix_match_outranks_substring` (function, line 84) `def test_prefix_match_outranks_substring(scorer)`
  - `test_subsequence_match_emits_positions` (function, line 90) `def test_subsequence_match_emits_positions(scorer, sample_items)`
  - `test_similarity_floor_excludes_unrelated_text` (function, line 98) `def test_similarity_floor_excludes_unrelated_text(scorer)`
  - `test_subsequence_positions_helper_returns_empty_when_no_match` (function, line 104) `def test_subsequence_positions_helper_returns_empty_when_no_match()`
  - `test_config_from_payload_respects_known_overrides` (function, line 112) `def test_config_from_payload_respects_known_overrides()`
  - `test_config_from_payload_ignores_unknown_keys` (function, line 119) `def test_config_from_payload_ignores_unknown_keys()`
  - `test_config_from_payload_returns_defaults_when_no_block` (function, line 124) `def test_config_from_payload_returns_defaults_when_no_block()`
  - `test_picker_short_circuits_single_item` (function, line 132) `def test_picker_short_circuits_single_item()`
  - `test_picker_routes_through_view_for_multiple_items` (function, line 138) `def test_picker_routes_through_view_for_multiple_items(sample_items)`
  - `test_picker_cancel_returns_none` (function, line 146) `def test_picker_cancel_returns_none(sample_items)`
  - `test_picker_empty_input_returns_none` (function, line 152) `def test_picker_empty_input_returns_none()`
  - `test_strip_ansi_removes_csi_sequences` (function, line 160) `def test_strip_ansi_removes_csi_sequences()`
  - `test_strip_ansi_passes_through_plain_text` (function, line 165) `def test_strip_ansi_passes_through_plain_text()`
  - `_collect_string_constants` (function, line 174) `def _collect_string_constants(source)`
  - `_collect_runtime_strings` (function, line 198) `def _collect_runtime_strings()`
  - `test_lazyown_runtime_strings_preserve_shell_payload` (function, line 260) `def test_lazyown_runtime_strings_preserve_shell_payload(expected_substring)`
  - `test_lazyown_source_has_no_invalid_escape_warning` (function, line 265) `def test_lazyown_source_has_no_invalid_escape_warning()`
  - `test_getprompt_renders_three_lines_and_includes_payload_segments` (function, line 280) `def test_getprompt_renders_three_lines_and_includes_payload_segments()`
  - `__init__` (method, line 38) `def __init__(self, selection_index)`
  - `run` (method, line 43) `def run(self, items, initial_query)`
- Depends on: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py), [`cli/fuzzy_picker.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/fuzzy_picker.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py)


Next: [KB_tests_p12.md](Agent-KB_tests_p12)
