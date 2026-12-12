# Subsystem: modules (page 9 of 21)
Previous: [KB_modules_p8.md](Agent-KB_modules_p8)

## modules/harness.py
- Doc: Deterministic harness gate for the LazyOwn loop.
- Layer: utility
- Language: py
- Symbols:
  - `harness_enabled` (function, line 30) `def harness_enabled()`
  - `gate` (function, line 65) `def gate(name)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- Imported by: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_agentic.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_core.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp_opencode.py)

## modules/hash_cracker.py
- Doc: Hash cracking pipeline — John the Ripper and Hashcat integration.
- Layer: utility
- Language: py
- Symbols:
  - `CrackResult` (class, line 155) `class CrackResult`
  - `HashIdentifier` (class, line 168) `class HashIdentifier`
  - `HashCracker` (class, line 179) `class HashCracker`
  - `crack_secretsdump_output` (function, line 616) `def crack_secretsdump_output(filepath, wordlist, rhost)`
  - `__init__` (method, line 192) `def __init__(self, wordlist, rules, use_hashcat, timeout)`
  - `_resolve_wordlist` (method, line 206) `def _resolve_wordlist(self)`
  - `identify` (method, line 214) `def identify(self, line)`
  - `identify_file` (method, line 301) `def identify_file(self, filepath)`
  - `crack_file` (method, line 323) `def crack_file(self, filepath, wordlist, hash_types)`
  - `import_to_db` (method, line 379) `def import_to_db(self, results, rhost, workspace_name)`
  - `import_to_world_model` (method, line 427) `def import_to_world_model(self, results, host)`
  - `_crack_batch_hashcat` (method, line 456) `def _crack_batch_hashcat(self, idents, hash_type, fmt_info, wordlist)`
  - `_crack_batch_john` (method, line 526) `def _crack_batch_john(self, idents, hash_type, fmt_info, wordlist)`
  - `_parse_hashcat_output` (method, line 592) `def _parse_hashcat_output(stdout, stderr, original)`
  - `_parse_john_show` (method, line 607) `def _parse_john_show(show_output, original)`
  - `_hash_only` (function, line 465) `def _hash_only(ident)`
- Depends on: [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/defaults.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
- Imported by: [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py), [`modules/crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/crack_consumer.py)

## modules/hive_invoke.py
- Doc: modules/hive_invoke.py
- Layer: utility
- Language: py
- Symbols:
  - `_get_toposwarm` (function, line 50) `def _get_toposwarm()`
  - `_find_claude` (function, line 114) `def _find_claude()`
  - `_parse_argv` (function, line 119) `def _parse_argv(argv)`
  - `_run_print_mode` (function, line 149) `def _run_print_mode(prompt, effort, claude_bin)`
  - `_run_interactive_mode` (function, line 171) `def _run_interactive_mode(prompt, effort, claude_bin)`
  - `_run_toposwarm_mode` (function, line 204) `def _run_toposwarm_mode(prompt, effort, bridge)`
  - `main` (function, line 254) `def main(argv)`
- Depends on: [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/toposwarm_bridge.py)

## modules/honeytokens.py
- Doc: Honeytokens: fake credential tripwires that alert on first touch.
- Layer: utility
- Language: py
- Symbols:
  - `_install_seed` (function, line 61) `def _install_seed()`
  - `_kind_seed` (function, line 102) `def _kind_seed(kind)`
  - `_seed_for` (function, line 117) `def _seed_for(kind)`
  - `_seed_hex` (function, line 143) `def _seed_hex(kind, length)`
  - `_seed_b64` (function, line 156) `def _seed_b64(kind, length)`
  - `_hostname` (function, line 171) `def _hostname()`
  - `_fake_aws_credentials` (function, line 181) `def _fake_aws_credentials()`
  - `_fake_kubeconfig` (function, line 199) `def _fake_kubeconfig()`
  - `_fake_ssh_key` (function, line 229) `def _fake_ssh_key()`
  - `_fake_credentials_txt` (function, line 256) `def _fake_credentials_txt()`
  - `_fake_api_env` (function, line 268) `def _fake_api_env()`
  - `_fake_spn_manifest` (function, line 279) `def _fake_spn_manifest()`
  - `token_id` (function, line 302) `def token_id(kind, path)`
  - `_root` (function, line 316) `def _root(config)`
  - `content_for` (function, line 324) `def content_for(kind)`
  - `build_tokens` (function, line 337) `def build_tokens(config)`
  - `_manifest` (function, line 369) `def _manifest()`
  - `_save_manifest` (function, line 377) `def _save_manifest(manifest)`
  - `plant` (function, line 387) `def plant(config)`
  - `planted_tokens` (function, line 444) `def planted_tokens()`
  - `remove` (function, line 450) `def remove(config)`
  - `HoneyWatcher` (class, line 506) `class HoneyWatcher`
  - `shared_watcher` (function, line 600) `def shared_watcher()`
  - `status` (function, line 609) `def status()`
  - `__init__` (method, line 514) `def __init__(self)`
  - `running` (method, line 520) `def running(self)`
  - `_paths_now` (method, line 524) `def _paths_now(self)`
  - `_on_event` (method, line 528) `def _on_event(self, event)`
  - `start` (method, line 544) `def start(self)`
  - `stop` (method, line 582) `def stop(self)`
  - `_TripwireHandler` (class, line 563) `class _TripwireHandler(FileSystemEventHandler)`
  - `on_any_event` (method, line 564) `def on_any_event(self, event)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py), [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- Imported by: [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)

## modules/hostdiscover.sh
- Layer: utility
- Language: sh
- Symbols:
  - `extract_ips_from_arp` (function, line 21)
  - `extract_listening_ips_from_netstat` (function, line 26)

## modules/hunt_verify.py
- Doc: Evidence verdict verification for hunting and chain stages.
- Layer: utility
- Language: py
- Symbols:
  - `EventRecord` (class, line 48) `class EventRecord`
  - `StageSpec` (class, line 60) `class StageSpec`
  - `Observation` (class, line 73) `class Observation`
  - `StageAssessment` (class, line 85) `class StageAssessment`
  - `Verification` (class, line 116) `class Verification`
  - `_unique` (function, line 138) `def _unique(values)`
  - `field_present` (function, line 150) `def field_present(fields, field_name)`
  - `_field_present` (function, line 170) `def _field_present(event, field_name)`
  - `_scalar_present` (function, line 175) `def _scalar_present(value)`
  - `_stage_matches` (function, line 186) `def _stage_matches(spec, event)`
  - `validate_specs` (function, line 195) `def validate_specs(specs)`
  - `verify_stages` (function, line 230) `def verify_stages(specs, observations, events, scope_covered)`
  - `_assess_stage` (function, line 308) `def _assess_stage(spec, observations, events, complete, warnings)`
  - `to_dict` (method, line 99) `def to_dict(self)`
  - `chain_proven` (method, line 124) `def chain_proven(self)`
  - `to_dict` (method, line 128) `def to_dict(self)`
- Imported by: [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_runner.py), [`modules/defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/defense_stages.py)

## modules/ia_code_analysis.py
- Doc: CodeAnalyzer: Analyzes source code in a directory and its subdirectories.
- Layer: utility
- Language: py
- Symbols:
  - `CodeAnalyzer` (class, line 28) `class CodeAnalyzer`
  - `analyze_with_deepseek` (function, line 66) `def analyze_with_deepseek(code_content, file_path, mode)`
  - `save_results_to_json` (function, line 123) `def save_results_to_json(results, file_path)`
  - `start_analysis` (function, line 169) `def start_analysis(code_dir, mode)`
  - `parse_args` (function, line 178) `def parse_args()`
  - `__init__` (method, line 33) `def __init__(self, mode)`
  - `analyze_directory` (method, line 37) `def analyze_directory(self, directory)`
  - `analyze_code_file` (method, line 49) `def analyze_code_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/logging_config.py)

## modules/ia_logs_analysis.py
- Doc: Author: Your Name Email: youremail@example.com Creation Date: 10/06/2024 License: AGPL v3...
- Layer: utility
- Language: py
- Symbols:
  - `LogFileHandler` (class, line 54) `class LogFileHandler(FileSystemEventHandler)`
  - `analyze_with_deepseek` (function, line 94) `def analyze_with_deepseek(log_content, mode)`
  - `start_monitoring` (function, line 147) `def start_monitoring(log_dir, mode)`
  - `parse_args` (function, line 168) `def parse_args()`
  - `__init__` (method, line 59) `def __init__(self, mode)`
  - `on_modified` (method, line 64) `def on_modified(self, event)`
  - `analyze_log_file` (method, line 75) `def analyze_log_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/logging_config.py)

## modules/ia_network_analysis.py
- Doc: Autor: grisun0 Fecha de creación: 30/01/2025 Licencia: AGPL v3  Descripción: Bot de monitoreo de...
- Layer: utility
- Language: py
- Symbols:
  - `analyze_with_deepseek` (function, line 39) `def analyze_with_deepseek(packet_info, mode)`
  - `packet_callback` (function, line 91) `def packet_callback(packet, mode)`
  - `start_monitoring` (function, line 130) `def start_monitoring(interface, timeout, mode)`
  - `parse_args` (function, line 154) `def parse_args()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/logging_config.py)

## modules/img2bin.py
- Layer: utility
- Language: py
- Symbols:
  - `imagen_a_binario` (function, line 7) `def imagen_a_binario(imagen_input, binario_output, block_size)`
  - `main` (function, line 43) `def main()`

## modules/intel_fusion.py
- Doc: Sessions attack-intel fusion: data -> information -> intelligence.
- Layer: utility
- Language: py
- Symbols:
  - `_ad_high_value` (function, line 125) `def _ad_high_value(kind, label, properties)`
  - `_service_cve_matches` (function, line 180) `def _service_cve_matches(service_name, version_text, svc)`
  - `_extract_cve_id` (function, line 230) `def _extract_cve_id(vuln)`
  - `_ad_properties` (function, line 239) `def _ad_properties(raw)`
  - `_ad_domain` (function, line 253) `def _ad_domain(properties, label)`
  - `_fuse_bloodhound` (function, line 266) `def _fuse_bloodhound(world, nodes, add_node, add_edge, tag_source, c2_id)`
  - `_family_color` (function, line 551) `def _family_color(name)`
  - `node_id` (function, line 562) `def node_id(kind, value)`
  - `_load_json` (function, line 568) `def _load_json(path, default)`
  - `_read_lines` (function, line 578) `def _read_lines(path, limit)`
  - `_host_mentions` (function, line 595) `def _host_mentions(text)`
  - `_file_pagerank` (function, line 600) `def _file_pagerank(ids, pairs, alpha, max_iter, tol)`
  - `build_intel_graph` (function, line 630) `def build_intel_graph(sessions_dir, est_cap, campaign)`
  - `_node_doc` (function, line 959) `def _node_doc(node)`
  - `_symbol_list` (function, line 988) `def _symbol_list(node)`
  - `_enrich_readmenator_fields` (function, line 1009) `def _enrich_readmenator_fields(nodes, edges)`
  - `group_colors` (function, line 1137) `def group_colors(graph)`
  - `page_settings` (function, line 1153) `def page_settings(graph)`
  - `build_analytics` (function, line 1210) `def build_analytics(graph, summary)`
  - `_fibonacci_sphere` (function, line 1245) `def _fibonacci_sphere(count)`
  - `_split_caps` (function, line 1261) `def _split_caps(labels, sizes, points, lattice, out)`
  - `_unit` (function, line 1290) `def _unit(vec)`
  - `build_bundle_payload` (function, line 1298) `def build_bundle_payload(graph)`
  - `bundle_settings` (function, line 1417) `def bundle_settings(graph)`
  - `assign_layout` (function, line 1448) `def assign_layout(graph, mode)`
  - `_score_lines` (function, line 1513) `def _score_lines(host_value, detail)`
  - `_svg_text` (function, line 1551) `def _svg_text(value)`
  - `_svg_attr` (function, line 1558) `def _svg_attr(value)`
  - `_svg_rank` (function, line 1563) `def _svg_rank(node)`
  - `svg_selection` (function, line 1574) `def svg_selection(graph, cap_nodes)`
  - `_svg_place` (function, line 1592) `def _svg_place(ids)`
  - `_svg_host_of` (function, line 1609) `def _svg_host_of(node)`
  - `relations_svg` (function, line 1614) `def relations_svg(graph, cap_nodes)`
  - `_recency_lines` (function, line 1686) `def _recency_lines(sessions_dir, host_value)`
  - `_ghost_lines` (function, line 1704) `def _ghost_lines(sessions_dir, host_value)`
  - `write_summary` (function, line 1721) `def write_summary(graph, sessions_dir)`
  - `add_node` (function, line 647) `def add_node(kind, value, label)`
  - `add_edge` (function, line 665) `def add_edge(src, dst, kind, evidence, weight, color)`
  - `tag_source` (function, line 688) `def tag_source(nid, source)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/bloodhound_ingest.py), [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_fusion.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/finding_lifecycle.py), [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_cve_feed.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py), [`modules/lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_world_diff.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py), [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py), [`modules/sinks/intel_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/intel_graph.py), [`modules/world_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_graph.py), [`tests/test_intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_intel_fusion.py)

## modules/intelligence_engine.py
- Doc: IntelligenceEngine — unified collection→analysis→intelligence pipeline.
- Layer: utility
- Language: py
- Symbols:
  - `IntelligenceConfig` (class, line 58) `class IntelligenceConfig`
  - `CollectedFact` (class, line 79) `class CollectedFact`
  - `IntelligenceAssessment` (class, line 94) `class IntelligenceAssessment`
  - `CounterIntelFinding` (class, line 109) `class CounterIntelFinding`
  - `IntelligenceEngine` (class, line 120) `class IntelligenceEngine`
  - `get_intelligence_engine` (function, line 1132) `def get_intelligence_engine(config)`
  - `__init__` (method, line 143) `def __init__(self, config)`
  - `_newest_scan_xml_with_versions` (method, line 154) `def _newest_scan_xml_with_versions(self, target)`
  - `_xml_scan_weight` (method, line 177) `def _xml_scan_weight(self, xml_path)`
  - `_xml_has_versions` (method, line 193) `def _xml_has_versions(self, xml_path)`
  - `collect_from_scan` (method, line 197) `def collect_from_scan(self, target)`
  - `_collect_from_scan_xml` (method, line 243) `def _collect_from_scan_xml(self, xml_path, target)`
  - `collect_from_tool` (method, line 332) `def collect_from_tool(self, output, tool, host)`
  - `collect_from_estorides` (method, line 369) `def collect_from_estorides(self, target)`
  - `collect_from_nuclei` (method, line 411) `def collect_from_nuclei(self, target)`
  - `collect_from_yara` (method, line 453) `def collect_from_yara(self, target_path)`
  - `collect_from_factstore` (method, line 492) `def collect_from_factstore(self)`
  - `analyze` (method, line 593) `def analyze(self)`
  - `_correlate_services_to_vulns` (method, line 610) `def _correlate_services_to_vulns(self)`
  - `_match_vulns_versioned` (method, line 655) `def _match_vulns_versioned(self, fact)`
  - `_legacy_match_rows` (method, line 685) `def _legacy_match_rows(self, fact)`
  - `_match_known_vulns` (method, line 714) `def _match_known_vulns(fact)`
  - `_correlate_creds_to_hosts` (method, line 742) `def _correlate_creds_to_hosts(self)`
  - `_correlate_domains_to_infrastructure` (method, line 765) `def _correlate_domains_to_infrastructure(self)`
  - `_rank_targets` (method, line 781) `def _rank_targets(self)`
  - `_detect_killchain_gaps` (method, line 821) `def _detect_killchain_gaps(self)`
  - `produce_intelligence` (method, line 862) `def produce_intelligence(self)`
  - `_map_category_to_mitre` (method, line 877) `def _map_category_to_mitre(category)`
  - `produce_counter_intelligence` (method, line 892) `def produce_counter_intelligence(self)`
  - `disseminate` (method, line 942) `def disseminate(self)`
  - `run_full_cycle` (method, line 1046) `def run_full_cycle(self, target)`
  - `get_intel_report` (method, line 1075) `def get_intel_report(self)`
  - `_is_placeholder` (method, line 1126) `def _is_placeholder(value)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py), [`modules/factsio.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/factsio.py), [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_bridge.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_parser.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/obs_parser.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py), [`modules/yara_scanner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py)
- Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/mcp_bridge.py)

## modules/intercept.py
- Doc: User-configurable tool-call interception layer with human-in-loop approvals.
- Layer: utility
- Language: py
- Symbols:
  - `InterceptAction` (class, line 21) `class InterceptAction(StrEnum)`
  - `InterceptConfig` (class, line 33) `class InterceptConfig`
  - `InterceptRule` (class, line 50) `class InterceptRule`
  - `PendingApproval` (class, line 77) `class PendingApproval`
  - `InterceptVerdict` (class, line 92) `class InterceptVerdict`
  - `builtin_rules` (function, line 101) `def builtin_rules()`
  - `scope_blocked` (function, line 154) `def scope_blocked(target)`
  - `observe_post_tool` (function, line 167) `def observe_post_tool(output)`
  - `Interceptor` (class, line 177) `class Interceptor`
  - `Guard` (class, line 283) `class Guard`
  - `__post_init__` (method, line 61) `def __post_init__(self)`
  - `matches` (method, line 68) `def matches(self, tool, command)`
  - `__init__` (method, line 180) `def __init__(self, rules, ask_timeout_sec, timeout_action)`
  - `rules` (method, line 198) `def rules(self)`
  - `add_rule` (method, line 203) `def add_rule(self, rule)`
  - `remove_rule` (method, line 209) `def remove_rule(self, pattern)`
  - `evaluate` (method, line 218) `def evaluate(self, tool, command)`
  - `decide` (method, line 248) `def decide(self, approval_id, decision)`
  - `pending_approvals` (method, line 262) `def pending_approvals(self)`
  - `approval_status` (method, line 277) `def approval_status(self, approval_id)`
  - `__init__` (method, line 286) `def __init__(self, interceptor)`
  - `interceptor` (method, line 294) `def interceptor(self)`
  - `check` (method, line 298) `def check(self, tool, command)`
  - `observe` (method, line 314) `def observe(self, output, source)`
  - `record_failure` (method, line 323) `def record_failure(self, source)`
  - `audit_log` (method, line 328) `def audit_log(self, limit)`
  - `attribution` (method, line 333) `def attribution(self)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py)
- Imported by: [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/daemon_ctl.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py), [`modules/loop/objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/objective_bootstrap.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`tests/test_engage_gates.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_engage_gates.py), [`tests/test_safety_gates.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_safety_gates.py)

## modules/internal_discover.sh
- Layer: utility
- Language: sh

## modules/iptables_portforward.sh
- Layer: utility
- Language: sh
- Symbols:
  - `display_usage` (function, line 29)

## modules/jsonl_tail.py
- Doc: Incremental JSONL reader shared by the monitor TUI and the loop runner.
- Layer: utility
- Language: py
- Symbols:
  - `JsonlTail` (class, line 14) `class JsonlTail`
  - `__init__` (method, line 17) `def __init__(self, path)`
  - `read_new` (method, line 22) `def read_new(self, limit)`
- Imported by: [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazy_orchestrator.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_runner.py)

## modules/jwtexploit.py
- Layer: utility
- Language: py

## modules/k8s_attacks.py
- Doc: Kubernetes attack module — RBAC enumeration, pod escape, etcd access, Helm abuse.
- Layer: utility
- Language: py
- Symbols:
  - `K8sConfig` (class, line 57) `class K8sConfig`
  - `K8SAttackEngine` (class, line 77) `class K8SAttackEngine`
  - `__init__` (method, line 87) `def __init__(self, config)`
  - `enumerate_rbac` (method, line 90) `def enumerate_rbac(self)`
  - `privileged_pod_escape` (method, line 118) `def privileged_pod_escape(self)`
  - `service_account_token_theft` (method, line 173) `def service_account_token_theft(self)`
  - `kubelet_anonymous_auth_abuse` (method, line 198) `def kubelet_anonymous_auth_abuse(self)`
  - `etcd_access_exploitation` (method, line 222) `def etcd_access_exploitation(self)`
  - `helm_tiller_abuse` (method, line 250) `def helm_tiller_abuse(self)`
  - `persistence_techniques` (method, line 278) `def persistence_techniques(self)`
  - `summary` (method, line 318) `def summary(self)`
- Imported by: [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/cloud_attacks.py)

## modules/kerberoasting.py
- Doc: Advanced Kerberoasting — targeted SPN enumeration, AES-only attacks, hashcat integration.
- Layer: utility
- Language: py
- Symbols:
  - `KerberoastTarget` (class, line 38) `class KerberoastTarget`
  - `KerberoastHash` (class, line 59) `class KerberoastHash`
  - `KerberoastingEngine` (class, line 79) `class KerberoastingEngine`
  - `__init__` (method, line 95) `def __init__(self, domain, dc_ip, username, password, hash)`
  - `enumerate_spns` (method, line 112) `def enumerate_spns(self, ldap_output, bloodhound_data)`
  - `_prioritize_targets` (method, line 169) `def _prioritize_targets(self)`
  - `request_tgs_aes_only` (method, line 187) `def request_tgs_aes_only(self, user_spn)`
  - `request_tgs_rc4` (method, line 208) `def request_tgs_rc4(self, user_spn)`
  - `request_tgs` (method, line 219) `def request_tgs(self, user_spn, etype)`
  - `_build_hash_string` (method, line 248) `def _build_hash_string(self, spn, etype)`
  - `_hashcat_command` (method, line 268) `def _hashcat_command(hash_str, mode)`
  - `targeted_kerberoast` (method, line 271) `def targeted_kerberoast(self, high_value_only)`
  - `asreproast_check` (method, line 306) `def asreproast_check(self, usernames)`
  - `extract_hashes_from_pcap` (method, line 321) `def extract_hashes_from_pcap(self, pcap_path)`
  - `detect_kerberoasting_activity` (method, line 336) `def detect_kerberoasting_activity(self, event_log)`
  - `build_hashcat_batch` (method, line 379) `def build_hashcat_batch(self, output_path)`
  - `summary` (method, line 401) `def summary(self)`
  - `priority` (function, line 172) `def priority(target)`
- Depends on: [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_core.py)
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py)

## modules/kerberos_core.py
- Doc: Native Kerberos protocol library — AS-REQ, TGS-REQ, ticket parsing, encryption.
- Layer: utility
- Language: py
- Symbols:
  - `_md4_digest` (function, line 21) `def _md4_digest(data)`
  - `_pure_md4` (function, line 44) `def _pure_md4(data)`
  - `KerberosPrincipal` (class, line 226) `class KerberosPrincipal`
  - `EncryptedData` (class, line 244) `class EncryptedData`
  - `KerberosTicket` (class, line 259) `class KerberosTicket`
  - `PACSignature` (class, line 300) `class PACSignature`
  - `PACInfo` (class, line 315) `class PACInfo`
  - `TGSRequest` (class, line 336) `class TGSRequest`
  - `KerberosCrypto` (class, line 358) `class KerberosCrypto`
  - `KerberosCore` (class, line 494) `class KerberosCore`
  - `KerberosErrorParser` (class, line 774) `class KerberosErrorParser`
  - `TicketValidator` (class, line 793) `class TicketValidator`
  - `_rol` (function, line 60) `def _rol(value, amount)`
  - `to_string` (method, line 239) `def to_string(self)`
  - `has_flag` (method, line 294) `def has_flag(self, flag_name)`
  - `__init__` (method, line 364) `def __init__(self)`
  - `derive_aes_key` (method, line 369) `def derive_aes_key(password, salt, etype)`
  - `derive_rc4_key` (method, line 405) `def derive_rc4_key(password)`
  - `aes_encrypt` (method, line 416) `def aes_encrypt(self, key, plaintext, usage)`
  - `aes_decrypt` (method, line 448) `def aes_decrypt(self, key, ciphertext, usage)`
  - `compute_checksum` (method, line 476) `def compute_checksum(key, data, etype)`
  - `__init__` (method, line 508) `def __init__(self, domain, dc_host, dc_ip)`
  - `get_supported_etypes` (method, line 514) `def get_supported_etypes(self)`
  - `build_as_req` (method, line 522) `def build_as_req(self, username, domain, password, etype)`
  - `build_tgs_req` (method, line 576) `def build_tgs_req(self, params)`
  - `parse_as_rep` (method, line 621) `def parse_as_rep(self, as_rep_data, key, etype)`
  - `parse_tgs_rep` (method, line 637) `def parse_tgs_rep(self, tgs_rep_data, session_key, etype)`
  - `decrypt_ticket` (method, line 650) `def decrypt_ticket(self, ticket_data, key, etype)`
  - `parse_pac` (method, line 675) `def parse_pac(self, pac_data)`
  - `_parse_pac_buffer` (method, line 709) `def _parse_pac_buffer(pac, buf_type, buf_data)`
  - `_build_pa_enc_timestamp` (method, line 727) `def _build_pa_enc_timestamp(self, key, etype, timestamp)`
  - `_parse_kdc_rep` (method, line 740) `def _parse_kdc_rep(self, data, key, etype, rep_type)`
  - `_rc4_encrypt` (method, line 754) `def _rc4_encrypt(key, data, usage)`
  - `_rc4_decrypt` (method, line 764) `def _rc4_decrypt(key, data, usage)`
  - `parse_error` (method, line 778) `def parse_error(error_data)`
  - `is_expired` (method, line 797) `def is_expired(endtime, grace_period)`
  - `validate_flags` (method, line 810) `def validate_flags(ticket, required_flags)`
  - `validate_pac_checksums` (method, line 826) `def validate_pac_checksums(pac)`
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py), [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberoasting.py), [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_tickets.py)

## modules/kerberos_tickets.py
- Doc: Kerberos ticket forgery attacks — silver, golden, diamond, sapphire tickets.
- Layer: utility
- Language: py
- Symbols:
  - `SilverTicketConfig` (class, line 36) `class SilverTicketConfig`
  - `GoldenTicketConfig` (class, line 65) `class GoldenTicketConfig`
  - `DiamondTicketConfig` (class, line 94) `class DiamondTicketConfig`
  - `SilverTicketForger` (class, line 124) `class SilverTicketForger`
  - `GoldenTicketForger` (class, line 265) `class GoldenTicketForger`
  - `DiamondTicketForger` (class, line 397) `class DiamondTicketForger`
  - `SapphireTicketForger` (class, line 462) `class SapphireTicketForger`
  - `SkeletonKeyInjector` (class, line 567) `class SkeletonKeyInjector`
  - `__init__` (method, line 131) `def __init__(self)`
  - `forge` (method, line 134) `def forge(self, config)`
  - `_resolve_key` (method, line 190) `def _resolve_key(self, config)`
  - `_build_silver_pac` (method, line 200) `def _build_silver_pac(self, config, start, end)`
  - `_build_enc_ticket_part` (method, line 206) `def _build_enc_ticket_part(self, config, start, end, flags, key, etype)`
  - `_build_ticket_structure` (method, line 225) `def _build_ticket_structure(self, config, flags, enc_part)`
  - `_build_kirbi` (method, line 235) `def _build_kirbi(self, ticket, enc_part, etype)`
  - `_mimikatz_inject_command` (method, line 244) `def _mimikatz_inject_command(self, config)`
  - `_impacket_command` (method, line 254) `def _impacket_command(self, config)`
  - `__init__` (method, line 272) `def __init__(self)`
  - `forge` (method, line 275) `def forge(self, config)`
  - `_resolve_krbtgt_key` (method, line 324) `def _resolve_krbtgt_key(self, config)`
  - `_build_golden_pac` (method, line 339) `def _build_golden_pac(self, config)`
  - `_build_golden_enc_part` (method, line 346) `def _build_golden_enc_part(self, config, start, end, flags, key)`
  - `_assemble_tgt` (method, line 368) `def _assemble_tgt(self, config, flags, enc_part)`
  - `_mimikatz_command` (method, line 379) `def _mimikatz_command(self, config)`
  - `_impacket_command` (method, line 388) `def _impacket_command(self, config)`
  - `__init__` (method, line 405) `def __init__(self)`
  - `forge` (method, line 408) `def forge(self, config)`
  - `_build_diamond_pac` (method, line 446) `def _build_diamond_pac(self, config)`
  - `__init__` (method, line 469) `def __init__(self, kerberos_core)`
  - `forge_s4u2self` (method, line 472) `def forge_s4u2self(self, tgt, session_key, target_user, target_service, domain)`
  - `forge_rbcd` (method, line 530) `def forge_rbcd(self, machine_account_hash, target_service, domain, username)`
  - `detect_skeleton_key` (method, line 578) `def detect_skeleton_key(target_host, domain, dc_ip)`
  - `inject_command` (method, line 600) `def inject_command(target_host)`
  - `cleanup_command` (method, line 612) `def cleanup_command()`
- Depends on: [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_core.py)
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py)

## modules/kill_chain_viz.py
- Doc: SVG / HTML kill-chain visualizer — generates standalone HTML with embedded SVG.
- Layer: utility
- Language: py
- Symbols:
  - `_load_phases` (function, line 20) `def _load_phases(sessions)`
  - `_read_target` (function, line 27) `def _read_target()`
  - `_build_svg` (function, line 34) `def _build_svg(phases)`
  - `generate_html` (function, line 69) `def generate_html(target, sessions)`
  - `generate_svg` (function, line 102) `def generate_svg(target, sessions)`
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/killchain.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py)

## modules/killchain.py
- Doc: Unified kill-chain — single source of truth consumed by all surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `KillChainConfig` (class, line 99) `class KillChainConfig`
  - `PhaseStatus` (class, line 197) `class PhaseStatus`
  - `KillChain` (class, line 206) `class KillChain`
  - `get_killchain` (function, line 566) `def get_killchain()`
  - `technique_for_phase` (function, line 571) `def technique_for_phase(phase)`
  - `technique_for_vulnclass` (function, line 576) `def technique_for_vulnclass(vulnclass)`
  - `world_model_path` (method, line 177) `def world_model_path(self)`
  - `phase_index` (method, line 181) `def phase_index(self, phase)`
  - `is_valid_phase` (method, line 188) `def is_valid_phase(self, phase)`
  - `config` (method, line 215) `def config()`
  - `phases` (method, line 220) `def phases()`
  - `phase_labels` (method, line 225) `def phase_labels()`
  - `phase_colors` (method, line 230) `def phase_colors()`
  - `phase_rich_colors` (method, line 235) `def phase_rich_colors()`
  - `engagement_phase_to_cli` (method, line 240) `def engagement_phase_to_cli(engagement_value)`
  - `cli_phase_to_host_state` (method, line 252) `def cli_phase_to_host_state(phase)`
  - `current_phase` (method, line 265) `def current_phase(world_model_path)`
  - `advance_phase` (method, line 312) `def advance_phase(new_phase, world_model_path, host, extras)`
  - `get_progress` (method, line 416) `def get_progress(world_model_path)`
  - `compact_progress` (method, line 465) `def compact_progress(current_phase, phases_entered)`
  - `phases_for_display` (method, line 485) `def phases_for_display()`
  - `phase_index` (method, line 496) `def phase_index(phase)`
  - `snapshot` (method, line 501) `def snapshot(world_model_path)`
  - `technique_for_phase` (method, line 541) `def technique_for_phase(phase)`
  - `technique_for_vulnclass` (method, line 553) `def technique_for_vulnclass(vulnclass)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/ai.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/dashboard_tui.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazy_orchestrator.py), [`cli/lazynmap_post.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/lazynmap_post.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/ops_commands.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/tips_engine.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py), [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/beacons/service.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/orchestrator.py), [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/panels/killchain_panel.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py), [`modules/kill_chain_viz.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kill_chain_viz.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_cli_bridge.py), [`modules/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazybox.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyown_bridge.py), [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/finding_service.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/opsec_scorer.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/core_smoke.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/constants.py), [`skills/mcp_tools/campaign_sitrep.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/campaign_sitrep.py), [`skills/mcp_tools/session_init.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/session_init.py), [`tests/test_beacon_first_checkin.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_beacon_first_checkin.py), [`tests/test_killchain_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_killchain_snapshot.py), [`tests/test_killchain_unified_v2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_killchain_unified_v2.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_handoff.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_loop.py)


Next: [KB_modules_p10.md](Agent-KB_modules_p10)
