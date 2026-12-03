# Subsystem: loop (page 1 of 2)
Pages: [KB_loop.md](Agent-KB_loop), [KB_loop_p2.md](Agent-KB_loop_p2)

## modules/loop/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_verdict.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/triage_scheduler.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_execution.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_gating.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_memory.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/event_store.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`modules/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sidequest.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ss_cve_context.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/conftest.py), [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_asset_gate.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bloodhound_ingest.py), [`tests/test_chain_family.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_chain_family.py), [`tests/test_evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_evidence_store.py), [`tests/test_exploration_graph_concurrency.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_exploration_graph_concurrency.py), [`tests/test_fact_gated_todolist.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_fact_gated_todolist.py), [`tests/test_failure_memory_veto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_failure_memory_veto.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_finding_integrity.py), [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_guardrails.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_agent.py), [`tests/test_lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_engine.py), [`tests/test_lazy_evidence.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_evidence.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_loop.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_proxy.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py), [`tests/test_lazy_scope.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_scope.py), [`tests/test_lazy_streaming.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_streaming.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_worker_safety.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazybox.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_orchestrator.py), [`tests/test_loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_ai_bridge.py), [`tests/test_loop_auto_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_auto_orchestrator.py), [`tests/test_loop_broadcast.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_broadcast.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_citation_judge.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_cli_catalog.py), [`tests/test_loop_cold_overview.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_cold_overview.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_first.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_first.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_mode.py), [`tests/test_loop_force_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_force_graph.py), [`tests/test_loop_guard_audit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_guard_audit.py), [`tests/test_loop_handoff_autopwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_handoff_autopwn.py), [`tests/test_loop_idempotent_retest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_idempotent_retest.py), [`tests/test_loop_intel_projection.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_intel_projection.py), [`tests/test_loop_intent_delete.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_intent_delete.py), [`tests/test_loop_lazymode_first.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_lazymode_first.py), [`tests/test_loop_leases_integration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_leases_integration.py), [`tests/test_loop_llm_resilience.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_llm_resilience.py), [`tests/test_loop_network_scope.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_network_scope.py), [`tests/test_loop_nmap_guard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_nmap_guard.py), [`tests/test_loop_objective_wiring.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_objective_wiring.py), [`tests/test_loop_scope_traffic_evidence.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_scope_traffic_evidence.py), [`tests/test_loop_spawn_side.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_spawn_side.py), [`tests/test_loop_store_race.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_store_race.py), [`tests/test_loop_supervision.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_supervision.py), [`tests/test_loop_technique_deterministic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_technique_deterministic.py), [`tests/test_loop_termination.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_termination.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_tokens.py), [`tests/test_loop_trigger_hints.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_trigger_hints.py), [`tests/test_loop_worker_traces.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_worker_traces.py), [`tests/test_mcp_auto_loop_wrapper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mcp_auto_loop_wrapper.py), [`tests/test_module_registry_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_module_registry_bridge.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_api.py), [`tests/test_orchestrator_triggers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_triggers.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_yaml.py), [`tests/test_planner_initial_access.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_planner_initial_access.py), [`tests/test_security_codeql_batch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_codeql_batch.py), [`tests/test_session_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_brief.py), [`tests/test_sidequest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_sidequest.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_t0027_regressions.py), [`tests/test_target_os.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_target_os.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_task_fsm.py), [`tests/test_trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_trigger_policy.py), [`tests/test_wire_capture.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_wire_capture.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_world_diff_retest.py)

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
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/agent_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_loop_boundary.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_boundary.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_citation_judge.py)

## modules/loop/channel_secrets.py
- Doc: Channel secret sealing for loop credential stores.
- Layer: utility
- Language: py
- Symbols:
  - `_channel_encryption_key` (function, line 22) `def _channel_encryption_key()`
  - `_encrypt_channel_secret` (function, line 38) `def _encrypt_channel_secret(plaintext)`
  - `_decrypt_channel_secret` (function, line 74) `def _decrypt_channel_secret(stored)`
- Depends on: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/stores.py)

## modules/loop/command_sanitize.py
- Doc: Worker command sanitizer: hallucination and target-drift guards.
- Layer: utility
- Language: py
- Symbols:
  - `plausible_command` (function, line 24) `def plausible_command(command)`
  - `looks_like_prose` (function, line 56) `def looks_like_prose(command)`
  - `_is_host_like_target` (function, line 83) `def _is_host_like_target(value)`
  - `_is_file_like_value` (function, line 95) `def _is_file_like_value(value)`
  - `_netcat_idle_timeout` (function, line 144) `def _netcat_idle_timeout(command)`
  - `_sudo_unavailable` (function, line 212) `def _sudo_unavailable(output)`
  - `_is_ip_literal` (function, line 218) `def _is_ip_literal(value)`
  - `_valid_nmap_port_spec` (function, line 232) `def _valid_nmap_port_spec(value)`
  - `repair_worker_command` (function, line 247) `def repair_worker_command(command, target)`
  - `_host_from_token` (function, line 329) `def _host_from_token(token)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/host_policy.py), [`modules/loop/flags_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/flags_catalog.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hardening_round.py)

## modules/loop/control_plane.py
- Doc: Operator control-plane precheck for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `precheck_control` (function, line 23) `def precheck_control(control, target, objective_id, step_n, emit, loop, wait_until_unpaused, poll_interval, max_wait)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`tests/test_control_plane.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_control_plane.py)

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
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`tests/test_daemon_reward_contract.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_daemon_reward_contract.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/paths.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/findings.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_roles.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/paths.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py), [`modules/progress_ledger.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/progress_ledger.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)
- Imported by: [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/deception_alerts.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_trace.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/loop_state.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ss_cve_context.py), [`tests/test_loop_event_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_event_store.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_ss_cve_context.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_loop_evidence.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_evidence.py)

## modules/loop/finding_class.py
- Doc: Declared finding class and typed evidence predicates.
- Layer: utility
- Language: py
- Symbols:
  - `class_for_finding` (function, line 136) `def class_for_finding(meta, text)`
  - `evidence_supports_class` (function, line 171) `def evidence_supports_class(class_name, evidence_text)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_finding_integrity.py)

## modules/loop/flags_catalog.py
- Doc: Pure flag-catalogue data for the worker command sanitizer.
- Layer: utility
- Language: py
- Imported by: [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/command_sanitize.py)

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
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_crack_consumer.py), [`tests/test_loop_lateral_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_lateral_planner.py)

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
- Depends on: [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_loop_leases.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_leases.py)

## modules/loop/objective_bootstrap.py
- Doc: Pre-loop bootstrap for an autonomous objective.
- Layer: infrastructure
- Language: py
- Symbols:
  - `ObjectiveBootstrap` (class, line 26) `class ObjectiveBootstrap`
  - `bootstrap_objective` (function, line 46) `def bootstrap_objective(objective_id, objective_text, target, world_model, obs_parser, planner, emit, load_payload)`
- Depends on: [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/enrich.py), [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/goals.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intercept.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/planner.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`tests/test_objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_objective_bootstrap.py)

## modules/loop/paths.py
- Doc: Loop store paths and persistence primitives (leaf, no framework deps).
- Layer: utility
- Language: py
- Symbols:
  - `now_epoch` (function, line 23) `def now_epoch()`
  - `restrict_file` (function, line 28) `def restrict_file(path)`
  - `store_path` (function, line 36) `def store_path(name)`
  - `load_json` (function, line 67) `def load_json(path, default)`
  - `save_json` (function, line 83) `def save_json(path, payload)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/atomic_store.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_mentions.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_verdict.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/stores.py)

## modules/loop/planner_bridge.py
- Doc: Bridge from the technique planner to the loop intent frontier.
- Layer: utility
- Language: py
- Symbols:
  - `planner_bridge_enabled` (function, line 22) `def planner_bridge_enabled()`
  - `technique_candidate_summary` (function, line 34) `def technique_candidate_summary(candidate)`
  - `technique_intents` (function, line 45) `def technique_intents(target, max_candidates)`
  - `bridge_candidates_for_task` (function, line 70) `def bridge_candidates_for_task(target, existing, max_candidates)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/planner.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_loop_planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_planner_bridge.py)

## modules/loop/state_db.py
- Doc: Shared SQLite state substrate for loop modules.
- Layer: utility
- Language: py
- Symbols:
  - `default_db_path` (function, line 22) `def default_db_path()`
  - `connect` (function, line 27) `def connect(db_path)`
  - `thread_connection` (function, line 45) `def thread_connection(db_path)`
- Imported by: [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/leases.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/tokens.py)

## modules/loop/stores.py
- Doc: Task stores and operator notification for the LazyOwn loop.
- Layer: data_access
- Language: py
- Symbols:
  - `_now` (function, line 34) `def _now()`
  - `_update_json` (function, line 40) `def _update_json(path, mutate, default)`
  - `_store_path` (function, line 59) `def _store_path(name)`
  - `_load_json` (function, line 65) `def _load_json(path, default)`
  - `_save_json` (function, line 71) `def _save_json(path, payload)`
  - `_restrict_file` (function, line 77) `def _restrict_file(path)`
  - `LazyTask` (class, line 84) `class LazyTask`
  - `TodoStore` (class, line 95) `class TodoStore`
  - `TaskStore` (class, line 150) `class TaskStore`
  - `TaskTemplate` (class, line 458) `class TaskTemplate`
  - `TaskCategory` (class, line 501) `class TaskCategory`
  - `CompanyScope` (class, line 528) `class CompanyScope`
  - `ToolCatalog` (class, line 558) `class ToolCatalog`
  - `InterceptQueue` (class, line 602) `class InterceptQueue`
  - `Notifier` (class, line 772) `class Notifier`
  - `__init__` (method, line 98) `def __init__(self, task_id)`
  - `_persist` (method, line 105) `def _persist(self)`
  - `add` (method, line 109) `def add(self, text)`
  - `complete` (method, line 122) `def complete(self, item_id)`
  - `next_pending` (method, line 138) `def next_pending(self)`
  - `as_list` (method, line 145) `def as_list(self)`
  - `__init__` (method, line 153) `def __init__(self)`
  - `_persist` (method, line 158) `def _persist(self)`
  - `create` (method, line 162) `def create(self, goal, description)`
  - `get` (method, line 173) `def get(self, task_id)`
  - `list` (method, line 177) `def list(self)`
  - `set_status` (method, line 181) `def set_status(self, task_id, status)`
  - `pause` (method, line 200) `def pause(self, task_id)`
  - `resume` (method, line 209) `def resume(self, task_id)`
  - `delete` (method, line 218) `def delete(self, task_id)`
  - `active_count` (method, line 227) `def active_count(self, exclude)`
  - `queue` (method, line 231) `def queue(self)`
  - `enqueue` (method, line 236) `def enqueue(self, task_id)`
  - `dequeue_next` (method, line 249) `def dequeue_next(self, order)`
  - `_refresh` (method, line 281) `def _refresh(self)`
  - `set_llm_chain` (method, line 285) `def set_llm_chain(self, task_id, members, active)`
  - `llm_state` (method, line 313) `def llm_state(self, task_id)`
  - `advance_llm` (method, line 319) `def advance_llm(self, task_id)`
  - `set_skills` (method, line 343) `def set_skills(self, task_id, names, auto)`
  - `set_deadline` (method, line 368) `def set_deadline(self, task_id, timeout_sec)`
  - `expired` (method, line 378) `def expired(self, task_id)`
  - `add_constraint` (method, line 384) `def add_constraint(self, task_id, ctype, text, scope)`
  - `add_scope` (method, line 403) `def add_scope(self, task_id, kind, value, reason)`
  - `steer` (method, line 414) `def steer(self, task_id, intent_id, message)`
  - `kill` (method, line 423) `def kill(self, task_id, intent_id)`
  - `steer_for` (method, line 434) `def steer_for(self, task_id, intent_id)`
  - `clear_steer` (method, line 439) `def clear_steer(self, task_id, intent_id)`
  - `killed` (method, line 452) `def killed(self, task_id, intent_id)`
  - `__init__` (method, line 461) `def __init__(self)`
  - `_load` (method, line 465) `def _load(self)`
  - `list` (method, line 469) `def list(self)`
  - `add` (method, line 473) `def add(self, name, goal)`
  - `remove` (method, line 483) `def remove(self, name)`
  - `get` (method, line 493) `def get(self, name)`
  - `__init__` (method, line 504) `def __init__(self, store)`
  - `set` (method, line 509) `def set(self, task_id, category)`
  - `get` (method, line 516) `def get(self, task_id)`
  - `list` (method, line 520) `def list(self, category)`
  - `__init__` (method, line 531) `def __init__(self)`
  - `_load` (method, line 535) `def _load(self)`
  - `add` (method, line 539) `def add(self, name, scope)`
  - `list` (method, line 548) `def list(self)`
  - `match` (method, line 552) `def match(self, value)`
  - `__init__` (method, line 561) `def __init__(self)`
  - `_load` (method, line 565) `def _load(self)`
  - `bindings` (method, line 578) `def bindings(self, agent)`
  - `bind` (method, line 583) `def bind(self, agent, tool)`
  - `unbind` (method, line 592) `def unbind(self, agent, tool)`
  - `_event_for` (method, line 609) `def _event_for(cls, path, item_id)`
  - `_drop_event` (method, line 626) `def _drop_event(cls, path, item_id)`
  - `__init__` (method, line 631) `def __init__(self, task_id)`
  - `_load` (method, line 637) `def _load(self)`
  - `_save` (method, line 641) `def _save(self, payload)`
  - `request` (method, line 645) `def request(self, tool, command, reason, tool_use_id)`
  - `pending` (method, line 668) `def pending(self)`
  - `history` (method, line 672) `def history(self, page, per_page, states, query)`
  - `decide` (method, line 724) `def decide(self, item_id, verdict)`
  - `wait` (method, line 743) `def wait(self, item_id, timeout_sec)`
  - `__init__` (method, line 775) `def __init__(self, store)`
  - `channels` (method, line 779) `def channels(self)`
  - `add_channel` (method, line 787) `def add_channel(self, kind, target, min_severity, extra)`
  - `remove_channel` (method, line 834) `def remove_channel(self, index)`
  - `_send_email` (method, line 847) `def _send_email(channel, line, event)`
  - `emit` (method, line 893) `def emit(self, task_id, event, data)`
  - `_append` (function, line 113) `def _append(payload)`
  - `_mark` (function, line 126) `def _mark(payload)`
  - `_enqueue` (function, line 649) `def _enqueue(payload)`
  - `_flip` (function, line 730) `def _flip(payload)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/channel_secrets.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/paths.py), [`modules/loop/task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/task_fsm.py), [`modules/notify.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/notify.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py)

## modules/loop/target_os.py
- Doc: Target operating-system ground truth for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `detect_target_os` (function, line 42) `def detect_target_os(target, loop)`
  - `os_id_for` (function, line 93) `def os_id_for(detected_os)`
  - `persist_detected_os` (function, line 105) `def persist_detected_os(objective_id, target, detected_os, world_model, emit, load_payload, sessions_dir, payload_file)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py)
- Imported by: [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/stores.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_task_fsm.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_trace.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_tokens.py)


Next: [KB_loop_p2.md](Agent-KB_loop_p2)
