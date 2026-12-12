# Subsystem: loop (page 1 of 4)
Pages: [KB_loop.md](Agent-KB_loop), [KB_loop_p2.md](Agent-KB_loop_p2), [KB_loop_p3.md](Agent-KB_loop_p3), [KB_loop_p4.md](Agent-KB_loop_p4)

## modules/loop/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_verdict.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/triage_scheduler.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_execution.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_gating.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_memory.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/command_and_control.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/loop_console.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/coverage_ledger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/coverage_ledger.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py), [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/goal_agent.py), [`modules/loop/harness_prompts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/harness_prompts.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_agent.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/task_records.py), [`modules/loop/worker_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agent.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`modules/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sidequest.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ss_cve_context.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py), [`tests/test_beacon_lateral.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_beacon_lateral.py), [`tests/test_beacon_pivot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_beacon_pivot.py), [`tests/test_c2_loop_console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_c2_loop_console.py), [`tests/test_campaign_retrieval.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_campaign_retrieval.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_loop.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_proxy.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_runner.py), [`tests/test_lazy_scope.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_scope.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_llm_orchestrator.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_agentic_planner.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_cli_catalog.py), [`tests/test_loop_cold_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_cold_graph.py), [`tests/test_loop_compaction_parity.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_compaction_parity.py), [`tests/test_loop_deadline_settle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_deadline_settle.py), [`tests/test_loop_findings_flow.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_findings_flow.py), [`tests/test_loop_goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_goal_agent.py), [`tests/test_loop_goal_proof.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_goal_proof.py), [`tests/test_loop_hardening_quickwins.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_hardening_quickwins.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_harness.py), [`tests/test_loop_harness_prompts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_harness_prompts.py), [`tests/test_loop_intercept_rules.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_intercept_rules.py), [`tests/test_loop_lazymode_size.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_lazymode_size.py), [`tests/test_loop_llm_extract.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_llm_extract.py), [`tests/test_loop_llm_router.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_llm_router.py), [`tests/test_loop_model_retry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_model_retry.py), [`tests/test_loop_no_repeat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_no_repeat.py), [`tests/test_loop_parallel_workers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_parallel_workers.py), [`tests/test_loop_planner_contract.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_planner_contract.py), [`tests/test_loop_planner_dedupe.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_planner_dedupe.py), [`tests/test_loop_terminal_fallback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_terminal_fallback.py), [`tests/test_loop_terminal_guard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_terminal_guard.py), [`tests/test_loop_terminal_reason.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_terminal_reason.py), [`tests/test_loop_termination.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_termination.py), [`tests/test_loop_text_tool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_text_tool.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_tokens.py), [`tests/test_loop_tool_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_tool_registry.py), [`tests/test_loop_toolcall_trigger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_toolcall_trigger.py), [`tests/test_loop_trigger_hints.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_trigger_hints.py), [`tests/test_loop_triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_triggered_agent.py), [`tests/test_loop_worker_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_worker_context.py), [`tests/test_loop_worker_terminal.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_worker_terminal.py), [`tests/test_loop_worker_tool_lane.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_worker_tool_lane.py), [`tests/test_loop_worker_writeback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_worker_writeback.py), [`tests/test_loop_wrapup_families.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_wrapup_families.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_orchestrator_yaml.py), [`tests/test_prior_overlay.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_prior_overlay.py), [`tests/test_replay_harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_replay_harness.py), [`tests/test_review_hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_review_hardening.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_task_fsm.py), [`tests/test_trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_trigger_policy.py)

## modules/loop/admission.py
- Doc: FIFO admission control with a durable queue stamp.
- Layer: utility
- Language: py
- Symbols:
  - `AdmissionController` (class, line 16) `class AdmissionController`
  - `__post_init__` (method, line 27) `def __post_init__(self)`
  - `decide` (method, line 30) `def decide(self, task_id, active, now_ns)`
  - `next_task` (method, line 48) `def next_task(self)`
  - `pop` (method, line 54) `def pop(self, task_id)`
  - `reconcile` (method, line 65) `def reconcile(self, active_ids, queued_ids, now_ns)`
- Imported by: [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_tasks.py), [`tests/test_loop_admission.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_admission.py)

## modules/loop/beacon_lateral.py
- Doc: Lateral-movement planning for the autonomous beacon loop.
- Layer: utility
- Language: py
- Symbols:
  - `LateralCommand` (class, line 53) `class LateralCommand`
  - `is_ipv4` (function, line 69) `def is_ipv4(value)`
  - `is_private_peer` (function, line 77) `def is_private_peer(value)`
  - `parse_discovered_ips` (function, line 93) `def parse_discovered_ips(records)`
  - `parse_lateral_outcomes` (function, line 118) `def parse_lateral_outcomes(records)`
  - `_split_ips` (function, line 142) `def _split_ips(raw)`
  - `select_peers` (function, line 147) `def select_peers(discovered)`
  - `common_ports` (function, line 187) `def common_ports(services)`
  - `_push_port` (function, line 213) `def _push_port(ports, value)`
  - `plan_for_peer` (function, line 223) `def plan_for_peer(peer)`
  - `plan_lateral` (function, line 262) `def plan_lateral(peers)`
  - `next_lateral_commands` (function, line 307) `def next_lateral_commands(peers, outcomes, records)`
  - `mechanism_for` (function, line 372) `def mechanism_for(command)`

## modules/loop/beacon_pivot.py
- Doc: Operator-side pivot planning for the autonomous beacon loop.
- Layer: utility
- Language: py
- Symbols:
  - `client_ip` (function, line 42) `def client_ip(client_id)`
  - `parse_socks_ready` (function, line 55) `def parse_socks_ready(records)`
  - `parse_proxy_ready` (function, line 76) `def parse_proxy_ready(records)`
  - `pivot_command` (function, line 97) `def pivot_command(socks_port)`
  - `stop_command` (function, line 109) `def stop_command(socks_port)`
  - `write_proxychains` (function, line 121) `def write_proxychains(sessions_dir, proxy_host, proxy_port)`
  - `proxychains_filter` (function, line 164) `def proxychains_filter(config)`
  - `_run_shell` (function, line 177) `def _run_shell(command)`
  - `run_lateral` (function, line 199) `def run_lateral(peer)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py)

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
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py)
- Imported by: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/agent_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/local_llm_batch.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_memory.py), [`tests/test_campaign_retrieval.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_campaign_retrieval.py)

## modules/loop/channel_secrets.py
- Doc: Channel secret sealing for loop credential stores.
- Layer: utility
- Language: py
- Symbols:
  - `_channel_encryption_key` (function, line 22) `def _channel_encryption_key()`
  - `_encrypt_channel_secret` (function, line 38) `def _encrypt_channel_secret(plaintext)`
  - `_decrypt_channel_secret` (function, line 74) `def _decrypt_channel_secret(stored)`
- Depends on: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/stores.py)

## modules/loop/cold_compactor.py
- Doc: Cold compactor contract extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 21) `def _host()`
  - `ColdCompactor` (class, line 28) `class ColdCompactor`
  - `__init__` (method, line 36) `def __init__(self, graph, activity)`
  - `_cold_path` (method, line 41) `def _cold_path(self)`
  - `_load_cold` (method, line 45) `def _load_cold(self)`
  - `_save_cold` (method, line 49) `def _save_cold(self, payload)`
  - `_bodies_path` (method, line 53) `def _bodies_path(self)`
  - `_load_bodies` (method, line 57) `def _load_bodies(self)`
  - `_save_bodies` (method, line 61) `def _save_bodies(self, payload)`
  - `_request_bodies` (method, line 65) `def _request_bodies(self, blocks, cold)`
  - `_noa_archive` (method, line 114) `def _noa_archive(self, signature, members, anchors)`
  - `noa_archives` (method, line 146) `def noa_archives(self, limit)`
  - `_apply_stored_bodies` (method, line 171) `def _apply_stored_bodies(self, bodies)`
  - `_is_live_intent` (method, line 195) `def _is_live_intent(self, node)`
  - `_foldable` (method, line 199) `def _foldable(self, node)`
  - `hot_set` (method, line 205) `def hot_set(self)`
  - `structural_cold` (method, line 211) `def structural_cold(self, hot)`
  - `_content_versions` (method, line 217) `def _content_versions(self)`
  - `_block_signature` (method, line 223) `def _block_signature(self, members, anchors, versions)`
  - `_group` (method, line 229) `def _group(self, eligible)`
  - `covered_members` (method, line 235) `def covered_members(self)`
  - `on_planner_round` (method, line 247) `def on_planner_round(self)`
  - `compact` (method, line 288) `def compact(self, threshold, mode, debounce_sec)`
  - `expand` (method, line 415) `def expand(self, digest_id, role)`
  - `cold_index` (method, line 439) `def cold_index(self)`
  - `unfolded` (method, line 457) `def unfolded(self, limit)`
  - `digest_overview` (method, line 473) `def digest_overview(self)`
  - `_worker` (function, line 86) `def _worker(work)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/loop/cold_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/cold_graph.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/vocabulary.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/loop/cold_graph.py
- Doc: Cold-graph primitives: hot set, structural cold, signatures and grouping.
- Layer: utility
- Language: py
- Symbols:
  - `is_live_intent` (function, line 15) `def is_live_intent(node)`
  - `is_foldable` (function, line 20) `def is_foldable(node)`
  - `is_digest` (function, line 28) `def is_digest(node)`
  - `hot_set` (function, line 33) `def hot_set(nodes, edges, live)`
  - `structural_cold` (function, line 71) `def structural_cold(nodes, hot, foldable)`
  - `content_versions` (function, line 80) `def content_versions(nodes)`
  - `block_signature` (function, line 89) `def block_signature(members, anchors, versions)`
  - `covered_members` (function, line 99) `def covered_members(nodes)`
  - `group` (function, line 114) `def group(eligible, edges, nodes, min_members)`
  - `_find` (function, line 145) `def _find(value)`
  - `_union` (function, line 151) `def _union(left, right)`
- Imported by: [`modules/loop/cold_compactor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/cold_compactor.py)

## modules/loop/command_sanitize.py
- Doc: Worker command sanitizer: hallucination and target-drift guards.
- Layer: utility
- Language: py
- Symbols:
  - `plausible_command` (function, line 24) `def plausible_command(command)`
  - `looks_like_prose` (function, line 57) `def looks_like_prose(command)`
  - `_is_host_like_target` (function, line 88) `def _is_host_like_target(value)`
  - `_is_file_like_value` (function, line 100) `def _is_file_like_value(value)`
  - `_netcat_idle_timeout` (function, line 149) `def _netcat_idle_timeout(command)`
  - `_sudo_unavailable` (function, line 217) `def _sudo_unavailable(output)`
  - `_is_ip_literal` (function, line 223) `def _is_ip_literal(value)`
  - `_valid_nmap_port_spec` (function, line 237) `def _valid_nmap_port_spec(value)`
  - `strip_framework_prefix` (function, line 258) `def strip_framework_prefix(command)`
  - `repair_worker_command` (function, line 281) `def repair_worker_command(command, target)`
  - `_host_from_token` (function, line 363) `def _host_from_token(token)`
  - `strip_loop_ui_noise` (function, line 428) `def strip_loop_ui_noise(text)`
  - `action_family` (function, line 491) `def action_family(text)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/host_policy.py), [`modules/loop/flags_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/flags_catalog.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_hardening_round.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_agentic_planner.py), [`tests/test_loop_no_repeat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_no_repeat.py)

## modules/loop/control_plane.py
- Doc: Operator control-plane precheck for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `precheck_control` (function, line 23) `def precheck_control(control, target, objective_id, step_n, emit, loop, wait_until_unpaused, poll_interval, max_wait)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py)

## modules/loop/coverage_ledger.py
- Doc: Per-task coverage ledger ported from the LazyOwn planning contract.
- Layer: utility
- Language: py
- Symbols:
  - `_ledger_path` (function, line 27) `def _ledger_path(task_id)`
  - `record` (function, line 32) `def record(task_id, surface, risk_area, outcome, evidence, reason, worker, intent_id)`
  - `entries` (function, line 92) `def entries(task_id, limit)`
  - `gaps` (function, line 114) `def gaps(rows)`
  - `render` (function, line 127) `def render(task_id, wrapup, max_gaps)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)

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
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py)

## modules/loop/deadline.py
- Doc: Task deadline, settle drain, and terminal first-writer-wins.
- Layer: utility
- Language: py
- Symbols:
  - `TaskClock` (class, line 19) `class TaskClock`
  - `first_terminal` (function, line 62) `def first_terminal(current, proposed)`
  - `is_terminal` (function, line 78) `def is_terminal(status)`
  - `settle_plan` (function, line 83) `def settle_plan(inflight, grace_sec)`
  - `final_directive` (function, line 100) `def final_directive()`
  - `expired` (method, line 32) `def expired(self, now)`
  - `settle_deadline` (method, line 45) `def settle_deadline(self)`
  - `in_grace` (method, line 49) `def in_grace(self, now)`
  - `remaining` (method, line 54) `def remaining(self, now)`
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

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

## modules/loop/engine_core.py
- Doc: Engine core extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 35) `def _host()`
  - `LazyLoopEngine` (class, line 42) `class LazyLoopEngine(EngineTaskMixin, EngineGoalsMixin, EngineVerdictMixin, EngineReportingMixin, EngineProxyMixin)`
  - `__init__` (method, line 73) `def __init__(self, shell)`
  - `apply_profile` (method, line 126) `def apply_profile(self, name)`
  - `_sleeper_round` (method, line 195) `def _sleeper_round(self, activity)`
  - `bind_shell` (method, line 220) `def bind_shell(self, shell)`
  - `_register_mediators` (method, line 224) `def _register_mediators(self)`
  - `_register_guardrails` (method, line 235) `def _register_guardrails(self)`
  - `_run_round_guarded` (method, line 253) `def _run_round_guarded(self, task_id, round_index, workers, executor)`
  - `_run_worker_guarded` (method, line 283) `def _run_worker_guarded(self, worker, node, executor)`
  - `ensure_target` (method, line 304) `def ensure_target(self, task_id, target, reason)`
  - `orchestrate` (method, line 331) `def orchestrate(self, goal, task_id, target, max_rounds, workers, timeout_sec, executor)`
  - `blindspot_review` (method, line 354) `def blindspot_review(self, task_id)`
  - `_sync_intel` (method, line 414) `def _sync_intel(self, task_id, activity, force)`
  - `_save_tokens_mode` (method, line 489) `def _save_tokens_mode(self, task_id)`
  - `_sweep_leases` (method, line 497) `def _sweep_leases(self, task_id)`
  - `_settle_deadline` (method, line 529) `def _settle_deadline(self, task_id, activity)`
  - `_run_stage` (method, line 560) `def _run_stage(self, name, fn, default)`
  - `_pre_round_gate` (method, line 594) `def _pre_round_gate(self, task_id)`
  - `run_round` (method, line 620) `def run_round(self, task_id, workers, executor, pool)`
  - `_maybe_blindspot` (method, line 966) `def _maybe_blindspot(self, task_id, activity, stage_enabled, new_intents)`
  - `_drain_triggers` (method, line 1007) `def _drain_triggers(self, task_id, graph)`
  - `_auto_enrich` (method, line 1058) `def _auto_enrich(self, task_id, graph, activity, limit)`
  - `_auto_retest` (method, line 1094) `def _auto_retest(self, task_id, graph, activity, traffic, executor, limit)`
  - `_veto_blocked_from_audit` (method, line 1134) `def _veto_blocked_from_audit(self, task_id)`
  - `_absorb_campaign_lessons` (method, line 1174) `def _absorb_campaign_lessons(self)`
  - `_drain_drafts` (method, line 1193) `def _drain_drafts(self)`
  - `_settle_objectives` (method, line 1211) `def _settle_objectives(self, task_id)`
  - `_write_continuation` (method, line 1242) `def _write_continuation(self, task_id, status)`
  - `_handover_deviations` (method, line 1288) `def _handover_deviations(task_id)`
  - `_handover_credentials` (method, line 1312) `def _handover_credentials(settlement, findings)`
  - `_wrapup_summary` (method, line 1343) `def _wrapup_summary(self, task_id, reason)`
  - `run` (method, line 1384) `def run(self, task_id, max_rounds, workers, executor, timeout_sec)`
  - `_maybe_import_inbox` (method, line 1710) `def _maybe_import_inbox(self)`
  - `_maybe_selfupdate_check` (method, line 1730) `def _maybe_selfupdate_check(self)`
  - `_gate` (function, line 1106) `def _gate(command)`
  - `_get_worker` (function, line 750) `def _get_worker(index)`
  - `_worker_loop` (function, line 779) `def _worker_loop(index)`
  - `_check_host` (function, line 1115) `def _check_host(host)`
  - `_check_network` (function, line 1119) `def _check_network(network)`
  - `_complete` (function, line 387) `def _complete(prompt, max_tokens)`
  - `stage_enabled` (function, line 654) `def stage_enabled(_name)`
  - `_stage_enabled` (function, line 1545) `def _stage_enabled(_name)`
- Depends on: [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/command_scope.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_loop_memory.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/defense_stages.py), [`modules/digest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/digest.py), [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_bridge.py), [`modules/lazy_deviations.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_deviations.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_exposure.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_intel.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_orchestrator_feedback.py), [`modules/lazy_reaper.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_reaper.py), [`modules/lazy_timeline.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_timeline.py), [`modules/lesson_ingestor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lesson_ingestor.py), [`modules/loop/deadline.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/deadline.py), [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_verdict.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/triage_scheduler.py), [`modules/loop/triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/triggered_agent.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/vocabulary.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_core.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py), [`modules/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_audit.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_guardrails.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_triggers.py), [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/mediation/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py), [`modules/selfupdate.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selfupdate.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/findings.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py), [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/trigger_policy.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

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
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/outcome_bus.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

## modules/loop/engine_tasks.py
- Doc: EngineTaskMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineTaskMixin` (class, line 10) `class EngineTaskMixin`
  - `create_task` (method, line 18) `def create_task(self, goal, description)`
  - `spawn_task` (method, line 61) `def spawn_task(self, goal, source_task_ids, description)`
  - `list_tasks` (method, line 113) `def list_tasks(self)`
  - `pause_task` (method, line 143) `def pause_task(self, task_id, reason)`
  - `resume_task` (method, line 156) `def resume_task(self, task_id)`
  - `delete_task` (method, line 168) `def delete_task(self, task_id)`
  - `task_graph` (method, line 204) `def task_graph(self, task_id)`
  - `task_findings` (method, line 212) `def task_findings(self, task_id)`
  - `task_traces` (method, line 233) `def task_traces(self, task_id, query, limit)`
  - `task_node_detail` (method, line 244) `def task_node_detail(self, task_id, node_id)`
  - `_archive_discards` (method, line 252) `def _archive_discards(self, task_id, last_results)`
  - `set_concurrency` (method, line 288) `def set_concurrency(self, limit)`
  - `drain_queue` (method, line 300) `def drain_queue(self, max_tasks, deadline_near)`
  - `admission_check` (method, line 347) `def admission_check(self, task_id)`
  - `_parts` (method, line 370) `def _parts(self, task_id)`
  - `update_finding_report` (method, line 377) `def update_finding_report(self, task_id, finding_id, report)`
  - `_sync_c2_board` (method, line 391) `def _sync_c2_board(self, task_ids)`
  - `order` (function, line 323) `def order(items)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/admission.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/admission.py), [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/goal_agent.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/paths.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/findings.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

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
  - `_publish_fallback_shell` (method, line 576) `def _publish_fallback_shell(self, task_id, target, command, output, activity, reused)`
  - `_engagement_decision` (method, line 629) `def _engagement_decision(self, task_id, round_index, summary)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit/session_manager.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_roles.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/paths.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/outcome_bus.py), [`modules/progress_ledger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/progress_ledger.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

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
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py)
- Imported by: [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_trace.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/loop_state.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ss_cve_context.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_ss_cve_context.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`tests/test_loop_evidence.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_evidence.py)

## modules/loop/evidence_store.py
- Doc: Durable evidence store extracted from ``modules.lazy_loop``.
- Layer: data_access
- Language: py
- Symbols:
  - `_host` (function, line 14) `def _host()`
  - `_now` (function, line 23) `def _now()`
  - `_store_path` (function, line 30) `def _store_path(name)`
  - `_load_json` (function, line 42) `def _load_json(path, default)`
  - `_save_json` (function, line 49) `def _save_json(path, payload)`
  - `_read_jsonl` (function, line 56) `def _read_jsonl(path, limit)`
  - `EvidenceStore` (class, line 63) `class EvidenceStore`
  - `__init__` (method, line 66) `def __init__(self, task_id)`
  - `_load` (method, line 71) `def _load(self)`
  - `add` (method, line 75) `def add(self, finding_id, kind, body)`
  - `verify` (method, line 99) `def verify(self)`
  - `gc` (method, line 119) `def gc(self, valid_findings)`
  - `for_finding` (method, line 135) `def for_finding(self, finding_id)`
  - `read` (method, line 139) `def read(self, evidence_id, offset, length)`
  - `export` (method, line 176) `def export(self, path)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/paths.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/loop/finding_class.py
- Doc: Declared finding class and typed evidence predicates.
- Layer: utility
- Language: py
- Symbols:
  - `class_for_finding` (function, line 136) `def class_for_finding(meta, text)`
  - `evidence_supports_class` (function, line 171) `def evidence_supports_class(class_name, evidence_text)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/loop/finding_service.py
- Doc: Finding service contract extracted from ``modules.lazy_loop``.
- Layer: business_logic
- Language: py
- Symbols:
  - `_host` (function, line 23) `def _host()`
  - `FindingService` (class, line 30) `class FindingService`
  - `__init__` (method, line 33) `def __init__(self, task_id, graph, activity, store)`
  - `_technique_for` (method, line 41) `def _technique_for(vulnclass, text)`
  - `report` (method, line 66) `def report(self, name, summary, poc, severity, vulnclass, intent_id, asset_ids, traffic_refs)`
  - `_drafts_ready_path` (method, line 186) `def _drafts_ready_path(self)`
  - `_draft_report` (method, line 190) `def _draft_report(self, node)`
  - `_reporter_reply` (method, line 245) `def _reporter_reply(self, pool, chain, entry)`
  - `_write_draft` (method, line 261) `def _write_draft(self, finding_id, report, evidence_version)`
  - `apply_drafts` (method, line 279) `def apply_drafts(self)`
  - `set_status` (method, line 316) `def set_status(self, finding_id, status)`
  - `update_report` (method, line 333) `def update_report(self, finding_id, report)`
  - `ranked` (method, line 355) `def ranked(self)`
  - `_work` (function, line 224) `def _work()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/killchain.py), [`modules/loop/findings_flow.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/findings_flow.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/outcome_bus.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)

## modules/loop/findings_flow.py
- Doc: Finding flow primitives: identity, evidence version, retest and deepen.
- Layer: utility
- Language: py
- Symbols:
  - `evidence_version` (function, line 21) `def evidence_version(evidence)`
  - `finding_identity` (function, line 36) `def finding_identity(node_id, finding_id)`
  - `retest_allowed` (function, line 52) `def retest_allowed(status)`
  - `verdict_to_status` (function, line 77) `def verdict_to_status(verdict)`
  - `deepen_prompt` (function, line 89) `def deepen_prompt(finding_text, evidence)`
- Imported by: [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/finding_service.py)

## modules/loop/flags_catalog.py
- Doc: Pure flag-catalogue data for the worker command sanitizer.
- Layer: utility
- Language: py
- Imported by: [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/command_sanitize.py)


Next: [KB_loop_p2.md](Agent-KB_loop_p2)
