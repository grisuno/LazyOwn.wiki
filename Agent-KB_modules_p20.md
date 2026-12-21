# Subsystem: modules (page 20 of 22)
Previous: [KB_modules_p19.md](Agent-KB_modules_p19)

## modules/session_reclaim.py
- Doc: Audited cleanup planner for the top-level ``sessions`` directory.
- Layer: utility
- Language: py
- Symbols:
  - `_glob_matcher` (function, line 94) `def _glob_matcher()`
  - `_target_dir_matcher` (function, line 103) `def _target_dir_matcher(name)`
  - `_Rule` (class, line 109) `class _Rule`
  - `CleanupEntry` (class, line 282) `class CleanupEntry`
  - `CleanupPlan` (class, line 300) `class CleanupPlan`
  - `CleanupResult` (class, line 333) `class CleanupResult`
  - `human_size` (function, line 341) `def human_size(num_bytes)`
  - `safe_label` (function, line 353) `def safe_label(name)`
  - `entry_size` (function, line 370) `def entry_size(path)`
  - `classify` (function, line 391) `def classify(name)`
  - `_subset_filter` (function, line 404) `def _subset_filter(subset)`
  - `build_plan` (function, line 414) `def build_plan(sessions_dir, subset)`
  - `_default_remove` (function, line 454) `def _default_remove(entry)`
  - `_unlink` (function, line 470) `def _unlink(path)`
  - `_force_remove` (function, line 479) `def _force_remove(func, path, _exc_info)`
  - `remove_entries` (function, line 485) `def remove_entries(entries, remover)`
  - `_group_size` (function, line 510) `def _group_size(entries)`
  - `_match` (function, line 97) `def _match(name)`
  - `display_name` (method, line 294) `def display_name(self)`
  - `by_tier` (method, line 307) `def by_tier(self, tier)`
  - `grouped` (method, line 312) `def grouped(self, tier)`
  - `tier_bytes` (method, line 320) `def tier_bytes(self, tier)`
  - `removable` (method, line 324) `def removable(self, include_sensitive)`

## modules/session_state.py
- Doc: LazyOwn Session State
- Layer: utility
- Language: py
- Symbols:
  - `_detect_phase` (function, line 50) `def _detect_phase(event_types)`
  - `_read_last_commands` (function, line 75) `def _read_last_commands(n)`
  - `_read_events` (function, line 93) `def _read_events(n)`
  - `_extract_creds_from_events` (function, line 118) `def _extract_creds_from_events(events)`
  - `_extract_hosts` (function, line 133) `def _extract_hosts(rows, payload)`
  - `_summarise_commands` (function, line 175) `def _summarise_commands(rows)`
  - `build_state` (function, line 189) `def build_state()`
  - `refresh` (function, line 240) `def refresh()`
  - `load` (function, line 251) `def load()`
- Imported by: [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/operations.py), [`tests/test_c2_operations_blueprints.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_operations_blueprints.py)

## modules/shell_session_store.py
- Doc: Resumable, hash-identified shell session descriptors.
- Layer: data_access
- Language: py
- Symbols:
  - `_store_dir` (function, line 35) `def _store_dir()`
  - `_now_iso` (function, line 42) `def _now_iso()`
  - `session_id` (function, line 49) `def session_id(target, via, created_at)`
  - `_path_for` (function, line 66) `def _path_for(session)`
  - `_write` (function, line 72) `def _write(record)`
  - `register` (function, line 80) `def register(target, via, port, lhost, evidence)`
  - `get` (function, line 123) `def get(session)`
  - `list_sessions` (function, line 134) `def list_sessions(target)`
  - `_live_keys` (function, line 164) `def _live_keys()`
  - `mark_closed` (function, line 174) `def mark_closed(target, via)`
  - `_reopen_primitive` (function, line 195) `def _reopen_primitive(target, via, lhost)`
  - `resume` (function, line 214) `def resume(session)`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/session_manager.py)

## modules/sidequest.py
- Doc: Read-only side questions against the loop's immutable decision checkpoints.
- Layer: utility
- Language: py
- Symbols:
  - `checkpoint_id` (function, line 38) `def checkpoint_id(row)`
  - `list_checkpoints` (function, line 58) `def list_checkpoints(run_id, limit)`
  - `get_checkpoint` (function, line 96) `def get_checkpoint(ordinal)`
  - `_render_context` (function, line 120) `def _render_context(row)`
  - `ask` (function, line 139) `def ask(ordinal, question, temperature)`
  - `_record_sidequest` (function, line 186) `def _record_sidequest(ordinal, question, answer)`
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## modules/sidequestion.py
- Doc: Isolated side-question answering against immutable snapshots.
- Layer: utility
- Language: py
- Symbols:
  - `SideConfig` (class, line 19) `class SideConfig`
  - `Snapshot` (class, line 32) `class Snapshot`
  - `SideQuestion` (class, line 42) `class SideQuestion`
  - `SideQuestionService` (class, line 52) `class SideQuestionService`
  - `__init__` (method, line 55) `def __init__(self, answer_fn, config)`
  - `capture` (method, line 64) `def capture(self, task_id, text)`
  - `ask` (method, line 73) `def ask(self, snapshot_id, question)`
  - `cancel` (method, line 102) `def cancel(self, request_id)`
  - `history` (method, line 111) `def history(self, limit, before)`
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_autonomous_ops.py)

## modules/sleep_obfuscation.py
- Doc: Sleep obfuscation engine for beacon memory evasion.
- Layer: utility
- Language: py
- Symbols:
  - `OsPlatform` (class, line 57) `class OsPlatform(str, Enum)`
  - `TechniqueRisk` (class, line 64) `class TechniqueRisk(str, Enum)`
  - `SleepTechnique` (class, line 73) `class SleepTechnique`
  - `SleepObfuscationConfig` (class, line 100) `class SleepObfuscationConfig`
  - `SleepTechniqueCatalog` (class, line 163) `class SleepTechniqueCatalog`
  - `_build_default_catalog` (function, line 201) `def _build_default_catalog()`
  - `SleepTechniqueValidator` (class, line 365) `class SleepTechniqueValidator`
  - `SleepObfuscationEngine` (class, line 394) `class SleepObfuscationEngine`
  - `to_dict` (method, line 129) `def to_dict(self)`
  - `from_dict` (method, line 146) `def from_dict(cls, raw)`
  - `__init__` (method, line 170) `def __init__(self)`
  - `register` (method, line 173) `def register(self, technique)`
  - `get` (method, line 177) `def get(self, name)`
  - `list_all` (method, line 184) `def list_all(self)`
  - `list_by_platform` (method, line 192) `def list_by_platform(self, platform)`
  - `list_names` (method, line 196) `def list_names(self)`
  - `validate` (method, line 369) `def validate(config, technique)`
  - `validate_config` (method, line 386) `def validate_config(config)`
  - `__init__` (method, line 407) `def __init__(self, catalog)`
  - `catalog` (method, line 416) `def catalog(self)`
  - `config` (method, line 421) `def config(self)`
  - `detection_resistance` (method, line 426) `def detection_resistance(self)`
  - `select` (method, line 442) `def select(self, technique_name)`
  - `configure` (method, line 449) `def configure(self, technique, overrides)`
  - `validate` (method, line 484) `def validate(self, config)`
  - `recommend` (method, line 500) `def recommend(self, platform)`
  - `to_dict` (method, line 513) `def to_dict(self)`
  - `from_dict` (method, line 522) `def from_dict(cls, raw)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py)
- Imported by: [`cli/commands/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/sleep_obfuscation.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_config_builder.py), [`tests/test_sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_sleep_obfuscation.py)

## modules/smbver.sh
- Doc: Author: rewardone Description: Requires root or enough permissions to use tcpdump Will listen...
- Layer: utility
- Language: sh

## modules/socks_proxy.py
- Doc: SOCKS5 proxy engine for tunneling traffic through LazyOwn beacons.
- Layer: utility
- Language: py
- Symbols:
  - `SocksAuthMethod` (class, line 65) `class SocksAuthMethod(IntEnum)`
  - `SocksCommand` (class, line 74) `class SocksCommand(IntEnum)`
  - `SocksAddressType` (class, line 82) `class SocksAddressType(IntEnum)`
  - `SocksReply` (class, line 90) `class SocksReply(IntEnum)`
  - `SocksSession` (class, line 120) `class SocksSession`
  - `SocksProxyConfig` (class, line 166) `class SocksProxyConfig`
  - `SocksValidator` (class, line 244) `class SocksValidator`
  - `SocksProxyEngine` (class, line 368) `class SocksProxyEngine`
  - `message` (method, line 103) `def message(self)`
  - `elapsed_seconds` (method, line 144) `def elapsed_seconds(self)`
  - `to_dict` (method, line 150) `def to_dict(self)`
  - `to_dict` (method, line 199) `def to_dict(self)`
  - `from_dict` (method, line 218) `def from_dict(cls, raw)`
  - `validate_config` (method, line 253) `def validate_config(config)`
  - `validate_request` (method, line 300) `def validate_request(command, address_type, host, port, config)`
  - `_check_access_control` (method, line 340) `def _check_access_control(host, port, config)`
  - `__init__` (method, line 381) `def __init__(self, config)`
  - `config` (method, line 387) `def config(self)`
  - `sessions` (method, line 392) `def sessions(self)`
  - `session_count` (method, line 397) `def session_count(self)`
  - `validate` (method, line 401) `def validate(self, config)`
  - `build_spec` (method, line 413) `def build_spec(self)`
  - `create_session` (method, line 436) `def create_session(self, session_id, target_host, target_port, beacon_client_id)`
  - `remove_session` (method, line 475) `def remove_session(self, session_id)`
  - `get_session` (method, line 482) `def get_session(self, session_id)`
  - `add_bytes` (method, line 486) `def add_bytes(self, session_id, sent, received)`
  - `cleanup_expired` (method, line 497) `def cleanup_expired(self)`
  - `list_sessions` (method, line 511) `def list_sessions(self)`
  - `_find_oldest_session` (method, line 515) `def _find_oldest_session(self)`
  - `from_dict` (method, line 522) `def from_dict(cls, raw)`
  - `from_payload` (method, line 528) `def from_payload(cls, payload)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py)
- Imported by: [`cli/commands/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/socks_proxy.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_config_builder.py), [`tests/test_socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_socks_proxy.py)

## modules/ss_cve_context.py
- Doc: CVE context builder for ``ss`` output, LLM-ready.
- Layer: utility
- Language: py
- Symbols:
  - `rows_from_results` (function, line 45) `def rows_from_results(results)`
  - `build_for_services` (function, line 67) `def build_for_services(services, config)`
  - `build_for_query` (function, line 119) `def build_for_query(query, config)`
  - `render_block` (function, line 135) `def render_block(payload)`
  - `llm_summary` (function, line 172) `def llm_summary(payload, config, complete_fn)`
  - `save_context` (function, line 209) `def save_context(payload, rhost, path)`
  - `publish_intel` (function, line 231) `def publish_intel(payload, rhost, task_id)`
  - `complete_fn` (function, line 198) `def complete_fn(text, max_tokens)`
- Depends on: [`modules/behavior_id.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/behavior_id.py), [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cve_feed.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py)

## modules/staged_delivery.py
- Doc: Staged payload delivery — HTA, Office macros, LNK files, ISO/VHD packaging.
- Layer: utility
- Language: py
- Symbols:
  - `StageDeliveryConfig` (class, line 25) `class StageDeliveryConfig`
  - `StagedDeliveryFactory` (class, line 51) `class StagedDeliveryFactory`
  - `__init__` (method, line 83) `def __init__(self, config, output_dir)`
  - `_obfuscate_powershell` (method, line 88) `def _obfuscate_powershell(self, code)`
  - `_obfuscate_vbscript` (method, line 95) `def _obfuscate_vbscript(self, code)`
  - `_payload_command` (method, line 102) `def _payload_command(self)`
  - `generate_hta` (method, line 134) `def generate_hta(self)`
  - `generate_vba_macro` (method, line 171) `def generate_vba_macro(self)`
  - `generate_xlm_macro` (method, line 219) `def generate_xlm_macro(self)`
  - `generate_lnk` (method, line 237) `def generate_lnk(self)`
  - `generate_iso` (method, line 301) `def generate_iso(self, inner_files)`
  - `_build_primary_volume_descriptor` (method, line 336) `def _build_primary_volume_descriptor(self, files)`
  - `generate_vhd` (method, line 370) `def generate_vhd(self, inner_files)`
  - `generate_all` (method, line 420) `def generate_all(self)`
  - `generate_phishing_page` (method, line 460) `def generate_phishing_page(self, template)`
  - `_office365_phish` (method, line 476) `def _office365_phish(self)`
  - `_gmail_phish` (method, line 504) `def _gmail_phish(self)`
  - `_outlook_phish` (method, line 532) `def _outlook_phish(self)`
- Imported by: [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/payload_arsenal.py)

## modules/state_manager.py
- Doc: UnifiedStateManager — single source of truth for all LazyOwn campaign state.
- Layer: utility
- Language: py
- Symbols:
  - `_load_json` (function, line 43) `def _load_json(path)`
  - `_save_json` (function, line 53) `def _save_json(path, data)`
  - `HostSummary` (class, line 65) `class HostSummary`
  - `SessionSnapshot` (class, line 76) `class SessionSnapshot`
  - `StateManager` (class, line 92) `class StateManager`
  - `get_state_manager` (function, line 801) `def get_state_manager()`
  - `__init__` (method, line 107) `def __init__(self, db_path, sessions_dir, world_model_path, facts_path)`
  - `instance` (method, line 129) `def instance(cls)`
  - `db` (method, line 137) `def db(self)`
  - `workspace_id` (method, line 146) `def workspace_id(self)`
  - `_ensure_workspace` (method, line 151) `def _ensure_workspace(self)`
  - `set_payload` (method, line 165) `def set_payload(self, payload)`
  - `_publish` (method, line 169) `def _publish(self, category, event_type, payload)`
  - `_find_host` (method, line 184) `def _find_host(self, address)`
  - `_cred_list_for_host` (method, line 192) `def _cred_list_for_host(self, host_id)`
  - `_vuln_list_for_host` (method, line 197) `def _vuln_list_for_host(self, host_id)`
  - `close` (method, line 202) `def close(self)`
  - `add_host` (method, line 213) `def add_host(self, address, mac, hostname, os, state)`
  - `get_host` (method, line 236) `def get_host(self, address)`
  - `list_hosts` (method, line 245) `def list_hosts(self)`
  - `advance_host` (method, line 249) `def advance_host(self, address, new_state)`
  - `delete_host` (method, line 275) `def delete_host(self, address)`
  - `add_service` (method, line 287) `def add_service(self, host_address, port, protocol, name, product, version, state)`
  - `list_services` (method, line 319) `def list_services(self, host_address)`
  - `add_credential` (method, line 328) `def add_credential(self, host_address, username, password, realm, cred_type, origin)`
  - `list_credentials` (method, line 362) `def list_credentials(self, host_address)`
  - `add_vulnerability` (method, line 373) `def add_vulnerability(self, host_address, name, severity, description, refs)`
  - `list_vulnerabilities` (method, line 398) `def list_vulnerabilities(self, host_address, severity)`
  - `add_loot` (method, line 411) `def add_loot(self, name, loot_type, path, notes, host_address)`
  - `list_loot` (method, line 444) `def list_loot(self)`
  - `add_note` (method, line 450) `def add_note(self, data, note_type, host_address)`
  - `list_notes` (method, line 473) `def list_notes(self)`
  - `import_nmap_xml` (method, line 479) `def import_nmap_xml(self, xml_path)`
  - `import_nmap_from_facts` (method, line 495) `def import_nmap_from_facts(self, facts)`
  - `status` (method, line 550) `def status(self)`
  - `_sync_world_model_cache` (method, line 556) `def _sync_world_model_cache(self)`
  - `_load_existing_world_model` (method, line 586) `def _load_existing_world_model(self)`
  - `_merge_world_model` (method, line 599) `def _merge_world_model(existing, hosts_data, all_creds, all_vulns)`
  - `_write_world_model` (method, line 661) `def _write_world_model(self, data)`
  - `get_world_model_cache` (method, line 670) `def get_world_model_cache(self)`
  - `session_snapshot` (method, line 678) `def session_snapshot(self)`
  - `export_csv` (method, line 782) `def export_csv(self, table)`
  - `export_summary` (method, line 786) `def export_summary(self)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py), [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/service.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/conditional_hooks.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_consumers.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_bridge.py), [`tests/test_single_source_of_truth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_single_source_of_truth.py)

## modules/stego_video.py
- Doc: Video steganography addon for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `load_payload_file` (function, line 26) `def load_payload_file()`
  - `is_zip` (function, line 36) `def is_zip(path)`
  - `is_video` (function, line 40) `def is_video(path)`
  - `prompt_path` (function, line 44) `def prompt_path(message)`
  - `resolve_path` (function, line 52) `def resolve_path(arg_path, payload_file, validator, kind)`
  - `generate_carrier` (function, line 61) `def generate_carrier(output)`
  - `encode` (function, line 85) `def encode(zip_path, output_video)`
  - `decode` (function, line 103) `def decode(stego_video, output_zip)`
  - `default_output` (function, line 123) `def default_output(zip_path)`
  - `main` (function, line 128) `def main(argv)`

## modules/stub_template_sync.py
- Doc: Single home for the stage-download capacity contract of every stub template.
- Layer: presentation
- Language: py
- Symbols:
  - `TemplateSyncError` (class, line 50) `class TemplateSyncError(RuntimeError)`
  - `_candidate_paths` (function, line 54) `def _candidate_paths()`
  - `_evaluate_cap` (function, line 63) `def _evaluate_cap(text)`
  - `verify_stage_cap` (function, line 71) `def verify_stage_cap()`
  - `synchronize` (function, line 95) `def synchronize()`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py)
- Imported by: [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`tests/test_stage_cap_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_stage_cap_contract.py)

## modules/sudo_tiocsti.py
- Doc: – Production‑grade TIOCSTI injection with multiple attack modes.
- Layer: utility
- Language: py
- Symbols:
  - `get_controlling_tty` (function, line 52) `def get_controlling_tty()`
  - `inject_byte` (function, line 64) `def inject_byte(fd, byte_char)`
  - `inject_payload` (function, line 79) `def inject_payload(fd, payload, char_delay)`
  - `get_sudo_pids_on_tty` (function, line 102) `def get_sudo_pids_on_tty(tty_path)`
  - `sudo_cache_valid` (function, line 139) `def sudo_cache_valid()`
  - `mode_poll` (function, line 149) `def mode_poll(fd, tty_path)`
  - `mode_prefill` (function, line 175) `def mode_prefill(fd)`
  - `mode_cache` (function, line 185) `def mode_cache(fd)`
  - `main` (function, line 198) `def main()`

## modules/surface_ops.py
- Doc: Pure attack-surface helpers (no cmd2): discovery targets, confirm parsing.
- Layer: utility
- Language: py
- Symbols:
  - `is_ipv4` (function, line 17) `def is_ipv4(value)`
  - `parse_confirm` (function, line 25) `def parse_confirm(answer)`
  - `discovery_targets` (function, line 30) `def discovery_targets(sessions_dir)`
  - `write_world_model_hosts` (function, line 49) `def write_world_model_hosts(document, sessions)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/surface.py), [`tests/test_estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_estorides_fusion.py)

## modules/tarpit_maze.py
- Doc: Tarpit maze: an endless intranet that burns scanner time and tokens.
- Layer: utility
- Language: py
- Symbols:
  - `_digest` (function, line 57) `def _digest(text)`
  - `is_maze_path` (function, line 62) `def is_maze_path(path)`
  - `child_paths` (function, line 81) `def child_paths(path, links_per_page)`
  - `page_html` (function, line 113) `def page_html(path, links_per_page)`
  - `maze_response` (function, line 147) `def maze_response(request_head, profile_name, links_per_page, page_delay_ms)`
  - `maze_config` (function, line 187) `def maze_config(config)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py)
- Imported by: [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/decoy.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py)

## modules/test_lazyencoder_decoder.py
- Layer: testing
- Language: py
- Depends on: [`modules/lazyencoder_decoder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyencoder_decoder.py)

## modules/threat_model.py
- Doc: — Blue team threat model builder for LazyOwn.
- Layer: business_logic
- Language: py
- Symbols:
  - `_extract_iocs` (function, line 245) `def _extract_iocs(text, first_seen)`
  - `ThreatModelBuilder` (class, line 267) `class ThreatModelBuilder`
  - `get_builder` (function, line 592) `def get_builder()`
  - `build` (method, line 270) `def build(self)`
  - `load` (method, line 293) `def load(self)`
  - `_load_csv` (method, line 305) `def _load_csv(self)`
  - `_build_assets` (method, line 318) `def _build_assets(self, rows)`
  - `_risk_score` (method, line 352) `def _risk_score(self, commands, ports)`
  - `_compromise_indicators` (method, line 388) `def _compromise_indicators(self, commands)`
  - `_build_ttps` (method, line 404) `def _build_ttps(self, rows)`
  - `_build_iocs` (method, line 444) `def _build_iocs(self, rows)`
  - `_build_detection_rules` (method, line 475) `def _build_detection_rules(self, ttps)`
  - `_build_purple_team` (method, line 505) `def _build_purple_team(self, ttps, detection_rules)`
  - `_build_summary` (method, line 560) `def _build_summary(self, rows, assets, ttps)`
  - `_save` (method, line 578) `def _save(self, model)`
  - `_add` (function, line 448) `def _add(ioc)`
- Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mcp_bridge.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_modules.py)

## modules/timeline_narrator.py
- Doc: LazyOwn Timeline Narrator
- Layer: utility
- Language: py
- Symbols:
  - `_load_events` (function, line 57) `def _load_events(n)`
  - `_format_events_for_prompt` (function, line 77) `def _format_events_for_prompt(events)`
  - `_call_ai` (function, line 97) `def _call_ai(api_key, events_text, target)`
  - `_write_timeline` (function, line 115) `def _write_timeline(narrative, event_count, target)`
  - `narrate` (function, line 130) `def narrate(api_key, force)`
  - `load_timeline` (function, line 165) `def load_timeline()`
- Depends on: [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_fallback.py)
- Imported by: [`skills/heartbeat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/heartbeat.py), [`skills/lazyown_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py), [`skills/mcp_tools/timeline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/timeline.py)

## modules/timestomper.py
- Doc: Filesystem timestomping — MACB timestamp manipulation for stealth.
- Layer: utility
- Language: py
- Symbols:
  - `TimestompConfig` (class, line 24) `class TimestompConfig`
  - `FileTimestamps` (class, line 51) `class FileTimestamps`
  - `Timestomper` (class, line 69) `class Timestomper`
  - `__init__` (method, line 106) `def __init__(self, config)`
  - `windows_timestomp_powershell` (method, line 110) `def windows_timestomp_powershell(self)`
  - `windows_timestomp_c` (method, line 152) `def windows_timestomp_c(self)`
  - `linux_timestomp_commands` (method, line 200) `def linux_timestomp_commands(self)`
  - `macos_timestomp_commands` (method, line 241) `def macos_timestomp_commands(self)`
  - `_pick_reference` (method, line 269) `def _pick_reference(self, path, platform)`
  - `generate_random_timestamps` (method, line 280) `def generate_random_timestamps(self, reference_ts, window_days)`
  - `verify_timestamps` (method, line 300) `def verify_timestamps(self, target_paths)`
  - `summary` (method, line 326) `def summary(self)`
- Imported by: [`cli/commands/opsec_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/opsec_cleanup.py)

## modules/tmp.sh
- Layer: utility
- Language: sh

## modules/tool_runtime.py
- Doc: Unified tool runtime shared by every model transport.
- Layer: utility
- Language: py
- Symbols:
  - `ToolSpec` (class, line 33) `class ToolSpec`
  - `ToolCall` (class, line 102) `class ToolCall`
  - `ToolOutcome` (class, line 167) `class ToolOutcome`
  - `ModelCapabilities` (class, line 186) `class ModelCapabilities`
  - `ToolPolicy` (class, line 204) `class ToolPolicy`
  - `model_tools` (function, line 220) `def model_tools(capabilities, available)`
  - `ToolRegistry` (class, line 248) `class ToolRegistry`
  - `ToolSnapshot` (class, line 381) `class ToolSnapshot`
  - `execute_spec` (function, line 493) `def execute_spec(spec, call, max_output)`
  - `settle_content` (function, line 513) `def settle_content(result, max_output)`
  - `normalize_content` (function, line 531) `def normalize_content(value)`
  - `scalar_defaults` (function, line 555) `def scalar_defaults(schema)`
  - `apply_defaults` (function, line 578) `def apply_defaults(args, schema)`
  - `_member` (function, line 596) `def _member(obj, key, default)`
  - `_decode_arguments` (function, line 603) `def _decode_arguments(spec, call)`
  - `_executor_signature` (function, line 672) `def _executor_signature(executor)`
  - `_accepts_arbitrary_arguments` (function, line 682) `def _accepts_arbitrary_arguments(executor)`
  - `_defaulted_parameters` (function, line 692) `def _defaulted_parameters(executor)`
  - `_coerce_scalar` (function, line 705) `def _coerce_scalar(value, schema)`
  - `format_argument_issues` (function, line 776) `def format_argument_issues(tool, issues, provided)`
  - `_strip_fence` (function, line 800) `def _strip_fence(text)`
  - `_json_objects` (function, line 809) `def _json_objects(text)`
  - `_call_from_dict` (function, line 859) `def _call_from_dict(data, allowed)`
  - `parse_text_call` (function, line 886) `def parse_text_call(reply, allowed)`
  - `effective_name` (method, line 58) `def effective_name(self)`
  - `input_schema` (method, line 62) `def input_schema(self)`
  - `openai_definition` (method, line 84) `def openai_definition(self)`
  - `catalogue_line` (method, line 95) `def catalogue_line(self)`
  - `from_openai` (method, line 120) `def from_openai(cls, tool_call)`
  - `from_text` (method, line 143) `def from_text(cls, data, transport)`
  - `__init__` (method, line 257) `def __init__(self, tools)`
  - `from_mapping` (method, line 268) `def from_mapping(cls, tools)`
  - `add` (method, line 286) `def add(self, spec)`
  - `update` (method, line 305) `def update(self, name)`
  - `remove` (method, line 324) `def remove(self, name)`
  - `get` (method, line 339) `def get(self, name)`
  - `list` (method, line 351) `def list(self)`
  - `names` (method, line 355) `def names(self)`
  - `snapshot` (method, line 359) `def snapshot(self, policy, max_output)`
  - `names` (method, line 396) `def names(self)`
  - `get` (method, line 400) `def get(self, name)`
  - `openai_tools` (method, line 412) `def openai_tools(self)`
  - `prompt_catalogue` (method, line 416) `def prompt_catalogue(self)`
  - `parse` (method, line 420) `def parse(self, reply, extra_allowed)`
  - `execute` (method, line 433) `def execute(self, call, max_output)`
- Imported by: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_runner.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py), [`modules/loop/tool_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_registry.py), [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mcp_agent_bridge.py), [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_llm.py), [`tests/test_tool_runtime.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_tool_runtime.py)

## modules/toolset.py
- Doc: Typed tool sets per agent role with shell allowlists.
- Layer: utility
- Language: py
- Symbols:
  - `ToolSeed` (class, line 26) `class ToolSeed`
  - `builtin_seeds` (function, line 34) `def builtin_seeds()`
  - `resolve` (function, line 57) `def resolve(agent, tool_key)`
  - `extract_tool` (function, line 146) `def extract_tool(command)`
  - `validate_shell` (function, line 169) `def validate_shell(role, command)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## modules/toposwarm_bridge.py
- Doc: modules/toposwarm_bridge.py
- Layer: utility
- Language: py
- Symbols:
  - `RoutedCall` (class, line 71) `class RoutedCall`
  - `_keyword_route` (function, line 202) `def _keyword_route(prompt)`
  - `_load_toposwarm_modules` (function, line 241) `def _load_toposwarm_modules()`
  - `OnlineFeedbackLoop` (class, line 273) `class OnlineFeedbackLoop`
  - `TopoSwarmBridge` (class, line 424) `class TopoSwarmBridge`
  - `get_bridge` (function, line 649) `def get_bridge()`
  - `lazyown_command` (method, line 81) `def lazyown_command(self)`
  - `__init__` (method, line 296) `def __init__(self, maxsize)`
  - `register` (method, line 303) `def register(self, result, hidden)`
  - `feedback` (method, line 318) `def feedback(self, result_id, good, comment, routing_head)`
  - `pending_count` (method, line 379) `def pending_count(self)`
  - `stats` (method, line 382) `def stats(self)`
  - `load_feedback_for_training` (method, line 389) `def load_feedback_for_training(self)`
  - `__init__` (method, line 432) `def __init__(self)`
  - `available` (method, line 444) `def available(self)`
  - `model_loaded` (method, line 449) `def model_loaded(self)`
  - `_try_load` (method, line 452) `def _try_load(self)`
  - `_neural_route` (method, line 493) `def _neural_route(self, prompt)`
  - `feedback` (method, line 562) `def feedback(self, result_id, good, comment)`
  - `route` (method, line 586) `def route(self, prompt)`
  - `execute_via_orchestrator` (method, line 613) `def execute_via_orchestrator(self, prompt, no_model)`
  - `_hook` (function, line 508) `def _hook(m, i, o)`
- Imported by: [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_fallback.py), [`modules/hive_invoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hive_invoke.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/moe_router.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_bridge.py), [`skills/toposwarm_autonomous.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py)


Next: [KB_modules_p21.md](Agent-KB_modules_p21)
