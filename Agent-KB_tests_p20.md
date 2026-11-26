# Subsystem: tests (page 20 of 29)
Previous: [KB_tests_p19.md](Agent-KB_tests_p19)

## tests/test_loop_multi_target.py
- Doc: Multi-target loop entry: scope-file parsing, validation and caps.
- Layer: testing
- Language: py
- Symbols:
  - `test_parse_loop_line_accepts_targets_file` (function, line 10) `def test_parse_loop_line_accepts_targets_file(tmp_path)`
  - `test_parse_loop_line_defaults_without_file` (function, line 20) `def test_parse_loop_line_defaults_without_file()`
  - `test_load_targets_file_skips_comments_and_invalid` (function, line 27) `def test_load_targets_file_skips_comments_and_invalid(tmp_path)`
  - `test_load_targets_file_caps_batch` (function, line 38) `def test_load_targets_file_caps_batch(tmp_path)`
  - `test_load_targets_file_missing_raises` (function, line 46) `def test_load_targets_file_missing_raises(tmp_path)`
  - `test_load_targets_file_empty_raises` (function, line 52) `def test_load_targets_file_empty_raises(tmp_path)`
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py)

## tests/test_loop_network_scope.py
- Doc: Network scope contracts: a CIDR sweep needs whole-block authorization.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 10) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_network_in_scope_requires_covering_cidr` (function, line 20) `def test_network_in_scope_requires_covering_cidr()`
  - `test_network_denied_uses_overlap` (function, line 30) `def test_network_denied_uses_overlap()`
  - `test_network_verdict_lab_and_public` (function, line 37) `def test_network_verdict_lab_and_public()`
  - `test_network_verdict_denylist_overlap` (function, line 46) `def test_network_verdict_denylist_overlap()`
  - `test_network_verdict_allowlist_must_cover` (function, line 53) `def test_network_verdict_allowlist_must_cover()`
  - `test_scope_allows_network_uses_task_scope` (function, line 63) `def test_scope_allows_network_uses_task_scope(tmp_path, monkeypatch)`
  - `test_scope_allows_network_lab_default` (function, line 75) `def test_scope_allows_network_lab_default(tmp_path, monkeypatch)`
  - `test_worker_command_in_scope_checks_cidr` (function, line 86) `def test_worker_command_in_scope_checks_cidr(tmp_path, monkeypatch)`
  - `test_worker_command_in_scope_without_hosts` (function, line 109) `def test_worker_command_in_scope_without_hosts(tmp_path, monkeypatch)`
- Depends on: [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/scope_guard.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## tests/test_loop_nmap_guard.py
- Doc: Loop guardrails: command repair and bounded scanning retests.
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 8) `def _sandbox(tmp_path, monkeypatch)`
  - `test_repair_rejects_target_in_port_slot` (function, line 13) `def test_repair_rejects_target_in_port_slot()`
  - `test_repair_strips_binary_path_for_shell_verb` (function, line 20) `def test_repair_strips_binary_path_for_shell_verb()`
  - `test_repair_keeps_valid_port_specs` (function, line 27) `def test_repair_keeps_valid_port_specs()`
  - `test_repair_appends_missing_target` (function, line 35) `def test_repair_appends_missing_target()`
  - `test_repair_drops_port_flag_without_value` (function, line 41) `def test_repair_drops_port_flag_without_value()`
  - `test_stall_thresholds_follow_command_timeout` (function, line 48) `def test_stall_thresholds_follow_command_timeout()`
  - `test_scan_commands_are_not_replayed` (function, line 58) `def test_scan_commands_are_not_replayed(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py)

## tests/test_loop_objective_wiring.py
- Doc: Loop wiring fidelity: objective queue and Hermes draft consumption.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 14) `def _patched_engine(tmp_path, monkeypatch)`
  - `_point_objectives` (function, line 25) `def _point_objectives(tmp_path, monkeypatch)`
  - `_write_objective` (function, line 37) `def _write_objective(path, objective_id, text, status, priority, target)`
  - `_statuses` (function, line 51) `def _statuses(path)`
  - `test_pending_objectives_filters_by_target_and_priority` (function, line 61) `def test_pending_objectives_filters_by_target_and_priority(tmp_path, monkeypatch)`
  - `test_planner_emits_and_claims_injected_objective` (function, line 77) `def test_planner_emits_and_claims_injected_objective(tmp_path, monkeypatch)`
  - `test_settle_marks_done_when_intent_done` (function, line 95) `def test_settle_marks_done_when_intent_done(tmp_path, monkeypatch)`
  - `test_settle_requeues_when_intent_unfinished` (function, line 112) `def test_settle_requeues_when_intent_unfinished(tmp_path, monkeypatch)`
  - `test_drain_drafts_imports_pending_draft_as_task` (function, line 128) `def test_drain_drafts_imports_pending_draft_as_task(tmp_path, monkeypatch)`
  - `test_drain_drafts_is_idempotent` (function, line 155) `def test_drain_drafts_is_idempotent(tmp_path, monkeypatch)`
  - `test_daemon_drain_drafts_helper_is_safe_without_engine` (function, line 174) `def test_daemon_drain_drafts_helper_is_safe_without_engine()`
  - `test_daemon_drain_drafts_imports_pending_draft` (function, line 181) `def test_daemon_drain_drafts_imports_pending_draft(tmp_path, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_drafts.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_drafts.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/autonomous_daemon.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_guardrails.py)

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
- Depends on: [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/planner_bridge.py)

## tests/test_loop_post_signal.py
- Doc: Post-tool signal is observational, not enforcement (bug 2.3).
- Layer: testing
- Language: py
- Symbols:
  - `test_classify_ignores_benign_timeout_echo` (function, line 19) `def test_classify_ignores_benign_timeout_echo()`
  - `test_classify_still_flags_real_block_and_error` (function, line 30) `def test_classify_still_flags_real_block_and_error()`
  - `test_guard_step_uses_calibrated_classifier_and_post_signal` (function, line 37) `def test_guard_step_uses_calibrated_classifier_and_post_signal()`
  - `test_post_signal_block_does_not_short_circuit_return` (function, line 46) `def test_post_signal_block_does_not_short_circuit_return()`
- Depends on: [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intercept.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_attribution.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/console.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_progress.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/atomic_exploit_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_bus.py)

## tests/test_loop_scope_traffic_evidence.py
- Doc: Scope ownership, port-aware traffic search, role-based evidences (lazy parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_scope_covers_by_ownership_not_substring` (function, line 15) `def test_scope_covers_by_ownership_not_substring(tmp_path, monkeypatch)`
  - `test_scope_cidr_covers_url_embedded_ip` (function, line 29) `def test_scope_cidr_covers_url_embedded_ip(tmp_path, monkeypatch)`
  - `test_scope_ip_covers_any_port_url` (function, line 41) `def test_scope_ip_covers_any_port_url(tmp_path, monkeypatch)`
  - `test_worker_scope_enforcement_cidr` (function, line 54) `def test_worker_scope_enforcement_cidr(tmp_path, monkeypatch)`
  - `test_traffic_search_host_port_aware` (function, line 78) `def test_traffic_search_host_port_aware(tmp_path, monkeypatch)`
  - `test_finding_evidence_roles_notes_order` (function, line 95) `def test_finding_evidence_roles_notes_order(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## tests/test_loop_spawn_side.py
- Doc: Multi-session chat, persistent side questions, spawn inheritance (lazy 0.3.9).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_chat_sessions_stay_independent` (function, line 15) `def test_chat_sessions_stay_independent(tmp_path, monkeypatch)`
  - `test_side_questions_persist_and_recall` (function, line 36) `def test_side_questions_persist_and_recall(tmp_path, monkeypatch)`
  - `test_spawn_inherits_scope_and_findings_read_only` (function, line 53) `def test_spawn_inherits_scope_and_findings_read_only(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## tests/test_loop_store_race.py
- Doc: Store file writes stay atomic under parallel workers (race regression).
- Layer: testing
- Language: py
- Symbols:
  - `test_save_json_survives_parallel_writers` (function, line 8) `def test_save_json_survives_parallel_writers(tmp_path, monkeypatch)`
  - `writer` (function, line 16) `def writer(worker)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## tests/test_loop_supervision.py
- Doc: Supervision upgrades: repetition watchdog, stack priors, prompt masking.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `_isolate_intel` (function, line 16) `def _isolate_intel(tmp_path, monkeypatch)`
  - `_DeadPool` (class, line 25) `class _DeadPool`
  - `_kill_llm` (function, line 37) `def _kill_llm(monkeypatch)`
  - `test_repetition_watchdog_settles` (function, line 46) `def test_repetition_watchdog_settles(tmp_path, monkeypatch)`
  - `test_stack_priors_prefer_same_stack` (function, line 75) `def test_stack_priors_prefer_same_stack(tmp_path, monkeypatch)`
  - `test_prompt_context_masks_configured_only` (function, line 99) `def test_prompt_context_masks_configured_only(tmp_path, monkeypatch)`
  - `members` (method, line 28) `def members(self)`
  - `complete` (method, line 32) `def complete(self)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_orchestrator_feedback.py)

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
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py)

## tests/test_loop_technique_deterministic.py
- Doc: Technique intents resolve deterministically, not via the model.
- Layer: testing
- Language: py
- Symbols:
  - `test_technique_intent_classification` (function, line 14) `def test_technique_intent_classification()`
  - `test_technique_steps_are_headless` (function, line 25) `def test_technique_steps_are_headless()`
  - `worker_env` (function, line 35) `def worker_env(tmp_path, monkeypatch)`
  - `test_steps_for_resolves_technique` (function, line 61) `def test_steps_for_resolves_technique(worker_env)`
  - `test_technique_deterministic_step_when_steps_run` (function, line 69) `def test_technique_deterministic_step_when_steps_run(worker_env, monkeypatch)`
  - `test_execute_uses_model_for_nontechnique` (function, line 91) `def test_execute_uses_model_for_nontechnique(worker_env, monkeypatch)`
  - `_executor` (function, line 82) `def _executor(command)`
  - `_agentic` (function, line 98) `def _agentic()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## tests/test_loop_termination.py
- Doc: Termination mode tests: save_tokens wraps up cleanly, try_hard degrades only.
- Layer: testing
- Language: py
- Symbols:
  - `engine` (function, line 11) `def engine(tmp_path, monkeypatch)`
  - `test_save_tokens_skips_terminal_autopwn` (function, line 35) `def test_save_tokens_skips_terminal_autopwn(engine)`
  - `test_save_tokens_run_wraps_up_without_autopwn` (function, line 42) `def test_save_tokens_run_wraps_up_without_autopwn(engine, monkeypatch)`
  - `test_try_hard_continues_running` (function, line 54) `def test_try_hard_continues_running(engine, monkeypatch)`
  - `_guard` (function, line 24) `def _guard(task_id, intent_id)`
  - `_guard` (function, line 58) `def _guard(task_id, intent_id)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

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
- Depends on: [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/tokens.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py)

## tests/test_loop_trigger_hints.py
- Doc: BDD for the cve_hot trigger hint fingerprints.
- Layer: testing
- Language: py
- Symbols:
  - `_Graph` (class, line 29) `class _Graph`
  - `_Assets` (class, line 42) `class _Assets`
  - `trigger_env` (function, line 56) `def trigger_env(tmp_path, monkeypatch)`
  - `test_cve_hot_hint_proposed_once_per_signature` (function, line 78) `def test_cve_hot_hint_proposed_once_per_signature(trigger_env)`
  - `test_changed_banner_refires_the_hint` (function, line 90) `def test_changed_banner_refires_the_hint(tmp_path, monkeypatch)`
  - `test_hint_fingerprint_normalizes_product_and_version` (function, line 116) `def test_hint_fingerprint_normalizes_product_and_version()`
  - `test_prune_drops_expired_fingerprints` (function, line 126) `def test_prune_drops_expired_fingerprints()`
  - `test_hint_ttl_expires_and_refires` (function, line 135) `def test_hint_ttl_expires_and_refires(tmp_path, monkeypatch)`
  - `test_hint_store_written_under_loop_stores` (function, line 154) `def test_hint_store_written_under_loop_stores(tmp_path, monkeypatch)`
  - `__init__` (method, line 32) `def __init__(self)`
  - `add_node` (method, line 35) `def add_node(self, kind, text, state, priority, meta)`
  - `list` (method, line 38) `def list(self)`
  - `__init__` (method, line 45) `def __init__(self, value)`
  - `list` (method, line 49) `def list(self, kind)`
  - `fake_hot_matches` (function, line 65) `def fake_hot_matches(services, allow_network)`
  - `fake_hot_matches` (function, line 100) `def fake_hot_matches(services, allow_network)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_triggers.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_agentic.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/verb_capabilities.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py)

## tests/test_loop_worker_traces.py
- Doc: Worker cross-work trace tools (lazy 0.3.10 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `_seed_two_works` (function, line 15) `def _seed_two_works(engine, task_id)`
  - `test_search_all_spans_works_without_intent` (function, line 27) `def test_search_all_spans_works_without_intent(tmp_path, monkeypatch)`
  - `test_trace_steps_and_single_step` (function, line 40) `def test_trace_steps_and_single_step(tmp_path, monkeypatch)`
  - `test_worker_lane_binds_node_detail` (function, line 57) `def test_worker_lane_binds_node_detail(tmp_path, monkeypatch)`
  - `test_add_hint_emits_explicit_planner_trigger` (function, line 65) `def test_add_hint_emits_explicit_planner_trigger(tmp_path, monkeypatch)`
  - `test_worker_bash_unbound_blocks_without_execution` (function, line 81) `def test_worker_bash_unbound_blocks_without_execution(tmp_path, monkeypatch)`
  - `test_planner_intent_unbound_emits_nothing` (function, line 107) `def test_planner_intent_unbound_emits_nothing(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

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
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/__init__.py)

## tests/test_mcp_auto_loop_wrapper.py
- Doc: MCP auto_loop wrapper contract: one runner, no dual engines.
- Layer: testing
- Language: py
- Symbols:
  - `_patched` (function, line 13) `def _patched(monkeypatch, tmp_path)`
  - `test_fast_path_routes_through_the_shared_runner` (function, line 58) `def test_fast_path_routes_through_the_shared_runner(monkeypatch, tmp_path)`
  - `test_legacy_flag_annotates_but_routes_shared` (function, line 75) `def test_legacy_flag_annotates_but_routes_shared(monkeypatch, tmp_path)`
  - `test_runner_failure_surfaces` (function, line 85) `def test_runner_failure_surfaces(monkeypatch, tmp_path)`
  - `test_refused_run_reports_the_reason` (function, line 95) `def test_refused_run_reports_the_reason(monkeypatch, tmp_path)`
  - `test_preflight_failed_summary_still_renders_the_task` (function, line 106) `def test_preflight_failed_summary_still_renders_the_task(monkeypatch, tmp_path)`
  - `test_schema_matches_the_shared_flags` (function, line 127) `def test_schema_matches_the_shared_flags()`
  - `test_loop_line_translation` (function, line 137) `def test_loop_line_translation()`
  - `_text` (function, line 154) `def _text(response)`
  - `loop_join` (function, line 169) `def loop_join(coro)`
  - `_fake_run` (function, line 45) `def _fake_run(shell, params, line, verb)`
  - `_boom` (function, line 32) `def _boom(shell, params, line, verb)`
  - `_refuse` (function, line 39) `def _refuse(shell, params, line, verb)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_mcp.py), [`skills/mcp_tools/auto_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/auto_loop.py)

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

## tests/test_mcp_improvements.py
- Doc: Tests for the high/medium/low impact MCP improvements.
- Layer: testing
- Language: py
- Symbols:
  - `test_is_likely_credential_classifies` (function, line 74) `def test_is_likely_credential_classifies(value, expect_real, expect_reason)`
  - `test_is_likely_credential_handles_non_string` (function, line 84) `def test_is_likely_credential_handles_non_string()`
  - `test_parse_task_value_complete` (function, line 92) `def test_parse_task_value_complete()`
  - `test_parse_task_value_truncated` (function, line 103) `def test_parse_task_value_truncated()`
  - `test_parse_task_value_no_payload` (function, line 110) `def test_parse_task_value_no_payload()`
  - `test_audit_tasks_drops_timestamps_and_urls` (function, line 117) `def test_audit_tasks_drops_timestamps_and_urls()`
  - `test_audit_tasks_respects_min_confidence` (function, line 141) `def test_audit_tasks_respects_min_confidence()`
  - `test_evidence_freshness_missing` (function, line 154) `def test_evidence_freshness_missing(tmp_path)`
  - `test_evidence_freshness_fresh` (function, line 160) `def test_evidence_freshness_fresh(tmp_path)`
  - `test_evidence_freshness_stale` (function, line 170) `def test_evidence_freshness_stale(tmp_path)`
  - `_seed_sessions` (function, line 182) `def _seed_sessions(tmp_path)`
  - `test_build_target_context_filters_by_port` (function, line 195) `def test_build_target_context_filters_by_port(tmp_path)`
  - `test_build_target_context_no_port_returns_all` (function, line 218) `def test_build_target_context_no_port_returns_all(tmp_path)`
  - `test_evidence_grep_finds_in_loot_scope` (function, line 227) `def test_evidence_grep_finds_in_loot_scope(tmp_path)`
  - `test_evidence_grep_invalid_regex` (function, line 237) `def test_evidence_grep_invalid_regex(tmp_path)`
  - `test_evidence_grep_truncates` (function, line 244) `def test_evidence_grep_truncates(tmp_path)`
  - `test_preflight_detects_duplicate` (function, line 256) `def test_preflight_detects_duplicate(tmp_path)`
  - `test_preflight_flags_missing_payload_keys` (function, line 270) `def test_preflight_flags_missing_payload_keys(tmp_path)`
  - `test_preflight_os_mismatch` (function, line 281) `def test_preflight_os_mismatch(tmp_path)`
  - `test_jobstore_runs_command_and_reports_done` (function, line 297) `def test_jobstore_runs_command_and_reports_done()`
  - `test_jobstore_captures_failure` (function, line 317) `def test_jobstore_captures_failure()`
  - `test_jobstore_unknown_id` (function, line 335) `def test_jobstore_unknown_id()`
  - `test_jobstore_list_orders_newest_first` (function, line 340) `def test_jobstore_list_orders_newest_first()`
  - `test_diff_first_run_reports_first_run` (function, line 353) `def test_diff_first_run_reports_first_run(tmp_path)`
  - `test_diff_picks_up_changes` (function, line 360) `def test_diff_picks_up_changes(tmp_path)`
  - `test_confirmation_required_for_destructive_command` (function, line 380) `def test_confirmation_required_for_destructive_command()`
  - `test_confirmation_skipped_for_benign` (function, line 385) `def test_confirmation_skipped_for_benign()`
  - `test_confirmation_required_for_destructive_tools` (function, line 389) `def test_confirmation_required_for_destructive_tools()`
  - `_fresh_mcp_module` (function, line 397) `def _fresh_mcp_module(tmp_path)`
  - `test_handler_target_context_via_helper` (function, line 414) `def test_handler_target_context_via_helper(tmp_path)`
  - `test_handler_tasks_cleanup_dry_run` (function, line 421) `def test_handler_tasks_cleanup_dry_run(tmp_path)`
  - `test_evidence_grep_handler_ignores_binaries` (function, line 436) `def test_evidence_grep_handler_ignores_binaries(tmp_path)`
  - `runner` (function, line 300) `def runner(cmd, timeout)`
  - `runner` (function, line 320) `def runner(cmd, timeout)`
- Depends on: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_mcp.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_mcp_helpers.py)

## tests/test_mcp_lazy.py
- Doc: Contract for the unified MCP lazy-import helper.
- Layer: testing
- Language: py
- Symbols:
  - `TestEnsureOptional` (class, line 42) `class TestEnsureOptional`
  - `TestWrappersDelegate` (class, line 86) `class TestWrappersDelegate`
  - `test_success_binds_and_caches` (method, line 43) `def test_success_binds_and_caches(self)`
  - `test_cached_value_returned_untouched` (method, line 58) `def test_cached_value_returned_untouched(self)`
  - `test_exception_fails_closed` (method, line 66) `def test_exception_fails_closed(self)`
  - `test_false_loader_with_fallback` (method, line 75) `def test_false_loader_with_fallback(self)`
  - `test_all_wrappers_delegate_to_helper` (method, line 87) `def test_all_wrappers_delegate_to_helper(self)`
  - `loader` (function, line 47) `def loader(ns)`
  - `loader` (function, line 61) `def loader(ns)`
  - `loader` (function, line 69) `def loader(ns)`
  - `loader` (function, line 78) `def loader(ns)`
- Depends on: [`skills/mcp_lazy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_lazy.py)

## tests/test_mcp_meta_tools.py
- Doc: MCP progressive disclosure meta-tools tests.
- Layer: testing
- Language: py
- Symbols:
  - `_load_runtime` (function, line 16) `def _load_runtime()`
  - `runtime` (function, line 25) `def runtime()`
  - `TestListFilter` (class, line 29) `class TestListFilter`
  - `TestDiscover` (class, line 44) `class TestDiscover`
  - `TestInspect` (class, line 56) `class TestInspect`
  - `TestExecute` (class, line 66) `class TestExecute`
  - `test_meta_tools_registered` (method, line 30) `def test_meta_tools_registered(self, runtime)`
  - `test_meta_only_listing_keeps_three` (method, line 37) `def test_meta_only_listing_keeps_three(self, runtime, monkeypatch)`
  - `test_keyword_search` (method, line 45) `def test_keyword_search(self, runtime)`
  - `test_limit_respected` (method, line 50) `def test_limit_respected(self, runtime)`
  - `test_known_tool_schema` (method, line 57) `def test_known_tool_schema(self, runtime)`
  - `test_unknown_tool_errors` (method, line 61) `def test_unknown_tool_errors(self, runtime)`
  - `test_refuses_self_execution` (method, line 67) `def test_refuses_self_execution(self, runtime)`
  - `test_requires_tool_name` (method, line 71) `def test_requires_tool_name(self, runtime)`
  - `test_dispatches_real_tool` (method, line 75) `def test_dispatches_real_tool(self, runtime)`


Next: [KB_tests_p21.md](Agent-KB_tests_p21)
