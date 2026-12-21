# Subsystem: scripts (page 1 of 2)
Pages: [KB_scripts.md](Agent-KB_scripts), [KB_scripts_p2.md](Agent-KB_scripts_p2)

## scripts/__init__.py
- Doc: Repository-side maintenance scripts.
- Layer: utility
- Language: py

## scripts/addon_migration_audit.py
- Doc: Static audit that classifies CLI ``do_*`` commands for addon migration.
- Layer: data_access
- Language: py
- Symbols:
  - `CommandRecord` (class, line 62) `class CommandRecord`
  - `_logical_line_count` (function, line 83) `def _logical_line_count(node)`
  - `_call_name` (function, line 93) `def _call_name(call)`
  - `_format_source` (function, line 103) `def _format_source(node, source)`
  - `_module_string_constants` (function, line 112) `def _module_string_constants(tree)`
  - `_extract_category` (function, line 126) `def _extract_category(func, source, constants)`
  - `_first_shell_binary` (function, line 145) `def _first_shell_binary(call)`
  - `_runner_passes_line` (function, line 165) `def _runner_passes_line(call)`
  - `_param_key` (function, line 185) `def _param_key(subscript_or_call)`
  - `_count_shell_runners` (function, line 211) `def _count_shell_runners(node)`
  - `_uses_line` (function, line 220) `def _uses_line(func)`
  - `_is_single_runner_statement` (function, line 228) `def _is_single_runner_statement(func)`
  - `_has_branching` (function, line 248) `def _has_branching(func)`
  - `_analyse_function` (function, line 256) `def _analyse_function(func, source)`
  - `_classify` (function, line 316) `def _classify(facts, logical_lines)`
  - `_is_lossless_replace` (function, line 335) `def _is_lossless_replace(bucket, facts)`
  - `audit_module` (function, line 362) `def audit_module(path, shared_categories)`
  - `_shared_category_constants` (function, line 402) `def _shared_category_constants()`
  - `build_ledger` (function, line 410) `def build_ledger()`
  - `main` (function, line 430) `def main()`

## scripts/backfill_addon_os_trigger.py
- Doc: One-shot backfill: add ``os`` and ``trigger`` keys to every lazyaddon.
- Layer: utility
- Language: py
- Symbols:
  - `classify_os` (function, line 104) `def classify_os(filename)`
  - `known_trigger` (function, line 121) `def known_trigger(name)`
  - `render_trigger` (function, line 127) `def render_trigger(trigger)`
  - `patch` (function, line 141) `def patch(path)`
  - `main` (function, line 175) `def main()`

## scripts/broadcom_wps_drive.sh
- Doc: operator-side driver for the Broadcom 802.11 SDK detection toolkit.
- Layer: utility
- Language: sh
- Symbols:
  - `log` (function, line 53)
  - `warn` (function, line 54)
  - `die` (function, line 55)
  - `usage` (function, line 57)
  - `payload_value` (function, line 61)
  - `parse_flags` (function, line 81)
  - `detect_interface` (function, line 151)
  - `is_wireless` (function, line 162)
  - `apply_interface` (function, line 166)
  - `resolve_interface` (function, line 170)
  - `is_root` (function, line 190)
  - `have_sudo` (function, line 194)
  - `elevate` (function, line 200)
  - `interface_mode` (function, line 210)
  - `interface_up` (function, line 216)
  - `python_bin` (function, line 227)
  - `has_scapy` (function, line 231)
  - `do_monitor` (function, line 235)
  - `do_unmonitor` (function, line 247)
  - `ensure_monitor_mode` (function, line 259)
  - `run_fingerprint` (function, line 268)
  - `run_yara` (function, line 308)
  - `do_status` (function, line 325)
  - `do_doctor` (function, line 348)
  - `main` (function, line 404)

## scripts/capture_flask_evidence.py
- Doc: Capture authenticated Flask C2 screenshots for deployment evidence.
- Layer: utility
- Language: py
- Symbols:
  - `_sha256` (function, line 50) `def _sha256(path)`
  - `_free_port` (function, line 57) `def _free_port()`
  - `_prepare_workspace` (function, line 63) `def _prepare_workspace(workdir)`
  - `_load_monolith` (function, line 124) `def _load_monolith(workdir)`
  - `_route_candidates` (function, line 146) `def _route_candidates(app, sessions)`
  - `_slug` (function, line 196) `def _slug(route)`
  - `_save_bounded_png` (function, line 207) `def _save_bounded_png(raw, target)`
  - `_capture_routes` (function, line 228) `def _capture_routes(port, candidates, out_dir, max_height, only)`
  - `write_gallery_doc` (function, line 368) `def write_gallery_doc(out_dir, manifest, gallery_path)`
  - `main` (function, line 408) `def main(argv)`
- Depends on: [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py)

## scripts/check_claims.py
- Doc: Fail when a README capability claim has no linked evidence.
- Layer: utility
- Language: py
- Symbols:
  - `main` (function, line 30) `def main(argv)`
- Depends on: [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py)

## scripts/check_contract_manifest.py
- Doc: Verify that documented contracts still exist on disk.
- Layer: utility
- Language: py
- Symbols:
  - `ManifestConfig` (class, line 34) `class ManifestConfig`
  - `_top_level_names` (function, line 72) `def _top_level_names(path)`
  - `_module_path` (function, line 100) `def _module_path(module, config)`
  - `_dotted_symbol_exists` (function, line 112) `def _dotted_symbol_exists(token, config)`
  - `_iter_table_cells` (function, line 127) `def _iter_table_cells(text)`
  - `_extract_path_tokens` (function, line 138) `def _extract_path_tokens(text, config)`
  - `_resolve_reference` (function, line 154) `def _resolve_reference(token, config)`
  - `_collect_doc_imports` (function, line 163) `def _collect_doc_imports(text)`
  - `check_manifest` (function, line 176) `def check_manifest(config)`
  - `_extract_dotted_tokens` (function, line 209) `def _extract_dotted_tokens(text, config)`
  - `main` (function, line 229) `def main(argv)`
  - `__post_init__` (method, line 53) `def __post_init__(self)`
  - `_resolve` (method, line 58) `def _resolve(self, path)`
- Imported by: [`tests/test_contract_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_contract_manifest.py)

## scripts/check_dead_code.py
- Doc: AST dead-code detector for the LazyOwn repo.
- Layer: utility
- Language: py
- Symbols:
  - `Candidate` (class, line 89) `class Candidate`
  - `_excluded` (function, line 96) `def _excluded(path)`
  - `iter_py_files` (function, line 100) `def iter_py_files()`
  - `iter_surface_files` (function, line 104) `def iter_surface_files()`
  - `is_registered` (function, line 111) `def is_registered(node)`
  - `is_dynamic` (function, line 129) `def is_dynamic(name)`
  - `collect_candidates` (function, line 133) `def collect_candidates(tree, rel)`
  - `collect_identifiers` (function, line 151) `def collect_identifiers(tree)`
  - `main` (function, line 161) `def main()`
  - `visit_body` (function, line 136) `def visit_body(body, class_name)`

## scripts/check_freeze.py
- Doc: Freeze gate: fail when the framework surface grows during a freeze.
- Layer: utility
- Language: py
- Symbols:
  - `_live_counts` (function, line 35) `def _live_counts()`
  - `main` (function, line 52) `def main()`
- Imported by: [`tests/test_check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py)

## scripts/check_version_parity.py
- Doc: Version parity gate: version.json is the single source of truth.
- Layer: utility
- Language: py
- Symbols:
  - `_version_json` (function, line 29) `def _version_json()`
  - `_pyproject` (function, line 34) `def _pyproject()`
  - `_readme` (function, line 39) `def _readme()`
  - `_numeric` (function, line 45) `def _numeric(version)`
  - `_tags` (function, line 51) `def _tags()`
  - `main` (function, line 60) `def main()`

## scripts/ci_docker.sh
- Doc: run one CI command inside the LazyOwn sandbox image.
- Layer: utility
- Language: sh

## scripts/cov_ratchet.py
- Doc: Coverage ratchet: the CI coverage floor only ever moves up.
- Layer: utility
- Language: py
- Symbols:
  - `read_floor` (function, line 27) `def read_floor()`
  - `measured_total` (function, line 39) `def measured_total()`
  - `update_floor` (function, line 52) `def update_floor()`
  - `main` (function, line 61) `def main(argv)`

## scripts/dirtyinit_drive.sh
- Doc: operator-side driver for the DirtyInit Android root chain.
- Layer: utility
- Language: sh
- Symbols:
  - `log` (function, line 65)
  - `warn` (function, line 66)
  - `die` (function, line 67)
  - `payload_value` (function, line 69)
  - `parse_flags` (function, line 89)
  - `require_adb` (function, line 130)
  - `require_device` (function, line 134)
  - `find_sdk` (function, line 141)
  - `find_ndk` (function, line 152)
  - `find_build_tools` (function, line 166)
  - `find_android_jar` (function, line 173)
  - `find_ndk_clang` (function, line 185)
  - `find_java_tool` (function, line 201)
  - `pack_apk` (function, line 211)
  - `compile_activity` (function, line 255)
  - `do_build` (function, line 265)
  - `do_install` (function, line 329)
  - `do_launch` (function, line 340)
  - `tap_button` (function, line 348)
  - `do_auto` (function, line 382)
  - `do_extract` (function, line 393)
  - `do_stage` (function, line 402)
  - `do_run` (function, line 412)
  - `do_logs` (function, line 418)
  - `do_status` (function, line 423)
  - `do_doctor` (function, line 468)
  - `do_help` (function, line 525)
  - `main` (function, line 529)

## scripts/dispatch_sweep.py
- Doc: Dispatch sweep: drive every indexed command through the real shell.
- Layer: utility
- Language: py
- Symbols:
  - `_FakeResult` (class, line 50) `class _FakeResult`
  - `_StubExecutor` (class, line 78) `class _StubExecutor`
  - `_stub_environment` (function, line 113) `def _stub_environment()`
  - `_classify` (function, line 217) `def _classify(combined)`
  - `_dispatch_single` (function, line 238) `def _dispatch_single(command_name)`
  - `_sweep_isolated` (function, line 270) `def _sweep_isolated(names)`
  - `_sweep_names` (function, line 316) `def _sweep_names(start, limit, stride)`
  - `sweep` (function, line 348) `def sweep(start, limit, stride, isolated)`
  - `main` (function, line 435) `def main()`
  - `__init__` (method, line 51) `def __init__(self)`
  - `communicate` (method, line 59) `def communicate(input, timeout)`
  - `__enter__` (method, line 62) `def __enter__(self)`
  - `__exit__` (method, line 65) `def __exit__(self)`
  - `poll` (method, line 68) `def poll(self)`
  - `wait` (method, line 71) `def wait(self, timeout)`
  - `kill` (method, line 74) `def kill(self)`
  - `__init__` (method, line 79) `def __init__(self)`
  - `run` (method, line 82) `def run(self, command, env)`
  - `run_passthrough` (method, line 86) `def run_passthrough(self, command, env)`
  - `run_tee` (method, line 90) `def run_tee(self, command, env)`
  - `set_thread_timeout` (method, line 94) `def set_thread_timeout(self)`
  - `clear_thread_timeout` (method, line 97) `def clear_thread_timeout(self)`
  - `set_thread_stdin_devnull` (method, line 100) `def set_thread_stdin_devnull(self)`
  - `clear_thread_stdin_devnull` (method, line 103) `def clear_thread_stdin_devnull(self)`
  - `shutdown` (method, line 106) `def shutdown(self)`
  - `last_exit_code` (method, line 109) `def last_exit_code(self)`
  - `_eof_input` (function, line 120) `def _eof_input()`
  - `_fake_run` (function, line 131) `def _fake_run()`
  - `_no_exit` (function, line 144) `def _no_exit(code)`
  - `_dispatch` (function, line 380) `def _dispatch(command_name, results)`
  - `_FakeResponse` (class, line 196) `class _FakeResponse`
  - `json` (method, line 202) `def json()`
  - `iter_content` (method, line 205) `def iter_content(self)`
  - `raise_for_status` (method, line 209) `def raise_for_status()`
- Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/command_executor.py)

## scripts/docker_escape.sh
- Doc: docker.sock escape: privileged container with host root bind mount.
- Layer: utility
- Language: sh

## scripts/generate_sbom.py
- Doc: Generate a minimal CycloneDX SBOM from the pinned requirements files.
- Layer: utility
- Language: py
- Symbols:
  - `parse_requirement` (function, line 25) `def parse_requirement(line)`
  - `collect_components` (function, line 37) `def collect_components(with_ml)`
  - `project_version` (function, line 68) `def project_version()`
  - `build_sbom` (function, line 74) `def build_sbom(with_ml)`
  - `main` (function, line 92) `def main()`

## scripts/journal.py
- Doc: Read-before-you-write journal over GitHub Discussions.
- Layer: utility
- Language: py
- Symbols:
  - `JournalError` (class, line 48) `class JournalError(RuntimeError)`
  - `JournalConfig` (class, line 53) `class JournalConfig`
  - `_run_git` (function, line 90) `def _run_git(args)`
  - `_git_remote_slug` (function, line 114) `def _git_remote_slug()`
  - `_default_runner` (function, line 124) `def _default_runner(args)`
  - `Journal` (class, line 149) `class Journal`
  - `_build_parser` (function, line 245) `def _build_parser()`
  - `main` (function, line 264) `def main(argv)`
  - `from_git_remote` (method, line 71) `def from_git_remote(cls, remote, category)`
  - `_graphql` (method, line 163) `def _graphql(self, query, variables)`
  - `repo_id` (method, line 184) `def repo_id(self)`
  - `category_id` (method, line 192) `def category_id(self)`
  - `post` (method, line 206) `def post(self, title, body)`
  - `entries` (method, line 223) `def entries(self, limit)`
- Imported by: [`tests/test_journal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_journal.py)

## scripts/key.py
- Layer: utility
- Language: py
- Symbols:
  - `main` (function, line 10) `def main()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)

## scripts/lazy_hermes_ask.sh
- Doc: — detached Hermes task runner for LazyOwn.
- Layer: utility
- Language: sh

## scripts/lazy_llamacpp_serve.sh
- Doc: — idempotent llama.cpp server manager for LazyOwn.
- Layer: utility
- Language: sh
- Symbols:
  - `healthy` (function, line 33)

## scripts/lazy_llamacpp_setup.sh
- Doc: — one-time local LLM setup for LazyOwn users.
- Layer: infrastructure
- Language: sh
- Symbols:
  - `ask` (function, line 40)

## scripts/lazy_msf_lab.sh
- Doc: — Metasploitable2 smoke lab manager for LazyOwn.
- Layer: utility
- Language: sh

## scripts/lazy_opencode_config.py
- Doc: Patch operator agent configs to use the Lazy llama.cpp server.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_backup` (function, line 29) `def _backup(path)`
  - `_opencode_path` (function, line 36) `def _opencode_path()`
  - `_hermes_path` (function, line 41) `def _hermes_path()`
  - `patch_opencode` (function, line 46) `def patch_opencode(set_default, host)`
  - `patch_hermes` (function, line 93) `def patch_hermes(host)`
  - `main` (function, line 150) `def main(argv)`
- Imported by: [`skills/mcp_tools/opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/opencode_config.py)

## scripts/mcp_call.py
- Doc: Call one LazyOwn MCP tool over stdio and print its text content.
- Layer: utility
- Language: py
- Symbols:
  - `_ToolAnswer` (class, line 43) `class _ToolAnswer`
  - `_LoopSettings` (class, line 52) `class _LoopSettings`
  - `_server_command` (function, line 61) `def _server_command()`
  - `_parse_arguments` (function, line 80) `def _parse_arguments(raw)`
  - `_extract_answer` (function, line 100) `def _extract_answer(result)`
  - `_call_once` (function, line 116) `def _call_once(settings, command)`
  - `_build_parser` (function, line 152) `def _build_parser()`
  - `main` (function, line 173) `def main(argv)`
  - `__init__` (method, line 46) `def __init__(self, text, is_error)`

## scripts/mutate.sh
- Doc: Mutation gate for LazyOwn.
- Layer: utility
- Language: sh
- Symbols:
  - `runners` (function, line 29)
  - `changed_sources` (function, line 33)
  - `usage` (function, line 40)

## scripts/mutation_gate.py
- Doc: Consolidated mutation gate for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `discover_runners` (function, line 25) `def discover_runners()`
  - `run_runner` (function, line 34) `def run_runner(path, timeout_s)`
  - `main` (function, line 63) `def main(argv)`

## scripts/parametrize_corpus.py
- Doc: Mine ``@pytest.mark.parametrize`` tables into a differential corpus.
- Layer: utility
- Language: py
- Symbols:
  - `_literal` (function, line 32) `def _literal(node, constants)`
  - `_module_constants` (function, line 50) `def _module_constants(tree)`
  - `_parametrize_rows` (function, line 77) `def _parametrize_rows(fn, constants)`
  - `_substitute` (function, line 113) `def _substitute(node, bindings, constants)`
  - `_repo_functions` (function, line 136) `def _repo_functions(tree)`
  - `_call_args` (function, line 153) `def _call_args(value, bindings, constants, repo)`
  - `_resolve_side` (function, line 178) `def _resolve_side(node, env, bindings, constants, repo)`
  - `_guard_verdict` (function, line 210) `def _guard_verdict(test, bindings)`
  - `_replace_names` (function, line 233) `def _replace_names(node, bindings)`
  - `_assert_witnesses` (function, line 257) `def _assert_witnesses(fn, bindings, repo, constants)`
  - `mine` (function, line 346) `def mine(tests_dir)`
  - `main` (function, line 397) `def main()`
  - `visit` (function, line 286) `def visit(stmts)`
  - `record` (function, line 308) `def record(stmt)`

## scripts/patch_playbook_atomic_ids.py
- Doc: Patch APT playbooks: replace placeholder atomic_ids with real technique_ids.
- Layer: utility
- Language: py

## scripts/pi_qwen_setup.sh
- Doc: idempotent bootstrap for the pi_qwen lazyaddon.
- Layer: infrastructure
- Language: sh

## scripts/publish_wiki.sh
- Doc: Publish LazyOwn documentation to the GitHub wiki.
- Layer: utility
- Language: sh
- Symbols:
  - `log` (function, line 37)
  - `fail` (function, line 38)
  - `write_home` (function, line 58)
  - `write_installation` (function, line 92)
  - `write_c2_api` (function, line 150)
  - `write_plugins` (function, line 174)
  - `write_sidebar` (function, line 188)
  - `write_footer` (function, line 207)

## scripts/pwntomate.py
- Doc: This software must not be used by military or secret service organisations.
- Layer: utility
- Language: py
- Symbols:
  - `_build_substitutions` (function, line 129) `def _build_substitutions(host_addr, port, toolname_value, basedir_value, tunnel)`
  - `_fix_sessions_owner` (function, line 159) `def _fix_sessions_owner()`
  - `_run_tool` (function, line 219) `def _run_tool(cmd)`
- Depends on: [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/security_sanitizers.py)

## scripts/self_red_team.sh
- Doc: Self-red-team: run the crown-jewel regression suites plus the honesty lint and a mutation smoke.
- Layer: utility
- Language: sh
- Symbols:
  - `run` (function, line 12)

## scripts/setup_hermes_mcp.sh
- Doc: — register LazyOwn MCP server in Hermes Agent config Usage: bash scripts/setup_hermes_mcp.sh...
- Layer: infrastructure
- Language: sh

## scripts/smoke_onboarding.sh
- Doc: Smoke test for the 5-minute onboarding path.
- Layer: utility
- Language: sh
- Symbols:
  - `check` (function, line 8)

## scripts/stage_probofs_bofs.sh
- Doc: Stage the probofs BOF objects into the LazyOwn delivery layout.
- Layer: utility
- Language: sh

## scripts/sync_doc_stats.py
- Doc: Sync documentation numbers with the live codebase — single source of truth.
- Layer: utility
- Language: py
- Symbols:
  - `canonical_command_count` (function, line 108) `def canonical_command_count(root)`
  - `project_version` (function, line 121) `def project_version(root)`
  - `generated_mcp_tool_count` (function, line 130) `def generated_mcp_tool_count(root)`
  - `measure_stats` (function, line 164) `def measure_stats(root)`
  - `render` (function, line 197) `def render(template, stats)`
  - `sync` (function, line 202) `def sync(check, stats, root)`
  - `main` (function, line 226) `def main()`
- Imported by: [`scripts/top_tier_check.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/top_tier_check.py)

## scripts/test_bdd.sh
- Doc: Behavior-driven (BDD) suite gate for LazyOwn.
- Layer: testing
- Language: sh
- Symbols:
  - `bdd_modules` (function, line 33)
  - `changed_tests` (function, line 37)

## scripts/testmeneitor.py
- Layer: testing
- Language: py
- Symbols:
  - `extract_functions` (function, line 13) `def extract_functions(script_path)`
  - `run_tests_with_script` (function, line 30) `def run_tests_with_script(script_path, functions)`
  - `run_command_with_timeout` (function, line 54) `def run_command_with_timeout(command, timeout)`
  - `run_tests_with_bash` (function, line 80) `def run_tests_with_bash(script_path, functions)`
  - `TestFunctions` (class, line 35) `class TestFunctions(TestCase)`

## scripts/top_tier_check.py
- Doc: Top-tier hygiene audit for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `fail` (function, line 25) `def fail(message)`
  - `ok` (function, line 30) `def ok(message)`
  - `count_cli_commands` (function, line 34) `def count_cli_commands()`
  - `count_mcp_tools` (function, line 44) `def count_mcp_tools()`
  - `count_addons` (function, line 54) `def count_addons()`
  - `check_versions` (function, line 58) `def check_versions()`
  - `check_doc_counts` (function, line 76) `def check_doc_counts(commands, mcp, addons)`
  - `check_tracked_secrets` (function, line 87) `def check_tracked_secrets()`
  - `check_release_inputs` (function, line 114) `def check_release_inputs()`
  - `main` (function, line 122) `def main()`
- Depends on: [`scripts/sync_doc_stats.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/sync_doc_stats.py)

## scripts/update_apt_atomic_ids.py
- Doc: Update APT playbooks with real Atomic Red Team test IDs.
- Layer: utility
- Language: py
- Symbols:
  - `build_technique_index` (function, line 22) `def build_technique_index(atomics_path)`
  - `update_playbooks` (function, line 46) `def update_playbooks(index, playbook_dir)`


Next: [KB_scripts_p2.md](Agent-KB_scripts_p2)
