# Subsystem: apt_distil

## modules/apt_distil/__init__.py
- Doc: Scenario-conditioned campaign experience distillation.
- Layer: utility
- Language: py
- Depends on: [`modules/apt_distil/distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/distill.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/apt_distil/prompt.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/prompt.py), [`modules/apt_distil/store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/store.py)
- Imported by: [`cli/commands/apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/apt_distil.py), [`modules/apt_distil/distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/distill.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/apt_distil/prompt.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/prompt.py), [`modules/apt_distil/sources.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/sources.py), [`modules/loop/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/service.py), [`modules/loop/task_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_brief.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`tests/test_loop_apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_apt_distil.py), [`tests/test_loop_apt_distil_edr.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_apt_distil_edr.py)

## modules/apt_distil/distill.py
- Doc: Distil task traffic, intents and EDR observations into experience attempts.
- Layer: utility
- Language: py
- Symbols:
  - `_phase_for_verb` (function, line 21) `def _phase_for_verb(verb)`
  - `_command_failed` (function, line 42) `def _command_failed(output)`
  - `_traffic_rows` (function, line 55) `def _traffic_rows(task_id, sessions_dir)`
  - `_verification_meta` (function, line 84) `def _verification_meta(node)`
  - `_intent_attempts` (function, line 95) `def _intent_attempts(task_id, fp)`
  - `ingest_task` (function, line 145) `def ingest_task(task_id)`
  - `record_task` (function, line 213) `def record_task(task_id)`
  - `record_edr_observation` (function, line 229) `def record_edr_observation(task_id)`
  - `record_edr_text` (function, line 292) `def record_edr_text(task_id, text)`
- Depends on: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cli_bridge.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/verb_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_manifest.py)
- Imported by: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/apt_distil/sources.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/sources.py)

## modules/apt_distil/epochs.py
- Doc: Repeated-campaign epoch runner and learning-curve summaries.
- Layer: utility
- Language: py
- Symbols:
  - `EpochRecord` (class, line 28) `class EpochRecord`
  - `_slug` (function, line 74) `def _slug(value)`
  - `metrics_from_task` (function, line 78) `def metrics_from_task(task_id)`
  - `summarize` (function, line 150) `def summarize(records)`
  - `_persist_report` (function, line 193) `def _persist_report(report)`
  - `run_epochs` (function, line 203) `def run_epochs(gym_id, count, execute)`
  - `_canonical_gym_id` (function, line 299) `def _canonical_gym_id(gym_id)`
  - `_definition_meta` (function, line 326) `def _definition_meta(gym_id)`
  - `record_auto_epoch` (function, line 348) `def record_auto_epoch(task_id)`
  - `recent_reports` (function, line 451) `def recent_reports(limit, report_dir)`
  - `render_summary` (function, line 490) `def render_summary(report)`
  - `run_gym_epochs` (function, line 513) `def run_gym_epochs(gym_id)`
  - `to_dict` (method, line 50) `def to_dict(self)`
  - `_run_chain` (function, line 575) `def _run_chain(epoch)`
  - `_run_loop` (function, line 645) `def _run_loop(epoch)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/distill.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`cli/commands/apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/apt_distil.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/loop/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/service.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py)

## modules/apt_distil/fingerprint.py
- Doc: Deterministic scenario fingerprints for campaign experience learning.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_action_id` (function, line 34) `def normalize_action_id(command)`
  - `_slug` (function, line 60) `def _slug(value, fallback)`
  - `_record_scope_values` (function, line 65) `def _record_scope_values(record)`
  - `_active_gym_for_record` (function, line 77) `def _active_gym_for_record(record)`
  - `_resolve_edr_profile` (function, line 120) `def _resolve_edr_profile(explicit, record)`
  - `_normalize_service` (function, line 139) `def _normalize_service(name, version)`
  - `_services_from_world_model` (function, line 150) `def _services_from_world_model(record, sessions_dir)`
  - `scenario_fingerprint` (function, line 196) `def scenario_fingerprint(record)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gym_registry.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/distill.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/apt_distil/prompt.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/prompt.py), [`modules/apt_distil/sources.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/sources.py)

## modules/apt_distil/prompt.py
- Doc: Prompt and service projections for apt_distil experience priors.
- Layer: utility
- Language: py
- Symbols:
  - `_task_context` (function, line 14) `def _task_context(task_id)`
  - `rank_for_task` (function, line 25) `def rank_for_task(task_id)`
  - `render_block` (function, line 40) `def render_block(scenario_key)`
  - `planner_block` (function, line 80) `def planner_block(task_id)`
  - `worker_block` (function, line 86) `def worker_block(task_id)`
  - `summary` (function, line 98) `def summary(task_id, scenario_key)`
- Depends on: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py)

## modules/apt_distil/sources.py
- Doc: Adapters that feed CTF captures and EDR event logs into apt_distil.
- Layer: utility
- Language: py
- Symbols:
  - `active_task_id` (function, line 14) `def active_task_id()`
  - `_db_path_for_sessions` (function, line 30) `def _db_path_for_sessions(sessions_dir)`
  - `record_ctf_capture` (function, line 34) `def record_ctf_capture(record)`
  - `record_winbox_eventlogs` (function, line 81) `def record_winbox_eventlogs(output)`
  - `record_edr_alert` (function, line 112) `def record_edr_alert(task_id, activity, alert_text)`
- Depends on: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/distill.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`cli/commands/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/winbox_gym.py), [`modules/ctf_capture.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ctf_capture.py)

## modules/apt_distil/store.py
- Doc: SQLite experience ledger for apt_distil.
- Layer: data_access
- Language: py
- Symbols:
  - `default_db_path` (function, line 60) `def default_db_path()`
  - `_connect` (function, line 74) `def _connect(path)`
  - `_dedupe_key` (function, line 85) `def _dedupe_key(row)`
  - `_normalize_row` (function, line 101) `def _normalize_row(row)`
  - `record_attempt` (function, line 136) `def record_attempt(row)`
  - `record_attempts` (function, line 177) `def record_attempts(rows)`
  - `_filters` (function, line 189) `def _filters(scenario_key, task_id, edr_profile)`
  - `_stat_row` (function, line 205) `def _stat_row(row)`
  - `action_stats` (function, line 229) `def action_stats(scenario_key)`
  - `scenario_summary` (function, line 264) `def scenario_summary(scenario_key)`
  - `list_attempts` (function, line 282) `def list_attempts(scenario_key)`
  - `task_detections` (function, line 311) `def task_detections(task_id)`
  - `task_attempt_count` (function, line 324) `def task_attempt_count(task_id)`
  - `clear` (function, line 337) `def clear()`
  - `prune` (function, line 347) `def prune(max_rows)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py)
