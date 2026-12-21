# Subsystem: tests (page 8 of 39)
Previous: [KB_tests_p7.md](Agent-KB_tests_p7)

## tests/test_capability_honesty.py
- Doc: Invariants for C2 surfaces and capability claims.
- Layer: testing
- Language: py
- Symbols:
  - `_decorator_names` (function, line 19) `def _decorator_names(node)`
  - `_socket_handlers` (function, line 29) `def _socket_handlers(path)`
  - `TestSocketInvariants` (class, line 46) `class TestSocketInvariants`
  - `TestConfigRouteInvariant` (class, line 57) `class TestConfigRouteInvariant`
  - `TestCapabilityClaims` (class, line 66) `class TestCapabilityClaims`
  - `test_every_socket_handler_requires_login_and_mfa` (method, line 47) `def test_every_socket_handler_requires_login_and_mfa(self)`
  - `test_config_json_requires_authentication` (method, line 58) `def test_config_json_requires_authentication(self)`
  - `test_readme_has_no_unbacked_superlative` (method, line 67) `def test_readme_has_no_unbacked_superlative(self)`
  - `test_comparison_has_no_unbacked_superlative` (method, line 71) `def test_comparison_has_no_unbacked_superlative(self)`
  - `test_matrix_paths_exist` (method, line 75) `def test_matrix_paths_exist(self)`
  - `test_native_capabilities_have_detection` (method, line 79) `def test_native_capabilities_have_detection(self)`
  - `test_contract_flags_native_without_detection` (method, line 83) `def test_contract_flags_native_without_detection(self)`
  - `test_lint_flags_a_bare_claim` (method, line 92) `def test_lint_flags_a_bare_claim(self)`
  - `test_lint_accepts_linked_evidence` (method, line 96) `def test_lint_accepts_linked_evidence(self)`
  - `test_lint_flags_absolute_claim_even_with_generic_link` (method, line 99) `def test_lint_flags_absolute_claim_even_with_generic_link(self)`
  - `test_lint_flags_every_absolute_evasion_phrase` (method, line 104) `def test_lint_flags_every_absolute_evasion_phrase(self)`
  - `test_lint_accepts_matrix_citation_for_absolute_claim` (method, line 116) `def test_lint_accepts_matrix_citation_for_absolute_claim(self)`
  - `test_lint_accepts_explicit_waiver_for_absolute_claim` (method, line 120) `def test_lint_accepts_explicit_waiver_for_absolute_claim(self)`
  - `test_public_docs_have_no_absolute_evasion_claim` (method, line 123) `def test_public_docs_have_no_absolute_evasion_claim(self)`
  - `test_public_docs_have_no_unbacked_claims` (method, line 128) `def test_public_docs_have_no_unbacked_claims(self)`
  - `test_public_claim_docs_all_exist` (method, line 133) `def test_public_claim_docs_all_exist(self)`
- Depends on: [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py)

## tests/test_capability_manifest.py
- Doc: Capability-proof contract: schema, validation, matrix and discovery.
- Layer: testing
- Language: py
- Symbols:
  - `_addon` (function, line 13) `def _addon(directory, name, capability, extra)`
  - `addon_dir` (function, line 44) `def addon_dir(tmp_path)`
  - `test_matrix_reads_declared_proofs` (function, line 50) `def test_matrix_reads_declared_proofs(addon_dir)`
  - `test_platforms_inherit_addon_os` (function, line 66) `def test_platforms_inherit_addon_os(addon_dir)`
  - `test_invalid_proofs_are_reported` (function, line 87) `def test_invalid_proofs_are_reported(addon_dir, capability, needle)`
  - `test_duplicate_capability_ids_are_reported` (function, line 93) `def test_duplicate_capability_ids_are_reported(addon_dir)`
  - `test_require_declaration_flags_missing_proofs` (function, line 100) `def test_require_declaration_flags_missing_proofs(addon_dir, monkeypatch)`
  - `test_discover_filters_by_capability` (function, line 112) `def test_discover_filters_by_capability(addon_dir)`
  - `test_extra_vocabularies_come_from_config` (function, line 128) `def test_extra_vocabularies_come_from_config(addon_dir, monkeypatch)`
  - `test_export_matrix_is_atomic_and_configurable` (function, line 145) `def test_export_matrix_is_atomic_and_configurable(addon_dir, monkeypatch, tmp_path)`
  - `test_shipped_catalogue_proofs_are_valid` (function, line 166) `def test_shipped_catalogue_proofs_are_valid()`
  - `test_mcp_tool_declares_and_dispatches` (function, line 172) `def test_mcp_tool_declares_and_dispatches(monkeypatch)`
  - `Ctx` (class, line 180) `class Ctx`
  - `text` (method, line 181) `def text(self, name, content)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_catalog_drift.py
- Doc: Catalog drift gate: bridge suggestions must point at real commands.
- Layer: testing
- Language: py
- Symbols:
  - `_indexed_commands` (function, line 23) `def _indexed_commands()`
  - `test_bridge_catalog_has_no_ghost_commands` (function, line 28) `def test_bridge_catalog_has_no_ghost_commands()`
  - `test_bridge_catalog_has_no_same_phase_duplicates` (function, line 37) `def test_bridge_catalog_has_no_same_phase_duplicates()`
  - `test_command_index_is_fresh` (function, line 45) `def test_command_index_is_fresh()`

## tests/test_categories.py
- Doc: Tests for modules/categories.py — category constants and look-up tables.
- Layer: testing
- Language: py
- Symbols:
  - `TestCategoryConstants` (class, line 28) `class TestCategoryConstants`
  - `TestShortToCategory` (class, line 78) `class TestShortToCategory`
  - `TestCategoryToShort` (class, line 128) `class TestCategoryToShort`
  - `TestAllCategories` (class, line 154) `class TestAllCategories`
  - `TestBijectionInvariant` (class, line 172) `class TestBijectionInvariant`
  - `test_all_recon_values` (method, line 29) `def test_all_recon_values(self)`
  - `test_all_scanning_values` (method, line 32) `def test_all_scanning_values(self)`
  - `test_all_exploitation_values` (method, line 35) `def test_all_exploitation_values(self)`
  - `test_all_post_exploitation_values` (method, line 38) `def test_all_post_exploitation_values(self)`
  - `test_all_persistence_values` (method, line 41) `def test_all_persistence_values(self)`
  - `test_all_privesc_values` (method, line 44) `def test_all_privesc_values(self)`
  - `test_all_cred_access_values` (method, line 47) `def test_all_cred_access_values(self)`
  - `test_all_lateral_values` (method, line 50) `def test_all_lateral_values(self)`
  - `test_all_exfil_values` (method, line 53) `def test_all_exfil_values(self)`
  - `test_all_c2_values` (method, line 56) `def test_all_c2_values(self)`
  - `test_all_reporting_values` (method, line 59) `def test_all_reporting_values(self)`
  - `test_all_misc_values` (method, line 62) `def test_all_misc_values(self)`
  - `test_all_lua_values` (method, line 65) `def test_all_lua_values(self)`
  - `test_all_ai_values` (method, line 68) `def test_all_ai_values(self)`
  - `test_all_cloud_values` (method, line 71) `def test_all_cloud_values(self)`
  - `test_all_container_values` (method, line 74) `def test_all_container_values(self)`
  - `test_recon_to_category` (method, line 79) `def test_recon_to_category(self)`
  - `test_scanning_to_category` (method, line 82) `def test_scanning_to_category(self)`
  - `test_enum_to_scanning_category` (method, line 85) `def test_enum_to_scanning_category(self)`
  - `test_exploit_to_category` (method, line 88) `def test_exploit_to_category(self)`
  - `test_post_to_category` (method, line 91) `def test_post_to_category(self)`
  - `test_persistence_to_category` (method, line 94) `def test_persistence_to_category(self)`
  - `test_privesc_to_category` (method, line 97) `def test_privesc_to_category(self)`
  - `test_credential_to_category` (method, line 100) `def test_credential_to_category(self)`
  - `test_lateral_to_category` (method, line 103) `def test_lateral_to_category(self)`
  - `test_exfil_to_category` (method, line 106) `def test_exfil_to_category(self)`
  - `test_c2_to_category` (method, line 109) `def test_c2_to_category(self)`
  - `test_reporting_to_category` (method, line 112) `def test_reporting_to_category(self)`
  - `test_misc_to_category` (method, line 115) `def test_misc_to_category(self)`
  - `test_ai_to_category` (method, line 118) `def test_ai_to_category(self)`
  - `test_unknown_short_name_raises_key_error` (method, line 121) `def test_unknown_short_name_raises_key_error(self)`
  - `test_recon_reverse_lookup` (method, line 129) `def test_recon_reverse_lookup(self)`
  - `test_exploitation_reverse_lookup` (method, line 132) `def test_exploitation_reverse_lookup(self)`
  - `test_privesc_reverse_lookup` (method, line 135) `def test_privesc_reverse_lookup(self)`
  - `test_c2_reverse_lookup` (method, line 138) `def test_c2_reverse_lookup(self)`
  - `test_reverse_lookup_roundtrip` (method, line 141) `def test_reverse_lookup_roundtrip(self)`
  - `test_reverse_lookup_less_than_or_equal_forward` (method, line 150) `def test_reverse_lookup_less_than_or_equal_forward(self)`
  - `test_every_short_key_in_all_categories` (method, line 155) `def test_every_short_key_in_all_categories(self)`
  - `test_all_categories_non_empty` (method, line 161) `def test_all_categories_non_empty(self)`
  - `test_no_duplicate_all_categories` (method, line 165) `def test_no_duplicate_all_categories(self)`
  - `test_all_categories_count` (method, line 168) `def test_all_categories_count(self)`
  - `test_forward_and_reverse_match` (method, line 173) `def test_forward_and_reverse_match(self)`
- Depends on: [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/categories.py)

## tests/test_chain_approval_c2.py
- Doc: Contract tests for the chain approval gate (C2 human-in-the-loop).
- Layer: testing
- Language: py
- Symbols:
  - `StoreLifecycle` (class, line 25) `class StoreLifecycle(TestCase)`
  - `C2Approver` (class, line 73) `class C2Approver(TestCase)`
  - `BackendSelection` (class, line 128) `class BackendSelection(TestCase)`
  - `Directive` (class, line 147) `class Directive(TestCase)`
  - `C2ChainApprovalEndpoints` (class, line 155) `class C2ChainApprovalEndpoints(TestCase)`
  - `setUp` (method, line 28) `def setUp(self)`
  - `test_create_and_list_roundtrip` (method, line 31) `def test_create_and_list_roundtrip(self)`
  - `test_decision_records_and_dedupes` (method, line 42) `def test_decision_records_and_dedupes(self)`
  - `test_unknown_and_already_decided_failures` (method, line 50) `def test_unknown_and_already_decided_failures(self)`
  - `test_expire_stale_sweeps_only_past_deadline` (method, line 55) `def test_expire_stale_sweeps_only_past_deadline(self)`
  - `test_audit_trail_written` (method, line 63) `def test_audit_trail_written(self)`
  - `setUp` (method, line 76) `def setUp(self)`
  - `test_approve_after_c2_decision` (method, line 79) `def test_approve_after_c2_decision(self)`
  - `test_deny_votes_false` (method, line 94) `def test_deny_votes_false(self)`
  - `test_deadline_expiry_denies` (method, line 108) `def test_deadline_expiry_denies(self)`
  - `test_store_failure_denies` (method, line 122) `def test_store_failure_denies(self)`
  - `test_default_cli` (method, line 131) `def test_default_cli(self)`
  - `test_c2_selected` (method, line 136) `def test_c2_selected(self)`
  - `test_timeout_clamped` (method, line 140) `def test_timeout_clamped(self)`
  - `test_filenames` (method, line 150) `def test_filenames(self)`
  - `_server` (method, line 161) `def _server(cls)`
  - `setUp` (method, line 178) `def setUp(self)`
  - `test_list_shape` (method, line 188) `def test_list_shape(self)`
  - `test_list_filter_and_decide_roundtrip` (method, line 195) `def test_list_filter_and_decide_roundtrip(self)`
  - `decide_later` (function, line 82) `def decide_later()`
  - `deny_later` (function, line 97) `def deny_later()`
  - `fast_clock` (function, line 111) `def fast_clock()`
- Depends on: [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_approval.py)

## tests/test_chain_approval_cli_wiring.py
- Doc: Regression test for the CLI approval-backend wiring.
- Layer: testing
- Language: py
- Symbols:
  - `TestCliApprovalBackendWiring` (class, line 14) `class TestCliApprovalBackendWiring`
  - `test_c2_approver_importable_from_support` (method, line 15) `def test_c2_approver_importable_from_support(self)`
- Depends on: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/apt_chain_support.py), [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_approval.py)

## tests/test_chain_authorize.py
- Doc: Chain authorization gate: a refused command never reaches the executor.
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 9) `def _chain(steps)`
  - `test_refused_step_is_blocked_without_execution` (function, line 13) `def test_refused_step_is_blocked_without_execution()`
  - `test_allowed_step_runs` (function, line 27) `def test_allowed_step_runs()`
  - `test_authorization_error_fails_closed` (function, line 40) `def test_authorization_error_fails_closed()`
  - `_broken` (function, line 44) `def _broken(command)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## tests/test_chain_distill.py
- Doc: BDD tests for chain_distill trace crystallisation.
- Layer: testing
- Language: py
- Symbols:
  - `trace_dir` (function, line 22) `def trace_dir(tmp_path)`
  - `TestLocate` (class, line 133) `class TestLocate`
  - `TestInferTarget` (class, line 150) `class TestInferTarget`
  - `TestBuild` (class, line 167) `class TestBuild`
  - `TestWrite` (class, line 232) `class TestWrite`
  - `test_pair_found` (method, line 136) `def test_pair_found(self, trace_dir)`
  - `test_unknown_task_is_none` (method, line 142) `def test_unknown_task_is_none(self, trace_dir)`
  - `test_goal_beats_frequency` (method, line 153) `def test_goal_beats_frequency(self, trace_dir)`
  - `test_frequency_fallback_hosts_win_over_loopback` (method, line 161) `def test_frequency_fallback_hosts_win_over_loopback(self, tmp_path)`
  - `test_keep_drop_dedupe` (method, line 170) `def test_keep_drop_dedupe(self, trace_dir)`
  - `test_target_tokenised_and_lineage_kept` (method, line 186) `def test_target_tokenised_and_lineage_kept(self, trace_dir)`
  - `test_exploit_steps_strict` (method, line 204) `def test_exploit_steps_strict(self, trace_dir)`
  - `report_checks` (method, line 213) `def report_checks(self, trace_dir)`
  - `test_empty_trace_yields_validateable_chain` (method, line 220) `def test_empty_trace_yields_validateable_chain(self, tmp_path)`
  - `test_written_chain_validates_lifetime` (method, line 235) `def test_written_chain_validates_lifetime(self, trace_dir)`
- Depends on: [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py)

## tests/test_chain_distill_custody.py
- Doc: Chain distillation custody contract: replayed steps pin their evidence.
- Layer: testing
- Language: py
- Symbols:
  - `_write_artifact` (function, line 20) `def _write_artifact(sessions_dir, name, payload)`
  - `_pinned_step` (function, line 28) `def _pinned_step(digest)`
  - `test_pins_hash_referenced_session_artifacts` (function, line 38) `def test_pins_hash_referenced_session_artifacts(tmp_path, monkeypatch)`
  - `test_pins_tokenized_paths_resolve_target` (function, line 50) `def test_pins_tokenized_paths_resolve_target(tmp_path, monkeypatch)`
  - `test_missing_and_oversized_artifacts_are_skipped` (function, line 62) `def test_missing_and_oversized_artifacts_are_skipped(tmp_path, monkeypatch)`
  - `test_build_chain_data_attaches_evidence_pins` (function, line 71) `def test_build_chain_data_attaches_evidence_pins(tmp_path, monkeypatch)`
  - `test_verify_rejects_tampered_evidence_at_replay` (function, line 93) `def test_verify_rejects_tampered_evidence_at_replay(tmp_path, monkeypatch)`
- Depends on: [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## tests/test_chain_distill_scope.py
- Doc: Chain distillation scope contract: config-driven target exclusion.
- Layer: testing
- Language: py
- Symbols:
  - `test_reserved_documentation_domains_excluded` (function, line 15) `def test_reserved_documentation_domains_excluded()`
  - `test_lookalikes_still_candidates` (function, line 22) `def test_lookalikes_still_candidates()`
  - `test_operator_denylist_excludes_label_tree` (function, line 28) `def test_operator_denylist_excludes_label_tree(tmp_path)`
  - `test_infer_target_respects_operator_deny` (function, line 40) `def test_infer_target_respects_operator_deny(tmp_path)`
  - `test_infer_target_defers_denylist_load` (function, line 55) `def test_infer_target_defers_denylist_load(tmp_path, monkeypatch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py)

## tests/test_chain_evidence.py
- Doc: Chain-of-evidence: depends_on gating, budgets, verdicts and artefact pins.
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 19) `def _chain(tmp_path, steps, name)`
  - `_load` (function, line 25) `def _load(document, tmp_path)`
  - `test_validate_hunting_fields` (function, line 29) `def test_validate_hunting_fields()`
  - `test_dependency_gate_skips_unproven_chain` (function, line 59) `def test_dependency_gate_skips_unproven_chain(tmp_path)`
  - `test_dependency_gate_passes_when_observed` (function, line 84) `def test_dependency_gate_passes_when_observed(tmp_path)`
  - `test_observed_verdict_on_success_with_fields` (function, line 105) `def test_observed_verdict_on_success_with_fields(tmp_path)`
  - `test_missing_required_field_is_insufficient` (function, line 124) `def test_missing_required_field_is_insufficient(tmp_path)`
  - `test_evidence_sha256_pin` (function, line 141) `def test_evidence_sha256_pin(tmp_path)`
  - `test_budget_caps_attempts` (function, line 168) `def test_budget_caps_attempts(tmp_path)`
  - `test_budget_seconds_caps_timeout` (function, line 187) `def test_budget_seconds_caps_timeout(tmp_path)`
  - `test_legacy_chains_unchanged` (function, line 202) `def test_legacy_chains_unchanged(tmp_path)`
  - `_Runner` (class, line 69) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 96) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 114) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 133) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 152) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 176) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 191) `class _Runner(ChainRunner)`
  - `_Runner` (class, line 209) `class _Runner(ChainRunner)`
  - `_execute` (method, line 70) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 97) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 115) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 134) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 153) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 177) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 192) `def _execute(self, command, timeout, expect_exits)`
  - `_execute` (method, line 210) `def _execute(self, command, timeout, expect_exits)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## tests/test_chain_family.py
- Doc: Isomorphism-transfer BDD contract: family signatures and chain reuse.
- Layer: testing
- Language: py
- Symbols:
  - `test_signature_ignores_service_order_and_duplicates` (function, line 14) `def test_signature_ignores_service_order_and_duplicates()`
  - `test_signature_collapses_known_service_aliases` (function, line 21) `def test_signature_collapses_known_service_aliases()`
  - `test_signature_distinguishes_os_and_creds` (function, line 28) `def test_signature_distinguishes_os_and_creds()`
  - `test_empty_services_is_the_empty_family` (function, line 35) `def test_empty_services_is_the_empty_family()`
  - `test_registry_ranks_proven_chain_over_associated` (function, line 40) `def test_registry_ranks_proven_chain_over_associated(tmp_path)`
  - `test_registry_empty_family_is_never_recorded` (function, line 54) `def test_registry_empty_family_is_never_recorded(tmp_path)`
  - `test_transfer_note_surfaces_known_chain` (function, line 61) `def test_transfer_note_surfaces_known_chain(tmp_path)`
  - `test_default_registry_uses_store_path` (function, line 72) `def test_default_registry_uses_store_path(tmp_path, monkeypatch)`
- Depends on: [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_family.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## tests/test_chain_finalizer.py
- Doc: Chain finalization contract tests.
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 21) `def _chain(steps)`
  - `test_chain_with_captured_evidence_is_verified` (function, line 26) `def test_chain_with_captured_evidence_is_verified()`
  - `test_chain_ok_without_evidence_is_downgraded` (function, line 39) `def test_chain_ok_without_evidence_is_downgraded()`
  - `test_chain_with_open_steps_reports_pending_reason` (function, line 49) `def test_chain_with_open_steps_reports_pending_reason()`
  - `test_dry_run_has_no_finalization` (function, line 71) `def test_dry_run_has_no_finalization()`
  - `test_hunting_verdicts_count_as_confirmed` (function, line 80) `def test_hunting_verdicts_count_as_confirmed(tmp_path)`
  - `executor` (function, line 53) `def executor(command)`
  - `executor` (function, line 86) `def executor(command)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`modules/lazy_finalizer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_finalizer.py)

## tests/test_chain_freshness_guard.py
- Doc: Freshness guards for chain skips: stale artefacts do not skip work.
- Layer: testing
- Language: py
- Symbols:
  - `_file` (function, line 18) `def _file(path, payload, mtime)`
  - `test_skip_pending_fresh_and_forever` (function, line 26) `def test_skip_pending_fresh_and_forever(tmp_path)`
  - `test_skip_pending_stale_artifact_runs` (function, line 33) `def test_skip_pending_stale_artifact_runs(tmp_path)`
  - `test_missing_artifact_runs` (function, line 40) `def test_missing_artifact_runs(tmp_path)`
  - `test_schema_validates_skip_max_age` (function, line 45) `def test_schema_validates_skip_max_age()`
  - `test_runner_reexecutes_stale_step` (function, line 70) `def test_runner_reexecutes_stale_step(tmp_path)`
  - `test_runner_skips_fresh_step` (function, line 92) `def test_runner_skips_fresh_step(tmp_path)`
  - `executor` (function, line 75) `def executor(command)`
  - `executor` (function, line 97) `def executor(command)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## tests/test_chain_lint.py
- Doc: Chain-lint gate: every shipped ``chains/*.yaml`` obeys offline contracts.
- Layer: testing
- Language: py
- Symbols:
  - `_format` (function, line 33) `def _format(issues)`
  - `_issue_strings` (function, line 38) `def _issue_strings(issues)`
  - `test_every_shipped_chain_loads` (function, line 43) `def test_every_shipped_chain_loads()`
  - `test_shipped_when_expressions_parse_in_the_sandbox` (function, line 56) `def test_shipped_when_expressions_parse_in_the_sandbox()`
  - `test_when_precedence_hazards_are_absent` (function, line 68) `def test_when_precedence_hazards_are_absent()`
  - `test_shipped_bind_lhost_uses_the_fixed_expression` (function, line 78) `def test_shipped_bind_lhost_uses_the_fixed_expression()`
  - `test_placeholders_resolve_only_from_static_sources` (function, line 86) `def test_placeholders_resolve_only_from_static_sources()`
  - `test_placeholders_do_not_resolve_backwards_or_from_unknowns` (function, line 102) `def test_placeholders_do_not_resolve_backwards_or_from_unknowns()`
  - `test_curl_format_braces_are_not_chain_tokens` (function, line 117) `def test_curl_format_braces_are_not_chain_tokens()`
  - `test_bare_braces_are_still_reported_like_the_runner` (function, line 126) `def test_bare_braces_are_still_reported_like_the_runner()`
  - `test_shipped_chains_have_no_unknown_placeholders` (function, line 135) `def test_shipped_chains_have_no_unknown_placeholders()`
  - `test_needs_artifacts_are_normalized_under_sessions` (function, line 141) `def test_needs_artifacts_are_normalized_under_sessions()`
  - `test_needs_artifacts_of_strict_steps_need_a_producer` (function, line 153) `def test_needs_artifacts_of_strict_steps_need_a_producer()`
  - `test_needs_artifacts_accept_declared_or_capturing_predecessors` (function, line 165) `def test_needs_artifacts_accept_declared_or_capturing_predecessors()`
  - `test_shipped_needs_artifacts_are_satisfied` (function, line 185) `def test_shipped_needs_artifacts_are_satisfied()`
  - `test_step_ids_runs_and_timeouts_are_valid` (function, line 191) `def test_step_ids_runs_and_timeouts_are_valid()`
  - `test_declared_zero_timeout_is_rejected` (function, line 204) `def test_declared_zero_timeout_is_rejected(tmp_path)`
  - `test_shipped_step_constraints_are_clean` (function, line 212) `def test_shipped_step_constraints_are_clean()`
- Depends on: [`modules/chain_lint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_lint.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py)

## tests/test_chain_list_command.py
- Doc: BDD: chain list exposes the YAML chain registry.
- Layer: testing
- Language: py
- Symbols:
  - `test_chain_list_lists_registry` (function, line 12) `def test_chain_list_lists_registry(capsys)`
  - `test_chain_list_filters` (function, line 22) `def test_chain_list_filters(capsys)`
- Depends on: [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploit.py)

## tests/test_chain_loop.py
- Doc: Chain-aware loop execution: stepwise apt_chain decisions inside the worker, subprocess fallback...
- Layer: testing
- Language: py
- Symbols:
  - `FakeActivity` (class, line 21) `class FakeActivity`
  - `FakeWorker` (class, line 29) `class FakeWorker`
  - `_intent` (function, line 49) `def _intent()`
  - `_chain` (function, line 53) `def _chain()`
  - `_patch_chain` (function, line 64) `def _patch_chain(monkeypatch, chain, name)`
  - `_routable_true` (function, line 68) `def _routable_true(monkeypatch)`
  - `test_parse_chain_invocation_splits_name_target_vars` (function, line 72) `def test_parse_chain_invocation_splits_name_target_vars()`
  - `test_stepwise_eligible_reports_unroutable_steps` (function, line 81) `def test_stepwise_eligible_reports_unroutable_steps()`
  - `test_run_chain_stepwise_routes_every_step_through_guard` (function, line 93) `def test_run_chain_stepwise_routes_every_step_through_guard(monkeypatch)`
  - `test_run_chain_stepwise_subprocess_mode_falls_through` (function, line 112) `def test_run_chain_stepwise_subprocess_mode_falls_through(monkeypatch)`
  - `test_run_chain_stepwise_auto_mode_skips_ineligible` (function, line 121) `def test_run_chain_stepwise_auto_mode_skips_ineligible(monkeypatch)`
  - `test_run_chain_stepwise_forced_blocks_ineligible` (function, line 129) `def test_run_chain_stepwise_forced_blocks_ineligible(monkeypatch)`
  - `test_run_chain_stepwise_guard_block_aborts_chain` (function, line 140) `def test_run_chain_stepwise_guard_block_aborts_chain(monkeypatch)`
  - `test_run_chain_stepwise_unknown_chain_falls_through` (function, line 156) `def test_run_chain_stepwise_unknown_chain_falls_through(monkeypatch)`
  - `test_run_chain_stepwise_nesting_limit_blocks` (function, line 163) `def test_run_chain_stepwise_nesting_limit_blocks(monkeypatch)`
  - `test_chain_step_blocked_carries_status_and_detail` (function, line 174) `def test_chain_step_blocked_carries_status_and_detail()`
  - `test_run_chain_stepwise_worker_target_used_when_unset` (function, line 181) `def test_run_chain_stepwise_worker_target_used_when_unset(monkeypatch)`
  - `__init__` (method, line 22) `def __init__(self)`
  - `emit` (method, line 25) `def emit(self, name, kind, message)`
  - `__init__` (method, line 33) `def __init__(self, statuses)`
  - `_target_for` (method, line 38) `def _target_for(self, intent)`
  - `_guard_step` (method, line 41) `def _guard_step(self, intent, command, executor, budget, intercept, retry_state)`
  - `spy_runner` (function, line 189) `def spy_runner(chain, guarded, tokens, total_timeout, run_id, worker, intent)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/chain_facts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_facts.py), [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_loop.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py)

## tests/test_chain_match_determinism.py
- Doc: Determinism tests for chain selection tie-breaking and selector resilience.
- Layer: testing
- Language: py
- Symbols:
  - `_rows` (function, line 19) `def _rows(names)`
  - `test_tie_break_is_name_ascending_regardless_of_order` (function, line 24) `def test_tie_break_is_name_ascending_regardless_of_order()`
  - `test_higher_score_still_wins_over_name_order` (function, line 32) `def test_higher_score_still_wins_over_name_order()`
  - `test_excluded_chain_is_skipped_deterministically` (function, line 41) `def test_excluded_chain_is_skipped_deterministically()`
  - `test_no_service_match_returns_none` (function, line 46) `def test_no_service_match_returns_none()`
  - `_Boom` (class, line 50) `class _Boom`
  - `_Quiet` (class, line 59) `class _Quiet`
  - `_Pick` (class, line 68) `class _Pick`
  - `test_crashing_selector_is_abstention_but_logged` (function, line 77) `def test_crashing_selector_is_abstention_but_logged(caplog)`
  - `test_clean_abstention_emits_no_warning` (function, line 85) `def test_clean_abstention_emits_no_warning(caplog)`
  - `propose` (method, line 55) `def propose(self, ctx)`
  - `propose` (method, line 64) `def propose(self, ctx)`
  - `propose` (method, line 73) `def propose(self, ctx)`
- Depends on: [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_match.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)

## tests/test_chain_mode.py
- Doc: Tests for cli/chain_mode.py.
- Layer: testing
- Language: py
- Symbols:
  - `_Step` (class, line 36) `class _Step`
  - `_resolver` (function, line 45) `def _resolver()`
  - `_engine` (function, line 52) `def _engine(resolver)`
  - `test_suggestion_from_step_and_string` (function, line 85) `def test_suggestion_from_step_and_string()`
  - `test_step_none_when_disabled` (function, line 90) `def test_step_none_when_disabled()`
  - `test_step_none_when_not_interactive` (function, line 95) `def test_step_none_when_not_interactive()`
  - `test_step_none_for_skip_verbs` (function, line 101) `def test_step_none_for_skip_verbs(verb)`
  - `test_enter_runs_top_suggestion` (function, line 106) `def test_enter_runs_top_suggestion()`
  - `test_number_selects_ranked_alternative` (function, line 116) `def test_number_selects_ranked_alternative()`
  - `test_override_runs_operator_command` (function, line 126) `def test_override_runs_operator_command()`
  - `test_skip_keeps_chain_mode_enabled` (function, line 136) `def test_skip_keeps_chain_mode_enabled()`
  - `test_exit_words_disable_chain_mode` (function, line 144) `def test_exit_words_disable_chain_mode(word)`
  - `test_no_suggestions_enter_skips_custom_command_runs` (function, line 151) `def test_no_suggestions_enter_skips_custom_command_runs()`
  - `test_invalid_number_re_prompts_then_skips` (function, line 160) `def test_invalid_number_re_prompts_then_skips()`
  - `test_invalid_number_re_prompts_then_accepts_valid_pick` (function, line 168) `def test_invalid_number_re_prompts_then_accepts_valid_pick()`
  - `test_keyboard_interrupt_disables` (function, line 178) `def test_keyboard_interrupt_disables(tmp_path)`
  - `test_auto_pause_after_max_steps` (function, line 195) `def test_auto_pause_after_max_steps(tmp_path)`
  - `test_resolver_failure_degrades_to_no_suggestions` (function, line 211) `def test_resolver_failure_degrades_to_no_suggestions()`
  - `test_store_roundtrip_and_missing` (function, line 221) `def test_store_roundtrip_and_missing(tmp_path)`
  - `test_store_survives_malformed_file` (function, line 230) `def test_store_survives_malformed_file(tmp_path)`
  - `test_engine_reads_persisted_state` (function, line 239) `def test_engine_reads_persisted_state(tmp_path)`
  - `test_persist_toggle_writes_state_file` (function, line 252) `def test_persist_toggle_writes_state_file(tmp_path)`
  - `test_prompt_exit_words_persist_off` (function, line 267) `def test_prompt_exit_words_persist_off(tmp_path)`
  - `__init__` (method, line 39) `def __init__(self, name, source, reason)`
  - `resolve` (function, line 46) `def resolve(cmd, phase)`
  - `fake_input` (function, line 63) `def fake_input(prompt)`
  - `raise_ki` (function, line 179) `def raise_ki(prompt)`
  - `broken` (function, line 212) `def broken(cmd, phase)`
- Depends on: [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/chain_mode.py)

## tests/test_chain_overlay_dirs.py
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 6) `def _chain(path, name, extra)`
  - `test_chain_dirs_env_and_config` (function, line 14) `def test_chain_dirs_env_and_config(monkeypatch, tmp_path)`
  - `test_load_all_merges_and_primary_wins` (function, line 23) `def test_load_all_merges_and_primary_wins(tmp_path)`
  - `test_scan_all_lists_sources_without_duplicates` (function, line 37) `def test_scan_all_lists_sources_without_duplicates(tmp_path)`
  - `test_scan_all_prefers_enabled_overlay_over_disabled_primary` (function, line 49) `def test_scan_all_prefers_enabled_overlay_over_disabled_primary(tmp_path)`
  - `test_cross_directory_extends_validates` (function, line 61) `def test_cross_directory_extends_validates(tmp_path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## tests/test_chain_parallel_fallback.py
- Doc: Chain v2 adaptive execution: parallel groups, fallback, pre-checks.
- Layer: testing
- Language: py
- Symbols:
  - `_chain` (function, line 16) `def _chain(steps)`
  - `test_parallel_steps_execute_concurrently` (function, line 21) `def test_parallel_steps_execute_concurrently()`
  - `test_parallel_failure_without_continue_aborts` (function, line 79) `def test_parallel_failure_without_continue_aborts()`
  - `test_parallel_failure_with_continue_keeps_going` (function, line 103) `def test_parallel_failure_with_continue_keeps_going()`
  - `test_pre_check_failure_skips_step` (function, line 126) `def test_pre_check_failure_skips_step()`
  - `test_pre_check_success_executes_step` (function, line 150) `def test_pre_check_success_executes_step()`
  - `test_fallback_chain_runs_on_failure` (function, line 165) `def test_fallback_chain_runs_on_failure()`
  - `test_fallback_skipped_when_primary_succeeds` (function, line 192) `def test_fallback_skipped_when_primary_succeeds()`
  - `test_fallback_depth_is_capped` (function, line 208) `def test_fallback_depth_is_capped()`
  - `test_registry_validation_rejects_parallel_with_capture` (function, line 230) `def test_registry_validation_rejects_parallel_with_capture()`
  - `test_registry_validation_rejects_unknown_fallback` (function, line 241) `def test_registry_validation_rejects_unknown_fallback()`
  - `test_registry_parses_parallel_and_pre_check` (function, line 257) `def test_registry_parses_parallel_and_pre_check()`
  - `test_dry_run_treats_parallel_steps_sequentially` (function, line 274) `def test_dry_run_treats_parallel_steps_sequentially()`
  - `executor` (function, line 29) `def executor(command)`
  - `_SlowFirst` (class, line 48) `class _SlowFirst`
  - `_run` (function, line 60) `def _run()`
  - `executor` (function, line 84) `def executor(command)`
  - `executor` (function, line 108) `def executor(command)`
  - `executor` (function, line 131) `def executor(command)`
  - `executor` (function, line 154) `def executor(command)`
  - `executor` (function, line 169) `def executor(command)`
  - `loader` (function, line 180) `def loader(name)`
  - `loader` (function, line 197) `def loader(name)`
  - `executor` (function, line 212) `def executor(command)`
  - `loader` (function, line 220) `def loader(name)`
  - `__call__` (method, line 51) `def __call__(self, command)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## tests/test_chain_prompt.py
- Doc: Tests for the extracted chain-prompt engine wiring mixin.
- Layer: testing
- Language: py
- Symbols:
  - `_StubChainEngine` (class, line 8) `class _StubChainEngine`
  - `_outcome` (function, line 28) `def _outcome(state, command, reason)`
  - `_StubShell` (class, line 32) `class _StubShell(ChainPromptMixin)`
  - `test_sync_chain_active_mirrors_enabled_flag` (function, line 47) `def test_sync_chain_active_mirrors_enabled_flag()`
  - `test_maybe_chain_prompt_runs_until_non_run_state` (function, line 55) `def test_maybe_chain_prompt_runs_until_non_run_state()`
  - `test_maybe_chain_prompt_reentrancy_guard` (function, line 70) `def test_maybe_chain_prompt_reentrancy_guard()`
  - `test_maybe_chain_prompt_disabled_engine_noop` (function, line 79) `def test_maybe_chain_prompt_disabled_engine_noop()`
  - `test_boot_prompt_skips_non_interactive` (function, line 87) `def test_boot_prompt_skips_non_interactive()`
  - `__init__` (method, line 11) `def __init__(self, outcomes, enabled, interactive)`
  - `step` (method, line 18) `def step(self, last_cmd, phase)`
  - `set_enabled` (method, line 23) `def set_enabled(self, value, persist)`
  - `__init__` (method, line 35) `def __init__(self, engine, params)`
  - `onecmd_plus_hooks` (method, line 42) `def onecmd_plus_hooks(self, command)`
- Depends on: [`cli/chain_prompt.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/chain_prompt.py)


Next: [KB_tests_p9.md](Agent-KB_tests_p9)
