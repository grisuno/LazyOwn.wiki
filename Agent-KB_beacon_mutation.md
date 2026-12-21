# Subsystem: beacon_mutation

## modules/beacon_mutation/__init__.py
- Doc: Beacon mutation engine: recipes, sandbox builds, EDR oracle and promotion.
- Layer: utility
- Language: py
- Depends on: [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py), [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py)
- Imported by: [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py)

## modules/beacon_mutation/detection.py
- Doc: EDR detection parsing and baseline/current delta classification.
- Layer: utility
- Language: py
- Symbols:
  - `_compile_patterns` (function, line 40) `def _compile_patterns(patterns)`
  - `_content_lines` (function, line 51) `def _content_lines(text)`
  - `pattern_hits` (function, line 60) `def pattern_hits(text, patterns)`
  - `parse_detection` (function, line 81) `def parse_detection(output, command_ok, extra_patterns)`
  - `delta_detection` (function, line 188) `def delta_detection(baseline, current)`
- Depends on: [`modules/beacon_mutation/matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/matrix.py)
- Imported by: [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_purple.py), [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py)

## modules/beacon_mutation/matrix.py
- Doc: Matrix row schema, aggregation, promotion gates and Markdown rendering.
- Layer: utility
- Language: py
- Symbols:
  - `runtime_label` (function, line 47) `def runtime_label(machine)`
  - `utc_now_iso` (function, line 60) `def utc_now_iso()`
  - `normalize_surface` (function, line 65) `def normalize_surface(value)`
  - `build_matrix_row` (function, line 78) `def build_matrix_row(profile)`
  - `_candidate_index` (function, line 159) `def _candidate_index(record)`
  - `matrix_row_from_record` (function, line 171) `def matrix_row_from_record(record, run_id)`
  - `collect_matrix_rows` (function, line 217) `def collect_matrix_rows(reports_dir, run_id)`
  - `promotion_gaps` (function, line 251) `def promotion_gaps(row)`
  - `promotable_row` (function, line 294) `def promotable_row(row)`
  - `filter_promotable` (function, line 306) `def filter_promotable(rows)`
  - `_timestamp` (function, line 311) `def _timestamp(value)`
  - `_config_key` (function, line 325) `def _config_key(row)`
  - `summarize_rows` (function, line 330) `def summarize_rows(rows)`
  - `render_markdown` (function, line 375) `def render_markdown(rows)`
- Imported by: [`cli/commands/beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py), [`modules/beacon_mutation/detection.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/detection.py), [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`modules/beacon_mutation/surfaces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/surfaces.py), [`modules/edr_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/edr_catalog.py), [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/html2pdf.bundle.min.js), [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py), [`tests/test_beacon_mutation_instruments.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation_instruments.py)

## modules/beacon_mutation/oracle.py
- Doc: Sandboxed EDR oracle with positive controls and fail-closed evidence.
- Layer: utility
- Language: py
- Symbols:
  - `OracleDecision` (class, line 64) `class OracleDecision`
  - `StaticPrefilter` (class, line 106) `class StaticPrefilter`
  - `LabOracle` (class, line 176) `class LabOracle`
  - `to_mapping` (method, line 84) `def to_mapping(self)`
  - `scan` (method, line 109) `def scan(self, candidate)`
  - `_yara` (method, line 158) `def _yara(self, path)`
  - `__init__` (method, line 179) `def __init__(self)`
  - `_resolve_dwell_sec` (method, line 212) `def _resolve_dwell_sec(self, explicit)`
  - `winbox` (method, line 224) `def winbox(self)`
  - `_resolve_machine` (method, line 232) `def _resolve_machine(self)`
  - `evaluate` (method, line 258) `def evaluate(self, candidate, log)`
  - `_edr_profile` (method, line 459) `def _edr_profile(self)`
  - `_verify_lab` (method, line 474) `def _verify_lab(self, profile, machine, log)`
  - `_probe_telemetry_health` (method, line 516) `def _probe_telemetry_health(self, profile, machine, log)`
  - `_snapshot_enabled` (method, line 548) `def _snapshot_enabled(self, machine)`
  - `_ensure_snapshot` (method, line 560) `def _ensure_snapshot(self, log)`
  - `_restore_snapshot` (method, line 570) `def _restore_snapshot(self, log)`
  - `_safe_restore_snapshot` (method, line 579) `def _safe_restore_snapshot(self, log)`
  - `_wait_dwell` (method, line 585) `def _wait_dwell(self, log)`
  - `_guest_exec` (method, line 591) `def _guest_exec(self, machine, command, timeout_s)`
  - `_upload_and_launch` (method, line 604) `def _upload_and_launch(self, machine, candidate, log)`
  - `_upload_and_launch_linux` (method, line 635) `def _upload_and_launch_linux(self, machine, candidate, log)`
  - `_cleanup_candidate` (method, line 666) `def _cleanup_candidate(self, machine, candidate, log)`
  - `_anti_analysis_prefix` (method, line 683) `def _anti_analysis_prefix(self)`
  - `_builtin_canary_cmd` (method, line 694) `def _builtin_canary_cmd(self, profile)`
  - `_run_positive_control` (method, line 704) `def _run_positive_control(self, profile, machine, log)`
  - `_cleanup_canary` (method, line 757) `def _cleanup_canary(self, machine, profile, log)`
  - `_wait_checkin` (method, line 767) `def _wait_checkin(self, candidate, log)`
  - `_collect_detection` (method, line 791) `def _collect_detection(self, profile, machine, candidate, log)`
  - `_delta_detection` (method, line 846) `def _delta_detection(self, baseline, current)`
  - `_pattern_hits` (method, line 851) `def _pattern_hits(text, patterns)`
  - `parse_detection` (method, line 855) `def parse_detection(self, output, command_ok, extra_patterns)`
  - `_collect_ground_truth` (method, line 861) `def _collect_ground_truth(self, profile, machine, log)`
  - `_observe_ground_truth` (method, line 872) `def _observe_ground_truth(self, profile, machine, before, checkin, log)`
  - `_run_beacon_loop` (method, line 910) `def _run_beacon_loop(self, candidate, log)`
  - `_records_seen` (method, line 959) `def _records_seen(self, client_id)`
  - `_wait_for_command_result` (method, line 967) `def _wait_for_command_result(self, client_id, marker, timeout_s, log)`
  - `_verdict` (method, line 994) `def _verdict(self, accepted, detection, checkin, control, ground_truth)`
  - `_matrix` (method, line 1015) `def _matrix(self, profile)`
  - `_reasons` (method, line 1048) `def _reasons(self, checkin, detection, loop, baseline)`
  - `authorize` (function, line 913) `def authorize(command)`
- Depends on: [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_history.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/beacon_mutation/detection.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/detection.py), [`modules/beacon_mutation/matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/matrix.py), [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/yara_scanner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/yara_scanner.py)
- Imported by: [`modules/beacon_mutation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/__init__.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py), [`tests/test_beacon_mutation_instruments.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation_instruments.py)

## modules/beacon_mutation/sandbox.py
- Doc: Disposable sandbox builder for mutated beacon candidates.
- Layer: utility
- Language: py
- Symbols:
  - `SandboxError` (class, line 47) `class SandboxError(RuntimeError)`
  - `SandboxBuildError` (class, line 51) `class SandboxBuildError(SandboxError)`
  - `CandidateArtifacts` (class, line 56) `class CandidateArtifacts`
  - `_sha256` (function, line 95) `def _sha256(path)`
  - `_copy_source` (function, line 106) `def _copy_source(live_beacon, target_beacon)`
  - `_copy_state` (function, line 122) `def _copy_state(live_sessions, workspace, payload)`
  - `SandboxBuilder` (class, line 140) `class SandboxBuilder`
  - `hashes` (method, line 80) `def hashes(self)`
  - `__init__` (method, line 143) `def __init__(self, live_root)`
  - `prepare` (method, line 154) `def prepare(self, recipe, payload, sessions_dir, run_id, candidate_id, seed)`
  - `_client_id` (method, line 291) `def _client_id(self, payload, params)`
  - `_build_args` (method, line 299) `def _build_args(self, payload, params, workspace, client_id, output_name)`
  - `_credentials` (method, line 369) `def _credentials(self, workspace, payload)`
  - `_aes_key` (method, line 377) `def _aes_key(self, workspace)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/beacon_mutation/sandbox_linux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox_linux.py), [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_credentials.py)
- Imported by: [`modules/beacon_mutation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/__init__.py), [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py), [`modules/beacon_mutation/sandbox_linux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox_linux.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py), [`tests/test_beacon_mutation_instruments.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation_instruments.py)

## modules/beacon_mutation/sandbox_linux.py
- Doc: Sandbox builder for the BlackSandBeacon/BlackWraith Linux target.
- Layer: utility
- Language: py
- Symbols:
  - `_ignore` (function, line 26) `def _ignore(_directory, names)`
  - `_copy_linux_source` (function, line 34) `def _copy_linux_source(live_beacon, target)`
  - `_resolve_linux_cwd` (function, line 46) `def _resolve_linux_cwd(workspace, live_sessions)`
  - `_linux_config` (function, line 55) `def _linux_config(client_id, payload, params, sessions_dir)`
  - `_command_first_line` (function, line 107) `def _command_first_line(argv)`
  - `_git_revision` (function, line 122) `def _git_revision(path)`
  - `_build_metadata` (function, line 129) `def _build_metadata(live_beacon, tools, env)`
  - `_inject_linux_nonce` (function, line 146) `def _inject_linux_nonce(source_dir, nonce)`
  - `prepare_linux_candidate` (function, line 158) `def prepare_linux_candidate(builder, recipe, payload, sessions_dir, run_id, candidate_id)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/beacon_kinds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_kinds.py), [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py)
- Imported by: [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py)

## modules/beacon_mutation/service.py
- Doc: Mutation engine orchestration, promotion and Windows fallback entrypoint.
- Layer: business_logic
- Language: py
- Symbols:
  - `MutationReport` (class, line 37) `class MutationReport`
  - `_default_recipes` (function, line 81) `def _default_recipes()`
  - `MutationEngine` (class, line 104) `class MutationEngine`
  - `fallback_enabled` (function, line 409) `def fallback_enabled(payload)`
  - `_deploy_artifact_to_guest` (function, line 418) `def _deploy_artifact_to_guest(candidate, payload, recipe, log, machine)`
  - `run_windows_mutation_fallback` (function, line 460) `def run_windows_mutation_fallback(payload, tlog, sessions_dir, target, client_id)`
  - `to_mapping` (method, line 53) `def to_mapping(self)`
  - `matrix_rows` (method, line 69) `def matrix_rows(self)`
  - `__init__` (method, line 107) `def __init__(self)`
  - `_detection_surface` (method, line 128) `def _detection_surface(self, edr_name, payload)`
  - `_recipes` (method, line 148) `def _recipes(self, preferred, platform_hint)`
  - `_platform_hint` (method, line 172) `def _platform_hint(self, payload, edr_name, explicit)`
  - `run` (method, line 187) `def run(self)`
  - `_oracle` (method, line 312) `def _oracle(self, target, sessions_dir, payload, edr_name)`
  - `_llm_proposal` (method, line 322) `def _llm_proposal(self, previous, decision, index)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/beacon_mutation/matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/matrix.py), [`modules/beacon_mutation/oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/oracle.py), [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py), [`modules/beacon_mutation/surfaces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/surfaces.py)
- Imported by: [`cli/commands/beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py), [`modules/beacon_mutation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/__init__.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py), [`tests/test_beacon_mutation_instruments.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation_instruments.py)

## modules/beacon_mutation/surfaces.py
- Doc: Declarative detection-surface taxonomy for mutation recipe knobs.
- Layer: utility
- Language: py
- Symbols:
  - `recipe_change_surfaces` (function, line 68) `def recipe_change_surfaces(recipe)`
  - `recipe_affects_surface` (function, line 94) `def recipe_affects_surface(recipe, surface)`
- Depends on: [`modules/beacon_mutation/matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/matrix.py)
- Imported by: [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`tests/test_beacon_mutation_instruments.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation_instruments.py)
