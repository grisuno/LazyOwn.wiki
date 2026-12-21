# Subsystem: tests (page 28 of 39)
Previous: [KB_tests_p27.md](Agent-KB_tests_p27)

## tests/test_loop_triage_model.py
- Doc: Advisory duplicate-finding triage contract.
- Layer: testing
- Language: py
- Symbols:
  - `_Pool` (class, line 10) `class _Pool`
  - `_node` (function, line 21) `def _node(node_id, text)`
  - `_enable` (function, line 27) `def _enable(monkeypatch, enabled, threshold)`
  - `test_disabled_returns_no_opinion` (function, line 34) `def test_disabled_returns_no_opinion(monkeypatch)`
  - `test_confident_duplicate_names_existing_id` (function, line 40) `def test_confident_duplicate_names_existing_id(monkeypatch)`
  - `test_low_confidence_or_unknown_id_is_not_a_duplicate` (function, line 46) `def test_low_confidence_or_unknown_id_is_not_a_duplicate(monkeypatch)`
  - `test_malformed_reply_falls_back_to_no_opinion` (function, line 52) `def test_malformed_reply_falls_back_to_no_opinion(monkeypatch)`
  - `__init__` (method, line 11) `def __init__(self, duplicate_id, confidence)`
  - `members` (method, line 14) `def members(self)`
  - `complete` (method, line 17) `def complete(self)`
  - `_Bad` (class, line 55) `class _Bad`
  - `members` (method, line 56) `def members(self)`
  - `complete` (method, line 59) `def complete(self)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_loop_trigger_watermarks.py
- Doc: Trigger watermark and merge policy tests.
- Layer: testing
- Language: py
- Symbols:
  - `test_hint_fingerprint_is_stable_and_version_sensitive` (function, line 8) `def test_hint_fingerprint_is_stable_and_version_sensitive()`
  - `test_prune_hint_fingerprints_drops_stale_and_bad_rows` (function, line 16) `def test_prune_hint_fingerprints_drops_stale_and_bad_rows()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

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
  - `test_run_hits_skips_triggers_without_agent` (function, line 129) `def test_run_hits_skips_triggers_without_agent(agent_env)`
  - `test_dispatch_hits_runs_inline_under_fake_thread` (function, line 141) `def test_dispatch_hits_runs_inline_under_fake_thread(agent_env, monkeypatch)`
  - `__init__` (method, line 33) `def __init__(self, reply)`
  - `complete` (method, line 37) `def complete(self, prompt, max_tokens, task_id)`
  - `_InlineThread` (class, line 146) `class _InlineThread`
  - `__init__` (method, line 147) `def __init__(self, target, daemon, name)`
  - `start` (method, line 150) `def start(self)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triggered_agent.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py)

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
  - `test_relay_capture_script_resolves_to_a_root_capability` (function, line 72) `def test_relay_capture_script_resolves_to_a_root_capability()`
  - `test_bridge_unknown_id_fails_open` (function, line 82) `def test_bridge_unknown_id_fails_open()`
  - `test_worker_downgrade_depends_on_sudo_availability` (function, line 88) `def test_worker_downgrade_depends_on_sudo_availability(monkeypatch)`
  - `test_guard_step_wires_the_capability_downgrade` (function, line 104) `def test_guard_step_wires_the_capability_downgrade()`
  - `test_prompts_no_longer_hard_prefer_lazynmap` (function, line 110) `def test_prompts_no_longer_hard_prefer_lazynmap()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_capabilities.py)

## tests/test_loop_vocabulary_reexports.py
- Doc: Backward-compatible vocabulary re-exports from modules.lazy_loop.
- Layer: testing
- Language: py
- Symbols:
  - `test_lazy_loop_reexports_every_vocabulary_name` (function, line 9) `def test_lazy_loop_reexports_every_vocabulary_name()`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_worker_context.py
- Doc: BDD for the worker-specific context view.
- Layer: testing
- Language: py
- Symbols:
  - `_engine` (function, line 14) `def _engine(tmp_path, monkeypatch)`
  - `test_worker_view_drops_coverage_and_untested` (function, line 29) `def test_worker_view_drops_coverage_and_untested(tmp_path, monkeypatch)`
  - `test_worker_view_keeps_goals_and_findings` (function, line 47) `def test_worker_view_keeps_goals_and_findings(tmp_path, monkeypatch)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_worker_terminal.py
- Doc: Terminal state contract for the worker lane.
- Layer: testing
- Language: py
- Symbols:
  - `test_budget_end_marks_exhausted_not_failed` (function, line 8) `def test_budget_end_marks_exhausted_not_failed()`
  - `test_model_failure_marks_blocked` (function, line 13) `def test_model_failure_marks_blocked()`
  - `test_settlement_keeps_write_tools_for_the_flush` (function, line 17) `def test_settlement_keeps_write_tools_for_the_flush()`
  - `test_worker_settlement_prompt_matches_family` (function, line 25) `def test_worker_settlement_prompt_matches_family()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_worker_writeback.py
- Doc: Write-back contract: one fact per intent, no UI noise.
- Layer: testing
- Language: py
- Symbols:
  - `test_one_fact_per_intent_is_the_default` (function, line 8) `def test_one_fact_per_intent_is_the_default()`
  - `test_explored_without_writes_is_not_persisted` (function, line 15) `def test_explored_without_writes_is_not_persisted()`
  - `test_assets_and_findings_are_separate_counters` (function, line 19) `def test_assets_and_findings_are_separate_counters()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_loop_wrapup_families.py
- Doc: Tests for settlement families and tool policy.
- Layer: testing
- Language: py
- Symbols:
  - `test_per_run_worker_disables_execution_tools` (function, line 8) `def test_per_run_worker_disables_execution_tools()`
  - `test_task_timeout_planner_disables_new_intents` (function, line 15) `def test_task_timeout_planner_disables_new_intents()`
  - `test_unknown_family_defaults_to_per_run` (function, line 21) `def test_unknown_family_defaults_to_per_run()`
  - `test_settlement_turns_is_bounded` (function, line 26) `def test_settlement_turns_is_bounded()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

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
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/__init__.py)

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
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/__init__.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/masquerade.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## tests/test_masquerade_proxy.py
- Doc: Tests for the machine-wide masquerade proxy.
- Layer: testing
- Language: py
- Symbols:
  - `_free_port` (function, line 27) `def _free_port()`
  - `_EchoBackend` (class, line 37) `class _EchoBackend(Thread)`
  - `AllowedPeersSpec` (class, line 86) `class AllowedPeersSpec(TestCase)`
  - `MasqueradeProxySpec` (class, line 115) `class MasqueradeProxySpec(TestCase)`
  - `TlsHandshakeSpec` (class, line 198) `class TlsHandshakeSpec(TestCase)`
  - `DeceptionWiringSpec` (class, line 303) `class DeceptionWiringSpec(TestCase)`
  - `__init__` (method, line 38) `def __init__(self)`
  - `run` (method, line 45) `def run(self)`
  - `stop` (method, line 78) `def stop(self)`
  - `test_loopback_and_lhost_always_allowed` (method, line 87) `def test_loopback_and_lhost_always_allowed(self)`
  - `test_configured_entries_and_malformed_dropped` (method, line 92) `def test_configured_entries_and_malformed_dropped(self)`
  - `test_ipv4_mapped_ipv6_normalizes` (method, line 98) `def test_ipv4_mapped_ipv6_normalizes(self)`
  - `test_cidr_allowlist_matches` (method, line 106) `def test_cidr_allowlist_matches(self)`
  - `setUp` (method, line 116) `def setUp(self)`
  - `tearDown` (method, line 120) `def tearDown(self)`
  - `_start` (method, line 123) `def _start(self, ports, backends, timeout)`
  - `test_http_probe_gets_fake_stack_response` (method, line 137) `def test_http_probe_gets_fake_stack_response(self)`
  - `test_non_http_probe_gets_nothing` (method, line 151) `def test_non_http_probe_gets_nothing(self)`
  - `test_operator_splices_to_backend` (method, line 163) `def test_operator_splices_to_backend(self)`
  - `test_stop_closes_listeners` (method, line 181) `def test_stop_closes_listeners(self)`
  - `test_disabled_config_reports_inactive` (method, line 193) `def test_disabled_config_reports_inactive(self)`
  - `setUp` (method, line 199) `def setUp(self)`
  - `tearDown` (method, line 211) `def tearDown(self)`
  - `_generate_ephemeral_cert` (method, line 217) `def _generate_ephemeral_cert(self)`
  - `_start_tls` (method, line 249) `def _start_tls(self, port)`
  - `test_tls_port_handshakes_and_serves_fake_stack` (method, line 266) `def test_tls_port_handshakes_and_serves_fake_stack(self)`
  - `test_negotiated_cipher_matches_the_fake_stack` (method, line 288) `def test_negotiated_cipher_matches_the_fake_stack(self)`
  - `setUp` (method, line 304) `def setUp(self)`
  - `tearDown` (method, line 316) `def tearDown(self)`
  - `_start` (method, line 323) `def _start(self, ports)`
  - `_read_rows` (method, line 333) `def _read_rows(self, name)`
  - `_wait_rows` (method, line 351) `def _wait_rows(self, name, predicate, timeout)`
  - `_alerts` (method, line 374) `def _alerts(self)`
  - `_hits` (method, line 377) `def _hits(self)`
  - `test_decoy_api_hit_alerts_and_logs` (method, line 380) `def test_decoy_api_hit_alerts_and_logs(self)`
  - `test_maze_crawl_alerts` (method, line 398) `def test_maze_crawl_alerts(self)`
  - `test_plain_404_hit_alerts_as_decoy` (method, line 411) `def test_plain_404_hit_alerts_as_decoy(self)`
  - `test_garbage_probe_alerts_and_logs` (method, line 421) `def test_garbage_probe_alerts_and_logs(self)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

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
- Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py), [`skills/mcp_tools/auto_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/auto_loop.py)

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
  - `test_is_likely_credential_classifies` (function, line 75) `def test_is_likely_credential_classifies(value, expect_real, expect_reason)`
  - `test_is_likely_credential_handles_non_string` (function, line 85) `def test_is_likely_credential_handles_non_string()`
  - `test_parse_task_value_complete` (function, line 93) `def test_parse_task_value_complete()`
  - `test_parse_task_value_truncated` (function, line 104) `def test_parse_task_value_truncated()`
  - `test_parse_task_value_no_payload` (function, line 111) `def test_parse_task_value_no_payload()`
  - `test_audit_tasks_drops_timestamps_and_urls` (function, line 118) `def test_audit_tasks_drops_timestamps_and_urls()`
  - `test_audit_tasks_respects_min_confidence` (function, line 142) `def test_audit_tasks_respects_min_confidence()`
  - `test_evidence_freshness_missing` (function, line 155) `def test_evidence_freshness_missing(tmp_path)`
  - `test_evidence_freshness_fresh` (function, line 161) `def test_evidence_freshness_fresh(tmp_path)`
  - `test_evidence_freshness_stale` (function, line 171) `def test_evidence_freshness_stale(tmp_path)`
  - `_seed_sessions` (function, line 183) `def _seed_sessions(tmp_path)`
  - `test_build_target_context_filters_by_port` (function, line 196) `def test_build_target_context_filters_by_port(tmp_path)`
  - `test_build_target_context_no_port_returns_all` (function, line 219) `def test_build_target_context_no_port_returns_all(tmp_path)`
  - `test_evidence_grep_finds_in_loot_scope` (function, line 228) `def test_evidence_grep_finds_in_loot_scope(tmp_path)`
  - `test_evidence_grep_invalid_regex` (function, line 238) `def test_evidence_grep_invalid_regex(tmp_path)`
  - `test_evidence_grep_truncates` (function, line 245) `def test_evidence_grep_truncates(tmp_path)`
  - `test_preflight_detects_duplicate` (function, line 257) `def test_preflight_detects_duplicate(tmp_path)`
  - `test_preflight_flags_missing_payload_keys` (function, line 271) `def test_preflight_flags_missing_payload_keys(tmp_path)`
  - `test_preflight_os_mismatch` (function, line 282) `def test_preflight_os_mismatch(tmp_path)`
  - `test_jobstore_runs_command_and_reports_done` (function, line 298) `def test_jobstore_runs_command_and_reports_done()`
  - `test_jobstore_captures_failure` (function, line 318) `def test_jobstore_captures_failure()`
  - `test_jobstore_unknown_id` (function, line 336) `def test_jobstore_unknown_id()`
  - `test_jobstore_list_orders_newest_first` (function, line 341) `def test_jobstore_list_orders_newest_first()`
  - `test_diff_first_run_reports_first_run` (function, line 354) `def test_diff_first_run_reports_first_run(tmp_path)`
  - `test_diff_picks_up_changes` (function, line 361) `def test_diff_picks_up_changes(tmp_path)`
  - `test_confirmation_required_for_destructive_command` (function, line 381) `def test_confirmation_required_for_destructive_command()`
  - `test_confirmation_skipped_for_benign` (function, line 386) `def test_confirmation_skipped_for_benign()`
  - `test_confirmation_required_for_destructive_tools` (function, line 390) `def test_confirmation_required_for_destructive_tools()`
  - `_fresh_mcp_module` (function, line 398) `def _fresh_mcp_module(tmp_path)`
  - `test_handler_target_context_via_helper` (function, line 415) `def test_handler_target_context_via_helper(tmp_path)`
  - `test_handler_tasks_cleanup_dry_run` (function, line 422) `def test_handler_tasks_cleanup_dry_run(tmp_path)`
  - `test_evidence_grep_handler_ignores_binaries` (function, line 437) `def test_evidence_grep_handler_ignores_binaries(tmp_path)`
  - `test_run_command_scope_violation_blocks_execution` (function, line 446) `def test_run_command_scope_violation_blocks_execution()`
  - `test_run_command_empty_success_is_not_retried_locally` (function, line 459) `def test_run_command_empty_success_is_not_retried_locally(monkeypatch)`
  - `runner` (function, line 301) `def runner(cmd, timeout)`
  - `runner` (function, line 321) `def runner(cmd, timeout)`
  - `FakeCtx` (class, line 464) `class FakeCtx`
  - `runner` (function, line 484) `def runner()`
  - `_Done` (class, line 490) `class _Done`
  - `_FakeLoop` (class, line 499) `class _FakeLoop`
  - `load_payload` (method, line 465) `def load_payload(self)`
  - `c2_request` (method, line 468) `def c2_request(self, path, method, body)`
  - `run_command` (method, line 472) `def run_command(self, cmd, to)`
  - `text` (method, line 476) `def text(self, tool, content)`
  - `get_policy` (method, line 479) `def get_policy(self)`
  - `__init__` (method, line 491) `def __init__(self, value)`
  - `__await__` (method, line 494) `def __await__(self)`
  - `run_in_executor` (method, line 500) `def run_in_executor(self, _pool, fn)`
- Depends on: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_helpers.py)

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
- Depends on: [`skills/mcp_lazy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_lazy.py)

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

## tests/test_mcp_recommender_embed.py
- Doc: Contract tests for the MCP sitrep recommender embedding.
- Layer: testing
- Language: py
- Symbols:
  - `_load_mcp_module` (function, line 15) `def _load_mcp_module()`
  - `test_maps_recommender_fields` (function, line 25) `def test_maps_recommender_fields(monkeypatch)`
  - `test_never_forwards_positional_arguments` (function, line 44) `def test_never_forwards_positional_arguments(monkeypatch)`
  - `test_returns_error_entry_on_failure` (function, line 59) `def test_returns_error_entry_on_failure(monkeypatch)`
  - `test_reports_unavailable_recommender` (function, line 71) `def test_reports_unavailable_recommender(monkeypatch)`
  - `test_limits_suggestions` (function, line 81) `def test_limits_suggestions(monkeypatch)`
  - `fake_recommend` (function, line 48) `def fake_recommend()`
  - `explode` (function, line 62) `def explode()`

## tests/test_mcp_tools_registry.py
- Doc: Contract for the one-file-per-tool MCP registry (``skills/mcp_tools``).
- Layer: testing
- Language: py
- Symbols:
  - `_registry_names` (function, line 26) `def _registry_names()`
  - `_legacy_schema_names` (function, line 30) `def _legacy_schema_names()`
  - `_legacy_handler_names` (function, line 41) `def _legacy_handler_names()`
  - `TestRegistryDiscovery` (class, line 58) `class TestRegistryDiscovery`
  - `TestSingleOwnership` (class, line 90) `class TestSingleOwnership`
  - `TestImportPurity` (class, line 100) `class TestImportPurity`
  - `test_reference_tool_discovered` (method, line 59) `def test_reference_tool_discovered(self)`
  - `test_register_handlers_populates_table` (method, line 62) `def test_register_handlers_populates_table(self)`
  - `test_no_duplicate_schema` (method, line 91) `def test_no_duplicate_schema(self)`
  - `test_no_duplicate_handler` (method, line 95) `def test_no_duplicate_handler(self)`
  - `test_tool_modules_do_not_import_runtime` (method, line 101) `def test_tool_modules_do_not_import_runtime(self)`
- Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)


Next: [KB_tests_p29.md](Agent-KB_tests_p29)
