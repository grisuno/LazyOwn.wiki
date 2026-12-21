# Subsystem: tests (page 38 of 39)
Previous: [KB_tests_p37.md](Agent-KB_tests_p37)

## tests/test_token_gate.py
- Doc: Contract tests for the C2 session-token gate (estorides parity).
- Layer: testing
- Language: py
- Symbols:
  - `GateLifecycle` (class, line 23) `class GateLifecycle(TestCase)`
  - `Extraction` (class, line 71) `class Extraction(TestCase)`
  - `InstalledGate` (class, line 115) `class InstalledGate(TestCase)`
  - `McpTokenCache` (class, line 174) `class McpTokenCache(TestCase)`
  - `test_rotate_mints_hex_token` (method, line 26) `def test_rotate_mints_hex_token(self)`
  - `test_check_constant_time_accepts_only_active` (method, line 35) `def test_check_constant_time_accepts_only_active(self)`
  - `test_expiry_after_ttl` (method, line 44) `def test_expiry_after_ttl(self)`
  - `test_expires_at_epoch_positive_window` (method, line 52) `def test_expires_at_epoch_positive_window(self)`
  - `test_disabled_gate_never_authenticates` (method, line 57) `def test_disabled_gate_never_authenticates(self)`
  - `test_cookie_kwargs_secure_and_ttl` (method, line 62) `def test_cookie_kwargs_secure_and_ttl(self)`
  - `setUp` (method, line 74) `def setUp(self)`
  - `_extract` (method, line 77) `def _extract(self, path)`
  - `test_bearer_header_wins` (method, line 81) `def test_bearer_header_wins(self)`
  - `test_alt_header` (method, line 88) `def test_alt_header(self)`
  - `test_cookie` (method, line 92) `def test_cookie(self)`
  - `test_query_param_get_only` (method, line 96) `def test_query_param_get_only(self)`
  - `test_query_param_rejected_without_sse` (method, line 100) `def test_query_param_rejected_without_sse(self)`
  - `test_query_param_rejected_on_post` (method, line 103) `def test_query_param_rejected_on_post(self)`
  - `test_missing_token_is_none` (method, line 111) `def test_missing_token_is_none(self)`
  - `setUp` (method, line 118) `def setUp(self)`
  - `_client` (method, line 139) `def _client(self)`
  - `test_blocked_without_token` (method, line 142) `def test_blocked_without_token(self)`
  - `test_allowed_with_bearer` (method, line 147) `def test_allowed_with_bearer(self)`
  - `test_allowed_with_alt_header` (method, line 151) `def test_allowed_with_alt_header(self)`
  - `test_allowed_with_cookie` (method, line 155) `def test_allowed_with_cookie(self)`
  - `test_wrong_token_blocked` (method, line 161) `def test_wrong_token_blocked(self)`
  - `test_exempt_endpoint_open` (method, line 165) `def test_exempt_endpoint_open(self)`
  - `test_install_requires_enabled_gate` (method, line 169) `def test_install_requires_enabled_gate(self)`
  - `setUp` (method, line 177) `def setUp(self)`
  - `tearDown` (method, line 182) `def tearDown(self)`
  - `test_store_and_load_roundtrip` (method, line 185) `def test_store_and_load_roundtrip(self)`
  - `test_expired_token_ignored` (method, line 196) `def test_expired_token_ignored(self)`
  - `test_env_token_wins` (method, line 205) `def test_env_token_wins(self)`
  - `api_data` (function, line 125) `def api_data()`
  - `login` (function, line 129) `def login()`
  - `request_path_exempt` (function, line 134) `def request_path_exempt(_app)`
- Depends on: [`lazyc2/security/token_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/token_gate.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py)

## tests/test_tool_runtime.py
- Doc: Contracts of the unified tool runtime shared by every model transport.
- Layer: testing
- Language: py
- Symbols:
  - `_echo` (function, line 24) `def _echo(text)`
  - `_add` (function, line 29) `def _add(limit, query)`
  - `_boom` (function, line 34) `def _boom()`
  - `_never` (function, line 39) `def _never()`
  - `TestRegistry` (class, line 54) `class TestRegistry`
  - `TestModelPolicy` (class, line 91) `class TestModelPolicy`
  - `TestSnapshot` (class, line 118) `class TestSnapshot`
  - `TestExecutionBoundary` (class, line 162) `class TestExecutionBoundary`
  - `TestCallNormalization` (class, line 298) `class TestCallNormalization`
  - `TestTextParser` (class, line 340) `class TestTextParser`
  - `TestAgentToolAdapter` (class, line 353) `class TestAgentToolAdapter`
  - `TestBridgeTransport` (class, line 381) `class TestBridgeTransport`
  - `test_latest_registration_wins` (method, line 57) `def test_latest_registration_wins(self)`
  - `test_update_preserves_name_and_rejects_rename` (method, line 64) `def test_update_preserves_name_and_rejects_rename(self)`
  - `test_remove_and_missing_update` (method, line 71) `def test_remove_and_missing_update(self)`
  - `test_case_insensitive_lookup` (method, line 78) `def test_case_insensitive_lookup(self)`
  - `test_invalid_name_rejected` (method, line 82) `def test_invalid_name_rejected(self)`
  - `test_from_mapping_uses_docstrings` (method, line 86) `def test_from_mapping_uses_docstrings(self)`
  - `test_native_capability_selects_transport` (method, line 94) `def test_native_capability_selects_transport(self)`
  - `test_websearch_hidden_when_unavailable` (method, line 98) `def test_websearch_hidden_when_unavailable(self)`
  - `test_websearch_visible_when_available` (method, line 103) `def test_websearch_visible_when_available(self)`
  - `test_code_mode_hides_redundant_command_tool` (method, line 107) `def test_code_mode_hides_redundant_command_tool(self)`
  - `test_disabled_capability_hides_named_tools` (method, line 113) `def test_disabled_capability_hides_named_tools(self)`
  - `test_later_registration_does_not_leak_into_snapshot` (method, line 121) `def test_later_registration_does_not_leak_into_snapshot(self)`
  - `test_disabled_tool_not_advertised_and_not_executable` (method, line 128) `def test_disabled_tool_not_advertised_and_not_executable(self)`
  - `test_code_mode_hidden_tool_stays_executable` (method, line 137) `def test_code_mode_hidden_tool_stays_executable(self)`
  - `test_direct_tool_survives_code_mode_hiding` (method, line 145) `def test_direct_tool_survives_code_mode_hiding(self)`
  - `test_openai_definitions_shape` (method, line 151) `def test_openai_definitions_shape(self)`
  - `test_prompt_catalogue_lists_advertised_tools` (method, line 157) `def test_prompt_catalogue_lists_advertised_tools(self)`
  - `test_unknown_tool_lists_available` (method, line 165) `def test_unknown_tool_lists_available(self)`
  - `test_missing_required_argument_is_model_facing` (method, line 171) `def test_missing_required_argument_is_model_facing(self)`
  - `test_required_with_executor_default_is_not_rejected` (method, line 179) `def test_required_with_executor_default_is_not_rejected(self)`
  - `test_invalid_json_raw_arguments_ask_for_retry` (method, line 190) `def test_invalid_json_raw_arguments_ask_for_retry(self)`
  - `test_raw_arguments_are_decoded` (method, line 196) `def test_raw_arguments_are_decoded(self)`
  - `test_string_integer_is_coerced` (method, line 202) `def test_string_integer_is_coerced(self)`
  - `test_uncoercible_type_is_rejected` (method, line 206) `def test_uncoercible_type_is_rejected(self)`
  - `test_sequence_is_not_stringified_for_string_parameter` (method, line 211) `def test_sequence_is_not_stringified_for_string_parameter(self)`
  - `test_mapping_is_not_stringified_for_string_parameter` (method, line 218) `def test_mapping_is_not_stringified_for_string_parameter(self)`
  - `test_required_null_is_rejected` (method, line 225) `def test_required_null_is_rejected(self)`
  - `test_required_empty_string_is_rejected` (method, line 236) `def test_required_empty_string_is_rejected(self)`
  - `test_unknown_argument_is_model_facing` (method, line 247) `def test_unknown_argument_is_model_facing(self)`
  - `test_kwargs_executor_accepts_extra_arguments` (method, line 254) `def test_kwargs_executor_accepts_extra_arguments(self)`
  - `test_strict_schema_closes_additional_properties` (method, line 262) `def test_strict_schema_closes_additional_properties(self)`
  - `test_kwargs_schema_leaves_additional_properties_open` (method, line 265) `def test_kwargs_schema_leaves_additional_properties_open(self)`
  - `test_defaults_are_injected` (method, line 269) `def test_defaults_are_injected(self)`
  - `test_executor_exception_becomes_content` (method, line 273) `def test_executor_exception_becomes_content(self)`
  - `test_output_is_bounded_with_count` (method, line 279) `def test_output_is_bounded_with_count(self)`
  - `test_mapping_result_normalizes_to_json` (method, line 287) `def test_mapping_result_normalizes_to_json(self)`
  - `test_settle_content_without_bound` (method, line 292) `def test_settle_content_without_bound(self)`
  - `test_from_openai_object` (method, line 301) `def test_from_openai_object(self)`
  - `test_from_openai_mapping` (method, line 312) `def test_from_openai_mapping(self)`
  - `test_from_openai_null_arguments_mean_empty` (method, line 316) `def test_from_openai_null_arguments_mean_empty(self)`
  - `test_from_text` (method, line 322) `def test_from_text(self)`
  - `test_from_text_rejects_nameless` (method, line 328) `def test_from_text_rejects_nameless(self)`
  - `test_transport_parity` (method, line 331) `def test_transport_parity(self)`
  - `test_shapes` (method, line 343) `def test_shapes(self)`
  - `test_allowlist` (method, line 349) `def test_allowlist(self)`
  - `test_definition_and_execution` (method, line 356) `def test_definition_and_execution(self)`
  - `test_execution_error_is_content` (method, line 363) `def test_execution_error_is_content(self)`
  - `test_runner_snapshot_is_per_request` (method, line 369) `def test_runner_snapshot_is_per_request(self)`
  - `_bridge` (method, line 385) `def _bridge(backend)`
  - `test_groq_policy_is_native_and_ollama_is_text` (method, line 395) `def test_groq_policy_is_native_and_ollama_is_text(self)`
  - `test_call_tool_uses_boundary` (method, line 399) `def test_call_tool_uses_boundary(self)`
- Depends on: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_runner.py), [`modules/tool_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tool_runtime.py), [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_llm.py)

## tests/test_toolchain_pins.py
- Doc: Contract: one ruff/mypy version across every tooling surface.
- Layer: testing
- Language: py
- Symbols:
  - `_dev_pin` (function, line 18) `def _dev_pin(package)`
  - `test_ci_yml_does_not_hardcode_ruff` (function, line 25) `def test_ci_yml_does_not_hardcode_ruff()`
  - `test_pre_commit_ruff_rev_matches_dev_pin` (function, line 32) `def test_pre_commit_ruff_rev_matches_dev_pin()`
  - `test_pre_commit_mypy_rev_matches_dev_pin` (function, line 41) `def test_pre_commit_mypy_rev_matches_dev_pin()`
  - `test_lint_workflow_installs_dev_requirements` (function, line 50) `def test_lint_workflow_installs_dev_requirements()`

## tests/test_traffic_blob_store.py
- Doc: Tests for content-addressed traffic blobs.
- Layer: testing
- Language: py
- Symbols:
  - `test_small_body_stays_inline` (function, line 13) `def test_small_body_stays_inline(tmp_path)`
  - `test_large_body_spills_and_round_trips` (function, line 22) `def test_large_body_spills_and_round_trips(tmp_path)`
  - `test_tampered_body_fails_closed` (function, line 31) `def test_tampered_body_fails_closed(tmp_path)`
  - `test_preview_is_bounded` (function, line 40) `def test_preview_is_bounded(tmp_path)`
  - `test_delete_spilled_body` (function, line 46) `def test_delete_spilled_body(tmp_path)`
  - `_age_exchange` (function, line 54) `def _age_exchange(recorder, exchange_id, ts)`
  - `test_gc_keeps_blob_shared_by_remaining_exchange` (function, line 59) `def test_gc_keeps_blob_shared_by_remaining_exchange(tmp_path)`
  - `test_gc_removes_blob_once_last_reference_is_gone` (function, line 78) `def test_gc_removes_blob_once_last_reference_is_gone(tmp_path)`
- Depends on: [`modules/traffic/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic/__init__.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)

## tests/test_traffic_gc.py
- Doc: Evidence GC bb22s referenced and cc33ly written snapshots.
- Layer: testing
- Language: py
- Symbols:
  - `_age` (function, line 11) `def _age(path, seconds)`
  - `test_gc_removes_unreferenced_old_snapshot` (function, line 16) `def test_gc_removes_unreferenced_old_snapshot(tmp_path)`
  - `test_gc_never_removes_cc33_snapshot` (function, line 27) `def test_gc_never_removes_cc33_snapshot(tmp_path)`
- Depends on: [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evidence_store.py)

## tests/test_traffic_har.py
- Doc: HAR export contract for recorded proxy traffic.
- Layer: testing
- Language: py
- Symbols:
  - `_recorder` (function, line 11) `def _recorder(tmp_path)`
  - `test_build_har_entries_and_query_string` (function, line 36) `def test_build_har_entries_and_query_string(tmp_path)`
  - `test_har_redacts_credential_headers_by_default` (function, line 49) `def test_har_redacts_credential_headers_by_default(tmp_path)`
  - `test_har_task_filter_and_request_post_data` (function, line 61) `def test_har_task_filter_and_request_post_data(tmp_path)`
  - `test_export_har_writes_a_private_json_file` (function, line 70) `def test_export_har_writes_a_private_json_file(tmp_path)`
  - `test_har_limit_caps_entries` (function, line 80) `def test_har_limit_caps_entries(tmp_path)`
- Depends on: [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)

## tests/test_transcript_import.py
- Layer: testing
- Language: py
- Symbols:
  - `_write_transcript` (function, line 6) `def _write_transcript(path, rows)`
  - `_write_map` (function, line 10) `def _write_map(path, mapping)`
  - `test_to_loop_rows_maps_and_skips` (function, line 15) `def test_to_loop_rows_maps_and_skips()`
  - `test_import_transcript_writes_disabled_chain` (function, line 30) `def test_import_transcript_writes_disabled_chain(tmp_path)`
  - `test_import_transcript_without_steps` (function, line 47) `def test_import_transcript_without_steps(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_triage_scheduler.py
- Doc: Difficulty-triage scheduler BDD contract.
- Layer: testing
- Language: py
- Symbols:
  - `test_estimate_difficulty_wide_surface_is_easier` (function, line 13) `def test_estimate_difficulty_wide_surface_is_easier()`
  - `test_estimate_difficulty_unknown_target_is_neutral` (function, line 20) `def test_estimate_difficulty_unknown_target_is_neutral()`
  - `test_estimate_difficulty_rich_target_drains_before_unknown` (function, line 26) `def test_estimate_difficulty_rich_target_drains_before_unknown()`
  - `test_estimate_difficulty_accepts_counts_or_collections` (function, line 33) `def test_estimate_difficulty_accepts_counts_or_collections()`
  - `test_order_is_easy_first` (function, line 40) `def test_order_is_easy_first()`
  - `test_order_breaks_ties_by_progress_then_arrival` (function, line 51) `def test_order_breaks_ties_by_progress_then_arrival()`
  - `test_deadline_salvages_partials_first` (function, line 62) `def test_deadline_salvages_partials_first()`
  - `test_deadline_ignores_partials_below_salvage_threshold` (function, line 72) `def test_deadline_ignores_partials_below_salvage_threshold()`
  - `test_stop_loss_triggers_on_attempts_without_progress` (function, line 83) `def test_stop_loss_triggers_on_attempts_without_progress()`
  - `test_route_splits_hard_and_easy` (function, line 91) `def test_route_splits_hard_and_easy()`
  - `test_pick_next_returns_none_when_empty` (function, line 98) `def test_pick_next_returns_none_when_empty()`
- Depends on: [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triage_scheduler.py)

## tests/test_trigger_policy.py
- Doc: BDD contract tests for the declarative trigger policy.
- Layer: testing
- Language: py
- Symbols:
  - `test_validate_policy_rejects_bad_documents` (function, line 17) `def test_validate_policy_rejects_bad_documents()`
  - `test_seeds_coerce_and_skip_unknown_kinds` (function, line 25) `def test_seeds_coerce_and_skip_unknown_kinds()`
  - `test_yaml_seeds_read_from_orchestrator_document` (function, line 39) `def test_yaml_seeds_read_from_orchestrator_document()`
  - `test_seed_store_is_idempotent` (function, line 47) `def test_seed_store_is_idempotent(tmp_path, monkeypatch)`
  - `test_seed_store_keeps_runtime_triggers` (function, line 64) `def test_seed_store_keeps_runtime_triggers(tmp_path, monkeypatch)`
  - `test_orchestrator_yaml_declares_trigger_seeds` (function, line 79) `def test_orchestrator_yaml_declares_trigger_seeds()`
  - `test_seed_store_drops_unknown_kinds` (function, line 86) `def test_seed_store_drops_unknown_kinds(tmp_path, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py)

## tests/test_trusted_proxy.py
- Doc: TDD tests for the trusted proxy resolver contract.
- Layer: testing
- Language: py
- Symbols:
  - `TestNoProxy` (class, line 22) `class TestNoProxy`
  - `TestTrustedProxy` (class, line 43) `class TestTrustedProxy`
  - `TestIsOperator` (class, line 99) `class TestIsOperator`
  - `test_remote_addr_returned` (method, line 25) `def test_remote_addr_returned(self)`
  - `test_no_header_falls_back_to_remote` (method, line 38) `def test_no_header_falls_back_to_remote(self)`
  - `test_single_proxy_returns_leftmost` (method, line 46) `def test_single_proxy_returns_leftmost(self)`
  - `test_two_proxies_returns_leftmost` (method, line 59) `def test_two_proxies_returns_leftmost(self)`
  - `test_insufficient_chain_falls_back` (method, line 72) `def test_insufficient_chain_falls_back(self)`
  - `test_empty_header_falls_back` (method, line 85) `def test_empty_header_falls_back(self)`
  - `test_match` (method, line 102) `def test_match(self)`
  - `test_no_match` (method, line 109) `def test_no_match(self)`
- Depends on: [`lazyc2/security/trusted_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/trusted_proxy.py)

## tests/test_ttpscope_bridge.py
- Doc: TTPScope bridge contract: validators, fallbacks, addon schema.
- Layer: testing
- Language: py
- Symbols:
  - `test_object_id_validation` (function, line 18) `def test_object_id_validation()`
  - `test_query_and_platform_validation` (function, line 27) `def test_query_and_platform_validation()`
  - `test_unknown_action_rejected` (function, line 40) `def test_unknown_action_rejected()`
  - `test_search_fallback_needs_no_binary` (function, line 48) `def test_search_fallback_needs_no_binary(monkeypatch)`
  - `test_show_fallback_technique` (function, line 56) `def test_show_fallback_technique(monkeypatch)`
  - `test_matrix_fallback_groups` (function, line 65) `def test_matrix_fallback_groups(monkeypatch)`
  - `test_notes_roundtrip_without_binary` (function, line 73) `def test_notes_roundtrip_without_binary(monkeypatch, tmp_path)`
  - `test_chain_needs_no_binary` (function, line 83) `def test_chain_needs_no_binary(monkeypatch)`
  - `test_addon_schema_agent_friendly` (function, line 93) `def test_addon_schema_agent_friendly()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_tui_splash.py
- Doc: Tests for cli.splash — the animated first-run overlay.
- Layer: testing
- Language: py
- Symbols:
  - `_console` (function, line 19) `def _console()`
  - `SplashInstantEffectTests` (class, line 30) `class SplashInstantEffectTests(TestCase)`
  - `SplashTypewriterEffectTests` (class, line 67) `class SplashTypewriterEffectTests(TestCase)`
  - `SplashDispatchTests` (class, line 81) `class SplashDispatchTests(TestCase)`
  - `SplashEdgeCaseTests` (class, line 145) `class SplashEdgeCaseTests(TestCase)`
  - `test_instant_renders_every_line` (method, line 31) `def test_instant_renders_every_line(self)`
  - `test_instant_does_not_block` (method, line 44) `def test_instant_does_not_block(self)`
  - `test_instant_emits_ansi_for_known_tokens` (method, line 56) `def test_instant_emits_ansi_for_known_tokens(self)`
  - `test_typewriter_renders_all_lines_when_total_seconds_high` (method, line 68) `def test_typewriter_renders_all_lines_when_total_seconds_high(self)`
  - `test_render_splash_dispatches_instant_for_zero_seconds` (method, line 82) `def test_render_splash_dispatches_instant_for_zero_seconds(self)`
  - `test_render_splash_dispatches_instant_when_explicit` (method, line 92) `def test_render_splash_dispatches_instant_when_explicit(self)`
  - `test_render_splash_unknown_effect_falls_back_to_instant` (method, line 103) `def test_render_splash_unknown_effect_falls_back_to_instant(self)`
  - `test_render_splash_uses_payload_theme_when_provided` (method, line 114) `def test_render_splash_uses_payload_theme_when_provided(self)`
  - `test_render_splash_clear_after_emits_clear_escape` (method, line 124) `def test_render_splash_clear_after_emits_clear_escape(self)`
  - `test_render_splash_no_clear_when_disabled` (method, line 134) `def test_render_splash_no_clear_when_disabled(self)`
  - `test_empty_lines_is_noop` (method, line 146) `def test_empty_lines_is_noop(self)`
  - `test_lines_with_brackets_render_verbatim` (method, line 156) `def test_lines_with_brackets_render_verbatim(self)`
- Depends on: [`cli/splash.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/splash.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)

## tests/test_tui_style.py
- Doc: Tests for the cli/style semantic token layer.
- Layer: testing
- Language: py
- Symbols:
  - `StyleTokenTests` (class, line 14) `class StyleTokenTests(TestCase)`
  - `test_known_token_returns_theme_attribute` (method, line 15) `def test_known_token_returns_theme_attribute(self)`
  - `test_unknown_token_falls_back_to_white` (method, line 21) `def test_unknown_token_falls_back_to_white(self)`
  - `test_active_tokens_covers_every_key` (method, line 25) `def test_active_tokens_covers_every_key(self)`
  - `test_active_tokens_honours_payload` (method, line 32) `def test_active_tokens_honours_payload(self)`
  - `test_paint_returns_rich_text_with_style` (method, line 39) `def test_paint_returns_rich_text_with_style(self)`
  - `test_render_prompt_emits_segments_separated_by_bar` (method, line 44) `def test_render_prompt_emits_segments_separated_by_bar(self)`
  - `test_render_prompt_empty_is_noop` (method, line 59) `def test_render_prompt_empty_is_noop(self)`
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/__init__.py), [`cli/themes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/themes.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)

## tests/test_tui_theme_command.py
- Doc: Tests for the cli.tui_theme command logic.
- Layer: testing
- Language: py
- Symbols:
  - `RecordingSave` (class, line 11) `class RecordingSave`
  - `_payload` (function, line 21) `def _payload()`
  - `TuiThemeListingTests` (class, line 28) `class TuiThemeListingTests(TestCase)`
  - `TuiThemeSwitchTests` (class, line 46) `class TuiThemeSwitchTests(TestCase)`
  - `TuiThemeCycleTests` (class, line 78) `class TuiThemeCycleTests(TestCase)`
  - `TuiThemeRegistrationConsistencyTests` (class, line 105) `class TuiThemeRegistrationConsistencyTests(TestCase)`
  - `__init__` (method, line 14) `def __init__(self)`
  - `__call__` (method, line 17) `def __call__(self, payload)`
  - `test_empty_args_lists_every_registered_theme` (method, line 29) `def test_empty_args_lists_every_registered_theme(self)`
  - `test_listing_marks_current_theme` (method, line 38) `def test_listing_marks_current_theme(self)`
  - `test_known_name_switches_and_persists` (method, line 47) `def test_known_name_switches_and_persists(self)`
  - `test_unknown_name_does_not_mutate` (method, line 55) `def test_unknown_name_does_not_mutate(self)`
  - `test_case_insensitive_lookup` (method, line 63) `def test_case_insensitive_lookup(self)`
  - `test_reset_returns_to_default` (method, line 70) `def test_reset_returns_to_default(self)`
  - `test_cycle_advances_in_theme_order` (method, line 79) `def test_cycle_advances_in_theme_order(self)`
  - `test_cycle_wraps_around` (method, line 87) `def test_cycle_wraps_around(self)`
  - `test_prev_walks_backwards_and_wraps` (method, line 94) `def test_prev_walks_backwards_and_wraps(self)`
  - `test_theme_order_covers_every_registered_theme` (method, line 106) `def test_theme_order_covers_every_registered_theme(self)`
  - `test_theme_order_has_no_duplicates` (method, line 109) `def test_theme_order_has_no_duplicates(self)`
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/__init__.py), [`cli/themes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/themes.py)

## tests/test_tui_themes.py
- Doc: Tests for the four new themes added on top of the original four.
- Layer: testing
- Language: py
- Symbols:
  - `NewThemeRegistrationTests` (class, line 39) `class NewThemeRegistrationTests(TestCase)`
  - `NewThemeRenderTests` (class, line 86) `class NewThemeRenderTests(TestCase)`
  - `ThemeOrderTests` (class, line 130) `class ThemeOrderTests(TestCase)`
  - `test_every_new_theme_is_registered` (method, line 40) `def test_every_new_theme_is_registered(self)`
  - `test_original_themes_remain_registered` (method, line 45) `def test_original_themes_remain_registered(self)`
  - `test_get_theme_resolves_every_new_name` (method, line 50) `def test_get_theme_resolves_every_new_name(self)`
  - `test_get_theme_uses_case_insensitive_lookup` (method, line 55) `def test_get_theme_uses_case_insensitive_lookup(self)`
  - `test_unknown_name_falls_back_to_default` (method, line 59) `def test_unknown_name_falls_back_to_default(self)`
  - `test_theme_from_payload_picks_each_new_theme` (method, line 64) `def test_theme_from_payload_picks_each_new_theme(self)`
  - `test_new_themes_have_unique_color_palettes` (method, line 72) `def test_new_themes_have_unique_color_palettes(self)`
  - `test_new_themes_have_non_empty_token_values` (method, line 76) `def test_new_themes_have_non_empty_token_values(self)`
  - `test_every_token_renders_with_ansi_escapes` (method, line 95) `def test_every_token_renders_with_ansi_escapes(self)`
  - `test_every_token_renders_with_ansi_escapes_in_256color` (method, line 112) `def test_every_token_renders_with_ansi_escapes_in_256color(self)`
  - `test_order_covers_every_registered_theme_exactly_once` (method, line 131) `def test_order_covers_every_registered_theme_exactly_once(self)`
  - `test_order_is_reexported_by_tui_theme_command` (method, line 135) `def test_order_is_reexported_by_tui_theme_command(self)`
- Depends on: [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/__init__.py), [`cli/themes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/themes.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py)

## tests/test_unified_bridge_delegate.py
- Doc: Contract tests for UnifiedBridge.delegate agent polling.
- Layer: testing
- Language: py
- Symbols:
  - `unified_bridge` (function, line 16) `def unified_bridge(monkeypatch)`
  - `_patch_bridge_api` (function, line 25) `def _patch_bridge_api(monkeypatch, statuses, result)`
  - `test_delegate_polls_until_completion` (function, line 40) `def test_delegate_polls_until_completion(monkeypatch, unified_bridge)`
  - `test_delegate_times_out_when_agent_never_finishes` (function, line 55) `def test_delegate_times_out_when_agent_never_finishes(monkeypatch, unified_bridge)`
  - `test_delegate_reports_agent_failure` (function, line 66) `def test_delegate_reports_agent_failure(monkeypatch, unified_bridge)`
  - `test_delegate_surfaces_missing_agent` (function, line 77) `def test_delegate_surfaces_missing_agent(monkeypatch, unified_bridge)`
  - `test_delegate_wraps_start_errors` (function, line 87) `def test_delegate_wraps_start_errors(monkeypatch, unified_bridge)`
  - `fake_start` (function, line 30) `def fake_start(goal, backend, runner, max_iterations)`
  - `boom` (function, line 90) `def boom()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_unified_dashboard.py
- Doc: Tests for modules/unified_dashboard.py.
- Layer: testing
- Language: py
- Symbols:
  - `TestUnifiedDashboardInit` (class, line 10) `class TestUnifiedDashboardInit`
  - `TestWorldModelCollection` (class, line 21) `class TestWorldModelCollection`
  - `TestDaemonStatus` (class, line 36) `class TestDaemonStatus`
  - `TestUnifiedSnapshot` (class, line 51) `class TestUnifiedSnapshot`
  - `TestRenderUnified` (class, line 74) `class TestRenderUnified`
  - `TestExportJson` (class, line 95) `class TestExportJson`
  - `test_default_init` (method, line 11) `def test_default_init(self, tmp_path)`
  - `test_get_unified_dashboard_singleton` (method, line 15) `def test_get_unified_dashboard_singleton(self, tmp_path)`
  - `test_collect_world_model_exists` (method, line 22) `def test_collect_world_model_exists(self, tmp_path)`
  - `test_collect_world_model_missing` (method, line 30) `def test_collect_world_model_missing(self, tmp_path)`
  - `test_collect_daemon_status_exists` (method, line 37) `def test_collect_daemon_status_exists(self, tmp_path)`
  - `test_collect_daemon_status_missing` (method, line 45) `def test_collect_daemon_status_missing(self, tmp_path)`
  - `test_snapshot_keys` (method, line 52) `def test_snapshot_keys(self, tmp_path)`
  - `test_snapshot_timestamp` (method, line 67) `def test_snapshot_timestamp(self, tmp_path)`
  - `test_render_contains_header` (method, line 75) `def test_render_contains_header(self, tmp_path)`
  - `test_render_contains_sections` (method, line 80) `def test_render_contains_sections(self, tmp_path)`
  - `test_render_contains_timestamp` (method, line 89) `def test_render_contains_timestamp(self, tmp_path)`
  - `test_export_json` (method, line 96) `def test_export_json(self, tmp_path)`
- Depends on: [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_dashboard.py)

## tests/test_utils_barrel_deprecation.py
- Doc: Deprecation gate for the ``utils`` stdlib barrel.
- Layer: testing
- Language: py
- Symbols:
  - `_scan_barrel_imports` (function, line 117) `def _scan_barrel_imports()`
  - `test_no_new_barrel_imports` (function, line 144) `def test_no_new_barrel_imports()`
  - `test_baseline_has_no_stale_entries` (function, line 159) `def test_baseline_has_no_stale_entries()`
  - `test_utils_barrel_baseline_matches_scan` (function, line 167) `def test_utils_barrel_baseline_matches_scan()`
  - `test_datetime_binding_matches_usage` (function, line 175) `def test_datetime_binding_matches_usage()`

## tests/test_utils_import_silent.py
- Doc: utils as a library: importing it must never parse the importer's argv.
- Layer: testing
- Language: py
- Symbols:
  - `test_import_with_foreign_argv_is_silent` (function, line 12) `def test_import_with_foreign_argv_is_silent()`
  - `test_lazy_import_chains_stay_silent` (function, line 34) `def test_lazy_import_chains_stay_silent()`

## tests/test_utils_symbol_freeze.py
- Doc: Symbol freeze gate for the ``utils`` barrel surface.
- Layer: testing
- Language: py
- Symbols:
  - `_live_surface` (function, line 21) `def _live_surface()`
  - `_baseline` (function, line 28) `def _baseline()`
  - `test_no_new_utils_symbols` (function, line 34) `def test_no_new_utils_symbols()`
  - `test_utils_baseline_has_no_stale_symbols` (function, line 41) `def test_utils_baseline_has_no_stale_symbols()`
  - `test_pipeline_symbols_not_reexported` (function, line 69) `def test_pipeline_symbols_not_reexported()`

## tests/test_verb_catalog.py
- Doc: BDD contract tests for the operator verb catalog.
- Layer: testing
- Language: py
- Symbols:
  - `sandbox` (function, line 19) `def sandbox(tmp_path)`
  - `test_sync_generates_catalog_with_builtins_on_and_new_off` (function, line 32) `def test_sync_generates_catalog_with_builtins_on_and_new_off(sandbox)`
  - `test_sync_preserves_operator_choices` (function, line 41) `def test_sync_preserves_operator_choices(sandbox)`
  - `test_sync_prunes_stale_commands` (function, line 51) `def test_sync_prunes_stale_commands(sandbox)`
  - `test_load_returns_empty_on_missing_invalid_or_oversize` (function, line 64) `def test_load_returns_empty_on_missing_invalid_or_oversize(sandbox, tmp_path)`
  - `test_set_enabled_unknown_command_raises` (function, line 73) `def test_set_enabled_unknown_command_raises(sandbox)`
  - `test_set_enabled_persists_atomically` (function, line 79) `def test_set_enabled_persists_atomically(sandbox)`
  - `test_validate_catalog_rejects_bad_documents` (function, line 88) `def test_validate_catalog_rejects_bad_documents(sandbox)`
  - `test_effective_verbs_include_catalog_entries` (function, line 97) `def test_effective_verbs_include_catalog_entries(sandbox, monkeypatch)`
  - `test_loop_refuses_disabled_cli_verb_and_allows_enabled` (function, line 111) `def test_loop_refuses_disabled_cli_verb_and_allows_enabled(sandbox, monkeypatch)`
  - `test_stats_reports_on_off_counts` (function, line 133) `def test_stats_reports_on_off_counts(sandbox)`
  - `test_search_filters_catalog` (function, line 141) `def test_search_filters_catalog(sandbox)`
  - `_addon_sandbox` (function, line 150) `def _addon_sandbox(tmp_path, enabled)`
  - `test_sync_indexes_enabled_lazyaddons_disabled_by_default` (function, line 169) `def test_sync_indexes_enabled_lazyaddons_disabled_by_default(tmp_path)`
  - `test_sync_prunes_renamed_or_disabled_addons` (function, line 187) `def test_sync_prunes_renamed_or_disabled_addons(tmp_path)`
  - `test_operator_can_turn_addon_verb_on` (function, line 202) `def test_operator_can_turn_addon_verb_on(tmp_path)`
  - `test_steps_for_addon_verb_runs_lazy_addon` (function, line 215) `def test_steps_for_addon_verb_runs_lazy_addon(tmp_path, monkeypatch)`
  - `test_entries_default_phases_is_single_phase` (function, line 237) `def test_entries_default_phases_is_single_phase(sandbox)`
  - `test_entries_multi_phase_list_is_honoured` (function, line 249) `def test_entries_multi_phase_list_is_honoured(sandbox)`
  - `test_validate_catalog_rejects_non_string_phases` (function, line 262) `def test_validate_catalog_rejects_non_string_phases(sandbox)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_verb_manifest.py
- Doc: BDD tests for the typed verb manifest store.
- Layer: testing
- Language: py
- Symbols:
  - `manifest_path` (function, line 14) `def manifest_path(tmp_path)`
  - `TestSchema` (class, line 50) `class TestSchema`
  - `TestPlanCheck` (class, line 81) `class TestPlanCheck`
  - `TestNoiseAndCost` (class, line 118) `class TestNoiseAndCost`
  - `test_valid_manifest_parses` (method, line 53) `def test_valid_manifest_parses(self, manifest_path)`
  - `test_unknown_fact_id_dropped` (method, line 65) `def test_unknown_fact_id_dropped(self, manifest_path)`
  - `test_parse_manifest_rejects_junk` (method, line 73) `def test_parse_manifest_rejects_junk(self)`
  - `test_unmet_precondition_reported` (method, line 84) `def test_unmet_precondition_reported(self, manifest_path)`
  - `test_effect_paid_forward` (method, line 91) `def test_effect_paid_forward(self, manifest_path)`
  - `test_world_model_facts_default` (method, line 104) `def test_world_model_facts_default(self)`
  - `test_fallback_when_store_empty` (method, line 112) `def test_fallback_when_store_empty(self, tmp_path)`
  - `test_noise_clamped` (method, line 121) `def test_noise_clamped(self)`
  - `test_cost_tolerates_junk` (method, line 129) `def test_cost_tolerates_junk(self)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/verb_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_manifest.py)

## tests/test_viral_adoption.py
- Doc: Viral adoption assets: GIFs, smoke script, drift CI, launch kit.
- Layer: testing
- Language: py
- Symbols:
  - `test_demo_gifs_exist_and_nonempty` (function, line 8) `def test_demo_gifs_exist_and_nonempty()`
  - `test_demo_gif_commands_exist_in_source` (function, line 30) `def test_demo_gif_commands_exist_in_source()`
  - `test_readme_links_viral_assets` (function, line 82) `def test_readme_links_viral_assets()`
  - `test_smoke_script_covers_onboarding` (function, line 90) `def test_smoke_script_covers_onboarding()`
  - `test_docs_drift_workflow_exists` (function, line 96) `def test_docs_drift_workflow_exists()`
  - `test_marketplace_template_exists` (function, line 102) `def test_marketplace_template_exists()`
  - `test_launch_kit_exists` (function, line 108) `def test_launch_kit_exists()`

## tests/test_virtualbox_migrations.py
- Doc: Tests for the VirtualBox compatibility layer of the GitHub AD lab.
- Layer: testing
- Language: py
- Symbols:
  - `_completed` (function, line 11) `def _completed(argv, code, stdout, stderr)`
  - `_seed_source` (function, line 15) `def _seed_source(root)`
  - `FakeVBox` (class, line 41) `class FakeVBox`
  - `test_select_machines_maps_vbox_addresses` (function, line 61) `def test_select_machines_maps_vbox_addresses()`
  - `test_render_inventory_contains_only_compat_hosts` (function, line 68) `def test_render_inventory_contains_only_compat_hosts()`
  - `test_render_ludus_config_has_two_machines` (function, line 77) `def test_render_ludus_config_has_two_machines()`
  - `test_render_autounattend_targets_member_server` (function, line 84) `def test_render_autounattend_targets_member_server()`
  - `test_render_provision_script_has_join_and_winrm` (function, line 92) `def test_render_provision_script_has_join_and_winrm()`
  - `test_render_bootstrap_schedules_task` (function, line 103) `def test_render_bootstrap_schedules_task()`
  - `test_iso_members_include_answer_files` (function, line 109) `def test_iso_members_include_answer_files()`
  - `test_apply_migrations_creates_profile_and_vm` (function, line 114) `def test_apply_migrations_creates_profile_and_vm(tmp_path, monkeypatch)`
  - `test_apply_migrations_second_pass_skips` (function, line 144) `def test_apply_migrations_second_pass_skips(tmp_path, monkeypatch)`
  - `test_config_adds_workstation_defaults` (function, line 181) `def test_config_adds_workstation_defaults(tmp_path, monkeypatch)`
  - `test_start_workstation_already_running` (function, line 189) `def test_start_workstation_already_running(monkeypatch)`
  - `test_status_reports_both_machines` (function, line 202) `def test_status_reports_both_machines(monkeypatch)`
  - `__init__` (method, line 42) `def __init__(self, existing)`
  - `__call__` (method, line 46) `def __call__(self, argv, timeout)`
  - `FakeVBoxWithIso` (class, line 119) `class FakeVBoxWithIso(FakeVBox)`
  - `FakeVBoxWithIso` (class, line 156) `class FakeVBoxWithIso(FakeVBox)`
  - `__call__` (method, line 120) `def __call__(self, argv, timeout)`
  - `__call__` (method, line 157) `def __call__(self, argv, timeout)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)


Next: [KB_tests_p39.md](Agent-KB_tests_p39)
