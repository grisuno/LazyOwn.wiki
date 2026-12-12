# Subsystem: modules (page 6 of 21)
Previous: [KB_modules_p5.md](Agent-KB_modules_p5)

## modules/dashboard_engine.py
- Doc: Live Network Map Dashboard for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `_parse_nmap_xml_services` (function, line 39) `def _parse_nmap_xml_services(sessions_dir)`
  - `DashboardNode` (class, line 99) `class DashboardNode`
  - `DashboardEdge` (class, line 111) `class DashboardEdge`
  - `DashboardEngine` (class, line 118) `class DashboardEngine`
  - `__init__` (method, line 139) `def __init__(self, world_model)`
  - `set_world_model` (method, line 148) `def set_world_model(self, model)`
  - `set_exploit_recommender` (method, line 151) `def set_exploit_recommender(self, recommender)`
  - `set_auto_pivot` (method, line 154) `def set_auto_pivot(self, pivot)`
  - `set_evasion_engine` (method, line 157) `def set_evasion_engine(self, evasion)`
  - `build_snapshot` (method, line 160) `def build_snapshot(self)`
  - `render_text_map` (method, line 276) `def render_text_map(self, snapshot)`
  - `render_ascii_topology` (method, line 358) `def render_ascii_topology(self, snapshot)`
  - `_phase_icon` (method, line 398) `def _phase_icon(phase)`
  - `export_json` (method, line 408) `def export_json(self, snapshot)`
  - `persist_snapshot` (method, line 421) `def persist_snapshot(self, snapshot)`
  - `format_for_cli` (method, line 438) `def format_for_cli(self, snapshot)`
- Imported by: [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/pwn.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/unified_dashboard.py), [`skills/mcp_tools/dashboard_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/dashboard_snapshot.py)

## modules/db.py
- Doc: SQLite database layer for LazyOwn -- hosts, services, vulns, loot, creds, notes.
- Layer: utility
- Language: py
- Symbols:
  - `LazyOwnDB` (class, line 148) `class LazyOwnDB`
  - `get_db` (function, line 829) `def get_db(db_path)`
  - `__init__` (method, line 160) `def __init__(self, db_path)`
  - `_get_conn` (method, line 172) `def _get_conn(self)`
  - `db_path` (method, line 183) `def db_path(self)`
  - `_init_schema` (method, line 187) `def _init_schema(self)`
  - `_current_version` (method, line 193) `def _current_version(self)`
  - `_run_migrations` (method, line 198) `def _run_migrations(self)`
  - `migration_status` (method, line 223) `def migration_status(self)`
  - `_cursor` (method, line 236) `def _cursor(self)`
  - `_maybe_encrypt` (method, line 252) `def _maybe_encrypt(self, value)`
  - `_maybe_decrypt` (method, line 274) `def _maybe_decrypt(self, value)`
  - `workspace_create` (method, line 300) `def workspace_create(self, name, description)`
  - `workspace_list` (method, line 315) `def workspace_list(self)`
  - `workspace_get` (method, line 321) `def workspace_get(self, name)`
  - `default_workspace` (method, line 328) `def default_workspace(self, name)`
  - `workspace_delete` (method, line 341) `def workspace_delete(self, name)`
  - `host_add` (method, line 365) `def host_add(self, workspace_id, address, mac, hostname, os, state)`
  - `host_delete` (method, line 398) `def host_delete(self, host_id)`
  - `host_list` (method, line 409) `def host_list(self, workspace_id)`
  - `host_find` (method, line 418) `def host_find(self, workspace_id, query)`
  - `service_add` (method, line 435) `def service_add(self, host_id, port, protocol, state, name, product, version)`
  - `service_list` (method, line 455) `def service_list(self, host_id)`
  - `vuln_add` (method, line 468) `def vuln_add(self, host_id, name, severity, description, refs)`
  - `vuln_get` (method, line 486) `def vuln_get(self, vuln_id)`
  - `vuln_update` (method, line 498) `def vuln_update(self, vuln_id, refs, severity, description)`
  - `vuln_list` (method, line 536) `def vuln_list(self, workspace_id, severity)`
  - `cred_add` (method, line 565) `def cred_add(self, host_id, username, password, realm, cred_type, origin)`
  - `cred_list` (method, line 585) `def cred_list(self, workspace_id)`
  - `loot_add` (method, line 604) `def loot_add(self, workspace_id, name, loot_type, path, notes, host_id)`
  - `loot_list` (method, line 623) `def loot_list(self, workspace_id)`
  - `note_add` (method, line 639) `def note_add(self, workspace_id, data, note_type, host_id)`
  - `note_list` (method, line 656) `def note_list(self, workspace_id)`
  - `import_nmap_xml` (method, line 672) `def import_nmap_xml(self, workspace_id, xml_path)`
  - `export_csv` (method, line 748) `def export_csv(self, table, workspace_id)`
  - `status` (method, line 783) `def status(self, workspace_id)`
  - `close` (method, line 812) `def close(self)`
- Depends on: [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/c2_keyring.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py)
- Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/campaign.py), [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/collaboration.py), [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/database.py), [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/api_v1.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/autonomous_exploit_engine.py), [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db_writer.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/hash_cracker.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_parser.py), [`modules/lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_search.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/opsec_scorer.py), [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/campaign_db.py), [`modules/sinks/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/lazy_intel.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/state_manager.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/core_smoke.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/mcp_tools/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/db.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_autonomous_ops.py), [`tests/test_daemon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_daemon_loop.py), [`tests/test_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_db.py), [`tests/test_db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_db_writer.py), [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_outcome_bus.py)

## modules/db_writer.py
- Doc: Single-writer asynchronous queue for campaign database writes.
- Layer: utility
- Language: py
- Symbols:
  - `DBWriteQueue` (class, line 39) `class DBWriteQueue`
  - `get_write_queue` (function, line 197) `def get_write_queue()`
  - `set_write_queue` (function, line 206) `def set_write_queue(write_queue)`
  - `submit_write` (function, line 213) `def submit_write(op)`
  - `__init__` (method, line 56) `def __init__(self, db_factory, max_queue, synchronous)`
  - `_db_instance` (method, line 73) `def _db_instance(self)`
  - `_ensure_thread` (method, line 79) `def _ensure_thread(self)`
  - `submit` (method, line 95) `def submit(self, op)`
  - `_apply` (method, line 121) `def _apply(self, op)`
  - `_run` (method, line 130) `def _run(self)`
  - `flush` (method, line 141) `def flush(self, timeout)`
  - `stop` (method, line 159) `def stop(self, timeout)`
  - `stats` (method, line 179) `def stats(self)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py)
- Imported by: [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/campaign_db.py), [`tests/test_db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_db_writer.py)

## modules/deception_alerts.py
- Doc: Deception alert backbone: every trigger is a possible live intrusion.
- Layer: utility
- Language: py
- Symbols:
  - `config` (function, line 44) `def config()`
  - `_append_jsonl` (function, line 62) `def _append_jsonl(path, row)`
  - `read_alerts` (function, line 74) `def read_alerts(limit, layer)`
  - `_board_post` (function, line 92) `def _board_post(body)`
  - `_channels_post` (function, line 102) `def _channels_post(text, channels)`
  - `_cooldown_key` (function, line 125) `def _cooldown_key(layer, source, peer)`
  - `emit_alert` (function, line 130) `def emit_alert(layer, source, peer, detail, severity)`
  - `burst_count` (function, line 218) `def burst_count(layer, source, peer)`
  - `reset_state` (function, line 233) `def reset_state()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`modules/ledger.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ledger.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- Imported by: [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/extensions/decoy.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/masquerade_proxy.py)

## modules/decoy_api.py
- Doc: Decoy API: fake internal endpoints that answer like the real thing.
- Layer: presentation
- Language: py
- Symbols:
  - `_digest` (function, line 37) `def _digest(text, length)`
  - `_fake_timestamp` (function, line 42) `def _fake_timestamp(seed, day_offset)`
  - `_fake_user` (function, line 60) `def _fake_user(index, seed)`
  - `_payload_for` (function, line 81) `def _payload_for(path)`
  - `match` (function, line 184) `def match(path)`
  - `routes` (function, line 196) `def routes()`
  - `api_response` (function, line 201) `def api_response(request_head, profile_name, latency_ms)`
  - `latency_hint` (function, line 260) `def latency_hint(config)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/masquerade_profiles.py)

## modules/defense_eval.py
- Doc: Detection rule replay over recorded attack and control logs.
- Layer: utility
- Language: py
- Symbols:
  - `RuleEvaluationError` (class, line 38) `class RuleEvaluationError(ValueError)`
  - `Condition` (class, line 43) `class Condition`
  - `Evaluation` (class, line 52) `class Evaluation`
  - `DatasetSummary` (class, line 73) `class DatasetSummary`
  - `RuleResult` (class, line 92) `class RuleResult`
  - `parse_rule` (function, line 114) `def parse_rule(rule_text)`
  - `_lookup` (function, line 166) `def _lookup(fields, field_name)`
  - `_canonical_number` (function, line 178) `def _canonical_number(value)`
  - `_compare` (function, line 193) `def _compare(actual, expected, op)`
  - `_scalar_present` (function, line 222) `def _scalar_present(value)`
  - `evaluate_event` (function, line 233) `def evaluate_event(conditions, fields)`
  - `_parse_logs` (function, line 268) `def _parse_logs(text, dataset, max_events)`
  - `evaluate_rule` (function, line 321) `def evaluate_rule(rule_text, target_logs, control_logs)`
  - `metrics` (function, line 383) `def metrics(result)`
  - `to_dict` (method, line 61) `def to_dict(self)`
  - `to_dict` (method, line 81) `def to_dict(self)`
  - `to_dict` (method, line 102) `def to_dict(self)`
- Imported by: [`modules/closedloop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/closedloop.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/defense_stages.py)

## modules/defense_stages.py
- Doc: Orchestrator stage runners for defense validation and hunt verification.
- Layer: utility
- Language: py
- Symbols:
  - `_activity` (function, line 28) `def _activity(task_id)`
  - `_params` (function, line 43) `def _params(stage)`
  - `_render` (function, line 53) `def _render(value, task_id)`
  - `_read_text` (function, line 58) `def _read_text(path)`
  - `_load_dataset` (function, line 68) `def _load_dataset(stage, key, task_id)`
  - `run_defense_validate` (function, line 83) `def run_defense_validate(task_id)`
  - `run_closedloop_tune` (function, line 118) `def run_closedloop_tune(task_id)`
  - `run_hunt_verify` (function, line 152) `def run_hunt_verify(task_id)`
  - `_write_json` (function, line 231) `def _write_json(path, data)`
  - `_Stub` (class, line 36) `class _Stub`
  - `emit` (method, line 37) `def emit(self)`
- Depends on: [`modules/closedloop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/closedloop.py), [`modules/defense_eval.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/defense_eval.py), [`modules/hunt_verify.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/hunt_verify.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

## modules/delegation_attacks.py
- Doc: Active Directory delegation enumeration and abuse.
- Layer: utility
- Language: py
- Symbols:
  - `DelegationTarget` (class, line 32) `class DelegationTarget`
  - `DelegationAttackPath` (class, line 63) `class DelegationAttackPath`
  - `DelegationEnumerator` (class, line 85) `class DelegationEnumerator`
  - `__init__` (method, line 98) `def __init__(self, domain, raw_ldap_output)`
  - `enumerate_from_uac_flags` (method, line 104) `def enumerate_from_uac_flags(self, accounts)`
  - `parse_bloodhound_output` (method, line 151) `def parse_bloodhound_output(self, bloodhound_json)`
  - `find_unconstrained_targets` (method, line 181) `def find_unconstrained_targets(self)`
  - `find_constrained_targets` (method, line 189) `def find_constrained_targets(self)`
  - `find_rbcd_targets` (method, line 197) `def find_rbcd_targets(self)`
  - `find_dc_targets` (method, line 205) `def find_dc_targets(self)`
  - `compute_attack_paths` (method, line 215) `def compute_attack_paths(self)`
  - `summary` (method, line 296) `def summary(self)`
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py)

## modules/detailed_search.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Symbols:
  - `obtener_informacion` (function, line 40) `def obtener_informacion(url)`

## modules/detection_feed.py
- Doc: Dynamic detection feed for the Detection Oracle.
- Layer: utility
- Language: py
- Symbols:
  - `FeedResult` (class, line 65) `class FeedResult`
  - `DetectionFeed` (class, line 74) `class DetectionFeed`
  - `get_feed` (function, line 441) `def get_feed()`
  - `__init__` (method, line 84) `def __init__(self, cache_dir, sources)`
  - `update_rules` (method, line 93) `def update_rules(self, source)`
  - `_parse_sigma_feed` (method, line 126) `def _parse_sigma_feed(self, text)`
  - `_extract_log_source` (method, line 173) `def _extract_log_source(self, doc)`
  - `_extract_mitre` (method, line 181) `def _extract_mitre(self, doc)`
  - `_extract_keywords` (method, line 190) `def _extract_keywords(self, doc)`
  - `_extract_categories` (method, line 207) `def _extract_categories(self, doc)`
  - `_cache_rules` (method, line 220) `def _cache_rules(self, rules, source)`
  - `load_cached_rules` (method, line 247) `def load_cached_rules(self, source)`
  - `adjust_from_feedback` (method, line 271) `def adjust_from_feedback(self, feedback_file)`
  - `_load_rule_records` (method, line 346) `def _load_rule_records(self)`
  - `write_calibration` (method, line 366) `def write_calibration(self, calibration, source)`
  - `calibration` (method, line 412) `def calibration(self)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/atomic_store.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_oracle.py)
- Imported by: [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_purple.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_oracle.py), [`tests/test_detection_calibration.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_detection_calibration.py), [`tests/test_review_hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_review_hardening.py)

## modules/detection_map.py
- Doc: Single mapping from an offensive capability to its detection artifact.
- Layer: utility
- Language: py
- Symbols:
  - `detection_for` (function, line 41) `def detection_for(capability)`
  - `detection_for_command` (function, line 53) `def detection_for_command(command)`
  - `detection_for_vector` (function, line 70) `def detection_for_vector(candidate)`
- Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/autonomous_exploit_engine.py)
- Imported by: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/autonomous_exploit_engine.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py), [`tests/test_detection_map.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_detection_map.py)

## modules/detection_oracle.py
- Doc: modules/detection_oracle.py
- Layer: utility
- Language: py
- Symbols:
  - `SigmaRule` (class, line 52) `class SigmaRule`
  - `DetectionAssessment` (class, line 65) `class DetectionAssessment`
  - `IDetectionOracle` (class, line 92) `class IDetectionOracle(ABC)`
  - `_benign_alternative_matches` (function, line 369) `def _benign_alternative_matches(command, args, benign_alternatives)`
  - `DetectionOracle` (class, line 420) `class DetectionOracle(IDetectionOracle)`
  - `_configured_calibration` (function, line 651) `def _configured_calibration()`
  - `get_oracle` (function, line 680) `def get_oracle()`
  - `reset_oracle` (function, line 689) `def reset_oracle(oracle)`
  - `is_high_risk` (method, line 77) `def is_high_risk(self)`
  - `is_critical_risk` (method, line 82) `def is_critical_risk(self)`
  - `assess` (method, line 96) `def assess(self, command, args, action_category, benign_alternatives)`
  - `probability` (method, line 106) `def probability(self, command, args, action_category, benign_alternatives)`
  - `__init__` (method, line 435) `def __init__(self, rules, feed, calibration, calibration_weight)`
  - `refresh` (method, line 447) `def refresh(self)`
  - `technique_for_rules` (method, line 482) `def technique_for_rules(self, rule_ids)`
  - `assess` (method, line 499) `def assess(self, command, args, action_category, benign_alternatives)`
  - `probability` (method, line 548) `def probability(self, command, args, action_category, benign_alternatives)`
  - `_match_rules` (method, line 560) `def _match_rules(self, text, action_category)`
  - `_effective_probability` (method, line 579) `def _effective_probability(self, rule, action_category)`
  - `_aggregate_probability` (method, line 600) `def _aggregate_probability(self, matched, action_category)`
  - `_build_recommendation` (method, line 617) `def _build_recommendation(probability, matched, action_category)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_feed.py)
- Imported by: [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_purple.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/detection_feed.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_policy.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py), [`tests/test_detection_calibration.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_detection_calibration.py)

## modules/detection_synthesizer.py
- Doc: Detection rule synthesizer — offensive action to defensive rule.
- Layer: utility
- Language: py
- Symbols:
  - `ActionFingerprint` (class, line 55) `class ActionFingerprint`
  - `stable_rule_id` (function, line 79) `def stable_rule_id(fingerprint, kind)`
  - `_sig_tokens` (function, line 93) `def _sig_tokens(command)`
  - `_tactic_tags` (function, line 117) `def _tactic_tags(category, technique_id)`
  - `synthesize_sigma` (function, line 133) `def synthesize_sigma(fingerprint)`
  - `synthesize_yara` (function, line 184) `def synthesize_yara(fingerprint)`
  - `save_rules` (function, line 228) `def save_rules(fingerprint, install)`
  - `_slug` (function, line 260) `def _slug(name)`
  - `as_dict` (method, line 66) `def as_dict(self)`

## modules/dga.py
- Doc: Domain Generation Algorithm (DGA) — seeded domain rotation for beacon channels.
- Layer: utility
- Language: py
- Symbols:
  - `DgaGenerator` (class, line 48) `class DgaGenerator`
  - `decoy_pool` (function, line 184) `def decoy_pool(count)`
  - `domain_for_window` (function, line 197) `def domain_for_window(seed_secret, window_index, tld)`
  - `generate_seed` (function, line 212) `def generate_seed()`
  - `__init__` (method, line 64) `def __init__(self, seed_secret, window_seconds, label_length, alphabet, tld, decoys)`
  - `window_seconds` (method, line 89) `def window_seconds(self)`
  - `_window_index` (method, line 93) `def _window_index(self, when)`
  - `_digest` (method, line 99) `def _digest(self, window_index, slot)`
  - `label_for` (method, line 104) `def label_for(self, window_index, slot)`
  - `domain_for` (method, line 123) `def domain_for(self, window_index, slot)`
  - `current_window` (method, line 127) `def current_window(self, when)`
  - `current_domain` (method, line 131) `def current_domain(self, when)`
  - `domain_schedule` (method, line 135) `def domain_schedule(self, count, start)`
  - `validate_domain` (method, line 151) `def validate_domain(self, candidate, when, lookahead)`
  - `decoy_pool` (method, line 169) `def decoy_pool(self, count)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py)
- Imported by: [`modules/doh_beacon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/doh_beacon.py)

## modules/digest.py
- Doc: Operator digest generation for loop runs.
- Layer: utility
- Language: py
- Symbols:
  - `build_engine_digest` (function, line 19) `def build_engine_digest(task_id, status, rounds, findings, facts, blocks, reaction_backlog)`
  - `write_digest` (function, line 70) `def write_digest(task_id, body, root)`
  - `worker_results_digest` (function, line 81) `def worker_results_digest(rows)`
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py)

## modules/dns_beacon.py
- Doc: DNS Beacon — covert C2 channel via DNS tunneling.
- Layer: utility
- Language: py
- Symbols:
  - `DNSBeacon` (class, line 23) `class DNSBeacon`
  - `DNSC2Server` (class, line 199) `class DNSC2Server`
  - `__init__` (method, line 38) `def __init__(self, domain, dns_server, sleep_seconds, jitter_percent, dns_type, encode_method)`
  - `_ensure_dnspython` (method, line 57) `def _ensure_dnspython(self)`
  - `_encode` (method, line 63) `def _encode(self, data)`
  - `_decode` (method, line 70) `def _decode(self, data)`
  - `_jittered_sleep` (method, line 78) `def _jittered_sleep(self)`
  - `_dns_query` (method, line 84) `def _dns_query(self, name, qtype)`
  - `_build_query` (method, line 96) `def _build_query(self, msg_type, payload)`
  - `check_in` (method, line 105) `def check_in(self)`
  - `send_result` (method, line 135) `def send_result(self, command, output, exit_code)`
  - `run` (method, line 171) `def run(self)`
  - `__init__` (method, line 211) `def __init__(self, domain, log_source, interface)`
  - `register_beacon` (method, line 225) `def register_beacon(self, beacon_id, hostname)`
  - `list_beacons` (method, line 235) `def list_beacons(self)`
  - `send_task` (method, line 239) `def send_task(self, beacon_id, command)`
  - `process_query_log` (method, line 248) `def process_query_log(self, line)`
  - `_handle_result` (method, line 294) `def _handle_result(self, labels, query)`
  - `get_results` (method, line 327) `def get_results(self, beacon_id)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py)
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/dns_exfil.py)

## modules/doh_beacon.py
- Doc: DoH Beacon — covert C2 channel over DNS-over-HTTPS.
- Layer: utility
- Language: py
- Symbols:
  - `_txt_from_doh_answer` (function, line 43) `def _txt_from_doh_answer(answer)`
  - `unwrap_txt` (function, line 57) `def unwrap_txt(payload, wrap_prefix, wrap_suffix)`
  - `DoHBeacon` (class, line 76) `class DoHBeacon`
  - `__init__` (method, line 99) `def __init__(self, domain, resolver_url, beacon_id, encryption_key, sleep_seconds, jitter_percent, user_agents...`
  - `current_domain` (method, line 148) `def current_domain(self)`
  - `_encode` (method, line 154) `def _encode(self, data)`
  - `_decode` (method, line 165) `def _decode(self, data)`
  - `_encrypt` (method, line 177) `def _encrypt(self, data)`
  - `_decrypt` (method, line 183) `def _decrypt(self, data)`
  - `_jittered_sleep` (method, line 189) `def _jittered_sleep(self)`
  - `_doh_query` (method, line 194) `def _doh_query(self, name)`
  - `_txt_answers` (method, line 233) `def _txt_answers(self, name)`
  - `check_in` (method, line 249) `def check_in(self)`
  - `send_result` (method, line 268) `def send_result(self, command, output, exit_code)`
  - `run` (method, line 300) `def run(self)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py), [`modules/dga.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/dga.py)
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/dns_exfil.py)

## modules/domain_dominance.py
- Doc: Domain Dominance Engine — automated Active Directory takeover.
- Layer: business_logic
- Language: py
- Symbols:
  - `DomainInfo` (class, line 52) `class DomainInfo`
  - `CredentialStash` (class, line 68) `class CredentialStash`
  - `DominanceResult` (class, line 78) `class DominanceResult`
  - `DomainDominance` (class, line 92) `class DomainDominance`
  - `__init__` (method, line 106) `def __init__(self)`
  - `get_instance` (method, line 113) `def get_instance(cls)`
  - `dominate` (method, line 124) `def dominate(self, domain, dc_ip, username, password, ntlm_hash)`
  - `enumerate_domain` (method, line 197) `def enumerate_domain(self, domain, dc_ip)`
  - `extract_credentials` (method, line 230) `def extract_credentials(self, domain_info, known_creds)`
  - `escalate` (method, line 263) `def escalate(self, domain_info, stash)`
  - `persist` (method, line 317) `def persist(self, domain_info)`
  - `_discover_dc` (method, line 343) `def _discover_dc(self, domain, dns_servers)`
  - `_find_dcs` (method, line 369) `def _find_dcs(self, domain, dc_ip)`
  - `_find_domain_admins` (method, line 395) `def _find_domain_admins(self, domain, dc_ip)`
  - `_enumerate_users` (method, line 429) `def _enumerate_users(self, dc_ip)`
  - `_enumerate_computers` (method, line 472) `def _enumerate_computers(self, dc_ip)`
  - `_enumerate_groups` (method, line 498) `def _enumerate_groups(self, dc_ip)`
  - `_enumerate_spns` (method, line 519) `def _enumerate_spns(self, dc_ip)`
  - `_enumerate_trusts` (method, line 549) `def _enumerate_trusts(self, domain, dc_ip)`
  - `_asrep_roast` (method, line 578) `def _asrep_roast(self, domain_info)`
  - `_kerberoast` (method, line 628) `def _kerberoast(self, domain_info)`
  - `_psexec_session` (method, line 669) `def _psexec_session(self, target, domain, user, password)`
  - `_wmiexec_session` (method, line 700) `def _wmiexec_session(self, target, domain, user, password)`
  - `_pth_session` (method, line 731) `def _pth_session(self, target, domain, user, ntlm_hash)`
  - `_attempt_dcsync` (method, line 771) `def _attempt_dcsync(self, dc_ip)`
  - `_load_config` (method, line 830) `def _load_config(self)`
  - `_domain_to_dn` (method, line 841) `def _domain_to_dn(self, domain)`
  - `_seal_loot_secret` (method, line 853) `def _seal_loot_secret(secret)`
  - `_unseal_loot_secret` (method, line 874) `def _unseal_loot_secret(stored)`
  - `_save_credential` (method, line 893) `def _save_credential(self, username, secret, secret_type, source)`
  - `_save_session` (method, line 927) `def _save_session(self, session_id, target, method, user)`
  - `_save_dominance_report` (method, line 947) `def _save_dominance_report(self)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py)
- Imported by: [`cli/commands/lateral.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/lateral.py), [`tests/test_security_alerts_fix.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_security_alerts_fix.py)

## modules/dotnet_payload.py
- Doc: .NET/C# payload generation — execute-assembly, inline-assembly, Roslyn compilation.
- Layer: utility
- Language: py
- Symbols:
  - `DotNetPayloadConfig` (class, line 293) `class DotNetPayloadConfig`
  - `DotNetPayloadFactory` (class, line 315) `class DotNetPayloadFactory`
  - `__init__` (method, line 327) `def __init__(self, output_dir)`
  - `_detect_compiler` (method, line 333) `def _detect_compiler()`
  - `list_templates` (method, line 364) `def list_templates()`
  - `_resolve_template` (method, line 368) `def _resolve_template(self, config)`
  - `generate_source` (method, line 389) `def generate_source(self, config)`
  - `compile` (method, line 403) `def compile(self, config, source_code)`
  - `generate` (method, line 454) `def generate(self, config)`
  - `generate_powershell_reflective` (method, line 481) `def generate_powershell_reflective(self, config)`
  - `generate_inline_assembly` (method, line 500) `def generate_inline_assembly(self, config)`
  - `to_format` (method, line 520) `def to_format(self, data, fmt)`
- Imported by: [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/payload_arsenal.py)

## modules/dpapi_harvester.py
- Doc: DPAPI credential decryption and harvesting engine.
- Layer: utility
- Language: py
- Symbols:
  - `DPAPICredential` (class, line 44) `class DPAPICredential`
  - `DPAPIMasterKey` (class, line 54) `class DPAPIMasterKey`
  - `DPAPIHarvester` (class, line 63) `class DPAPIHarvester`
  - `__init__` (method, line 79) `def __init__(self, sessions_dir, masterkey_path)`
  - `harvest_all` (method, line 90) `def harvest_all(self)`
  - `_harvest_master_keys` (method, line 105) `def _harvest_master_keys(self)`
  - `_harvest_credential_manager` (method, line 120) `def _harvest_credential_manager(self)`
  - `_harvest_chrome` (method, line 143) `def _harvest_chrome(self)`
  - `_harvest_chrome_offline` (method, line 188) `def _harvest_chrome_offline(self)`
  - `_harvest_edge` (method, line 198) `def _harvest_edge(self)`
  - `_harvest_wifi` (method, line 210) `def _harvest_wifi(self)`
  - `_harvest_rdp` (method, line 250) `def _harvest_rdp(self)`
  - `_harvest_windows_vault` (method, line 262) `def _harvest_windows_vault(self)`
  - `_crack_login_data` (method, line 286) `def _crack_login_data(self, login_db_path, key, source)`
  - `_crack_cookies` (method, line 320) `def _crack_cookies(self, cookies_path, key, source)`
  - `_extract_sid_from_file` (method, line 355) `def _extract_sid_from_file(filepath)`
  - `export_credentials` (method, line 367) `def export_credentials(self)`
  - `masterkey_report` (method, line 386) `def masterkey_report(self)`
  - `DATA_BLOB` (class, line 160) `class DATA_BLOB(Structure)`
- Imported by: [`cli/commands/dpapi.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/dpapi.py)

## modules/duckdns.sh
- Doc: Solicita el TOKEN y el DOMAIN al usuario
- Layer: utility
- Language: sh

## modules/e2e_beacon.py
- Doc: End-to-end beacon verification with a step-by-step evidence trail.
- Layer: utility
- Language: py
- Symbols:
  - `_step` (function, line 28) `def _step(name, ok, detail, output)`
  - `_payload` (function, line 38) `def _payload()`
  - `_c2_base` (function, line 48) `def _c2_base(payload)`
  - `_c2_tls_verify` (function, line 57) `def _c2_tls_verify(payload)`
  - `_c2_ssl_context` (function, line 77) `def _c2_ssl_context(payload)`
  - `_check_c2_auth` (function, line 91) `def _check_c2_auth(payload)`
  - `_check_keyring` (function, line 109) `def _check_keyring()`
  - `_check_lab_store` (function, line 122) `def _check_lab_store()`
  - `_winrm_tasklist` (function, line 134) `def _winrm_tasklist(target, payload)`
  - `_beacon_config_matches` (function, line 145) `def _beacon_config_matches()`
  - `_deploy` (function, line 160) `def _deploy(target, payload, wait_s, client_id)`
  - `_round_trip` (function, line 179) `def _round_trip(client_id, payload)`
  - `run_e2e` (function, line 193) `def run_e2e(target, wait_s, replace)`
  - `main` (function, line 248) `def main()`
- Depends on: [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/c2_keyring.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/bof_delivery.py), [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_credentials.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_handoff.py)
- Imported by: [`skills/mcp_tools/e2e_beacon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/e2e_beacon.py)

## modules/edr_catalog.py
- Doc: EDR catalogue for stealth testing: one YAML per free-tier or trial EDR.
- Layer: utility
- Language: py
- Symbols:
  - `EdrProfile` (class, line 33) `class EdrProfile`
  - `_parse_entry` (function, line 72) `def _parse_entry(name, data)`
  - `load_catalog` (function, line 121) `def load_catalog(directory)`
  - `get` (function, line 147) `def get(name, directory)`
  - `render_install` (function, line 160) `def render_install(profile, manager_host)`

## modules/edr_detector.py
- Doc: EDR/AV Detection and Evasion Profiling Engine.
- Layer: utility
- Language: py
- Symbols:
  - `EDRFinding` (class, line 174) `class EDRFinding`
  - `EDRProfile` (class, line 182) `class EDRProfile`
  - `EDRDetector` (class, line 191) `class EDRDetector`
  - `detect_local` (method, line 202) `def detect_local()`
  - `detect_remote_commands` (method, line 221) `def detect_remote_commands(remote_type)`
  - `_local_processes` (method, line 292) `def _local_processes()`
  - `_local_services` (method, line 305) `def _local_services()`
  - `_local_drivers` (method, line 322) `def _local_drivers()`
  - `_match_signatures` (method, line 335) `def _match_signatures(profile)`
  - `_generate_recommendations` (method, line 370) `def _generate_recommendations(profile)`
  - `_severity` (method, line 428) `def _severity(profile)`
  - `generate_edr_check_script` (method, line 440) `def generate_edr_check_script(remote_type)`
- Imported by: [`cli/commands/edr_detect.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/edr_detect.py)


Next: [KB_modules_p7.md](Agent-KB_modules_p7)
