# Subsystem: tests (page 18 of 28)
Previous: [KB_tests_p17.md](Agent-KB_tests_p17)

## tests/test_loop_auto_orchestrator.py
- Doc: Loop orchestrates every auto verb plus addon/tool triggers.
- Layer: testing
- Language: py
- Symbols:
  - `test_exfil_auto_registered_as_verb` (function, line 6) `def test_exfil_auto_registered_as_verb()`
  - `test_service_tokens_split_and_alias` (function, line 15) `def test_service_tokens_split_and_alias()`
  - `test_addon_hits_rank_specific_before_generic` (function, line 22) `def test_addon_hits_rank_specific_before_generic()`
  - `test_propose_addon_intents_shape_and_tool_collapse` (function, line 31) `def test_propose_addon_intents_shape_and_tool_collapse()`
  - `test_steps_for_lazy_addon_routes_to_command` (function, line 40) `def test_steps_for_lazy_addon_routes_to_command()`
  - `test_worker_routes_verbs_via_bound_shell` (function, line 49) `def test_worker_routes_verbs_via_bound_shell(tmp_path, monkeypatch)`
  - `test_worker_without_shell_reports_honestly` (function, line 85) `def test_worker_without_shell_reports_honestly(tmp_path, monkeypatch)`
  - `test_execute_streaming_streams_and_captures` (function, line 109) `def test_execute_streaming_streams_and_captures()`
  - `test_execute_streaming_timeout_reports` (function, line 119) `def test_execute_streaming_timeout_reports()`
  - `test_execute_shell_verb_forwards_output` (function, line 127) `def test_execute_shell_verb_forwards_output()`
  - `test_autonomous_mode_suppresses_and_restores_input` (function, line 141) `def test_autonomous_mode_suppresses_and_restores_input(monkeypatch)`
  - `test_lazy_addon_command_registered` (function, line 153) `def test_lazy_addon_command_registered()`
  - `test_worker_skips_missing_binary_and_records_gap` (function, line 163) `def test_worker_skips_missing_binary_and_records_gap(tmp_path, monkeypatch)`
  - `test_service_trigger_fires_with_addon_hits` (function, line 194) `def test_service_trigger_fires_with_addon_hits(tmp_path, monkeypatch)`
  - `_Shell` (class, line 59) `class _Shell`
  - `_Shell` (class, line 131) `class _Shell`
  - `onecmd` (method, line 60) `def onecmd(self, command)`
  - `onecmd_plus_hooks` (method, line 132) `def onecmd_plus_hooks(self, command)`
- Depends on: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/mcp_bridge.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/auto_registry.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_boundary.py
- Doc: Tests for modules.loop.boundary.
- Layer: testing
- Language: py
- Symbols:
  - `test_fence_wraps_content_with_markers` (function, line 15) `def test_fence_wraps_content_with_markers()`
  - `test_fence_nonce_differs_every_call` (function, line 23) `def test_fence_nonce_differs_every_call()`
  - `test_fence_empty_content_is_empty` (function, line 29) `def test_fence_empty_content_is_empty()`
  - `test_fence_truncates_huge_content` (function, line 33) `def test_fence_truncates_huge_content()`
  - `test_check_leakage_detects_broken_fence` (function, line 38) `def test_check_leakage_detects_broken_fence()`
  - `test_check_leakage_ignores_normal_text` (function, line 45) `def test_check_leakage_ignores_normal_text()`
  - `test_code_tail_is_stable` (function, line 49) `def test_code_tail_is_stable()`
  - `test_tail_sections_appends_tail_once` (function, line 54) `def test_tail_sections_appends_tail_once()`
- Depends on: [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/boundary.py)

## tests/test_loop_broadcast.py
- Doc: Broadcast board timeline regression tests (lazy 0.3.12 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_broadcast_rows_carry_neighbours_and_assets` (function, line 15) `def test_broadcast_rows_carry_neighbours_and_assets(tmp_path, monkeypatch)`
  - `test_broadcast_search_id_and_kind_filter` (function, line 36) `def test_broadcast_search_id_and_kind_filter(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_budget.py
- Doc: BDD tests for first-class budget flags on the loop runner.
- Layer: testing
- Language: py
- Symbols:
  - `TestBudgetParsing` (class, line 10) `class TestBudgetParsing`
  - `math_close` (function, line 38) `def math_close(budget)`
  - `TestBudgetGate` (class, line 42) `class TestBudgetGate`
  - `test_budget_pairs_parsed` (method, line 13) `def test_budget_pairs_parsed(self)`
  - `test_minimums_clamped` (method, line 19) `def test_minimums_clamped(self)`
  - `test_unknown_key_rejected` (method, line 25) `def test_unknown_key_rejected(self)`
  - `test_budget_confirm_toggle` (method, line 31) `def test_budget_confirm_toggle(self)`
  - `test_gate_blocks_when_declined` (method, line 45) `def test_gate_blocks_when_declined(self, monkeypatch)`
  - `test_gate_pass_when_approved` (method, line 55) `def test_gate_pass_when_approved(self, monkeypatch)`
  - `test_gate_skipped_autonomous` (method, line 65) `def test_gate_skipped_autonomous(self, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_runner.py)

## tests/test_loop_citation_judge.py
- Doc: Citation-first retest and fenced judge prompt integration.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 14) `def sandbox(tmp_path, monkeypatch)`
  - `FakeTraffic` (class, line 22) `class FakeTraffic`
  - `test_citation_verdict_reproduces_without_execution` (function, line 35) `def test_citation_verdict_reproduces_without_execution(sandbox)`
  - `test_citation_verdict_none_without_quote` (function, line 61) `def test_citation_verdict_none_without_quote(sandbox)`
  - `test_citation_verdict_none_when_output_stale` (function, line 68) `def test_citation_verdict_none_when_output_stale(sandbox, monkeypatch)`
  - `test_report_binds_quote_meta` (function, line 84) `def test_report_binds_quote_meta(sandbox)`
  - `test_judge_prompt_fenced_when_enabled` (function, line 92) `def test_judge_prompt_fenced_when_enabled(sandbox, monkeypatch)`
  - `__init__` (method, line 23) `def __init__(self, rows)`
  - `read` (method, line 27) `def read(self, limit)`
  - `record` (method, line 30) `def record(self, kind, command, output, meta)`
  - `FakePool` (class, line 98) `class FakePool`
  - `members` (method, line 99) `def members(self)`
  - `complete` (method, line 102) `def complete(self, prompt, max_tokens)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/boundary.py)

## tests/test_loop_cli_catalog.py
- Doc: BDD tests for planner prompt visibility into routable CLI verbs.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 17) `def sandbox(tmp_path, monkeypatch)`
  - `test_catalog_cli_for_phase_lists_enabled_only` (function, line 56) `def test_catalog_cli_for_phase_lists_enabled_only(sandbox)`
  - `test_prompt_context_carries_allowed_commands` (function, line 66) `def test_prompt_context_carries_allowed_commands(sandbox)`
  - `test_missing_catalog_view_adds_nothing` (function, line 79) `def test_missing_catalog_view_adds_nothing(tmp_path, monkeypatch)`
  - `test_multi_phase_verb_visible_in_each_declared_phase` (function, line 101) `def test_multi_phase_verb_visible_in_each_declared_phase(sandbox, monkeypatch)`
  - `_default` (function, line 47) `def _default(cfg)`
  - `_broken` (function, line 90) `def _broken()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_cli_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/verb_catalog.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/world_model.py)

## tests/test_loop_cold_overview.py
- Doc: Cold debounce + planner overview parity (lazy 0.3.8 coldgraph).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `_old_facts` (function, line 15) `def _old_facts(graph, count, prefix)`
  - `test_compact_debounce_keeps_fresh_hot` (function, line 28) `def test_compact_debounce_keeps_fresh_hot(tmp_path, monkeypatch)`
  - `test_compact_folds_stale_facts` (function, line 41) `def test_compact_folds_stale_facts(tmp_path, monkeypatch)`
  - `test_planner_round_folds_minor_window` (function, line 56) `def test_planner_round_folds_minor_window(tmp_path, monkeypatch)`
  - `test_graph_overview_carries_findings_and_done_totals` (function, line 77) `def test_graph_overview_carries_findings_and_done_totals(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_decision_log.py
- Doc: Tests for the reproducible loop decision ledger and planner determinism.
- Layer: testing
- Language: py
- Symbols:
  - `_Ctx` (class, line 20) `class _Ctx`
  - `test_digest_is_stable_and_bounded` (function, line 33) `def test_digest_is_stable_and_bounded()`
  - `test_context_digest_ignores_mapping_order` (function, line 40) `def test_context_digest_ignores_mapping_order()`
  - `test_context_digest_ignores_service_order` (function, line 46) `def test_context_digest_ignores_service_order()`
  - `test_context_digest_changes_with_state` (function, line 52) `def test_context_digest_changes_with_state()`
  - `test_config_digest_only_tracks_relevant_keys` (function, line 59) `def test_config_digest_only_tracks_relevant_keys()`
  - `test_config_digest_empty_inputs` (function, line 67) `def test_config_digest_empty_inputs()`
  - `test_config_digest_tracks_determinism_flags` (function, line 73) `def test_config_digest_tracks_determinism_flags()`
  - `test_record_and_read_round_trip` (function, line 80) `def test_record_and_read_round_trip(tmp_path)`
  - `test_read_records_skips_corrupt_lines` (function, line 101) `def test_read_records_skips_corrupt_lines(tmp_path)`
  - `test_record_marks_model_fallback_for_llm` (function, line 108) `def test_record_marks_model_fallback_for_llm(tmp_path)`
  - `test_record_never_raises_on_bad_path` (function, line 127) `def test_record_never_raises_on_bad_path(tmp_path)`
  - `test_filtered_rows_bounds_and_shape` (function, line 134) `def test_filtered_rows_bounds_and_shape()`
  - `test_extract_json_contract` (function, line 140) `def test_extract_json_contract()`
  - `test_extract_json_fenced_block` (function, line 145) `def test_extract_json_fenced_block()`
  - `test_extract_json_string_array` (function, line 150) `def test_extract_json_string_array()`
  - `test_extract_line_fallback_on_non_json` (function, line 154) `def test_extract_line_fallback_on_non_json()`
  - `test_extract_dedupes_preserving_order` (function, line 162) `def test_extract_dedupes_preserving_order()`
  - `test_extract_empty_reply` (function, line 166) `def test_extract_empty_reply()`
  - `test_planner_temperature_default_is_greedy` (function, line 171) `def test_planner_temperature_default_is_greedy(monkeypatch)`
  - `test_planner_temperature_reads_payload` (function, line 179) `def test_planner_temperature_reads_payload(monkeypatch)`
  - `test_planner_temperature_clamps_negative` (function, line 188) `def test_planner_temperature_clamps_negative(monkeypatch)`
  - `test_planner_temperature_survives_malformed` (function, line 197) `def test_planner_temperature_survives_malformed(monkeypatch)`
  - `__init__` (method, line 23) `def __init__(self, extra, services)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/__init__.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/worker_agentic.py)

## tests/test_loop_deterministic_first.py
- Doc: Deterministic-first, LLM-last for exploitation intents (lever #5).
- Layer: testing
- Language: py
- Symbols:
  - `worker_env` (function, line 17) `def worker_env(tmp_path, monkeypatch)`
  - `_spy_llm_tiers` (function, line 45) `def _spy_llm_tiers(worker, monkeypatch, calls)`
  - `test_loop_exploit_first_opt_in_default_off` (function, line 56) `def test_loop_exploit_first_opt_in_default_off()`
  - `test_exploit_intent_skips_llm_tiers_when_enabled` (function, line 63) `def test_exploit_intent_skips_llm_tiers_when_enabled(worker_env, monkeypatch)`
  - `test_recon_intent_still_uses_llm_tiers_when_enabled` (function, line 77) `def test_recon_intent_still_uses_llm_tiers_when_enabled(worker_env, monkeypatch)`
  - `test_default_off_keeps_llm_first_for_exploit` (function, line 88) `def test_default_off_keeps_llm_first_for_exploit(worker_env, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_deterministic_mode.py
- Doc: Tests for the reproducible loop mode that prefers heuristic steps.
- Layer: testing
- Language: py
- Symbols:
  - `_Activity` (class, line 17) `class _Activity`
  - `_Worker` (class, line 27) `class _Worker(WorkerAgenticMixin)`
  - `_intent` (function, line 39) `def _intent()`
  - `test_is_placeholder_detects_no_target` (function, line 43) `def test_is_placeholder_detects_no_target()`
  - `test_default_mode_prefixes_llm` (function, line 49) `def test_default_mode_prefixes_llm(monkeypatch)`
  - `test_deterministic_mode_heuristic_wins_and_skips_model` (function, line 57) `def test_deterministic_mode_heuristic_wins_and_skips_model(monkeypatch)`
  - `test_deterministic_mode_falls_back_to_model_on_placeholder` (function, line 65) `def test_deterministic_mode_falls_back_to_model_on_placeholder(monkeypatch)`
  - `test_deterministic_fallback_orders_heuristic_first` (function, line 72) `def test_deterministic_fallback_orders_heuristic_first(monkeypatch)`
  - `test_deterministic_mode_enforces_guard_and_records_decision` (function, line 84) `def test_deterministic_mode_enforces_guard_and_records_decision(monkeypatch, tmp_path)`
  - `test_loop_deterministic_reads_payload` (function, line 111) `def test_loop_deterministic_reads_payload(monkeypatch)`
  - `test_loop_deterministic_survives_error` (function, line 120) `def test_loop_deterministic_survives_error(monkeypatch)`
  - `__init__` (method, line 20) `def __init__(self)`
  - `emit` (method, line 23) `def emit(self)`
  - `__init__` (method, line 30) `def __init__(self, suggested)`
  - `_llm_steps` (method, line 35) `def _llm_steps(self, intent, prior_text)`
  - `_PlaceholderThenReal` (class, line 75) `class _PlaceholderThenReal(_Worker)`
  - `_boom` (function, line 123) `def _boom()`
  - `_llm_steps` (method, line 76) `def _llm_steps(self, intent, prior_text)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/guard_rules.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/__init__.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/worker_agentic.py)

## tests/test_loop_evidence.py
- Doc: Tests for modules.loop.evidence.
- Layer: testing
- Language: py
- Symbols:
  - `FakeTraffic` (class, line 15) `class FakeTraffic`
  - `test_normalize_ws` (function, line 26) `def test_normalize_ws()`
  - `test_verbatim_contains` (function, line 31) `def test_verbatim_contains()`
  - `test_extract_quote_double` (function, line 38) `def test_extract_quote_double()`
  - `test_extract_quote_backtick` (function, line 42) `def test_extract_quote_backtick()`
  - `test_extract_quote_label` (function, line 46) `def test_extract_quote_label()`
  - `test_extract_quote_no_quote` (function, line 50) `def test_extract_quote_no_quote()`
  - `test_verify_hits_fresh_record` (function, line 54) `def test_verify_hits_fresh_record()`
  - `test_verify_rejects_stale_record` (function, line 64) `def test_verify_rejects_stale_record()`
  - `test_verify_no_traffic` (function, line 72) `def test_verify_no_traffic()`
  - `test_replay_executes_and_records` (function, line 76) `def test_replay_executes_and_records()`
  - `test_replay_failure_is_reported` (function, line 84) `def test_replay_failure_is_reported()`
  - `test_replay_empty_command` (function, line 95) `def test_replay_empty_command()`
  - `test_annotate_writes_meta` (function, line 99) `def test_annotate_writes_meta()`
  - `__init__` (method, line 16) `def __init__(self, rows)`
  - `read` (method, line 19) `def read(self, limit)`
  - `record` (method, line 22) `def record(self, kind, command, output, meta)`
  - `boom` (function, line 87) `def boom(command)`
- Depends on: [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/evidence.py)

## tests/test_loop_evidence_wiring.py
- Doc: BDD tests for the loop evidence loop-closure wiring.
- Layer: testing
- Language: py
- Symbols:
  - `sink_log` (function, line 27) `def sink_log()`
  - `_worker` (function, line 49) `def _worker(task_id)`
  - `_intent` (function, line 56) `def _intent(node_id)`
  - `TestShellProofPublication` (class, line 61) `class TestShellProofPublication`
  - `TestWorkerTraces` (class, line 83) `class TestWorkerTraces`
  - `TestTrafficDigest` (class, line 131) `class TestTrafficDigest`
  - `TestEvidenceDualHash` (class, line 142) `class TestEvidenceDualHash`
  - `TestContracts` (class, line 170) `class TestContracts`
  - `fake_record` (function, line 34) `def fake_record()`
  - `test_publishes_exploit_event_with_shell_flag` (method, line 62) `def test_publishes_exploit_event_with_shell_flag(self, sink_log)`
  - `test_junk_output_never_publishes` (method, line 71) `def test_junk_output_never_publishes(self, sink_log)`
  - `test_no_target_no_event` (method, line 77) `def test_no_target_no_event(self, sink_log)`
  - `test_rows_written_reader_schema` (method, line 84) `def test_rows_written_reader_schema(self, tmp_path)`
  - `test_rotation_keeps_tail` (method, line 103) `def test_rotation_keeps_tail(self, tmp_path)`
  - `test_empty_transcripts_write_nothing` (method, line 120) `def test_empty_transcripts_write_nothing(self, tmp_path)`
  - `test_same_output_same_digest_other_output_differs` (method, line 132) `def test_same_output_same_digest_other_output_differs(self)`
  - `test_full_body_hash_and_stored_hash` (method, line 143) `def test_full_body_hash_and_stored_hash(self, tmp_path)`
  - `test_tamper_detected` (method, line 156) `def test_tamper_detected(self, tmp_path)`
  - `test_wiring_sources` (method, line 171) `def test_wiring_sources(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/outcome_bus.py)

## tests/test_loop_exit_gate.py
- Doc: Honest loop endings: exit-code mapping, autonomous gate and headless runner.
- Layer: testing
- Language: py
- Symbols:
  - `_abort_cause_literals` (function, line 14) `def _abort_cause_literals(source)`
  - `test_terminal_autopwn_fallback_cause_is_valid` (function, line 36) `def test_terminal_autopwn_fallback_cause_is_valid()`
  - `test_every_abort_call_site_uses_a_registered_cause` (function, line 42) `def test_every_abort_call_site_uses_a_registered_cause()`
  - `test_loop_exit_code_mapping` (function, line 55) `def test_loop_exit_code_mapping()`
  - `test_autonomous_gate_raises_only_when_env_set` (function, line 90) `def test_autonomous_gate_raises_only_when_env_set(monkeypatch)`
  - `test_write_loop_result_workspace` (function, line 109) `def test_write_loop_result_workspace(tmp_path, monkeypatch)`
  - `test_write_loop_result_sessions_fallback` (function, line 125) `def test_write_loop_result_sessions_fallback(tmp_path, monkeypatch)`
  - `_ExitShell` (class, line 137) `class _ExitShell`
  - `test_headless_catches_systemexit` (function, line 145) `def test_headless_catches_systemexit()`
  - `test_headless_chain_stops_on_failure` (function, line 155) `def test_headless_chain_stops_on_failure()`
  - `test_report_result_prints_verdict` (function, line 176) `def test_report_result_prints_verdict(capsys)`
  - `__init__` (method, line 138) `def __init__(self, code)`
  - `onecmd` (method, line 141) `def onecmd(self, cmd)`
  - `_Shell` (class, line 158) `class _Shell`
  - `__init__` (method, line 159) `def __init__(self)`
  - `onecmd` (method, line 162) `def onecmd(self, cmd)`
- Depends on: [`cli/headless.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/headless.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_runner.py)

## tests/test_loop_fire_pending.py
- Doc: Vertical test: fire-pending intelligence drives a real auto_loop round.
- Layer: testing
- Language: py
- Symbols:
  - `_RecordingShell` (class, line 33) `class _RecordingShell`
  - `fire_report` (function, line 45) `def fire_report(tmp_path, monkeypatch)`
  - `TestCascadeFirePending` (class, line 63) `class TestCascadeFirePending`
  - `TestPlannerFireIntent` (class, line 75) `class TestPlannerFireIntent`
  - `TestWorkerExecutesFireAction` (class, line 105) `class TestWorkerExecutesFireAction`
  - `TestRegistry` (class, line 157) `class TestRegistry`
  - `__init__` (method, line 36) `def __init__(self)`
  - `onecmd_plus_hooks` (method, line 39) `def onecmd_plus_hooks(self, line)`
  - `test_cascade_answers_fire_first` (method, line 64) `def test_cascade_answers_fire_first(self, fire_report)`
  - `test_planner_queues_fire_action` (method, line 76) `def test_planner_queues_fire_action(self, fire_report, monkeypatch)`
  - `test_planner_dedupes_after_first_proposal` (method, line 91) `def test_planner_dedupes_after_first_proposal(self, fire_report, monkeypatch)`
  - `test_steps_expand_verbatim` (method, line 106) `def test_steps_expand_verbatim(self)`
  - `test_registry_routes_and_shell_receives` (method, line 128) `def test_registry_routes_and_shell_receives(self)`
  - `test_lazy_intel_verbs_routable` (method, line 158) `def test_lazy_intel_verbs_routable(self)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/auto_registry.py), [`modules/lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_autofire.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/base.py), [`modules/selection/intel.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/selection/intel.py)

## tests/test_loop_force_graph.py
- Doc: Loop ForceGraph context regression tests (lazy 0.3.12 fidelity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_loop_graph_is_forcegraph_ready` (function, line 15) `def test_loop_graph_is_forcegraph_ready(tmp_path, monkeypatch)`
  - `test_graph_context_surfaces_hubs_and_next` (function, line 32) `def test_graph_context_surfaces_hubs_and_next(tmp_path, monkeypatch)`
  - `test_planner_force_ranks_connected_surface` (function, line 53) `def test_planner_force_ranks_connected_surface(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_guard_audit.py
- Doc: Guard audit filters + tool_use_id source jump (lazy 0.3.11/0.3.12 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 6) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_check_mints_tool_use_id` (function, line 15) `def test_check_mints_tool_use_id(tmp_path, monkeypatch)`
  - `test_audit_filters_action_source_query` (function, line 31) `def test_audit_filters_action_source_query(tmp_path, monkeypatch)`
  - `test_lookup_jumps_to_execution` (function, line 48) `def test_lookup_jumps_to_execution(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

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
- Depends on: [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop_guardrails.py)

## tests/test_loop_handoff_autopwn.py
- Doc: Terminal auto_pwn must fire when the LLM strikes out on the objective.
- Layer: testing
- Language: py
- Symbols:
  - `engine` (function, line 19) `def engine(tmp_path, monkeypatch)`
  - `_strike_out` (function, line 37) `def _strike_out(engine, monkeypatch)`
  - `test_handoff_runs_autopwn_fallback_and_marks_done` (function, line 42) `def test_handoff_runs_autopwn_fallback_and_marks_done(engine, monkeypatch)`
  - `test_handoff_without_shell_still_hands_off` (function, line 60) `def test_handoff_without_shell_still_hands_off(engine, monkeypatch)`
  - `test_handoff_in_save_tokens_mode_skips_autopwn` (function, line 70) `def test_handoff_in_save_tokens_mode_skips_autopwn(engine, monkeypatch)`
  - `_fallback` (function, line 47) `def _fallback(tid, executor, activity)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/__init__.py)

## tests/test_loop_idempotent_retest.py
- Doc: Idempotent retest + effect lock: exploitation verbs are verified, not replayed.
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 17) `def _sandbox(tmp_path, monkeypatch)`
  - `test_is_exploit_command_recognizes_access_verbs` (function, line 24) `def test_is_exploit_command_recognizes_access_verbs()`
  - `test_exploit_target_prefers_command_then_text` (function, line 34) `def test_exploit_target_prefers_command_then_text()`
  - `test_session_verdict_passthrough_for_non_exploit` (function, line 44) `def test_session_verdict_passthrough_for_non_exploit(tmp_path, monkeypatch)`
  - `test_exploit_finding_not_replayed_without_session` (function, line 53) `def test_exploit_finding_not_replayed_without_session(tmp_path, monkeypatch)`
  - `test_exploit_finding_verified_via_live_session` (function, line 73) `def test_exploit_finding_verified_via_live_session(tmp_path, monkeypatch)`
  - `test_claim_effect_dedupes_by_target_vector` (function, line 98) `def test_claim_effect_dedupes_by_target_vector()`
  - `test_claim_effect_fail_open_on_empty` (function, line 111) `def test_claim_effect_fail_open_on_empty()`
  - `test_probe_live_shell_no_session_returns_none` (function, line 117) `def test_probe_live_shell_no_session_returns_none()`
  - `test_terminal_fallback_reuses_live_session` (function, line 123) `def test_terminal_fallback_reuses_live_session(tmp_path, monkeypatch)`
  - `test_terminal_fallback_skips_when_effect_locked` (function, line 145) `def test_terminal_fallback_skips_when_effect_locked(tmp_path, monkeypatch)`
  - `_Node` (class, line 37) `class _Node`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/outcome_bus.py)

## tests/test_loop_intel_projection.py
- Doc: graph_state projects known assets, auto-findings carry class/CVE (bugs 2.4, 2.6).
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 17) `def _sandbox(tmp_path, monkeypatch)`
  - `test_derive_finding_class_maps_marks_and_cve` (function, line 24) `def test_derive_finding_class_maps_marks_and_cve()`
  - `test_report_resolves_technique_from_vulnclass` (function, line 32) `def test_report_resolves_technique_from_vulnclass(tmp_path, monkeypatch)`
  - `test_graph_state_projects_known_assets` (function, line 43) `def test_graph_state_projects_known_assets(tmp_path, monkeypatch)`
  - `test_writeback_finding_has_concrete_class_and_name` (function, line 73) `def test_writeback_finding_has_concrete_class_and_name(tmp_path, monkeypatch)`
  - `_Graph` (class, line 47) `class _Graph`
  - `_FindingService` (class, line 78) `class _FindingService`
  - `_Evidence` (class, line 86) `class _Evidence`
  - `_Graph` (class, line 96) `class _Graph`
  - `_Assets` (class, line 114) `class _Assets`
  - `_Traffic` (class, line 118) `class _Traffic`
  - `overview` (method, line 50) `def overview(self)`
  - `__init__` (method, line 79) `def __init__(self)`
  - `report` (method, line 82) `def report(self)`
  - `__init__` (method, line 87) `def __init__(self)`
  - `add` (method, line 90) `def add(self)`
  - `add_node` (method, line 99) `def add_node(self, kind, text)`
  - `add_edge` (method, line 102) `def add_edge(self)`
  - `has_finding` (method, line 105) `def has_finding(self, text)`
  - `anchors_for` (method, line 108) `def anchors_for(self, node_id)`
  - `anchor` (method, line 111) `def anchor(self)`
  - `insert` (method, line 115) `def insert(self)`
  - `read` (method, line 119) `def read(self, _n)`
  - `bind` (method, line 122) `def bind(self)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

## tests/test_loop_intent_delete.py
- Doc: Intent delete modes regression tests (lazy 0.3.12 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_soft_delete_keeps_outputs_and_notifies` (function, line 17) `def test_soft_delete_keeps_outputs_and_notifies(tmp_path, monkeypatch)`
  - `test_soft_delete_requires_reason` (function, line 37) `def test_soft_delete_requires_reason(tmp_path, monkeypatch)`
  - `test_hard_delete_removes_exclusive_keeps_shared` (function, line 46) `def test_hard_delete_removes_exclusive_keeps_shared(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py)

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
- Depends on: [`modules/loop/lateral_planner.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/lateral_planner.py)

## tests/test_loop_lazymode_first.py
- Doc: Code-mode (lazymode) is the worker's first option.
- Layer: testing
- Language: py
- Symbols:
  - `_result` (function, line 18) `def _result(ok, result, stdout, error, duration)`
  - `worker_env` (function, line 24) `def worker_env(tmp_path, monkeypatch)`
  - `_patch_model` (function, line 53) `def _patch_model(monkeypatch, loop, reply, run_result)`
  - `test_codemode_shell_wins_and_skips_agent` (function, line 61) `def test_codemode_shell_wins_and_skips_agent(worker_env, monkeypatch)`
  - `test_codemode_exploit_without_shell_falls_through` (function, line 82) `def test_codemode_exploit_without_shell_falls_through(worker_env, monkeypatch)`
  - `test_codemode_no_script_falls_through` (function, line 97) `def test_codemode_no_script_falls_through(worker_env, monkeypatch)`
  - `test_codemode_disabled_is_noop` (function, line 114) `def test_codemode_disabled_is_noop(worker_env, monkeypatch)`
  - `test_codemode_recon_owns_on_content` (function, line 129) `def test_codemode_recon_owns_on_content(worker_env, monkeypatch)`
  - `test_execute_tries_codemode_before_agentic` (function, line 149) `def test_execute_tries_codemode_before_agentic(worker_env, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/sdk/lazymode/__init__.py)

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
  - `claim` (function, line 98) `def claim(target)`
- Depends on: [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/leases.py)

## tests/test_loop_leases_integration.py
- Doc: Integration tests: exploration graph claims ride on SQLite leases.
- Layer: testing
- Language: py
- Symbols:
  - `graph` (function, line 11) `def graph(tmp_path, monkeypatch)`
  - `test_claim_acquires_lease` (function, line 25) `def test_claim_acquires_lease(graph)`
  - `test_second_claim_blocked_by_lease` (function, line 33) `def test_second_claim_blocked_by_lease(graph)`
  - `test_settle_on_exhausted_blocks_reclaim` (function, line 40) `def test_settle_on_exhausted_blocks_reclaim(graph)`
  - `test_requeue_releases_lease` (function, line 49) `def test_requeue_releases_lease(graph)`
  - `test_budget_check_includes_token_verdict` (function, line 58) `def test_budget_check_includes_token_verdict(tmp_path, monkeypatch)`
  - `test_token_guard_fail_soft` (function, line 67) `def test_token_guard_fail_soft(tmp_path, monkeypatch)`
  - `test_lease_store_disabled` (function, line 74) `def test_lease_store_disabled(monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/loop/__init__.py)


Next: [KB_tests_p19.md](Agent-KB_tests_p19)
