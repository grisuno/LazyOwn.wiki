# Subsystem: loop (page 5 of 6)
Previous: [KB_loop_p4.md](Agent-KB_loop_p4)

## modules/loop/surface_manifest.py
- Doc: Declarative parity manifest for operator loop surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `Surface` (class, line 16) `class Surface`
  - `manifest` (function, line 99) `def manifest()`
  - `by_key` (function, line 115) `def by_key(key)`

## modules/loop/target_os.py
- Doc: Target operating-system ground truth for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `detect_target_os` (function, line 42) `def detect_target_os(target, loop)`
  - `os_id_for` (function, line 93) `def os_id_for(detected_os)`
  - `persist_detected_os` (function, line 105) `def persist_detected_os(objective_id, target, detected_os, world_model, emit, load_payload, sessions_dir, payload_file)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## modules/loop/task_brief.py
- Doc: Compact coordination snapshot for planner and worker prompts.
- Layer: utility
- Language: py
- Symbols:
  - `_trunc` (function, line 20) `def _trunc(value, limit)`
  - `_lease_rows` (function, line 26) `def _lease_rows(task_id)`
  - `build` (function, line 36) `def build(task_id, graph, assets, store, recent)`
  - `render` (function, line 151) `def render(brief, max_chars)`
  - `as_json` (function, line 196) `def as_json(brief)`
- Depends on: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/leases.py)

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
- Depends on: [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_task_fsm.py)

## modules/loop/task_outcome.py
- Doc: Production and cost baseline for one loop task.
- Layer: utility
- Language: py
- Symbols:
  - `_store_path` (function, line 19) `def _store_path(name)`
  - `_traffic_count` (function, line 26) `def _traffic_count(task_id)`
  - `build` (function, line 35) `def build(task_id)`
  - `persist` (function, line 111) `def persist(task_id)`
  - `latest` (function, line 137) `def latest(task_id)`
  - `render` (function, line 149) `def render(task_id, persisted)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tokens.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)

## modules/loop/task_records.py
- Doc: Task record stores extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 21) `def _host()`
  - `_now` (function, line 28) `def _now()`
  - `_store_path` (function, line 35) `def _store_path(name)`
  - `_load_json` (function, line 47) `def _load_json(path, default)`
  - `_save_json` (function, line 54) `def _save_json(path, payload)`
  - `_read_jsonl` (function, line 61) `def _read_jsonl(path, limit)`
  - `TaskArchive` (class, line 68) `class TaskArchive`
  - `TaskChat` (class, line 201) `class TaskChat`
  - `save` (method, line 71) `def save(self, task_id)`
  - `list` (method, line 92) `def list(self)`
  - `restore` (method, line 114) `def restore(self, path)`
  - `stats` (method, line 195) `def stats(self)`
  - `say` (method, line 208) `def say(self, task_id, text, pool, session)`
  - `log` (method, line 258) `def log(self, task_id, limit, session)`
  - `sessions` (method, line 265) `def sessions(self, task_id)`
  - `clear` (method, line 274) `def clear(self, task_id, session)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/model_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/model_stream.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/terminal_reason.py
- Doc: Typed terminal reasons and cancellation causes for loop runs.
- Layer: utility
- Language: py
- Symbols:
  - `TerminalReason` (class, line 13) `class TerminalReason(StrEnum)`
  - `CancelCause` (class, line 30) `class CancelCause(StrEnum)`
  - `reason_to_intent_state` (function, line 66) `def reason_to_intent_state(reason)`
  - `is_budget_reason` (function, line 84) `def is_budget_reason(reason)`
  - `is_abort_reason` (function, line 93) `def is_abort_reason(reason)`
  - `fallback_summary` (function, line 102) `def fallback_summary(reason, intent_text)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py)

## modules/loop/tokens.py
- Doc: Token and turn budgets with wrap-up reservation for the lazy loop.
- Layer: utility
- Language: py
- Symbols:
  - `estimate_tokens` (function, line 49) `def estimate_tokens(chars)`
  - `register_llm_sink` (function, line 54) `def register_llm_sink(task_id)`
  - `shared_ledger` (function, line 82) `def shared_ledger()`
  - `TokenLedger` (class, line 90) `class TokenLedger`
  - `TerminationPolicy` (class, line 216) `class TerminationPolicy`
  - `estimate_worker_tokens` (function, line 323) `def estimate_worker_tokens(ledger, task_id)`
  - `_spendable_remaining` (function, line 340) `def _spendable_remaining(verdict, policy)`
  - `_unaffordable` (function, line 357) `def _unaffordable(verdict, remaining, label)`
  - `worker_affordable` (function, line 378) `def worker_affordable(task_id, ledger, policy, intent_id)`
  - `estimate_planner_tokens` (function, line 403) `def estimate_planner_tokens(ledger, task_id)`
  - `planner_affordable` (function, line 420) `def planner_affordable(task_id, ledger, policy, intent_id)`
  - `__init__` (method, line 97) `def __init__(self, db_path)`
  - `_conn` (method, line 103) `def _conn(self)`
  - `charge_chars` (method, line 107) `def charge_chars(self, member, prompt_chars, completion_chars, task_id, intent_id)`
  - `charge` (method, line 124) `def charge(self, task_id, prompt_tokens, completion_tokens, intent_id, member)`
  - `usage` (method, line 146) `def usage(self, task_id, intent_id)`
  - `intent_totals` (method, line 168) `def intent_totals(self, task_id)`
  - `reset` (method, line 188) `def reset(self, task_id)`
  - `counts` (method, line 198) `def counts(self)`
  - `__post_init__` (method, line 225) `def __post_init__(self)`
  - `from_orchestrator` (method, line 231) `def from_orchestrator(cls)`
  - `wrapup_reserve` (method, line 263) `def wrapup_reserve(self, max_tokens)`
  - `guard` (method, line 272) `def guard(self, task_id, ledger, intent_id)`
  - `_sink` (function, line 72) `def _sink(member, prompt_chars, completion_chars)`
  - `_int` (function, line 243) `def _int(key, fallback)`
  - `_float` (function, line 249) `def _float(key, fallback)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_batch.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`modules/loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_trace.py), [`tests/test_loop_task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_task_outcome.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_tokens.py)

## modules/loop/tool_protocol.py
- Doc: Generic JSON tool protocol for completion-only model backends.
- Layer: utility
- Language: py
- Symbols:
  - `run_tool_loop` (function, line 50) `def run_tool_loop()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/tool_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tool_runtime.py)
- Imported by: [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_agentic_planner.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness.py), [`tests/test_loop_tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_tool_protocol.py)

## modules/loop/tool_rag.py
- Doc: Lexical Tool RAG projection over an already-bound tool list.
- Layer: utility
- Language: py
- Symbols:
  - `tokenize` (function, line 51) `def tokenize(text)`
  - `bm25_scores` (function, line 56) `def bm25_scores(query, documents, k1, b)`
  - `project_names` (function, line 97) `def project_names(names, query)`
  - `project_specs` (function, line 153) `def project_specs(specs, query)`
  - `settings` (function, line 193) `def settings()`
  - `enabled` (function, line 203) `def enabled()`
  - `configured_top_k` (function, line 208) `def configured_top_k()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`tests/test_loop_tool_rag.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_tool_rag.py)

## modules/loop/tool_registry.py
- Doc: Tool catalogue and lane resolution for the loop harness.
- Layer: utility
- Language: py
- Symbols:
  - `ToolSeed` (class, line 21) `class ToolSeed`
  - `_seed` (function, line 38) `def _seed(key, desc, agents)`
  - `default_seeds` (function, line 336) `def default_seeds()`
  - `seed_schema` (function, line 341) `def seed_schema(key)`
  - `seeds_for` (function, line 356) `def seeds_for(agent)`
  - `bindings_for` (function, line 369) `def bindings_for(agent)`
  - `scalar_defaults` (function, line 374) `def scalar_defaults(schema)`
  - `inject_defaults` (function, line 389) `def inject_defaults(args, schema)`
  - `guarded` (function, line 404) `def guarded(tool, schema)`
  - `resolve_tools` (function, line 432) `def resolve_tools(agent, tools, bindings, overrides)`
  - `wrapper` (function, line 417) `def wrapper()`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/tool_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tool_runtime.py)
- Imported by: [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py)

## modules/loop/traces.py
- Doc: Shared shaping for the worker-trace tools on both agent lanes.
- Layer: utility
- Language: py
- Symbols:
  - `trace_view` (function, line 18) `def trace_view(activity, intent_id, q, step_ids, limit)`
  - `executed_works` (function, line 60) `def executed_works(graph, q, limit)`
  - `compact_hits` (function, line 86) `def compact_hits(hits, limit)`

## modules/loop/traffic.py
- Doc: Traffic ledger mixin extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_ctx` (function, line 27) `def _ctx()`
  - `_store_path` (function, line 34) `def _store_path(name)`
  - `TrafficMixin` (class, line 39) `class TrafficMixin`
  - `digest_of` (method, line 45) `def digest_of(command, output)`
  - `__init__` (method, line 62) `def __init__(self, task_id)`
  - `_evidence_store` (method, line 68) `def _evidence_store(self)`
  - `record` (method, line 82) `def record(self, kind, command, output, meta)`
  - `_wire_store` (method, line 105) `def _wire_store(self)`
  - `_capture_wire` (method, line 119) `def _capture_wire(self, digest, body)`
  - `wire` (method, line 140) `def wire(self, digest)`
  - `read` (method, line 172) `def read(self, limit)`
  - `search` (method, line 176) `def search(self, query, limit)`
  - `search_host` (method, line 187) `def search_host(self, host, port, limit)`
  - `get` (method, line 215) `def get(self, digest)`
  - `recorder_body` (method, line 236) `def recorder_body(self, digest)`
  - `recorder_blob` (method, line 265) `def recorder_blob(self, digest, part, offset, length)`
  - `templates` (method, line 296) `def templates(self, limit)`
  - `by_template` (method, line 305) `def by_template(self, template, limit)`
  - `bind` (method, line 310) `def bind(self, finding_id, digest, graph, role, note)`
  - `_enrich_finding` (method, line 342) `def _enrich_finding(self, finding_id, graph)`
  - `_preserve_evidence` (method, line 360) `def _preserve_evidence(self, digest)`
  - `_normalize_refs` (method, line 383) `def _normalize_refs(raw)`
  - `evidence` (method, line 400) `def evidence(self, finding_id, graph)`
  - `reorder_evidence` (method, line 409) `def reorder_evidence(self, finding_id, digests, graph)`
  - `export` (method, line 423) `def export(self, path, limit)`
  - `archive` (method, line 430) `def archive(self, label)`
  - `clear` (method, line 436) `def clear(self)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evidence_store.py), [`modules/finding_enrich.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/finding_enrich.py), [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py), [`modules/wire_capture.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/wire_capture.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/triage_model.py
- Doc: Advisory duplicate-finding triage through a small decision model.
- Layer: business_logic
- Language: py
- Symbols:
  - `_settings` (function, line 20) `def _settings()`
  - `threshold` (function, line 30) `def threshold()`
  - `_candidate` (function, line 39) `def _candidate(node)`
  - `build_prompt` (function, line 50) `def build_prompt(candidate, existing)`
  - `_parse` (function, line 81) `def _parse(reply, ids)`
  - `classify` (function, line 121) `def classify(candidate_node, existing_nodes, pool)`
  - `classify_text` (function, line 143) `def classify_text(text, existing_nodes, severity, vulnclass, pool)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py)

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
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`tests/test_triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_triage_scheduler.py)

## modules/loop/triggered_agent.py
- Doc: Triggered specialist agents: an event fires a bounded agent turn.
- Layer: utility
- Language: py
- Symbols:
  - `_config` (function, line 40) `def _config()`
  - `enabled` (function, line 60) `def enabled()`
  - `spec_for` (function, line 65) `def spec_for(hit)`
  - `_system_prompt` (function, line 102) `def _system_prompt(spec, task_id)`
  - `_context` (function, line 114) `def _context(task_id, graph, assets, store, budget)`
  - `_truncate` (function, line 124) `def _truncate(value, limit)`
  - `build_tools` (function, line 130) `def build_tools(task_id, graph, activity, store, only)`
  - `_run_session` (function, line 262) `def _run_session(spec, task_id, system_prompt, prompt, tools, activity)`
  - `_deliver` (function, line 307) `def _deliver(spec, task_id, reply, graph, activity, meta)`
  - `run_one` (function, line 345) `def run_one(spec)`
  - `_run_session_first` (function, line 435) `def _run_session_first(spec, task_id, system_prompt, prompt, tools, activity)`
  - `run_hits` (function, line 441) `def run_hits(hits)`
  - `dispatch_hits` (function, line 489) `def dispatch_hits(hits)`
  - `graph_overview` (function, line 148) `def graph_overview()`
  - `task_goal` (function, line 152) `def task_goal()`
  - `list_findings` (function, line 163) `def list_findings(limit)`
  - `list_facts` (function, line 178) `def list_facts(limit)`
  - `node_detail` (function, line 186) `def node_detail(node_id)`
  - `search_traces` (function, line 190) `def search_traces(query, limit)`
  - `add_hint` (function, line 194) `def add_hint(text)`
  - `_run_spec` (function, line 534) `def _run_spec(spec, key)`
  - `_run_serial` (function, line 564) `def _run_serial()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py)
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`tests/test_loop_triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_triggered_agent.py)

## modules/loop/vocabulary.py
- Doc: Shared loop vocabulary constants.
- Layer: utility
- Language: py
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/cold_compactor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/cold_compactor.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_goals.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_reporting.py), [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_service.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py), [`modules/loop/operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/operator_questions.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`modules/loop/task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_fsm.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_records.py), [`modules/loop/traffic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/traffic.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py)

## modules/loop/worker_agent.py
- Doc: Worker lane contract: what a worker may write, and what settlement may run.
- Layer: utility
- Language: py
- Symbols:
  - `WriteCounts` (class, line 31) `class WriteCounts`
  - `worker_lane_names` (function, line 64) `def worker_lane_names()`
  - `narrow` (function, line 73) `def narrow(tools)`
  - `narrow_specs` (function, line 85) `def narrow_specs(specs)`
  - `settlement_specs` (function, line 97) `def settlement_specs(specs, agent, family)`
  - `settlement_toolset` (function, line 112) `def settlement_toolset(tools, agent, family)`
  - `terminal_state` (function, line 127) `def terminal_state(reason)`
  - `persisted` (method, line 45) `def persisted(self)`
  - `as_dict` (method, line 49) `def as_dict(self)`
  - `add` (method, line 53) `def add(self, kind, count)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## modules/loop/worker_agentic.py
- Doc: WorkerAgenticMixin: Tool-calling agent loop and LLM step planning for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_is_environment_probe` (function, line 209) `def _is_environment_probe(command, intent_text)`
  - `_looks_like_command_fragment` (function, line 240) `def _looks_like_command_fragment(command)`
  - `_parse_text_tool` (function, line 266) `def _parse_text_tool(reply)`
  - `_json_command_values` (function, line 486) `def _json_command_values(text)`
  - `_looks_like_shell_command` (function, line 506) `def _looks_like_shell_command(line)`
  - `_looks_jsonish` (function, line 526) `def _looks_jsonish(text)`
  - `_is_destructive_or_malformed` (function, line 540) `def _is_destructive_or_malformed(command)`
  - `_capable_member_chain` (function, line 556) `def _capable_member_chain(members)`
  - `_planner_temperature` (function, line 579) `def _planner_temperature()`
  - `_verb_of` (function, line 592) `def _verb_of(command)`
  - `_loop_deterministic` (function, line 601) `def _loop_deterministic()`
  - `_is_placeholder_steps` (function, line 616) `def _is_placeholder_steps(steps)`
  - `_strip_command` (function, line 629) `def _strip_command(raw)`
  - `_extract_llm_commands` (function, line 634) `def _extract_llm_commands(reply)`
  - `_try_json_commands` (function, line 683) `def _try_json_commands(text)`
  - `WorkerAgenticMixin` (class, line 722) `class WorkerAgenticMixin`
  - `_push` (function, line 653) `def _push(value)`
  - `_from_data` (function, line 693) `def _from_data(data)`
  - `_agent_checkpoint` (method, line 731) `def _agent_checkpoint(self, intent)`
  - `_drain_steer` (method, line 749) `def _drain_steer(self, intent)`
  - `_ask_operator` (method, line 760) `def _ask_operator(self, intent, question, url, image_path)`
  - `_settle_operator_question` (method, line 803) `def _settle_operator_question(self, intent, outcome)`
  - `_agent_preflight` (method, line 831) `def _agent_preflight(self, intent, command)`
  - `_remote_command_preflight` (method, line 845) `def _remote_command_preflight(self, intent, command)`
  - `_beacon_deploy` (method, line 871) `def _beacon_deploy(self, intent, target, wait_s, rounds)`
  - `_auto_bind_finding_traffic` (method, line 923) `def _auto_bind_finding_traffic(self, finding, evidence)`
  - `_agent_tools` (method, line 959) `def _agent_tools(self, intent, executor, transcripts, budget, intercept, retry_state)`
  - `_guard_reset_specs` (method, line 1884) `def _guard_reset_specs(self, specs)`
  - `_agent_verb_catalog` (method, line 1912) `def _agent_verb_catalog(self)`
  - `_agent_os_hint` (method, line 1940) `def _agent_os_hint(self, intent)`
  - `_agent_system_segments` (method, line 1956) `def _agent_system_segments(self, intent)`
  - `_agent_system_prompt` (method, line 2027) `def _agent_system_prompt(self, intent)`
  - `_agentic_try` (method, line 2067) `def _agentic_try(self, intent, outcome, transcripts, executor, budget, intercept, retry_state, deadline)`
  - `_prefer_text_tools` (method, line 2239) `def _prefer_text_tools(self)`
  - `_payload_int` (method, line 2261) `def _payload_int(self, key, default, low, high)`
  - `_text_tool_turns` (method, line 2281) `def _text_tool_turns(self)`
  - `_text_tool_members` (method, line 2285) `def _text_tool_members(self, pool)`
  - `_command_catalog_for_prompt` (method, line 2302) `def _command_catalog_for_prompt(self, intent_text)`
  - `_text_tool_prompt` (method, line 2373) `def _text_tool_prompt(self, intent, target, history, turn, max_turns, context)`
  - `_text_tool_try` (method, line 2487) `def _text_tool_try(self, intent, outcome, transcripts, executor, budget, intercept, retry_state, deadline)`
  - `_with_llm_steps` (method, line 3098) `def _with_llm_steps(self, intent, steps, prior_text)`
  - `_llm_steps` (method, line 3152) `def _llm_steps(self, intent, prior_text)`
  - `_blocked_verbs` (method, line 3323) `def _blocked_verbs(self)`
  - `_guard_rules` (method, line 3341) `def _guard_rules(self)`
  - `_record_llm_decision` (method, line 3363) `def _record_llm_decision(self, intent, prompt, reply, candidates, chosen, filtered)`
  - `_decision_context` (method, line 3415) `def _decision_context(self, intent)`
  - `_guard_filter` (method, line 3461) `def _guard_filter(self, intent, candidates)`
  - `_record_deterministic_decision` (method, line 3492) `def _record_deterministic_decision(self, intent, candidates, chosen, filtered)`
  - `get_intent_context` (function, line 971) `def get_intent_context(intent_id, before, limit)`
  - `run_command` (function, line 988) `def run_command(command, background, surface)`
  - `record_fact` (function, line 1025) `def record_fact(text, confidence, observation_scope)`
  - `report_finding` (function, line 1051) `def report_finding(name, evidence, severity, poe_level, evidence_quotes)`
  - `record_coverage` (function, line 1077) `def record_coverage(surface, risk_area, outcome, evidence, reason)`
  - `record_asset` (function, line 1108) `def record_asset(kind, value)`
  - `search_all_worker_traces` (function, line 1118) `def search_all_worker_traces(query, limit)`
  - `list_worker_traces` (function, line 1127) `def list_worker_traces(q, limit)`
  - `get_worker_trace` (function, line 1133) `def get_worker_trace(intent_id, q, step_ids, limit)`
  - `traffic_search` (function, line 1143) `def traffic_search(query)`
  - `traffic_signals` (function, line 1156) `def traffic_signals(host, limit)`
  - `diff_identity` (function, line 1166) `def diff_identity(baseline_id, comparison_id)`
  - `graph_state` (function, line 1176) `def graph_state()`
  - `task_brief` (function, line 1208) `def task_brief()`
  - `lease_status` (function, line 1214) `def lease_status(intent_id)`
  - `wait_for_lease` (function, line 1225) `def wait_for_lease(intent_id, max_wait_s)`
  - `knowledge_lookup` (function, line 1239) `def knowledge_lookup(source, query, limit)`
  - `skill` (function, line 1248) `def skill(name, args)`
  - `ask_operator` (function, line 1272) `def ask_operator(question, url, image_path)`
  - `record_discovery_coverage` (function, line 1281) `def record_discovery_coverage(host, wordlist, entries_tested, nested_paths, parameters_tested, method_matrix...`
  - `shell_open` (function, line 1310) `def shell_open()`
  - `shell_send` (function, line 1314) `def shell_send(command)`
  - `job_status` (function, line 1325) `def job_status(job_id)`
  - `job_output` (function, line 1333) `def job_output(job_id)`
  - `skill_plan` (function, line 1342) `def skill_plan(phase, target, service, goal, lab, limit)`
  - `experiment_record` (function, line 1367) `def experiment_record(name, hypothesis, outcome, metric, notes, status)`
  - `capture_flag` (function, line 1398) `def capture_flag(text, source)`
  - `install_tool` (function, line 1429) `def install_tool(tool)`
  - `pivot_status` (function, line 1449) `def pivot_status()`
  - `pivot_open` (function, line 1458) `def pivot_open(ip, access_type, credential_id, hostname)`
  - `pivot_close` (function, line 1474) `def pivot_close(ip)`
  - `beacon_deploy` (function, line 1490) `def beacon_deploy(target, wait_s, rounds)`
  - `beacon_status` (function, line 1495) `def beacon_status(client_id, limit)`
  - `beacon_task` (function, line 1504) `def beacon_task(client_id, command)`
  - `_idf` (function, line 2342) `def _idf(token)`
  - `wrapped` (function, line 1903) `def wrapped()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/agent_signal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_signal.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guard_rules.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/harness.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_agent.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_skills.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_skills.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/command_pipeline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_pipeline.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_sanitize.py), [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py), [`modules/loop/execution_guards.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/execution_guards.py), [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/leases.py), [`modules/loop/model_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/model_stream.py), [`modules/loop/noise_governor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/noise_governor.py), [`modules/loop/observation_blindspots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/observation_blindspots.py), [`modules/loop/operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/operator_questions.py), [`modules/loop/prompt_cache.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/prompt_cache.py), [`modules/loop/worker_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agent.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_attribution.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_catalog.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_worker_safety.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_agentic_planner.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deterministic_mode.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness.py), [`tests/test_loop_operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_operator_questions.py), [`tests/test_loop_verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_verb_capabilities.py), [`tests/test_outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_attribution.py)

## modules/loop/worker_core.py
- Doc: Worker core extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 34) `def _host()`
  - `Worker` (class, line 40) `class Worker(WorkerLazymodeMixin, WorkerAgenticMixin, WorkerExecutionMixin, WorkerGatingMixin, WorkerMemoryMixin)`
  - `__init__` (method, line 43) `def __init__(self, name, task_id, assets, graph, activity, traffic, guard, store, shell, ephemeral)`
  - `rebind` (method, line 92) `def rebind(self, assets, graph, activity, traffic, guard, store, shell)`
  - `close` (method, line 115) `def close(self)`
  - `_prior_steps` (method, line 126) `def _prior_steps(self, intent)`
  - `_llm_ready` (method, line 149) `def _llm_ready(self)`
  - `execute` (method, line 163) `def execute(self, intent, executor, timeout_sec)`
  - `_finish` (method, line 529) `def _finish(self, intent, outcome, transcripts, worker_tools, skipped_tools)`
  - `_target_for` (method, line 610) `def _target_for(self, intent)`
  - `_turbo_enabled` (method, line 628) `def _turbo_enabled(self)`
  - `_guard_step` (method, line 639) `def _guard_step(self, intent, command, executor, budget, intercept, retry_state)`
  - `_observe_execution_guards` (method, line 671) `def _observe_execution_guards(self, intent, command, output, failed)`
  - `_record_guard_fact` (method, line 710) `def _record_guard_fact(self, intent, event, command)`
  - `_guard_step_inner` (method, line 742) `def _guard_step_inner(self, intent, command, executor, budget, intercept, retry_state)`
  - `_audit_blocked` (method, line 1082) `def _audit_blocked(self, source, reason, command, intent)`
  - `_run_chained` (method, line 1106) `def _run_chained(self, intent, command, executor, budget, intercept, retry_state)`
  - `_publish_shell_proof` (method, line 1138) `def _publish_shell_proof(self, intent, target, command, output)`
  - `_settle_partial` (method, line 1210) `def _settle_partial(self, intent, transcripts, reason)`
  - `_delta_sink` (method, line 1253) `def _delta_sink(self, intent_id)`
  - `_attempted_families` (method, line 1270) `def _attempted_families(self, exclude_intent)`
  - `_task_executed_commands` (method, line 1304) `def _task_executed_commands(self)`
  - `_sanitize_step` (method, line 1327) `def _sanitize_step(self, intent, command)`
  - `_auto_bind_body_hits` (method, line 1347) `def _auto_bind_body_hits(self, finding, seed)`
  - `_steps_for` (method, line 1399) `def _steps_for(self, intent)`
  - `_credit_goal_from_evidence` (method, line 1507) `def _credit_goal_from_evidence(self, intent, command, output, evidence_id)`
  - `_writeback` (method, line 1544) `def _writeback(self, intent, transcripts, allow_finding)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/chain_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_loop.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/harness.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_roles.py), [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py), [`modules/loop/destructive.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/destructive.py), [`modules/loop/execution_guards.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/execution_guards.py), [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py), [`modules/loop/model_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/model_stream.py), [`modules/loop/observation_blindspots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/observation_blindspots.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_gating.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_attribution.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

## modules/loop/worker_execution.py
- Doc: WorkerExecutionMixin: Command execution, background jobs and persistent-shell lifecycle for a...
- Layer: utility
- Language: py
- Symbols:
  - `_probe_flags_denied` (function, line 40) `def _probe_flags_denied(head, args)`
  - `WorkerExecutionMixin` (class, line 61) `class WorkerExecutionMixin`
  - `_start_background_job` (method, line 73) `def _start_background_job(self, command, intent, transcripts, surface)`
  - `_open_shell_session` (method, line 136) `def _open_shell_session(self, intent)`
  - `_send_shell` (method, line 200) `def _send_shell(self, command, intent, timeout_sec)`
  - `_close_shell_session` (method, line 237) `def _close_shell_session(self)`
  - `_denied` (method, line 264) `def _denied(self, command)`
  - `_auto_approve` (method, line 275) `def _auto_approve(self, command)`
  - `_missing_tool` (method, line 314) `def _missing_tool(self, command)`
  - `_run` (method, line 332) `def _run(self, command, executor, surface)`
  - `_resolved_command` (method, line 463) `def _resolved_command(self, command)`
  - `_work` (function, line 100) `def _work()`
  - `_reader` (function, line 187) `def _reader()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/secret_env.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secret_env.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/custom_tools.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_loop_hardening_quickwins.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_hardening_quickwins.py)

## modules/loop/worker_gating.py
- Doc: WorkerGatingMixin: Scope, operating-system and privilege gates for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `WorkerGatingMixin` (class, line 4) `class WorkerGatingMixin`
  - `_replay_active` (method, line 15) `def _replay_active(self)`
  - `_scope_allows_target` (method, line 24) `def _scope_allows_target(self, target)`
  - `_lab_scope_default` (method, line 36) `def _lab_scope_default(self, target)`
  - `_os_gate` (method, line 64) `def _os_gate(self, intent, command)`
  - `_learn_os` (method, line 90) `def _learn_os(self, intent, command, output)`
  - `_sudo_guard` (method, line 114) `def _sudo_guard(self, intent, command)`
  - `_downgrade_privileged` (method, line 143) `def _downgrade_privileged(self, command, target)`
  - `_command_in_scope` (method, line 173) `def _command_in_scope(self, command)`
- Depends on: [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_capabilities.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_replay_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_replay_harness.py)


Next: [KB_loop_p6.md](Agent-KB_loop_p6)
