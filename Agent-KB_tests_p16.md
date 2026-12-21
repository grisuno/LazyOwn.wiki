# Subsystem: tests (page 16 of 39)
Previous: [KB_tests_p15.md](Agent-KB_tests_p15)

## tests/test_gitignore_contract.py
- Doc: Contract: tracked catalogue YAML can never be silently gitignored.
- Layer: testing
- Language: py
- Symbols:
  - `_git` (function, line 21) `def _git()`
  - `_has_git` (function, line 26) `def _has_git()`
  - `test_catalogue_yaml_is_never_ignored` (function, line 32) `def test_catalogue_yaml_is_never_ignored()`
  - `test_suspicious_patterns_only_hit_expected_paths` (function, line 47) `def test_suspicious_patterns_only_hit_expected_paths()`

## tests/test_golden_path.py
- Doc: Contract tests for the deterministic golden-path solver.
- Layer: testing
- Language: py
- Symbols:
  - `_snapshot` (function, line 13) `def _snapshot()`
  - `ResolvePathsSpec` (class, line 50) `class ResolvePathsSpec(TestCase)`
  - `ArtifactSpec` (class, line 91) `class ArtifactSpec(TestCase)`
  - `PushObjectivesSpec` (class, line 119) `class PushObjectivesSpec(TestCase)`
  - `test_anchor_excluded_from_targets` (method, line 53) `def test_anchor_excluded_from_targets(self)`
  - `test_critical_exploit_ranked_first_with_severity_cost` (method, line 59) `def test_critical_exploit_ranked_first_with_severity_cost(self)`
  - `test_confirmed_credential_beats_unconfirmed` (method, line 67) `def test_confirmed_credential_beats_unconfirmed(self)`
  - `test_lateral_relation_via_anchor` (method, line 72) `def test_lateral_relation_via_anchor(self)`
  - `test_runs_service_edges_ignored` (method, line 78) `def test_runs_service_edges_ignored(self)`
  - `test_deterministic_and_stable` (method, line 84) `def test_deterministic_and_stable(self)`
  - `test_build_writes_artifact_from_world_model` (method, line 94) `def test_build_writes_artifact_from_world_model(self)`
  - `test_load_artifact_tolerant_when_missing` (method, line 114) `def test_load_artifact_tolerant_when_missing(self)`
  - `test_push_and_dedupe` (method, line 122) `def test_push_and_dedupe(self)`
  - `test_priority_bands` (method, line 141) `def test_priority_bands(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py)

## tests/test_graph_advisor.py
- Doc: Tests for cli/graph_advisor.py.
- Layer: testing
- Language: py
- Symbols:
  - `small_graph_data` (function, line 34) `def small_graph_data()`
  - `small_graph_path` (function, line 126) `def small_graph_path(tmp_path, small_graph_data)`
  - `advisor` (function, line 133) `def advisor(small_graph_path)`
  - `test_loader_resolves_explicit_path` (function, line 138) `def test_loader_resolves_explicit_path(tmp_path, small_graph_data)`
  - `test_loader_returns_none_when_missing` (function, line 147) `def test_loader_returns_none_when_missing(tmp_path)`
  - `test_index_builds_adjacency_and_degree` (function, line 153) `def test_index_builds_adjacency_and_degree(small_graph_data)`
  - `test_scorer_prefers_prefix_match` (function, line 174) `def test_scorer_prefers_prefix_match(small_graph_data)`
  - `test_scorer_returns_empty_for_unrelated_query` (function, line 182) `def test_scorer_returns_empty_for_unrelated_query(small_graph_data)`
  - `test_advisor_summary_reports_topology` (function, line 188) `def test_advisor_summary_reports_topology(advisor)`
  - `test_advisor_summary_flags_empty_graph` (function, line 199) `def test_advisor_summary_flags_empty_graph(tmp_path)`
  - `test_advisor_summary_flags_stale_graph` (function, line 212) `def test_advisor_summary_flags_stale_graph(tmp_path)`
  - `test_advisor_search_returns_ranked_nodes` (function, line 231) `def test_advisor_search_returns_ranked_nodes(advisor)`
  - `test_advisor_neighbors_returns_layered_walk` (function, line 239) `def test_advisor_neighbors_returns_layered_walk(advisor)`
  - `test_advisor_neighbors_respects_depth` (function, line 248) `def test_advisor_neighbors_respects_depth(advisor)`
  - `test_advisor_god_nodes_ranks_by_degree` (function, line 254) `def test_advisor_god_nodes_ranks_by_degree(advisor)`
  - `test_advisor_suggest_next_walks_from_recent` (function, line 260) `def test_advisor_suggest_next_walks_from_recent(advisor)`
  - `test_advisor_did_you_mean_returns_close_labels` (function, line 268) `def test_advisor_did_you_mean_returns_close_labels(advisor)`
  - `test_advisor_truncate_respects_token_budget` (function, line 274) `def test_advisor_truncate_respects_token_budget(advisor)`
  - `test_advisor_handles_missing_graph_gracefully` (function, line 280) `def test_advisor_handles_missing_graph_gracefully(tmp_path)`
  - `test_advisor_reads_recent_commands_from_csv` (function, line 292) `def test_advisor_reads_recent_commands_from_csv(tmp_path, advisor)`
  - `test_format_search_table_renders_rows` (function, line 309) `def test_format_search_table_renders_rows(advisor)`
  - `test_format_neighbors_renders_when_match_found` (function, line 316) `def test_format_neighbors_renders_when_match_found(advisor)`
  - `test_format_god_nodes_handles_empty` (function, line 322) `def test_format_god_nodes_handles_empty()`
  - `test_format_suggestions_handles_empty` (function, line 326) `def test_format_suggestions_handles_empty()`
  - `test_real_graph_summary_when_available` (function, line 333) `def test_real_graph_summary_when_available()`
- Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/graph_advisor.py)

## tests/test_graph_overlay.py
- Doc: Tests for cli/graph_overlay.py.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeAdvisor` (class, line 25) `class _FakeAdvisor`
  - `test_is_available_returns_false_when_advisor_missing` (function, line 55) `def test_is_available_returns_false_when_advisor_missing()`
  - `test_god_nodes_view_returns_hubs` (function, line 61) `def test_god_nodes_view_returns_hubs()`
  - `test_focus_switches_to_neighbors_view` (function, line 72) `def test_focus_switches_to_neighbors_view()`
  - `test_focus_unknown_returns_no_match_message` (function, line 85) `def test_focus_unknown_returns_no_match_message()`
  - `test_unavailable_advisor_returns_no_graph_message` (function, line 97) `def test_unavailable_advisor_returns_no_graph_message()`
  - `test_toggle_view_round_trip` (function, line 108) `def test_toggle_view_round_trip()`
  - `test_launch_overlay_uses_runner` (function, line 122) `def test_launch_overlay_uses_runner()`
  - `test_build_state_uses_default_factory_signature` (function, line 135) `def test_build_state_uses_default_factory_signature()`
  - `__init__` (method, line 26) `def __init__(self, available)`
  - `is_available` (method, line 29) `def is_available(self)`
  - `god_nodes` (method, line 32) `def god_nodes(self, limit)`
  - `neighbors` (method, line 39) `def neighbors(self, query, depth, limit)`
  - `runner` (function, line 129) `def runner(context)`
- Depends on: [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/graph_overlay.py)

## tests/test_group_kill.py
- Doc: Process-group containment contract: timeouts must not leave orphans.
- Layer: testing
- Language: py
- Symbols:
  - `_orphan_count` (function, line 19) `def _orphan_count()`
  - `test_safe_run_shell_timeout_kills_group` (function, line 30) `def test_safe_run_shell_timeout_kills_group()`
  - `test_safe_run_argv_timeout_kills_group` (function, line 44) `def test_safe_run_argv_timeout_kills_group()`
  - `test_safe_run_shell_normal_completion_unchanged` (function, line 53) `def test_safe_run_shell_normal_completion_unchanged()`
  - `test_safe_run_argv_normal_completion_unchanged` (function, line 59) `def test_safe_run_argv_normal_completion_unchanged()`
  - `test_safe_run_argv_check_contract` (function, line 65) `def test_safe_run_argv_check_contract()`
  - `test_safe_run_argv_stdout_disabled` (function, line 71) `def test_safe_run_argv_stdout_disabled()`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py)

## tests/test_guard_rules.py
- Doc: Tests for the seeded planner guard rules.
- Layer: testing
- Language: py
- Symbols:
  - `test_floor_blocks_destructive_defaults` (function, line 16) `def test_floor_blocks_destructive_defaults(tmp_path)`
  - `test_floor_allows_normal_offensive_commands` (function, line 23) `def test_floor_allows_normal_offensive_commands(tmp_path)`
  - `test_override_adds_patterns` (function, line 29) `def test_override_adds_patterns(tmp_path)`
  - `test_override_adds_verbs` (function, line 35) `def test_override_adds_verbs(tmp_path)`
  - `test_override_comma_string_is_patterns` (function, line 41) `def test_override_comma_string_is_patterns(tmp_path)`
  - `test_malformed_override_only_keeps_floor` (function, line 47) `def test_malformed_override_only_keeps_floor(tmp_path)`
  - `test_rules_are_persisted` (function, line 53) `def test_rules_are_persisted(tmp_path)`
  - `test_blocked_verbs_includes_floor` (function, line 60) `def test_blocked_verbs_includes_floor(tmp_path)`
  - `test_empty_command_not_blocked` (function, line 65) `def test_empty_command_not_blocked(tmp_path)`
  - `test_rm_destructive_flag_variants_blocked` (function, line 71) `def test_rm_destructive_flag_variants_blocked(tmp_path)`
  - `test_wrappers_do_not_hide_blocked_verb` (function, line 77) `def test_wrappers_do_not_hide_blocked_verb(tmp_path)`
  - `test_dd_to_block_device_blocked` (function, line 85) `def test_dd_to_block_device_blocked(tmp_path)`
  - `test_non_system_rm_allowed` (function, line 91) `def test_non_system_rm_allowed(tmp_path)`
  - `test_persist_once_does_not_rewrite` (function, line 97) `def test_persist_once_does_not_rewrite(tmp_path)`
- Depends on: [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guard_rules.py)

## tests/test_guardrail_burst.py
- Layer: testing
- Language: py
- Symbols:
  - `test_is_spray_command` (function, line 9) `def test_is_spray_command()`
  - `test_spray_limiter_window` (function, line 17) `def test_spray_limiter_window()`
  - `test_spray_limiter_check_and_record_is_atomic` (function, line 31) `def test_spray_limiter_check_and_record_is_atomic()`
  - `test_spray_limiter_check_and_record_never_exceeds_cap` (function, line 42) `def test_spray_limiter_check_and_record_never_exceeds_cap()`
  - `test_spray_limiter_lockout_and_reset` (function, line 61) `def test_spray_limiter_lockout_and_reset()`
  - `test_detection_pressure_budget` (function, line 71) `def test_detection_pressure_budget()`
  - `test_spray_guard_and_observe` (function, line 86) `def test_spray_guard_and_observe()`
  - `attempt` (function, line 49) `def attempt()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py)

## tests/test_guardrails.py
- Doc: Guardrail harness tests: tiers, capacity, warm restart, wiring.
- Layer: testing
- Language: py
- Symbols:
  - `TestTaskClass` (class, line 27) `class TestTaskClass`
  - `TestCapacityEnvelope` (class, line 37) `class TestCapacityEnvelope`
  - `TestCheckpointLedger` (class, line 84) `class TestCheckpointLedger`
  - `TestAdvisoriesAndFeatures` (class, line 117) `class TestAdvisoriesAndFeatures`
  - `TestGuardHarness` (class, line 145) `class TestGuardHarness`
  - `TestGlobalHarness` (class, line 230) `class TestGlobalHarness`
  - `TestLazyLoopWiring` (class, line 244) `class TestLazyLoopWiring`
  - `TestAptChainWiring` (class, line 299) `class TestAptChainWiring`
  - `TestOrchestratorHarnessTab` (class, line 345) `class TestOrchestratorHarnessTab`
  - `test_tier_ordering_is_strict` (method, line 28) `def test_tier_ordering_is_strict(self)`
  - `test_is_known_accepts_values_and_rejects_strays` (method, line 31) `def test_is_known_accepts_values_and_rejects_strays(self)`
  - `test_defaults_snapshot` (method, line 38) `def test_defaults_snapshot(self)`
  - `test_admit_and_account_roundtrip` (method, line 44) `def test_admit_and_account_roundtrip(self)`
  - `test_saturated_tier_refuses_admission` (method, line 52) `def test_saturated_tier_refuses_admission(self)`
  - `test_higher_tier_saturation_refuses_lower_tiers` (method, line 59) `def test_higher_tier_saturation_refuses_lower_tiers(self)`
  - `test_reclaim_purges_support_only` (method, line 67) `def test_reclaim_purges_support_only(self)`
  - `test_configure_clamps_and_accepts_names` (method, line 76) `def test_configure_clamps_and_accepts_names(self)`
  - `test_capture_restore_roundtrip` (method, line 85) `def test_capture_restore_roundtrip(self)`
  - `test_history_is_bounded` (method, line 90) `def test_history_is_bounded(self)`
  - `test_restore_missing_is_none` (method, line 97) `def test_restore_missing_is_none(self)`
  - `test_warm_restart_restores_and_counts` (method, line 100) `def test_warm_restart_restores_and_counts(self)`
  - `test_warm_restart_without_key_reports_unrestored` (method, line 108) `def test_warm_restart_without_key_reports_unrestored(self)`
  - `test_capture_rejects_blank_keys` (method, line 113) `def test_capture_rejects_blank_keys(self)`
  - `test_notice_is_bounded_newest_first` (method, line 118) `def test_notice_is_bounded_newest_first(self)`
  - `test_clear_returns_count` (method, line 126) `def test_clear_returns_count(self)`
  - `test_feature_gate_unknown_feature_never_suspends` (method, line 133) `def test_feature_gate_unknown_feature_never_suspends(self)`
  - `test_feature_gate_known_set` (method, line 140) `def test_feature_gate_known_set(self)`
  - `harness` (method, line 147) `def harness(self)`
  - `test_mission_success_accounts_usage` (method, line 150) `def test_mission_success_accounts_usage(self, harness)`
  - `test_mission_failure_degrades_with_advisory` (method, line 154) `def test_mission_failure_degrades_with_advisory(self, harness)`
  - `test_support_refused_while_render_suspended` (method, line 162) `def test_support_refused_while_render_suspended(self, harness)`
  - `test_core_retries_once_after_warm_restart` (method, line 169) `def test_core_retries_once_after_warm_restart(self, harness)`
  - `test_core_gives_up_after_second_failure` (method, line 182) `def test_core_gives_up_after_second_failure(self, harness)`
  - `test_core_without_checkpoint_never_retries` (method, line 190) `def test_core_without_checkpoint_never_retries(self, harness)`
  - `test_keyboard_interrupt_propagates` (method, line 198) `def test_keyboard_interrupt_propagates(self, harness)`
  - `test_priority_reservation_refuses_lower_tiers` (method, line 205) `def test_priority_reservation_refuses_lower_tiers(self, harness)`
  - `test_configure_from_payload_section` (method, line 216) `def test_configure_from_payload_section(self, harness)`
  - `test_warm_restart_purges_support_and_notifies` (method, line 221) `def test_warm_restart_purges_support_and_notifies(self, harness)`
  - `_fresh_global_harness` (method, line 232) `def _fresh_global_harness(self)`
  - `test_singleton_shared` (method, line 237) `def test_singleton_shared(self)`
  - `test_config_section_constant_shape` (method, line 240) `def test_config_section_constant_shape(self)`
  - `_fresh_global_harness` (method, line 246) `def _fresh_global_harness(self)`
  - `test_apply_profile_configures_harness` (method, line 251) `def test_apply_profile_configures_harness(self, tmp_path, monkeypatch)`
  - `test_worker_guard_maps_refusal_to_degraded_outcome` (method, line 267) `def test_worker_guard_maps_refusal_to_degraded_outcome(self, tmp_path, monkeypatch)`
  - `test_round_guard_halt_maps_to_degraded_abort` (method, line 286) `def test_round_guard_halt_maps_to_degraded_abort(self, tmp_path, monkeypatch)`
  - `_fresh_global_harness` (method, line 301) `def _fresh_global_harness(self)`
  - `test_recovery_guard_returns_none_when_refused` (method, line 306) `def test_recovery_guard_returns_none_when_refused(self, monkeypatch)`
  - `sandbox` (method, line 347) `def sandbox(self, tmp_path, monkeypatch)`
  - `test_command_registered` (method, line 353) `def test_command_registered(self)`
  - `test_guardrails_persist_via_payload` (method, line 358) `def test_guardrails_persist_via_payload(self, monkeypatch, sandbox)`
  - `test_harness_tab_composes_headless` (method, line 380) `def test_harness_tab_composes_headless(self, sandbox, monkeypatch)`
  - `boom` (function, line 155) `def boom()`
  - `flaky` (function, line 172) `def flaky()`
  - `always_fails` (function, line 183) `def always_fails()`
  - `boom` (function, line 191) `def boom()`
  - `interrupted` (function, line 199) `def interrupted()`
  - `_load` (function, line 361) `def _load(target)`
  - `_save` (function, line 364) `def _save(data, target)`
  - `_drive` (function, line 385) `def _drive()`
- Depends on: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/apt_chain_support.py), [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyloop.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_orchestrator.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/mediation/chain_mediator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/chain_mediator.py)

## tests/test_gui_xss_sinks.py
- Doc: Regression gate for XSS sinks in the C2 dashboard template.
- Layer: testing
- Language: py
- Symbols:
  - `_read_template` (function, line 21) `def _read_template()`
  - `SafeHtmlHelperTests` (class, line 26) `class SafeHtmlHelperTests(TestCase)`
  - `SinkSanitizationTests` (class, line 37) `class SinkSanitizationTests(TestCase)`
  - `test_helper_is_defined_exactly_once` (method, line 27) `def test_helper_is_defined_exactly_once(self)`
  - `test_helper_prefers_dompurify_with_text_fallback` (method, line 31) `def test_helper_prefers_dompurify_with_text_fallback(self)`
  - `test_no_raw_response_interpolation` (method, line 38) `def test_no_raw_response_interpolation(self)`
  - `test_no_raw_html_interpolation` (method, line 43) `def test_no_raw_html_interpolation(self)`
  - `test_no_raw_error_interpolation` (method, line 50) `def test_no_raw_error_interpolation(self)`
  - `test_no_raw_output_interpolation` (method, line 61) `def test_no_raw_output_interpolation(self)`

## tests/test_gym_blueprint.py
- Doc: Tests for the gym blueprint: auth gate, validation and route surface.
- Layer: testing
- Language: py
- Symbols:
  - `gym_app` (function, line 13) `def gym_app()`
  - `test_gym_node_prefix_is_namespaced` (function, line 29) `def test_gym_node_prefix_is_namespaced()`
  - `test_scenario_payload_validation_rejects_bad_input` (function, line 33) `def test_scenario_payload_validation_rejects_bad_input()`
  - `test_scenarios_requires_operator_session` (function, line 43) `def test_scenarios_requires_operator_session(gym_app)`
  - `test_start_rejects_unknown_scenario_unauthenticated` (function, line 49) `def test_start_rejects_unknown_scenario_unauthenticated(gym_app)`
  - `test_stop_all_is_routed` (function, line 55) `def test_stop_all_is_routed(gym_app)`
  - `login` (function, line 21) `def login()`
- Depends on: [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/gym.py)

## tests/test_gym_cleanup_policy.py
- Doc: Gym cleanup policy: opt-in only, autonomous processes never stop gyms.
- Layer: testing
- Language: py
- Symbols:
  - `no_payload` (function, line 9) `def no_payload(monkeypatch)`
  - `test_cleanup_disabled_by_default` (function, line 16) `def test_cleanup_disabled_by_default(no_payload)`
  - `test_cleanup_enabled_by_payload_opt_in` (function, line 22) `def test_cleanup_enabled_by_payload_opt_in(no_payload, monkeypatch)`
  - `test_autonomous_process_never_cleans` (function, line 36) `def test_autonomous_process_never_cleans(no_payload, monkeypatch)`
  - `test_cleanup_skips_lab_runtime_when_disabled` (function, line 45) `def test_cleanup_skips_lab_runtime_when_disabled(no_payload, monkeypatch)`
  - `test_cleanup_stops_machines_when_opted_in` (function, line 57) `def test_cleanup_stops_machines_when_opted_in(no_payload, monkeypatch, capsys)`
  - `_boom` (function, line 48) `def _boom()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/gym_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_cleanup.py)

## tests/test_gym_cli.py
- Doc: Gym CLI lifecycle: start, status, stop by selector and stop-all.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 11) `def sandbox(tmp_path, monkeypatch)`
  - `test_gym_stop_without_active_is_clean` (function, line 32) `def test_gym_stop_without_active_is_clean(sandbox, capsys)`
  - `test_gym_start_status_stop_lifecycle` (function, line 39) `def test_gym_start_status_stop_lifecycle(sandbox, capsys)`
  - `test_gym_stop_all_and_by_name` (function, line 65) `def test_gym_stop_all_and_by_name(sandbox, capsys)`
  - `test_gym_status_explains_live_shell_without_gym` (function, line 82) `def test_gym_status_explains_live_shell_without_gym(sandbox, monkeypatch, capsys)`
  - `test_gym_top_aliases_leaderboard` (function, line 97) `def test_gym_top_aliases_leaderboard(sandbox, capsys)`
  - `test_gym_status_filters_hosts_by_current_target` (function, line 103) `def test_gym_status_filters_hosts_by_current_target(sandbox, monkeypatch, capsys)`
  - `test_atomic_shell_marks_target_compromised` (function, line 123) `def test_atomic_shell_marks_target_compromised(sandbox, monkeypatch, capsys)`
- Depends on: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_registry.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## tests/test_gym_lifecycle.py
- Doc: Gym lifecycle: lab spin-up on start, teardown on stop and exit cleanup.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 20) `def sandbox(tmp_path, monkeypatch)`
  - `_FakeDocker` (class, line 38) `class _FakeDocker`
  - `_result` (class, line 53) `class _result`
  - `test_start_spins_scenario_and_resolves_ip` (function, line 60) `def test_start_spins_scenario_and_resolves_ip(sandbox, monkeypatch)`
  - `test_start_without_lab_flag_still_registers` (function, line 91) `def test_start_without_lab_flag_still_registers(sandbox, monkeypatch)`
  - `test_start_without_docker_degrades_gracefully` (function, line 101) `def test_start_without_docker_degrades_gracefully(sandbox, monkeypatch)`
  - `test_start_removes_stale_container_first` (function, line 109) `def test_start_removes_stale_container_first(sandbox, monkeypatch)`
  - `test_stop_teardowns_scenario_container` (function, line 124) `def test_stop_teardowns_scenario_container(sandbox, monkeypatch)`
  - `test_stop_keeps_scenario_with_active_runs` (function, line 144) `def test_stop_keeps_scenario_with_active_runs(sandbox, monkeypatch)`
  - `test_cleanup_gym_machines_stops_all` (function, line 164) `def test_cleanup_gym_machines_stops_all(tmp_path, monkeypatch, capsys)`
  - `__init__` (method, line 41) `def __init__(self, responses)`
  - `__call__` (method, line 45) `def __call__(self)`
  - `__init__` (method, line 54) `def __init__(self, returncode, stdout, stderr)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/gym_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_cleanup.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## tests/test_gym_matrix_ctf.py
- Doc: Contract tests for gym matrix runner and CTF capture.
- Layer: testing
- Language: py
- Symbols:
  - `CtfCaptureSpec` (class, line 13) `class CtfCaptureSpec(TestCase)`
  - `GymMatrixRunnerSpec` (class, line 62) `class GymMatrixRunnerSpec(TestCase)`
  - `ReportIntegrationSpec` (class, line 120) `class ReportIntegrationSpec(TestCase)`
  - `test_root_shell_capture` (method, line 16) `def test_root_shell_capture(self)`
  - `test_failed_capture_without_evidence` (method, line 29) `def test_failed_capture_without_evidence(self)`
  - `test_unknown_vuln_rejected` (method, line 39) `def test_unknown_vuln_rejected(self)`
  - `test_shadow_evidence_masked` (method, line 44) `def test_shadow_evidence_masked(self)`
  - `test_load_artifact` (method, line 57) `def test_load_artifact(self)`
  - `test_plan_ordered_by_severity` (method, line 65) `def test_plan_ordered_by_severity(self)`
  - `test_plan_isolates_only_filter` (method, line 72) `def test_plan_isolates_only_filter(self)`
  - `test_plan_rejects_empty_target` (method, line 76) `def test_plan_rejects_empty_target(self)`
  - `test_run_matrix_dry_run_writes_no_capture` (method, line 80) `def test_run_matrix_dry_run_writes_no_capture(self)`
  - `test_run_matrix_executes_and_captures` (method, line 91) `def test_run_matrix_executes_and_captures(self)`
  - `test_run_matrix_flags_missing_chain` (method, line 110) `def test_run_matrix_flags_missing_chain(self)`
  - `test_captured_findings_enter_report` (method, line 123) `def test_captured_findings_enter_report(self)`
  - `executor` (function, line 92) `def executor(cmd)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/professional_report.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/professional_report.py)

## tests/test_gym_ms2_cli.py
- Layer: testing
- Language: py
- Symbols:
  - `test_gym_ms2_chains_lists_index` (function, line 4) `def test_gym_ms2_chains_lists_index(capsys)`

## tests/test_gym_registry.py
- Doc: Gym YAML catalogue and persistent world-model run state.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 14) `def sandbox(tmp_path, monkeypatch)`
  - `_write_definition` (function, line 35) `def _write_definition(directory, gym_id)`
  - `test_shipped_catalogue_loads` (function, line 63) `def test_shipped_catalogue_loads()`
  - `test_definition_crud_is_confined` (function, line 71) `def test_definition_crud_is_confined(sandbox, tmp_path)`
  - `test_start_status_stop_all_persists` (function, line 93) `def test_start_status_stop_all_persists(sandbox)`
  - `test_stop_by_id_and_name` (function, line 116) `def test_stop_by_id_and_name(sandbox)`
  - `test_submit_requires_disambiguation` (function, line 129) `def test_submit_requires_disambiguation(sandbox)`
  - `test_delete_refuses_active_definition` (function, line 145) `def test_delete_refuses_active_definition(sandbox)`
  - `test_legacy_active_files_are_imported_once` (function, line 156) `def test_legacy_active_files_are_imported_once(sandbox, monkeypatch)`
  - `test_active_run_for_target_resolves_scenario_addresses` (function, line 171) `def test_active_run_for_target_resolves_scenario_addresses(sandbox, monkeypatch)`
  - `test_apply_active_gym_context_binds_unset_lab` (function, line 192) `def test_apply_active_gym_context_binds_unset_lab(monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/gym_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/gym_context.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## tests/test_handoff_agent_beacon.py
- Doc: WinBox agent-beacon delivery and live-beacon detection.
- Layer: testing
- Language: py
- Symbols:
  - `test_agent_beacon_stage_skips_non_winbox_target` (function, line 10) `def test_agent_beacon_stage_skips_non_winbox_target(monkeypatch)`
  - `test_beacon_checkin_accepts_a_differently_named_live_beacon` (function, line 17) `def test_beacon_checkin_accepts_a_differently_named_live_beacon(monkeypatch)`
  - `_records` (function, line 21) `def _records(client_id, config, limit)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_history.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/winbox_gym.py)

## tests/test_hardening_round.py
- Doc: Hardening round: quoting, hostname retarget, fail-closed sealing, fdopen modes.
- Layer: testing
- Language: py
- Symbols:
  - `test_hostname_regex_matches_real_hostnames` (function, line 30) `def test_hostname_regex_matches_real_hostnames(hostname)`
  - `test_host_from_token_rejects_non_hosts` (function, line 36) `def test_host_from_token_rejects_non_hosts(value)`
  - `test_repair_retargets_foreign_hostname` (function, line 44) `def test_repair_retargets_foreign_hostname()`
  - `test_repair_retargets_hostname_inside_url` (function, line 51) `def test_repair_retargets_hostname_inside_url()`
  - `test_repair_extracts_user_at_host_forms` (function, line 58) `def test_repair_extracts_user_at_host_forms()`
  - `test_repair_keeps_authorized_hostname` (function, line 67) `def test_repair_keeps_authorized_hostname()`
  - `test_repair_preserves_quoted_argument_with_spaces` (function, line 77) `def test_repair_preserves_quoted_argument_with_spaces()`
  - `test_repair_output_roundtrips_through_shlex` (function, line 86) `def test_repair_output_roundtrips_through_shlex()`
  - `test_safe_open_under_read_write_mode` (function, line 100) `def test_safe_open_under_read_write_mode(tmp_path)`
  - `test_safe_open_under_write_plus_mode` (function, line 113) `def test_safe_open_under_write_plus_mode(tmp_path)`
  - `test_safe_join_under_is_deprecated_alias` (function, line 123) `def test_safe_join_under_is_deprecated_alias(tmp_path)`
  - `test_seal_secret_fail_closed_on_key_failure` (function, line 135) `def test_seal_secret_fail_closed_on_key_failure(tmp_path, monkeypatch)`
  - `test_seal_secret_fail_closed_without_cryptography` (function, line 148) `def test_seal_secret_fail_closed_without_cryptography(tmp_path, monkeypatch)`
  - `test_seal_secret_roundtrip` (function, line 166) `def test_seal_secret_roundtrip(tmp_path)`
  - `test_seal_secret_idempotent_on_sealed_value` (function, line 175) `def test_seal_secret_idempotent_on_sealed_value()`
  - `_gate` (function, line 185) `def _gate()`
  - `test_operator_token_authenticates_and_revokes` (function, line 193) `def test_operator_token_authenticates_and_revokes()`
  - `test_operator_tokens_scoped_by_name` (function, line 202) `def test_operator_tokens_scoped_by_name()`
  - `test_issue_for_operator_requires_name` (function, line 212) `def test_issue_for_operator_requires_name()`
  - `test_rotate_clears_operator_tokens_and_tickets` (function, line 218) `def test_rotate_clears_operator_tokens_and_tickets()`
  - `test_ticket_one_time_and_short_lived` (function, line 228) `def test_ticket_one_time_and_short_lived()`
  - `test_ticket_cap_bounds_memory` (function, line 241) `def test_ticket_cap_bounds_memory()`
  - `test_cookie_secure_auto_detects_https` (function, line 251) `def test_cookie_secure_auto_detects_https()`
  - `test_save_playbook_rejects_non_mapping` (function, line 264) `def test_save_playbook_rejects_non_mapping(tmp_path, monkeypatch)`
  - `test_save_playbook_rejects_traversal_name` (function, line 273) `def test_save_playbook_rejects_traversal_name(tmp_path, monkeypatch)`
  - `test_save_playbook_rejects_non_string_commands` (function, line 283) `def test_save_playbook_rejects_non_string_commands(tmp_path, monkeypatch)`
  - `test_save_playbook_accepts_valid_shape` (function, line 293) `def test_save_playbook_accepts_valid_shape(tmp_path, monkeypatch)`
  - `test_mutation_runner_anchors_present` (function, line 305) `def test_mutation_runner_anchors_present()`
  - `test_repair_normalizes_gobuster_timeout_and_feroxbuster_quiet` (function, line 314) `def test_repair_normalizes_gobuster_timeout_and_feroxbuster_quiet()`
  - `_boom` (function, line 140) `def _boom(_sessions_dir)`
  - `_no_fernet` (function, line 156) `def _no_fernet(name)`
- Depends on: [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/security/token_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/token_gate.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_sanitize.py)

## tests/test_harness_mode.py
- Doc: Harness deterministic-mode contract tests.
- Layer: testing
- Language: py
- Symbols:
  - `HarnessFlagSpec` (class, line 14) `class HarnessFlagSpec(TestCase)`
  - `HarnessProfileSpec` (class, line 46) `class HarnessProfileSpec(TestCase)`
  - `GateSpec` (class, line 65) `class GateSpec(TestCase)`
  - `ChainDirectiveSpec` (class, line 123) `class ChainDirectiveSpec(TestCase)`
  - `ObjectiveDirectiveSpec` (class, line 144) `class ObjectiveDirectiveSpec(TestCase)`
  - `setUp` (method, line 17) `def setUp(self)`
  - `tearDown` (method, line 20) `def tearDown(self)`
  - `test_env_flag_enables` (method, line 26) `def test_env_flag_enables(self)`
  - `test_env_flag_off_overrides_profile` (method, line 32) `def test_env_flag_off_overrides_profile(self)`
  - `test_payload_section_enables` (method, line 37) `def test_payload_section_enables(self)`
  - `test_payload_section_disables` (method, line 41) `def test_payload_section_disables(self)`
  - `test_profile_present` (method, line 49) `def test_profile_present(self)`
  - `test_profile_flags` (method, line 54) `def test_profile_flags(self)`
  - `_planner_returns_none_without_llm` (method, line 68) `def _planner_returns_none_without_llm(self)`
  - `test_plan_llm_gate_blocked_under_harness` (method, line 79) `def test_plan_llm_gate_blocked_under_harness(self)`
  - `test_worker_agentic_gate_blocked_under_harness` (method, line 84) `def test_worker_agentic_gate_blocked_under_harness(self)`
  - `test_worker_llm_steps_gate_keeps_base_steps` (method, line 104) `def test_worker_llm_steps_gate_keeps_base_steps(self)`
  - `test_known_chain_resolves` (method, line 126) `def test_known_chain_resolves(self)`
  - `test_unknown_chain_rejected` (method, line 132) `def test_unknown_chain_rejected(self)`
  - `test_target_token_fallback` (method, line 137) `def test_target_token_fallback(self)`
  - `test_push_objective_text_carries_directive` (method, line 147) `def test_push_objective_text_carries_directive(self)`
  - `_explode` (function, line 93) `def _explode()`
  - `_llm_steps` (function, line 112) `def _llm_steps(_intent, _prior)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_hash_cracker.py
- Doc: Tests for modules/hash_cracker.py
- Layer: testing
- Language: py
- Symbols:
  - `TestHashIdentification` (class, line 14) `class TestHashIdentification`
  - `TestFileIdentification` (class, line 66) `class TestFileIdentification`
  - `TestCrackResult` (class, line 91) `class TestCrackResult`
  - `TestHashPatterns` (class, line 114) `class TestHashPatterns`
  - `TestWordlists` (class, line 122) `class TestWordlists`
  - `TestHashIdentifier` (class, line 129) `class TestHashIdentifier`
  - `test_identify_ntlm` (method, line 15) `def test_identify_ntlm(self)`
  - `test_identify_ntlm_from_secretsdump` (method, line 22) `def test_identify_ntlm_from_secretsdump(self)`
  - `test_identify_sha512crypt` (method, line 29) `def test_identify_sha512crypt(self)`
  - `test_identify_unknown` (method, line 36) `def test_identify_unknown(self)`
  - `test_identify_empty` (method, line 41) `def test_identify_empty(self)`
  - `test_identify_kerberos_tgs` (method, line 46) `def test_identify_kerberos_tgs(self)`
  - `test_identify_md5` (method, line 53) `def test_identify_md5(self)`
  - `test_identify_sha1` (method, line 59) `def test_identify_sha1(self)`
  - `test_identify_file_empty` (method, line 67) `def test_identify_file_empty(self, tmp_path)`
  - `test_identify_file_with_hashes` (method, line 74) `def test_identify_file_with_hashes(self, tmp_path)`
  - `test_identify_file_not_exists` (method, line 85) `def test_identify_file_not_exists(self)`
  - `test_crack_result_defaults` (method, line 92) `def test_crack_result_defaults(self)`
  - `test_crack_result_cracked` (method, line 102) `def test_crack_result_cracked(self)`
  - `test_all_patterns_exist` (method, line 115) `def test_all_patterns_exist(self)`
  - `test_wordlist_paths_are_strings` (method, line 123) `def test_wordlist_paths_are_strings(self)`
  - `test_hash_identifier_fields` (method, line 130) `def test_hash_identifier_fields(self)`
- Depends on: [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hash_cracker.py)

## tests/test_health_report.py
- Doc: Tests for the health report assembly of the LazyOwn C2.
- Layer: testing
- Language: py
- Symbols:
  - `_on_error_silent` (function, line 16) `def _on_error_silent(name, exc)`
  - `TestGatherHealth` (class, line 20) `class TestGatherHealth`
  - `TestBuildHealthReport` (class, line 38) `class TestBuildHealthReport`
  - `TestRouteLevelRemoteBehavior` (class, line 70) `class TestRouteLevelRemoteBehavior`
  - `TestLazyC2Wiring` (class, line 100) `class TestLazyC2Wiring`
  - `test_probe_failure_is_reported_not_raised` (method, line 21) `def test_probe_failure_is_reported_not_raised(self)`
  - `test_empty_probe_result_defaults_to_ok` (method, line 33) `def test_empty_probe_result_defaults_to_ok(self)`
  - `test_remote_caller_gets_aggregated_status_without_checks` (method, line 39) `def test_remote_caller_gets_aggregated_status_without_checks(self)`
  - `test_remote_unhealthy_keeps_503_and_hides_checks` (method, line 46) `def test_remote_unhealthy_keeps_503_and_hides_checks(self)`
  - `test_detailed_caller_gets_checks_and_daemon` (method, line 52) `def test_detailed_caller_gets_checks_and_daemon(self)`
  - `test_detailed_unhealthy_includes_checks_with_503` (method, line 63) `def test_detailed_unhealthy_includes_checks_with_503(self)`
  - `_app` (method, line 71) `def _app(self)`
  - `test_remote_addr_returns_200_aggregated` (method, line 86) `def test_remote_addr_returns_200_aggregated(self)`
  - `test_loopback_addr_gets_detail` (method, line 92) `def test_loopback_addr_gets_detail(self)`
  - `test_health_route_uses_report_builder_not_pop` (method, line 101) `def test_health_route_uses_report_builder_not_pop(self)`
  - `_boom` (function, line 22) `def _boom()`
  - `health` (function, line 75) `def health()`
- Depends on: [`lazyc2/security/health.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/health.py)

## tests/test_help_ui_command_set.py
- Doc: Help/UI command set extraction tests.
- Layer: testing
- Language: py
- Symbols:
  - `_add_repo_root_to_syspath` (function, line 32) `def _add_repo_root_to_syspath()`
  - `HelpUiSuiteConfig` (class, line 38) `class HelpUiSuiteConfig`
  - `_methods_of` (function, line 65) `def _methods_of(path, class_name)`
  - `test_target_is_active_command_set` (function, line 77) `def test_target_is_active_command_set()`
  - `test_target_exposes_full_help_cluster` (function, line 86) `def test_target_exposes_full_help_cluster()`
  - `test_target_phase_metadata` (function, line 93) `def test_target_phase_metadata()`
  - `test_source_no_longer_defines_cluster` (function, line 99) `def test_source_no_longer_defines_cluster()`
  - `test_registry_registers_target` (function, line 105) `def test_registry_registers_target()`
  - `test_no_command_collisions_with_source` (function, line 112) `def test_no_command_collisions_with_source()`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py)

## tests/test_honeytoken_canary_artifacts.py
- Doc: Canary honeytoken artefacts: detection-only, never an implant.
- Layer: testing
- Language: py
- Symbols:
  - `test_canary_kinds_are_registered` (function, line 17) `def test_canary_kinds_are_registered()`
  - `test_pickle_backup_performs_one_canary_get` (function, line 22) `def test_pickle_backup_performs_one_canary_get(tmp_path)`
  - `test_pickle_backup_has_no_shell_or_import_side_effects` (function, line 30) `def test_pickle_backup_has_no_shell_or_import_side_effects()`
  - `test_git_config_points_remote_at_canary` (function, line 37) `def test_git_config_points_remote_at_canary()`
  - `test_advisory_poc_quotes_canary` (function, line 43) `def test_advisory_poc_quotes_canary()`
  - `test_canary_url_precedence` (function, line 48) `def test_canary_url_precedence(monkeypatch)`
  - `test_build_tokens_plans_canary_paths` (function, line 58) `def test_build_tokens_plans_canary_paths(tmp_path)`
  - `test_loop_arms_honeytokens_only_when_enabled` (function, line 72) `def test_loop_arms_honeytokens_only_when_enabled(monkeypatch)`
  - `_Watcher` (class, line 79) `class _Watcher`
  - `start` (method, line 80) `def start(self)`
- Depends on: [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py), [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_oob.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)


Next: [KB_tests_p17.md](Agent-KB_tests_p17)
