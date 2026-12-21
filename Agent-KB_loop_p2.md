# Subsystem: loop (page 2 of 6)
Previous: [KB_loop.md](Agent-KB_loop)

## modules/loop/discovery_gate.py
- Doc: Evidence gate before a route or surface may be declared exhausted.
- Layer: utility
- Language: py
- Symbols:
  - `_as_list` (function, line 70) `def _as_list(value)`
  - `DiscoveryArtifact` (class, line 84) `class DiscoveryArtifact`
  - `is_exhaustion_claim` (function, line 137) `def is_exhaustion_claim(text)`
  - `_clean_host` (function, line 142) `def _clean_host(value)`
  - `extract_hosts` (function, line 165) `def extract_hosts(text)`
  - `_artifacts` (function, line 199) `def _artifacts(graph)`
  - `complete_hosts` (function, line 217) `def complete_hosts(graph)`
  - `record` (function, line 226) `def record(graph, host, artifact, activity, surface)`
  - `check` (function, line 265) `def check(graph, text)`
  - `render` (function, line 311) `def render(graph, host)`
  - `enabled` (function, line 329) `def enabled()`
  - `from_mapping` (method, line 95) `def from_mapping(cls, data)`
  - `missing_checks` (method, line 112) `def missing_checks(self)`
  - `summary` (method, line 127) `def summary(self)`
  - `_add` (function, line 174) `def _add(value)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`tests/test_loop_discovery_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_discovery_gate.py)

## modules/loop/dreamer.py
- Doc: Background memory consolidation with candidate write-back.
- Layer: utility
- Language: py
- Symbols:
  - `_path` (function, line 33) `def _path(task_id)`
  - `_lease_path` (function, line 38) `def _lease_path(task_id)`
  - `_load` (function, line 43) `def _load(task_id)`
  - `_save` (function, line 57) `def _save(task_id, data)`
  - `enabled` (function, line 70) `def enabled(task_id, store)`
  - `_settings` (function, line 94) `def _settings()`
  - `_acquire_lease` (function, line 104) `def _acquire_lease(task_id, ttl)`
  - `_release_lease` (function, line 139) `def _release_lease(path)`
  - `_scrub` (function, line 149) `def _scrub(text, limit)`
  - `collect_sources` (function, line 160) `def collect_sources(graph, activity, limit)`
  - `build_prompt` (function, line 199) `def build_prompt(task_id, sources)`
  - `_parse` (function, line 225) `def _parse(reply, source_keys, cap)`
  - `reflect` (function, line 271) `def reflect(task_id, graph, activity, pool, force, store)`
  - `list_batches` (function, line 351) `def list_batches(task_id, status)`
  - `_batch` (function, line 359) `def _batch(data, batch_id)`
  - `approve` (function, line 367) `def approve(task_id, batch_id, graph, activity, candidate_ids)`
  - `reject` (function, line 419) `def reject(task_id, batch_id)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py)

## modules/loop/duplicate_intent.py
- Doc: In-flight intent dedupe by direction fingerprint plus target or lineage.
- Layer: utility
- Language: py
- Symbols:
  - `in_flight` (function, line 17) `def in_flight(node)`
  - `intent_assets` (function, line 22) `def intent_assets(node)`
  - `intent_parents` (function, line 45) `def intent_parents(node, graph)`
  - `shares_any` (function, line 62) `def shares_any(left, right)`
  - `find_duplicate` (function, line 67) `def find_duplicate(summary, assets, parents, existing, parents_of)`
- Depends on: [`modules/loop/intent_text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intent_text.py)
- Imported by: [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`tests/test_loop_coordination.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_coordination.py)

## modules/loop/engine_core.py
- Doc: Engine core extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 35) `def _host()`
  - `LazyLoopEngine` (class, line 42) `class LazyLoopEngine(EngineTaskMixin, EngineGoalsMixin, EngineVerdictMixin, EngineReportingMixin, EngineProxyMixin)`
  - `__init__` (method, line 73) `def __init__(self, shell)`
  - `apply_profile` (method, line 126) `def apply_profile(self, name)`
  - `_sleeper_round` (method, line 201) `def _sleeper_round(self, activity)`
  - `bind_shell` (method, line 226) `def bind_shell(self, shell)`
  - `_register_mediators` (method, line 230) `def _register_mediators(self)`
  - `_register_guardrails` (method, line 241) `def _register_guardrails(self)`
  - `_run_round_guarded` (method, line 259) `def _run_round_guarded(self, task_id, round_index, workers, executor)`
  - `_run_worker_guarded` (method, line 289) `def _run_worker_guarded(self, worker, node, executor)`
  - `ensure_target` (method, line 310) `def ensure_target(self, task_id, target, reason)`
  - `orchestrate` (method, line 337) `def orchestrate(self, goal, task_id, target, max_rounds, workers, timeout_sec, executor)`
  - `blindspot_review` (method, line 360) `def blindspot_review(self, task_id)`
  - `_sync_intel` (method, line 420) `def _sync_intel(self, task_id, activity, force)`
  - `_save_tokens_mode` (method, line 513) `def _save_tokens_mode(self, task_id)`
  - `_sweep_leases` (method, line 521) `def _sweep_leases(self, task_id)`
  - `_settle_deadline` (method, line 553) `def _settle_deadline(self, task_id, activity)`
  - `_run_stage` (method, line 584) `def _run_stage(self, name, fn, default)`
  - `_pre_round_gate` (method, line 618) `def _pre_round_gate(self, task_id)`
  - `run_round` (method, line 654) `def run_round(self, task_id, workers, executor, pool)`
  - `_maybe_blindspot` (method, line 1033) `def _maybe_blindspot(self, task_id, activity, stage_enabled, new_intents)`
  - `_drain_triggers` (method, line 1074) `def _drain_triggers(self, task_id, graph)`
  - `_auto_enrich` (method, line 1125) `def _auto_enrich(self, task_id, graph, activity, limit)`
  - `_auto_retest` (method, line 1163) `def _auto_retest(self, task_id, graph, activity, traffic, executor, limit)`
  - `_veto_blocked_from_audit` (method, line 1203) `def _veto_blocked_from_audit(self, task_id)`
  - `_absorb_campaign_lessons` (method, line 1243) `def _absorb_campaign_lessons(self)`
  - `_extract_lessons` (method, line 1262) `def _extract_lessons(self, task_id)`
  - `_record_outcome` (method, line 1291) `def _record_outcome(self, task_id)`
  - `_drain_drafts` (method, line 1307) `def _drain_drafts(self)`
  - `_settle_objectives` (method, line 1325) `def _settle_objectives(self, task_id)`
  - `_schedule_dreamer` (method, line 1356) `def _schedule_dreamer(self, task_id)`
  - `_write_continuation` (method, line 1385) `def _write_continuation(self, task_id, status)`
  - `_handover_deviations` (method, line 1431) `def _handover_deviations(task_id)`
  - `_handover_credentials` (method, line 1455) `def _handover_credentials(settlement, findings)`
  - `_wrapup_summary` (method, line 1486) `def _wrapup_summary(self, task_id, reason)`
  - `run` (method, line 1530) `def run(self, task_id, max_rounds, workers, executor, timeout_sec)`
  - `_maybe_import_inbox` (method, line 1866) `def _maybe_import_inbox(self)`
  - `_maybe_selfupdate_check` (method, line 1886) `def _maybe_selfupdate_check(self)`
  - `_gate` (function, line 1175) `def _gate(command)`
  - `_get_worker` (function, line 784) `def _get_worker(index)`
  - `_worker_loop` (function, line 813) `def _worker_loop(index)`
  - `_check_host` (function, line 1184) `def _check_host(host)`
  - `_check_network` (function, line 1188) `def _check_network(network)`
  - `_pass` (function, line 1367) `def _pass()`
  - `_complete` (function, line 393) `def _complete(prompt, max_tokens)`
  - `stage_enabled` (function, line 688) `def stage_enabled(_name)`
  - `_stage_enabled` (function, line 1693) `def _stage_enabled(_name)`
- Depends on: [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_loop_memory.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/defense_stages.py), [`modules/digest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/digest.py), [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_bridge.py), [`modules/lazy_deviations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_deviations.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exposure.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_orchestrator_feedback.py), [`modules/lazy_reaper.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_reaper.py), [`modules/lazy_timeline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_timeline.py), [`modules/lesson_ingestor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lesson_ingestor.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/deadline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/deadline.py), [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tokens.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triage_scheduler.py), [`modules/loop/triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triggered_agent.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`modules/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_audit.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py), [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/selfupdate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selfupdate.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/findings.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py), [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/engine_goals.py
- Doc: EngineGoalsMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineGoalsMixin` (class, line 10) `class EngineGoalsMixin`
  - `add_intent` (method, line 18) `def add_intent(self, task_id, summary, asset_ids, parent_ids, priority)`
  - `set_goals` (method, line 48) `def set_goals(self, task_id, specs)`
  - `edit_goal` (method, line 67) `def edit_goal(self, task_id, goal_id, text)`
  - `delete_goal` (method, line 81) `def delete_goal(self, task_id, goal_id)`
  - `preview_delete_intent` (method, line 94) `def preview_delete_intent(self, task_id, intent_id)`
  - `delete_intent` (method, line 119) `def delete_intent(self, task_id, intent_id, mode, reason)`
  - `_intent_subtree` (method, line 234) `def _intent_subtree(self, graph, intent_id)`
  - `_split_exclusive` (method, line 249) `def _split_exclusive(self, graph, reachable)`
  - `add_hint` (method, line 270) `def add_hint(self, task_id, text)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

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
  - `_finding_list` (method, line 294) `def _finding_list(self, graph)`
  - `loop_graph` (method, line 325) `def loop_graph(self, task_id)`
  - `graph_context` (method, line 396) `def graph_context(self, task_id, top)`
  - `broadcast` (method, line 479) `def broadcast(self, task_id, kinds, query, order, page, per_page, states)`
  - `_broadcast_row` (method, line 556) `def _broadcast_row(self, graph, node)`
  - `broadcast_events` (method, line 605) `def broadcast_events(self, task_id, cursor, batch)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

## modules/loop/engine_tasks.py
- Doc: EngineTaskMixin: Extracted LazyLoopEngine methods (verbatim lift + lazy imports).
- Layer: utility
- Language: py
- Symbols:
  - `EngineTaskMixin` (class, line 10) `class EngineTaskMixin`
  - `create_task` (method, line 18) `def create_task(self, goal, description)`
  - `spawn_task` (method, line 65) `def spawn_task(self, goal, source_task_ids, description)`
  - `list_tasks` (method, line 117) `def list_tasks(self)`
  - `pause_task` (method, line 147) `def pause_task(self, task_id, reason)`
  - `resume_task` (method, line 160) `def resume_task(self, task_id)`
  - `delete_task` (method, line 172) `def delete_task(self, task_id)`
  - `task_graph` (method, line 208) `def task_graph(self, task_id)`
  - `task_findings` (method, line 216) `def task_findings(self, task_id)`
  - `task_traces` (method, line 240) `def task_traces(self, task_id, query, limit)`
  - `task_node_detail` (method, line 251) `def task_node_detail(self, task_id, node_id)`
  - `_archive_discards` (method, line 259) `def _archive_discards(self, task_id, last_results)`
  - `set_concurrency` (method, line 295) `def set_concurrency(self, limit)`
  - `drain_queue` (method, line 307) `def drain_queue(self, max_tasks, deadline_near)`
  - `admission_check` (method, line 354) `def admission_check(self, task_id)`
  - `_parts` (method, line 375) `def _parts(self, task_id)`
  - `update_finding_report` (method, line 382) `def update_finding_report(self, task_id, finding_id, report)`
  - `_sync_c2_board` (method, line 396) `def _sync_c2_board(self, task_ids)`
  - `order` (function, line 330) `def order(items)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/admission.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/admission.py), [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/findings.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/session_manager.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_roles.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/progress_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/progress_ledger.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

## modules/loop/event_store.py
- Doc: SQLite event store for engine events and worker communication.
- Layer: data_access
- Language: py
- Symbols:
  - `_digest` (function, line 68) `def _digest()`
  - `EventStore` (class, line 73) `class EventStore`
  - `shared_store` (function, line 372) `def shared_store()`
  - `fleet_prompt_context` (function, line 381) `def fleet_prompt_context(task_id, limit)`
  - `record_outcome` (function, line 410) `def record_outcome(event)`
  - `__init__` (method, line 81) `def __init__(self, db_path)`
  - `_conn` (method, line 84) `def _conn(self)`
  - `append_event` (method, line 94) `def append_event(self, event)`
  - `events` (method, line 137) `def events(self, task_id, kind, limit)`
  - `events_after` (method, line 172) `def events_after(self, after_id, task_id, kind, limit)`
  - `post_message` (method, line 210) `def post_message(self, task_id, worker, kind, body)`
  - `post_foothold` (method, line 243) `def post_foothold(self, task_id, worker, host, summary)`
  - `messages` (method, line 257) `def messages(self, task_id, kind, since_id, limit, exclude_task)`
  - `footholds` (method, line 298) `def footholds(self, task_id, limit)`
  - `summary` (method, line 310) `def summary(self, task_id)`
  - `prune` (method, line 332) `def prune(self, max_events, max_messages, max_age_sec)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/service.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_trace.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/loop_state.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ss_cve_context.py), [`tests/test_loop_event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_event_store.py), [`tests/test_loop_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_service.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ss_cve_context.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_service.py), [`modules/loop/finding_verification.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_verification.py), [`tests/test_loop_evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_evidence.py)

## modules/loop/evidence_store.py
- Doc: Durable evidence store extracted from ``modules.lazy_loop``.
- Layer: data_access
- Language: py
- Symbols:
  - `_ctx` (function, line 17) `def _ctx()`
  - `_now` (function, line 24) `def _now()`
  - `_store_path` (function, line 31) `def _store_path(name)`
  - `_load_json` (function, line 43) `def _load_json(path, default)`
  - `_save_json` (function, line 50) `def _save_json(path, payload)`
  - `_read_jsonl` (function, line 57) `def _read_jsonl(path, limit)`
  - `EvidenceStore` (class, line 64) `class EvidenceStore`
  - `__init__` (method, line 67) `def __init__(self, task_id)`
  - `_load` (method, line 72) `def _load(self)`
  - `add` (method, line 76) `def add(self, finding_id, kind, body)`
  - `verify` (method, line 100) `def verify(self)`
  - `gc` (method, line 120) `def gc(self, valid_findings)`
  - `for_finding` (method, line 136) `def for_finding(self, finding_id)`
  - `read` (method, line 140) `def read(self, evidence_id, offset, length)`
  - `export` (method, line 177) `def export(self, path)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/execution_guards.py
- Doc: Poll-loop and failure-loop detectors for worker execution.
- Layer: utility
- Language: py
- Symbols:
  - `_env_int` (function, line 120) `def _env_int(value, default)`
  - `_sweep_repeat` (function, line 129) `def _sweep_repeat(value)`
  - `_segments` (function, line 140) `def _segments(command)`
  - `_head` (function, line 145) `def _head(segment)`
  - `classify_command` (function, line 158) `def classify_command(command)`
  - `_digest` (function, line 184) `def _digest(text)`
  - `PollLoopDetector` (class, line 189) `class PollLoopDetector`
  - `FailLoopDetector` (class, line 246) `class FailLoopDetector`
  - `SweepLoopDetector` (class, line 299) `class SweepLoopDetector`
  - `ExecutionGuards` (class, line 397) `class ExecutionGuards`
  - `__init__` (method, line 192) `def __init__(self, repeat, response_hash)`
  - `reset` (method, line 201) `def reset(self)`
  - `observe` (method, line 208) `def observe(self, command, output, failed)`
  - `__init__` (method, line 249) `def __init__(self, repeat)`
  - `reset` (method, line 255) `def reset(self)`
  - `_canonical` (method, line 261) `def _canonical(payload)`
  - `observe` (method, line 268) `def observe(self, tool, payload, output, failed)`
  - `__init__` (method, line 309) `def __init__(self, repeat)`
  - `reset` (method, line 318) `def reset(self)`
  - `_candidate` (method, line 323) `def _candidate(tool, payload, failed)`
  - `_route` (method, line 338) `def _route(tool, payload)`
  - `_input` (method, line 355) `def _input(tool, payload)`
  - `observe` (method, line 359) `def observe(self, tool, payload, output, failed)`
  - `__init__` (method, line 400) `def __init__(self, poll_repeat, fail_repeat, response_hash, sweep_repeat, shadow)`
  - `from_config` (method, line 415) `def from_config(cls)`
  - `observe_command` (method, line 433) `def observe_command(self, command, output, failed)`
  - `observe_tool` (method, line 441) `def observe_tool(self, tool, payload, output, failed)`
  - `note_tool_call` (method, line 451) `def note_tool_call(self, tool)`
  - `reset` (method, line 465) `def reset(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_agent.py), [`tests/test_loop_execution_guards.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_execution_guards.py)

## modules/loop/executor_surface.py
- Doc: Surface-aware command dispatcher for the autonomous-loop executor.
- Layer: utility
- Language: py
- Symbols:
  - `ExecutorSurface` (class, line 16) `class ExecutorSurface`
  - `__init__` (method, line 19) `def __init__(self, shell)`
  - `_timeout` (method, line 52) `def _timeout(self, command, surface)`
  - `_run_sandbox` (method, line 59) `def _run_sandbox(self, text, timeout)`
  - `dispatch` (method, line 69) `def dispatch(self, command, surface)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/custom_tools.py), [`modules/lazy_sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_sandbox.py), [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py)
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)

## modules/loop/finding_class.py
- Doc: Declared finding class and typed evidence predicates.
- Layer: utility
- Language: py
- Symbols:
  - `class_for_finding` (function, line 136) `def class_for_finding(meta, text)`
  - `evidence_supports_class` (function, line 171) `def evidence_supports_class(class_name, evidence_text)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/chain_perceptor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/chain_perceptor.py), [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_service.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_finding_integrity.py)

## modules/loop/finding_fingerprint.py
- Doc: Deterministic finding fingerprints from class, asset and endpoint axes.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_class` (function, line 25) `def normalize_class(value)`
  - `_asset_key` (function, line 31) `def _asset_key(asset_ids, corpus)`
  - `_normalize_path` (function, line 52) `def _normalize_path(path)`
  - `_split_path` (function, line 61) `def _split_path(raw)`
  - `_endpoint_key` (function, line 68) `def _endpoint_key(corpus)`
  - `finding_fingerprint` (function, line 104) `def finding_fingerprint(vulnclass, text)`
  - `node_fingerprint` (function, line 140) `def node_fingerprint(node)`
- Imported by: [`modules/loop/finding_groups.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_groups.py)

## modules/loop/finding_groups.py
- Doc: Group findings by deterministic fingerprint for operator projections.
- Layer: utility
- Language: py
- Symbols:
  - `group_findings` (function, line 11) `def group_findings(findings)`
  - `render` (function, line 47) `def render(groups_payload, limit)`
- Depends on: [`modules/loop/finding_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py)

## modules/loop/finding_service.py
- Doc: Finding service contract extracted from ``modules.lazy_loop``.
- Layer: business_logic
- Language: py
- Symbols:
  - `_host` (function, line 24) `def _host()`
  - `FindingService` (class, line 31) `class FindingService`
  - `__init__` (method, line 34) `def __init__(self, task_id, graph, activity, store)`
  - `_technique_for` (method, line 44) `def _technique_for(vulnclass, text)`
  - `report` (method, line 69) `def report(self, name, summary, poc, severity, vulnclass, intent_id, asset_ids, traffic_refs, poe_level...`
  - `_drafts_ready_path` (method, line 230) `def _drafts_ready_path(self)`
  - `_draft_report` (method, line 234) `def _draft_report(self, node)`
  - `_reporter_reply` (method, line 289) `def _reporter_reply(self, pool, chain, entry)`
  - `_write_draft` (method, line 305) `def _write_draft(self, finding_id, report, evidence_version)`
  - `apply_drafts` (method, line 323) `def apply_drafts(self)`
  - `set_status` (method, line 360) `def set_status(self, finding_id, status)`
  - `update_report` (method, line 377) `def update_report(self, finding_id, report)`
  - `ranked` (method, line 399) `def ranked(self)`
  - `_work` (function, line 268) `def _work()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence.py), [`modules/loop/finding_class.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_class.py), [`modules/loop/findings_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/findings_flow.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/finding_verification.py
- Doc: Explicit finding verification with POE levels and verbatim evidence quotes.
- Layer: utility
- Language: py
- Symbols:
  - `_bodies` (function, line 25) `def _bodies(values)`
  - `derive_fields` (function, line 29) `def derive_fields(poe_level, quotes, bodies)`
  - `assess` (function, line 63) `def assess(poe_level, quotes, proof_bodies)`
  - `attach` (function, line 129) `def attach(meta, verdict)`
- Depends on: [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence.py)

## modules/loop/findings_flow.py
- Doc: Finding flow primitives: identity, evidence version, retest and deepen.
- Layer: utility
- Language: py
- Symbols:
  - `evidence_version` (function, line 19) `def evidence_version(evidence)`
  - `finding_identity` (function, line 34) `def finding_identity(node_id, finding_id)`
  - `retest_allowed` (function, line 50) `def retest_allowed(status)`
  - `verdict_to_status` (function, line 75) `def verdict_to_status(verdict)`
  - `deepen_prompt` (function, line 87) `def deepen_prompt(finding_text, evidence)`
- Imported by: [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_service.py)

## modules/loop/flags_catalog.py
- Doc: Pure flag-catalogue data for the worker command sanitizer.
- Layer: utility
- Language: py
- Imported by: [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_sanitize.py)

## modules/loop/goal_agent.py
- Doc: Goals agent: constraint extraction, scope registration, and goal decomposition.
- Layer: utility
- Language: py
- Symbols:
  - `GoalAgentResult` (class, line 24) `class GoalAgentResult`
  - `_norm_text` (function, line 42) `def _norm_text(value, limit)`
  - `normalize_scope` (function, line 46) `def normalize_scope(kind, value)`
  - `normalize_constraint` (function, line 75) `def normalize_constraint(kind, text)`
  - `normalize_goal` (function, line 92) `def normalize_goal(spec)`
  - `_collect_constraints` (function, line 112) `def _collect_constraints(items)`
  - `_collect_scope` (function, line 125) `def _collect_scope(items)`
  - `_collect_goals` (function, line 141) `def _collect_goals(items)`
  - `_heuristic` (function, line 153) `def _heuristic(goal, description, store, task_id)`
  - `decompose_with_agent` (function, line 171) `def decompose_with_agent(goal, description)`
  - `set_constraints` (function, line 215) `def set_constraints(constraints)`
  - `add_task_scope` (function, line 219) `def add_task_scope(kind, value, reason)`
  - `set_goals` (function, line 226) `def set_goals(goals)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py)
- Imported by: [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py)

## modules/loop/graph.py
- Doc: Exploration graph base: nodes, edges and the per-task graph store.
- Layer: utility
- Language: py
- Symbols:
  - `_now` (function, line 30) `def _now()`
  - `_store_path` (function, line 37) `def _store_path(name)`
  - `_load_json` (function, line 49) `def _load_json(path, default)`
  - `_save_json` (function, line 56) `def _save_json(path, payload)`
  - `_lease_store` (function, line 63) `def _lease_store()`
  - `scrub_secrets` (function, line 70) `def scrub_secrets(text)`
  - `ExplorationNode` (class, line 78) `class ExplorationNode`
  - `ExplorationEdge` (class, line 92) `class ExplorationEdge`
  - `ExplorationGraph` (class, line 100) `class ExplorationGraph`
  - `__init__` (method, line 103) `def __init__(self, task_id)`
  - `_snapshot` (method, line 126) `def _snapshot(self)`
  - `_merge_from_disk` (method, line 135) `def _merge_from_disk(self, raw)`
  - `_commit` (method, line 174) `def _commit(self, mutator)`
  - `_persist` (method, line 206) `def _persist(self)`
  - `add_node` (method, line 210) `def add_node(self, kind, text, state, priority, meta)`
  - `remove_nodes` (method, line 242) `def remove_nodes(self, ids)`
  - `get` (method, line 269) `def get(self, node_id)`
  - `persist` (method, line 273) `def persist(self)`
  - `set_state` (method, line 277) `def set_state(self, node_id, state)`
  - `_node_lease_token` (method, line 289) `def _node_lease_token(self, node)`
  - `_sync_lease` (method, line 298) `def _sync_lease(self, node, state)`
  - `add_edge` (method, line 311) `def add_edge(self, src, dst, kind)`
  - `anchor` (method, line 324) `def anchor(self, node_id, asset_id)`
  - `anchors_for` (method, line 335) `def anchors_for(self, node_id)`
  - `anchored_nodes` (method, line 339) `def anchored_nodes(self, asset_id)`
  - `list` (method, line 343) `def list(self, kind, state)`
  - `children` (method, line 352) `def children(self, node_id, kind)`
  - `parents` (method, line 359) `def parents(self, node_id, kind)`
  - `overview` (method, line 366) `def overview(self)`
  - `reload` (method, line 389) `def reload(self)`
  - `compare_and_claim` (method, line 413) `def compare_and_claim(self, node_id)`
  - `_release_lease` (method, line 473) `def _release_lease(self, node_id, token)`
  - `finding_signature` (method, line 481) `def finding_signature(self, text)`
  - `has_finding` (method, line 487) `def has_finding(self, text)`
  - `node_detail` (method, line 497) `def node_detail(self, node_id)`
  - `list_facts` (method, line 513) `def list_facts(self, query, limit, hot_full)`
  - `record_fact` (method, line 529) `def record_fact(self, text, evidence, confidence, intent_id, asset_ids)`
  - `_do` (function, line 226) `def _do()`
  - `_do` (function, line 260) `def _do()`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/capabilities.py), [`modules/loop/dreamer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/dreamer.py), [`modules/loop/hypotheses.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/hypotheses.py), [`modules/loop/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/service.py), [`static/js/3d-force-graph-1.73.4.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js), [`tests/test_loop_coordination.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_coordination.py), [`tests/test_loop_intent_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_intent_context.py), [`tests/test_loop_planning_wait.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_planning_wait.py), [`tests/test_loop_triage_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_triage_model.py)


Next: [KB_loop_p3.md](Agent-KB_loop_p3)
