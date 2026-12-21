# Subsystem: tests (page 27 of 39)
Previous: [KB_tests_p26.md](Agent-KB_tests_p26)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_progress.py)

## tests/test_loop_prompt_builder.py
- Doc: Token-budgeted deterministic prompt assembler.
- Layer: testing
- Language: py
- Symbols:
  - `test_stable_blocks_lead_and_priority_packs_dynamic` (function, line 15) `def test_stable_blocks_lead_and_priority_packs_dynamic()`
  - `test_budget_omits_low_priority_blocks_with_marker` (function, line 29) `def test_budget_omits_low_priority_blocks_with_marker()`
  - `test_estimate_fit_and_profile_budget` (function, line 44) `def test_estimate_fit_and_profile_budget()`
  - `_Profile` (class, line 51) `class _Profile`
- Depends on: [`modules/loop/prompt_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/prompt_builder.py)

## tests/test_loop_prompt_cache.py
- Doc: Stable-prefix prompt ordering contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_stable_blocks_lead_and_dynamic_tail_follows` (function, line 8) `def test_stable_blocks_lead_and_dynamic_tail_follows()`
  - `test_sibling_intents_share_the_static_prefix` (function, line 15) `def test_sibling_intents_share_the_static_prefix()`
- Depends on: [`modules/loop/prompt_cache.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/prompt_cache.py)

## tests/test_loop_refactor_ratchet.py
- Doc: Ratchet guards for the auto-loop refactor plan.
- Layer: testing
- Language: py
- Symbols:
  - `_host_calls` (function, line 22) `def _host_calls(path)`
  - `test_legacy_host_calls_never_grow` (function, line 26) `def test_legacy_host_calls_never_grow()`
  - `test_hot_loop_files_never_grow` (function, line 31) `def test_hot_loop_files_never_grow()`
  - `test_loop_context_boundary_is_importable_without_lazy_loop_cycle` (function, line 42) `def test_loop_context_boundary_is_importable_without_lazy_loop_cycle()`
- Depends on: [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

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
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_service.py
- Doc: Tests for the loop service projections and operator endpoints.
- Layer: testing
- Language: py
- Symbols:
  - `store_dir` (function, line 18) `def store_dir(tmp_path)`
  - `_seed_task` (function, line 23) `def _seed_task(store_dir)`
  - `_app` (function, line 43) `def _app(monkeypatch)`
  - `test_task_plan_and_tasks_projection` (function, line 75) `def test_task_plan_and_tasks_projection(store_dir)`
  - `test_task_capabilities_projection` (function, line 91) `def test_task_capabilities_projection(store_dir)`
  - `test_task_web_filters_web_assets_and_reports_coverage` (function, line 102) `def test_task_web_filters_web_assets_and_reports_coverage(store_dir)`
  - `test_task_identity_lists_and_diffs` (function, line 122) `def test_task_identity_lists_and_diffs(store_dir, monkeypatch)`
  - `test_task_objectives_reads_task_owned_queue_rows` (function, line 151) `def test_task_objectives_reads_task_owned_queue_rows(store_dir, monkeypatch, tmp_path)`
  - `test_pivots_labs_experiments_and_flags` (function, line 172) `def test_pivots_labs_experiments_and_flags(store_dir, monkeypatch)`
  - `test_events_returns_only_rows_after_cursor` (function, line 189) `def test_events_returns_only_rows_after_cursor(store_dir, monkeypatch, tmp_path)`
  - `test_loop_console_routes_and_sse_replay` (function, line 205) `def test_loop_console_routes_and_sse_replay(store_dir, monkeypatch, tmp_path)`
  - `test_task_signals_projection_and_console_route` (function, line 259) `def test_task_signals_projection_and_console_route(store_dir, monkeypatch)`
  - `test_task_chains_projection_and_console_route` (function, line 286) `def test_task_chains_projection_and_console_route(store_dir)`
  - `test_apt_distil_scan_gym_epochs_and_findings_routes` (function, line 301) `def test_apt_distil_scan_gym_epochs_and_findings_routes(store_dir, monkeypatch, tmp_path)`
  - `test_loop_catalog_exposes_enabled_iis_verbs_and_addons` (function, line 364) `def test_loop_catalog_exposes_enabled_iis_verbs_and_addons(store_dir, monkeypatch)`
  - `index` (function, line 57) `def index()`
  - `loop_skills_page` (function, line 63) `def loop_skills_page()`
  - `loop_configurator_page` (function, line 67) `def loop_configurator_page()`
  - `_diff` (function, line 138) `def _diff(tid, base, other)`
- Depends on: [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py)

## tests/test_loop_skill_registry.py
- Doc: Loop skill packs: registry, toggles, run scope and selector proposals.
- Layer: testing
- Language: py
- Symbols:
  - `payload_store` (function, line 12) `def payload_store(monkeypatch)`
  - `test_skill_order_and_metadata_match_confirmed_improvement_order` (function, line 32) `def test_skill_order_and_metadata_match_confirmed_improvement_order()`
  - `test_skill_toggle_persists_to_payload_and_filters_enabled` (function, line 57) `def test_skill_toggle_persists_to_payload_and_filters_enabled(payload_store)`
  - `test_run_scope_overrides_skills_and_lab_context` (function, line 68) `def test_run_scope_overrides_skills_and_lab_context(payload_store)`
  - `test_lab_context_reads_payload_lab_gym_and_orchestrator_section` (function, line 88) `def test_lab_context_reads_payload_lab_gym_and_orchestrator_section(payload_store)`
  - `_bind_rows` (function, line 97) `def _bind_rows(monkeypatch, rows)`
  - `test_skill_pack_selector_proposes_first_enabled_matching_chain` (function, line 115) `def test_skill_pack_selector_proposes_first_enabled_matching_chain(monkeypatch, payload_store)`
  - `test_skill_pack_selector_respects_exclude_toggles_and_phase` (function, line 129) `def test_skill_pack_selector_respects_exclude_toggles_and_phase(monkeypatch, payload_store)`
  - `test_skill_pack_selector_requires_creds_except_lateral` (function, line 146) `def test_skill_pack_selector_requires_creds_except_lateral(monkeypatch, payload_store)`
  - `test_skill_pack_selector_lab_pack_needs_lab_context` (function, line 167) `def test_skill_pack_selector_lab_pack_needs_lab_context(monkeypatch, payload_store)`
  - `test_skill_pack_selector_never_proposes_guidance_only_research` (function, line 181) `def test_skill_pack_selector_never_proposes_guidance_only_research(monkeypatch, payload_store)`
  - `test_skill_pack_is_registered_in_shared_cascade` (function, line 190) `def test_skill_pack_is_registered_in_shared_cascade()`
  - `_load` (function, line 15) `def _load(target)`
  - `_save` (function, line 18) `def _save(data, target)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_match.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/selection/skill_pack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/skill_pack.py)

## tests/test_loop_skill_usage.py
- Doc: Skill usage ledger and gap backlog contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_isolated` (function, line 8) `def _isolated(monkeypatch, tmp_path)`
  - `test_hits_and_misses_are_metered_and_aggregated` (function, line 15) `def test_hits_and_misses_are_metered_and_aggregated(monkeypatch, tmp_path)`
  - `test_limits_are_clamped_and_empty_names_rejected` (function, line 30) `def test_limits_are_clamped_and_empty_names_rejected(monkeypatch, tmp_path)`
  - `test_metering_failure_never_raises` (function, line 40) `def test_metering_failure_never_raises(monkeypatch)`
  - `test_reset_clears_the_ledger` (function, line 52) `def test_reset_clears_the_ledger(monkeypatch, tmp_path)`
  - `_broken` (function, line 41) `def _broken()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py)

## tests/test_loop_spawn_side.py
- Doc: Multi-session chat, persistent side questions, spawn inheritance (lazy 0.3.9).
- Layer: testing
- Language: py
- Symbols:
  - `_patched_engine` (function, line 8) `def _patched_engine(tmp_path, monkeypatch)`
  - `test_chat_sessions_stay_independent` (function, line 16) `def test_chat_sessions_stay_independent(tmp_path, monkeypatch)`
  - `test_side_questions_persist_and_recall` (function, line 37) `def test_side_questions_persist_and_recall(tmp_path, monkeypatch)`
  - `test_spawn_inherits_scope_and_findings_read_only` (function, line 54) `def test_spawn_inherits_scope_and_findings_read_only(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## tests/test_loop_store_race.py
- Doc: Store file writes stay atomic under parallel workers (race regression).
- Layer: testing
- Language: py
- Symbols:
  - `test_save_json_survives_parallel_writers` (function, line 10) `def test_save_json_survives_parallel_writers(tmp_path, monkeypatch)`
  - `writer` (function, line 18) `def writer(worker)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_orchestrator_feedback.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_surface_manifest.py
- Doc: Parity checks between the loop surface manifest and its implementations.
- Layer: testing
- Language: py
- Symbols:
  - `test_manifest_templates_exist` (function, line 12) `def test_manifest_templates_exist()`
  - `test_manifest_pages_and_apis_are_declared_in_blueprint` (function, line 17) `def test_manifest_pages_and_apis_are_declared_in_blueprint()`
  - `test_manifest_tui_tabs_exist_in_dashboard` (function, line 28) `def test_manifest_tui_tabs_exist_in_dashboard()`
  - `test_manifest_is_serializable_and_unique` (function, line 35) `def test_manifest_is_serializable_and_unique()`
  - `test_manifest_surfaces_expose_gui_tui_and_cli_adapters` (function, line 43) `def test_manifest_surfaces_expose_gui_tui_and_cli_adapters()`
  - `test_llm_surface_declares_model_profile_routes` (function, line 60) `def test_llm_surface_declares_model_profile_routes()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)

## tests/test_loop_task_outcome.py
- Doc: Task outcome baseline contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 10) `def _engine(tmp_path, monkeypatch)`
  - `test_outcome_counts_findings_intents_tokens_and_skills` (function, line 25) `def test_outcome_counts_findings_intents_tokens_and_skills(tmp_path, monkeypatch)`
  - `test_outcome_persists_and_reads_back` (function, line 54) `def test_outcome_persists_and_reads_back(tmp_path, monkeypatch)`
  - `test_unknown_task_keeps_zero_defaults` (function, line 63) `def test_unknown_task_keeps_zero_defaults(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tokens.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_terminal_fallback.py
- Doc: BDD for the terminal auto_pwn fallback on timeout.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 14) `def _engine(tmp_path, monkeypatch)`
  - `test_terminal_auto_pwn_runs_after_task_timeout` (function, line 28) `def test_terminal_auto_pwn_runs_after_task_timeout(tmp_path, monkeypatch)`
  - `_round` (function, line 36) `def _round(task_id, round_index, workers, executor)`
  - `_fallback` (function, line 45) `def _fallback(task_id, executor, activity)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_terminal_guard.py
- Doc: Terminal guard: a settled task is never reopened by a late writer.
- Layer: testing
- Language: py
- Symbols:
  - `test_late_writer_cannot_replace_terminal_state` (function, line 8) `def test_late_writer_cannot_replace_terminal_state()`
  - `test_non_terminal_writer_passes_through` (function, line 16) `def test_non_terminal_writer_passes_through()`
  - `test_terminal_set_is_closed` (function, line 20) `def test_terminal_set_is_closed()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_terminal_reason.py
- Doc: Tests for typed terminal reasons.
- Layer: testing
- Language: py
- Symbols:
  - `test_reason_to_intent_state_is_total` (function, line 8) `def test_reason_to_intent_state_is_total()`
  - `test_budget_and_abort_classification` (function, line 17) `def test_budget_and_abort_classification()`
  - `test_fallback_summary_names_intent` (function, line 24) `def test_fallback_summary_names_intent()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
  - `test_parse_text_tool_accepts_whole_json_command_object` (function, line 111) `def test_parse_text_tool_accepts_whole_json_command_object()`
  - `test_parse_text_tool_rejects_command_json_inside_prose` (function, line 116) `def test_parse_text_tool_rejects_command_json_inside_prose()`
  - `test_parse_text_tool_accepts_first_fenced_json_block` (function, line 120) `def test_parse_text_tool_accepts_first_fenced_json_block()`
  - `test_parse_text_tool_accepts_bare_command_inside_fence` (function, line 125) `def test_parse_text_tool_accepts_bare_command_inside_fence()`
  - `test_parse_text_tool_recovers_truncated_fenced_command` (function, line 133) `def test_parse_text_tool_recovers_truncated_fenced_command()`
  - `test_text_tool_loop_repairs_one_unparseable_reply` (function, line 138) `def test_text_tool_loop_repairs_one_unparseable_reply(monkeypatch)`
  - `test_text_tool_loop_repairs_twice` (function, line 162) `def test_text_tool_loop_repairs_twice(monkeypatch)`
  - `test_text_tool_loop_executes_commands_and_finishes` (function, line 186) `def test_text_tool_loop_executes_commands_and_finishes(monkeypatch)`
  - `test_text_tool_loop_rejects_fragment_and_does_not_claim` (function, line 212) `def test_text_tool_loop_rejects_fragment_and_does_not_claim(monkeypatch)`
  - `test_llm_refusal_is_rejected_as_intent` (function, line 234) `def test_llm_refusal_is_rejected_as_intent()`
  - `test_resolve_agentic_model_prefers_configured_backend` (function, line 245) `def test_resolve_agentic_model_prefers_configured_backend(monkeypatch)`
  - `test_prefer_text_tools_for_local_backend` (function, line 279) `def test_prefer_text_tools_for_local_backend(monkeypatch)`
  - `test_text_tool_prompt_includes_known_credentials_and_guidance` (function, line 293) `def test_text_tool_prompt_includes_known_credentials_and_guidance(monkeypatch)`
  - `test_parse_text_tool_supports_fact_and_finding_writes` (function, line 313) `def test_parse_text_tool_supports_fact_and_finding_writes()`
  - `test_text_tool_loop_records_fact_and_finding` (function, line 323) `def test_text_tool_loop_records_fact_and_finding(monkeypatch)`
  - `test_text_tool_prompt_is_structured_with_verb_summaries` (function, line 356) `def test_text_tool_prompt_is_structured_with_verb_summaries(monkeypatch)`
  - `test_payload_int_knobs_are_bounded` (function, line 367) `def test_payload_int_knobs_are_bounded(monkeypatch)`
  - `test_command_catalog_ranks_credential_dump_verbs` (function, line 377) `def test_command_catalog_ranks_credential_dump_verbs()`
  - `test_extract_llm_commands_reads_fenced_array_inside_prose` (function, line 385) `def test_extract_llm_commands_reads_fenced_array_inside_prose()`
  - `test_parse_text_tool_accepts_fenced_array_in_prose` (function, line 390) `def test_parse_text_tool_accepts_fenced_array_in_prose()`
  - `test_parse_text_tool_preserves_surface_and_blocks_unsafe_shell` (function, line 396) `def test_parse_text_tool_preserves_surface_and_blocks_unsafe_shell(monkeypatch)`
  - `test_text_tool_allows_adaptive_retries_with_new_arguments` (function, line 430) `def test_text_tool_allows_adaptive_retries_with_new_arguments(monkeypatch)`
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
  - `_Pool` (class, line 250) `class _Pool`
  - `_raw` (function, line 259) `def _raw(config, backend)`
  - `_payload` (function, line 282) `def _payload()`
  - `members` (method, line 251) `def members(self)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_agent.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
  - `test_worker_estimate_uses_finished_intents` (function, line 114) `def test_worker_estimate_uses_finished_intents(ledger)`
  - `test_worker_affordable_keeps_reserve` (function, line 121) `def test_worker_affordable_keeps_reserve(ledger)`
  - `test_planner_affordable_needs_cycle_room` (function, line 131) `def test_planner_affordable_needs_cycle_room(ledger)`
  - `test_planner_affordable_counts_planner_estimate` (function, line 138) `def test_planner_affordable_counts_planner_estimate(ledger)`
  - `test_planner_estimate_has_floor` (function, line 143) `def test_planner_estimate_has_floor(ledger)`
  - `test_planner_affordable_with_room` (function, line 148) `def test_planner_affordable_with_room(ledger)`
  - `_Member` (class, line 103) `class _Member`
  - `complete` (method, line 106) `def complete(self, prompt, session_key)`
- Depends on: [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tokens.py)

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
- Depends on: [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py)

## tests/test_loop_tool_rag.py
- Doc: Tool RAG projection contract.
- Layer: testing
- Language: py
- Symbols:
  - `_catalog` (function, line 8) `def _catalog(size)`
  - `test_small_catalog_and_empty_query_pass_through` (function, line 14) `def test_small_catalog_and_empty_query_pass_through()`
  - `test_core_tools_survive_and_relevant_tools_are_kept` (function, line 21) `def test_core_tools_survive_and_relevant_tools_are_kept()`
  - `test_projection_never_adds_a_name` (function, line 31) `def test_projection_never_adds_a_name()`
  - `test_specs_projection_preserves_catalog_order` (function, line 37) `def test_specs_projection_preserves_catalog_order()`
  - `test_tokenize_splits_on_non_alphanumerics` (function, line 50) `def test_tokenize_splits_on_non_alphanumerics()`
  - `test_min_catalog_boundary_projects_at_exactly_the_threshold` (function, line 54) `def test_min_catalog_boundary_projects_at_exactly_the_threshold()`
  - `test_parameter_names_feed_retrieval` (function, line 61) `def test_parameter_names_feed_retrieval()`
  - `test_score_ties_break_on_name_not_catalog_position` (function, line 67) `def test_score_ties_break_on_name_not_catalog_position()`
  - `test_core_tools_do_not_consume_the_non_core_budget` (function, line 75) `def test_core_tools_do_not_consume_the_non_core_budget()`
  - `test_zero_score_tools_are_not_kept` (function, line 82) `def test_zero_score_tools_are_not_kept()`
  - `test_default_k1_matches_the_bm25_constant` (function, line 88) `def test_default_k1_matches_the_bm25_constant()`
  - `test_lease_tools_stay_in_the_core_set` (function, line 95) `def test_lease_tools_stay_in_the_core_set()`
- Depends on: [`modules/loop/tool_rag.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_rag.py)

## tests/test_loop_tool_registry.py
- Doc: Tests for the harness tool catalogue and lane resolution.
- Layer: testing
- Language: py
- Symbols:
  - `test_lane_bindings_separate_planner_and_worker` (function, line 8) `def test_lane_bindings_separate_planner_and_worker()`
  - `test_scalar_defaults_are_injected_without_overwriting` (function, line 17) `def test_scalar_defaults_are_injected_without_overwriting()`
  - `test_guarded_tool_never_raises` (function, line 24) `def test_guarded_tool_never_raises()`
  - `test_resolve_tools_filters_by_lane` (function, line 32) `def test_resolve_tools_filters_by_lane()`
  - `test_lease_tools_are_bound_by_lane` (function, line 39) `def test_lease_tools_are_bound_by_lane()`
  - `boom` (function, line 25) `def boom(_value)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_loop_traces.py
- Doc: Shared worker-trace tool contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_Activity` (class, line 12) `class _Activity`
  - `test_trace_view_requires_an_intent` (function, line 23) `def test_trace_view_requires_an_intent()`
  - `test_trace_view_summary_flow_forwards_the_query` (function, line 28) `def test_trace_view_summary_flow_forwards_the_query()`
  - `test_trace_view_caps_details_and_reports_omitted_ids` (function, line 35) `def test_trace_view_caps_details_and_reports_omitted_ids()`
  - `test_executed_works_filters_states_keywords_and_cap` (function, line 44) `def test_executed_works_filters_states_keywords_and_cap()`
  - `test_compact_hits_keep_attribution_and_bound_output` (function, line 61) `def test_compact_hits_keep_attribution_and_bound_output()`
  - `__init__` (method, line 13) `def __init__(self)`
  - `trace` (method, line 16) `def trace(self, intent_id, query, step_id, limit)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)


Next: [KB_tests_p28.md](Agent-KB_tests_p28)
