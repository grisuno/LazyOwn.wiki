# Subsystem: modules (page 6 of 22)
Previous: [KB_modules_p5.md](Agent-KB_modules_p5)

## modules/custom_tools.py
- Doc: Operator-defined custom tools exposed to the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_store_file` (function, line 30) `def _store_file()`
  - `_load` (function, line 37) `def _load()`
  - `_save` (function, line 45) `def _save(payload)`
  - `add_tool` (function, line 52) `def add_tool(name, kind, target, description, method, body, timeout, trigger)`
  - `remove_tool` (function, line 108) `def remove_tool(name)`
  - `list_tools` (function, line 120) `def list_tools()`
  - `get_tool` (function, line 125) `def get_tool(name)`
  - `_trigger_tokens` (function, line 133) `def _trigger_tokens(raw)`
  - `match_tools` (function, line 138) `def match_tools(text, limit)`
  - `run_custom_tool_line` (function, line 162) `def run_custom_tool_line(command, on_output)`
  - `run_tool` (function, line 181) `def run_tool(name, arg, on_output)`
  - `_run_http` (function, line 209) `def _run_http(tool, arg, on_output)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/notify.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/notify.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`modules/loop/executor_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/executor_surface.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py)

## modules/cve_local.py
- Doc: Local CVE snapshot — offline SQLite database of NVD + Exploit-DB.
- Layer: utility
- Language: py
- Symbols:
  - `LocalCVE` (class, line 81) `class LocalCVE`
  - `_db_connect` (function, line 97) `def _db_connect(path)`
  - `CveLocalDB` (class, line 113) `class CveLocalDB`
  - `token_matches_version` (function, line 477) `def token_matches_version(products, version, keyword)`
  - `_now_iso` (function, line 493) `def _now_iso(offset_sec)`
  - `_fetch_url` (function, line 508) `def _fetch_url(url, headers)`
  - `_nvd_row` (function, line 531) `def _nvd_row(item)`
  - `_exploitdb_rows` (function, line 580) `def _exploitdb_rows(text)`
  - `get_db` (function, line 615) `def get_db()`
  - `reset_db` (function, line 627) `def reset_db()`
  - `sync` (function, line 633) `def sync(api_key, max_pages, delay_sec)`
  - `search` (function, line 650) `def search(keyword, version, max_results)`
  - `store_context` (function, line 664) `def store_context(host, services)`
  - `context_for_host` (function, line 677) `def context_for_host(host)`
  - `status` (function, line 689) `def status()`
  - `__post_init__` (method, line 91) `def __post_init__(self)`
  - `__init__` (method, line 116) `def __init__(self, path)`
  - `path` (method, line 126) `def path(self)`
  - `conn` (method, line 130) `def conn(self)`
  - `close` (method, line 140) `def close(self)`
  - `status` (method, line 146) `def status(self)`
  - `set_meta` (method, line 168) `def set_meta(self, key, value)`
  - `upsert_cves` (method, line 181) `def upsert_cves(self, rows)`
  - `upsert_exploits` (method, line 216) `def upsert_exploits(self, rows)`
  - `search` (method, line 250) `def search(self, keyword, version, max_results)`
  - `_exploit_ids_for` (method, line 298) `def _exploit_ids_for(self, cve_id)`
  - `store_context` (method, line 320) `def store_context(self, host, services)`
  - `context_for_host` (method, line 357) `def context_for_host(self, host, max_age_sec)`
  - `sync_nvd` (method, line 388) `def sync_nvd(self, api_key, max_pages, fetcher, delay_sec)`
  - `sync_exploitdb` (method, line 440) `def sync_exploitdb(self, fetcher)`
  - `_meta_value` (method, line 464) `def _meta_value(self, key)`
- Imported by: [`tests/test_cve_local.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cve_local.py)

## modules/cve_matcher.py
- Doc: modules/cve_matcher.py
- Layer: utility
- Language: py
- Symbols:
  - `CVEResult` (class, line 51) `class CVEResult`
  - `CVEMatcher` (class, line 60) `class CVEMatcher`
  - `get_matcher` (function, line 198) `def get_matcher()`
  - `search` (function, line 206) `def search(product, version, max_results)`
  - `__init__` (method, line 70) `def __init__(self, api_key, cache_dir)`
  - `search` (method, line 82) `def search(self)`
  - `search_by_cpe` (method, line 89) `def search_by_cpe(self, cpe_name, max_results)`
  - `_cache_path` (method, line 95) `def _cache_path(self, params)`
  - `_load_cache` (method, line 100) `def _load_cache(self, params)`
  - `_save_cache` (method, line 112) `def _save_cache(self, params, results)`
  - `_rate_limit` (method, line 121) `def _rate_limit(self)`
  - `_query` (method, line 128) `def _query(self)`
- Imported by: [`skills/mcp_tools/cve_search.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/cve_search.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_modules.py)

## modules/dacl_abuse.py
- Doc: DACL/SACL abuse module — ACL manipulation for AD privilege escalation.
- Layer: utility
- Language: py
- Symbols:
  - `ACEntry` (class, line 67) `class ACEntry`
  - `ACLTarget` (class, line 91) `class ACLTarget`
  - `DACLAbuseEngine` (class, line 113) `class DACLAbuseEngine`
  - `__init__` (method, line 136) `def __init__(self, domain, domain_sid, acl_data)`
  - `parse_bloodhound_acls` (method, line 143) `def parse_bloodhound_acls(self, edges)`
  - `parse_raw_aces` (method, line 182) `def parse_raw_aces(self, raw_nthashes)`
  - `compute_attack_chains` (method, line 224) `def compute_attack_chains(self)`
  - `adminsdholder_abuse_plan` (method, line 291) `def adminsdholder_abuse_plan(self, target_sid)`
  - `dcsync_rights_assignment_plan` (method, line 318) `def dcsync_rights_assignment_plan(self, target_sid, domain_dn)`
  - `owner_takeover_plan` (method, line 348) `def owner_takeover_plan(self, target_dn, attacker_sid)`
  - `_is_dangerous_ace` (method, line 379) `def _is_dangerous_ace(ace)`
  - `_calculate_severity` (method, line 384) `def _calculate_severity(target)`
  - `_guess_object_type` (method, line 397) `def _guess_object_type(dn)`
  - `_extract_cn` (method, line 414) `def _extract_cn(dn)`
  - `summary` (method, line 418) `def summary(self)`
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/active_directory.py), [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bloodhound_ingest.py)

## modules/daemon_selectors.py
- Doc: ReactiveSelector: Returns a pending reactive engine decision if one is available.
- Layer: utility
- Language: py
- Symbols:
  - `_daemon` (function, line 20) `def _daemon()`
  - `ReactiveSelector` (class, line 39) `class ReactiveSelector(ICommandSelector)`
  - `LLMSelector` (class, line 87) `class LLMSelector(ICommandSelector)`
  - `SWANSelector` (class, line 197) `class SWANSelector(ICommandSelector)`
  - `FallbackSelector` (class, line 269) `class FallbackSelector(ICommandSelector)`
  - `MetricsAwareSelector` (class, line 299) `class MetricsAwareSelector(ICommandSelector)`
  - `UnifiedBrainSelector` (class, line 507) `class UnifiedBrainSelector(ICommandSelector)`
  - `__init__` (method, line 45) `def __init__(self, reactive_engine)`
  - `register_output` (method, line 49) `def register_output(self, output, command, platform)`
  - `select` (method, line 78) `def select(self, target, phase, context)`
  - `select` (method, line 94) `def select(self, target, phase, context)`
  - `_llm_candidate` (method, line 100) `def _llm_candidate(self, target, phase, context)`
  - `select` (method, line 228) `def select(self, target, phase, context)`
  - `_swan_candidate` (method, line 234) `def _swan_candidate(self, target, phase, context)`
  - `select` (method, line 276) `def select(self, target, phase, context)`
  - `__init__` (method, line 320) `def __init__(self, wrapped, metrics_source, min_success_rate, min_attempts, window_seconds, cache_ttl_s, clock)`
  - `wrapped` (method, line 375) `def wrapped(self)`
  - `_resolve_source` (method, line 380) `def _resolve_source(self)`
  - `_current_summary` (method, line 409) `def _current_summary(self)`
  - `_should_skip` (method, line 441) `def _should_skip(self, command)`
  - `select` (method, line 465) `def select(self, target, phase, context)`
  - `__init__` (method, line 522) `def __init__(self, fail_counts)`
  - `select` (method, line 526) `def select(self, target, phase, context)`
  - `_ask_via` (function, line 165) `def _ask_via(_backend, _goal, _key)`
- Depends on: [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py), [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/metrics.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/selection/command_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/command_selector.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_llm.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## modules/dashboard_bp.py
- Doc: modules/dashboard_bp.py
- Layer: presentation
- Language: py
- Symbols:
  - `_require_login` (function, line 30) `def _require_login()`
  - `_read_jsonl` (function, line 71) `def _read_jsonl(path, last_n)`
  - `_read_json` (function, line 93) `def _read_json(path)`
  - `_count_lines` (function, line 103) `def _count_lines(path)`
  - `_aggregate_data` (function, line 113) `def _aggregate_data()`
  - `dashboard_index` (function, line 778) `def dashboard_index()`
  - `dashboard_api_data` (function, line 784) `def dashboard_api_data()`
  - `_read_loot_lines` (function, line 800) `def _read_loot_lines(pattern)`
  - `_read_loot` (function, line 817) `def _read_loot()`
  - `dashboard_loot` (function, line 902) `def dashboard_loot()`
  - `_normalize_ts` (function, line 913) `def _normalize_ts(raw)`
  - `_read_timeline` (function, line 934) `def _read_timeline()`
  - `dashboard_timeline` (function, line 1017) `def dashboard_timeline()`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_modules.py), [`tests/test_dashboard_routes.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_dashboard_routes.py)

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
- Imported by: [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_dashboard.py), [`skills/mcp_tools/dashboard_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/dashboard_snapshot.py)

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
- Depends on: [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)
- Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py), [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py), [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py), [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api_v1.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py), [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db_writer.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/estorides_importer.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hash_cracker.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/integrations/nuclei_parser.py), [`modules/lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_search.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/opsec_scorer.py), [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/campaign_db.py), [`modules/sinks/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/lazy_intel.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/state_manager.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/devtools/core_smoke.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/mcp_tools/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/db.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/conftest.py), [`tests/test_api_v1.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_api_v1.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_autonomous_ops.py), [`tests/test_daemon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_daemon_loop.py), [`tests/test_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_db.py), [`tests/test_db_writer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_db_writer.py), [`tests/test_lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_search.py), [`tests/test_mutation_verification.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mutation_verification.py), [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py), [`tests/test_security_hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_hardening.py), [`tests/test_sink_lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_sink_lazy_intel.py)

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
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py)
- Imported by: [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/campaign_db.py), [`tests/test_db_writer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_db_writer.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ledger.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- Imported by: [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/decoy.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/honeytokens.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py)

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
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py)
- Imported by: [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py)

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
- Imported by: [`modules/closedloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/closedloop.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/defense_stages.py), [`tests/test_defense_eval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_defense_eval.py), [`tests/test_defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_defense_stages.py)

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
- Depends on: [`modules/closedloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/closedloop.py), [`modules/defense_eval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/defense_eval.py), [`modules/hunt_verify.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hunt_verify.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`tests/test_defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_defense_stages.py)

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
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/active_directory.py)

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
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_oracle.py)
- Imported by: [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_purple.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_oracle.py), [`tests/test_detection_calibration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_calibration.py), [`tests/test_detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_feed.py), [`tests/test_review_hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_review_hardening.py)

## modules/detection_map.py
- Doc: Single mapping from an offensive capability to its detection artifact.
- Layer: utility
- Language: py
- Symbols:
  - `detection_for` (function, line 41) `def detection_for(capability)`
  - `detection_for_command` (function, line 53) `def detection_for_command(command)`
  - `detection_for_vector` (function, line 70) `def detection_for_vector(candidate)`
- Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py)
- Imported by: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`tests/test_detection_map.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_map.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_feed.py)
- Imported by: [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_purple.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`modules/detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_feed.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_policy.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py), [`tests/test_detection_calibration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_calibration.py), [`tests/test_detection_dampening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_dampening.py), [`tests/test_detection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_feed.py), [`tests/test_loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_ai_bridge.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_moe_rl_swan.py)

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
- Imported by: [`tests/test_detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_detection_synthesizer.py)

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
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`modules/doh_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/doh_beacon.py), [`tests/test_lazy_covert_channels.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_covert_channels.py)

## modules/digest.py
- Doc: Operator digest generation for loop runs.
- Layer: utility
- Language: py
- Symbols:
  - `build_engine_digest` (function, line 19) `def build_engine_digest(task_id, status, rounds, findings, facts, blocks, reaction_backlog)`
  - `write_digest` (function, line 70) `def write_digest(task_id, body, root)`
  - `worker_results_digest` (function, line 81) `def worker_results_digest(rows)`
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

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
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py)
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dns_exfil.py)


Next: [KB_modules_p7.md](Agent-KB_modules_p7)
