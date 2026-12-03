# Subsystem: modules (page 8 of 20)
Previous: [KB_modules_p7.md](Agent-KB_modules_p7)

## modules/golden_path.py
- Doc: Deterministic attack-path solver over the LazyOwn world model.
- Layer: utility
- Language: py
- Symbols:
  - `_host_node` (function, line 66) `def _host_node(ip)`
  - `_bare` (function, line 78) `def _bare(node)`
  - `_label` (function, line 97) `def _label(node)`
  - `_action_for` (function, line 113) `def _action_for(relation)`
  - `_cost_for_relation` (function, line 135) `def _cost_for_relation(relation, weight)`
  - `build_edges` (function, line 155) `def build_edges(snapshot)`
  - `_source_hosts` (function, line 227) `def _source_hosts(snapshot)`
  - `_diijkstra` (function, line 244) `def _diijkstra(adjacency, source)`
  - `resolve_paths` (function, line 276) `def resolve_paths(snapshot, top_k, source)`
  - `build` (function, line 351) `def build(world_model_path, top_k, sessions_dir)`
  - `_persist` (function, line 382) `def _persist(result, sessions_dir)`
  - `load_artifact` (function, line 402) `def load_artifact(sessions_dir)`
  - `priority_for` (function, line 419) `def priority_for(cost)`
  - `push_objectives` (function, line 434) `def push_objectives(paths, store_path)`
  - `_add` (function, line 167) `def _add(src, dst, relation, weight, evidence, cost)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py)

## modules/gpo_abuse.py
- Doc: GPO abuse module — Group Policy Object manipulation for AD persistence and privilege escalation.
- Layer: utility
- Language: py
- Symbols:
  - `GPOInfo` (class, line 54) `class GPOInfo`
  - `GPOAbusePlan` (class, line 83) `class GPOAbusePlan`
  - `GPOAbuseEngine` (class, line 105) `class GPOAbuseEngine`
  - `__init__` (method, line 118) `def __init__(self, domain, dc_ip)`
  - `parse_gpo_list` (method, line 124) `def parse_gpo_list(self, raw_gpo_output)`
  - `parse_bloodhound_gpos` (method, line 160) `def parse_bloodhound_gpos(self, bloodhound_nodes)`
  - `plan_scheduled_task` (method, line 182) `def plan_scheduled_task(self, gpo, command, task_name)`
  - `plan_startup_script` (method, line 208) `def plan_startup_script(self, gpo, script_content, script_name)`
  - `plan_logon_script` (method, line 238) `def plan_logon_script(self, gpo, command)`
  - `plan_local_admin_addition` (method, line 266) `def plan_local_admin_addition(self, gpo, username, group)`
  - `plan_wmi_filter_abuse` (method, line 293) `def plan_wmi_filter_abuse(self, gpo, wmi_query)`
  - `plan_registry_preference` (method, line 322) `def plan_registry_preference(self, gpo, registry_path, value_name, value_data, value_type)`
  - `plan_service_installation` (method, line 356) `def plan_service_installation(self, gpo, service_name, binary_path)`
  - `generate_all_plans` (method, line 382) `def generate_all_plans(self, command, username)`
  - `detect_risky_gpos` (method, line 406) `def detect_risky_gpos(self)`
  - `summary` (method, line 434) `def summary(self)`
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py)

## modules/guard_rules.py
- Doc: Seeded guard rules that arm the planner filter before any attribution data.
- Layer: business_logic
- Language: py
- Symbols:
  - `_default_rules` (function, line 68) `def _default_rules()`
  - `_parse_override` (function, line 73) `def _parse_override(raw)`
  - `_tokenize` (function, line 103) `def _tokenize(command)`
  - `_unwrap` (function, line 111) `def _unwrap(tokens)`
  - `_rm_is_destructive` (function, line 143) `def _rm_is_destructive(tokens)`
  - `_dd_is_destructive` (function, line 183) `def _dd_is_destructive(tokens)`
  - `GuardRules` (class, line 188) `class GuardRules`
  - `guard_rules` (function, line 288) `def guard_rules(task_id)`
  - `__init__` (method, line 197) `def __init__(self, task_id, base_dir, override)`
  - `_assemble` (method, line 212) `def _assemble(self, override)`
  - `_read_config_override` (method, line 223) `def _read_config_override()`
  - `_serialised` (method, line 232) `def _serialised(self)`
  - `_persist_once` (method, line 237) `def _persist_once(self)`
  - `blocked_verbs` (method, line 252) `def blocked_verbs(self)`
  - `blocks_command` (method, line 256) `def blocks_command(self, command)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/atomic_store.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py)
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`tests/test_guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_guard_rules.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_mode.py)

## modules/gui_askpass.sh
- Doc: — SUDO_ASKPASS helper for LazyOwn MCP  Used by: sudo -A <script>  (set SUDO_ASKPASS to this...
- Layer: utility
- Language: sh
- Symbols:
  - `has` (function, line 22)
  - `try_zenity` (function, line 24)
  - `try_yad` (function, line 28)
  - `try_ssh_askpass` (function, line 33)
  - `try_kdialog` (function, line 40)

## modules/gym_cleanup.py
- Doc: Gym machine cleanup on LazyOwn exit.
- Layer: utility
- Language: py
- Symbols:
  - `cleanup_enabled` (function, line 28) `def cleanup_enabled()`
  - `cleanup_gym_machines` (function, line 44) `def cleanup_gym_machines(verbose)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py)
- Imported by: [`cli/session_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/session_lifecycle.py), [`tests/test_gym_cleanup_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cleanup_policy.py), [`tests/test_gym_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_lifecycle.py)

## modules/gym_matrix_runner.py
- Doc: Ordered Metasploitable 2 gym matrix runner.
- Layer: utility
- Language: py
- Symbols:
  - `_catalogue` (function, line 36) `def _catalogue(catalogue)`
  - `plan_matrix` (function, line 49) `def plan_matrix(target, sessions_dir, only, top_k, catalogue)`
  - `run_matrix` (function, line 104) `def run_matrix(target)`
  - `_stats` (function, line 228) `def _stats(runs)`
  - `_persist` (function, line 244) `def _persist(summary_result, sessions_dir)`
  - `load_matrix` (function, line 260) `def load_matrix(sessions_dir)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/chain_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_facts.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_runner.py)

## modules/gym_registry.py
- Doc: Gym definitions and persistent run state.
- Layer: utility
- Language: py
- Symbols:
  - `_yaml_module` (function, line 85) `def _yaml_module()`
  - `slugify` (function, line 92) `def slugify(value)`
  - `validate_definition` (function, line 110) `def validate_definition(data, filename)`
  - `definition_path` (function, line 155) `def definition_path(gym_id, directory)`
  - `_read_yaml` (function, line 178) `def _read_yaml(path)`
  - `_normalize_definition` (function, line 188) `def _normalize_definition(data)`
  - `load_definitions` (function, line 207) `def load_definitions(directory)`
  - `scan_definitions` (function, line 239) `def scan_definitions(directory)`
  - `_write_yaml` (function, line 282) `def _write_yaml(path, data)`
  - `create_definition` (function, line 300) `def create_definition(gym_id)`
  - `update_definition_yaml` (function, line 369) `def update_definition_yaml(gym_id, text, directory)`
  - `delete_definition` (function, line 402) `def delete_definition(gym_id, directory)`
  - `_empty_state` (function, line 442) `def _empty_state()`
  - `_world_model` (function, line 447) `def _world_model()`
  - `_sanitize_state` (function, line 454) `def _sanitize_state(raw)`
  - `normalize_operator` (function, line 495) `def normalize_operator(value)`
  - `read_state` (function, line 501) `def read_state()`
  - `write_state` (function, line 520) `def write_state(state)`
  - `_merge_legacy` (function, line 532) `def _merge_legacy(state)`
  - `_next_run_id` (function, line 569) `def _next_run_id(state)`
  - `start_run` (function, line 579) `def start_run(challenge_id, definitions)`
  - `_matches` (function, line 625) `def _matches(run, selector)`
  - `get_active_runs` (function, line 637) `def get_active_runs(selector, operator)`
  - `select_run` (function, line 663) `def select_run(selector)`
  - `stop_runs` (function, line 695) `def stop_runs(selector)`
  - `pop_run` (function, line 724) `def pop_run(selector)`
  - `state_summary` (function, line 751) `def state_summary()`
  - `new_run_token` (function, line 761) `def new_run_token()`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/orchestrator_assets_tabs.py), [`tests/test_gym_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cli.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_php2shell_poc_addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_poc_addons.py), [`tests/test_winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_winbox_gym.py)

## modules/gym_winbox_runner.py
- Doc: Ordered WinBox gym matrix runner.
- Layer: utility
- Language: py
- Symbols:
  - `plan_matrix` (function, line 21) `def plan_matrix(target, sessions_dir, only, top_k)`
  - `run_matrix` (function, line 51) `def run_matrix(target)`
  - `report` (function, line 118) `def report(sessions_dir)`
  - `chain_available` (function, line 130) `def chain_available(vuln_id)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_registry.py)

## modules/harness.py
- Doc: Deterministic harness gate for the LazyOwn loop.
- Layer: utility
- Language: py
- Symbols:
  - `harness_enabled` (function, line 30) `def harness_enabled()`
  - `gate` (function, line 65) `def gate(name)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_opencode.py)

## modules/hash_cracker.py
- Doc: Hash cracking pipeline — John the Ripper and Hashcat integration.
- Layer: utility
- Language: py
- Symbols:
  - `CrackResult` (class, line 155) `class CrackResult`
  - `HashIdentifier` (class, line 168) `class HashIdentifier`
  - `HashCracker` (class, line 179) `class HashCracker`
  - `crack_secretsdump_output` (function, line 616) `def crack_secretsdump_output(filepath, wordlist, rhost)`
  - `__init__` (method, line 192) `def __init__(self, wordlist, rules, use_hashcat, timeout)`
  - `_resolve_wordlist` (method, line 206) `def _resolve_wordlist(self)`
  - `identify` (method, line 214) `def identify(self, line)`
  - `identify_file` (method, line 301) `def identify_file(self, filepath)`
  - `crack_file` (method, line 323) `def crack_file(self, filepath, wordlist, hash_types)`
  - `import_to_db` (method, line 379) `def import_to_db(self, results, rhost, workspace_name)`
  - `import_to_world_model` (method, line 427) `def import_to_world_model(self, results, host)`
  - `_crack_batch_hashcat` (method, line 456) `def _crack_batch_hashcat(self, idents, hash_type, fmt_info, wordlist)`
  - `_crack_batch_john` (method, line 526) `def _crack_batch_john(self, idents, hash_type, fmt_info, wordlist)`
  - `_parse_hashcat_output` (method, line 592) `def _parse_hashcat_output(stdout, stderr, original)`
  - `_parse_john_show` (method, line 607) `def _parse_john_show(show_output, original)`
  - `_hash_only` (function, line 465) `def _hash_only(ident)`
- Depends on: [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/defaults.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/db.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/security.py), [`modules/crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/crack_consumer.py), [`tests/test_crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_crack_consumer.py), [`tests/test_hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hash_cracker.py)

## modules/hive_invoke.py
- Doc: modules/hive_invoke.py
- Layer: utility
- Language: py
- Symbols:
  - `_get_toposwarm` (function, line 50) `def _get_toposwarm()`
  - `_find_claude` (function, line 114) `def _find_claude()`
  - `_parse_argv` (function, line 119) `def _parse_argv(argv)`
  - `_run_print_mode` (function, line 149) `def _run_print_mode(prompt, effort, claude_bin)`
  - `_run_interactive_mode` (function, line 171) `def _run_interactive_mode(prompt, effort, claude_bin)`
  - `_run_toposwarm_mode` (function, line 204) `def _run_toposwarm_mode(prompt, effort, bridge)`
  - `main` (function, line 254) `def main(argv)`
- Depends on: [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/toposwarm_bridge.py)

## modules/honeytokens.py
- Doc: Honeytokens: fake credential tripwires that alert on first touch.
- Layer: utility
- Language: py
- Symbols:
  - `_install_seed` (function, line 61) `def _install_seed()`
  - `_kind_seed` (function, line 102) `def _kind_seed(kind)`
  - `_seed_for` (function, line 117) `def _seed_for(kind)`
  - `_seed_hex` (function, line 143) `def _seed_hex(kind, length)`
  - `_seed_b64` (function, line 156) `def _seed_b64(kind, length)`
  - `_hostname` (function, line 171) `def _hostname()`
  - `_fake_aws_credentials` (function, line 181) `def _fake_aws_credentials()`
  - `_fake_kubeconfig` (function, line 199) `def _fake_kubeconfig()`
  - `_fake_ssh_key` (function, line 229) `def _fake_ssh_key()`
  - `_fake_credentials_txt` (function, line 256) `def _fake_credentials_txt()`
  - `_fake_api_env` (function, line 268) `def _fake_api_env()`
  - `_fake_spn_manifest` (function, line 279) `def _fake_spn_manifest()`
  - `token_id` (function, line 302) `def token_id(kind, path)`
  - `_root` (function, line 316) `def _root(config)`
  - `content_for` (function, line 324) `def content_for(kind)`
  - `build_tokens` (function, line 337) `def build_tokens(config)`
  - `_manifest` (function, line 369) `def _manifest()`
  - `_save_manifest` (function, line 377) `def _save_manifest(manifest)`
  - `plant` (function, line 387) `def plant(config)`
  - `planted_tokens` (function, line 444) `def planted_tokens()`
  - `remove` (function, line 450) `def remove(config)`
  - `HoneyWatcher` (class, line 506) `class HoneyWatcher`
  - `shared_watcher` (function, line 600) `def shared_watcher()`
  - `status` (function, line 609) `def status()`
  - `__init__` (method, line 514) `def __init__(self)`
  - `running` (method, line 520) `def running(self)`
  - `_paths_now` (method, line 524) `def _paths_now(self)`
  - `_on_event` (method, line 528) `def _on_event(self, event)`
  - `start` (method, line 544) `def start(self)`
  - `stop` (method, line 582) `def stop(self)`
  - `_TripwireHandler` (class, line 563) `class _TripwireHandler(FileSystemEventHandler)`
  - `on_any_event` (method, line 564) `def on_any_event(self, event)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py), [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/deception_alerts.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py)
- Imported by: [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_deception_layers.py)

## modules/hostdiscover.sh
- Layer: utility
- Language: sh
- Symbols:
  - `extract_ips_from_arp` (function, line 21)
  - `extract_listening_ips_from_netstat` (function, line 26)

## modules/hunt_verify.py
- Doc: Evidence verdict verification for hunting and chain stages.
- Layer: utility
- Language: py
- Symbols:
  - `EventRecord` (class, line 48) `class EventRecord`
  - `StageSpec` (class, line 60) `class StageSpec`
  - `Observation` (class, line 73) `class Observation`
  - `StageAssessment` (class, line 85) `class StageAssessment`
  - `Verification` (class, line 116) `class Verification`
  - `_unique` (function, line 138) `def _unique(values)`
  - `field_present` (function, line 150) `def field_present(fields, field_name)`
  - `_field_present` (function, line 170) `def _field_present(event, field_name)`
  - `_scalar_present` (function, line 175) `def _scalar_present(value)`
  - `_stage_matches` (function, line 186) `def _stage_matches(spec, event)`
  - `validate_specs` (function, line 195) `def validate_specs(specs)`
  - `verify_stages` (function, line 230) `def verify_stages(specs, observations, events, scope_covered)`
  - `_assess_stage` (function, line 308) `def _assess_stage(spec, observations, events, complete, warnings)`
  - `to_dict` (method, line 99) `def to_dict(self)`
  - `chain_proven` (method, line 124) `def chain_proven(self)`
  - `to_dict` (method, line 128) `def to_dict(self)`
- Imported by: [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_runner.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/defense_stages.py), [`tests/test_hunt_verify.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hunt_verify.py)

## modules/ia_code_analysis.py
- Doc: CodeAnalyzer: Analyzes source code in a directory and its subdirectories.
- Layer: utility
- Language: py
- Symbols:
  - `CodeAnalyzer` (class, line 28) `class CodeAnalyzer`
  - `analyze_with_deepseek` (function, line 66) `def analyze_with_deepseek(code_content, file_path, mode)`
  - `save_results_to_json` (function, line 123) `def save_results_to_json(results, file_path)`
  - `start_analysis` (function, line 169) `def start_analysis(code_dir, mode)`
  - `parse_args` (function, line 178) `def parse_args()`
  - `__init__` (method, line 33) `def __init__(self, mode)`
  - `analyze_directory` (method, line 37) `def analyze_directory(self, directory)`
  - `analyze_code_file` (method, line 49) `def analyze_code_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py)

## modules/ia_logs_analysis.py
- Doc: Author: Your Name Email: youremail@example.com Creation Date: 10/06/2024 License: AGPL v3...
- Layer: utility
- Language: py
- Symbols:
  - `LogFileHandler` (class, line 54) `class LogFileHandler(FileSystemEventHandler)`
  - `analyze_with_deepseek` (function, line 94) `def analyze_with_deepseek(log_content, mode)`
  - `start_monitoring` (function, line 147) `def start_monitoring(log_dir, mode)`
  - `parse_args` (function, line 168) `def parse_args()`
  - `__init__` (method, line 59) `def __init__(self, mode)`
  - `on_modified` (method, line 64) `def on_modified(self, event)`
  - `analyze_log_file` (method, line 75) `def analyze_log_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py)

## modules/ia_network_analysis.py
- Doc: Autor: grisun0 Fecha de creación: 30/01/2025 Licencia: AGPL v3  Descripción: Bot de monitoreo de...
- Layer: utility
- Language: py
- Symbols:
  - `analyze_with_deepseek` (function, line 39) `def analyze_with_deepseek(packet_info, mode)`
  - `packet_callback` (function, line 91) `def packet_callback(packet, mode)`
  - `start_monitoring` (function, line 130) `def start_monitoring(interface, timeout, mode)`
  - `parse_args` (function, line 154) `def parse_args()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py)

## modules/img2bin.py
- Layer: utility
- Language: py
- Symbols:
  - `imagen_a_binario` (function, line 7) `def imagen_a_binario(imagen_input, binario_output, block_size)`
  - `main` (function, line 43) `def main()`

## modules/intel_fusion.py
- Doc: Sessions attack-intel fusion: data -> information -> intelligence.
- Layer: utility
- Language: py
- Symbols:
  - `_ad_high_value` (function, line 125) `def _ad_high_value(kind, label, properties)`
  - `_service_cve_matches` (function, line 180) `def _service_cve_matches(service_name, version_text, svc)`
  - `_extract_cve_id` (function, line 230) `def _extract_cve_id(vuln)`
  - `_ad_properties` (function, line 239) `def _ad_properties(raw)`
  - `_ad_domain` (function, line 253) `def _ad_domain(properties, label)`
  - `_fuse_bloodhound` (function, line 266) `def _fuse_bloodhound(world, nodes, add_node, add_edge, tag_source, c2_id)`
  - `_family_color` (function, line 551) `def _family_color(name)`
  - `node_id` (function, line 562) `def node_id(kind, value)`
  - `_load_json` (function, line 568) `def _load_json(path, default)`
  - `_read_lines` (function, line 578) `def _read_lines(path, limit)`
  - `_host_mentions` (function, line 595) `def _host_mentions(text)`
  - `_file_pagerank` (function, line 600) `def _file_pagerank(ids, pairs, alpha, max_iter, tol)`
  - `build_intel_graph` (function, line 630) `def build_intel_graph(sessions_dir, est_cap, campaign)`
  - `_node_doc` (function, line 959) `def _node_doc(node)`
  - `_symbol_list` (function, line 988) `def _symbol_list(node)`
  - `_enrich_readmenator_fields` (function, line 1009) `def _enrich_readmenator_fields(nodes, edges)`
  - `group_colors` (function, line 1137) `def group_colors(graph)`
  - `page_settings` (function, line 1153) `def page_settings(graph)`
  - `build_analytics` (function, line 1210) `def build_analytics(graph, summary)`
  - `_fibonacci_sphere` (function, line 1245) `def _fibonacci_sphere(count)`
  - `_split_caps` (function, line 1261) `def _split_caps(labels, sizes, points, lattice, out)`
  - `_unit` (function, line 1290) `def _unit(vec)`
  - `build_bundle_payload` (function, line 1298) `def build_bundle_payload(graph)`
  - `bundle_settings` (function, line 1417) `def bundle_settings(graph)`
  - `assign_layout` (function, line 1448) `def assign_layout(graph, mode)`
  - `_score_lines` (function, line 1513) `def _score_lines(host_value, detail)`
  - `_svg_text` (function, line 1551) `def _svg_text(value)`
  - `_svg_attr` (function, line 1558) `def _svg_attr(value)`
  - `_svg_rank` (function, line 1563) `def _svg_rank(node)`
  - `svg_selection` (function, line 1574) `def svg_selection(graph, cap_nodes)`
  - `_svg_place` (function, line 1592) `def _svg_place(ids)`
  - `_svg_host_of` (function, line 1609) `def _svg_host_of(node)`
  - `relations_svg` (function, line 1614) `def relations_svg(graph, cap_nodes)`
  - `_recency_lines` (function, line 1686) `def _recency_lines(sessions_dir, host_value)`
  - `_ghost_lines` (function, line 1704) `def _ghost_lines(sessions_dir, host_value)`
  - `write_summary` (function, line 1721) `def write_summary(graph, sessions_dir)`
  - `add_node` (function, line 647) `def add_node(kind, value, label)`
  - `add_edge` (function, line 665) `def add_edge(src, dst, kind, evidence, weight, color)`
  - `tag_source` (function, line 688) `def tag_source(nid, source)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bloodhound_ingest.py), [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/estorides_fusion.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/finding_lifecycle.py), [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cve_feed.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_heat.py), [`modules/lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_world_diff.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/attack_surface3d.py), [`modules/sinks/intel_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/intel_graph.py), [`modules/world_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_graph.py), [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_asset_gate.py), [`tests/test_attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_attack_surface3d.py), [`tests/test_cve_pipeline.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_cve_pipeline.py), [`tests/test_intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_intel_fusion.py), [`tests/test_world_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_world_graph.py)

## modules/intelligence_engine.py
- Doc: IntelligenceEngine — unified collection→analysis→intelligence pipeline.
- Layer: utility
- Language: py
- Symbols:
  - `IntelligenceConfig` (class, line 58) `class IntelligenceConfig`
  - `CollectedFact` (class, line 79) `class CollectedFact`
  - `IntelligenceAssessment` (class, line 94) `class IntelligenceAssessment`
  - `CounterIntelFinding` (class, line 109) `class CounterIntelFinding`
  - `IntelligenceEngine` (class, line 120) `class IntelligenceEngine`
  - `get_intelligence_engine` (function, line 1132) `def get_intelligence_engine(config)`
  - `__init__` (method, line 143) `def __init__(self, config)`
  - `_newest_scan_xml_with_versions` (method, line 154) `def _newest_scan_xml_with_versions(self, target)`
  - `_xml_scan_weight` (method, line 177) `def _xml_scan_weight(self, xml_path)`
  - `_xml_has_versions` (method, line 193) `def _xml_has_versions(self, xml_path)`
  - `collect_from_scan` (method, line 197) `def collect_from_scan(self, target)`
  - `_collect_from_scan_xml` (method, line 243) `def _collect_from_scan_xml(self, xml_path, target)`
  - `collect_from_tool` (method, line 332) `def collect_from_tool(self, output, tool, host)`
  - `collect_from_estorides` (method, line 369) `def collect_from_estorides(self, target)`
  - `collect_from_nuclei` (method, line 411) `def collect_from_nuclei(self, target)`
  - `collect_from_yara` (method, line 453) `def collect_from_yara(self, target_path)`
  - `collect_from_factstore` (method, line 492) `def collect_from_factstore(self)`
  - `analyze` (method, line 593) `def analyze(self)`
  - `_correlate_services_to_vulns` (method, line 610) `def _correlate_services_to_vulns(self)`
  - `_match_vulns_versioned` (method, line 655) `def _match_vulns_versioned(self, fact)`
  - `_legacy_match_rows` (method, line 685) `def _legacy_match_rows(self, fact)`
  - `_match_known_vulns` (method, line 714) `def _match_known_vulns(fact)`
  - `_correlate_creds_to_hosts` (method, line 742) `def _correlate_creds_to_hosts(self)`
  - `_correlate_domains_to_infrastructure` (method, line 765) `def _correlate_domains_to_infrastructure(self)`
  - `_rank_targets` (method, line 781) `def _rank_targets(self)`
  - `_detect_killchain_gaps` (method, line 821) `def _detect_killchain_gaps(self)`
  - `produce_intelligence` (method, line 862) `def produce_intelligence(self)`
  - `_map_category_to_mitre` (method, line 877) `def _map_category_to_mitre(category)`
  - `produce_counter_intelligence` (method, line 892) `def produce_counter_intelligence(self)`
  - `disseminate` (method, line 942) `def disseminate(self)`
  - `run_full_cycle` (method, line 1046) `def run_full_cycle(self, target)`
  - `get_intel_report` (method, line 1075) `def get_intel_report(self)`
  - `_is_placeholder` (method, line 1126) `def _is_placeholder(value)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/estorides_importer.py), [`modules/factsio.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/factsio.py), [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/integrations/nuclei_bridge.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/integrations/nuclei_parser.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_heat.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/obs_parser.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`modules/yara_scanner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/yara_scanner.py)
- Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mcp_bridge.py), [`tests/test_intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_intelligence_engine.py), [`tests/test_single_source_of_truth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_single_source_of_truth.py)

## modules/intercept.py
- Doc: User-configurable tool-call interception layer with human-in-loop approvals.
- Layer: utility
- Language: py
- Symbols:
  - `InterceptAction` (class, line 21) `class InterceptAction(StrEnum)`
  - `InterceptConfig` (class, line 33) `class InterceptConfig`
  - `InterceptRule` (class, line 50) `class InterceptRule`
  - `PendingApproval` (class, line 77) `class PendingApproval`
  - `InterceptVerdict` (class, line 92) `class InterceptVerdict`
  - `builtin_rules` (function, line 101) `def builtin_rules()`
  - `scope_blocked` (function, line 154) `def scope_blocked(target)`
  - `observe_post_tool` (function, line 167) `def observe_post_tool(output)`
  - `Interceptor` (class, line 177) `class Interceptor`
  - `Guard` (class, line 283) `class Guard`
  - `__post_init__` (method, line 61) `def __post_init__(self)`
  - `matches` (method, line 68) `def matches(self, tool, command)`
  - `__init__` (method, line 180) `def __init__(self, rules, ask_timeout_sec, timeout_action)`
  - `rules` (method, line 198) `def rules(self)`
  - `add_rule` (method, line 203) `def add_rule(self, rule)`
  - `remove_rule` (method, line 209) `def remove_rule(self, pattern)`
  - `evaluate` (method, line 218) `def evaluate(self, tool, command)`
  - `decide` (method, line 248) `def decide(self, approval_id, decision)`
  - `pending_approvals` (method, line 262) `def pending_approvals(self)`
  - `approval_status` (method, line 277) `def approval_status(self, approval_id)`
  - `__init__` (method, line 286) `def __init__(self, interceptor)`
  - `interceptor` (method, line 294) `def interceptor(self)`
  - `check` (method, line 298) `def check(self, tool, command)`
  - `observe` (method, line 314) `def observe(self, output, source)`
  - `record_failure` (method, line 323) `def record_failure(self, source)`
  - `audit_log` (method, line 328) `def audit_log(self, limit)`
  - `attribution` (method, line 333) `def attribution(self)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/enum.py)
- Imported by: [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/daemon_ctl.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/objective_bootstrap.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`tests/test_engage_gates.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_engage_gates.py), [`tests/test_lazy_parity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_parity.py), [`tests/test_loop_post_signal.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_post_signal.py), [`tests/test_safety_gates.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safety_gates.py)

## modules/internal_discover.sh
- Layer: utility
- Language: sh

## modules/iptables_portforward.sh
- Layer: utility
- Language: sh
- Symbols:
  - `display_usage` (function, line 29)

## modules/jsonl_tail.py
- Doc: Incremental JSONL reader shared by the monitor TUI and the loop runner.
- Layer: utility
- Language: py
- Symbols:
  - `JsonlTail` (class, line 14) `class JsonlTail`
  - `__init__` (method, line 17) `def __init__(self, path)`
  - `read_new` (method, line 22) `def read_new(self, limit)`
- Imported by: [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_orchestrator.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py)

## modules/jwtexploit.py
- Layer: utility
- Language: py

## modules/k8s_attacks.py
- Doc: Kubernetes attack module — RBAC enumeration, pod escape, etcd access, Helm abuse.
- Layer: utility
- Language: py
- Symbols:
  - `K8sConfig` (class, line 57) `class K8sConfig`
  - `K8SAttackEngine` (class, line 77) `class K8SAttackEngine`
  - `__init__` (method, line 87) `def __init__(self, config)`
  - `enumerate_rbac` (method, line 90) `def enumerate_rbac(self)`
  - `privileged_pod_escape` (method, line 118) `def privileged_pod_escape(self)`
  - `service_account_token_theft` (method, line 173) `def service_account_token_theft(self)`
  - `kubelet_anonymous_auth_abuse` (method, line 198) `def kubelet_anonymous_auth_abuse(self)`
  - `etcd_access_exploitation` (method, line 222) `def etcd_access_exploitation(self)`
  - `helm_tiller_abuse` (method, line 250) `def helm_tiller_abuse(self)`
  - `persistence_techniques` (method, line 278) `def persistence_techniques(self)`
  - `summary` (method, line 318) `def summary(self)`
- Imported by: [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/cloud_attacks.py)


Next: [KB_modules_p9.md](Agent-KB_modules_p9)
