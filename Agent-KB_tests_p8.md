# Subsystem: tests (page 8 of 13)
Previous: [KB_tests_p7.md](Agent-KB_tests_p7)

## tests/test_llm_orchestrator.py
- Doc: SDD spec and BDD scenarios for the orchestrator-governed LLM failover chain.
- Layer: testing
- Language: py
- Symbols:
  - `_restore_groq_env` (function, line 41) `def _restore_groq_env()`
  - `_StubHealth` (class, line 59) `class _StubHealth`
  - `_scripted_executor` (function, line 77) `def _scripted_executor(script, calls)`
  - `_member` (function, line 89) `def _member(name, model, priority)`
  - `isolated_pool` (function, line 94) `def isolated_pool(tmp_path, monkeypatch)`
  - `TestChainOrder` (class, line 101) `class TestChainOrder`
  - `TestFailover` (class, line 152) `class TestFailover`
  - `TestHealth` (class, line 353) `class TestHealth`
  - `_RecordingRegistry` (class, line 432) `class _RecordingRegistry`
  - `TestLedger` (class, line 448) `class TestLedger`
  - `TestBackendKind` (class, line 480) `class TestBackendKind`
  - `TestAdapterWiring` (class, line 498) `class TestAdapterWiring`
  - `TestC2Wiring` (class, line 679) `class TestC2Wiring`
  - `TestErrorDetection` (class, line 701) `class TestErrorDetection`
  - `TestPlaceholderKeys` (class, line 822) `class TestPlaceholderKeys`
  - `TestGroqEnvKey` (class, line 887) `class TestGroqEnvKey`
  - `TestAiFallbackIntegration` (class, line 926) `class TestAiFallbackIntegration`
  - `lazyc2_source` (function, line 997) `def lazyc2_source()`
  - `test_orchestrator_module_exports_public_api` (function, line 1005) `def test_orchestrator_module_exports_public_api()`
  - `__init__` (method, line 62) `def __init__(self, parked)`
  - `healthy` (method, line 67) `def healthy(self, name)`
  - `report_failure` (method, line 70) `def report_failure(self, name, error)`
  - `report_success` (method, line 73) `def report_success(self, name)`
  - `_execute` (function, line 78) `def _execute(model_spec, prompt, max_tokens)`
  - `test_weights_sort_members_by_descending_priority` (method, line 102) `def test_weights_sort_members_by_descending_priority(self)`
  - `test_sort_members_never_mutates_input` (method, line 113) `def test_sort_members_never_mutates_input(self)`
  - `test_pool_chain_reads_lazy_orchestrator_store` (method, line 119) `def test_pool_chain_reads_lazy_orchestrator_store(self, isolated_pool)`
  - `test_pool_chain_self_heals_corrupt_store` (method, line 132) `def test_pool_chain_self_heals_corrupt_store(self, isolated_pool)`
  - `test_pool_chain_returns_empty_when_pool_unreadable` (method, line 140) `def test_pool_chain_returns_empty_when_pool_unreadable(self, monkeypatch)`
  - `test_primary_success_needs_no_fallback` (method, line 153) `def test_primary_success_needs_no_fallback(self)`
  - `test_primary_failure_serves_fallback_with_notice` (method, line 174) `def test_primary_failure_serves_fallback_with_notice(self)`
  - `test_all_members_fail_returns_error_result_without_raising` (method, line 200) `def test_all_members_fail_returns_error_result_without_raising(self)`
  - `test_error_banner_text_is_a_failure_not_content` (method, line 217) `def test_error_banner_text_is_a_failure_not_content(self)`
  - `test_blank_reply_is_a_failure` (method, line 236) `def test_blank_reply_is_a_failure(self)`
  - `test_quota_wording_reply_is_a_failure` (method, line 249) `def test_quota_wording_reply_is_a_failure(self)`
  - `test_empty_prompt_short_circuits` (method, line 262) `def test_empty_prompt_short_circuits(self)`
  - `test_system_prompt_is_prepended_for_the_executor` (method, line 277) `def test_system_prompt_is_prepended_for_the_executor(self)`
  - `test_max_tokens_is_forwarded` (method, line 297) `def test_max_tokens_is_forwarded(self)`
  - `test_chain_uses_orchestrator_pool_when_no_override` (method, line 316) `def test_chain_uses_orchestrator_pool_when_no_override(self, isolated_pool)`
  - `test_dedupes_members_by_name` (method, line 337) `def test_dedupes_members_by_name(self)`
  - `test_unhealthy_member_is_skipped_while_others_remain` (method, line 354) `def test_unhealthy_member_is_skipped_while_others_remain(self)`
  - `test_all_unhealthy_members_still_get_attempted` (method, line 371) `def test_all_unhealthy_members_still_get_attempted(self)`
  - `test_success_reports_health` (method, line 386) `def test_success_reports_health(self)`
  - `test_failure_reports_health` (method, line 400) `def test_failure_reports_health(self)`
  - `test_default_health_comes_from_shared_registry` (method, line 414) `def test_default_health_comes_from_shared_registry(self, isolated_pool, monkeypatch)`
  - `__init__` (method, line 435) `def __init__(self, seen)`
  - `healthy` (method, line 438) `def healthy(self, name)`
  - `report_failure` (method, line 441) `def report_failure(self, name, error)`
  - `report_success` (method, line 444) `def report_success(self, name)`
  - `test_success_is_recorded_in_the_pool_ledger` (method, line 449) `def test_success_is_recorded_in_the_pool_ledger(self, isolated_pool)`
  - `test_failure_is_recorded_in_the_pool_ledger` (method, line 464) `def test_failure_is_recorded_in_the_pool_ledger(self, isolated_pool)`
  - `test_backend_kind_parses_spec_prefix` (method, line 492) `def test_backend_kind_parses_spec_prefix(self, spec, kind)`
  - `cfg` (method, line 500) `def cfg(self, tmp_path)`
  - `patched` (method, line 512) `def patched(self, cfg, monkeypatch)`
  - `test_missing_client_serves_from_the_chain` (method, line 518) `def test_missing_client_serves_from_the_chain(self, patched, monkeypatch)`
  - `test_missing_client_returns_legacy_error_when_chain_exhausted` (method, line 534) `def test_missing_client_returns_legacy_error_when_chain_exhausted(self, patched, monkeypatch)`
  - `test_client_error_falls_back_to_the_chain` (method, line 541) `def test_client_error_falls_back_to_the_chain(self, patched, monkeypatch)`
  - `test_client_success_stays_primary_without_chain_call` (method, line 567) `def test_client_success_stays_primary_without_chain_call(self, patched, monkeypatch)`
  - `test_client_401_error_string_falls_back_to_the_chain` (method, line 589) `def test_client_401_error_string_falls_back_to_the_chain(self, patched, monkeypatch)`
  - `test_client_401_keeps_legacy_error_when_chain_exhausted` (method, line 616) `def test_client_401_keeps_legacy_error_when_chain_exhausted(self, patched, monkeypatch)`
  - `test_fallback_answer_is_memorized_clean` (method, line 634) `def test_fallback_answer_is_memorized_clean(self, patched, monkeypatch, tmp_path)`
  - `test_ask_general_serves_from_the_chain_when_backend_missing` (method, line 650) `def test_ask_general_serves_from_the_chain_when_backend_missing(self, patched, monkeypatch)`
  - `test_ask_general_keeps_legacy_error_when_chain_exhausted` (method, line 668) `def test_ask_general_keeps_legacy_error_when_chain_exhausted(self, patched, monkeypatch)`
  - `test_analyze_functions_route_through_the_orchestrator` (method, line 680) `def test_analyze_functions_route_through_the_orchestrator(self)`
  - `test_ai_fallback_call_routes_through_the_chain` (method, line 691) `def test_ai_fallback_call_routes_through_the_chain(self)`
  - `test_error_replies_detected` (method, line 714) `def test_error_replies_detected(self, reply)`
  - `test_real_answer_not_treated_as_error` (method, line 719) `def test_real_answer_not_treated_as_error(self)`
  - `test_pentest_prose_with_unauthorized_word_is_content` (method, line 724) `def test_pentest_prose_with_unauthorized_word_is_content(self)`
  - `test_phishing_prose_with_credit_word_is_content` (method, line 730) `def test_phishing_prose_with_credit_word_is_content(self)`
  - `test_long_pentest_plan_is_served_not_failed_over` (method, line 736) `def test_long_pentest_plan_is_served_not_failed_over(self)`
  - `test_invalid_api_key_reply_is_a_failure` (method, line 757) `def test_invalid_api_key_reply_is_a_failure(self)`
  - `test_placeholder_groq_leg_refused_without_doomed_call` (method, line 777) `def test_placeholder_groq_leg_refused_without_doomed_call(self, monkeypatch)`
  - `test_placeholder_groq_leg_refused_even_with_payload_key` (method, line 803) `def test_placeholder_groq_leg_refused_even_with_payload_key(self, monkeypatch)`
  - `test_placeholder_fragments_recognized` (method, line 823) `def test_placeholder_fragments_recognized(self)`
  - `test_real_key_not_a_placeholder` (method, line 829) `def test_real_key_not_a_placeholder(self)`
  - `test_factory_rejects_placeholder_payload_key` (method, line 833) `def test_factory_rejects_placeholder_payload_key(self)`
  - `test_factory_rejects_placeholder_env_key` (method, line 842) `def test_factory_rejects_placeholder_env_key(self, monkeypatch)`
  - `test_placeholder_env_replaced_by_payload_key` (method, line 850) `def test_placeholder_env_replaced_by_payload_key(self, monkeypatch)`
  - `test_placeholder_env_survives_without_payload_key` (method, line 868) `def test_placeholder_env_survives_without_payload_key(self, monkeypatch)`
  - `test_explicit_api_key_published_to_environment` (method, line 888) `def test_explicit_api_key_published_to_environment(self, monkeypatch)`
  - `test_placeholder_payload_key_not_published` (method, line 907) `def test_placeholder_payload_key_not_published(self, monkeypatch)`
  - `test_orchestrator_success_maps_to_ai_result` (method, line 927) `def test_orchestrator_success_maps_to_ai_result(self, monkeypatch)`
  - `test_orchestrator_success_after_failure_carries_notice` (method, line 948) `def test_orchestrator_success_after_failure_carries_notice(self, monkeypatch)`
  - `test_exhausted_chain_degrades_to_local_ollama` (method, line 970) `def test_exhausted_chain_degrades_to_local_ollama(self, monkeypatch)`
  - `test_total_failure_returns_help_message` (method, line 984) `def test_total_failure_returns_help_message(self, monkeypatch)`
  - `_explode` (function, line 145) `def _explode()`
  - `executor` (function, line 282) `def executor(model_spec, prompt, max_tokens)`
  - `executor` (function, line 302) `def executor(model_spec, prompt, max_tokens)`
  - `_spy` (function, line 787) `def _spy(model_spec, prompt, max_tokens)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_fallback.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/llm_adapter.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_adapter.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py), [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_pool.py), [`modules/llm_prompts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_prompts.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_local_llm_batch.py
- Layer: testing
- Language: py
- Symbols:
  - `FakeGate` (class, line 14) `class FakeGate`
  - `FakeLedger` (class, line 20) `class FakeLedger`
  - `_runner` (function, line 28) `def _runner(responses)`
  - `_job` (function, line 39) `def _job()`
  - `test_validate_json_subset` (function, line 54) `def test_validate_json_subset()`
  - `test_runner_accepts_valid_and_checkpoints` (function, line 65) `def test_runner_accepts_valid_and_checkpoints(tmp_path)`
  - `test_runner_repairs_invalid_json` (function, line 76) `def test_runner_repairs_invalid_json(tmp_path)`
  - `test_runner_falls_back_then_fails` (function, line 84) `def test_runner_falls_back_then_fails(tmp_path)`
  - `test_runner_charges_offline_ledger` (function, line 92) `def test_runner_charges_offline_ledger(tmp_path)`
  - `test_runner_fences_content` (function, line 103) `def test_runner_fences_content(tmp_path)`
  - `test_kappa_and_gate` (function, line 116) `def test_kappa_and_gate()`
  - `test_run_label_job_technique` (function, line 125) `def test_run_label_job_technique(tmp_path)`
  - `test_run_label_job_without_inputs` (function, line 150) `def test_run_label_job_without_inputs(tmp_path)`
  - `acquire` (method, line 16) `def acquire(self, timeout)`
  - `__init__` (method, line 21) `def __init__(self)`
  - `charge_chars` (method, line 24) `def charge_chars(self, member, prompt_chars, completion_chars, task_id, intent_id)`
  - `complete` (function, line 32) `def complete(model, prompt, max_tokens, temperature)`
  - `complete` (function, line 95) `def complete(model, prompt, max_tokens, temperature)`
  - `complete` (function, line 106) `def complete(model, prompt, max_tokens, temperature)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/local_llm_batch.py)

## tests/test_local_llm_gate.py
- Layer: testing
- Language: py
- Symbols:
  - `test_gate_serialises_threads` (function, line 9) `def test_gate_serialises_threads(tmp_path)`
  - `test_gate_two_slots_allow_parallel` (function, line 39) `def test_gate_two_slots_allow_parallel(tmp_path)`
  - `test_gate_timeout` (function, line 55) `def test_gate_timeout(tmp_path)`
  - `first` (function, line 15) `def first()`
  - `second` (function, line 22) `def second()`
  - `hold` (function, line 43) `def hold()`
- Depends on: [`modules/local_llm_gate.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/local_llm_gate.py)

## tests/test_loop_admission.py
- Doc: Tests for durable FIFO admission.
- Layer: testing
- Language: py
- Symbols:
  - `test_cap_admits_until_full_then_queues` (function, line 8) `def test_cap_admits_until_full_then_queues()`
  - `test_zero_cap_always_admits` (function, line 17) `def test_zero_cap_always_admits()`
  - `test_queue_is_fifo` (function, line 21) `def test_queue_is_fifo()`
  - `test_reconcile_drops_active_and_keeps_order` (function, line 28) `def test_reconcile_drops_active_and_keeps_order()`
  - `test_pop_removes_task` (function, line 35) `def test_pop_removes_task()`
- Depends on: [`modules/loop/admission.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/admission.py)

## tests/test_loop_agentic_planner.py
- Doc: BDD for the shared JSON tool protocol and the agentic planner.
- Layer: testing
- Language: py
- Symbols:
  - `test_parse_tool_call_shapes` (function, line 10) `def test_parse_tool_call_shapes()`
  - `_FakePool` (class, line 20) `class _FakePool`
  - `_engine` (function, line 36) `def _engine(tmp_path, monkeypatch)`
  - `test_agentic_planner_queues_intent_from_tool_call` (function, line 51) `def test_agentic_planner_queues_intent_from_tool_call(tmp_path, monkeypatch)`
  - `test_run_tool_loop_executes_and_stops` (function, line 67) `def test_run_tool_loop_executes_and_stops()`
  - `test_explicit_action_intent_and_framework_prefix` (function, line 97) `def test_explicit_action_intent_and_framework_prefix()`
  - `test_environment_probe_is_rejected_for_campaign_intent` (function, line 111) `def test_environment_probe_is_rejected_for_campaign_intent()`
  - `test_agentic_planner_tolerates_prose_and_markdown_json` (function, line 120) `def test_agentic_planner_tolerates_prose_and_markdown_json(tmp_path, monkeypatch)`
  - `__init__` (method, line 21) `def __init__(self, replies)`
  - `members` (method, line 25) `def members(self)`
  - `context_budget` (method, line 28) `def context_budget(self)`
  - `complete` (method, line 31) `def complete(self, prompt)`
  - `add_hint` (function, line 79) `def add_hint(text)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/command_sanitize.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/tool_protocol.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py)

## tests/test_loop_cli_catalog.py
- Doc: BDD tests for planner prompt visibility into routable CLI verbs.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 19) `def sandbox(tmp_path, monkeypatch)`
  - `test_catalog_cli_for_phase_lists_enabled_only` (function, line 57) `def test_catalog_cli_for_phase_lists_enabled_only(sandbox)`
  - `test_prompt_context_carries_allowed_commands` (function, line 67) `def test_prompt_context_carries_allowed_commands(sandbox)`
  - `test_missing_catalog_view_adds_nothing` (function, line 80) `def test_missing_catalog_view_adds_nothing(tmp_path, monkeypatch)`
  - `test_multi_phase_verb_visible_in_each_declared_phase` (function, line 101) `def test_multi_phase_verb_visible_in_each_declared_phase(sandbox, monkeypatch)`
  - `_default` (function, line 48) `def _default(cfg)`
  - `_broken` (function, line 90) `def _broken()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_cli_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/verb_catalog.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)

## tests/test_loop_cold_graph.py
- Doc: Tests for the pure cold-graph primitives.
- Layer: testing
- Language: py
- Symbols:
  - `_node` (function, line 10) `def _node(node_id, kind, state, text, meta)`
  - `_edge` (function, line 14) `def _edge(src, dst)`
  - `test_hot_set_keeps_live_intent_ancestors_and_children` (function, line 18) `def test_hot_set_keeps_live_intent_ancestors_and_children()`
  - `test_structural_cold_excludes_hot_and_digests` (function, line 31) `def test_structural_cold_excludes_hot_and_digests()`
  - `test_signature_changes_with_content_version` (function, line 37) `def test_signature_changes_with_content_version()`
  - `test_group_joins_siblings_under_same_parent` (function, line 45) `def test_group_joins_siblings_under_same_parent()`
  - `test_covered_members_reads_digest_meta` (function, line 52) `def test_covered_members_reads_digest_meta()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_compaction_parity.py
- Doc: Parity: compactor delegation returns the same block shapes as the primitives.
- Layer: testing
- Language: py
- Symbols:
  - `test_single_member_block_is_not_folded` (function, line 8) `def test_single_member_block_is_not_folded()`
  - `test_revived_member_is_not_covered_after_digest_drops_it` (function, line 14) `def test_revived_member_is_not_covered_after_digest_drops_it()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_deadline_settle.py
- Doc: Tests for the task clock and settle guard.
- Layer: testing
- Language: py
- Symbols:
  - `test_clock_expires_and_enters_grace` (function, line 8) `def test_clock_expires_and_enters_grace()`
  - `test_zero_timeout_never_expires` (function, line 17) `def test_zero_timeout_never_expires()`
  - `test_first_terminal_wins` (function, line 22) `def test_first_terminal_wins()`
  - `test_settle_plan_drains_inflight_then_hard_cancels` (function, line 29) `def test_settle_plan_drains_inflight_then_hard_cancels()`
  - `test_engine_settle_deadline_uses_first_terminal_and_emits_directive` (function, line 35) `def test_engine_settle_deadline_uses_first_terminal_and_emits_directive()`
  - `_Store` (class, line 38) `class _Store`
  - `_Activity` (class, line 49) `class _Activity`
  - `__init__` (method, line 39) `def __init__(self, status)`
  - `get` (method, line 42) `def get(self, _task_id)`
  - `set_status` (method, line 45) `def set_status(self, _task_id, status)`
  - `__init__` (method, line 50) `def __init__(self)`
  - `emit` (method, line 53) `def emit(self, worker, kind, text)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/evidence.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_goal_agent.py
- Doc: Tests for the goals lane.
- Layer: testing
- Language: py
- Symbols:
  - `_Pool` (class, line 10) `class _Pool`
  - `test_no_model_uses_heuristic` (function, line 25) `def test_no_model_uses_heuristic()`
  - `test_tool_loop_registers_constraints_scope_and_goals` (function, line 35) `def test_tool_loop_registers_constraints_scope_and_goals()`
  - `test_scope_never_widens_to_root` (function, line 53) `def test_scope_never_widens_to_root()`
  - `test_unknown_constraint_type_is_deny` (function, line 59) `def test_unknown_constraint_type_is_deny()`
  - `test_empty_goals_fall_back_to_heuristic` (function, line 63) `def test_empty_goals_fall_back_to_heuristic()`
  - `test_goals_cap` (function, line 70) `def test_goals_cap()`
  - `__init__` (method, line 11) `def __init__(self, replies)`
  - `members` (method, line 15) `def members(self)`
  - `complete` (method, line 18) `def complete(self, prompt)`
  - `_Empty` (class, line 26) `class _Empty`
  - `members` (method, line 27) `def members(self)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_hardening_quickwins.py
- Doc: Regression tests for the loop hardening quick wins.
- Layer: testing
- Language: py
- Symbols:
  - `TestGuardFailsClosed` (class, line 11) `class TestGuardFailsClosed`
  - `TestAutoApprove` (class, line 32) `class TestAutoApprove`
  - `TestTokenLedgerWiring` (class, line 61) `class TestTokenLedgerWiring`
  - `TestInterceptTimeoutRace` (class, line 98) `class TestInterceptTimeoutRace`
  - `TestTaskStoreIsolation` (class, line 120) `class TestTaskStoreIsolation`
  - `TestQueuedExitSemantics` (class, line 134) `class TestQueuedExitSemantics`
  - `TestBeaconHistoryConcurrency` (class, line 149) `class TestBeaconHistoryConcurrency`
  - `TestDeadBeaconPruning` (class, line 168) `class TestDeadBeaconPruning`
  - `TestAutoApproveHardening` (class, line 186) `class TestAutoApproveHardening`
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
  - `test_timeout_still_denies_pending` (method, line 110) `def test_timeout_still_denies_pending(self, tmp_path, monkeypatch)`
  - `test_two_instances_do_not_overwrite_each_other` (method, line 121) `def test_two_instances_do_not_overwrite_each_other(self, tmp_path, monkeypatch)`
  - `test_queued_is_not_an_error` (method, line 135) `def test_queued_is_not_an_error(self)`
  - `test_gate_raises_the_queued_code` (method, line 140) `def test_gate_raises_the_queued_code(self, monkeypatch)`
  - `test_parallel_appends_keep_every_record` (method, line 150) `def test_parallel_appends_keep_every_record(self, tmp_path)`
  - `test_stale_beacon_leaves_the_live_views` (method, line 169) `def test_stale_beacon_leaves_the_live_views(self, monkeypatch)`
  - `_worker` (method, line 187) `def _worker(self)`
  - `test_write_capable_probe_flags_are_not_approved` (method, line 205) `def test_write_capable_probe_flags_are_not_approved(self, command)`
  - `test_probe_shadowed_from_cwd_is_not_approved` (method, line 208) `def test_probe_shadowed_from_cwd_is_not_approved(self, tmp_path, monkeypatch)`
  - `_Worker` (class, line 36) `class _Worker(WorkerExecutionMixin)`
  - `_append` (function, line 155) `def _append(index)`
  - `_Worker` (class, line 190) `class _Worker(WorkerExecutionMixin)`
- Depends on: [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/beacons/__init__.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_execution.py)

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
  - `test_lazyown_planner_exposes_worker_control_and_trace_tools` (function, line 160) `def test_lazyown_planner_exposes_worker_control_and_trace_tools(tmp_path, monkeypatch)`
  - `test_lazyown_text_tool_parser_recognizes_trace_and_asset_tools` (function, line 190) `def test_lazyown_text_tool_parser_recognizes_trace_and_asset_tools()`
  - `test_lazyown_planning_wait_requires_existing_prerequisites` (function, line 208) `def test_lazyown_planning_wait_requires_existing_prerequisites(tmp_path, monkeypatch)`
  - `test_lazyown_planner_retries_once_then_records_stall` (function, line 222) `def test_lazyown_planner_retries_once_then_records_stall(tmp_path, monkeypatch)`
  - `test_coverage_ledger_records_negative_results_and_gaps` (function, line 245) `def test_coverage_ledger_records_negative_results_and_gaps(tmp_path, monkeypatch)`
  - `test_lazyown_goal_closes_only_with_observed_evidence` (function, line 263) `def test_lazyown_goal_closes_only_with_observed_evidence(tmp_path, monkeypatch)`
  - `_no_direction` (function, line 57) `def _no_direction(goals, existing, triggers)`
  - `_fake_loop` (function, line 133) `def _fake_loop()`
  - `_fake_agentic` (function, line 231) `def _fake_agentic(goals, existing, triggers)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/stores.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/tool_protocol.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py)

## tests/test_loop_harness_prompts.py
- Doc: Tests for the harness prompt catalogue.
- Layer: testing
- Language: py
- Symbols:
  - `test_planner_prompt_forbids_command_syntax` (function, line 8) `def test_planner_prompt_forbids_command_syntax()`
  - `test_worker_prompt_requires_writeback` (function, line 16) `def test_worker_prompt_requires_writeback()`
  - `test_goals_prompt_extracts_constraints_first` (function, line 23) `def test_goals_prompt_extracts_constraints_first()`
  - `test_override_wins_and_blank_falls_back` (function, line 29) `def test_override_wins_and_blank_falls_back()`
  - `test_artifact_tail_names_work_dir` (function, line 34) `def test_artifact_tail_names_work_dir()`
  - `test_wrapup_families_differ_for_planner` (function, line 40) `def test_wrapup_families_differ_for_planner()`
  - `test_planner_prompt_fits_the_local_context_budget` (function, line 48) `def test_planner_prompt_fits_the_local_context_budget()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

## tests/test_loop_intercept_rules.py
- Doc: Tests for intercept rule priority and strict judge parsing.
- Layer: testing
- Language: py
- Symbols:
  - `test_higher_priority_rule_wins` (function, line 8) `def test_higher_priority_rule_wins()`
  - `test_no_rule_no_judge_fails_closed` (function, line 17) `def test_no_rule_no_judge_fails_closed()`
  - `test_judge_ask_requires_comment` (function, line 23) `def test_judge_ask_requires_comment()`
  - `test_json_judge_verdict` (function, line 32) `def test_json_judge_verdict()`
  - `test_first_match_keeps_insertion_order_on_ties` (function, line 38) `def test_first_match_keeps_insertion_order_on_ties()`
  - `test_guard_check_uses_priority_rules` (function, line 46) `def test_guard_check_uses_priority_rules(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/leases.py)

## tests/test_loop_llm_extract.py
- Doc: BDD for hardened LLM step extraction.
- Layer: testing
- Language: py
- Symbols:
  - `test_json_fragment_is_rejected` (function, line 15) `def test_json_fragment_is_rejected()`
  - `test_truncated_json_still_recovers_complete_command_field` (function, line 23) `def test_truncated_json_still_recovers_complete_command_field()`
  - `test_fragment_only_reply_yields_no_commands` (function, line 29) `def test_fragment_only_reply_yields_no_commands()`
  - `test_valid_json_array_is_parsed` (function, line 35) `def test_valid_json_array_is_parsed()`
  - `test_bare_line_reply_still_parses` (function, line 40) `def test_bare_line_reply_still_parses()`
  - `test_prose_guard_rejects_json_fragment` (function, line 44) `def test_prose_guard_rejects_json_fragment()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)


Next: [KB_tests_p9.md](Agent-KB_tests_p9)
