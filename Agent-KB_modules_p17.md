# Subsystem: modules (page 17 of 19)
Previous: [KB_modules_p16.md](Agent-KB_modules_p16)

## modules/purple_sync.py
- Doc: Purple Sync — real-time offensive telemetry to a local SIEM.
- Layer: utility
- Language: py
- Symbols:
  - `PurpleSyncConfig` (class, line 53) `class PurpleSyncConfig`
  - `load_config` (function, line 83) `def load_config()`
  - `save_config` (function, line 106) `def save_config(config)`
  - `redact_secret` (function, line 122) `def redact_secret(text)`
  - `_default_sender` (function, line 153) `def _default_sender(url, headers, body, timeout)`
  - `PurpleSync` (class, line 188) `class PurpleSync`
  - `_count_rows` (function, line 566) `def _count_rows(path)`
  - `get_sync` (function, line 586) `def get_sync()`
  - `reset_sync` (function, line 598) `def reset_sync()`
  - `configure` (function, line 604) `def configure(siem_type, endpoint, token, index)`
  - `emit_command` (function, line 632) `def emit_command(command, exit_code, category)`
  - `_context_from_payload` (function, line 648) `def _context_from_payload()`
  - `hook_command` (function, line 667) `def hook_command(command, exit_code)`
  - `status` (function, line 680) `def status()`
  - `flush` (function, line 689) `def flush(batch_size)`
  - `test_event` (function, line 701) `def test_event()`
  - `backfill` (function, line 710) `def backfill(paths, batch_size)`
  - `as_dict` (method, line 67) `def as_dict(self)`
  - `_password_flag` (function, line 138) `def _password_flag(match)`
  - `__init__` (method, line 191) `def __init__(self, config, sender, spool_path, audit_path, payload_reader)`
  - `config` (method, line 217) `def config(self)`
  - `configure` (method, line 221) `def configure(self, config)`
  - `set_context` (method, line 229) `def set_context(self)`
  - `_resolve` (method, line 239) `def _resolve(self, key, default)`
  - `_endpoint` (method, line 262) `def _endpoint(self)`
  - `build_event` (method, line 273) `def build_event(self, command, exit_code, category)`
  - `_append_row` (method, line 316) `def _append_row(self, path, row)`
  - `_read_spool` (method, line 330) `def _read_spool(self)`
  - `_write_spool` (method, line 352) `def _write_spool(self, rows)`
  - `emit` (method, line 370) `def emit(self, event)`
  - `emit_command` (method, line 385) `def emit_command(self, command, exit_code, category)`
  - `_elastic_envelope` (method, line 398) `def _elastic_envelope(self, events)`
  - `_splunk_envelope` (method, line 417) `def _splunk_envelope(self, events)`
  - `_webhook_envelope` (method, line 437) `def _webhook_envelope(self, events)`
  - `_envelope` (method, line 452) `def _envelope(self, events)`
  - `_sender_call` (method, line 470) `def _sender_call(self, url, headers, body)`
  - `_send_batch` (method, line 488) `def _send_batch(self, batch_size)`
  - `flush` (method, line 515) `def flush(self, batch_size)`
  - `status` (method, line 539) `def status(self)`
  - `test_event` (method, line 554) `def test_event(self)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/config.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py)
- Imported by: [`tests/test_purple_sync.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_purple_sync.py)

## modules/saas_attacks.py
- Doc: SaaS attacks — Microsoft 365, Google Workspace, Salesforce, ServiceNow exploitation.
- Layer: utility
- Language: py
- Symbols:
  - `SaaSConfig` (class, line 49) `class SaaSConfig`
  - `SaaSEnumerationTools` (class, line 71) `class SaaSEnumerationTools`
  - `SaaSAttackEngine` (class, line 152) `class SaaSAttackEngine`
  - `microsoft365_commands` (method, line 75) `def microsoft365_commands()`
  - `google_workspace_commands` (method, line 100) `def google_workspace_commands()`
  - `salesforce_commands` (method, line 118) `def salesforce_commands()`
  - `servicenow_commands` (method, line 135) `def servicenow_commands()`
  - `__init__` (method, line 163) `def __init__(self, config)`
  - `enumerate_all` (method, line 166) `def enumerate_all(self)`
  - `m365_ews_mail_search` (method, line 179) `def m365_ews_mail_search(self, search_term)`
  - `google_workspace_domain_wide_delegation` (method, line 228) `def google_workspace_domain_wide_delegation(self)`
  - `salesforce_report_mining` (method, line 257) `def salesforce_report_mining(self)`
  - `slack_data_mining` (method, line 286) `def slack_data_mining(self)`
  - `detect_external_sharing` (method, line 327) `def detect_external_sharing(self)`
  - `summary` (method, line 352) `def summary(self)`
- Imported by: [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/cloud_attacks.py)

## modules/scan_brief.py
- Doc: Scan brief: sharpen loop probes against services an nmap scan already found.
- Layer: utility
- Language: py
- Symbols:
  - `safe_target` (function, line 38) `def safe_target(target)`
  - `freshest_scan_xml` (function, line 53) `def freshest_scan_xml(target, sessions_dir)`
  - `parse_nmap_services` (function, line 79) `def parse_nmap_services(path)`
  - `build_brief` (function, line 121) `def build_brief(target, sessions_dir)`
  - `brief_to_yaml` (function, line 148) `def brief_to_yaml(brief)`
  - `write_brief` (function, line 165) `def write_brief(target, sessions_dir)`
  - `load_brief` (function, line 193) `def load_brief(path)`
  - `brief_path_for` (function, line 213) `def brief_path_for(target, sessions_dir)`
  - `focus_summary` (function, line 227) `def focus_summary(brief, limit)`
  - `intents_from_brief` (function, line 247) `def intents_from_brief(brief, limit)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/hardening.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_runner.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/sdk/facade.py), [`tests/test_scan_brief.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_scan_brief.py)

## modules/search.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Imported by: [`static/js/showdown-2.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/js/showdown-2.1.0.min.js)

## modules/security_sanitizers.py
- Doc: Security sanitizers shared across the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `SecurityConfig` (class, line 37) `class SecurityConfig`
  - `HeaderValueSanitizer` (class, line 101) `class HeaderValueSanitizer`
  - `SessionPathResolver` (class, line 162) `class SessionPathResolver`
  - `BindAddressResolver` (class, line 252) `class BindAddressResolver`
  - `CommandRedactor` (class, line 314) `class CommandRedactor`
  - `OutputSanitizer` (class, line 402) `class OutputSanitizer`
  - `build_default_config` (function, line 473) `def build_default_config(payload)`
  - `sanitize_client_id` (function, line 488) `def sanitize_client_id(value, max_length)`
  - `from_payload` (method, line 68) `def from_payload(cls, payload)`
  - `__init__` (method, line 115) `def __init__(self, config)`
  - `is_valid_name` (method, line 129) `def is_valid_name(self, name)`
  - `sanitize_value` (method, line 139) `def sanitize_value(self, value)`
  - `__init__` (method, line 174) `def __init__(self, base_dir, config)`
  - `base_dir` (method, line 192) `def base_dir(self)`
  - `resolve` (method, line 196) `def resolve(self, untrusted_name)`
  - `file_exists` (method, line 234) `def file_exists(self, untrusted_name)`
  - `__init__` (method, line 265) `def __init__(self, config, preferred_addresses)`
  - `_is_well_formed` (method, line 281) `def _is_well_formed(self, candidate)`
  - `resolve` (method, line 294) `def resolve(self)`
  - `__init__` (method, line 329) `def __init__(self, config)`
  - `_display_username` (method, line 341) `def _display_username(self, username)`
  - `_display_password` (method, line 349) `def _display_password(self, password)`
  - `render` (method, line 355) `def render(self, template, substitutions, username, password)`
  - `__init__` (method, line 414) `def __init__(self, config)`
  - `sanitize` (method, line 425) `def sanitize(self, value)`
  - `_sanitize` (method, line 429) `def _sanitize(self, value, depth)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2.py), [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/beacons/service.py), [`lazyc2/beacons/store.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/beacons/store.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/phishing.py), [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/beacon_history.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/c2_agent.py), [`modules/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/engagement_hooks.py), [`modules/exploitdb_c_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/exploitdb_c_bridge.py), [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazyown_bprfuzzer.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/traffic_recorder.py), [`scripts/pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/scripts/pwntomate.py), [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_security_sanitizers.py)

## modules/selector_manager.py
- Doc: Selector manager: deterministic priority cascade with provenance.
- Layer: utility
- Language: py
- Symbols:
  - `Proposal` (class, line 21) `class Proposal`
  - `Selection` (class, line 32) `class Selection`
  - `select` (function, line 42) `def select(proposals, is_blocked)`
- Imported by: [`tests/test_auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_auto_loop_memory.py)

## modules/selfupdate.py
- Doc: Guarded self-update for the LazyOwn working tree.
- Layer: utility
- Language: py
- Symbols:
  - `ReleaseArtifact` (class, line 24) `class ReleaseArtifact`
  - `Updater` (class, line 38) `class Updater`
  - `_run` (function, line 85) `def _run(argv, cwd, timeout)`
  - `_git` (function, line 90) `def _git(args, runner, cwd, timeout)`
  - `current_branch` (function, line 96) `def current_branch(runner)`
  - `dirty` (function, line 102) `def dirty(runner)`
  - `check` (function, line 108) `def check(branch, runner)`
  - `apply` (function, line 140) `def apply(branch, confirm, runner)`
  - `__init__` (method, line 47) `def __init__(self, live_path)`
  - `verify` (method, line 52) `def verify(self, artifact)`
  - `stage` (method, line 57) `def stage(self, artifact, directory)`
  - `rollback` (method, line 77) `def rollback(self)`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/lazyops.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_autonomous_ops.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_loop.py)

## modules/service_aliases.py
- Doc: Service alias knowledge for the matching surfaces.
- Layer: business_logic
- Language: py
- Imported by: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/auto_registry.py), [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_family.py), [`modules/exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/exploit_chain.py)

## modules/session_cleanup.py
- Doc: Ephemeral infrastructure cleanup on shell exit.
- Layer: utility
- Language: py
- Symbols:
  - `find_cloudflared_pids` (function, line 28) `def find_cloudflared_pids(ps_output)`
  - `_run_quiet` (function, line 49) `def _run_quiet(argv, timeout)`
  - `_compose_down` (function, line 66) `def _compose_down(compose_file, label)`
  - `stop_cloudflared_processes` (function, line 94) `def stop_cloudflared_processes()`
  - `cleanup_ephemeral_infra` (function, line 120) `def cleanup_ephemeral_infra()`
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyown.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_infra_disposable.py)

## modules/session_index.py
- Doc: Read-only campaign index over the sessions directory.
- Layer: utility
- Language: py
- Symbols:
  - `_validate_relative_segments` (function, line 91) `def _validate_relative_segments(clean, original)`
  - `_validate_search_pattern` (function, line 108) `def _validate_search_pattern(pattern)`
  - `Artifact` (class, line 134) `class Artifact`
  - `classify` (function, line 147) `def classify(rel)`
  - `SessionIndex` (class, line 170) `class SessionIndex`
  - `_read_jsonl` (function, line 618) `def _read_jsonl(path)`
  - `_age_of` (function, line 638) `def _age_of(iso_timestamp, now)`
  - `_mask_credential` (function, line 650) `def _mask_credential(value)`
  - `_as_scope_predicate` (function, line 661) `def _as_scope_predicate(in_scope)`
  - `_ip_sort_key` (function, line 687) `def _ip_sort_key(ip)`
  - `__init__` (method, line 173) `def __init__(self, root)`
  - `resolve_safe` (method, line 185) `def resolve_safe(self, rel)`
  - `artifacts` (method, line 214) `def artifacts(self)`
  - `read` (method, line 255) `def read(self, rel)`
  - `search` (method, line 303) `def search(self, pattern)`
  - `artifacts_for_host` (method, line 389) `def artifacts_for_host(self, host)`
  - `host_cards` (method, line 400) `def host_cards(self)`
  - `scope_frontier` (method, line 532) `def scope_frontier(self, in_scope)`
  - `overview` (method, line 589) `def overview(self, in_scope)`
  - `_check` (function, line 668) `def _check(ip)`
  - `_card` (function, line 414) `def _card(ip)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_mcp_helpers.py)
- Imported by: [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/campaign.py), [`tests/test_session_index.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_session_index.py)

## modules/session_rag.py
- Doc: — keyword RAG over sessions/ artefacts.
- Layer: utility
- Language: py
- Symbols:
  - `_chunk_text` (function, line 69) `def _chunk_text(text, size, overlap)`
  - `_KeywordFallback` (class, line 84) `class _KeywordFallback`
  - `_RagState` (class, line 149) `class _RagState`
  - `SessionRAG` (class, line 169) `class SessionRAG`
  - `get_rag` (function, line 390) `def get_rag()`
  - `__init__` (method, line 92) `def __init__(self)`
  - `load` (method, line 96) `def load(self, path)`
  - `save` (method, line 107) `def save(self, path)`
  - `add` (method, line 117) `def add(self, doc_id, text, meta)`
  - `query` (method, line 127) `def query(self, query_text, n)`
  - `count` (method, line 137) `def count(self)`
  - `reset` (method, line 140) `def reset(self)`
  - `load` (method, line 153) `def load(cls)`
  - `save` (method, line 162) `def save(self)`
  - `__init__` (method, line 172) `def __init__(self)`
  - `_init_backend` (method, line 181) `def _init_backend(self)`
  - `_iter_artefacts` (method, line 188) `def _iter_artefacts(self)`
  - `_index_file` (method, line 205) `def _index_file(self, path, collection_key)`
  - `index_new` (method, line 229) `def index_new(self)`
  - `index_parquet_sources` (method, line 249) `def index_parquet_sources(self, force)`
  - `index_all` (method, line 325) `def index_all(self)`
  - `query` (method, line 342) `def query(self, query_text, n, collection)`
  - `context_for_step` (method, line 355) `def context_for_step(self, phase, target, cmd, n)`
  - `stats` (method, line 375) `def stats(self)`
- Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/mcp_bridge.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_groq_agents.py), [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/integration_autonomous_flow.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_core_modules.py)

## modules/session_reader.py
- Doc: modules/session_reader.py
- Layer: utility
- Language: py
- Symbols:
  - `ImplantRecord` (class, line 39) `class ImplantRecord`
  - `CampaignTask` (class, line 74) `class CampaignTask`
  - `SessionSummary` (class, line 85) `class SessionSummary`
  - `AbstractReader` (class, line 127) `class AbstractReader(ABC)`
  - `ImplantCSVReader` (class, line 137) `class ImplantCSVReader(AbstractReader)`
  - `CommandOutputReader` (class, line 193) `class CommandOutputReader(AbstractReader)`
  - `DiscoveredHostReader` (class, line 214) `class DiscoveredHostReader(AbstractReader)`
  - `TaskReader` (class, line 232) `class TaskReader(AbstractReader)`
  - `TaskWriter` (class, line 257) `class TaskWriter`
  - `SessionAggregator` (class, line 313) `class SessionAggregator`
  - `get_aggregator` (function, line 347) `def get_aggregator()`
  - `is_privileged` (method, line 55) `def is_privileged(self)`
  - `platform` (method, line 60) `def platform(self)`
  - `ip_list` (method, line 69) `def ip_list(self)`
  - `active_client_ids` (method, line 94) `def active_client_ids(self)`
  - `privileged_sessions` (method, line 101) `def privileged_sessions(self)`
  - `unprivileged_sessions` (method, line 108) `def unprivileged_sessions(self)`
  - `latest_for` (method, line 114) `def latest_for(self, client_id)`
  - `task_by_status` (method, line 118) `def task_by_status(self, status)`
  - `read` (method, line 129) `def read(self, sessions_dir)`
  - `read` (method, line 157) `def read(self, sessions_dir)`
  - `read` (method, line 199) `def read(self, sessions_dir)`
  - `read` (method, line 217) `def read(self, sessions_dir)`
  - `read` (method, line 235) `def read(self, sessions_dir)`
  - `__init__` (method, line 260) `def __init__(self, sessions_dir)`
  - `append` (method, line 263) `def append(self, title, description, operator, status)`
  - `update_status` (method, line 288) `def update_status(self, task_id, status)`
  - `__init__` (method, line 319) `def __init__(self, implant_reader, output_reader, host_reader, task_reader)`
  - `aggregate` (method, line 331) `def aggregate(self, sessions_dir)`
- Imported by: [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_groq_agents.py), [`skills/mcp_tools/campaign_tasks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/campaign_tasks.py), [`skills/mcp_tools/session_status.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/session_status.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_core_modules.py)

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
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/atomic_exploit_bridge.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/command_and_control.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/atomic_exploit_bridge.py)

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
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py)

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
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/ai.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_autonomous_ops.py)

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
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/enum.py)
- Imported by: [`cli/commands/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/sleep_obfuscation.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/beacon_config_builder.py), [`tests/test_sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_sleep_obfuscation.py)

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
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/enum.py)
- Imported by: [`cli/commands/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/socks_proxy.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/beacon_config_builder.py), [`tests/test_socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_socks_proxy.py)

## modules/ss_cve_context.py
- Doc: CVE context builder for ``ss`` output, LLM-ready.
- Layer: utility
- Language: py
- Symbols:
  - `rows_from_results` (function, line 39) `def rows_from_results(results)`
  - `build_for_services` (function, line 61) `def build_for_services(services, config)`
  - `build_for_query` (function, line 103) `def build_for_query(query, config)`
  - `render_block` (function, line 119) `def render_block(payload)`
  - `llm_summary` (function, line 149) `def llm_summary(payload, config, complete_fn)`
  - `save_context` (function, line 186) `def save_context(payload, rhost, path)`
  - `publish_intel` (function, line 208) `def publish_intel(payload, rhost, task_id)`
  - `complete_fn` (function, line 175) `def complete_fn(text, max_tokens)`
- Depends on: [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_cve_feed.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/llm_factory.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/event_store.py)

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
- Imported by: [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/payload_arsenal.py)


Next: [KB_modules_p18.md](Agent-KB_modules_p18)
