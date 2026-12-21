# Subsystem: tests (page 25 of 39)
Previous: [KB_tests_p24.md](Agent-KB_tests_p24)

## tests/test_loop_findings_flow.py
- Doc: Tests for finding identity, evidence versioning and retest gates.
- Layer: testing
- Language: py
- Symbols:
  - `test_finding_id_and_node_id_are_distinct_keys` (function, line 8) `def test_finding_id_and_node_id_are_distinct_keys()`
  - `test_evidence_version_is_content_addressed` (function, line 14) `def test_evidence_version_is_content_addressed()`
  - `test_negative_triage_cannot_be_retested` (function, line 20) `def test_negative_triage_cannot_be_retested()`
  - `test_transient_and_manual_statuses_stay_retestable` (function, line 26) `def test_transient_and_manual_statuses_stay_retestable()`
  - `test_non_reproduced_stays_identified` (function, line 38) `def test_non_reproduced_stays_identified()`
  - `test_deepen_prompt_stays_on_the_finding` (function, line 44) `def test_deepen_prompt_stays_on_the_finding()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_fire_pending.py
- Doc: Vertical test: fire-pending intelligence drives a real auto_loop round.
- Layer: testing
- Language: py
- Symbols:
  - `_RecordingShell` (class, line 33) `class _RecordingShell`
  - `fire_report` (function, line 45) `def fire_report(tmp_path, monkeypatch)`
  - `TestCascadeFirePending` (class, line 68) `class TestCascadeFirePending`
  - `TestPlannerFireIntent` (class, line 80) `class TestPlannerFireIntent`
  - `TestWorkerExecutesFireAction` (class, line 113) `class TestWorkerExecutesFireAction`
  - `TestRegistry` (class, line 165) `class TestRegistry`
  - `__init__` (method, line 36) `def __init__(self)`
  - `onecmd_plus_hooks` (method, line 39) `def onecmd_plus_hooks(self, line)`
  - `test_cascade_answers_fire_first` (method, line 69) `def test_cascade_answers_fire_first(self, fire_report)`
  - `test_planner_queues_fire_action` (method, line 81) `def test_planner_queues_fire_action(self, fire_report, monkeypatch)`
  - `test_planner_dedupes_after_first_proposal` (method, line 98) `def test_planner_dedupes_after_first_proposal(self, fire_report, monkeypatch)`
  - `test_steps_expand_verbatim` (method, line 114) `def test_steps_expand_verbatim(self)`
  - `test_registry_routes_and_shell_receives` (method, line 136) `def test_registry_routes_and_shell_receives(self)`
  - `test_lazy_intel_verbs_routable` (method, line 166) `def test_lazy_intel_verbs_routable(self)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_autofire.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/selection/intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/intel.py)

## tests/test_loop_force_graph.py
- Doc: Loop ForceGraph context regression tests (lazy 0.3.12 fidelity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_loop_graph_is_forcegraph_ready` (function, line 16) `def test_loop_graph_is_forcegraph_ready(tmp_path, monkeypatch)`
  - `test_graph_context_surfaces_hubs_and_next` (function, line 33) `def test_graph_context_surfaces_hubs_and_next(tmp_path, monkeypatch)`
  - `test_planner_force_ranks_connected_surface` (function, line 54) `def test_planner_force_ranks_connected_surface(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_goal_agent.py
- Doc: Tests for the goals lane.
- Layer: testing
- Language: py
- Symbols:
  - `_Pool` (class, line 10) `class _Pool`
  - `test_no_model_uses_heuristic` (function, line 25) `def test_no_model_uses_heuristic()`
  - `test_tool_loop_registers_constraints_scope_and_goals` (function, line 35) `def test_tool_loop_registers_constraints_scope_and_goals()`
  - `test_scope_never_widens_to_root` (function, line 66) `def test_scope_never_widens_to_root()`
  - `test_unknown_constraint_type_is_deny` (function, line 72) `def test_unknown_constraint_type_is_deny()`
  - `test_empty_goals_fall_back_to_heuristic` (function, line 76) `def test_empty_goals_fall_back_to_heuristic()`
  - `test_goals_cap` (function, line 83) `def test_goals_cap()`
  - `__init__` (method, line 11) `def __init__(self, replies)`
  - `members` (method, line 15) `def members(self)`
  - `complete` (method, line 18) `def complete(self, prompt)`
  - `_Empty` (class, line 26) `class _Empty`
  - `members` (method, line 27) `def members(self)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_goal_proof.py
- Doc: Proof gate: a goal closes only with observed evidence and a met quantity.
- Layer: testing
- Language: py
- Symbols:
  - `_planner` (function, line 8) `def _planner(tmp_path, monkeypatch)`
  - `_finding` (function, line 27) `def _finding(graph, text)`
  - `test_quantitative_goal_needs_enough_findings` (function, line 36) `def test_quantitative_goal_needs_enough_findings(tmp_path, monkeypatch)`
  - `test_text_claim_cannot_close_goal` (function, line 50) `def test_text_claim_cannot_close_goal(tmp_path, monkeypatch)`
  - `test_inferred_fact_cannot_close_goal` (function, line 57) `def test_inferred_fact_cannot_close_goal(tmp_path, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_guard_audit.py
- Doc: Guard audit filters + tool_use_id source jump (lazy 0.3.11/0.3.12 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_check_mints_tool_use_id` (function, line 16) `def test_check_mints_tool_use_id(tmp_path, monkeypatch)`
  - `test_audit_filters_action_source_query` (function, line 32) `def test_audit_filters_action_source_query(tmp_path, monkeypatch)`
  - `test_lookup_jumps_to_execution` (function, line 49) `def test_lookup_jumps_to_execution(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_guardrails.py
- Doc: Loop guardrails: repetition detection, EDR pacing, target caps, vector fact memory.
- Layer: testing
- Language: py
- Symbols:
  - `test_repeat_detector_flags_identical_window` (function, line 12) `def test_repeat_detector_flags_identical_window()`
  - `test_repeat_detector_recovery_on_variation` (function, line 21) `def test_repeat_detector_recovery_on_variation()`
  - `test_edr_pacer_slow_scan_raises_level` (function, line 35) `def test_edr_pacer_slow_scan_raises_level()`
  - `test_edr_pacer_connection_reset_raises_and_decays` (function, line 47) `def test_edr_pacer_connection_reset_raises_and_decays()`
  - `test_edr_pacer_calm_level_returns_command_unchanged` (function, line 59) `def test_edr_pacer_calm_level_returns_command_unchanged()`
  - `test_target_limiter_caps_concurrency` (function, line 67) `def test_target_limiter_caps_concurrency()`
  - `test_target_limiter_is_reentrant_per_thread` (function, line 93) `def test_target_limiter_is_reentrant_per_thread()`
  - `test_target_limiter_empty_target_bypasses` (function, line 112) `def test_target_limiter_empty_target_bypasses()`
  - `test_fact_vector_store_roundtrip_and_search` (function, line 121) `def test_fact_vector_store_roundtrip_and_search(tmp_path)`
  - `test_fact_vector_store_search_block_rendering` (function, line 141) `def test_fact_vector_store_search_block_rendering(tmp_path)`
  - `test_listing_noise_flags_recursive_session_dump` (function, line 152) `def test_listing_noise_flags_recursive_session_dump()`
  - `test_listing_noise_ignores_real_postexp_find_output` (function, line 161) `def test_listing_noise_ignores_real_postexp_find_output()`
  - `test_listing_noise_ignores_small_and_banner_outputs` (function, line 170) `def test_listing_noise_ignores_small_and_banner_outputs()`
  - `test_listing_policy_vetoes_ls_family` (function, line 181) `def test_listing_policy_vetoes_ls_family()`
  - `test_listing_policy_allows_find_with_filters_and_work` (function, line 190) `def test_listing_policy_allows_find_with_filters_and_work()`
  - `test_listing_policy_rejects_bare_find` (function, line 199) `def test_listing_policy_rejects_bare_find()`
  - `_work` (function, line 75) `def _work()`
  - `_work` (function, line 99) `def _work()`
- Depends on: [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py)

## tests/test_loop_handoff_autopwn.py
- Doc: Terminal auto_pwn must fire when the LLM strikes out on the objective.
- Layer: testing
- Language: py
- Symbols:
  - `engine` (function, line 20) `def engine(tmp_path, monkeypatch)`
  - `_strike_out` (function, line 36) `def _strike_out(engine, monkeypatch)`
  - `test_handoff_runs_autopwn_fallback_and_marks_done` (function, line 41) `def test_handoff_runs_autopwn_fallback_and_marks_done(engine, monkeypatch)`
  - `test_handoff_without_shell_still_hands_off` (function, line 59) `def test_handoff_without_shell_still_hands_off(engine, monkeypatch)`
  - `test_handoff_in_save_tokens_mode_skips_autopwn` (function, line 69) `def test_handoff_in_save_tokens_mode_skips_autopwn(engine, monkeypatch)`
  - `_fallback` (function, line 46) `def _fallback(tid, executor, activity)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_handoff_liveness.py
- Doc: BDD for beacon handoff liveness against fresh C2 poll state.
- Layer: testing
- Language: py
- Symbols:
  - `test_connected_polling_beacon_refreshes_liveness_despite_old_result` (function, line 15) `def test_connected_polling_beacon_refreshes_liveness_despite_old_result(tmp_path, monkeypatch)`
  - `test_disconnected_recent_result_does_not_count_as_live` (function, line 36) `def test_disconnected_recent_result_does_not_count_as_live(tmp_path, monkeypatch)`
  - `test_dead_stale_record_does_not_skip_beacon_exe_fallback` (function, line 56) `def test_dead_stale_record_does_not_skip_beacon_exe_fallback(tmp_path, monkeypatch)`
  - `test_compressloader_wait_covers_slow_first_checkin` (function, line 87) `def test_compressloader_wait_covers_slow_first_checkin()`
  - `test_handoff_requires_live_beacon_but_uses_connected_poll_state` (function, line 93) `def test_handoff_requires_live_beacon_but_uses_connected_poll_state(tmp_path, monkeypatch)`
  - `fail` (function, line 62) `def fail(name)`
  - `beacon_exe` (function, line 69) `def beacon_exe()`
  - `_deploy` (function, line 63) `def _deploy()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_loop_hardening_quickwins.py
- Doc: Regression tests for the loop hardening quick wins.
- Layer: testing
- Language: py
- Symbols:
  - `TestGuardFailsClosed` (class, line 11) `class TestGuardFailsClosed`
  - `TestAutoApprove` (class, line 32) `class TestAutoApprove`
  - `TestTokenLedgerWiring` (class, line 61) `class TestTokenLedgerWiring`
  - `TestInterceptTimeoutRace` (class, line 98) `class TestInterceptTimeoutRace`
  - `TestTaskStoreIsolation` (class, line 130) `class TestTaskStoreIsolation`
  - `TestQueuedExitSemantics` (class, line 144) `class TestQueuedExitSemantics`
  - `TestBeaconHistoryConcurrency` (class, line 159) `class TestBeaconHistoryConcurrency`
  - `TestDeadBeaconPruning` (class, line 178) `class TestDeadBeaconPruning`
  - `TestAutoApproveHardening` (class, line 196) `class TestAutoApproveHardening`
  - `_guard` (method, line 12) `def _guard(self, tmp_path, monkeypatch)`
  - `test_invalid_rule_regex_never_allows` (method, line 18) `def test_invalid_rule_regex_never_allows(self, tmp_path, monkeypatch)`
  - `test_valid_allow_rule_still_allows` (method, line 25) `def test_valid_allow_rule_still_allows(self, tmp_path, monkeypatch)`
  - `_worker` (method, line 33) `def _worker(self)`
  - `test_plain_probe_is_approved` (method, line 41) `def test_plain_probe_is_approved(self)`
  - `test_compound_command_is_not_approved` (method, line 54) `def test_compound_command_is_not_approved(self, command)`
  - `test_unknown_head_is_not_approved` (method, line 57) `def test_unknown_head_is_not_approved(self)`
  - `test_llm_pool_charges_the_shared_ledger` (method, line 62) `def test_llm_pool_charges_the_shared_ledger(self, tmp_path, monkeypatch)`
  - `test_register_llm_sink_registers_once_and_rebinds_task` (method, line 84) `def test_register_llm_sink_registers_once_and_rebinds_task(self, monkeypatch)`
  - `test_concurrent_approval_is_not_overwritten` (method, line 99) `def test_concurrent_approval_is_not_overwritten(self, tmp_path, monkeypatch)`
  - `test_turbo_approves_pending_live` (method, line 110) `def test_turbo_approves_pending_live(self, tmp_path, monkeypatch)`
  - `test_timeout_still_denies_pending` (method, line 120) `def test_timeout_still_denies_pending(self, tmp_path, monkeypatch)`
  - `test_two_instances_do_not_overwrite_each_other` (method, line 131) `def test_two_instances_do_not_overwrite_each_other(self, tmp_path, monkeypatch)`
  - `test_queued_is_not_an_error` (method, line 145) `def test_queued_is_not_an_error(self)`
  - `test_gate_raises_the_queued_code` (method, line 150) `def test_gate_raises_the_queued_code(self, monkeypatch)`
  - `test_parallel_appends_keep_every_record` (method, line 160) `def test_parallel_appends_keep_every_record(self, tmp_path)`
  - `test_stale_beacon_leaves_the_live_views` (method, line 179) `def test_stale_beacon_leaves_the_live_views(self, monkeypatch)`
  - `_worker` (method, line 197) `def _worker(self)`
  - `test_write_capable_probe_flags_are_not_approved` (method, line 215) `def test_write_capable_probe_flags_are_not_approved(self, command)`
  - `test_probe_shadowed_from_cwd_is_not_approved` (method, line 218) `def test_probe_shadowed_from_cwd_is_not_approved(self, tmp_path, monkeypatch)`
  - `_Worker` (class, line 36) `class _Worker(WorkerExecutionMixin)`
  - `_append` (function, line 165) `def _append(index)`
  - `_Worker` (class, line 200) `class _Worker(WorkerExecutionMixin)`
- Depends on: [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/__init__.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py)

## tests/test_loop_harness.py
- Doc: BDD for the loop harness contract.
- Layer: testing
- Language: py
- Symbols:
  - `_payload` (function, line 13) `def _payload(monkeypatch)`
  - `_engine` (function, line 19) `def _engine(tmp_path, monkeypatch)`
  - `_worker` (function, line 33) `def _worker(loop, engine, task_id, graph)`
  - `test_lazyown_planner_falls_back_to_deterministic_direction` (function, line 48) `def test_lazyown_planner_falls_back_to_deterministic_direction(tmp_path, monkeypatch)`
  - `test_lazyown_add_intent_rejects_commands_and_accepts_batch` (function, line 69) `def test_lazyown_add_intent_rejects_commands_and_accepts_batch(tmp_path, monkeypatch)`
  - `test_lazyown_worker_falls_through_to_deterministic_after_llm_tiers` (function, line 93) `def test_lazyown_worker_falls_through_to_deterministic_after_llm_tiers(tmp_path, monkeypatch)`
  - `test_lazyown_planner_prompt_carries_shared_todolist` (function, line 119) `def test_lazyown_planner_prompt_carries_shared_todolist(tmp_path, monkeypatch)`
  - `test_todo_store_replace_is_persistent` (function, line 149) `def test_todo_store_replace_is_persistent(tmp_path, monkeypatch)`
  - `test_planner_todo_block_uses_status_marks_and_guidance` (function, line 160) `def test_planner_todo_block_uses_status_marks_and_guidance()`
  - `test_lazyown_planner_exposes_worker_control_and_trace_tools` (function, line 178) `def test_lazyown_planner_exposes_worker_control_and_trace_tools(tmp_path, monkeypatch)`
  - `test_lazyown_text_tool_parser_recognizes_trace_and_asset_tools` (function, line 208) `def test_lazyown_text_tool_parser_recognizes_trace_and_asset_tools()`
  - `test_lazyown_planning_wait_requires_existing_prerequisites` (function, line 226) `def test_lazyown_planning_wait_requires_existing_prerequisites(tmp_path, monkeypatch)`
  - `test_lazyown_planner_retries_once_then_records_stall` (function, line 262) `def test_lazyown_planner_retries_once_then_records_stall(tmp_path, monkeypatch)`
  - `test_coverage_ledger_records_negative_results_and_gaps` (function, line 285) `def test_coverage_ledger_records_negative_results_and_gaps(tmp_path, monkeypatch)`
  - `test_lazyown_goal_closes_only_with_observed_evidence` (function, line 303) `def test_lazyown_goal_closes_only_with_observed_evidence(tmp_path, monkeypatch)`
  - `_no_direction` (function, line 57) `def _no_direction(goals, existing, triggers)`
  - `_fake_loop` (function, line 133) `def _fake_loop()`
  - `_fake_agentic` (function, line 271) `def _fake_agentic(goals, existing, triggers)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## tests/test_loop_harness_prompts.py
- Doc: Tests for the harness prompt catalogue.
- Layer: testing
- Language: py
- Symbols:
  - `test_planner_prompt_forbids_command_syntax` (function, line 8) `def test_planner_prompt_forbids_command_syntax()`
  - `test_worker_prompt_requires_writeback` (function, line 16) `def test_worker_prompt_requires_writeback()`
  - `test_goals_prompt_extracts_constraints_first` (function, line 23) `def test_goals_prompt_extracts_constraints_first()`
  - `test_override_wins_and_blank_falls_back` (function, line 29) `def test_override_wins_and_blank_falls_back()`
  - `test_override_with_unknown_variable_falls_back_to_default` (function, line 34) `def test_override_with_unknown_variable_falls_back_to_default()`
  - `test_artifact_tail_names_work_dir` (function, line 40) `def test_artifact_tail_names_work_dir()`
  - `test_wrapup_families_differ_for_planner` (function, line 46) `def test_wrapup_families_differ_for_planner()`
  - `test_planner_prompt_fits_the_local_context_budget` (function, line 54) `def test_planner_prompt_fits_the_local_context_budget()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_idempotent_retest.py
- Doc: Idempotent retest + effect lock: exploitation verbs are verified, not replayed.
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 18) `def _sandbox(tmp_path, monkeypatch)`
  - `test_is_exploit_command_recognizes_access_verbs` (function, line 25) `def test_is_exploit_command_recognizes_access_verbs()`
  - `test_exploit_target_prefers_command_then_text` (function, line 35) `def test_exploit_target_prefers_command_then_text()`
  - `test_session_verdict_passthrough_for_non_exploit` (function, line 45) `def test_session_verdict_passthrough_for_non_exploit(tmp_path, monkeypatch)`
  - `test_exploit_finding_not_replayed_without_session` (function, line 54) `def test_exploit_finding_not_replayed_without_session(tmp_path, monkeypatch)`
  - `test_exploit_finding_verified_via_live_session` (function, line 74) `def test_exploit_finding_verified_via_live_session(tmp_path, monkeypatch)`
  - `test_claim_effect_dedupes_by_target_vector` (function, line 99) `def test_claim_effect_dedupes_by_target_vector()`
  - `test_claim_effect_fail_open_on_empty` (function, line 112) `def test_claim_effect_fail_open_on_empty()`
  - `test_probe_live_shell_no_session_returns_none` (function, line 118) `def test_probe_live_shell_no_session_returns_none()`
  - `test_terminal_fallback_reuses_live_session` (function, line 124) `def test_terminal_fallback_reuses_live_session(tmp_path, monkeypatch)`
  - `test_terminal_fallback_skips_when_effect_locked` (function, line 146) `def test_terminal_fallback_skips_when_effect_locked(tmp_path, monkeypatch)`
  - `_control_finding` (function, line 168) `def _control_finding(graph, meta)`
  - `_control_retester` (function, line 177) `def _control_retester(graph, monkeypatch, gate)`
  - `test_negative_control_passed_is_recorded` (function, line 183) `def test_negative_control_passed_is_recorded(tmp_path, monkeypatch)`
  - `test_negative_control_failed_downgrades` (function, line 197) `def test_negative_control_failed_downgrades(tmp_path, monkeypatch)`
  - `test_negative_control_missing_is_recorded_not_invented` (function, line 207) `def test_negative_control_missing_is_recorded_not_invented(tmp_path, monkeypatch)`
  - `test_negative_control_blocked_by_gate_downgrades` (function, line 217) `def test_negative_control_blocked_by_gate_downgrades(tmp_path, monkeypatch)`
  - `_Node` (class, line 38) `class _Node`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

## tests/test_loop_identity_diff.py
- Doc: Identity-diff contracts for authorization-test traffic.
- Layer: testing
- Language: py
- Symbols:
  - `_exchange` (function, line 12) `def _exchange()`
  - `test_same_request_with_different_session_reports_credential_change` (function, line 32) `def test_same_request_with_different_session_reports_credential_change()`
  - `test_not_observed_when_neither_request_carries_credentials` (function, line 44) `def test_not_observed_when_neither_request_carries_credentials()`
  - `test_json_body_equality_ignores_whitespace_and_key_order` (function, line 49) `def test_json_body_equality_ignores_whitespace_and_key_order()`
  - `test_changed_json_fields_are_names_only_and_bounded` (function, line 57) `def test_changed_json_fields_are_names_only_and_bounded()`
  - `test_different_url_is_not_the_same_request` (function, line 67) `def test_different_url_is_not_the_same_request()`
  - `test_missing_response_body_yields_no_body_verdict` (function, line 73) `def test_missing_response_body_yields_no_body_verdict()`
  - `test_gzip_response_is_decoded_before_comparison` (function, line 79) `def test_gzip_response_is_decoded_before_comparison()`
  - `test_oversized_body_is_a_limitation_not_a_partial_compare` (function, line 87) `def test_oversized_body_is_a_limitation_not_a_partial_compare()`
  - `_FakeRecorder` (class, line 93) `class _FakeRecorder`
  - `test_diff_recorded_uses_raw_bodies_and_keeps_exchange_ids` (function, line 105) `def test_diff_recorded_uses_raw_bodies_and_keeps_exchange_ids()`
  - `test_traffic_recorder_raw_body_round_trips_bytes` (function, line 117) `def test_traffic_recorder_raw_body_round_trips_bytes(tmp_path)`
  - `test_declared_content_length_mismatch_is_a_limitation` (function, line 130) `def test_declared_content_length_mismatch_is_a_limitation()`
  - `test_protocol_upgrade_stream_is_not_compared` (function, line 138) `def test_protocol_upgrade_stream_is_not_compared()`
  - `test_long_changed_field_names_are_shortened_and_flagged` (function, line 146) `def test_long_changed_field_names_are_shortened_and_flagged()`
  - `test_binary_request_body_is_measured_before_text_decoding` (function, line 156) `def test_binary_request_body_is_measured_before_text_decoding()`
  - `test_missing_status_is_reported_as_incomplete_evidence` (function, line 166) `def test_missing_status_is_reported_as_incomplete_evidence()`
  - `__init__` (method, line 94) `def __init__(self, bodies, raw)`
  - `get_body` (method, line 98) `def get_body(self, exchange_id)`
  - `get_raw_body` (method, line 101) `def get_raw_body(self, exchange_id, part)`
- Depends on: [`modules/loop/identity_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/identity_diff.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)

## tests/test_loop_intel_projection.py
- Doc: graph_state projects known assets, auto-findings carry class/CVE (bugs 2.4, 2.6).
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 18) `def _sandbox(tmp_path, monkeypatch)`
  - `test_derive_finding_class_maps_marks_and_cve` (function, line 25) `def test_derive_finding_class_maps_marks_and_cve()`
  - `test_report_resolves_technique_from_vulnclass` (function, line 33) `def test_report_resolves_technique_from_vulnclass(tmp_path, monkeypatch)`
  - `test_graph_state_projects_known_assets` (function, line 44) `def test_graph_state_projects_known_assets(tmp_path, monkeypatch)`
  - `test_writeback_finding_has_concrete_class_and_name` (function, line 74) `def test_writeback_finding_has_concrete_class_and_name(tmp_path, monkeypatch)`
  - `_Graph` (class, line 48) `class _Graph`
  - `_FindingService` (class, line 79) `class _FindingService`
  - `_Evidence` (class, line 87) `class _Evidence`
  - `_Graph` (class, line 97) `class _Graph`
  - `_Assets` (class, line 115) `class _Assets`
  - `_Traffic` (class, line 119) `class _Traffic`
  - `overview` (method, line 51) `def overview(self)`
  - `__init__` (method, line 80) `def __init__(self)`
  - `report` (method, line 83) `def report(self)`
  - `__init__` (method, line 88) `def __init__(self)`
  - `add` (method, line 91) `def add(self)`
  - `add_node` (method, line 100) `def add_node(self, kind, text)`
  - `add_edge` (method, line 103) `def add_edge(self)`
  - `has_finding` (method, line 106) `def has_finding(self, text)`
  - `anchors_for` (method, line 109) `def anchors_for(self, node_id)`
  - `anchor` (method, line 112) `def anchor(self)`
  - `insert` (method, line 116) `def insert(self)`
  - `read` (method, line 120) `def read(self, _n)`
  - `bind` (method, line 123) `def bind(self)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_intent_context.py
- Doc: Tests for the intent context tool contract.
- Layer: testing
- Language: py
- Symbols:
  - `graph` (function, line 11) `def graph(tmp_path, monkeypatch)`
  - `test_references_bind_only_linked_evidence` (function, line 20) `def test_references_bind_only_linked_evidence(graph)`
  - `test_references_page_with_before_cursor` (function, line 38) `def test_references_page_with_before_cursor(graph)`
  - `test_references_reject_non_intent` (function, line 52) `def test_references_reject_non_intent(graph)`
  - `test_render_shows_linked_evidence` (function, line 58) `def test_render_shows_linked_evidence(graph)`
  - `test_worker_prompt_hands_linked_evidence_to_intent` (function, line 70) `def test_worker_prompt_hands_linked_evidence_to_intent(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_agent.py)

## tests/test_loop_intent_delete.py
- Doc: Intent delete modes regression tests (lazy 0.3.12 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 10) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_soft_delete_keeps_outputs_and_notifies` (function, line 18) `def test_soft_delete_keeps_outputs_and_notifies(tmp_path, monkeypatch)`
  - `test_soft_delete_requires_reason` (function, line 38) `def test_soft_delete_requires_reason(tmp_path, monkeypatch)`
  - `test_hard_delete_removes_exclusive_keeps_shared` (function, line 47) `def test_hard_delete_removes_exclusive_keeps_shared(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_intercept_rules.py
- Doc: Tests for intercept rule priority and strict judge parsing.
- Layer: testing
- Language: py
- Symbols:
  - `test_higher_priority_rule_wins` (function, line 10) `def test_higher_priority_rule_wins()`
  - `test_no_rule_no_judge_fails_closed` (function, line 19) `def test_no_rule_no_judge_fails_closed()`
  - `test_judge_ask_requires_comment` (function, line 25) `def test_judge_ask_requires_comment()`
  - `test_json_judge_verdict` (function, line 34) `def test_json_judge_verdict()`
  - `test_first_match_keeps_insertion_order_on_ties` (function, line 40) `def test_first_match_keeps_insertion_order_on_ties()`
  - `test_guard_check_uses_priority_rules` (function, line 48) `def test_guard_check_uses_priority_rules(tmp_path, monkeypatch)`
  - `test_argv_prefix_matches_only_simple_exact_prefix` (function, line 62) `def test_argv_prefix_matches_only_simple_exact_prefix()`
  - `test_argv_prefix_validation_rejects_bad_patterns` (function, line 71) `def test_argv_prefix_validation_rejects_bad_patterns()`
  - `test_guard_adds_argv_prefix_rule` (function, line 77) `def test_guard_adds_argv_prefix_rule(tmp_path, monkeypatch)`
  - `test_always_allow_denylist_normalizes_program_names` (function, line 87) `def test_always_allow_denylist_normalizes_program_names()`
  - `test_guard_refuses_to_always_allow_a_denylisted_program` (function, line 97) `def test_guard_refuses_to_always_allow_a_denylisted_program(tmp_path, monkeypatch)`
  - `test_human_only_ask_shadowing_deny` (function, line 110) `def test_human_only_ask_shadowing_deny()`
  - `test_human_only_deny_may_match_compound_command` (function, line 120) `def test_human_only_deny_may_match_compound_command()`
  - `test_guard_marks_human_only_ask` (function, line 129) `def test_guard_marks_human_only_ask(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_judge_review.py
- Doc: BDD for the structured LLM judge review context.
- Layer: testing
- Language: py
- Symbols:
  - `_FakePool` (class, line 17) `class _FakePool`
  - `_install` (function, line 30) `def _install(monkeypatch, reply)`
  - `test_judge_request_is_v4_with_fingerprint_and_audit` (function, line 36) `def test_judge_request_is_v4_with_fingerprint_and_audit(monkeypatch)`
  - `test_judge_missing_comment_falls_back_to_fail_policy` (function, line 56) `def test_judge_missing_comment_falls_back_to_fail_policy(monkeypatch)`
  - `test_judge_prose_with_comment_is_accepted` (function, line 63) `def test_judge_prose_with_comment_is_accepted(monkeypatch)`
  - `test_judge_unavailable_applies_fail_action` (function, line 70) `def test_judge_unavailable_applies_fail_action(monkeypatch)`
  - `__init__` (method, line 18) `def __init__(self, reply)`
  - `members` (method, line 22) `def members(self)`
  - `complete` (method, line 25) `def complete(self, prompt, max_tokens)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## tests/test_loop_knowledge_pack.py
- Doc: Offline knowledge pack lookup contracts.
- Layer: testing
- Language: py
- Symbols:
  - `test_exact_identifier_ranks_first` (function, line 14) `def test_exact_identifier_ranks_first()`
  - `test_keyword_query_matches_name_or_description` (function, line 22) `def test_keyword_query_matches_name_or_description()`
  - `test_unknown_source_and_empty_query_are_rejected` (function, line 29) `def test_unknown_source_and_empty_query_are_rejected()`
  - `test_limit_is_clamped_and_entries_are_compact` (function, line 36) `def test_limit_is_clamped_and_entries_are_compact()`
  - `test_source_titles_reads_the_pack_metadata` (function, line 44) `def test_source_titles_reads_the_pack_metadata()`
  - `test_lookup_runs_without_network` (function, line 50) `def test_lookup_runs_without_network(monkeypatch)`
  - `test_module_import_is_side_effect_free` (function, line 60) `def test_module_import_is_side_effect_free()`
  - `_blocked` (function, line 53) `def _blocked()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_lateral_planner.py
- Doc: Lateral planner contracts: host-bound commands from world-model evidence.
- Layer: testing
- Language: py
- Symbols:
  - `_windows_host` (function, line 8) `def _windows_host(ip)`
  - `test_docker_daemon_proposes_escape` (function, line 21) `def test_docker_daemon_proposes_escape()`
  - `test_smb_password_uses_crackmapexec` (function, line 32) `def test_smb_password_uses_crackmapexec()`
  - `test_smb_hash_uses_hash_flag` (function, line 41) `def test_smb_hash_uses_hash_flag()`
  - `test_ssh_hash_is_skipped` (function, line 50) `def test_ssh_hash_is_skipped()`
  - `test_host_specific_credential_ranks_first` (function, line 57) `def test_host_specific_credential_ranks_first()`
  - `test_one_vector_per_host` (function, line 72) `def test_one_vector_per_host()`
  - `test_exclude_suppresses_duplicate` (function, line 78) `def test_exclude_suppresses_duplicate()`
  - `test_limit_caps_across_hosts` (function, line 87) `def test_limit_caps_across_hosts()`
  - `test_invalid_host_is_skipped` (function, line 101) `def test_invalid_host_is_skipped()`
  - `test_credentials_are_shell_quoted` (function, line 107) `def test_credentials_are_shell_quoted()`
  - `test_pivot_prefix_is_prepended` (function, line 114) `def test_pivot_prefix_is_prepended()`
  - `test_no_credentials_no_credential_proposals` (function, line 120) `def test_no_credentials_no_credential_proposals()`
  - `test_world_model_mapping_shape_is_accepted` (function, line 125) `def test_world_model_mapping_shape_is_accepted()`
- Depends on: [`modules/loop/lateral_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/lateral_planner.py)

## tests/test_loop_launch_schema.py
- Doc: Unified loop launch schema: parsing, rendering and web validation.
- Layer: testing
- Language: py
- Symbols:
  - `test_schema_declares_every_launch_option_once` (function, line 18) `def test_schema_declares_every_launch_option_once()`
  - `test_parse_launch_args_covers_skills_lab_experiment_and_gates` (function, line 31) `def test_parse_launch_args_covers_skills_lab_experiment_and_gates()`
  - `test_parse_launch_args_rejects_bad_skill_lab_and_experiment_shapes` (function, line 45) `def test_parse_launch_args_rejects_bad_skill_lab_and_experiment_shapes()`
  - `test_render_option_tokens_roundtrip_through_parser` (function, line 56) `def test_render_option_tokens_roundtrip_through_parser()`
  - `test_normalize_web_options_accepts_lists_strings_and_gym_alias` (function, line 75) `def test_normalize_web_options_accepts_lists_strings_and_gym_alias()`
  - `test_normalize_web_options_rejects_malformed_values` (function, line 96) `def test_normalize_web_options_rejects_malformed_values()`
  - `test_options_catalog_reports_schema_defaults_and_groups` (function, line 107) `def test_options_catalog_reports_schema_defaults_and_groups()`
  - `test_validate_loop_options_merges_additive_options` (function, line 117) `def test_validate_loop_options_merges_additive_options()`
- Depends on: [`modules/loop/launch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/launch.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py)

## tests/test_loop_lazymode_first.py
- Doc: Code-mode (lazymode) is the worker's first option.
- Layer: testing
- Language: py
- Symbols:
  - `_result` (function, line 20) `def _result(ok, result, stdout, error, duration)`
  - `worker_env` (function, line 26) `def worker_env(tmp_path, monkeypatch)`
  - `_patch_model` (function, line 55) `def _patch_model(monkeypatch, loop, reply, run_result)`
  - `test_codemode_shell_wins_and_skips_agent` (function, line 63) `def test_codemode_shell_wins_and_skips_agent(worker_env, monkeypatch)`
  - `test_codemode_exploit_without_shell_falls_through` (function, line 84) `def test_codemode_exploit_without_shell_falls_through(worker_env, monkeypatch)`
  - `test_codemode_no_script_falls_through` (function, line 101) `def test_codemode_no_script_falls_through(worker_env, monkeypatch)`
  - `test_codemode_disabled_is_noop` (function, line 118) `def test_codemode_disabled_is_noop(worker_env, monkeypatch)`
  - `test_codemode_recon_owns_on_content` (function, line 133) `def test_codemode_recon_owns_on_content(worker_env, monkeypatch)`
  - `test_execute_tries_codemode_before_agentic` (function, line 153) `def test_execute_tries_codemode_before_agentic(worker_env, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/__init__.py)

## tests/test_loop_lazymode_size.py
- Doc: BDD for codegen model-size gating.
- Layer: testing
- Language: py
- Symbols:
  - `_Worker` (class, line 14) `class _Worker(WorkerLazymodeMixin)`
  - `test_llamacpp_probe_wins_over_tiny_tagged_fallback` (function, line 19) `def test_llamacpp_probe_wins_over_tiny_tagged_fallback(monkeypatch)`
  - `test_only_tiny_member_still_skips_codegen` (function, line 32) `def test_only_tiny_member_still_skips_codegen(monkeypatch)`
  - `test_unknown_size_never_blocks_codegen` (function, line 42) `def test_unknown_size_never_blocks_codegen(monkeypatch)`
  - `test_codegen_members_orders_largest_first` (function, line 50) `def test_codegen_members_orders_largest_first(monkeypatch)`
  - `test_configured_backend_beats_a_bigger_cloud_tag` (function, line 62) `def test_configured_backend_beats_a_bigger_cloud_tag(monkeypatch)`
  - `test_codegen_capable_members_drops_subfloor_and_other_backends` (function, line 75) `def test_codegen_capable_members_drops_subfloor_and_other_backends(monkeypatch)`
  - `_lazymode_payload` (method, line 15) `def _lazymode_payload(self)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_lease_fencing.py
- Doc: Lease fencing tokens prevent stale workers from settling new claims.
- Layer: testing
- Language: py
- Symbols:
  - `test_reclaim_increments_token_and_stale_worker_is_fenced` (function, line 8) `def test_reclaim_increments_token_and_stale_worker_is_fenced(tmp_path)`
  - `test_tokenless_calls_keep_legacy_behavior` (function, line 23) `def test_tokenless_calls_keep_legacy_behavior(tmp_path)`
  - `test_existing_database_migrates_token_column` (function, line 31) `def test_existing_database_migrates_token_column(tmp_path)`
  - `test_release_and_sweep_keep_tokens_monotonic` (function, line 58) `def test_release_and_sweep_keep_tokens_monotonic(tmp_path)`
  - `test_injected_clock_controls_lease_expiry` (function, line 73) `def test_injected_clock_controls_lease_expiry(tmp_path)`
  - `test_tokenless_calls_are_deprecated_but_fenced_when_token_supplied` (function, line 84) `def test_tokenless_calls_are_deprecated_but_fenced_when_token_supplied(tmp_path)`
  - `test_graph_persists_token_and_rejects_stale_transition` (function, line 92) `def test_graph_persists_token_and_rejects_stale_transition(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/leases.py)

## tests/test_loop_leases.py
- Doc: Tests for modules.loop.leases.
- Layer: testing
- Language: py
- Symbols:
  - `store` (function, line 13) `def store(tmp_path)`
  - `test_first_claim_wins` (function, line 18) `def test_first_claim_wins(store)`
  - `test_second_claim_while_held_fails` (function, line 25) `def test_second_claim_while_held_fails(store)`
  - `test_settled_intent_never_reclaims` (function, line 30) `def test_settled_intent_never_reclaims(store)`
  - `test_expired_lease_reclaimable` (function, line 37) `def test_expired_lease_reclaimable(store)`
  - `test_expired_claim_freed_by_sweep` (function, line 45) `def test_expired_claim_freed_by_sweep(store)`
  - `test_heartbeat_extends_live_lease_only` (function, line 53) `def test_heartbeat_extends_live_lease_only(store)`
  - `test_release_makes_intent_claimable` (function, line 61) `def test_release_makes_intent_claimable(store)`
  - `test_active_and_counts` (function, line 69) `def test_active_and_counts(store)`
  - `test_independent_tasks_do_not_collide` (function, line 81) `def test_independent_tasks_do_not_collide(store)`
  - `test_cross_process_claim_via_second_connection` (function, line 86) `def test_cross_process_claim_via_second_connection(tmp_path)`
  - `test_threads_do_not_share_connection_state` (function, line 95) `def test_threads_do_not_share_connection_state(store)`
  - `test_wait_free_claims_immediately_when_free` (function, line 110) `def test_wait_free_claims_immediately_when_free(store)`
  - `test_wait_free_applies_the_wait_cap` (function, line 117) `def test_wait_free_applies_the_wait_cap(store)`
  - `test_wait_free_returns_after_release_from_another_thread` (function, line 122) `def test_wait_free_returns_after_release_from_another_thread(store)`
  - `test_wait_free_times_out_on_held_lease` (function, line 139) `def test_wait_free_times_out_on_held_lease(store)`
  - `test_wait_free_treats_expired_lease_as_free` (function, line 146) `def test_wait_free_treats_expired_lease_as_free(store)`
  - `claim` (function, line 98) `def claim(target)`
  - `release_later` (function, line 125) `def release_later()`
- Depends on: [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/leases.py)


Next: [KB_tests_p26.md](Agent-KB_tests_p26)
