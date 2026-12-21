# Subsystem: tests (page 24 of 39)
Previous: [KB_tests_p23.md](Agent-KB_tests_p23)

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
  - `test_gate_pass_when_approved` (method, line 53) `def test_gate_pass_when_approved(self, monkeypatch)`
  - `test_gate_skipped_autonomous` (method, line 61) `def test_gate_skipped_autonomous(self, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)

## tests/test_loop_chain_perceptor.py
- Doc: Deterministic unlocked-chain perceptor contract.
- Layer: testing
- Language: py
- Symbols:
  - `_Graph` (class, line 11) `class _Graph`
  - `_node` (function, line 23) `def _node(node_id, kind, text, meta, state)`
  - `test_lfi_and_sqli_findings_unlock_chained_followups` (function, line 27) `def test_lfi_and_sqli_findings_unlock_chained_followups()`
  - `test_surface_and_multi_account_and_capability_bridge_rules` (function, line 46) `def test_surface_and_multi_account_and_capability_bridge_rules()`
  - `test_open_intent_and_inferred_facts_do_not_unlock_chains` (function, line 72) `def test_open_intent_and_inferred_facts_do_not_unlock_chains()`
  - `test_chain_candidate_provider_is_registered_and_planner_emits_tuple` (function, line 81) `def test_chain_candidate_provider_is_registered_and_planner_emits_tuple()`
  - `__init__` (method, line 12) `def __init__(self, facts, findings, intents)`
  - `list` (method, line 19) `def list(self, kind)`
  - `_Planner` (class, line 86) `class _Planner`
  - `__init__` (method, line 87) `def __init__(self)`
  - `_chain_credentials` (method, line 91) `def _chain_credentials(self)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/candidate_provider.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/candidate_provider.py)

## tests/test_loop_citation_judge.py
- Doc: Citation-first retest and fenced judge prompt integration.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 15) `def sandbox(tmp_path, monkeypatch)`
  - `FakeTraffic` (class, line 23) `class FakeTraffic`
  - `test_citation_verdict_reproduces_without_execution` (function, line 36) `def test_citation_verdict_reproduces_without_execution(sandbox)`
  - `test_citation_verdict_none_without_quote` (function, line 62) `def test_citation_verdict_none_without_quote(sandbox)`
  - `test_citation_verdict_none_when_output_stale` (function, line 69) `def test_citation_verdict_none_when_output_stale(sandbox, monkeypatch)`
  - `test_report_binds_quote_meta` (function, line 87) `def test_report_binds_quote_meta(sandbox)`
  - `test_judge_prompt_fenced_when_enabled` (function, line 95) `def test_judge_prompt_fenced_when_enabled(sandbox, monkeypatch)`
  - `__init__` (method, line 24) `def __init__(self, rows)`
  - `read` (method, line 28) `def read(self, limit)`
  - `record` (method, line 31) `def record(self, kind, command, output, meta)`
  - `FakePool` (class, line 101) `class FakePool`
  - `members` (method, line 102) `def members(self)`
  - `complete` (method, line 105) `def complete(self, prompt, max_tokens)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cli_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_catalog.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## tests/test_loop_code_scope.py
- Doc: Tests for the code-mode scope gate.
- Layer: testing
- Language: py
- Symbols:
  - `_Store` (class, line 8) `class _Store`
  - `test_extract_hosts_finds_ipv4_and_url_hosts` (function, line 21) `def test_extract_hosts_finds_ipv4_and_url_hosts()`
  - `test_extract_hosts_ignores_junk_and_versions` (function, line 31) `def test_extract_hosts_ignores_junk_and_versions()`
  - `test_extract_hosts_is_capped` (function, line 36) `def test_extract_hosts_is_capped()`
  - `test_out_of_scope_hosts_denies_foreign_targets` (function, line 41) `def test_out_of_scope_hosts_denies_foreign_targets()`
  - `test_out_of_scope_hosts_allows_local_and_operator_endpoint` (function, line 46) `def test_out_of_scope_hosts_allows_local_and_operator_endpoint()`
  - `test_out_of_scope_hosts_fails_closed` (function, line 51) `def test_out_of_scope_hosts_fails_closed()`
  - `__init__` (method, line 11) `def __init__(self, scope)`
  - `get` (method, line 14) `def get(self, task_id)`
  - `Broken` (class, line 52) `class Broken`
  - `get` (method, line 53) `def get(self, task_id)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_codemode_repair.py
- Doc: Code-mode repair loop and persisted cheat-sheet contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_result` (function, line 13) `def _result(ok, result, stdout, error, duration)`
  - `worker_env` (function, line 18) `def worker_env(tmp_path, monkeypatch)`
  - `_patch_pool` (function, line 46) `def _patch_pool(monkeypatch, loop, replies)`
  - `test_repair_loop_retries_three_times_by_default_and_records_cheatsheet` (function, line 57) `def test_repair_loop_retries_three_times_by_default_and_records_cheatsheet(worker_env, monkeypatch)`
  - `test_repair_attempts_are_configurable_and_exhausted_failure_is_recorded` (function, line 96) `def test_repair_attempts_are_configurable_and_exhausted_failure_is_recorded(worker_env, monkeypatch)`
  - `test_codemode_lessons_render_is_bounded_and_marks_untrusted` (function, line 130) `def test_codemode_lessons_render_is_bounded_and_marks_untrusted(worker_env)`
  - `_complete` (function, line 49) `def _complete(self, prompt)`
  - `_run` (function, line 69) `def _run(script)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/__init__.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_cold_overview.py
- Doc: Cold debounce + planner overview parity (lazy 0.3.8 coldgraph).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `_old_facts` (function, line 16) `def _old_facts(graph, count, prefix)`
  - `test_compact_debounce_keeps_fresh_hot` (function, line 28) `def test_compact_debounce_keeps_fresh_hot(tmp_path, monkeypatch)`
  - `test_compact_folds_stale_facts` (function, line 41) `def test_compact_folds_stale_facts(tmp_path, monkeypatch)`
  - `test_planner_round_folds_minor_window` (function, line 56) `def test_planner_round_folds_minor_window(tmp_path, monkeypatch)`
  - `test_graph_overview_carries_findings_and_done_totals` (function, line 77) `def test_graph_overview_carries_findings_and_done_totals(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_command_surface.py
- Doc: Command-surface contract: LazyOwn cmd2 verb vs argv-only external shell.
- Layer: testing
- Language: py
- Symbols:
  - `test_known_auto_command_infers_lazyown_and_external_binary_infers_shell` (function, line 16) `def test_known_auto_command_infers_lazyown_and_external_binary_infers_shell()`
  - `test_interactive_lazyown_commands_are_refused_with_guidance` (function, line 24) `def test_interactive_lazyown_commands_are_refused_with_guidance()`
  - `test_disabled_lazyown_verb_names_the_catalog_not_a_missing_binary` (function, line 34) `def test_disabled_lazyown_verb_names_the_catalog_not_a_missing_binary()`
  - `test_unknown_verb_on_lazyown_surface_hints_shell` (function, line 41) `def test_unknown_verb_on_lazyown_surface_hints_shell()`
  - `test_unknown_surface_is_refused` (function, line 47) `def test_unknown_surface_is_refused()`
  - `test_shell_surface_refuses_metacharacters_substitution_and_wrappers` (function, line 53) `def test_shell_surface_refuses_metacharacters_substitution_and_wrappers()`
  - `test_resolve_for_step_keeps_auto_legacy_empty` (function, line 82) `def test_resolve_for_step_keeps_auto_legacy_empty()`
  - `test_apt_chain_auto_target_override_uses_chain_target_not_chain_name` (function, line 90) `def test_apt_chain_auto_target_override_uses_chain_target_not_chain_name()`
  - `test_execute_argv_streaming_runs_without_shell_expansion` (function, line 95) `def test_execute_argv_streaming_runs_without_shell_expansion()`
  - `test_build_executor_shell_surface_uses_argv_only` (function, line 107) `def test_build_executor_shell_surface_uses_argv_only(monkeypatch)`
  - `pytest_fail` (function, line 125) `def pytest_fail(message)`
  - `test_shell_argv_quotes_allow_literal_password_with_spaces` (function, line 129) `def test_shell_argv_quotes_allow_literal_password_with_spaces()`
  - `test_install_surface_accepts_only_allowlisted_recipes` (function, line 135) `def test_install_surface_accepts_only_allowlisted_recipes()`
  - `test_legacy_interactive_lazyown_wrappers_are_steered_to_shell` (function, line 145) `def test_legacy_interactive_lazyown_wrappers_are_steered_to_shell()`
  - `_fake_argv` (function, line 113) `def _fake_argv(argv, on_output, timeout_sec)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py)

## tests/test_loop_compaction_parity.py
- Doc: Parity: compactor delegation returns the same block shapes as the primitives.
- Layer: testing
- Language: py
- Symbols:
  - `test_single_member_block_is_not_folded` (function, line 8) `def test_single_member_block_is_not_folded()`
  - `test_revived_member_is_not_covered_after_digest_drops_it` (function, line 14) `def test_revived_member_is_not_covered_after_digest_drops_it()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_configurator.py
- Doc: Loop configurator service and Flask surface route tests.
- Layer: testing
- Language: py
- Symbols:
  - `payload_store` (function, line 18) `def payload_store(monkeypatch)`
  - `_app` (function, line 38) `def _app()`
  - `test_configurator_routes_are_mounted` (function, line 61) `def test_configurator_routes_are_mounted()`
  - `test_snapshot_exposes_every_configurator_section` (function, line 74) `def test_snapshot_exposes_every_configurator_section(payload_store)`
  - `test_apply_updates_profiles_skills_selectors_pacing_and_gate` (function, line 90) `def test_apply_updates_profiles_skills_selectors_pacing_and_gate(payload_store)`
  - `test_apply_validates_before_writing_any_section` (function, line 120) `def test_apply_validates_before_writing_any_section(payload_store)`
  - `test_flask_api_reads_and_updates_state` (function, line 141) `def test_flask_api_reads_and_updates_state(payload_store, monkeypatch)`
  - `test_pages_render_and_require_operator_session` (function, line 171) `def test_pages_render_and_require_operator_session(payload_store, monkeypatch)`
  - `_load` (function, line 21) `def _load(target)`
  - `_save` (function, line 24) `def _save(data, target)`
  - `login` (function, line 54) `def login()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`lazyc2/blueprints/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/configurator.py), [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_context.py
- Doc: LoopContext explicit ports and legacy host adapter contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_context_ports_delegate_store_helpers` (function, line 8) `def test_context_ports_delegate_store_helpers(tmp_path)`
  - `test_legacy_host_adapter_preserves_existing_seams` (function, line 25) `def test_legacy_host_adapter_preserves_existing_seams(monkeypatch)`
  - `test_runtime_helpers` (function, line 39) `def test_runtime_helpers()`
  - `test_llm_pool_uses_context_boundary` (function, line 47) `def test_llm_pool_uses_context_boundary()`
  - `_Host` (class, line 26) `class _Host`
  - `_store_path` (method, line 30) `def _store_path(name)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py)

## tests/test_loop_context_telemetry.py
- Doc: Size-only context telemetry contract.
- Layer: testing
- Language: py
- Symbols:
  - `_enable` (function, line 8) `def _enable(tmp_path, monkeypatch)`
  - `test_records_sizes_only_and_summarises` (function, line 18) `def test_records_sizes_only_and_summarises(tmp_path, monkeypatch)`
  - `test_disabled_records_nothing` (function, line 50) `def test_disabled_records_nothing(tmp_path, monkeypatch)`
  - `test_measure_messages_counts_last_message` (function, line 59) `def test_measure_messages_counts_last_message()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_coordination.py
- Doc: Coordination contracts ported from ARTEX: brief, hypothesis, capability, dedupe, continuations.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 10) `def _engine(tmp_path, monkeypatch)`
  - `test_direction_fingerprint_collapses_digits_but_keeps_shape` (function, line 24) `def test_direction_fingerprint_collapses_digits_but_keeps_shape()`
  - `test_duplicate_intent_needs_shared_target_or_lineage` (function, line 31) `def test_duplicate_intent_needs_shared_target_or_lineage()`
  - `test_duplicate_intent_reads_legacy_target_payloads` (function, line 53) `def test_duplicate_intent_reads_legacy_target_payloads()`
  - `test_duplicate_intent_ignores_lineage_when_neither_side_binds_assets` (function, line 63) `def test_duplicate_intent_ignores_lineage_when_neither_side_binds_assets()`
  - `test_duplicate_intent_pending_counts_as_in_flight` (function, line 73) `def test_duplicate_intent_pending_counts_as_in_flight()`
  - `test_duplicate_intent_requires_matching_direction` (function, line 81) `def test_duplicate_intent_requires_matching_direction()`
  - `test_hypothesis_close_requires_reason_and_reopen_requires_evidence` (function, line 91) `def test_hypothesis_close_requires_reason_and_reopen_requires_evidence(tmp_path, monkeypatch)`
  - `test_capability_ledger_validation_and_overview` (function, line 114) `def test_capability_ledger_validation_and_overview(tmp_path, monkeypatch)`
  - `test_task_brief_collects_live_state_and_fences_derived_rows` (function, line 168) `def test_task_brief_collects_live_state_and_fences_derived_rows(tmp_path, monkeypatch)`
  - `test_planning_continuations_pages_older_checkpoints` (function, line 195) `def test_planning_continuations_pages_older_checkpoints(tmp_path, monkeypatch)`
  - `test_coverage_frontier_ranks_untested_services_first` (function, line 213) `def test_coverage_frontier_ranks_untested_services_first(tmp_path, monkeypatch)`
  - `test_finish_plan_refuses_while_coverage_mode_has_open_cells` (function, line 234) `def test_finish_plan_refuses_while_coverage_mode_has_open_cells(tmp_path, monkeypatch)`
  - `test_planner_system_prompt_carries_data_rule_once` (function, line 253) `def test_planner_system_prompt_carries_data_rule_once(tmp_path, monkeypatch)`
  - `test_task_switches_persist_turbo_and_coverage` (function, line 268) `def test_task_switches_persist_turbo_and_coverage(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/duplicate_intent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/duplicate_intent.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/intent_text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intent_text.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## tests/test_loop_destructive.py
- Doc: Destructive command gate and confirm-destructive override precedence.
- Layer: testing
- Language: py
- Symbols:
  - `payload_store` (function, line 11) `def payload_store(monkeypatch)`
  - `test_destructive_patterns_classify_commands` (function, line 46) `def test_destructive_patterns_classify_commands(command, pattern)`
  - `test_safe_commands_are_not_destructive` (function, line 63) `def test_safe_commands_are_not_destructive(command)`
  - `test_confirmation_defaults_true_and_uses_payload_toggle` (function, line 67) `def test_confirmation_defaults_true_and_uses_payload_toggle(payload_store)`
  - `test_task_launch_override_wins_over_global_toggle` (function, line 81) `def test_task_launch_override_wins_over_global_toggle(payload_store)`
  - `test_task_store_launch_context_roundtrip` (function, line 102) `def test_task_store_launch_context_roundtrip(tmp_path, monkeypatch)`
  - `test_operator_config_exposes_destructive_toggle` (function, line 121) `def test_operator_config_exposes_destructive_toggle()`
  - `_load` (function, line 14) `def _load(target)`
  - `_save` (function, line 17) `def _save(data, target)`
  - `_Store` (class, line 82) `class _Store`
  - `__init__` (method, line 83) `def __init__(self, context)`
  - `launch_context` (method, line 86) `def launch_context(self, task_id)`
- Depends on: [`cli/orchestrator_assets_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_common.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_deterministic_first.py
- Doc: Deterministic-first, LLM-last for exploitation intents (lever #5).
- Layer: testing
- Language: py
- Symbols:
  - `worker_env` (function, line 20) `def worker_env(tmp_path, monkeypatch)`
  - `_spy_llm_tiers` (function, line 48) `def _spy_llm_tiers(worker, monkeypatch, calls)`
  - `test_loop_exploit_first_opt_in_default_off` (function, line 59) `def test_loop_exploit_first_opt_in_default_off()`
  - `test_exploit_intent_skips_agentic_tier_when_enabled` (function, line 66) `def test_exploit_intent_skips_agentic_tier_when_enabled(worker_env, monkeypatch)`
  - `test_recon_intent_still_uses_llm_tiers_when_enabled` (function, line 80) `def test_recon_intent_still_uses_llm_tiers_when_enabled(worker_env, monkeypatch)`
  - `test_default_off_keeps_llm_first_for_exploit` (function, line 91) `def test_default_off_keeps_llm_first_for_exploit(worker_env, monkeypatch)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guard_rules.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## tests/test_loop_discovery_gate.py
- Doc: Discovery-coverage gate contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_graph` (function, line 11) `def _graph(tmp_path, monkeypatch, task)`
  - `_complete` (function, line 26) `def _complete()`
  - `test_missing_checks_require_all_five` (function, line 39) `def test_missing_checks_require_all_five()`
  - `test_exhaustion_claim_detection_is_narrow` (function, line 47) `def test_exhaustion_claim_detection_is_narrow()`
  - `test_extract_hosts_reads_urls_ips_and_bare_hosts_without_filenames` (function, line 55) `def test_extract_hosts_reads_urls_ips_and_bare_hosts_without_filenames()`
  - `test_complete_artifact_unlocks_the_claim` (function, line 65) `def test_complete_artifact_unlocks_the_claim(tmp_path, monkeypatch)`
  - `test_incomplete_artifact_lists_the_missing_check` (function, line 76) `def test_incomplete_artifact_lists_the_missing_check(tmp_path, monkeypatch)`
  - `test_claim_without_host_is_refused` (function, line 85) `def test_claim_without_host_is_refused(tmp_path, monkeypatch)`
  - `test_non_claim_is_always_allowed` (function, line 92) `def test_non_claim_is_always_allowed(tmp_path, monkeypatch)`
  - `test_record_rejects_empty_host` (function, line 97) `def test_record_rejects_empty_host(tmp_path, monkeypatch)`
  - `test_enabled_reads_loop_intel_config` (function, line 103) `def test_enabled_reads_loop_intel_config(monkeypatch)`
  - `test_host_normalization_strips_scheme_path_and_port` (function, line 112) `def test_host_normalization_strips_scheme_path_and_port()`
  - `test_record_derives_the_host_from_a_url_surface` (function, line 120) `def test_record_derives_the_host_from_a_url_surface(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/discovery_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/discovery_gate.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_dreamer.py
- Doc: Dreamer candidate generation and review contract.
- Layer: testing
- Language: py
- Symbols:
  - `_Pool` (class, line 10) `class _Pool`
  - `_engine` (function, line 23) `def _engine(tmp_path, monkeypatch)`
  - `test_dreamer_generates_pending_candidates_and_writes_only_on_approval` (function, line 41) `def test_dreamer_generates_pending_candidates_and_writes_only_on_approval(tmp_path, monkeypatch)`
  - `test_dreamer_drops_candidates_with_unknown_citations` (function, line 76) `def test_dreamer_drops_candidates_with_unknown_citations(tmp_path, monkeypatch)`
  - `test_dreamer_rejects_without_writing` (function, line 90) `def test_dreamer_rejects_without_writing(tmp_path, monkeypatch)`
  - `__init__` (method, line 11) `def __init__(self, reply)`
  - `members` (method, line 15) `def members(self)`
  - `complete` (method, line 18) `def complete(self)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_event_store.py
- Doc: Tests for the SQLite event store and worker communication board.
- Layer: testing
- Language: py
- Symbols:
  - `_tmp_dir` (function, line 21) `def _tmp_dir()`
  - `EventStoreSpec` (class, line 25) `class EventStoreSpec(TestCase)`
  - `setUp` (method, line 26) `def setUp(self)`
  - `test_append_and_read_events` (method, line 30) `def test_append_and_read_events(self)`
  - `test_foothold_and_message_filters` (method, line 40) `def test_foothold_and_message_filters(self)`
  - `test_message_kinds_validated` (method, line 47) `def test_message_kinds_validated(self)`
  - `test_fleet_context_excludes_own_task` (method, line 52) `def test_fleet_context_excludes_own_task(self)`
  - `test_fleet_context_includes_all_when_no_task` (method, line 59) `def test_fleet_context_includes_all_when_no_task(self)`
  - `test_record_outcome_posts_foothold_on_shell` (method, line 64) `def test_record_outcome_posts_foothold_on_shell(self)`
  - `test_record_outcome_ignores_non_shell` (method, line 80) `def test_record_outcome_ignores_non_shell(self)`
  - `test_summary_and_prune` (method, line 84) `def test_summary_and_prune(self)`
  - `test_thread_connections_are_independent` (method, line 95) `def test_thread_connections_are_independent(self)`
  - `_write` (function, line 99) `def _write()`
- Depends on: [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py)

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
- Depends on: [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence.py)

## tests/test_loop_evidence_enforcement.py
- Doc: Tool-enforced proof binding for small local models.
- Layer: testing
- Language: py
- Symbols:
  - `_Traffic` (class, line 10) `class _Traffic`
  - `_Worker` (class, line 30) `class _Worker(WorkerAgenticMixin)`
  - `test_report_finding_auto_binds_matching_traffic_as_proof` (function, line 38) `def test_report_finding_auto_binds_matching_traffic_as_proof()`
  - `test_report_finding_auto_bind_skips_unrelated_evidence` (function, line 48) `def test_report_finding_auto_bind_skips_unrelated_evidence()`
  - `test_text_protocol_preserves_confidence_and_traffic_signals` (function, line 54) `def test_text_protocol_preserves_confidence_and_traffic_signals()`
  - `__init__` (method, line 11) `def __init__(self)`
  - `read` (method, line 22) `def read(self, limit)`
  - `bind` (method, line 25) `def bind(self, finding_id, digest, graph, role, note)`
  - `__init__` (method, line 31) `def __init__(self)`
  - `_auto_bind_body_hits` (method, line 34) `def _auto_bind_body_hits(self, finding, seed)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

## tests/test_loop_execution_guards.py
- Doc: Poll-loop and failure-loop detector contracts.
- Layer: testing
- Language: py
- Symbols:
  - `test_command_classification_separates_sleep_poll_write_and_unknown` (function, line 8) `def test_command_classification_separates_sleep_poll_write_and_unknown()`
  - `test_identical_polls_with_sleep_trip_after_three` (function, line 16) `def test_identical_polls_with_sleep_trip_after_three()`
  - `test_poll_without_sleep_or_with_changed_response_does_not_trip` (function, line 26) `def test_poll_without_sleep_or_with_changed_response_does_not_trip()`
  - `test_write_resets_the_poll_streak` (function, line 35) `def test_write_resets_the_poll_streak()`
  - `test_fail_loop_trips_on_same_error_and_resets_on_success` (function, line 45) `def test_fail_loop_trips_on_same_error_and_resets_on_success()`
  - `test_execution_guards_from_config_can_be_disabled` (function, line 55) `def test_execution_guards_from_config_can_be_disabled(monkeypatch)`
  - `test_sweep_trips_on_many_inputs_with_one_identical_response` (function, line 65) `def test_sweep_trips_on_many_inputs_with_one_identical_response()`
  - `test_sweep_ignores_changed_responses_writes_failures_and_counts_per_route` (function, line 75) `def test_sweep_ignores_changed_responses_writes_failures_and_counts_per_route()`
  - `test_sweep_can_be_disabled_by_config` (function, line 89) `def test_sweep_can_be_disabled_by_config(monkeypatch)`
  - `test_write_tool_call_resets_the_detectors` (function, line 97) `def test_write_tool_call_resets_the_detectors()`
  - `test_execution_guards_shadow_from_config` (function, line 108) `def test_execution_guards_shadow_from_config(monkeypatch)`
- Depends on: [`modules/loop/execution_guards.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/execution_guards.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_loop_exit_gate.py
- Doc: Honest loop endings: exit-code mapping, autonomous gate and headless runner.
- Layer: testing
- Language: py
- Symbols:
  - `_abort_cause_literals` (function, line 15) `def _abort_cause_literals(source)`
  - `test_terminal_autopwn_fallback_cause_is_valid` (function, line 37) `def test_terminal_autopwn_fallback_cause_is_valid()`
  - `test_every_abort_call_site_uses_a_registered_cause` (function, line 43) `def test_every_abort_call_site_uses_a_registered_cause()`
  - `test_loop_exit_code_mapping` (function, line 57) `def test_loop_exit_code_mapping()`
  - `test_autonomous_gate_raises_only_when_env_set` (function, line 79) `def test_autonomous_gate_raises_only_when_env_set(monkeypatch)`
  - `test_write_loop_result_workspace` (function, line 98) `def test_write_loop_result_workspace(tmp_path, monkeypatch)`
  - `test_write_loop_result_sessions_fallback` (function, line 116) `def test_write_loop_result_sessions_fallback(tmp_path, monkeypatch)`
  - `_ExitShell` (class, line 128) `class _ExitShell`
  - `test_headless_catches_systemexit` (function, line 136) `def test_headless_catches_systemexit()`
  - `test_headless_chain_stops_on_failure` (function, line 146) `def test_headless_chain_stops_on_failure()`
  - `test_report_result_prints_verdict` (function, line 167) `def test_report_result_prints_verdict(capsys)`
  - `__init__` (method, line 129) `def __init__(self, code)`
  - `onecmd` (method, line 132) `def onecmd(self, cmd)`
  - `_Shell` (class, line 149) `class _Shell`
  - `__init__` (method, line 150) `def __init__(self)`
  - `onecmd` (method, line 153) `def onecmd(self, cmd)`
- Depends on: [`cli/headless.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/headless.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)


Next: [KB_tests_p25.md](Agent-KB_tests_p25)
