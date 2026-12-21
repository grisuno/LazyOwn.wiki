# Subsystem: tests (page 26 of 39)
Previous: [KB_tests_p25.md](Agent-KB_tests_p25)

## tests/test_loop_leases_integration.py
- Doc: Integration tests: exploration graph claims ride on SQLite leases.
- Layer: testing
- Language: py
- Symbols:
  - `graph` (function, line 12) `def graph(tmp_path, monkeypatch)`
  - `test_claim_acquires_lease` (function, line 26) `def test_claim_acquires_lease(graph)`
  - `test_second_claim_blocked_by_lease` (function, line 34) `def test_second_claim_blocked_by_lease(graph)`
  - `test_settle_on_exhausted_blocks_reclaim` (function, line 41) `def test_settle_on_exhausted_blocks_reclaim(graph)`
  - `test_requeue_releases_lease` (function, line 50) `def test_requeue_releases_lease(graph)`
  - `test_budget_check_includes_token_verdict` (function, line 59) `def test_budget_check_includes_token_verdict(tmp_path, monkeypatch)`
  - `test_token_guard_fail_soft` (function, line 68) `def test_token_guard_fail_soft(tmp_path, monkeypatch)`
  - `test_lease_store_disabled` (function, line 75) `def test_lease_store_disabled(monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_lessons.py
- Doc: Terminal-task lesson extraction modes.
- Layer: testing
- Language: py
- Symbols:
  - `_mode` (function, line 10) `def _mode(monkeypatch, mode, enabled)`
  - `test_mode_normalises_and_respects_enabled` (function, line 16) `def test_mode_normalises_and_respects_enabled(monkeypatch)`
  - `test_off_mode_extracts_nothing` (function, line 25) `def test_off_mode_extracts_nothing(monkeypatch)`
  - `test_shadow_mode_extracts_and_persists` (function, line 34) `def test_shadow_mode_extracts_and_persists(monkeypatch)`
  - `test_task_rows_filters_by_task_and_keeps_newest` (function, line 45) `def test_task_rows_filters_by_task_and_keeps_newest(monkeypatch)`
  - `test_payload_is_json_ready` (function, line 58) `def test_payload_is_json_ready(monkeypatch)`
  - `test_inject_mode_turns_on_prompt_lessons` (function, line 68) `def test_inject_mode_turns_on_prompt_lessons(monkeypatch)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_llm_extract.py
- Doc: BDD for hardened LLM step extraction.
- Layer: testing
- Language: py
- Symbols:
  - `test_json_fragment_is_rejected` (function, line 15) `def test_json_fragment_is_rejected()`
  - `test_truncated_json_still_recovers_complete_command_field` (function, line 23) `def test_truncated_json_still_recovers_complete_command_field()`
  - `test_prose_with_embedded_json_yields_no_commands` (function, line 29) `def test_prose_with_embedded_json_yields_no_commands()`
  - `test_fragment_only_reply_yields_no_commands` (function, line 34) `def test_fragment_only_reply_yields_no_commands()`
  - `test_valid_json_array_is_parsed` (function, line 40) `def test_valid_json_array_is_parsed()`
  - `test_bare_line_reply_still_parses` (function, line 45) `def test_bare_line_reply_still_parses()`
  - `test_prose_guard_rejects_json_fragment` (function, line 49) `def test_prose_guard_rejects_json_fragment()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_llm_metrics.py
- Doc: Local LLM runtime metrics and scheduler contracts.
- Layer: testing
- Language: py
- Symbols:
  - `test_metrics_record_summary_and_reset` (function, line 12) `def test_metrics_record_summary_and_reset()`
  - `test_scheduler_orders_priority_and_fifo` (function, line 51) `def test_scheduler_orders_priority_and_fifo()`
  - `test_scheduler_timeout_and_reset` (function, line 86) `def test_scheduler_timeout_and_reset()`
  - `first` (function, line 57) `def first()`
  - `waiting` (function, line 63) `def waiting(priority, label)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_llm_profile_surface.py
- Doc: Local Qwen profile and metric surfaces: Flask routes and configurator.
- Layer: testing
- Language: py
- Symbols:
  - `payload_store` (function, line 16) `def payload_store(monkeypatch)`
  - `_app` (function, line 37) `def _app()`
  - `_auth` (function, line 53) `def _auth(monkeypatch)`
  - `test_manifest_exposes_llm_profile_surface` (function, line 59) `def test_manifest_exposes_llm_profile_surface()`
  - `test_flask_llm_profile_get_and_post` (function, line 69) `def test_flask_llm_profile_get_and_post(payload_store, monkeypatch)`
  - `test_configurator_local_llm_snapshot_and_apply` (function, line 89) `def test_configurator_local_llm_snapshot_and_apply(payload_store)`
  - `test_llm_page_includes_profile_and_metrics_controls` (function, line 104) `def test_llm_page_includes_profile_and_metrics_controls()`
  - `_load` (function, line 19) `def _load(target)`
  - `_save` (function, line 22) `def _save(data, target)`
  - `login` (function, line 46) `def login()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`lazyc2/blueprints/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/configurator.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_llm_resilience.py
- Doc: LLM retry layers, wall-clock settle, stall-guard (lazy 0.3.8/0.3.9 parity).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_empty_reply_replays_before_failover` (function, line 16) `def test_empty_reply_replays_before_failover(tmp_path, monkeypatch)`
  - `test_empty_budget_exhausted_moves_to_next_member` (function, line 35) `def test_empty_budget_exhausted_moves_to_next_member(tmp_path, monkeypatch)`
  - `test_error_reply_fails_over_instead_of_becoming_content` (function, line 55) `def test_error_reply_fails_over_instead_of_becoming_content(tmp_path, monkeypatch)`
  - `test_worker_llm_steps_filtered_by_scope_and_tooling` (function, line 71) `def test_worker_llm_steps_filtered_by_scope_and_tooling(tmp_path, monkeypatch)`
  - `test_wall_clock_settles_partial_not_hard_kill` (function, line 104) `def test_wall_clock_settles_partial_not_hard_kill(tmp_path, monkeypatch)`
  - `test_stall_guard_forces_intent_when_nothing_open` (function, line 129) `def test_stall_guard_forces_intent_when_nothing_open(tmp_path, monkeypatch)`
  - `test_task_llm_chain_quota_failover` (function, line 148) `def test_task_llm_chain_quota_failover(tmp_path, monkeypatch)`
  - `test_raw_llm_recording_toggle` (function, line 185) `def test_raw_llm_recording_toggle(tmp_path, monkeypatch)`
  - `test_raw_llm_recording_carries_task_and_model` (function, line 205) `def test_raw_llm_recording_carries_task_and_model(tmp_path, monkeypatch)`
  - `test_llm_context_budget_roundtrip` (function, line 228) `def test_llm_context_budget_roundtrip(tmp_path, monkeypatch)`
  - `test_planner_uses_bound_task_chain` (function, line 240) `def test_planner_uses_bound_task_chain(tmp_path, monkeypatch)`
  - `scripted` (function, line 24) `def scripted(model, prompt, max_tokens)`
  - `first_empty_then_ok` (function, line 43) `def first_empty_then_ok(model, prompt, max_tokens)`
  - `error_then_ok` (function, line 62) `def error_then_ok(model, prompt, max_tokens)`
  - `scripted` (function, line 79) `def scripted(model, prompt, max_tokens)`
  - `scripted` (function, line 163) `def scripted(model, prompt, max_tokens)`
  - `scripted_next` (function, line 176) `def scripted_next(model, prompt, max_tokens)`
  - `scripted` (function, line 250) `def scripted(model, prompt, max_tokens)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_llm_rotation.py
- Doc: Per-intent LLM chain rotation and quota pin fallback.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 8) `def _engine(tmp_path, monkeypatch)`
  - `test_task_store_rotation_flag_roundtrip_and_default` (function, line 23) `def test_task_store_rotation_flag_roundtrip_and_default(tmp_path, monkeypatch)`
  - `test_rotation_spreads_concurrent_intents_across_members` (function, line 39) `def test_rotation_spreads_concurrent_intents_across_members(tmp_path, monkeypatch)`
  - `test_exhausted_pin_falls_back_and_stays_out_of_rotation` (function, line 73) `def test_exhausted_pin_falls_back_and_stays_out_of_rotation(tmp_path, monkeypatch)`
  - `test_rotation_disabled_keeps_legacy_active_head` (function, line 110) `def test_rotation_disabled_keeps_legacy_active_head(tmp_path, monkeypatch)`
  - `_fake_complete` (function, line 55) `def _fake_complete(model, prompt, max_tokens, temperature)`
  - `_fake_complete` (function, line 88) `def _fake_complete(model, prompt, max_tokens, temperature)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_llm_router.py
- Doc: Tests for the LLM router policy.
- Layer: testing
- Language: py
- Symbols:
  - `test_failover_classes_and_transient_retry` (function, line 8) `def test_failover_classes_and_transient_retry()`
  - `test_transient_429_is_not_quota` (function, line 17) `def test_transient_429_is_not_quota()`
  - `test_auth_errors_are_hard` (function, line 22) `def test_auth_errors_are_hard()`
  - `test_breaker_ladder_is_1m_5m_30m` (function, line 27) `def test_breaker_ladder_is_1m_5m_30m()`
  - `test_chain_advances_only_on_quota` (function, line 34) `def test_chain_advances_only_on_quota()`
  - `test_stream_cannot_fail_over_after_first_delta` (function, line 40) `def test_stream_cannot_fail_over_after_first_delta()`
  - `test_error_is_bounded_and_tokens_are_conservative` (function, line 47) `def test_error_is_bounded_and_tokens_are_conservative()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_manager.py
- Doc: Tests for modules.loop_manager — safe autonomous loop orchestration.
- Layer: testing
- Language: py
- Symbols:
  - `loops_dir` (function, line 40) `def loops_dir()`
  - `stub_script` (function, line 46) `def stub_script(tmp_path)`
  - `manager` (function, line 59) `def manager(loops_dir, stub_script)`
  - `TestValidateTarget` (class, line 67) `class TestValidateTarget`
  - `TestSanitizeGoal` (class, line 98) `class TestSanitizeGoal`
  - `TestClampInt` (class, line 126) `class TestClampInt`
  - `TestValidateLoopId` (class, line 141) `class TestValidateLoopId`
  - `TestSpawnAndRegistry` (class, line 154) `class TestSpawnAndRegistry`
  - `TestLogReading` (class, line 223) `class TestLogReading`
  - `TestStop` (class, line 252) `class TestStop`
  - `TestLifecycle` (class, line 283) `class TestLifecycle`
  - `TestSanitizePrompt` (class, line 325) `class TestSanitizePrompt`
  - `TestLoopOptions` (class, line 350) `class TestLoopOptions`
  - `TestLoopOptionsValidation` (class, line 463) `class TestLoopOptionsValidation`
  - `test_accepts_ipv4` (method, line 68) `def test_accepts_ipv4(self)`
  - `test_accepts_ipv6` (method, line 71) `def test_accepts_ipv6(self)`
  - `test_strips_whitespace` (method, line 74) `def test_strips_whitespace(self)`
  - `test_rejects_hostname` (method, line 77) `def test_rejects_hostname(self)`
  - `test_rejects_command_injection` (method, line 81) `def test_rejects_command_injection(self)`
  - `test_rejects_metacharacters` (method, line 85) `def test_rejects_metacharacters(self)`
  - `test_rejects_non_string` (method, line 89) `def test_rejects_non_string(self)`
  - `test_rejects_empty` (method, line 93) `def test_rejects_empty(self)`
  - `test_defaults_on_empty` (method, line 99) `def test_defaults_on_empty(self)`
  - `test_collapses_whitespace` (method, line 103) `def test_collapses_whitespace(self)`
  - `test_rejects_newlines` (method, line 106) `def test_rejects_newlines(self)`
  - `test_rejects_quotes` (method, line 110) `def test_rejects_quotes(self)`
  - `test_rejects_semicolons` (method, line 114) `def test_rejects_semicolons(self)`
  - `test_rejects_too_long` (method, line 118) `def test_rejects_too_long(self)`
  - `test_accepts_plain_words` (method, line 122) `def test_accepts_plain_words(self)`
  - `test_default_on_none` (method, line 127) `def test_default_on_none(self)`
  - `test_clamps_low` (method, line 130) `def test_clamps_low(self)`
  - `test_clamps_high` (method, line 133) `def test_clamps_high(self)`
  - `test_rejects_non_numeric` (method, line 136) `def test_rejects_non_numeric(self)`
  - `test_accepts_hex32` (method, line 142) `def test_accepts_hex32(self)`
  - `test_rejects_traversal` (method, line 145) `def test_rejects_traversal(self)`
  - `test_rejects_non_hex` (method, line 149) `def test_rejects_non_hex(self)`
  - `test_start_spawns_and_records` (method, line 155) `def test_start_spawns_and_records(self, manager, loops_dir)`
  - `test_argv_has_no_shell` (method, line 167) `def test_argv_has_no_shell(self, manager)`
  - `test_invalid_kind_rejected` (method, line 182) `def test_invalid_kind_rejected(self, manager)`
  - `test_invalid_target_rejected` (method, line 186) `def test_invalid_target_rejected(self, manager)`
  - `test_concurrency_cap` (method, line 190) `def test_concurrency_cap(self, manager)`
  - `test_list_loops_sorted_newest_first` (method, line 198) `def test_list_loops_sorted_newest_first(self, manager)`
  - `test_registry_survives_restart` (method, line 208) `def test_registry_survives_restart(self, manager, loops_dir)`
  - `test_metadata_written` (method, line 215) `def test_metadata_written(self, manager, loops_dir)`
  - `test_read_log_chunk` (method, line 224) `def test_read_log_chunk(self, manager, loops_dir)`
  - `test_read_log_unknown_loop` (method, line 232) `def test_read_log_unknown_loop(self, manager)`
  - `test_read_log_confinement` (method, line 236) `def test_read_log_confinement(self, manager, loops_dir)`
  - `test_read_log_offset_beyond_size` (method, line 244) `def test_read_log_offset_beyond_size(self, manager)`
  - `test_stop_terminates_process` (method, line 253) `def test_stop_terminates_process(self, manager)`
  - `test_stop_unknown_loop` (method, line 265) `def test_stop_unknown_loop(self, manager)`
  - `test_stop_finished_loop_rejected` (method, line 269) `def test_stop_finished_loop_rejected(self, manager)`
  - `test_quick_exit_marks_finished` (method, line 284) `def test_quick_exit_marks_finished(self, loops_dir, tmp_path)`
  - `test_sigterm_resistant_process_is_killed` (method, line 299) `def test_sigterm_resistant_process_is_killed(self, loops_dir, tmp_path)`
  - `test_summary_shape` (method, line 316) `def test_summary_shape(self, manager)`
  - `test_keeps_operator_punctuation` (method, line 326) `def test_keeps_operator_punctuation(self)`
  - `test_collapses_whitespace` (method, line 330) `def test_collapses_whitespace(self)`
  - `test_defaults_on_empty` (method, line 333) `def test_defaults_on_empty(self)`
  - `test_rejects_control_characters` (method, line 337) `def test_rejects_control_characters(self)`
  - `test_rejects_too_long` (method, line 341) `def test_rejects_too_long(self)`
  - `test_rejects_leading_dash` (method, line 345) `def test_rejects_leading_dash(self)`
  - `test_command_carries_every_flag` (method, line 351) `def test_command_carries_every_flag(self, manager)`
  - `test_sandbox_default_does_not_swallow_goal` (method, line 405) `def test_sandbox_default_does_not_swallow_goal(self, manager)`
  - `test_goal_round_trips_through_the_loop_parser` (method, line 423) `def test_goal_round_trips_through_the_loop_parser(self, manager)`
  - `test_rejects_unknown_mode` (method, line 436) `def test_rejects_unknown_mode(self, manager)`
  - `test_rejects_targets_file_outside_repo` (method, line 442) `def test_rejects_targets_file_outside_repo(self, manager, tmp_path)`
  - `test_accepts_targets_file_inside_repo` (method, line 450) `def test_accepts_targets_file_inside_repo(self, loops_dir, tmp_path)`
  - `test_budget_mapping_and_string_agree` (method, line 464) `def test_budget_mapping_and_string_agree(self, tmp_path)`
  - `test_unknown_budget_key_rejected` (method, line 469) `def test_unknown_budget_key_rejected(self, tmp_path)`
  - `test_non_numeric_budget_rejected` (method, line 473) `def test_non_numeric_budget_rejected(self, tmp_path)`
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py)

## tests/test_loop_manager_outcome.py
- Doc: Loop manager outcome propagation: workspace result.json drives status.
- Layer: testing
- Language: py
- Symbols:
  - `manager` (function, line 12) `def manager(tmp_path)`
  - `_register` (function, line 18) `def _register(manager, loop_id, workspace)`
  - `_FakeProcess` (class, line 48) `class _FakeProcess`
  - `test_read_outcome_parses_result_json` (function, line 56) `def test_read_outcome_parses_result_json(manager, tmp_path)`
  - `test_reap_marks_failed_on_honest_outcome` (function, line 68) `def test_reap_marks_failed_on_honest_outcome(manager, tmp_path)`
  - `test_reap_marks_finished_on_success` (function, line 87) `def test_reap_marks_finished_on_success(manager, tmp_path)`
  - `test_reap_falls_back_to_exit_code_without_outcome` (function, line 103) `def test_reap_falls_back_to_exit_code_without_outcome(manager, tmp_path)`
  - `test_reap_stopped_overrides_outcome` (function, line 116) `def test_reap_stopped_overrides_outcome(manager, tmp_path)`
  - `test_reap_cancelled_outcome_maps_stopped` (function, line 130) `def test_reap_cancelled_outcome_maps_stopped(manager, tmp_path)`
  - `test_spawn_binds_workspace_env` (function, line 143) `def test_spawn_binds_workspace_env(manager, tmp_path, monkeypatch)`
  - `__init__` (method, line 49) `def __init__(self, exit_code)`
  - `wait` (method, line 52) `def wait(self)`
  - `_FakePopen` (class, line 148) `class _FakePopen`
  - `_fake_reap` (function, line 159) `def _fake_reap(self, loop_id, process)`
  - `__init__` (method, line 149) `def __init__(self, argv)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_loop_mentions.py
- Doc: Lazy mentions multi-type search and scroll pagination.
- Layer: testing
- Language: py
- Symbols:
  - `test_mentions_search_and_cursor` (function, line 6) `def test_mentions_search_and_cursor(tmp_path, monkeypatch)`
  - `test_mentions_parse_caps_and_trusts_ids` (function, line 16) `def test_mentions_parse_caps_and_trusts_ids()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)

## tests/test_loop_network_scope.py
- Doc: Network scope contracts: a CIDR sweep needs whole-block authorization.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 11) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_network_in_scope_requires_covering_cidr` (function, line 21) `def test_network_in_scope_requires_covering_cidr()`
  - `test_network_denied_uses_overlap` (function, line 31) `def test_network_denied_uses_overlap()`
  - `test_network_verdict_lab_and_public` (function, line 38) `def test_network_verdict_lab_and_public()`
  - `test_network_verdict_denylist_overlap` (function, line 47) `def test_network_verdict_denylist_overlap()`
  - `test_network_verdict_allowlist_must_cover` (function, line 54) `def test_network_verdict_allowlist_must_cover()`
  - `test_scope_allows_network_uses_task_scope` (function, line 64) `def test_scope_allows_network_uses_task_scope(tmp_path, monkeypatch)`
  - `test_scope_allows_network_lab_default` (function, line 76) `def test_scope_allows_network_lab_default(tmp_path, monkeypatch)`
  - `test_worker_command_in_scope_checks_cidr` (function, line 87) `def test_worker_command_in_scope_checks_cidr(tmp_path, monkeypatch)`
  - `test_worker_command_in_scope_without_hosts` (function, line 110) `def test_worker_command_in_scope_without_hosts(tmp_path, monkeypatch)`
  - `test_worker_command_in_scope_ignores_operator_callback_lhost` (function, line 130) `def test_worker_command_in_scope_ignores_operator_callback_lhost(tmp_path, monkeypatch)`
- Depends on: [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_guard.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_nmap_guard.py
- Doc: Loop guardrails: command repair and bounded scanning retests.
- Layer: testing
- Language: py
- Symbols:
  - `_sandbox` (function, line 9) `def _sandbox(tmp_path, monkeypatch)`
  - `test_repair_rejects_target_in_port_slot` (function, line 14) `def test_repair_rejects_target_in_port_slot()`
  - `test_repair_strips_binary_path_for_shell_verb` (function, line 21) `def test_repair_strips_binary_path_for_shell_verb()`
  - `test_repair_keeps_valid_port_specs` (function, line 28) `def test_repair_keeps_valid_port_specs()`
  - `test_repair_appends_missing_target` (function, line 36) `def test_repair_appends_missing_target()`
  - `test_repair_drops_port_flag_without_value` (function, line 42) `def test_repair_drops_port_flag_without_value()`
  - `test_stall_thresholds_follow_command_timeout` (function, line 49) `def test_stall_thresholds_follow_command_timeout()`
  - `test_scan_commands_are_not_replayed` (function, line 59) `def test_scan_commands_are_not_replayed(tmp_path, monkeypatch)`
  - `test_repair_keeps_pipelines_live` (function, line 82) `def test_repair_keeps_pipelines_live()`
  - `test_repair_keeps_redirections_live` (function, line 91) `def test_repair_keeps_redirections_live()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
  - `test_family_retryable_after_one_rejected_attempt` (function, line 133) `def test_family_retryable_after_one_rejected_attempt(tmp_path, monkeypatch)`
  - `test_family_retired_by_terminal_intent` (function, line 146) `def test_family_retired_by_terminal_intent(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_sanitize.py)

## tests/test_loop_noise_governor.py
- Doc: Noise governor pacing, backoff and GET cache contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_in_flight_cap_blocks_second_request_until_release` (function, line 10) `def test_in_flight_cap_blocks_second_request_until_release()`
  - `test_429_opens_a_backoff_window` (function, line 19) `def test_429_opens_a_backoff_window()`
  - `test_get_cache_is_short_lived_and_get_only` (function, line 26) `def test_get_cache_is_short_lived_and_get_only()`
  - `test_cache_expires` (function, line 35) `def test_cache_expires()`
  - `test_credential_bearing_requests_bypass_the_cache` (function, line 42) `def test_credential_bearing_requests_bypass_the_cache()`
  - `test_prompt_block_renders_low_and_slow_flags` (function, line 50) `def test_prompt_block_renders_low_and_slow_flags(monkeypatch)`
  - `test_render_profile_emits_per_tool_rate_flags` (function, line 62) `def test_render_profile_emits_per_tool_rate_flags()`
  - `test_render_profile_aggressive_uses_t4_and_one_retry` (function, line 77) `def test_render_profile_aggressive_uses_t4_and_one_retry()`
  - `test_prompt_block_empty_when_disabled_or_unpaced` (function, line 85) `def test_prompt_block_empty_when_disabled_or_unpaced(monkeypatch)`
- Depends on: [`modules/loop/noise_governor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/noise_governor.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_objective_wiring.py
- Doc: Loop wiring fidelity: objective queue and Hermes draft consumption.
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 16) `def _patched_engine(tmp_path, monkeypatch)`
  - `_point_objectives` (function, line 27) `def _point_objectives(tmp_path, monkeypatch)`
  - `_write_objective` (function, line 39) `def _write_objective(path, objective_id, text, status, priority, target)`
  - `_statuses` (function, line 53) `def _statuses(path)`
  - `test_pending_objectives_filters_by_target_and_priority` (function, line 63) `def test_pending_objectives_filters_by_target_and_priority(tmp_path, monkeypatch)`
  - `test_planner_emits_and_claims_injected_objective` (function, line 79) `def test_planner_emits_and_claims_injected_objective(tmp_path, monkeypatch)`
  - `test_settle_marks_done_when_intent_done` (function, line 97) `def test_settle_marks_done_when_intent_done(tmp_path, monkeypatch)`
  - `test_settle_requeues_when_intent_unfinished` (function, line 114) `def test_settle_requeues_when_intent_unfinished(tmp_path, monkeypatch)`
  - `test_drain_drafts_imports_pending_draft_as_task` (function, line 130) `def test_drain_drafts_imports_pending_draft_as_task(tmp_path, monkeypatch)`
  - `test_drain_drafts_is_idempotent` (function, line 157) `def test_drain_drafts_is_idempotent(tmp_path, monkeypatch)`
  - `test_daemon_drain_drafts_helper_is_safe_without_engine` (function, line 176) `def test_daemon_drain_drafts_helper_is_safe_without_engine()`
  - `test_daemon_drain_drafts_imports_pending_draft` (function, line 183) `def test_daemon_drain_drafts_imports_pending_draft(tmp_path, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_drafts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_drafts.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## tests/test_loop_operator_questions.py
- Doc: Operator-question store, answer flow and stop signal.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 14) `def _engine(tmp_path, monkeypatch)`
  - `test_stop_signal_is_code_owned_and_stripped` (function, line 27) `def test_stop_signal_is_code_owned_and_stripped()`
  - `test_agent_runner_stops_after_marked_tool_result` (function, line 34) `def test_agent_runner_stops_after_marked_tool_result()`
  - `test_store_create_answer_cancel_and_expire` (function, line 50) `def test_store_create_answer_cancel_and_expire(tmp_path, monkeypatch)`
  - `test_answer_reopens_blocked_intent_and_resumes_paused_task` (function, line 70) `def test_answer_reopens_blocked_intent_and_resumes_paused_task(tmp_path, monkeypatch)`
  - `test_browser_answer_reuses_synced_cookies_and_reports_no_values` (function, line 88) `def test_browser_answer_reuses_synced_cookies_and_reports_no_values(tmp_path, monkeypatch)`
  - `test_browser_answer_is_refused_without_a_synced_session` (function, line 126) `def test_browser_answer_is_refused_without_a_synced_session(tmp_path, monkeypatch)`
  - `test_text_tool_protocol_recognizes_ask_operator` (function, line 141) `def test_text_tool_protocol_recognizes_ask_operator()`
  - `halt` (function, line 39) `def halt()`
- Depends on: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_runner.py), [`modules/agent_signal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_signal.py), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/browser_sync.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## tests/test_loop_parallel_workers.py
- Doc: BDD for the continuous parallel worker pool.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 18) `def _engine(tmp_path, monkeypatch)`
  - `_only_worker_stage` (function, line 33) `def _only_worker_stage(monkeypatch)`
  - `_add_intents` (function, line 39) `def _add_intents(loop, task_id, count)`
  - `_tracking_runner` (function, line 45) `def _tracking_runner(delay)`
  - `test_one_worker_drains_every_pending_intent` (function, line 69) `def test_one_worker_drains_every_pending_intent(tmp_path, monkeypatch)`
  - `test_workers_execute_intents_concurrently` (function, line 81) `def test_workers_execute_intents_concurrently(tmp_path, monkeypatch)`
  - `_run` (function, line 49) `def _run(worker, node, executor)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py)

## tests/test_loop_passive_signals.py
- Doc: Deterministic zero-LLM passive traffic signals contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_detects_cors_secrets_errors_reflections_and_source_maps` (function, line 9) `def test_detects_cors_secrets_errors_reflections_and_source_maps()`
  - `test_render_block_caps_and_redacts_newlines` (function, line 46) `def test_render_block_caps_and_redacts_newlines()`
  - `test_delta_tracker_surfaces_only_new_or_escalated` (function, line 69) `def test_delta_tracker_surfaces_only_new_or_escalated(tmp_path, monkeypatch)`
  - `test_collect_from_traffic_records_without_recorder` (function, line 105) `def test_collect_from_traffic_records_without_recorder(tmp_path, monkeypatch)`
  - `test_query_task_host_filter_and_clean_line_utf8` (function, line 125) `def test_query_task_host_filter_and_clean_line_utf8()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_bridge.py)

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
  - `test_detection_penalties_tolerate_oracle_failure` (function, line 75) `def test_detection_penalties_tolerate_oracle_failure(tmp_path, monkeypatch)`
  - `test_detection_penalties_tolerate_malformed_limits` (function, line 90) `def test_detection_penalties_tolerate_malformed_limits(tmp_path, monkeypatch)`
  - `_boom` (function, line 82) `def _boom(summary, phase)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_planner_dedupe.py
- Doc: Dedupe contract for planner intents.
- Layer: testing
- Language: py
- Symbols:
  - `_planner` (function, line 8) `def _planner(tmp_path, monkeypatch)`
  - `test_same_summary_assets_and_lineage_is_duplicate` (function, line 27) `def test_same_summary_assets_and_lineage_is_duplicate(tmp_path, monkeypatch)`
  - `test_different_assets_are_not_duplicate` (function, line 39) `def test_different_assets_are_not_duplicate(tmp_path, monkeypatch)`
  - `test_different_lineage_is_not_duplicate` (function, line 49) `def test_different_lineage_is_not_duplicate(tmp_path, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_planning_wait.py
- Doc: Planner wait validation contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_Graph` (class, line 9) `class _Graph`
  - `test_running_intent_and_evidenced_blocked_fact_are_valid` (function, line 17) `def test_running_intent_and_evidenced_blocked_fact_are_valid()`
  - `test_reason_ids_and_revisit_condition_are_required` (function, line 33) `def test_reason_ids_and_revisit_condition_are_required()`
  - `test_ready_intent_needs_a_future_schedule` (function, line 40) `def test_ready_intent_needs_a_future_schedule()`
  - `test_duplicate_and_blocked_without_reason_are_refused` (function, line 51) `def test_duplicate_and_blocked_without_reason_are_refused()`
  - `test_done_intent_and_unproven_fact_are_refused` (function, line 66) `def test_done_intent_and_unproven_fact_are_refused()`
  - `test_findings_and_unknown_nodes_are_not_waitable` (function, line 79) `def test_findings_and_unknown_nodes_are_not_waitable()`
  - `__init__` (method, line 10) `def __init__(self, nodes)`
  - `get` (method, line 13) `def get(self, node_id)`
- Depends on: [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/planning_wait.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planning_wait.py)

## tests/test_loop_post_signal.py
- Doc: Post-tool signal is observational, not enforcement (bug 2.3).
- Layer: testing
- Language: py
- Symbols:
  - `test_classify_ignores_benign_timeout_echo` (function, line 19) `def test_classify_ignores_benign_timeout_echo()`
  - `test_classify_still_flags_real_block_and_error` (function, line 30) `def test_classify_still_flags_real_block_and_error()`
  - `test_guard_step_uses_calibrated_classifier_and_post_signal` (function, line 37) `def test_guard_step_uses_calibrated_classifier_and_post_signal()`
  - `test_post_signal_block_does_not_short_circuit_return` (function, line 46) `def test_post_signal_block_does_not_short_circuit_return()`
- Depends on: [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intercept.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_attribution.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)


Next: [KB_tests_p27.md](Agent-KB_tests_p27)
