# Subsystem: modules (page 10 of 21)
Previous: [KB_modules_p9.md](Agent-KB_modules_p9)

## modules/kivi.py
- Layer: utility
- Language: py
- Symbols:
  - `ReverseShellApp` (class, line 11) `class ReverseShellApp(App)`
  - `build` (method, line 12) `def build(self)`
  - `connect_to_server` (method, line 27) `def connect_to_server(self, instance)`

## modules/lab_artifacts.py
- Doc: YAML-driven artefact provisioning for lab and gym scenarios.
- Layer: utility
- Language: py
- Symbols:
  - `_yaml_module` (function, line 76) `def _yaml_module()`
  - `_payload` (function, line 83) `def _payload()`
  - `_read_yaml` (function, line 93) `def _read_yaml(path)`
  - `_normalize_item` (function, line 106) `def _normalize_item(raw, index)`
  - `load_specs` (function, line 147) `def load_specs(path, payload)`
  - `scenario_names` (function, line 193) `def scenario_names(path, payload)`
  - `has_spec` (function, line 201) `def has_spec(scenario, path, payload)`
  - `root_for` (function, line 211) `def root_for(scenario, specs)`
  - `_sha256` (function, line 244) `def _sha256(path)`
  - `_resolve_dest` (function, line 253) `def _resolve_dest(root, dest)`
  - `_archive_kind` (function, line 276) `def _archive_kind(item)`
  - `_safe_member_path` (function, line 290) `def _safe_member_path(target_dir, name)`
  - `_extract_zip` (function, line 313) `def _extract_zip(archive, target_dir, notify, limit)`
  - `_extract_tar` (function, line 335) `def _extract_tar(archive, target_dir, notify, limit)`
  - `_extract_gz` (function, line 364) `def _extract_gz(archive, target_dir, notify, limit)`
  - `_extract_archive` (function, line 380) `def _extract_archive(archive, target_dir, kind, notify, limit)`
  - `_http_fetch` (function, line 397) `def _http_fetch(url, target)`
  - `_target_state` (function, line 465) `def _target_state(target, sha256)`
  - `_provision_http` (function, line 477) `def _provision_http(item, root, fetcher, notify)`
  - `_provision_git` (function, line 563) `def _provision_git(item, root, notify)`
  - `_provision_one` (function, line 593) `def _provision_one(item, root, fetcher, notify)`
  - `provision` (function, line 608) `def provision(scenario)`
  - `_is_optional` (function, line 660) `def _is_optional(spec, row)`
  - `summarize` (function, line 669) `def summarize(report)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)

## modules/lab_runtime.py
- Doc: Lab runtime: Docker lifecycle for practice targets and cyber ranges.
- Layer: utility
- Language: py
- Symbols:
  - `lab_product_hint` (function, line 125) `def lab_product_hint(scenario)`
  - `docker_available` (function, line 142) `def docker_available()`
  - `_docker` (function, line 156) `def _docker()`
  - `running_containers` (function, line 164) `def running_containers()`
  - `existing_containers` (function, line 180) `def existing_containers()`
  - `running_range_containers` (function, line 197) `def running_range_containers()`
  - `container_name` (function, line 213) `def container_name(scenario)`
  - `container_ip` (function, line 218) `def container_ip(container_name)`
  - `ensure_web` (function, line 232) `def ensure_web(scenario, name)`
  - `_ensure_php2shell` (function, line 284) `def _ensure_php2shell(scenario, name)`
  - `_ensure_php2shell56` (function, line 310) `def _ensure_php2shell56(scenario, name)`
  - `_ensure_ad_lab` (function, line 320) `def _ensure_ad_lab(scenario, name)`
  - `apply_gym_migrations` (function, line 365) `def apply_gym_migrations(name)`
  - `_provision_artifacts` (function, line 373) `def _provision_artifacts(scenario)`
  - `vm_scenarios` (function, line 393) `def vm_scenarios()`
  - `vm_status` (function, line 402) `def vm_status(scenario)`
  - `start` (function, line 418) `def start(scenario)`
  - `stop` (function, line 484) `def stop(scenario)`
  - `stop_all` (function, line 506) `def stop_all()`
  - `range_compose` (function, line 524) `def range_compose(profile)`
  - `start_range` (function, line 533) `def start_range(profile)`
  - `stop_range` (function, line 552) `def stop_range(profile)`
  - `stop_ranges` (function, line 563) `def stop_ranges()`
  - `_docker_compose` (function, line 596) `def _docker_compose(args)`
  - `ensure_range_secret` (function, line 604) `def ensure_range_secret(profile_dir)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/metasploitable_migrations.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/metasploitable_migrations.py)
- Imported by: [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/gym.py), [`modules/exploit_engine/profiling.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploit_engine/profiling.py), [`modules/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazybox.py), [`tests/test_bdd_infra_range_report.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_bdd_infra_range_report.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_infra_disposable.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazybox.py)

## modules/lazy_agent.py
- Doc: Agentic tool-calling bridge for the loop and the main agent.
- Layer: utility
- Language: py
- Symbols:
  - `model_timeout_sec` (function, line 41) `def model_timeout_sec()`
  - `tool_calling_enabled` (function, line 57) `def tool_calling_enabled()`
  - `max_iterations` (function, line 72) `def max_iterations()`
  - `_member_backend` (function, line 83) `def _member_backend(member)`
  - `_cloud_key_configured` (function, line 88) `def _cloud_key_configured(backend)`
  - `resolve_agentic_model` (function, line 118) `def resolve_agentic_model(exclude)`
  - `_enable_streaming` (function, line 172) `def _enable_streaming(runner, on_event)`
  - `ObservableAgentRunner` (class, line 194) `class ObservableAgentRunner(AgentRunner)`
  - `_json_default` (function, line 285) `def _json_default(value)`
  - `_deep_clean` (function, line 301) `def _deep_clean(value, _depth)`
  - `_json_safe` (function, line 317) `def _json_safe(messages)`
  - `ConversationStore` (class, line 325) `class ConversationStore`
  - `register_tools` (function, line 386) `def register_tools(runner, specs)`
  - `run_worker_session` (function, line 399) `def run_worker_session(model, task_id, intent_id, system_prompt, launch_prompt, tools, on_event, turn_timeout)`
  - `run_main_session` (function, line 443) `def run_main_session(model, session_id, system_prompt, prompt, tools, on_event)`
  - `run_external_opencode` (function, line 465) `def run_external_opencode(prompt, session_id, agent, cwd, timeout_sec)`
  - `run_external_hermes` (function, line 541) `def run_external_hermes(prompt, session_id, cwd, timeout_sec, max_turns, run_budget)`
  - `_session_from_line` (function, line 625) `def _session_from_line(line)`
  - `_process_watchdog` (function, line 647) `def _process_watchdog(timeout_sec, process)`
  - `__init__` (method, line 197) `def __init__(self, model, system_prompt, max_iterations, on_event, turn_timeout)`
  - `_process_tool_call` (method, line 219) `def _process_tool_call(self, tool_call)`
  - `run` (method, line 228) `def run(self, user_input)`
  - `_call_model` (method, line 234) `def _call_model(self)`
  - `__init__` (method, line 328) `def __init__(self, task_id)`
  - `_load` (method, line 333) `def _load(self)`
  - `intent_messages` (method, line 337) `def intent_messages(self, intent_id)`
  - `save_intent` (method, line 342) `def save_intent(self, intent_id, messages)`
  - `session` (method, line 351) `def session(self, session_id)`
  - `sessions` (method, line 355) `def sessions(self)`
  - `save_session` (method, line 369) `def save_session(self, session_id, messages, title)`
  - `reset_intents` (method, line 379) `def reset_intents(self)`
  - `_kill` (function, line 652) `def _kill()`
  - `_invoke` (function, line 250) `def _invoke()`
  - `_tick` (function, line 256) `def _tick()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/agent_runner.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyops.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py), [`tests/test_loop_text_tool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_text_tool.py)

## modules/lazy_autofire.py
- Doc: Lazy autofire: exploit intelligence closing the loop into chains.
- Layer: utility
- Language: py
- Symbols:
  - `autofire_armed` (function, line 41) `def autofire_armed(payload)`
  - `consider_report` (function, line 53) `def consider_report(report, chains_dir, state_path, armed, now)`
  - `fire_from_file` (function, line 133) `def fire_from_file(target, feed_path)`
  - `sweep_state` (function, line 161) `def sweep_state(state_path, now)`
  - `status` (function, line 181) `def status(payload, state_path)`
  - `_fire_matches` (function, line 200) `def _fire_matches(report)`
  - `_cooldown_filter` (function, line 214) `def _cooldown_filter(fires, state, target, moment, chains_dir)`
  - `_existing_chain_tokens` (function, line 251) `def _existing_chain_tokens(chains_dir, slug)`
  - `_chain_data` (function, line 261) `def _chain_data(target, fires)`
  - `_load_state` (function, line 324) `def _load_state(path)`
  - `_save_state` (function, line 334) `def _save_state(path, state)`
  - `_stamp_cooldown` (function, line 348) `def _stamp_cooldown(state, target, cves, moment)`
  - `_slug` (function, line 355) `def _slug(text)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_synth.py), [`modules/lazy_probes.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_probes.py)

## modules/lazy_blindspot.py
- Doc: Blindspot review contract for the lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `BlindspotFinding` (class, line 55) `class BlindspotFinding`
  - `parse_blindspots` (function, line 82) `def parse_blindspots(raw)`
  - `_fence` (function, line 130) `def _fence(text, limit)`
  - `build_blindspot_prompt` (function, line 145) `def build_blindspot_prompt(goal, context)`
  - `BlindspotReview` (class, line 161) `class BlindspotReview`
  - `as_hint` (method, line 70) `def as_hint(self)`
  - `__init__` (method, line 173) `def __init__(self, complete, add_hint)`
  - `run` (method, line 178) `def run(self, goal, context)`
  - `_review` (method, line 192) `def _review(self, goal, context)`
  - `apply` (method, line 202) `def apply(self, findings)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/lazy_bridge.py
- Doc: Bidirectional LAZY <-> LazyOwn bridge.
- Layer: utility
- Language: py
- Symbols:
  - `_data_dir` (function, line 35) `def _data_dir()`
  - `is_world_host` (function, line 54) `def is_world_host(value)`
  - `_in_scope` (function, line 66) `def _in_scope(host)`
  - `_read_json` (function, line 81) `def _read_json(path, default)`
  - `_read_jsonl` (function, line 98) `def _read_jsonl(path)`
  - `lazy_tasks` (function, line 122) `def lazy_tasks()`
  - `lazy_assets` (function, line 133) `def lazy_assets()`
  - `lazy_graph` (function, line 144) `def lazy_graph(task_id)`
  - `lazy_activity` (function, line 156) `def lazy_activity(task_id)`
  - `lazy_traffic` (function, line 168) `def lazy_traffic(task_id)`
  - `lazy_guard_audit` (function, line 180) `def lazy_guard_audit(task_id)`
  - `bridge_status` (function, line 192) `def bridge_status()`
  - `_extract_hosts_from_graph` (function, line 220) `def _extract_hosts_from_graph(graph)`
  - `pull_to_world_model` (function, line 257) `def pull_to_world_model()`
  - `pull_to_objectives` (function, line 346) `def pull_to_objectives()`
  - `pull_findings_to_lifecycle` (function, line 387) `def pull_findings_to_lifecycle()`
  - `_read_new_traffic` (function, line 414) `def _read_new_traffic(path, offset)`
  - `_notify` (function, line 451) `def _notify(progress, text)`
  - `pull_traffic_to_recorder` (function, line 461) `def pull_traffic_to_recorder(progress)`
  - `push_objective_to_lazy` (function, line 529) `def push_objective_to_lazy(goal, scope)`
  - `push_tasks_to_c2` (function, line 561) `def push_tasks_to_c2(only)`
  - `sync_all` (function, line 631) `def sync_all(progress)`
  - `_record_sync` (function, line 656) `def _record_sync(action, summary)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/host_policy.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/finding_lifecycle.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
- Imported by: [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyloop.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_tasks.py), [`skills/mcp_tools/lazy_status.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_status.py), [`skills/mcp_tools/lazy_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_sync.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_loop.py)

## modules/lazy_checks.py
- Doc: Validation plans as data: re-read observed checks through version math.
- Layer: utility
- Language: py
- Symbols:
  - `extract_version` (function, line 30) `def extract_version(text)`
  - `extract_cve` (function, line 51) `def extract_cve(text)`
  - `interpret_checks` (function, line 57) `def interpret_checks(checks, cve, stored_version, ranges)`
  - `_range_says` (function, line 105) `def _range_says(version, ranges)`
- Depends on: [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py)

## modules/lazy_cli_bridge.py
- Doc: Full CLI catalog for the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_source_files` (function, line 130) `def _source_files()`
  - `_source_mtimes` (function, line 138) `def _source_mtimes()`
  - `_discover` (function, line 149) `def _discover()`
  - `cli_verbs` (function, line 162) `def cli_verbs()`
  - `is_cli_verb` (function, line 181) `def is_cli_verb(name)`
  - `phase_for` (function, line 187) `def phase_for(verb)`
  - `risk_for` (function, line 196) `def risk_for(verb)`
  - `needs_target_for` (function, line 206) `def needs_target_for(verb)`
  - `build_cli_command` (function, line 214) `def build_cli_command(verb, target)`
  - `search_cli_verbs` (function, line 241) `def search_cli_verbs(query, phase, limit)`
  - `cli_catalog_for_phase` (function, line 267) `def cli_catalog_for_phase(phase, limit)`
  - `_verb_in_phase` (function, line 275) `def _verb_in_phase(row, phase)`
  - `catalog_cli_for_phase` (function, line 296) `def catalog_cli_for_phase(limit)`
  - `full_cli_enabled` (function, line 326) `def full_cli_enabled()`
  - `set_full_cli` (function, line 349) `def set_full_cli(enabled)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/killchain.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/verb_catalog.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyops.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_registry.py), [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_distill.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_intel.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_orchestrator_feedback.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/verb_catalog.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_cli_catalog.py)

## modules/lazy_commander.py
- Doc: Fleet commander: allocate the next work slice across loop tasks.
- Layer: utility
- Language: py
- Symbols:
  - `CommanderDecision` (class, line 63) `class CommanderDecision`
  - `parse_commander_decision` (function, line 77) `def parse_commander_decision(raw)`
  - `render_board` (function, line 119) `def render_board(rows, worked)`
  - `build_commander_prompt` (function, line 145) `def build_commander_prompt(board_rows, time_budget, worked)`
  - `format_commander_budget` (function, line 161) `def format_commander_budget(deadline, now)`
  - `LazyCommander` (class, line 177) `class LazyCommander`
  - `__init__` (method, line 190) `def __init__(self, board_fn, complete_fn, work_fn, pause_fn, clock, sleep)`
  - `run` (method, line 207) `def run(self, minutes, max_slices, base_workers)`
  - `_rows` (method, line 290) `def _rows(self)`
  - `_decide` (method, line 298) `def _decide(self, rows, worked, deadline)`
  - `_least_worked` (method, line 321) `def _least_worked(rows, worked)`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyops.py)

## modules/lazy_continuation.py
- Doc: Task continuation records: campaign memory that survives loop restarts.
- Layer: utility
- Language: py
- Symbols:
  - `ContinuationRecord` (class, line 36) `class ContinuationRecord`
  - `_dir` (function, line 64) `def _dir()`
  - `_slug` (function, line 71) `def _slug(target)`
  - `record_path` (function, line 77) `def record_path(target)`
  - `save` (function, line 89) `def save(target, task_id, goal, status, settlement, findings, next_steps, credentials, deviations)`
  - `load` (function, line 142) `def load(target)`
  - `handover_brief` (function, line 171) `def handover_brief(target)`
  - `recall_candidates` (function, line 212) `def recall_candidates(target, limit)`

## modules/lazy_creds.py
- Doc: Default-credential knowledge base for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `CredRow` (class, line 30) `class CredRow`
  - `load` (function, line 39) `def load()`
  - `search` (function, line 63) `def search(query)`
  - `candidates` (function, line 79) `def candidates(limit)`
  - `count` (function, line 96) `def count()`
  - `as_lines` (function, line 101) `def as_lines(rows)`
  - `export_pairs` (function, line 106) `def export_pairs(path, limit)`

## modules/lazy_cve_feed.py
- Doc: Keyless CVE intelligence feeds and version-aware service correlation.
- Layer: utility
- Language: py
- Symbols:
  - `_env_flag` (function, line 91) `def _env_flag(name, default)`
  - `_cache_path` (function, line 96) `def _cache_path(name)`
  - `_cache_fresh` (function, line 105) `def _cache_fresh(path, ttl_sec)`
  - `_bounded` (function, line 113) `def _bounded(call, timeout_sec)`
  - `_fetch` (function, line 142) `def _fetch(url)`
  - `_store_bytes` (function, line 165) `def _store_bytes(name, payload)`
  - `_store_json` (function, line 173) `def _store_json(name, data)`
  - `_load_json` (function, line 181) `def _load_json(name)`
  - `load_kev` (function, line 189) `def load_kev(force)`
  - `load_epss` (function, line 223) `def load_epss(force)`
  - `_exploit_cves_from_text` (function, line 259) `def _exploit_cves_from_text(text)`
  - `load_exploit_cves` (function, line 264) `def load_exploit_cves(force)`
  - `load_msf_cves` (function, line 288) `def load_msf_cves(force)`
  - `_osv_cache_path` (function, line 312) `def _osv_cache_path(product)`
  - `fetch_product_advisories` (function, line 322) `def fetch_product_advisories(product, force)`
  - `cve_intel` (function, line 394) `def cve_intel(cve_id, feeds, allow_network)`
  - `_advisory_cve_id` (function, line 448) `def _advisory_cve_id(advisory)`
  - `_advisory_cvss` (function, line 457) `def _advisory_cvss(advisory)`
  - `_advisory_matches_product` (function, line 471) `def _advisory_matches_product(advisory, banner_words)`
  - `correlate` (function, line 488) `def correlate(product, version, allow_network)`
  - `convert_osv_ranges` (function, line 593) `def convert_osv_ranges(affected)`
  - `_cached_advisories` (function, line 622) `def _cached_advisories()`
  - `range_for_cve` (function, line 643) `def range_for_cve(cve_id, allow_network)`
  - `load_kev_matches` (function, line 672) `def load_kev_matches(product, feeds)`
  - `hot_matches` (function, line 718) `def hot_matches(services, allow_network)`
  - `refresh_feeds_async` (function, line 762) `def refresh_feeds_async(products)`
  - `_runner` (function, line 130) `def _runner()`
  - `_download` (function, line 147) `def _download()`
  - `_worker` (function, line 778) `def _worker()`
  - `_query_osv` (function, line 366) `def _query_osv(pkg)`
- Depends on: [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py)
- Imported by: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py), [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_feedmatch.py), [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_hostscore.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ss_cve_context.py)

## modules/lazy_deviations.py
- Doc: Planned-versus-actual deviation ledger for loop and chain runs.
- Layer: utility
- Language: py
- Symbols:
  - `DeviationRecord` (class, line 35) `class DeviationRecord`
  - `_clean` (function, line 67) `def _clean(text)`
  - `DeviationLedger` (class, line 72) `class DeviationLedger`
  - `as_dict` (method, line 55) `def as_dict(self)`
  - `__init__` (method, line 80) `def __init__(self, path)`
  - `record` (method, line 84) `def record(self, scope, planned, actual, reason, source)`
  - `list` (method, line 124) `def list(self, scope, limit)`
  - `render_markdown` (method, line 140) `def render_markdown(self, records, title)`
  - `_last_matches` (method, line 157) `def _last_matches(self, scope, planned, actual, reason)`
  - `_read` (method, line 165) `def _read(self)`
  - `_append` (method, line 194) `def _append(self, record)`
  - `_trim` (method, line 209) `def _trim(self)`
- Imported by: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/apt_chain_support.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyops.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

## modules/lazy_drafts.py
- Doc: Injected objective drafts: close the lazy_drafts handoff loop.
- Layer: utility
- Language: py
- Symbols:
  - `_drafts_dir` (function, line 27) `def _drafts_dir()`
  - `drain` (function, line 34) `def drain(engine)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/lazy_engine.py
- Doc: Lazy autonomous loop engine: single orchestrator for lazy_* commands.
- Layer: utility
- Language: py
- Symbols:
  - `LazyEngine` (class, line 56) `class LazyEngine(LazyLoopEngine)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)
- Imported by: [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyloop.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazyops.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazy_orchestrator.py), [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/orchestrator_assets_tabs.py), [`cli/session_brief.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/session_brief.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_roles.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_runner.py), [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_core.py), [`modules/tools/loop_smoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/tools/loop_smoke.py), [`modules/tools/monitor_smoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/tools/monitor_smoke.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/mcp_tools/lazy_board.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_board.py), [`skills/mcp_tools/lazy_finding.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_finding.py), [`skills/mcp_tools/lazy_hint.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_hint.py), [`skills/mcp_tools/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_proxy.py), [`skills/mcp_tools/lazy_trace.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_trace.py), [`skills/mcp_tools/loop_smoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/loop_smoke.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_loop.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_proxy.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_runner.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_llm_orchestrator.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_agentic_planner.py), [`tests/test_loop_goal_proof.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_goal_proof.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_harness.py), [`tests/test_loop_no_repeat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_no_repeat.py), [`tests/test_loop_parallel_workers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_parallel_workers.py), [`tests/test_loop_planner_contract.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_planner_contract.py), [`tests/test_loop_planner_dedupe.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_planner_dedupe.py), [`tests/test_loop_terminal_fallback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_terminal_fallback.py), [`tests/test_loop_termination.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_termination.py), [`tests/test_loop_worker_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_worker_context.py)

## modules/lazy_exposure.py
- Doc: Target exposure report for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `ensure_report` (function, line 56) `def ensure_report(target, entries, refresh, allow_network)`
  - `read_sightings` (function, line 103) `def read_sightings(target, state_path)`
  - `generate_report` (function, line 135) `def generate_report(target, entries, sightings, allow_network)`
  - `_live_fingerprint` (function, line 222) `def _live_fingerprint()`
  - `score_report` (function, line 231) `def score_report(entries, bounded_unknown, services)`
  - `probe_checks` (function, line 272) `def probe_checks(matches, feed)`
  - `save_report` (function, line 311) `def save_report(report, path)`
  - `publish_report` (function, line 334) `def publish_report(report)`
  - `_short_refs` (function, line 385) `def _short_refs(row)`
  - `_shape_sightings` (function, line 390) `def _shape_sightings(rows)`
  - `_match_hot_key` (function, line 424) `def _match_hot_key(row)`
  - `_slug` (function, line 429) `def _slug(text)`
  - `_int` (function, line 434) `def _int(value, fallback)`
  - `refresh_if_stale` (function, line 442) `def refresh_if_stale(target, entries)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_feedmatch.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py), [`modules/lazy_probes.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_probes.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
- Imported by: [`cli/commands/exposure_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/exposure_intel.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_runner.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py), [`skills/mcp_tools/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_intel.py)

## modules/lazy_fallback.py
- Doc: Adaptive fallback alternatives for failed chain techniques.
- Layer: utility
- Language: py
- Symbols:
  - `Alternative` (class, line 31) `class Alternative`
  - `TechniqueFallback` (class, line 49) `class TechniqueFallback`
  - `overlay_path` (function, line 177) `def overlay_path()`
  - `load_overlay` (function, line 195) `def load_overlay(path)`
  - `_service_satisfied` (function, line 263) `def _service_satisfied(required, services)`
  - `AdaptiveFallbackArbiter` (class, line 276) `class AdaptiveFallbackArbiter`
  - `catalogue_ids` (function, line 359) `def catalogue_ids()`
  - `matches` (method, line 63) `def matches(self, command)`
  - `__init__` (method, line 284) `def __init__(self, graph, overlay)`
  - `suggest` (method, line 306) `def suggest(self, command, verdict, services, has_credentials, catalogue)`
  - `_bind_family` (method, line 349) `def _bind_family(self, command)`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py), [`modules/external_assets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/external_assets.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/failure_verdict.py)
- Imported by: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/apt_chain_support.py), [`cli/commands/lazy_adaptive.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lazy_adaptive.py)

## modules/lazy_feedmatch.py
- Doc: Exploit feed matching for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `FeedEntry` (class, line 84) `class FeedEntry`
  - `Sighting` (class, line 109) `class Sighting`
  - `ExploitSighting` (class, line 134) `class ExploitSighting`
  - `load_feed` (function, line 162) `def load_feed(path)`
  - `_map_kev_row` (function, line 198) `def _map_kev_row(item)`
  - `parse_feed` (function, line 221) `def parse_feed(entries)`
  - `is_os_sighting` (function, line 265) `def is_os_sighting(name)`
  - `entry_matches_product` (function, line 279) `def entry_matches_product(entry, product)`
  - `version_in_ranges` (function, line 297) `def version_in_ranges(version, ranges)`
  - `_fixed_key` (function, line 333) `def _fixed_key(rng)`
  - `feed_tier` (function, line 342) `def feed_tier(entry)`
  - `bind_sighting` (function, line 354) `def bind_sighting(sighting, entries)`
  - `unversioned_leads` (function, line 407) `def unversioned_leads(sightings)`
  - `live_bindings` (function, line 430) `def live_bindings(sighting, allow_network)`
  - `_references` (function, line 485) `def _references(raw)`
  - `_cvss` (function, line 491) `def _cvss(value)`
  - `_float` (function, line 499) `def _float(value)`
  - `feed_fingerprint` (function, line 507) `def feed_fingerprint(entries)`
- Depends on: [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_cve_feed.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py)
- Imported by: [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_exposure.py), [`modules/lazy_inventory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_inventory.py), [`modules/lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_sentinel.py)

## modules/lazy_finalizer.py
- Doc: Evidence-gated finalization for the autonomous loop and apt_chain.
- Layer: utility
- Language: py
- Symbols:
  - `FinalizerDecision` (class, line 35) `class FinalizerDecision`
  - `decide` (function, line 72) `def decide(status, candidate_verdict, facts, findings, confirmed, tested, pending_approvals, pending_plan_steps)`
  - `to_dict` (method, line 58) `def to_dict(self)`

## modules/lazy_findings.py
- Doc: Engagement findings ledger: state machine plus reproducible evidence.
- Layer: utility
- Language: py
- Symbols:
  - `FindingValidationError` (class, line 60) `class FindingValidationError(ValueError)`
  - `LedgerLimits` (class, line 65) `class LedgerLimits`
  - `engagement_id_valid` (function, line 91) `def engagement_id_valid(value)`
  - `technique_id_valid` (function, line 103) `def technique_id_valid(value)`
  - `severity_tier` (function, line 116) `def severity_tier(severity)`
  - `level_for_state_uplift` (function, line 138) `def level_for_state_uplift(level, state)`
  - `evidence_reject_reason` (function, line 156) `def evidence_reject_reason(state, evidence, min_output)`
  - `state_counts` (function, line 191) `def state_counts(rows)`
  - `metadata_level` (function, line 217) `def metadata_level(payload)`
  - `row_from_event` (function, line 230) `def row_from_event(payload, limits)`
  - `evidence_supported` (function, line 283) `def evidence_supported(evidence, min_output)`
  - `_row_from_verdict` (function, line 296) `def _row_from_verdict(payload, verdict, bounds)`
  - `_base_row` (function, line 346) `def _base_row(payload, bounds)`
  - `discard_row` (function, line 384) `def discard_row(reason, command, output, technique_id, engagement_id, target)`
  - `normalize_finding` (function, line 431) `def normalize_finding(row, limits)`
  - `build_handoff` (function, line 483) `def build_handoff(rows, status, rounds)`
  - `_now_iso` (function, line 536) `def _now_iso()`
  - `FindingsLedger` (class, line 541) `class FindingsLedger`
  - `clamped` (method, line 81) `def clamped(self)`
  - `__init__` (method, line 544) `def __init__(self, engagement_id, base_dir, limits, scrub)`
  - `file_path` (method, line 571) `def file_path(self)`
  - `normalize` (method, line 575) `def normalize(self, row)`
  - `append` (method, line 608) `def append(self, row)`
  - `read` (method, line 638) `def read(self, cursor, limit)`
  - `rows` (method, line 662) `def rows(self)`
  - `history` (method, line 686) `def history(self, finding_ref)`
  - `latest_state` (method, line 698) `def latest_state(self, finding_ref)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py)


Next: [KB_modules_p11.md](Agent-KB_modules_p11)
