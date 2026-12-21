# Subsystem: modules (page 13 of 22)
Previous: [KB_modules_p12.md](Agent-KB_modules_p12)

## modules/lazy_reaper.py
- Doc: Reaper: expire lazy-loop tasks whose process proves dead.
- Layer: utility
- Language: py
- Symbols:
  - `reap` (function, line 39) `def reap(store, log_path, now, stale_seconds)`
  - `_owner_pid` (function, line 132) `def _owner_pid(row)`
  - `_pid_alive` (function, line 141) `def _pid_alive(pid)`
  - `_expire` (function, line 165) `def _expire(store, task_id, reason)`
  - `_log` (function, line 189) `def _log(log_path, row)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`tests/test_lazy_reaper.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_reaper.py)

## modules/lazy_roles.py
- Doc: Lazy specialist roles for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `list_roles` (function, line 100) `def list_roles()`
  - `role_prompt` (function, line 109) `def role_prompt(role, goal, context)`
  - `roles_for_phase` (function, line 134) `def roles_for_phase(phase)`
  - `conformance` (function, line 153) `def conformance(role)`
- Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py)

## modules/lazy_runner.py
- Doc: Single execution path for ``lazy_loop`` and ``auto_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `ThreadStdoutRouter` (class, line 76) `class ThreadStdoutRouter(TextIOBase)`
  - `LoopRunConfig` (class, line 125) `class LoopRunConfig`
  - `_to_int` (function, line 220) `def _to_int(raw, default)`
  - `_to_float` (function, line 228) `def _to_float(raw, default)`
  - `parse_loop_line` (function, line 236) `def parse_loop_line(line)`
  - `resolve_loop_defaults` (function, line 289) `def resolve_loop_defaults(config)`
  - `build_executor` (function, line 325) `def build_executor(shell, config, stream, cancelled, sandbox_task_id, sandbox_image, audit)`
  - `_spray_guard_enabled` (function, line 425) `def _spray_guard_enabled()`
  - `_spray_limiter` (function, line 441) `def _spray_limiter()`
  - `configure_spray_limiter` (function, line 467) `def configure_spray_limiter(limiter)`
  - `_spray_guard` (function, line 479) `def _spray_guard(command)`
  - `_spray_observe` (function, line 504) `def _spray_observe(command, output)`
  - `_wrap_replay_executor` (function, line 524) `def _wrap_replay_executor(executor, audit)`
  - `_abort_run` (function, line 558) `def _abort_run(engine, task_id, reason)`
  - `_prepare_engine` (function, line 577) `def _prepare_engine(engine, shell, config, params)`
  - `_start_proxy` (function, line 603) `def _start_proxy(engine, params)`
  - `_start_browser_sync` (function, line 628) `def _start_browser_sync(params)`
  - `_c2_endpoint` (function, line 650) `def _c2_endpoint(params)`
  - `_c2_tcp_open` (function, line 671) `def _c2_tcp_open(host, port)`
  - `_c2_probe_context` (function, line 688) `def _c2_probe_context()`
  - `_c2_http_alive` (function, line 710) `def _c2_http_alive(host, port)`
  - `_c2_host_candidates` (function, line 742) `def _c2_host_candidates(params)`
  - `_c2_port_alive` (function, line 768) `def _c2_port_alive(host, port)`
  - `_c2_argv` (function, line 787) `def _c2_argv(params, port)`
  - `_maybe_start_c2` (function, line 808) `def _maybe_start_c2(params, force)`
  - `_c2_autostart_tip` (function, line 879) `def _c2_autostart_tip(params)`
  - `_maybe_phishing_fallback` (function, line 893) `def _maybe_phishing_fallback(result, config, params)`
  - `loop_exit_code` (function, line 939) `def loop_exit_code(result)`
  - `autonomous_exit_gate` (function, line 985) `def autonomous_exit_gate(result)`
  - `_loop_outcome` (function, line 1016) `def _loop_outcome(result, goal)`
  - `write_loop_result` (function, line 1037) `def write_loop_result(config, result)`
  - `report_result` (function, line 1066) `def report_result(result)`
  - `_print_handoff` (function, line 1123) `def _print_handoff(handoff)`
  - `_bootstrap` (function, line 1145) `def _bootstrap(scan_target, executor)`
  - `_dry_run_summary` (function, line 1185) `def _dry_run_summary(config)`
  - `_apply_budget` (function, line 1229) `def _apply_budget(engine, task_id, budget)`
  - `_apply_task_switches` (function, line 1254) `def _apply_task_switches(engine, task_id, config)`
  - `_budget_declined` (function, line 1299) `def _budget_declined(config)`
  - `_heartbeat_call` (function, line 1315) `def _heartbeat_call(label, fn, interval)`
  - `_run_with_progress` (function, line 1349) `def _run_with_progress(engine, config)`
  - `_overview` (function, line 1463) `def _overview(task_id)`
  - `_format_activity` (function, line 1473) `def _format_activity(record)`
  - `_last_task_commands` (function, line 1487) `def _last_task_commands(task_id, limit)`
  - `_dump_thread_stacks` (function, line 1517) `def _dump_thread_stacks(task_id, target)`
  - `_stall_thresholds` (function, line 1545) `def _stall_thresholds(verb_timeout)`
  - `_poll_progress` (function, line 1559) `def _poll_progress(engine, config, progress, transcript, worker)`
  - `_terminal_stream` (function, line 1655) `def _terminal_stream()`
  - `_run_plain` (function, line 1677) `def _run_plain(engine, config)`
  - `bind_target_authority` (function, line 1720) `def bind_target_authority(shell, targets)`
  - `load_targets_file` (function, line 1780) `def load_targets_file(path)`
  - `run_loop` (function, line 1835) `def run_loop(shell, params, config)`
  - `_arm_honeytokens` (function, line 1854) `def _arm_honeytokens()`
  - `_run_loop` (function, line 1883) `def _run_loop(shell, params, config)`
  - `_autogenerate_report` (function, line 2069) `def _autogenerate_report(result)`
  - `_preflight_gate` (function, line 2100) `def _preflight_gate(engine, config, audit)`
  - `_tty_available` (function, line 2147) `def _tty_available()`
  - `_run_targets_file` (function, line 2160) `def _run_targets_file(shell, params, config)`
  - `run_loop_command` (function, line 2221) `def run_loop_command(shell, params, line, verb)`
  - `__init__` (method, line 86) `def __init__(self, main_stream, spool)`
  - `write` (method, line 92) `def write(self, data)`
  - `flush` (method, line 103) `def flush(self)`
  - `encoding` (method, line 111) `def encoding(self)`
  - `isatty` (method, line 115) `def isatty(self)`
  - `clamped` (method, line 166) `def clamped(self)`
  - `_resolve_alias` (function, line 355) `def _resolve_alias(command)`
  - `_dispatch` (function, line 377) `def _dispatch(command, surface)`
  - `_run_guarded` (function, line 382) `def _run_guarded(command, surface)`
  - `_executor` (function, line 411) `def _executor(command)`
  - `_execute_surface` (function, line 414) `def _execute_surface(command, surface)`
  - `_wrapped` (function, line 540) `def _wrapped(command)`
  - `_beat` (function, line 1337) `def _beat()`
  - `stream` (function, line 1364) `def stream(text)`
  - `_run` (function, line 1409) `def _run()`
  - `_write` (function, line 1667) `def _write(text)`
  - `_work_one` (function, line 2183) `def _work_one(target)`
  - `_limited` (function, line 2186) `def _limited()`
- Depends on: [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_monitor.py), [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/autonomous.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/terminal_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_credentials.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/failure_verdict.py), [`modules/jsonl_tail.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/jsonl_tail.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exposure.py), [`modules/lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_hebb.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/beacon_itinerary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/beacon_itinerary.py), [`modules/loop/executor_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/executor_surface.py), [`modules/loop/gym_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/gym_context.py), [`modules/loop/launch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/launch.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py), [`modules/loop_limits.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_limits.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_progress.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/scan_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/scan_brief.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mcp_bridge.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_monitor.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/tools/loop_smoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tools/loop_smoke.py), [`skills/mcp_tools/auto_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/auto_loop.py), [`tests/test_gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_gym_registry.py), [`tests/test_honeytoken_canary_artifacts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_honeytoken_canary_artifacts.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py), [`tests/test_loop_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_budget.py), [`tests/test_loop_command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_command_surface.py), [`tests/test_loop_exit_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_exit_gate.py), [`tests/test_loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_manager.py), [`tests/test_loop_multi_target.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_multi_target.py), [`tests/test_loop_nmap_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_nmap_guard.py), [`tests/test_loop_preflight.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_preflight.py), [`tests/test_loop_target_authority.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_target_authority.py), [`tests/test_mcp_auto_loop_wrapper.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mcp_auto_loop_wrapper.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_yaml.py), [`tests/test_planner_initial_access.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_planner_initial_access.py), [`tests/test_replay_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_replay_harness.py), [`tests/test_stall_dump.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_stall_dump.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py)

## modules/lazy_sandbox.py
- Doc: Per-task Docker sandbox for the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_payload_value` (function, line 41) `def _payload_value(key, default)`
  - `image_name` (function, line 52) `def image_name(configured)`
  - `container_name` (function, line 67) `def container_name(task_id)`
  - `docker_available` (function, line 73) `def docker_available()`
  - `image_available` (function, line 78) `def image_available(image)`
  - `container_running` (function, line 94) `def container_running(task_id)`
  - `ensure_container` (function, line 112) `def ensure_container(task_id, image)`
  - `exec_command` (function, line 180) `def exec_command(task_id, command, timeout_sec, image)`
  - `remove_container` (function, line 214) `def remove_container(task_id)`
  - `status` (function, line 223) `def status(task_id)`
  - `executor_for` (function, line 249) `def executor_for(task_id, image)`
  - `_sandbox_executor` (function, line 263) `def _sandbox_executor(command)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`modules/loop/executor_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/executor_surface.py)

## modules/lazy_scope.py
- Doc: Lab-only default scope for autonomous loop targets.
- Layer: utility
- Language: py
- Symbols:
  - `ScopeVerdict` (class, line 66) `class ScopeVerdict`
  - `_ResolveCache` (class, line 81) `class _ResolveCache`
  - `is_lab_address` (function, line 121) `def is_lab_address(address)`
  - `extract_hosts` (function, line 142) `def extract_hosts(text)`
  - `resolve_addresses` (function, line 176) `def resolve_addresses(name, now)`
  - `_looks_like_address` (function, line 205) `def _looks_like_address(text)`
  - `read_scope_file` (function, line 221) `def read_scope_file(name, sessions_dir)`
  - `read_allowlist` (function, line 243) `def read_allowlist(sessions_dir)`
  - `read_denylist` (function, line 255) `def read_denylist(sessions_dir)`
  - `scope_verdict` (function, line 267) `def scope_verdict(target, resolver, allowlist, denylist)`
  - `network_verdict` (function, line 319) `def network_verdict(network, allowlist, denylist)`
  - `_networks_of` (function, line 371) `def _networks_of(entries)`
  - `_address_denied` (function, line 383) `def _address_denied(address, denylist)`
  - `_entry_denied` (function, line 396) `def _entry_denied(text, lowered, denylist)`
  - `command_scope_verdict` (function, line 415) `def command_scope_verdict(command, resolver, allowlist, denylist)`
  - `get` (method, line 86) `def get(self, name, now)`
  - `put` (method, line 105) `def put(self, name, values, now)`
  - `_keep` (function, line 155) `def _keep(start, value)`
- Imported by: [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py)

## modules/lazy_search.py
- Doc: Lazy saved-search grammar over the engagement database.
- Layer: utility
- Language: py
- Symbols:
  - `SearchTerm` (class, line 65) `class SearchTerm`
  - `Query` (class, line 80) `class Query`
  - `parse` (function, line 94) `def parse(query)`
  - `execute` (function, line 132) `def execute(db, query, workspace_name, db_path)`
  - `_row_match` (function, line 178) `def _row_match(parsed, row, is_host)`
  - `_term_hit` (function, line 202) `def _term_hit(term, row, is_host)`
  - `_searchable` (function, line 235) `def _searchable(row, is_host)`
  - `_canon` (function, line 267) `def _canon(key, value)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py)
- Imported by: [`skills/mcp_tools/lazysearch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/lazysearch.py)

## modules/lazy_sentinel.py
- Doc: Internal-network sentinel for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `ingest_spool` (function, line 41) `def ingest_spool(path)`
  - `_parse_line` (function, line 69) `def _parse_line(line)`
  - `_parse_grepable` (function, line 77) `def _parse_grepable(line)`
  - `_parse_tsv` (function, line 104) `def _parse_tsv(line)`
  - `validate_ranges` (function, line 122) `def validate_ranges(ranges)`
  - `provision_blob` (function, line 151) `def provision_blob(ranges, spool_path, spool_dir)`
  - `dispatch_line` (function, line 205) `def dispatch_line(client_id, blob)`
  - `_split_product_version` (function, line 225) `def _split_product_version(block)`
  - `_sightings` (function, line 239) `def _sightings(hosts)`
  - `save_sightings` (function, line 256) `def save_sightings(sightings, path)`
  - `load_sightings` (function, line 289) `def load_sightings(path)`
  - `_atomic_json` (function, line 321) `def _atomic_json(path, data)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feedmatch.py)

## modules/lazy_skill_mirror.py
- Doc: Mirror LazyOwn skills for Hermes discovery.
- Layer: utility
- Language: py
- Symbols:
  - `_split_frontmatter` (function, line 30) `def _split_frontmatter(text)`
  - `_hermes_frontmatter` (function, line 45) `def _hermes_frontmatter(name, fields)`
  - `available_skills` (function, line 67) `def available_skills()`
  - `mirror_skill` (function, line 78) `def mirror_skill(name)`
  - `mirror_all` (function, line 106) `def mirror_all()`
  - `_hermes_config_path` (function, line 112) `def _hermes_config_path()`
  - `register_external_dirs` (function, line 117) `def register_external_dirs()`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py)

## modules/lazy_skills.py
- Doc: Skill context injection for planner/worker prompts.
- Layer: utility
- Language: py
- Symbols:
  - `_frontmatter` (function, line 28) `def _frontmatter(text)`
  - `_skill_files` (function, line 42) `def _skill_files()`
  - `_load` (function, line 53) `def _load(path)`
  - `list_skills` (function, line 93) `def list_skills()`
  - `get_skill` (function, line 99) `def get_skill(name)`
  - `match_skills` (function, line 110) `def match_skills(text, limit)`
  - `skills_context` (function, line 126) `def skills_context(text, explicit, auto, budget)`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## modules/lazy_summarizer.py
- Doc: Bounded chain summarizer for the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_text_of` (function, line 26) `def _text_of(record)`
  - `should_compact` (function, line 35) `def should_compact(used_chars, budget_chars)`
  - `summarize_chain` (function, line 50) `def summarize_chain(records, budget_chars, complete)`
  - `_digest` (function, line 100) `def _digest(older, complete)`
  - `_truncate_records` (function, line 126) `def _truncate_records(records, budget)`

## modules/lazy_surface_diff.py
- Doc: Surface snapshot and diff: what changed about a host since last look.
- Layer: utility
- Language: py
- Symbols:
  - `snapshot_host` (function, line 52) `def snapshot_host(host)`
  - `fingerprint` (function, line 79) `def fingerprint(state)`
  - `_port_number` (function, line 85) `def _port_number(key)`
  - `diff_hosts` (function, line 93) `def diff_hosts(before, after)`
  - `_load_previous` (function, line 149) `def _load_previous(path)`
  - `current_snapshots` (function, line 160) `def current_snapshots(world)`
  - `refresh` (function, line 192) `def refresh(world, sessions_dir)`
  - `last_diff` (function, line 240) `def last_diff(sessions_dir)`
  - `changed_hosts` (function, line 259) `def changed_hosts(limit, sessions_dir)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_finding_integrity.py)

## modules/lazy_taint.py
- Doc: Detect agent-directed instructions hidden in untrusted tool output.
- Layer: utility
- Language: py
- Symbols:
  - `TaintSignal` (class, line 35) `class TaintSignal`
  - `scan_text` (function, line 105) `def scan_text(text)`
  - `render_note` (function, line 128) `def render_note(signals)`
  - `taint_note` (function, line 147) `def taint_note(text)`
- Imported by: [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`tests/test_lazy_taint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_taint.py)

## modules/lazy_timeline.py
- Doc: Lazy engagement timeline for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `resolve_hostnames` (function, line 36) `def resolve_hostnames(names, resolver)`
  - `_getaddrinfo_resolver` (function, line 60) `def _getaddrinfo_resolver(name)`
  - `record` (function, line 66) `def record(state_path, snaps_dir, keep, dns)`
  - `record_quiet` (function, line 111) `def record_quiet(state_path, snaps_dir, keep, dns)`
  - `find_snapshots` (function, line 135) `def find_snapshots(snaps_dir)`
  - `diff` (function, line 151) `def diff(_old, _new)`
  - `show` (function, line 182) `def show(snaps_dir, last)`
  - `_default_state_path` (function, line 204) `def _default_state_path()`
  - `_extract_hosts` (function, line 211) `def _extract_hosts(state)`
  - `_host_diff` (function, line 233) `def _host_diff(ip, before, after)`
  - `_zombies` (function, line 280) `def _zombies(_old_snapshot, snapshot)`
  - `_prune` (function, line 314) `def _prune(paths, keep)`
  - `_load` (function, line 323) `def _load(source)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`tests/test_lazy_intel_wiring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_intel_wiring.py)

## modules/lazy_triage.py
- Doc: Triage doctrine: evidence floors, verdict algebra and signature dedup.
- Layer: utility
- Language: py
- Symbols:
  - `rank` (function, line 42) `def rank(verdict)`
  - `hard_evidence` (function, line 47) `def hard_evidence(kind, facts)`
  - `apply_rules` (function, line 80) `def apply_rules(verdict, kind, facts)`
  - `signature_for` (function, line 108) `def signature_for(kind, fields)`
  - `SignatureStore` (class, line 135) `class SignatureStore`
  - `__init__` (method, line 138) `def __init__(self, sessions_dir, ttl)`
  - `fresh_signature` (method, line 144) `def fresh_signature(self, signature, now)`
  - `reset` (method, line 162) `def reset(self)`
  - `_load` (method, line 166) `def _load(self)`
  - `_save` (method, line 176) `def _save(self, store)`
- Imported by: [`tests/test_lazy_triage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_triage.py)

## modules/lazy_verify.py
- Doc: Structured read-only verification of loop findings.
- Layer: utility
- Language: py
- Symbols:
  - `_cap` (function, line 50) `def _cap(text, cap)`
  - `_host_port` (function, line 55) `def _host_port(finding_text, poc)`
  - `plan_checks` (function, line 82) `def plan_checks(finding_text, poc)`
  - `_nmap_available` (function, line 135) `def _nmap_available()`
  - `run_check` (function, line 145) `def run_check(check, executor)`
  - `verdict_from_checks` (function, line 221) `def verdict_from_checks(checks_results)`
  - `verify_finding` (function, line 239) `def verify_finding(finding_text, poc, executor)`
  - `_add` (function, line 102) `def _add(kind, command, check_port)`
- Depends on: [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py)

## modules/lazy_world_diff.py
- Doc: World-surface diff: host snapshots, change detection, ghost liveness.
- Layer: utility
- Language: py
- Symbols:
  - `SurfaceChange` (class, line 65) `class SurfaceChange`
  - `host_snapshot` (function, line 78) `def host_snapshot(world, ip)`
  - `snapshot_fingerprint` (function, line 119) `def snapshot_fingerprint(state)`
  - `_port_number` (function, line 124) `def _port_number(key)`
  - `diff_snapshots` (function, line 131) `def diff_snapshots(before, after)`
  - `_changes_path` (function, line 172) `def _changes_path(sessions_dir)`
  - `_load_changes` (function, line 176) `def _load_changes(sessions_dir)`
  - `_as_change` (function, line 192) `def _as_change(change)`
  - `record_changes` (function, line 200) `def record_changes(changes, sessions_dir, now)`
  - `recent_changes` (function, line 260) `def recent_changes(sessions_dir, days, host)`
  - `prune_changes` (function, line 270) `def prune_changes(sessions_dir, keep_days)`
  - `load_host_snapshots` (function, line 290) `def load_host_snapshots(sessions_dir)`
  - `save_host_snapshots` (function, line 301) `def save_host_snapshots(snapshots, sessions_dir)`
  - `campaign_snapshots` (function, line 312) `def campaign_snapshots(sessions_dir)`
  - `ghost_endpoints` (function, line 366) `def ghost_endpoints(snapshot, limit)`
  - `name_resolves` (function, line 395) `def name_resolves(host, resolver)`
  - `_default_resolve` (function, line 406) `def _default_resolve(host)`
  - `_default_probe` (function, line 415) `def _default_probe(ip, port, scheme, host)`
  - `load_ghosts` (function, line 435) `def load_ghosts(sessions_dir)`
  - `ghost_state_apply` (function, line 447) `def ghost_state_apply(host, answers, sessions_dir, now)`
  - `find_ghost_hosts` (function, line 489) `def find_ghost_hosts(candidates, snapshots, checker, resolver, cap)`
  - `snapshot_engagement` (function, line 528) `def snapshot_engagement(sessions_dir, now, world)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intel_fusion.py), [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_hostscore.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/sinks/world_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/world_diff.py), [`tests/test_lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_world_diff.py), [`tests/test_mediation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mediation.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_world_diff_retest.py)

## modules/lazyatack.sh
- Doc: Nombre del script: lazyatack.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `mostrar_ayuda` (function, line 21)
  - `validar_ip` (function, line 33)
  - `validar_url` (function, line 49)
  - `descargar_seclists` (function, line 107)
  - `escanear_puertos` (function, line 115)
  - `escanear_puertos_especificos` (function, line 121)
  - `enumerar_http` (function, line 127)
  - `iniciar_servidor_http` (function, line 133)
  - `configurar_netcat` (function, line 139)
  - `enviar_archivo_netcat` (function, line 145)
  - `verificar_conectividad` (function, line 151)
  - `verificar_curl` (function, line 158)
  - `configurar_shell_reversa` (function, line 165)
  - `escuchar_shell` (function, line 171)
  - `monitorear_procesos` (function, line 177)
  - `ejecutar_wfuzz` (function, line 188)
  - `comprobar_sudo` (function, line 194)
  - `explotar_lfi` (function, line 200)
  - `configurar_tty` (function, line 206)
  - `eliminar_archivos` (function, line 217)
  - `obtener_root_shell` (function, line 223)
  - `enumerar_suid` (function, line 230)
  - `listar_timers` (function, line 236)
  - `comprobar_rutas` (function, line 242)
  - `abusar_tar` (function, line 248)
  - `enumerar_puertos` (function, line 254)
  - `eliminar_contenedores_docker` (function, line 260)
  - `escanear_red` (function, line 266)
  - `menu_servidor` (function, line 272)
  - `menu_cliente` (function, line 307)

## modules/lazybeacon_server.py
- Doc: Server-side LazyBeacon/2 transport session and framing helpers.
- Layer: utility
- Language: py
- Symbols:
  - `ProtocolServerState` (class, line 29) `class ProtocolServerState`
  - `state_from_config` (function, line 105) `def state_from_config(app_config)`
  - `_sessions_dir` (function, line 114) `def _sessions_dir(app_config)`
  - `_safe_client` (function, line 124) `def _safe_client(client_id)`
  - `_queue_path` (function, line 130) `def _queue_path(app_config, client_id)`
  - `_read_queue` (function, line 141) `def _read_queue(path)`
  - `peek_command` (function, line 149) `def peek_command(app_config, client_id)`
  - `_ack_command` (function, line 159) `def _ack_command(app_config, client_id, command)`
  - `_append_history` (function, line 175) `def _append_history(app_config, client_id, record)`
  - `accept_report` (function, line 195) `def accept_report(app_config, client_id, payload)`
  - `encode_handshake_response` (function, line 214) `def encode_handshake_response(reply, session_id)`
  - `__init__` (method, line 32) `def __init__(self)`
  - `create_session` (method, line 39) `def create_session(self, keys, client_id)`
  - `client_for` (method, line 48) `def client_for(self, session_id)`
  - `bind_client` (method, line 53) `def bind_client(self, session_id, client_id)`
  - `keys_for` (method, line 65) `def keys_for(self, session_id)`
  - `next_counter` (method, line 69) `def next_counter(self, session_id)`
  - `seal_to_beacon` (method, line 76) `def seal_to_beacon(self, session_id, plaintext)`
  - `open_from_beacon` (method, line 84) `def open_from_beacon(self, session_id, frame, aad)`
  - `drop` (method, line 96) `def drop(self, session_id)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/beacon_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_protocol.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/security_sanitizers.py)
- Imported by: [`lazyc2/blueprints/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/beacon_creator.py)

## modules/lazybox.py
- Doc: LazyBox — gym catalogue, launch surface and gamification intelligence.
- Layer: utility
- Language: py
- Symbols:
  - `_cached` (function, line 34) `def _cached(cache, ttl, builder)`
  - `cached_scenario_rows` (function, line 59) `def cached_scenario_rows()`
  - `cached_family_rows` (function, line 64) `def cached_family_rows()`
  - `_challenge_rows` (function, line 69) `def _challenge_rows()`
  - `_scenario_rows` (function, line 100) `def _scenario_rows()`
  - `_vm_scenario_row` (function, line 151) `def _vm_scenario_row(name, info)`
  - `_range_rows` (function, line 178) `def _range_rows()`
  - `_winbox_lab_row` (function, line 226) `def _winbox_lab_row()`
  - `_external_lab_row` (function, line 268) `def _external_lab_row()`
  - `_vm_lab_rows` (function, line 306) `def _vm_lab_rows()`
  - `_payload` (function, line 321) `def _payload()`
  - `_family_row` (function, line 331) `def _family_row(family, source, description)`
  - `_family_rows` (function, line 359) `def _family_rows()`
  - `_operator_state` (function, line 514) `def _operator_state()`
  - `scoreboard` (function, line 524) `def scoreboard()`
  - `challenge_intel` (function, line 542) `def challenge_intel(challenge_id)`
  - `_killchain_snapshot` (function, line 580) `def _killchain_snapshot()`
  - `_attempt_history` (function, line 590) `def _attempt_history(challenge_id)`
  - `catalogue` (function, line 602) `def catalogue()`
  - `start_challenge` (function, line 634) `def start_challenge(challenge_id, target, spin_lab, notify)`
  - `submit_challenge` (function, line 647) `def submit_challenge(techniques_used, success, run_id)`
  - `stop_challenges` (function, line 659) `def stop_challenges(selector)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/engagement_state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/engagement_state.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py), [`modules/lab_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lab_runtime.py), [`modules/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/voidbox_gym.py)
- Imported by: [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/lazybox.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazybox.py)

## modules/lazybrutesshuserenum.sh
- Doc: Función para manejar el interruptor de señal Ctrl+C
- Layer: utility
- Language: sh

## modules/lazyclonewars.sh
- Doc: Lista de repositorios (nombre y URL)
- Layer: utility
- Language: sh

## modules/lazycloud.py
- Doc: Cloud-native attack module for AWS, Azure, and GCP.
- Layer: utility
- Language: py
- Symbols:
  - `CloudResource` (class, line 87) `class CloudResource`
  - `CloudFinding` (class, line 98) `class CloudFinding`
  - `CloudMetadataHarvester` (class, line 108) `class CloudMetadataHarvester`
  - `CloudBucketEnumerator` (class, line 248) `class CloudBucketEnumerator`
  - `CloudIAMEnumerator` (class, line 342) `class CloudIAMEnumerator`
  - `CloudScanner` (class, line 390) `class CloudScanner`
  - `__init__` (method, line 111) `def __init__(self, timeout)`
  - `session` (method, line 116) `def session(self)`
  - `_get` (method, line 122) `def _get(self, url, headers)`
  - `harvest_aws` (method, line 139) `def harvest_aws(self)`
  - `harvest_azure` (method, line 184) `def harvest_azure(self)`
  - `harvest_gcp` (method, line 208) `def harvest_gcp(self)`
  - `harvest_all` (method, line 231) `def harvest_all(self)`
  - `__init__` (method, line 251) `def __init__(self, timeout)`
  - `session` (method, line 256) `def session(self)`
  - `_check_url` (method, line 262) `def _check_url(self, url)`
  - `enumerate_s3` (method, line 278) `def enumerate_s3(self, prefix, buckets)`
  - `enumerate_azure_storage` (method, line 303) `def enumerate_azure_storage(self, prefix, accounts)`
  - `enumerate_gcp_storage` (method, line 321) `def enumerate_gcp_storage(self, prefix, buckets)`
  - `enumerate_aws_iam` (method, line 345) `def enumerate_aws_iam(self, access_key, secret_key, session_token)`
  - `__init__` (method, line 393) `def __init__(self, target_domain, timeout)`
  - `full_scan` (method, line 400) `def full_scan(self, target_prefix, sessions_dir)`
  - `quick_metadata` (method, line 456) `def quick_metadata(self)`
  - `quick_buckets` (method, line 460) `def quick_buckets(self, prefix)`
  - `_aws_sig` (function, line 361) `def _aws_sig(key, msg)`
  - `_sign` (function, line 364) `def _sign(key, msg)`
- Imported by: [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud.py)

## modules/lazycurl.sh
- Doc: Nombre del script: lazycurl.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `ctrl_c` (function, line 23)
  - `show_help` (function, line 29)
  - `execute_curl` (function, line 52)

## modules/lazydorks.py
- Doc: LazyDorks: target-aware Google and GitHub dork generator for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `categories` (function, line 96) `def categories()`
  - `queries` (function, line 101) `def queries(category, domain, org)`
  - `all_queries` (function, line 123) `def all_queries(domain, org)`
  - `write_report` (function, line 137) `def write_report(path, domain, org)`


Next: [KB_modules_p14.md](Agent-KB_modules_p14)
