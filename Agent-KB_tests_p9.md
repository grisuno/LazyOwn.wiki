# Subsystem: tests (page 9 of 13)
Previous: [KB_tests_p8.md](Agent-KB_tests_p8)

## tests/test_loop_manager.py
- Doc: Tests for modules.loop_manager — safe autonomous loop orchestration.
- Layer: testing
- Language: py
- Symbols:
  - `loops_dir` (function, line 37) `def loops_dir()`
  - `stub_script` (function, line 43) `def stub_script(tmp_path)`
  - `manager` (function, line 56) `def manager(loops_dir, stub_script)`
  - `TestValidateTarget` (class, line 64) `class TestValidateTarget`
  - `TestSanitizeGoal` (class, line 95) `class TestSanitizeGoal`
  - `TestClampInt` (class, line 123) `class TestClampInt`
  - `TestValidateLoopId` (class, line 138) `class TestValidateLoopId`
  - `TestSpawnAndRegistry` (class, line 151) `class TestSpawnAndRegistry`
  - `TestLogReading` (class, line 220) `class TestLogReading`
  - `TestStop` (class, line 249) `class TestStop`
  - `TestLifecycle` (class, line 280) `class TestLifecycle`
  - `test_accepts_ipv4` (method, line 65) `def test_accepts_ipv4(self)`
  - `test_accepts_ipv6` (method, line 68) `def test_accepts_ipv6(self)`
  - `test_strips_whitespace` (method, line 71) `def test_strips_whitespace(self)`
  - `test_rejects_hostname` (method, line 74) `def test_rejects_hostname(self)`
  - `test_rejects_command_injection` (method, line 78) `def test_rejects_command_injection(self)`
  - `test_rejects_metacharacters` (method, line 82) `def test_rejects_metacharacters(self)`
  - `test_rejects_non_string` (method, line 86) `def test_rejects_non_string(self)`
  - `test_rejects_empty` (method, line 90) `def test_rejects_empty(self)`
  - `test_defaults_on_empty` (method, line 96) `def test_defaults_on_empty(self)`
  - `test_collapses_whitespace` (method, line 100) `def test_collapses_whitespace(self)`
  - `test_rejects_newlines` (method, line 103) `def test_rejects_newlines(self)`
  - `test_rejects_quotes` (method, line 107) `def test_rejects_quotes(self)`
  - `test_rejects_semicolons` (method, line 111) `def test_rejects_semicolons(self)`
  - `test_rejects_too_long` (method, line 115) `def test_rejects_too_long(self)`
  - `test_accepts_plain_words` (method, line 119) `def test_accepts_plain_words(self)`
  - `test_default_on_none` (method, line 124) `def test_default_on_none(self)`
  - `test_clamps_low` (method, line 127) `def test_clamps_low(self)`
  - `test_clamps_high` (method, line 130) `def test_clamps_high(self)`
  - `test_rejects_non_numeric` (method, line 133) `def test_rejects_non_numeric(self)`
  - `test_accepts_hex32` (method, line 139) `def test_accepts_hex32(self)`
  - `test_rejects_traversal` (method, line 142) `def test_rejects_traversal(self)`
  - `test_rejects_non_hex` (method, line 146) `def test_rejects_non_hex(self)`
  - `test_start_spawns_and_records` (method, line 152) `def test_start_spawns_and_records(self, manager, loops_dir)`
  - `test_argv_has_no_shell` (method, line 164) `def test_argv_has_no_shell(self, manager)`
  - `test_invalid_kind_rejected` (method, line 179) `def test_invalid_kind_rejected(self, manager)`
  - `test_invalid_target_rejected` (method, line 183) `def test_invalid_target_rejected(self, manager)`
  - `test_concurrency_cap` (method, line 187) `def test_concurrency_cap(self, manager)`
  - `test_list_loops_sorted_newest_first` (method, line 195) `def test_list_loops_sorted_newest_first(self, manager)`
  - `test_registry_survives_restart` (method, line 205) `def test_registry_survives_restart(self, manager, loops_dir)`
  - `test_metadata_written` (method, line 212) `def test_metadata_written(self, manager, loops_dir)`
  - `test_read_log_chunk` (method, line 221) `def test_read_log_chunk(self, manager, loops_dir)`
  - `test_read_log_unknown_loop` (method, line 229) `def test_read_log_unknown_loop(self, manager)`
  - `test_read_log_confinement` (method, line 233) `def test_read_log_confinement(self, manager, loops_dir)`
  - `test_read_log_offset_beyond_size` (method, line 241) `def test_read_log_offset_beyond_size(self, manager)`
  - `test_stop_terminates_process` (method, line 250) `def test_stop_terminates_process(self, manager)`
  - `test_stop_unknown_loop` (method, line 262) `def test_stop_unknown_loop(self, manager)`
  - `test_stop_finished_loop_rejected` (method, line 266) `def test_stop_finished_loop_rejected(self, manager)`
  - `test_quick_exit_marks_finished` (method, line 281) `def test_quick_exit_marks_finished(self, loops_dir, tmp_path)`
  - `test_sigterm_resistant_process_is_killed` (method, line 296) `def test_sigterm_resistant_process_is_killed(self, loops_dir, tmp_path)`
  - `test_summary_shape` (method, line 313) `def test_summary_shape(self, manager)`
- Depends on: [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_manager.py)

## tests/test_loop_model_retry.py
- Doc: BDD for model-error backoff and quota-block bookkeeping.
- Layer: testing
- Language: py
- Symbols:
  - `_payload` (function, line 16) `def _payload(monkeypatch)`
  - `test_model_error_policy_clamps_and_reads_payload` (function, line 22) `def test_model_error_policy_clamps_and_reads_payload(monkeypatch)`
  - `test_model_error_backoff_is_exponential_and_capped` (function, line 32) `def test_model_error_backoff_is_exponential_and_capped(monkeypatch)`
  - `test_task_store_round_trips_blocked_reason` (function, line 42) `def test_task_store_round_trips_blocked_reason(tmp_path, monkeypatch)`
  - `test_mark_intent_quota_blocked_annotates_node_and_store` (function, line 55) `def test_mark_intent_quota_blocked_annotates_node_and_store(tmp_path, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_no_repeat.py
- Doc: BDD for the no-repeat and evidence-hygiene contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 13) `def _engine(tmp_path, monkeypatch)`
  - `test_natural_language_run_action_is_not_a_command` (function, line 27) `def test_natural_language_run_action_is_not_a_command()`
  - `test_action_family_collapses_wording_and_tools` (function, line 37) `def test_action_family_collapses_wording_and_tools()`
  - `test_dashboard_noise_is_stripped_before_evidence_analysis` (function, line 48) `def test_dashboard_noise_is_stripped_before_evidence_analysis()`
  - `test_ping_with_dashboard_noise_creates_no_finding` (function, line 67) `def test_ping_with_dashboard_noise_creates_no_finding(tmp_path, monkeypatch)`
  - `test_completed_bloodhound_family_blocks_reworded_repeat` (function, line 94) `def test_completed_bloodhound_family_blocks_reworded_repeat(tmp_path, monkeypatch)`
  - `test_bloodhound_zip_credits_the_goal` (function, line 112) `def test_bloodhound_zip_credits_the_goal(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/command_sanitize.py)

## tests/test_loop_parallel_workers.py
- Doc: BDD for the continuous parallel worker pool.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 18) `def _engine(tmp_path, monkeypatch)`
  - `_only_worker_stage` (function, line 32) `def _only_worker_stage(monkeypatch)`
  - `_add_intents` (function, line 38) `def _add_intents(loop, task_id, count)`
  - `_tracking_runner` (function, line 44) `def _tracking_runner(delay)`
  - `test_one_worker_drains_every_pending_intent` (function, line 61) `def test_one_worker_drains_every_pending_intent(tmp_path, monkeypatch)`
  - `test_workers_execute_intents_concurrently` (function, line 73) `def test_workers_execute_intents_concurrently(tmp_path, monkeypatch)`
  - `_run` (function, line 48) `def _run(worker, node, executor)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)

## tests/test_loop_planner_contract.py
- Doc: Server-side contract for the planner's add_intent tool.
- Layer: testing
- Language: py
- Symbols:
  - `_planner` (function, line 8) `def _planner(tmp_path, monkeypatch)`
  - `test_batch_limit_is_four` (function, line 27) `def test_batch_limit_is_four(tmp_path, monkeypatch)`
  - `test_empty_and_command_intents_are_rejected` (function, line 35) `def test_empty_and_command_intents_are_rejected(tmp_path, monkeypatch)`
  - `test_parent_ids_must_be_existing_facts_or_findings` (function, line 42) `def test_parent_ids_must_be_existing_facts_or_findings(tmp_path, monkeypatch)`
  - `test_edited_batch_assets_are_validated` (function, line 54) `def test_edited_batch_assets_are_validated(tmp_path, monkeypatch)`
  - `test_detection_cut_semantics_are_positional` (function, line 63) `def test_detection_cut_semantics_are_positional(tmp_path, monkeypatch)`
  - `test_detection_penalties_tolerate_oracle_failure` (function, line 77) `def test_detection_penalties_tolerate_oracle_failure(tmp_path, monkeypatch)`
  - `test_detection_penalties_tolerate_malformed_limits` (function, line 92) `def test_detection_penalties_tolerate_malformed_limits(tmp_path, monkeypatch)`
  - `_boom` (function, line 84) `def _boom(summary, phase)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)

## tests/test_loop_planner_dedupe.py
- Doc: Dedupe contract for planner intents.
- Layer: testing
- Language: py
- Symbols:
  - `_planner` (function, line 8) `def _planner(tmp_path, monkeypatch)`
  - `test_same_summary_assets_and_lineage_is_duplicate` (function, line 27) `def test_same_summary_assets_and_lineage_is_duplicate(tmp_path, monkeypatch)`
  - `test_different_assets_are_not_duplicate` (function, line 39) `def test_different_assets_are_not_duplicate(tmp_path, monkeypatch)`
  - `test_different_lineage_is_not_duplicate` (function, line 49) `def test_different_lineage_is_not_duplicate(tmp_path, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_runner.py)

## tests/test_loop_stage_summary.py
- Doc: Loop stages fail soft but are always recorded, never silent.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 10) `def _engine()`
  - `test_stage_success_is_recorded_ok` (function, line 14) `def test_stage_success_is_recorded_ok()`
  - `test_stage_failure_returns_default_and_records_error` (function, line 23) `def test_stage_failure_returns_default_and_records_error()`
  - `test_stage_failure_does_not_propagate` (function, line 35) `def test_stage_failure_does_not_propagate()`
  - `_boom` (function, line 26) `def _boom()`
  - `_boom` (function, line 38) `def _boom()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## tests/test_loop_terminal_fallback.py
- Doc: BDD for the terminal auto_pwn fallback on timeout.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 14) `def _engine(tmp_path, monkeypatch)`
  - `test_terminal_auto_pwn_runs_after_task_timeout` (function, line 28) `def test_terminal_auto_pwn_runs_after_task_timeout(tmp_path, monkeypatch)`
  - `_round` (function, line 36) `def _round(task_id, round_index, workers, executor)`
  - `_fallback` (function, line 45) `def _fallback(task_id, executor, activity)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_terminal_guard.py
- Doc: Terminal guard: a settled task is never reopened by a late writer.
- Layer: testing
- Language: py
- Symbols:
  - `test_late_writer_cannot_replace_terminal_state` (function, line 8) `def test_late_writer_cannot_replace_terminal_state()`
  - `test_non_terminal_writer_passes_through` (function, line 16) `def test_non_terminal_writer_passes_through()`
  - `test_terminal_set_is_closed` (function, line 20) `def test_terminal_set_is_closed()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_terminal_reason.py
- Doc: Tests for typed terminal reasons.
- Layer: testing
- Language: py
- Symbols:
  - `test_reason_to_intent_state_is_total` (function, line 8) `def test_reason_to_intent_state_is_total()`
  - `test_budget_and_abort_classification` (function, line 17) `def test_budget_and_abort_classification()`
  - `test_fallback_summary_names_intent` (function, line 24) `def test_fallback_summary_names_intent()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_text_tool.py
- Doc: BDD for the text-tool loop on completion-only models.
- Layer: testing
- Language: py
- Symbols:
  - `_Activity` (class, line 19) `class _Activity`
  - `_Graph` (class, line 27) `class _Graph`
  - `_Store` (class, line 41) `class _Store`
  - `_Repeats` (class, line 46) `class _Repeats`
  - `_Budget` (class, line 53) `class _Budget`
  - `_Pool` (class, line 58) `class _Pool`
  - `_Worker` (class, line 71) `class _Worker(WorkerAgenticMixin)`
  - `_Intent` (class, line 97) `class _Intent`
  - `test_parse_text_tool_run_and_finish` (function, line 102) `def test_parse_text_tool_run_and_finish()`
  - `test_text_tool_loop_executes_commands_and_finishes` (function, line 111) `def test_text_tool_loop_executes_commands_and_finishes(monkeypatch)`
  - `test_text_tool_loop_rejects_fragment_and_does_not_claim` (function, line 137) `def test_text_tool_loop_rejects_fragment_and_does_not_claim(monkeypatch)`
  - `test_llm_refusal_is_rejected_as_intent` (function, line 159) `def test_llm_refusal_is_rejected_as_intent()`
  - `test_resolve_agentic_model_prefers_configured_backend` (function, line 168) `def test_resolve_agentic_model_prefers_configured_backend(monkeypatch)`
  - `test_prefer_text_tools_for_local_backend` (function, line 202) `def test_prefer_text_tools_for_local_backend(monkeypatch)`
  - `test_text_tool_prompt_includes_known_credentials_and_guidance` (function, line 216) `def test_text_tool_prompt_includes_known_credentials_and_guidance(monkeypatch)`
  - `test_parse_text_tool_supports_fact_and_finding_writes` (function, line 236) `def test_parse_text_tool_supports_fact_and_finding_writes()`
  - `test_text_tool_loop_records_fact_and_finding` (function, line 246) `def test_text_tool_loop_records_fact_and_finding(monkeypatch)`
  - `__init__` (method, line 20) `def __init__(self)`
  - `emit` (method, line 23) `def emit(self, worker, kind, text, intent_id, tool_use_id)`
  - `__init__` (method, line 28) `def __init__(self)`
  - `add_node` (method, line 32) `def add_node(self, kind, text, state, priority, meta)`
  - `add_edge` (method, line 37) `def add_edge(self, src, dst, kind)`
  - `get` (method, line 42) `def get(self, task_id)`
  - `record` (method, line 49) `def record(self, command)`
  - `check` (method, line 54) `def check(self, task_id)`
  - `__init__` (method, line 59) `def __init__(self, replies)`
  - `members` (method, line 63) `def members(self)`
  - `complete` (method, line 66) `def complete(self, prompt, max_tokens, members, task_id, honor_routing, temperature)`
  - `__init__` (method, line 75) `def __init__(self, replies)`
  - `_target_for` (method, line 83) `def _target_for(self, intent)`
  - `_agent_os_hint` (method, line 86) `def _agent_os_hint(self, intent)`
  - `_codegen_members` (method, line 89) `def _codegen_members(self, members)`
  - `_guard_step` (method, line 92) `def _guard_step(self, intent, command, executor, budget, intercept, retry_state)`
  - `_Pool` (class, line 173) `class _Pool`
  - `_raw` (function, line 182) `def _raw(config, backend)`
  - `_payload` (function, line 205) `def _payload()`
  - `members` (method, line 174) `def members(self)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_agent.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/tokens.py)

## tests/test_loop_tool_protocol.py
- Doc: Parser tolerates prose, fences, and markdown tool-call lines.
- Layer: testing
- Language: py
- Symbols:
  - `test_bare_json` (function, line 8) `def test_bare_json()`
  - `test_prose_around_json_is_scanned` (function, line 15) `def test_prose_around_json_is_scanned()`
  - `test_fenced_json` (function, line 20) `def test_fenced_json()`
  - `test_markdown_tool_call_line` (function, line 25) `def test_markdown_tool_call_line()`
  - `test_allowed_filter_rejects_unknown_tool` (function, line 30) `def test_allowed_filter_rejects_unknown_tool()`
  - `test_nested_tool_call_object` (function, line 34) `def test_nested_tool_call_object()`
  - `test_xml_function_call` (function, line 39) `def test_xml_function_call()`
- Depends on: [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/tool_protocol.py)

## tests/test_loop_tool_registry.py
- Doc: Tests for the harness tool catalogue and lane resolution.
- Layer: testing
- Language: py
- Symbols:
  - `test_lane_bindings_separate_planner_and_worker` (function, line 8) `def test_lane_bindings_separate_planner_and_worker()`
  - `test_scalar_defaults_are_injected_without_overwriting` (function, line 17) `def test_scalar_defaults_are_injected_without_overwriting()`
  - `test_guarded_tool_never_raises` (function, line 24) `def test_guarded_tool_never_raises()`
  - `test_resolve_tools_filters_by_lane` (function, line 32) `def test_resolve_tools_filters_by_lane()`
  - `boom` (function, line 25) `def boom(_value)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_toolcall_trigger.py
- Doc: BDD for precise tool-call triggers.
- Layer: testing
- Language: py
- Symbols:
  - `_env` (function, line 12) `def _env(tmp_path, monkeypatch)`
  - `test_activity_count_and_since_watermark` (function, line 23) `def test_activity_count_and_since_watermark(tmp_path, monkeypatch)`
  - `test_toolcall_trigger_carries_input_and_output` (function, line 37) `def test_toolcall_trigger_carries_input_and_output(tmp_path, monkeypatch)`
  - `test_toolcall_trigger_filters_by_tool_name` (function, line 59) `def test_toolcall_trigger_filters_by_tool_name(tmp_path, monkeypatch)`
  - `test_toolcall_trigger_ignores_non_tool_activity` (function, line 73) `def test_toolcall_trigger_ignores_non_tool_activity(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_triggers.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_triggers.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)

## tests/test_loop_trigger_merge.py
- Doc: Trigger merge and concurrency policy tests.
- Layer: testing
- Language: py
- Symbols:
  - `test_merge_defaults_to_first_hit` (function, line 8) `def test_merge_defaults_to_first_hit()`
  - `test_merge_by_task_keeps_first_per_task` (function, line 13) `def test_merge_by_task_keeps_first_per_task()`
  - `test_merge_all_keeps_every_hit` (function, line 18) `def test_merge_all_keeps_every_hit()`
  - `test_concurrency_is_serial_by_default_and_clamped` (function, line 23) `def test_concurrency_is_serial_by_default_and_clamped()`
  - `test_merge_hits_uses_each_trigger_policy` (function, line 32) `def test_merge_hits_uses_each_trigger_policy()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_loop_trigger_watermarks.py
- Doc: Trigger watermark and merge policy tests.
- Layer: testing
- Language: py
- Symbols:
  - `test_hint_fingerprint_is_stable_and_version_sensitive` (function, line 8) `def test_hint_fingerprint_is_stable_and_version_sensitive()`
  - `test_prune_hint_fingerprints_drops_stale_and_bad_rows` (function, line 16) `def test_prune_hint_fingerprints_drops_stale_and_bad_rows()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## tests/test_loop_triggered_agent.py
- Doc: BDD for event-driven specialist agents (triggered runs).
- Layer: testing
- Language: py
- Symbols:
  - `_isolated` (function, line 17) `def _isolated(tmp_path, monkeypatch)`
  - `_Pool` (class, line 30) `class _Pool`
  - `agent_env` (function, line 43) `def agent_env(tmp_path, monkeypatch)`
  - `test_spec_for_requires_agent_and_defaults_action` (function, line 51) `def test_spec_for_requires_agent_and_defaults_action()`
  - `test_trigger_store_persists_agent_fields_and_due_carries_them` (function, line 62) `def test_trigger_store_persists_agent_fields_and_due_carries_them(tmp_path, monkeypatch)`
  - `test_run_one_writes_fact_through_pool_fallback` (function, line 85) `def test_run_one_writes_fact_through_pool_fallback(agent_env)`
  - `test_run_one_hint_action_creates_pending_hint` (function, line 109) `def test_run_one_hint_action_creates_pending_hint(agent_env)`
  - `test_run_hits_skips_triggers_without_agent` (function, line 131) `def test_run_hits_skips_triggers_without_agent(agent_env)`
  - `test_dispatch_hits_runs_inline_under_fake_thread` (function, line 138) `def test_dispatch_hits_runs_inline_under_fake_thread(agent_env, monkeypatch)`
  - `__init__` (method, line 33) `def __init__(self, reply)`
  - `complete` (method, line 37) `def complete(self, prompt, max_tokens, task_id)`
  - `_InlineThread` (class, line 143) `class _InlineThread`
  - `__init__` (method, line 144) `def __init__(self, target, daemon, name)`
  - `start` (method, line 147) `def start(self)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/triggered_agent.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_triggers.py)

## tests/test_loop_verb_capabilities.py
- Doc: Verb capability metadata downgrades privileged verbs unattended (bug 2.5).  lazynmap needs root...
- Layer: testing
- Language: py
- Symbols:
  - `test_requires_privilege_flags_only_privileged_verbs` (function, line 18) `def test_requires_privilege_flags_only_privileged_verbs()`
  - `test_capability_of_returns_record_or_empty` (function, line 27) `def test_capability_of_returns_record_or_empty()`
  - `test_downgrade_rewrites_lazynmap_to_unprivileged_scan` (function, line 37) `def test_downgrade_rewrites_lazynmap_to_unprivileged_scan()`
  - `test_downgrade_leaves_non_privileged_commands_untouched` (function, line 47) `def test_downgrade_leaves_non_privileged_commands_untouched()`
  - `test_bridge_invocations_resolve_capabilities_from_exploit_spec` (function, line 52) `def test_bridge_invocations_resolve_capabilities_from_exploit_spec()`
  - `test_relay_capture_script_resolves_to_a_root_capability` (function, line 75) `def test_relay_capture_script_resolves_to_a_root_capability()`
  - `test_bridge_unknown_id_fails_open` (function, line 85) `def test_bridge_unknown_id_fails_open()`
  - `test_worker_downgrade_depends_on_sudo_availability` (function, line 91) `def test_worker_downgrade_depends_on_sudo_availability(monkeypatch)`
  - `test_guard_step_wires_the_capability_downgrade` (function, line 107) `def test_guard_step_wires_the_capability_downgrade()`
  - `test_prompts_no_longer_hard_prefer_lazynmap` (function, line 113) `def test_prompts_no_longer_hard_prefer_lazynmap()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/verb_capabilities.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)

## tests/test_loop_worker_context.py
- Doc: BDD for the worker-specific context view.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 14) `def _engine(tmp_path, monkeypatch)`
  - `test_worker_view_drops_coverage_and_untested` (function, line 29) `def test_worker_view_drops_coverage_and_untested(tmp_path, monkeypatch)`
  - `test_worker_view_keeps_goals_and_findings` (function, line 47) `def test_worker_view_keeps_goals_and_findings(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_worker_terminal.py
- Doc: Terminal state contract for the worker lane.
- Layer: testing
- Language: py
- Symbols:
  - `test_budget_end_marks_exhausted_not_failed` (function, line 8) `def test_budget_end_marks_exhausted_not_failed()`
  - `test_model_failure_marks_blocked` (function, line 13) `def test_model_failure_marks_blocked()`
  - `test_settlement_keeps_write_tools_for_the_flush` (function, line 17) `def test_settlement_keeps_write_tools_for_the_flush()`
  - `test_worker_settlement_prompt_matches_family` (function, line 25) `def test_worker_settlement_prompt_matches_family()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_worker_tool_lane.py
- Doc: Tests for the worker lane contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_worker_lane_has_execution_and_write_tools` (function, line 8) `def test_worker_lane_has_execution_and_write_tools()`
  - `test_narrow_removes_planning_tools` (function, line 16) `def test_narrow_removes_planning_tools()`
  - `test_settlement_removes_execution_tools` (function, line 22) `def test_settlement_removes_execution_tools()`
  - `test_task_timeout_planner_settlement_has_no_new_intents` (function, line 30) `def test_task_timeout_planner_settlement_has_no_new_intents()`
  - `test_write_counts_distinguish_explored_from_persisted` (function, line 36) `def test_write_counts_distinguish_explored_from_persisted()`
  - `test_terminal_state_mapping` (function, line 44) `def test_terminal_state_mapping()`
  - `test_narrow_specs_removes_planning_tools` (function, line 49) `def test_narrow_specs_removes_planning_tools()`
  - `test_settlement_specs_removes_execution_tools` (function, line 54) `def test_settlement_specs_removes_execution_tools()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_worker_writeback.py
- Doc: Write-back contract: one fact per intent, no UI noise.
- Layer: testing
- Language: py
- Symbols:
  - `test_one_fact_per_intent_is_the_default` (function, line 8) `def test_one_fact_per_intent_is_the_default()`
  - `test_explored_without_writes_is_not_persisted` (function, line 15) `def test_explored_without_writes_is_not_persisted()`
  - `test_assets_and_findings_are_separate_counters` (function, line 19) `def test_assets_and_findings_are_separate_counters()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_wrapup_families.py
- Doc: Tests for settlement families and tool policy.
- Layer: testing
- Language: py
- Symbols:
  - `test_per_run_worker_disables_execution_tools` (function, line 8) `def test_per_run_worker_disables_execution_tools()`
  - `test_task_timeout_planner_disables_new_intents` (function, line 15) `def test_task_timeout_planner_disables_new_intents()`
  - `test_unknown_family_defaults_to_per_run` (function, line 21) `def test_unknown_family_defaults_to_per_run()`
  - `test_settlement_turns_is_bounded` (function, line 26) `def test_settlement_turns_is_bounded()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_wrapup_levels.py
- Doc: BDD for two-level wrap-up semantics.
- Layer: testing
- Language: py
- Symbols:
  - `test_task_settlement_reason_maps_terminal_statuses` (function, line 13) `def test_task_settlement_reason_maps_terminal_statuses()`
  - `test_task_timeout_planner_forbids_new_intents` (function, line 23) `def test_task_timeout_planner_forbids_new_intents()`
  - `test_per_run_planner_timeout_keeps_planning_alive` (function, line 31) `def test_per_run_planner_timeout_keeps_planning_alive()`
  - `test_task_timeout_worker_stops_probing` (function, line 40) `def test_task_timeout_worker_stops_probing()`
  - `test_per_run_worker_timeout_stops_tools_but_not_task` (function, line 48) `def test_per_run_worker_timeout_stops_tools_but_not_task()`
  - `test_terminal_fallback_eligible_covers_timeout_and_exhausted` (function, line 56) `def test_terminal_fallback_eligible_covers_timeout_and_exhausted()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)


Next: [KB_tests_p10.md](Agent-KB_tests_p10)
