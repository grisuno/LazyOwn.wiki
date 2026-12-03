# Subsystem: tests (page 21 of 31)
Previous: [KB_tests_p20.md](Agent-KB_tests_p20)

## tests/test_loop_parallelism_and_comms.py
- Doc: Tests for parallelism knobs and orchestrator-config sections added to the loop.
- Layer: testing
- Language: py
- Symbols:
  - `TargetLimiterSpec` (class, line 15) `class TargetLimiterSpec(TestCase)`
  - `OrchestratorSectionsSpec` (class, line 46) `class OrchestratorSectionsSpec(TestCase)`
  - `DecoyConfigSpec` (class, line 91) `class DecoyConfigSpec(TestCase)`
  - `test_grow_raises_cap` (method, line 16) `def test_grow_raises_cap(self)`
  - `test_grow_never_shrinks` (method, line 21) `def test_grow_never_shrinks(self)`
  - `test_grow_permits_more_holders` (method, line 26) `def test_grow_permits_more_holders(self)`
  - `test_ss_cve_config_defaults` (method, line 47) `def test_ss_cve_config_defaults(self)`
  - `test_worker_comms_config_defaults` (method, line 53) `def test_worker_comms_config_defaults(self)`
  - `test_validate_accepts_new_sections` (method, line 59) `def test_validate_accepts_new_sections(self)`
  - `test_validate_rejects_non_mapping_sections` (method, line 73) `def test_validate_rejects_non_mapping_sections(self)`
  - `test_fallback_sinks_include_loop_state` (method, line 83) `def test_fallback_sinks_include_loop_state(self)`
  - `test_defaults` (method, line 92) `def test_defaults(self)`
  - `test_legacy_payload_key_wins` (method, line 97) `def test_legacy_payload_key_wins(self, monkeypatch)`
  - `test_validate_accepts_decoy_mapping` (method, line 119) `def test_validate_accepts_decoy_mapping(self)`
  - `_hold` (function, line 34) `def _hold()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_guardrails.py)

## tests/test_loop_planner_bridge.py
- Doc: Tests for the technique-planner to intent-frontier bridge.
- Layer: testing
- Language: py
- Symbols:
  - `test_technique_candidate_summary_with_command` (function, line 10) `def test_technique_candidate_summary_with_command()`
  - `test_technique_candidate_summary_without_command` (function, line 15) `def test_technique_candidate_summary_without_command()`
  - `test_technique_intents_converts_candidates` (function, line 20) `def test_technique_intents_converts_candidates(monkeypatch)`
  - `test_technique_intents_never_raises` (function, line 38) `def test_technique_intents_never_raises(monkeypatch)`
  - `test_bridge_dedupes_existing` (function, line 46) `def test_bridge_dedupes_existing(monkeypatch)`
  - `test_bridge_disabled` (function, line 61) `def test_bridge_disabled(monkeypatch)`
  - `FakePlanner` (class, line 28) `class FakePlanner`
  - `boom` (function, line 39) `def boom()`
  - `plan` (method, line 29) `def plan(self, target, max_candidates)`
- Depends on: [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/planner_bridge.py)

## tests/test_loop_post_signal.py
- Doc: Post-tool signal is observational, not enforcement (bug 2.3).
- Layer: testing
- Language: py
- Symbols:
  - `test_classify_ignores_benign_timeout_echo` (function, line 19) `def test_classify_ignores_benign_timeout_echo()`
  - `test_classify_still_flags_real_block_and_error` (function, line 30) `def test_classify_still_flags_real_block_and_error()`
  - `test_guard_step_uses_calibrated_classifier_and_post_signal` (function, line 37) `def test_guard_step_uses_calibrated_classifier_and_post_signal()`
  - `test_post_signal_block_does_not_short_circuit_return` (function, line 46) `def test_post_signal_block_does_not_short_circuit_return()`
- Depends on: [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intercept.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_attribution.py)

## tests/test_loop_preflight.py
- Doc: Target preflight for loops and auto_pwn: lab state and TCP reachability.
- Layer: testing
- Language: py
- Symbols:
  - `test_lab_state_maps_running_and_stopped` (function, line 8) `def test_lab_state_maps_running_and_stopped()`
  - `test_check_target_fails_fast_on_stopped_lab` (function, line 42) `def test_check_target_fails_fast_on_stopped_lab()`
  - `test_check_target_passes_on_running_lab` (function, line 60) `def test_check_target_passes_on_running_lab()`
  - `test_check_target_probes_tcp` (function, line 76) `def test_check_target_probes_tcp(monkeypatch)`
  - `test_check_target_refused_means_alive` (function, line 91) `def test_check_target_refused_means_alive(monkeypatch)`
  - `test_check_target_without_target` (function, line 101) `def test_check_target_without_target()`
  - `test_probe_tcp_real_socket` (function, line 109) `def test_probe_tcp_real_socket()`
  - `test_no_preflight_hint_override` (function, line 135) `def test_no_preflight_hint_override()`
  - `test_preflight_flag_parses` (function, line 143) `def test_preflight_flag_parses()`
  - `_accept` (function, line 117) `def _accept()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py)

## tests/test_loop_progress.py
- Doc: Loop milestone panel: inferred stage states stay honest.
- Layer: testing
- Language: py
- Symbols:
  - `_overview` (function, line 20) `def _overview()`
  - `test_chain_has_fourteen_stages` (function, line 37) `def test_chain_has_fourteen_stages()`
  - `test_fresh_task_shows_first_stage_current` (function, line 43) `def test_fresh_task_shows_first_stage_current()`
  - `test_progress_advances_with_evidence` (function, line 53) `def test_progress_advances_with_evidence()`
  - `test_finished_task_all_green` (function, line 75) `def test_finished_task_all_green()`
  - `test_snapshot_counts_intent_states` (function, line 91) `def test_snapshot_counts_intent_states()`
  - `test_panel_renders_without_live` (function, line 107) `def test_panel_renders_without_live()`
  - `test_render_contains_no_markup_strings` (function, line 116) `def test_render_contains_no_markup_strings()`
  - `test_line_mode_prints_only_on_stage_change` (function, line 132) `def test_line_mode_prints_only_on_stage_change(capsys)`
  - `test_sanitize_line_strips_ansi_and_cr` (function, line 154) `def test_sanitize_line_strips_ansi_and_cr()`
  - `test_sanitize_line_keeps_ansi_when_asked` (function, line 162) `def test_sanitize_line_keeps_ansi_when_asked()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_progress.py)

## tests/test_loop_scan_banner_guard.py
- Doc: The scanner-banner guard: a scan that echoes a backdoor's shell prompt in its fingerprint must...
- Layer: testing
- Language: py
- Symbols:
  - `_intent` (function, line 30) `def _intent(node_id)`
  - `_worker` (function, line 35) `def _worker(task_id)`
  - `sink_log` (function, line 43) `def sink_log()`
  - `TestScanOnlyVerb` (class, line 65) `class TestScanOnlyVerb`
  - `TestScanBannerGuard` (class, line 98) `class TestScanBannerGuard`
  - `fake_record` (function, line 50) `def fake_record()`
  - `test_scanners_are_scan_only` (method, line 66) `def test_scanners_are_scan_only(self)`
  - `test_interactive_shell_verbs_are_not_scan_only` (method, line 81) `def test_interactive_shell_verbs_are_not_scan_only(self)`
  - `test_detector_fires_on_the_nmap_banner` (method, line 99) `def test_detector_fires_on_the_nmap_banner(self)`
  - `test_scan_banner_never_publishes_a_shell` (method, line 107) `def test_scan_banner_never_publishes_a_shell(self, sink_log)`
  - `test_real_nc_shell_still_publishes` (method, line 115) `def test_real_nc_shell_still_publishes(self, sink_log)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py)

## tests/test_loop_scope_traffic_evidence.py
- Doc: Scope ownership, port-aware traffic search, role-based evidences (lazy parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_scope_covers_by_ownership_not_substring` (function, line 16) `def test_scope_covers_by_ownership_not_substring(tmp_path, monkeypatch)`
  - `test_scope_cidr_covers_url_embedded_ip` (function, line 30) `def test_scope_cidr_covers_url_embedded_ip(tmp_path, monkeypatch)`
  - `test_scope_ip_covers_any_port_url` (function, line 42) `def test_scope_ip_covers_any_port_url(tmp_path, monkeypatch)`
  - `test_worker_scope_enforcement_cidr` (function, line 55) `def test_worker_scope_enforcement_cidr(tmp_path, monkeypatch)`
  - `test_traffic_search_host_port_aware` (function, line 79) `def test_traffic_search_host_port_aware(tmp_path, monkeypatch)`
  - `test_finding_evidence_roles_notes_order` (function, line 96) `def test_finding_evidence_roles_notes_order(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_spawn_side.py
- Doc: Multi-session chat, persistent side questions, spawn inheritance (lazy 0.3.9).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_chat_sessions_stay_independent` (function, line 16) `def test_chat_sessions_stay_independent(tmp_path, monkeypatch)`
  - `test_side_questions_persist_and_recall` (function, line 37) `def test_side_questions_persist_and_recall(tmp_path, monkeypatch)`
  - `test_spawn_inherits_scope_and_findings_read_only` (function, line 54) `def test_spawn_inherits_scope_and_findings_read_only(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_store_race.py
- Doc: Store file writes stay atomic under parallel workers (race regression).
- Layer: testing
- Language: py
- Symbols:
  - `test_save_json_survives_parallel_writers` (function, line 10) `def test_save_json_survives_parallel_writers(tmp_path, monkeypatch)`
  - `writer` (function, line 18) `def writer(worker)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_supervision.py
- Doc: Supervision upgrades: repetition watchdog, stack priors, prompt masking.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `_isolate_intel` (function, line 17) `def _isolate_intel(tmp_path, monkeypatch)`
  - `_DeadPool` (class, line 26) `class _DeadPool`
  - `_kill_llm` (function, line 38) `def _kill_llm(monkeypatch)`
  - `test_repetition_watchdog_settles` (function, line 47) `def test_repetition_watchdog_settles(tmp_path, monkeypatch)`
  - `test_stack_priors_prefer_same_stack` (function, line 76) `def test_stack_priors_prefer_same_stack(tmp_path, monkeypatch)`
  - `test_prompt_context_masks_configured_only` (function, line 100) `def test_prompt_context_masks_configured_only(tmp_path, monkeypatch)`
  - `members` (method, line 29) `def members(self)`
  - `complete` (method, line 33) `def complete(self)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_orchestrator_feedback.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_target_authority.py
- Doc: Target authority: --target rebinds payload rhost and scope.
- Layer: testing
- Language: py
- Symbols:
  - `_FakeShell` (class, line 16) `class _FakeShell`
  - `test_single_target_replaces_rhost_and_scope` (function, line 31) `def test_single_target_replaces_rhost_and_scope()`
  - `test_multi_target_scope_is_every_target` (function, line 42) `def test_multi_target_scope_is_every_target()`
  - `test_dedupes_and_strips` (function, line 49) `def test_dedupes_and_strips()`
  - `test_noop_when_already_bound` (function, line 55) `def test_noop_when_already_bound()`
  - `test_enforcement_mode_untouched` (function, line 62) `def test_enforcement_mode_untouched()`
  - `test_empty_targets_is_noop` (function, line 68) `def test_empty_targets_is_noop()`
  - `test_fallback_writer_without_scope_save` (function, line 75) `def test_fallback_writer_without_scope_save(monkeypatch)`
  - `__init__` (method, line 19) `def __init__(self, params)`
  - `_scope_save` (method, line 23) `def _scope_save(self, entries, mode)`
  - `_fake_save` (function, line 78) `def _fake_save(params)`
  - `_Bare` (class, line 83) `class _Bare`
  - `__init__` (method, line 84) `def __init__(self)`
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py)

## tests/test_loop_technique_deterministic.py
- Doc: Technique intents resolve deterministically, not via the model.
- Layer: testing
- Language: py
- Symbols:
  - `test_technique_intent_classification` (function, line 16) `def test_technique_intent_classification()`
  - `test_technique_steps_are_headless` (function, line 27) `def test_technique_steps_are_headless()`
  - `worker_env` (function, line 37) `def worker_env(tmp_path, monkeypatch)`
  - `test_steps_for_resolves_technique` (function, line 63) `def test_steps_for_resolves_technique(worker_env)`
  - `test_technique_deterministic_step_when_steps_run` (function, line 71) `def test_technique_deterministic_step_when_steps_run(worker_env, monkeypatch)`
  - `test_execute_uses_model_for_nontechnique` (function, line 93) `def test_execute_uses_model_for_nontechnique(worker_env, monkeypatch)`
  - `_executor` (function, line 84) `def _executor(command)`
  - `_agentic` (function, line 100) `def _agentic()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_termination.py
- Doc: Termination mode tests: save_tokens wraps up cleanly, try_hard degrades only.
- Layer: testing
- Language: py
- Symbols:
  - `engine` (function, line 12) `def engine(tmp_path, monkeypatch)`
  - `test_save_tokens_skips_terminal_autopwn` (function, line 36) `def test_save_tokens_skips_terminal_autopwn(engine)`
  - `test_save_tokens_run_wraps_up_without_autopwn` (function, line 43) `def test_save_tokens_run_wraps_up_without_autopwn(engine, monkeypatch)`
  - `test_try_hard_continues_running` (function, line 55) `def test_try_hard_continues_running(engine, monkeypatch)`
  - `_guard` (function, line 25) `def _guard(task_id, intent_id)`
  - `_guard` (function, line 59) `def _guard(task_id, intent_id)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_loop_tokens.py
- Doc: Tests for modules.loop.tokens and the llm_pool usage sink.
- Layer: testing
- Language: py
- Symbols:
  - `ledger` (function, line 12) `def ledger(tmp_path)`
  - `test_estimate_tokens_floor` (function, line 17) `def test_estimate_tokens_floor()`
  - `test_charge_and_usage` (function, line 22) `def test_charge_and_usage(ledger)`
  - `test_charge_chars_capped` (function, line 33) `def test_charge_chars_capped(ledger)`
  - `test_reset` (function, line 40) `def test_reset(ledger)`
  - `test_policy_defaults_are_try_hard` (function, line 46) `def test_policy_defaults_are_try_hard()`
  - `test_policy_save_tokens_wraps_up` (function, line 52) `def test_policy_save_tokens_wraps_up(ledger)`
  - `test_policy_try_hard_degrades_only` (function, line 60) `def test_policy_try_hard_degrades_only(ledger)`
  - `test_policy_under_budget_continues` (function, line 68) `def test_policy_under_budget_continues(ledger)`
  - `test_policy_intent_cap_degrades_to_deterministic` (function, line 76) `def test_policy_intent_cap_degrades_to_deterministic(ledger)`
  - `test_wrapup_reserve_bounds` (function, line 85) `def test_wrapup_reserve_bounds()`
  - `test_invalid_mode_falls_back` (function, line 92) `def test_invalid_mode_falls_back()`
  - `test_usage_sink_publishes` (function, line 97) `def test_usage_sink_publishes(monkeypatch, tmp_path)`
  - `_Member` (class, line 103) `class _Member`
  - `complete` (method, line 106) `def complete(self, prompt, session_key)`
- Depends on: [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/tokens.py)

## tests/test_loop_trace.py
- Doc: Loop trace and engagement collectors tests over synthetic sessions.
- Layer: testing
- Language: py
- Symbols:
  - `fake_sessions` (function, line 21) `def fake_sessions(tmp_path, monkeypatch)`
  - `TestCollectLoopRuns` (class, line 94) `class TestCollectLoopRuns`
  - `TestRenderers` (class, line 127) `class TestRenderers`
  - `TestTrace` (class, line 157) `class TestTrace`
  - `test_summary_counts` (method, line 95) `def test_summary_counts(self, fake_sessions)`
  - `test_ok_rate` (method, line 110) `def test_ok_rate(self, fake_sessions)`
  - `test_metrics_aggregate` (method, line 115) `def test_metrics_aggregate(self, fake_sessions)`
  - `test_missing_files_yield_no_runs` (method, line 123) `def test_missing_files_yield_no_runs(self, tmp_path)`
  - `test_loops_html_tables` (method, line 128) `def test_loops_html_tables(self, fake_sessions)`
  - `test_beacons_html_rows` (method, line 133) `def test_beacons_html_rows(self, tmp_path, monkeypatch)`
  - `test_beacons_html_empty` (method, line 153) `def test_beacons_html_empty(self, tmp_path)`
  - `test_timeline_merges_kinds` (method, line 158) `def test_timeline_merges_kinds(self, fake_sessions)`
  - `test_write_trace_artifact` (method, line 166) `def test_write_trace_artifact(self, fake_sessions)`
  - `test_unknown_task_zeroed_summary` (method, line 172) `def test_unknown_task_zeroed_summary(self, fake_sessions)`
  - `test_index_lists_tasks` (method, line 176) `def test_index_lists_tasks(self, fake_sessions)`
  - `test_event_store_rows_tolerate_missing_db` (method, line 180) `def test_event_store_rows_tolerate_missing_db(self, fake_sessions)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py)

## tests/test_loop_trigger_hints.py
- Doc: BDD for the cve_hot trigger hint fingerprints.
- Layer: testing
- Language: py
- Symbols:
  - `_Graph` (class, line 31) `class _Graph`
  - `_Assets` (class, line 44) `class _Assets`
  - `trigger_env` (function, line 58) `def trigger_env(tmp_path, monkeypatch)`
  - `test_cve_hot_hint_proposed_once_per_signature` (function, line 79) `def test_cve_hot_hint_proposed_once_per_signature(trigger_env)`
  - `test_changed_banner_refires_the_hint` (function, line 91) `def test_changed_banner_refires_the_hint(tmp_path, monkeypatch)`
  - `test_hint_fingerprint_normalizes_product_and_version` (function, line 116) `def test_hint_fingerprint_normalizes_product_and_version()`
  - `test_prune_drops_expired_fingerprints` (function, line 126) `def test_prune_drops_expired_fingerprints()`
  - `test_hint_ttl_expires_and_refires` (function, line 135) `def test_hint_ttl_expires_and_refires(tmp_path, monkeypatch)`
  - `test_hint_store_written_under_loop_stores` (function, line 153) `def test_hint_store_written_under_loop_stores(tmp_path, monkeypatch)`
  - `__init__` (method, line 34) `def __init__(self)`
  - `add_node` (method, line 37) `def add_node(self, kind, text, state, priority, meta)`
  - `list` (method, line 40) `def list(self)`
  - `__init__` (method, line 47) `def __init__(self, value)`
  - `list` (method, line 51) `def list(self, kind)`
  - `fake_hot_matches` (function, line 66) `def fake_hot_matches(services, allow_network)`
  - `fake_hot_matches` (function, line 100) `def fake_hot_matches(services, allow_network)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_triggers.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)

## tests/test_loop_verb_capabilities.py
- Doc: Verb capability metadata downgrades privileged verbs unattended (bug 2.5).  lazynmap needs root...
- Layer: testing
- Language: py
- Symbols:
  - `test_requires_privilege_flags_only_privileged_verbs` (function, line 18) `def test_requires_privilege_flags_only_privileged_verbs()`
  - `test_capability_of_returns_record_or_empty` (function, line 27) `def test_capability_of_returns_record_or_empty()`
  - `test_downgrade_rewrites_lazynmap_to_unprivileged_scan` (function, line 37) `def test_downgrade_rewrites_lazynmap_to_unprivileged_scan()`
  - `test_downgrade_leaves_non_privileged_commands_untouched` (function, line 47) `def test_downgrade_leaves_non_privileged_commands_untouched()`
  - `test_worker_downgrade_depends_on_sudo_availability` (function, line 52) `def test_worker_downgrade_depends_on_sudo_availability(monkeypatch)`
  - `test_guard_step_wires_the_capability_downgrade` (function, line 68) `def test_guard_step_wires_the_capability_downgrade()`
  - `test_prompts_no_longer_hard_prefer_lazynmap` (function, line 74) `def test_prompts_no_longer_hard_prefer_lazynmap()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/verb_capabilities.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## tests/test_loop_worker_traces.py
- Doc: Worker cross-work trace tools (lazy 0.3.10 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `_seed_two_works` (function, line 16) `def _seed_two_works(engine, task_id)`
  - `test_search_all_spans_works_without_intent` (function, line 28) `def test_search_all_spans_works_without_intent(tmp_path, monkeypatch)`
  - `test_trace_steps_and_single_step` (function, line 41) `def test_trace_steps_and_single_step(tmp_path, monkeypatch)`
  - `test_worker_lane_binds_node_detail` (function, line 58) `def test_worker_lane_binds_node_detail(tmp_path, monkeypatch)`
  - `test_add_hint_emits_explicit_planner_trigger` (function, line 66) `def test_add_hint_emits_explicit_planner_trigger(tmp_path, monkeypatch)`
  - `test_worker_bash_unbound_blocks_without_execution` (function, line 82) `def test_worker_bash_unbound_blocks_without_execution(tmp_path, monkeypatch)`
  - `test_planner_intent_unbound_emits_nothing` (function, line 108) `def test_planner_intent_unbound_emits_nothing(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## tests/test_marketplace_config.py
- Doc: Marketplace registry and settings: formats, toggles, CRUD.
- Layer: testing
- Language: py
- Symbols:
  - `_registry` (function, line 12) `def _registry(tmp_path, monkeypatch)`
  - `test_tool_rows_use_json_and_active_key` (function, line 33) `def test_tool_rows_use_json_and_active_key(tmp_path, monkeypatch)`
  - `test_plugin_rows_skip_lua_and_templates` (function, line 61) `def test_plugin_rows_skip_lua_and_templates(tmp_path, monkeypatch)`
  - `test_read_only_tabs_never_toggle_or_delete` (function, line 76) `def test_read_only_tabs_never_toggle_or_delete(tmp_path, monkeypatch)`
  - `test_create_and_delete_across_tabs` (function, line 89) `def test_create_and_delete_across_tabs(tmp_path, monkeypatch)`
  - `test_settings_toggle_tracks_only_success` (function, line 105) `def test_settings_toggle_tracks_only_success(tmp_path, monkeypatch)`
  - `test_marketplace_app_filters_rows` (function, line 118) `def test_marketplace_app_filters_rows(tmp_path, monkeypatch)`
  - `test_filter_input_keeps_printable_keys` (function, line 145) `def test_filter_input_keeps_printable_keys(tmp_path, monkeypatch)`
  - `_drive` (function, line 128) `def _drive()`
  - `_drive` (function, line 151) `def _drive()`
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/__init__.py)

## tests/test_masquerade_profiles.py
- Doc: Tests for the masquerade profile catalogue and the C2 wiring surfaces.
- Layer: testing
- Language: py
- Symbols:
  - `_cert_paths` (function, line 32) `def _cert_paths()`
  - `ResolveProfileSpec` (class, line 37) `class ResolveProfileSpec(TestCase)`
  - `ShapeHeadersSpec` (class, line 47) `class ShapeHeadersSpec(TestCase)`
  - `RenderRawResponseSpec` (class, line 91) `class RenderRawResponseSpec(TestCase)`
  - `DateAndTlsSpec` (class, line 122) `class DateAndTlsSpec(TestCase)`
  - `ProfileRealismSpec` (class, line 144) `class ProfileRealismSpec(TestCase)`
  - `ContentTypeDedupSpec` (class, line 194) `class ContentTypeDedupSpec(TestCase)`
  - `OrchestratorConfigSpec` (class, line 218) `class OrchestratorConfigSpec(TestCase)`
  - `FlaskHookSpec` (class, line 292) `class FlaskHookSpec(TestCase)`
  - `ListenerOptionsSpec` (class, line 339) `class ListenerOptionsSpec(TestCase)`
  - `test_known_profiles_resolve` (method, line 38) `def test_known_profiles_resolve(self)`
  - `test_unknown_name_falls_back_to_default` (method, line 42) `def test_unknown_name_falls_back_to_default(self)`
  - `test_identifying_headers_replaced` (method, line 48) `def test_identifying_headers_replaced(self)`
  - `test_iis_extra_headers_present_in_order` (method, line 65) `def test_iis_extra_headers_present_in_order(self)`
  - `test_keep_handled_injects_server` (method, line 74) `def test_keep_handled_injects_server(self)`
  - `test_generic_profile_suppresses_identifiers` (method, line 79) `def test_generic_profile_suppresses_identifiers(self)`
  - `test_tomcat_wire_fingerprint` (method, line 92) `def test_tomcat_wire_fingerprint(self)`
  - `test_generic_profile_has_no_server_line` (method, line 105) `def test_generic_profile_has_no_server_line(self)`
  - `test_error_body_fallback_is_generic` (method, line 110) `def test_error_body_fallback_is_generic(self)`
  - `test_content_length_matches_body` (method, line 115) `def test_content_length_matches_body(self)`
  - `test_http_date_is_locale_safe` (method, line 123) `def test_http_date_is_locale_safe(self)`
  - `test_cipher_helpers` (method, line 131) `def test_cipher_helpers(self)`
  - `test_profile_summary_is_json_safe` (method, line 137) `def test_profile_summary_is_json_safe(self)`
  - `test_every_profile_cipher_string_is_accepted` (method, line 145) `def test_every_profile_cipher_string_is_accepted(self)`
  - `test_old_stacks_never_negotiate_tls13` (method, line 161) `def test_old_stacks_never_negotiate_tls13(self)`
  - `test_tomcat9_servlet_version_matches_name` (method, line 173) `def test_tomcat9_servlet_version_matches_name(self)`
  - `test_no_profile_advertises_unsupported_alpn` (method, line 177) `def test_no_profile_advertises_unsupported_alpn(self)`
  - `test_no_legacy_des_cipher_survives` (method, line 189) `def test_no_legacy_des_cipher_survives(self)`
  - `test_explicit_content_type_replaces_profile_default` (method, line 195) `def test_explicit_content_type_replaces_profile_default(self)`
  - `test_head_only_omits_body_keeps_length` (method, line 209) `def test_head_only_omits_body_keeps_length(self)`
  - `test_defaults` (method, line 219) `def test_defaults(self)`
  - `test_payload_profile_wins` (method, line 230) `def test_payload_profile_wins(self)`
  - `test_unknown_payload_profile_falls_back` (method, line 240) `def test_unknown_payload_profile_falls_back(self)`
  - `test_proxy_backends_normalized` (method, line 253) `def test_proxy_backends_normalized(self)`
  - `test_validate_accepts_new_sections` (method, line 276) `def test_validate_accepts_new_sections(self)`
  - `_app` (method, line 293) `def _app(self)`
  - `test_hook_is_idempotent` (method, line 305) `def test_hook_is_idempotent(self)`
  - `test_response_headers_shaped` (method, line 314) `def test_response_headers_shaped(self)`
  - `test_werkzeug_default_error_bodies_replaced` (method, line 323) `def test_werkzeug_default_error_bodies_replaced(self)`
  - `test_json_api_bodies_untouched` (method, line 331) `def test_json_api_bodies_untouched(self)`
  - `test_disabled_yields_empty_options` (method, line 340) `def test_disabled_yields_empty_options(self)`
  - `test_enabled_yields_handler_and_tls_context` (method, line 346) `def test_enabled_yields_handler_and_tls_context(self)`
  - `test_tls_context_shape` (method, line 362) `def test_tls_context_shape(self)`
  - `_ok` (function, line 299) `def _ok()`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/masquerade_profiles.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/__init__.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/masquerade.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py)

## tests/test_masquerade_proxy.py
- Doc: Tests for the machine-wide masquerade proxy.
- Layer: testing
- Language: py
- Symbols:
  - `_free_port` (function, line 27) `def _free_port()`
  - `_EchoBackend` (class, line 37) `class _EchoBackend(Thread)`
  - `AllowedPeersSpec` (class, line 81) `class AllowedPeersSpec(TestCase)`
  - `MasqueradeProxySpec` (class, line 110) `class MasqueradeProxySpec(TestCase)`
  - `TlsHandshakeSpec` (class, line 193) `class TlsHandshakeSpec(TestCase)`
  - `DeceptionWiringSpec` (class, line 298) `class DeceptionWiringSpec(TestCase)`
  - `__init__` (method, line 38) `def __init__(self)`
  - `run` (method, line 45) `def run(self)`
  - `stop` (method, line 73) `def stop(self)`
  - `test_loopback_and_lhost_always_allowed` (method, line 82) `def test_loopback_and_lhost_always_allowed(self)`
  - `test_configured_entries_and_malformed_dropped` (method, line 87) `def test_configured_entries_and_malformed_dropped(self)`
  - `test_ipv4_mapped_ipv6_normalizes` (method, line 93) `def test_ipv4_mapped_ipv6_normalizes(self)`
  - `test_cidr_allowlist_matches` (method, line 101) `def test_cidr_allowlist_matches(self)`
  - `setUp` (method, line 111) `def setUp(self)`
  - `tearDown` (method, line 115) `def tearDown(self)`
  - `_start` (method, line 118) `def _start(self, ports, backends, timeout)`
  - `test_http_probe_gets_fake_stack_response` (method, line 132) `def test_http_probe_gets_fake_stack_response(self)`
  - `test_non_http_probe_gets_nothing` (method, line 146) `def test_non_http_probe_gets_nothing(self)`
  - `test_operator_splices_to_backend` (method, line 158) `def test_operator_splices_to_backend(self)`
  - `test_stop_closes_listeners` (method, line 176) `def test_stop_closes_listeners(self)`
  - `test_disabled_config_reports_inactive` (method, line 188) `def test_disabled_config_reports_inactive(self)`
  - `setUp` (method, line 194) `def setUp(self)`
  - `tearDown` (method, line 206) `def tearDown(self)`
  - `_generate_ephemeral_cert` (method, line 212) `def _generate_ephemeral_cert(self)`
  - `_start_tls` (method, line 244) `def _start_tls(self, port)`
  - `test_tls_port_handshakes_and_serves_fake_stack` (method, line 261) `def test_tls_port_handshakes_and_serves_fake_stack(self)`
  - `test_negotiated_cipher_matches_the_fake_stack` (method, line 283) `def test_negotiated_cipher_matches_the_fake_stack(self)`
  - `setUp` (method, line 299) `def setUp(self)`
  - `tearDown` (method, line 311) `def tearDown(self)`
  - `_start` (method, line 318) `def _start(self, ports)`
  - `_read_rows` (method, line 328) `def _read_rows(self, name)`
  - `_wait_rows` (method, line 346) `def _wait_rows(self, name, predicate, timeout)`
  - `_alerts` (method, line 369) `def _alerts(self)`
  - `_hits` (method, line 372) `def _hits(self)`
  - `test_decoy_api_hit_alerts_and_logs` (method, line 375) `def test_decoy_api_hit_alerts_and_logs(self)`
  - `test_maze_crawl_alerts` (method, line 393) `def test_maze_crawl_alerts(self)`
  - `test_plain_404_hit_alerts_as_decoy` (method, line 406) `def test_plain_404_hit_alerts_as_decoy(self)`
  - `test_garbage_probe_alerts_and_logs` (method, line 416) `def test_garbage_probe_alerts_and_logs(self)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/masquerade_proxy.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py)

## tests/test_mcp_auto_loop_wrapper.py
- Doc: MCP auto_loop wrapper contract: one runner, no dual engines.
- Layer: testing
- Language: py
- Symbols:
  - `_patched` (function, line 15) `def _patched(monkeypatch, tmp_path)`
  - `test_fast_path_routes_through_the_shared_runner` (function, line 59) `def test_fast_path_routes_through_the_shared_runner(monkeypatch, tmp_path)`
  - `test_legacy_flag_annotates_but_routes_shared` (function, line 76) `def test_legacy_flag_annotates_but_routes_shared(monkeypatch, tmp_path)`
  - `test_runner_failure_surfaces` (function, line 86) `def test_runner_failure_surfaces(monkeypatch, tmp_path)`
  - `test_refused_run_reports_the_reason` (function, line 96) `def test_refused_run_reports_the_reason(monkeypatch, tmp_path)`
  - `test_preflight_failed_summary_still_renders_the_task` (function, line 107) `def test_preflight_failed_summary_still_renders_the_task(monkeypatch, tmp_path)`
  - `test_schema_matches_the_shared_flags` (function, line 128) `def test_schema_matches_the_shared_flags()`
  - `test_loop_line_translation` (function, line 138) `def test_loop_line_translation()`
  - `_text` (function, line 155) `def _text(response)`
  - `loop_join` (function, line 170) `def loop_join(coro)`
  - `_fake_run` (function, line 46) `def _fake_run(shell, params, line, verb)`
  - `_boom` (function, line 33) `def _boom(shell, params, line, verb)`
  - `_refuse` (function, line 40) `def _refuse(shell, params, line, verb)`
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py), [`skills/mcp_tools/auto_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/auto_loop.py)

## tests/test_mcp_dispatch.py
- Doc: call_tool dispatches through the handler registry.
- Layer: testing
- Language: py
- Symbols:
  - `_package_names` (function, line 27) `def _package_names()`
  - `_registered` (function, line 31) `def _registered()`
  - `_fallback_branches` (function, line 48) `def _fallback_branches()`
  - `TestRegistryDispatch` (class, line 57) `class TestRegistryDispatch`
  - `test_set_config_refuses_null_values` (function, line 75) `def test_set_config_refuses_null_values()`
  - `test_new_chain_shell_tools_have_defs_and_handlers` (function, line 95) `def test_new_chain_shell_tools_have_defs_and_handlers()`
  - `test_opencode_bridge_curates_loop_and_chain` (function, line 102) `def test_opencode_bridge_curates_loop_and_chain()`
  - `test_mcp_never_offers_interactive_repl` (function, line 115) `def test_mcp_never_offers_interactive_repl()`
  - `test_no_dead_duplicate_branches` (method, line 58) `def test_no_dead_duplicate_branches(self)`
  - `test_migrated_handlers_registered` (method, line 62) `def test_migrated_handlers_registered(self)`
  - `test_migrated_handlers_absent_from_fallback` (method, line 67) `def test_migrated_handlers_absent_from_fallback(self)`


Next: [KB_tests_p22.md](Agent-KB_tests_p22)
