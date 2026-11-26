# Subsystem: loop (page 1 of 2)
Pages: [KB_loop.md](Agent-KB_loop), [KB_loop_p2.md](Agent-KB_loop_p2)

## modules/loop/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/engine_verdict.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/triage_scheduler.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_execution.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_gating.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_memory.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/event_store.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_agentic.py), [`modules/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/sidequest.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/ss_cve_context.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/conftest.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_loop.py), [`tests/test_lazy_scope.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_scope.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_deterministic_mode.py), [`tests/test_loop_handoff_autopwn.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_handoff_autopwn.py), [`tests/test_loop_leases_integration.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_leases_integration.py), [`tests/test_loop_termination.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_termination.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_tokens.py), [`tests/test_sidequest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_sidequest.py), [`tests/test_target_os.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_target_os.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_task_fsm.py)

## modules/loop/boundary.py
- Doc: Untrusted-data boundary for every LLM-bound surface of the loop.
- Layer: utility
- Language: py
- Symbols:
  - `fence_result` (function, line 33) `def fence_result(content)`
  - `nonce` (function, line 41) `def nonce()`
  - `_fingerprint` (function, line 46) `def _fingerprint(content)`
  - `fence` (function, line 51) `def fence(label, content, value)`
  - `code_tail` (function, line 74) `def code_tail()`
  - `check_leakage` (function, line 79) `def check_leakage(prompt)`
  - `wrap_context_section` (function, line 92) `def wrap_context_section(label, content, sections)`
  - `tail_sections` (function, line 99) `def tail_sections(sections)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/secrets.py)
- Imported by: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/agent_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_loop_boundary.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_boundary.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_citation_judge.py)

## modules/loop/channel_secrets.py
- Doc: Channel secret sealing for loop credential stores.
- Layer: utility
- Language: py
- Symbols:
  - `_channel_encryption_key` (function, line 22) `def _channel_encryption_key()`
  - `_encrypt_channel_secret` (function, line 38) `def _encrypt_channel_secret(plaintext)`
  - `_decrypt_channel_secret` (function, line 74) `def _decrypt_channel_secret(stored)`
- Depends on: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/hardening.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)

## modules/loop/command_sanitize.py
- Doc: Worker command sanitizer: hallucination and target-drift guards.
- Layer: utility
- Language: py
- Symbols:
  - `plausible_command` (function, line 183) `def plausible_command(command)`
  - `looks_like_prose` (function, line 215) `def looks_like_prose(command)`
  - `_is_host_like_target` (function, line 242) `def _is_host_like_target(value)`
  - `_is_file_like_value` (function, line 254) `def _is_file_like_value(value)`
  - `_netcat_idle_timeout` (function, line 303) `def _netcat_idle_timeout(command)`
  - `_sudo_unavailable` (function, line 371) `def _sudo_unavailable(output)`
  - `_is_ip_literal` (function, line 377) `def _is_ip_literal(value)`
  - `_valid_nmap_port_spec` (function, line 391) `def _valid_nmap_port_spec(value)`
  - `repair_worker_command` (function, line 406) `def repair_worker_command(command, target)`
  - `_host_from_token` (function, line 488) `def _host_from_token(token)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/host_policy.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_agentic.py)

## modules/loop/control_plane.py
- Doc: Operator control-plane precheck for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `precheck_control` (function, line 23) `def precheck_control(control, target, objective_id, step_n, emit, loop, wait_until_unpaused, poll_interval, max_wait)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/autonomous_daemon.py), [`tests/test_control_plane.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_control_plane.py)

## modules/loop/daemon_reward.py
- Doc: Single-responsibility contract for the autonomous daemon's RL step reward.
- Layer: utility
- Language: py
- Symbols:
  - `_Trainer` (class, line 85) `class _Trainer(Protocol)`
  - `RLStepResult` (class, line 104) `class RLStepResult`
  - `_shell_evidence` (function, line 116) `def _shell_evidence(output)`
  - `compute_step_reward` (function, line 126) `def compute_step_reward(output, command, phase, success, findings, prev_cmds)`
  - `record_rl_feedback` (function, line 189) `def record_rl_feedback(trainer, source, command, phase, output, success, findings, prev_cmds, prior_ema, detection_prob)`
  - `encode_state` (method, line 88) `def encode_state(self, task_type, engagement_phase, recent_reward_ema)`
  - `update` (method, line 90) `def update(self, state, action, reward, next_state, candidates, detection_prob)`
  - `save` (method, line 100) `def save(self)`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/atomic_exploit_bridge.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/autonomous_daemon.py), [`tests/test_daemon_reward_contract.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_daemon_reward_contract.py)

## modules/loop/decision_log.py
- Doc: Reproducible decision ledger for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `digest` (function, line 51) `def digest(text)`
  - `_canonical` (function, line 68) `def _canonical(value)`
  - `context_digest` (function, line 90) `def context_digest(ctx)`
  - `config_digest` (function, line 115) `def config_digest(config)`
  - `new_run_id` (function, line 137) `def new_run_id()`
  - `DecisionRecord` (class, line 143) `class DecisionRecord`
  - `_rotate` (function, line 182) `def _rotate(path)`
  - `record` (function, line 192) `def record(rec, path)`
  - `read_records` (function, line 221) `def read_records(path)`
  - `filtered_rows` (function, line 248) `def filtered_rows(items)`

## modules/loop/engine_goals.py
- Doc: EngineGoalsMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineGoalsMixin` (class, line 10) `class EngineGoalsMixin`
  - `add_intent` (method, line 18) `def add_intent(self, task_id, summary, asset_ids, parent_ids, priority)`
  - `set_goals` (method, line 47) `def set_goals(self, task_id, specs)`
  - `edit_goal` (method, line 66) `def edit_goal(self, task_id, goal_id, text)`
  - `delete_goal` (method, line 80) `def delete_goal(self, task_id, goal_id)`
  - `preview_delete_intent` (method, line 93) `def preview_delete_intent(self, task_id, intent_id)`
  - `delete_intent` (method, line 118) `def delete_intent(self, task_id, intent_id, mode, reason)`
  - `_intent_subtree` (method, line 233) `def _intent_subtree(self, graph, intent_id)`
  - `_split_exclusive` (method, line 248) `def _split_exclusive(self, graph, reachable)`
  - `add_hint` (method, line 269) `def add_hint(self, task_id, text)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/engine_proxy.py
- Doc: EngineProxyMixin: Recorder-proxy lifecycle and traffic ingestion for the loop engine.
- Layer: utility
- Language: py
- Symbols:
  - `EngineProxyMixin` (class, line 4) `class EngineProxyMixin`
  - `proxy_start` (method, line 16) `def proxy_start(self, host, port, task_id, trust, upstream)`
  - `proxy_stop` (method, line 52) `def proxy_stop(self)`
  - `proxy_status` (method, line 60) `def proxy_status(self)`
  - `proxy_env` (method, line 66) `def proxy_env(self)`
  - `ingest_proxy_traffic` (method, line 75) `def ingest_proxy_traffic(self, task_id, limit)`
  - `search_proxy_body` (method, line 130) `def search_proxy_body(self, task_id, query, limit)`
  - `_maybe_proxy_gc` (method, line 157) `def _maybe_proxy_gc(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/engine_reporting.py
- Doc: EngineReportingMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineReportingMixin` (class, line 13) `class EngineReportingMixin`
  - `export_task_traffic` (method, line 21) `def export_task_traffic(self, task_id)`
  - `export_evidence` (method, line 51) `def export_evidence(self, task_id, dest)`
  - `export_findings_report` (method, line 112) `def export_findings_report(self, task_id, path, fmt)`
  - `status` (method, line 236) `def status(self, task_id)`
  - `graph_overview` (method, line 258) `def graph_overview(self, task_id)`
  - `_finding_list` (method, line 293) `def _finding_list(self, graph)`
  - `loop_graph` (method, line 324) `def loop_graph(self, task_id)`
  - `graph_context` (method, line 395) `def graph_context(self, task_id, top)`
  - `broadcast` (method, line 477) `def broadcast(self, task_id, kinds, query, order, page, per_page, states)`
  - `_broadcast_row` (method, line 554) `def _broadcast_row(self, graph, node)`
  - `broadcast_events` (method, line 603) `def broadcast_events(self, task_id, cursor, batch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_bus.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/engine_tasks.py
- Doc: EngineTaskMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineTaskMixin` (class, line 10) `class EngineTaskMixin`
  - `create_task` (method, line 18) `def create_task(self, goal, description)`
  - `spawn_task` (method, line 66) `def spawn_task(self, goal, source_task_ids, description)`
  - `list_tasks` (method, line 118) `def list_tasks(self)`
  - `pause_task` (method, line 148) `def pause_task(self, task_id, reason)`
  - `resume_task` (method, line 161) `def resume_task(self, task_id)`
  - `delete_task` (method, line 173) `def delete_task(self, task_id)`
  - `task_graph` (method, line 209) `def task_graph(self, task_id)`
  - `task_findings` (method, line 217) `def task_findings(self, task_id)`
  - `task_traces` (method, line 238) `def task_traces(self, task_id, query, limit)`
  - `task_node_detail` (method, line 249) `def task_node_detail(self, task_id, node_id)`
  - `_archive_discards` (method, line 257) `def _archive_discards(self, task_id, last_results)`
  - `set_concurrency` (method, line 293) `def set_concurrency(self, limit)`
  - `drain_queue` (method, line 305) `def drain_queue(self, max_tasks, deadline_near)`
  - `admission_check` (method, line 352) `def admission_check(self, task_id)`
  - `_parts` (method, line 373) `def _parts(self, task_id)`
  - `update_finding_report` (method, line 380) `def update_finding_report(self, task_id, finding_id, report)`
  - `_sync_c2_board` (method, line 394) `def _sync_c2_board(self, task_ids)`
  - `order` (function, line 328) `def order(items)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/sinks/findings.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/engine_verdict.py
- Doc: EngineVerdictMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineVerdictMixin` (class, line 9) `class EngineVerdictMixin`
  - `goal_met` (method, line 17) `def goal_met(self, task_id, reason)`
  - `record_fact` (method, line 29) `def record_fact(self, task_id, text, evidence, intent_id)`
  - `record_verdict` (method, line 38) `def record_verdict(self, task_id, finding_id, verdict, note)`
  - `_evaluate_goal` (method, line 113) `def _evaluate_goal(self, task_id)`
  - `prove_goal` (method, line 270) `def prove_goal(self, task_id, goal_id, evidence_id, reason)`
  - `_foothold_evidence_id` (method, line 305) `def _foothold_evidence_id(self, graph)`
  - `_mark_goals_achieved` (method, line 339) `def _mark_goals_achieved(self, task_id, graph, activity)`
  - `_check_goals` (method, line 374) `def _check_goals(self, task_id, graph, activity)`
  - `_goals_met` (method, line 431) `def _goals_met(self, task_id)`
  - `_foothold_proven` (method, line 439) `def _foothold_proven(self, target, task_id)`
  - `_terminal_autopwn_fallback` (method, line 458) `def _terminal_autopwn_fallback(self, task_id, executor, activity)`
  - `_publish_fallback_shell` (method, line 553) `def _publish_fallback_shell(self, task_id, target, command, output, activity, reused)`
  - `_engagement_decision` (method, line 606) `def _engagement_decision(self, task_id, round_index, summary)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_roles.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_bus.py), [`modules/progress_ledger.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/progress_ledger.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/event_store.py
- Doc: SQLite event store for engine events and worker communication.
- Layer: data_access
- Language: py
- Symbols:
  - `_digest` (function, line 68) `def _digest()`
  - `EventStore` (class, line 73) `class EventStore`
  - `shared_store` (function, line 334) `def shared_store()`
  - `fleet_prompt_context` (function, line 343) `def fleet_prompt_context(task_id, limit)`
  - `record_outcome` (function, line 372) `def record_outcome(event)`
  - `__init__` (method, line 81) `def __init__(self, db_path)`
  - `_conn` (method, line 84) `def _conn(self)`
  - `append_event` (method, line 94) `def append_event(self, event)`
  - `events` (method, line 137) `def events(self, task_id, kind, limit)`
  - `post_message` (method, line 172) `def post_message(self, task_id, worker, kind, body)`
  - `post_foothold` (method, line 205) `def post_foothold(self, task_id, worker, host, summary)`
  - `messages` (method, line 219) `def messages(self, task_id, kind, since_id, limit, exclude_task)`
  - `footholds` (method, line 260) `def footholds(self, task_id, limit)`
  - `summary` (method, line 272) `def summary(self, task_id)`
  - `prune` (method, line 294) `def prune(self, max_events, max_messages, max_age_sec)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_trace.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/sinks/loop_state.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/ss_cve_context.py), [`tests/test_loop_event_store.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_event_store.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_ss_cve_context.py)

## modules/loop/evidence.py
- Doc: Verbatim citation verification and command replay for loop findings.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_ws` (function, line 25) `def normalize_ws(text)`
  - `verbatim_contains` (function, line 30) `def verbatim_contains(quote, source)`
  - `extract_quote` (function, line 37) `def extract_quote(text)`
  - `CitationService` (class, line 49) `class CitationService`
  - `citation_service_from_orchestrator` (function, line 139) `def citation_service_from_orchestrator()`
  - `citation_enabled` (function, line 154) `def citation_enabled()`
  - `__init__` (method, line 56) `def __init__(self, max_age_sec)`
  - `verify` (method, line 59) `def verify(self, quote, traffic)`
  - `replay` (method, line 99) `def replay(self, command, executor, traffic)`
  - `annotate` (method, line 128) `def annotate(self, finding, verification)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_loop_evidence.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_evidence.py)

## modules/loop/finding_class.py
- Doc: Declared finding class and typed evidence predicates.
- Layer: utility
- Language: py
- Symbols:
  - `class_for_finding` (function, line 136) `def class_for_finding(meta, text)`
  - `evidence_supports_class` (function, line 171) `def evidence_supports_class(class_name, evidence_text)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_finding_integrity.py)

## modules/loop/lateral_planner.py
- Doc: Credential- and service-aware lateral movement proposals for the loop.
- Layer: utility
- Language: py
- Symbols:
  - `LateralHost` (class, line 38) `class LateralHost`
  - `LateralCredential` (class, line 55) `class LateralCredential`
  - `LateralProposal` (class, line 74) `class LateralProposal`
  - `plan_lateral` (function, line 92) `def plan_lateral(hosts, credentials)`
  - `_parse_hosts` (function, line 131) `def _parse_hosts(hosts)`
  - `_parse_services` (function, line 160) `def _parse_services(raw)`
  - `_parse_credentials` (function, line 190) `def _parse_credentials(credentials)`
  - `_rank_hosts` (function, line 220) `def _rank_hosts(hosts, credentials)`
  - `_host_proposals` (function, line 231) `def _host_proposals(host, credentials, pivot_prefix)`
  - `_host_has` (function, line 276) `def _host_has(host, ports, names)`
  - `_docker_ports` (function, line 281) `def _docker_ports(host)`
  - `_credential_for` (function, line 291) `def _credential_for(host, credentials, service)`
  - `_credential_command` (function, line 310) `def _credential_command(host, credential, protocol, prefix)`
  - `_is_ipv4` (function, line 322) `def _is_ipv4(value)`
  - `_score` (function, line 223) `def _score(host)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_crack_consumer.py), [`tests/test_loop_lateral_planner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_lateral_planner.py)

## modules/loop/leases.py
- Doc: Claim leases with heartbeat for the lazy loop frontier.
- Layer: utility
- Language: py
- Symbols:
  - `Lease` (class, line 37) `class Lease`
  - `LeaseStore` (class, line 46) `class LeaseStore`
  - `__init__` (method, line 54) `def __init__(self, db_path)`
  - `_conn` (method, line 61) `def _conn(self)`
  - `_now` (method, line 65) `def _now(self)`
  - `try_claim` (method, line 69) `def try_claim(self, task_id, node_id, worker, ttl_sec)`
  - `heartbeat` (method, line 115) `def heartbeat(self, task_id, node_id, ttl_sec)`
  - `settle` (method, line 130) `def settle(self, task_id, node_id)`
  - `release` (method, line 144) `def release(self, task_id, node_id)`
  - `active` (method, line 157) `def active(self, task_id, node_id)`
  - `sweep` (method, line 171) `def sweep(self, now)`
  - `counts` (method, line 207) `def counts(self)`
- Depends on: [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_loop_leases.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_leases.py)

## modules/loop/objective_bootstrap.py
- Doc: Pre-loop bootstrap for an autonomous objective.
- Layer: infrastructure
- Language: py
- Symbols:
  - `ObjectiveBootstrap` (class, line 26) `class ObjectiveBootstrap`
  - `bootstrap_objective` (function, line 46) `def bootstrap_objective(objective_id, objective_text, target, world_model, obs_parser, planner, emit, load_payload)`
- Depends on: [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/enrich.py), [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/goals.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intercept.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/planner.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/autonomous_daemon.py), [`tests/test_objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_objective_bootstrap.py)

## modules/loop/planner_bridge.py
- Doc: Bridge from the technique planner to the loop intent frontier.
- Layer: utility
- Language: py
- Symbols:
  - `planner_bridge_enabled` (function, line 22) `def planner_bridge_enabled()`
  - `technique_candidate_summary` (function, line 34) `def technique_candidate_summary(candidate)`
  - `technique_intents` (function, line 45) `def technique_intents(target, max_candidates)`
  - `bridge_candidates_for_task` (function, line 70) `def bridge_candidates_for_task(target, existing, max_candidates)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/planner.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_loop_planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_planner_bridge.py)

## modules/loop/state_db.py
- Doc: Shared SQLite state substrate for loop modules.
- Layer: utility
- Language: py
- Symbols:
  - `default_db_path` (function, line 22) `def default_db_path()`
  - `connect` (function, line 27) `def connect(db_path)`
  - `thread_connection` (function, line 45) `def thread_connection(db_path)`
- Imported by: [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/leases.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/tokens.py)

## modules/loop/target_os.py
- Doc: Target operating-system ground truth for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `detect_target_os` (function, line 42) `def detect_target_os(target, loop)`
  - `os_id_for` (function, line 93) `def os_id_for(detected_os)`
  - `persist_detected_os` (function, line 105) `def persist_detected_os(objective_id, target, detected_os, world_model, emit, load_payload, sessions_dir, payload_file)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/autonomous_daemon.py)

## modules/loop/task_fsm.py
- Doc: Task status finite state machine for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `InvalidTaskTransition` (class, line 39) `class InvalidTaskTransition(ValueError)`
  - `is_valid_status` (function, line 43) `def is_valid_status(status)`
  - `is_active` (function, line 48) `def is_active(status)`
  - `is_terminal` (function, line 53) `def is_terminal(status)`
  - `allowed_transitions` (function, line 58) `def allowed_transitions(status)`
  - `can_transition` (function, line 76) `def can_transition(current, target)`
  - `require_transition` (function, line 92) `def require_transition(current, target)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_task_fsm.py)

## modules/loop/tokens.py
- Doc: Token and turn budgets with wrap-up reservation for the lazy loop.
- Layer: utility
- Language: py
- Symbols:
  - `estimate_tokens` (function, line 44) `def estimate_tokens(chars)`
  - `register_llm_sink` (function, line 49) `def register_llm_sink()`
  - `shared_ledger` (function, line 64) `def shared_ledger()`
  - `TokenLedger` (class, line 72) `class TokenLedger`
  - `TerminationPolicy` (class, line 178) `class TerminationPolicy`
  - `_sink` (function, line 55) `def _sink(member, prompt_chars, completion_chars)`
  - `__init__` (method, line 79) `def __init__(self, db_path)`
  - `_conn` (method, line 85) `def _conn(self)`
  - `charge_chars` (method, line 89) `def charge_chars(self, member, prompt_chars, completion_chars, task_id, intent_id)`
  - `charge` (method, line 106) `def charge(self, task_id, prompt_tokens, completion_tokens, intent_id, member)`
  - `usage` (method, line 128) `def usage(self, task_id, intent_id)`
  - `reset` (method, line 150) `def reset(self, task_id)`
  - `counts` (method, line 160) `def counts(self)`
  - `__post_init__` (method, line 187) `def __post_init__(self)`
  - `from_orchestrator` (method, line 193) `def from_orchestrator(cls)`
  - `wrapup_reserve` (method, line 225) `def wrapup_reserve(self, max_tokens)`
  - `guard` (method, line 234) `def guard(self, task_id, ledger, intent_id)`
  - `_int` (function, line 205) `def _int(key, fallback)`
  - `_float` (function, line 211) `def _float(key, fallback)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_trace.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_tokens.py)

## modules/loop/triage_scheduler.py
- Doc: Difficulty-triage scheduling for the autonomous multi-target loop.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_clamp01` (function, line 31) `def _clamp01(value)`
  - `estimate_difficulty` (function, line 36) `def estimate_difficulty(facts)`
  - `_item` (function, line 73) `def _item(record)`
  - `TriageScheduler` (class, line 85) `class TriageScheduler`
  - `__init__` (method, line 92) `def __init__(self, stop_loss_attempts, salvage_progress, hard_threshold)`
  - `should_stop` (method, line 110) `def should_stop(self, record)`
  - `route` (method, line 122) `def route(self, record)`
  - `order` (method, line 133) `def order(self, records)`
  - `pick_next` (method, line 172) `def pick_next(self, records)`
  - `normal_key` (function, line 156) `def normal_key(record)`
  - `salvage_key` (function, line 163) `def salvage_key(record)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`tests/test_triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_triage_scheduler.py)

## modules/loop/worker_agentic.py
- Doc: WorkerAgenticMixin: Tool-calling agent loop and LLM step planning for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_is_destructive_or_malformed` (function, line 43) `def _is_destructive_or_malformed(command)`
  - `_capable_member_chain` (function, line 60) `def _capable_member_chain(members)`
  - `_planner_temperature` (function, line 87) `def _planner_temperature()`
  - `_verb_of` (function, line 102) `def _verb_of(command)`
  - `_loop_deterministic` (function, line 112) `def _loop_deterministic()`
  - `_is_placeholder_steps` (function, line 129) `def _is_placeholder_steps(steps)`
  - `_strip_command` (function, line 143) `def _strip_command(raw)`
  - `_extract_llm_commands` (function, line 148) `def _extract_llm_commands(reply)`
  - `_try_json_commands` (function, line 189) `def _try_json_commands(text)`
  - `WorkerAgenticMixin` (class, line 225) `class WorkerAgenticMixin`
  - `_push` (function, line 170) `def _push(value)`
  - `_agent_checkpoint` (method, line 235) `def _agent_checkpoint(self, intent)`
  - `_drain_steer` (method, line 252) `def _drain_steer(self, intent)`
  - `_agent_preflight` (method, line 263) `def _agent_preflight(self, intent, command)`
  - `_agent_tools` (method, line 296) `def _agent_tools(self, intent, executor, transcripts, budget, intercept, retry_state)`
  - `_agent_verb_catalog` (method, line 497) `def _agent_verb_catalog(self)`
  - `_agent_os_hint` (method, line 525) `def _agent_os_hint(self, intent)`
  - `_agent_system_prompt` (method, line 541) `def _agent_system_prompt(self, intent)`
  - `_agentic_try` (method, line 596) `def _agentic_try(self, intent, outcome, transcripts, executor, budget, intercept, retry_state, deadline)`
  - `_with_llm_steps` (method, line 742) `def _with_llm_steps(self, intent, steps, prior_text)`
  - `_llm_steps` (method, line 796) `def _llm_steps(self, intent, prior_text)`
  - `_blocked_verbs` (method, line 953) `def _blocked_verbs(self)`
  - `_guard_rules` (method, line 971) `def _guard_rules(self)`
  - `_record_llm_decision` (method, line 993) `def _record_llm_decision(self, intent, prompt, reply, candidates, chosen, filtered)`
  - `_decision_context` (method, line 1045) `def _decision_context(self, intent)`
  - `_guard_filter` (method, line 1091) `def _guard_filter(self, intent, candidates)`
  - `_record_deterministic_decision` (method, line 1122) `def _record_deterministic_decision(self, intent, candidates, chosen, filtered)`
  - `run_command` (function, line 308) `def run_command(command, background)`
  - `record_fact` (function, line 335) `def record_fact(text)`
  - `report_finding` (function, line 344) `def report_finding(name, evidence, severity)`
  - `traffic_search` (function, line 355) `def traffic_search(query)`
  - `graph_state` (function, line 368) `def graph_state()`
  - `shell_open` (function, line 400) `def shell_open()`
  - `shell_send` (function, line 404) `def shell_send(command)`
  - `job_status` (function, line 408) `def job_status(job_id)`
  - `job_output` (function, line 416) `def job_output(job_id)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/auto_registry.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/guard_rules.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/harness.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_agent.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_skills.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_skills.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/command_sanitize.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_attribution.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_worker_safety.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_deterministic_mode.py), [`tests/test_loop_verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_verb_capabilities.py), [`tests/test_outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_outcome_attribution.py)

## modules/loop/worker_execution.py
- Doc: WorkerExecutionMixin: Command execution, background jobs and persistent-shell lifecycle for a...
- Layer: utility
- Language: py
- Symbols:
  - `WorkerExecutionMixin` (class, line 10) `class WorkerExecutionMixin`
  - `_start_background_job` (method, line 22) `def _start_background_job(self, command, intent, transcripts)`
  - `_open_shell_session` (method, line 55) `def _open_shell_session(self, intent)`
  - `_send_shell` (method, line 90) `def _send_shell(self, command, intent, timeout_sec)`
  - `_close_shell_session` (method, line 126) `def _close_shell_session(self)`
  - `_denied` (method, line 153) `def _denied(self, command)`
  - `_auto_approve` (method, line 164) `def _auto_approve(self, command)`
  - `_missing_tool` (method, line 176) `def _missing_tool(self, command)`
  - `_run` (method, line 192) `def _run(self, command, executor)`
  - `_resolved_command` (method, line 239) `def _resolved_command(self, command)`
  - `_work` (function, line 35) `def _work()`
  - `_reader` (function, line 77) `def _reader()`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/custom_tools.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/worker_gating.py
- Doc: WorkerGatingMixin: Scope, operating-system and privilege gates for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `WorkerGatingMixin` (class, line 6) `class WorkerGatingMixin`
  - `_scope_allows_target` (method, line 17) `def _scope_allows_target(self, target)`
  - `_lab_scope_default` (method, line 27) `def _lab_scope_default(self, target)`
  - `_os_gate` (method, line 53) `def _os_gate(self, intent, command)`
  - `_learn_os` (method, line 79) `def _learn_os(self, intent, command, output)`
  - `_sudo_guard` (method, line 103) `def _sudo_guard(self, intent, command)`
  - `_downgrade_privileged` (method, line 130) `def _downgrade_privileged(self, command, target)`
  - `_command_in_scope` (method, line 160) `def _command_in_scope(self, command)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/verb_capabilities.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

## modules/loop/worker_lazymode.py
- Doc: Code-mode (lazymode) first attempt for the loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_member_sizes_b` (function, line 48) `def _member_sizes_b(members)`
  - `WorkerLazymodeMixin` (class, line 75) `class WorkerLazymodeMixin`
  - `_lazymode_enabled` (method, line 83) `def _lazymode_enabled(self)`
  - `_lazymode_payload` (method, line 97) `def _lazymode_payload()`
  - `_codemode_max_tokens` (method, line 106) `def _codemode_max_tokens(self)`
  - `_codemode_timeout` (method, line 114) `def _codemode_timeout(self)`
  - `_model_too_small` (method, line 122) `def _model_too_small(self, members)`
  - `_sdk_surface` (method, line 150) `def _sdk_surface()`
  - `_recent_facts` (method, line 175) `def _recent_facts(self)`
  - `_codemode_prompt` (method, line 189) `def _codemode_prompt(self, intent, target)`
  - `_extract_script` (method, line 228) `def _extract_script(reply)`
  - `_result_text` (method, line 248) `def _result_text(result)`
  - `_lazymode_try` (method, line 262) `def _lazymode_try(self, intent, outcome, transcripts, executor, budget, deadline)`
  - `_codemode_has_content` (method, line 420) `def _codemode_has_content(result)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/sdk/lazymode/__init__.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_t0027_regressions.py)


Next: [KB_loop_p2.md](Agent-KB_loop_p2)
