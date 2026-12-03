# Subsystem: modules (page 10 of 20)
Previous: [KB_modules_p9.md](Agent-KB_modules_p9)

## modules/lazy_fallback.py
- Doc: Adaptive fallback alternatives for failed chain techniques.
- Layer: utility
- Language: py
- Symbols:
  - `Alternative` (class, line 29) `class Alternative`
  - `TechniqueFallback` (class, line 47) `class TechniqueFallback`
  - `_service_satisfied` (function, line 172) `def _service_satisfied(required, services)`
  - `AdaptiveFallbackArbiter` (class, line 185) `class AdaptiveFallbackArbiter`
  - `catalogue_ids` (function, line 256) `def catalogue_ids()`
  - `matches` (method, line 61) `def matches(self, command)`
  - `__init__` (method, line 193) `def __init__(self, graph)`
  - `suggest` (method, line 203) `def suggest(self, command, verdict, services, has_credentials, catalogue)`
  - `_bind_family` (method, line 246) `def _bind_family(self, command)`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/failure_verdict.py)
- Imported by: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/apt_chain_support.py), [`cli/commands/lazy_adaptive.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_adaptive.py), [`tests/test_lazy_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_fallback.py)

## modules/lazy_feedmatch.py
- Doc: Exploit feed matching for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `FeedEntry` (class, line 84) `class FeedEntry`
  - `Sighting` (class, line 109) `class Sighting`
  - `ExploitSighting` (class, line 134) `class ExploitSighting`
  - `load_feed` (function, line 162) `def load_feed(path)`
  - `_map_kev_row` (function, line 198) `def _map_kev_row(item)`
  - `parse_feed` (function, line 221) `def parse_feed(entries)`
  - `is_os_sighting` (function, line 265) `def is_os_sighting(name)`
  - `entry_matches_product` (function, line 279) `def entry_matches_product(entry, product)`
  - `version_in_ranges` (function, line 297) `def version_in_ranges(version, ranges)`
  - `_fixed_key` (function, line 333) `def _fixed_key(rng)`
  - `feed_tier` (function, line 342) `def feed_tier(entry)`
  - `bind_sighting` (function, line 354) `def bind_sighting(sighting, entries)`
  - `unversioned_leads` (function, line 407) `def unversioned_leads(sightings)`
  - `live_bindings` (function, line 430) `def live_bindings(sighting, allow_network)`
  - `_references` (function, line 485) `def _references(raw)`
  - `_cvss` (function, line 491) `def _cvss(value)`
  - `_float` (function, line 499) `def _float(value)`
  - `feed_fingerprint` (function, line 507) `def feed_fingerprint(entries)`
- Depends on: [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cve_feed.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_heat.py)
- Imported by: [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_exposure.py), [`modules/lazy_inventory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_inventory.py), [`modules/lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_sentinel.py), [`tests/test_lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_exposure.py), [`tests/test_lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_feedmatch.py), [`tests/test_lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_sentinel.py)

## modules/lazy_finalizer.py
- Doc: Evidence-gated finalization for the autonomous loop and apt_chain.
- Layer: utility
- Language: py
- Symbols:
  - `FinalizerDecision` (class, line 35) `class FinalizerDecision`
  - `decide` (function, line 72) `def decide(status, candidate_verdict, facts, findings, confirmed, tested, pending_approvals, pending_plan_steps)`
  - `to_dict` (method, line 58) `def to_dict(self)`
- Imported by: [`tests/test_chain_finalizer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_chain_finalizer.py)

## modules/lazy_findings.py
- Doc: Engagement findings ledger: state machine plus reproducible evidence.
- Layer: utility
- Language: py
- Symbols:
  - `FindingValidationError` (class, line 60) `class FindingValidationError(ValueError)`
  - `LedgerLimits` (class, line 65) `class LedgerLimits`
  - `engagement_id_valid` (function, line 91) `def engagement_id_valid(value)`
  - `technique_id_valid` (function, line 103) `def technique_id_valid(value)`
  - `severity_tier` (function, line 116) `def severity_tier(severity)`
  - `level_for_state_uplift` (function, line 138) `def level_for_state_uplift(level, state)`
  - `evidence_reject_reason` (function, line 156) `def evidence_reject_reason(state, evidence, min_output)`
  - `state_counts` (function, line 191) `def state_counts(rows)`
  - `metadata_level` (function, line 217) `def metadata_level(payload)`
  - `row_from_event` (function, line 230) `def row_from_event(payload, limits)`
  - `evidence_supported` (function, line 281) `def evidence_supported(evidence, min_output)`
  - `_row_from_verdict` (function, line 294) `def _row_from_verdict(payload, verdict, bounds)`
  - `_base_row` (function, line 344) `def _base_row(payload, bounds)`
  - `discard_row` (function, line 382) `def discard_row(reason, command, output, technique_id, engagement_id, target)`
  - `normalize_finding` (function, line 429) `def normalize_finding(row, limits)`
  - `build_handoff` (function, line 481) `def build_handoff(rows, status, rounds)`
  - `_now_iso` (function, line 534) `def _now_iso()`
  - `FindingsLedger` (class, line 539) `class FindingsLedger`
  - `clamped` (method, line 81) `def clamped(self)`
  - `__init__` (method, line 542) `def __init__(self, engagement_id, base_dir, limits, scrub)`
  - `file_path` (method, line 569) `def file_path(self)`
  - `normalize` (method, line 573) `def normalize(self, row)`
  - `append` (method, line 606) `def append(self, row)`
  - `read` (method, line 636) `def read(self, cursor, limit)`
  - `rows` (method, line 660) `def rows(self)`
  - `history` (method, line 684) `def history(self, finding_ref)`
  - `latest_state` (method, line 696) `def latest_state(self, finding_ref)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py)
- Imported by: [`tests/test_findings_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_findings_gate.py), [`tests/test_lazy_findings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_findings.py)

## modules/lazy_handoff.py
- Doc: Foothold-to-beacon handoff for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `handoff_enabled` (function, line 66) `def handoff_enabled(payload)`
  - `_marker_path` (function, line 90) `def _marker_path(target, sessions_dir)`
  - `_resolve_task_id` (function, line 104) `def _resolve_task_id(task_id)`
  - `_beacon_is_live` (function, line 142) `def _beacon_is_live(target, sessions_dir)`
  - `_marker_age_seconds` (function, line 181) `def _marker_age_seconds(marker, state)`
  - `already_handed_off` (function, line 208) `def already_handed_off(target, sessions_dir)`
  - `_append_run_separator` (function, line 251) `def _append_run_separator(log_path, host, source, task_id)`
  - `_log_skip_reason` (function, line 272) `def _log_skip_reason(host, sessions_dir, log)`
  - `maybe_beacon_handoff` (function, line 305) `def maybe_beacon_handoff(target, source, log, sessions_dir, wait_s, rounds, task_id)`
  - `_ensure_c2_for_handoff` (function, line 401) `def _ensure_c2_for_handoff(payload, log)`
  - `_php2shell_session_for` (function, line 430) `def _php2shell_session_for(target, payload)`
  - `_webshell_session_for` (function, line 445) `def _webshell_session_for(target, payload)`
  - `_handoff_worker` (function, line 460) `def _handoff_worker(target, source, log, sessions_dir, wait_s, rounds, task_id)`
  - `_reachable_source_ip` (function, line 574) `def _reachable_source_ip(target)`
  - `_target_os_is_windows` (function, line 610) `def _target_os_is_windows(target, sessions_dir)`
  - `_handoff_credentials` (function, line 656) `def _handoff_credentials(payload)`
  - `_password_file` (function, line 684) `def _password_file(password)`
  - `_winrm_exec` (function, line 715) `def _winrm_exec(target, user, password, command, timeout)`
  - `_deploy_windows_beacon_winrm` (function, line 750) `def _deploy_windows_beacon_winrm(payload, tlog, sessions_dir, target)`
  - `_flag` (function, line 849) `def _flag(payload, key)`
  - `_run_chain_prep` (function, line 865) `def _run_chain_prep(host, sessions_dir, tlog)`
  - `_run_hyperloader_probe` (function, line 927) `def _run_hyperloader_probe(target, tlog)`
  - `_deploy_windows_beacon_winbox` (function, line 962) `def _deploy_windows_beacon_winbox(payload, tlog, sessions_dir, target)`
  - `_mark_status` (function, line 1053) `def _mark_status(target, sessions_dir, status, client_id)`
  - `_main` (function, line 1085) `def _main()`
  - `_seq` (function, line 132) `def _seq(record)`
  - `tlog` (function, line 481) `def tlog(line)`
  - `activity` (function, line 489) `def activity(kind, text)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_loop.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/php2shell_rce.py), [`modules/webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/webshell_session.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/beacon_dispatch.py), [`tests/test_php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_rce.py)

## modules/lazy_heat.py
- Doc: Heat tiers and version math for CVE correlation.
- Layer: utility
- Language: py
- Symbols:
  - `classify_heat` (function, line 114) `def classify_heat(kev, epss, exploit, cvss)`
  - `match_heat` (function, line 135) `def match_heat(tier, cvss, verdict, distro_status)`
  - `parse_version` (function, line 162) `def parse_version(value, strict)`
  - `compare_versions` (function, line 198) `def compare_versions(a, b)`
  - `version_in_range` (function, line 206) `def version_in_range(ver, rng)`
  - `cvss3_base_score` (function, line 248) `def cvss3_base_score(vector)`
  - `product_token` (function, line 290) `def product_token(value)`
  - `token_matches` (function, line 313) `def token_matches(haystack, needle)`
  - `parse_distro_revision` (function, line 347) `def parse_distro_revision(banner)`
  - `backport_status` (function, line 386) `def backport_status(banner, fixed_revision)`
  - `heat_of_severity` (function, line 414) `def heat_of_severity(severity)`
  - `heat_rank` (function, line 433) `def heat_rank(tier)`
  - `host_heat` (function, line 445) `def host_heat(tier_values, severity_levels, unscanned)`
  - `hottest` (function, line 466) `def hottest(tier_values)`
  - `label_for` (function, line 480) `def label_for(status, fixed_revision)`
- Imported by: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intel_fusion.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intelligence_engine.py), [`modules/lazy_checks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_checks.py), [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cve_feed.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_exposure.py), [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_feedmatch.py), [`modules/lazy_match_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_match_policy.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_triggers.py), [`modules/sinks/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/lazy_intel.py), [`tests/test_lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_feedmatch.py)

## modules/lazy_hebb.py
- Doc: LazyHebb — zero-inference synaptic memory for the loop and the hive.
- Layer: utility
- Language: py
- Symbols:
  - `default_db_path` (function, line 109) `def default_db_path()`
  - `parse_sem_tags` (function, line 114) `def parse_sem_tags(content)`
  - `auto_seed_tags` (function, line 131) `def auto_seed_tags(content)`
  - `_fts_query` (function, line 157) `def _fts_query(intent)`
  - `LazyHebb` (class, line 165) `class LazyHebb`
  - `shared_hebb` (function, line 600) `def shared_hebb()`
  - `remember_outcome` (function, line 609) `def remember_outcome(event)`
  - `last_recall` (function, line 637) `def last_recall()`
  - `hebb_prompt_context` (function, line 647) `def hebb_prompt_context(intent, top_k)`
  - `hebb_stats_payload` (function, line 684) `def hebb_stats_payload()`
  - `__init__` (method, line 172) `def __init__(self, db_path)`
  - `_conn` (method, line 177) `def _conn(self)`
  - `store` (method, line 190) `def store(self, content, agent_id, phase, sem_tags, private, auto_seed)`
  - `spark` (method, line 252) `def spark(self, intent, top_k, include_private)`
  - `_spark_full` (method, line 271) `def _spark_full(self, intent, top_k, include_private)`
  - `_recall_rows` (method, line 291) `def _recall_rows(self, query, include_private)`
  - `_spread` (method, line 317) `def _spread(self, seeds, top_k)`
  - `_load_row` (method, line 353) `def _load_row(self, memory_id)`
  - `_strengthen` (method, line 369) `def _strengthen(self, winner_ids)`
  - `_prune_edges_if_needed` (method, line 386) `def _prune_edges_if_needed(self, conn)`
  - `bridge` (method, line 400) `def bridge(self, topic_a, topic_b, max_hops)`
  - `_adjacency` (method, line 472) `def _adjacency(self)`
  - `stats` (method, line 484) `def stats(self)`
  - `forget` (method, line 495) `def forget(self, older_than_hours, topic, include_private)`
  - `export_markdown` (method, line 526) `def export_markdown(self, path)`
  - `import_markdown` (method, line 555) `def import_markdown(self, path)`
  - `_prune_if_needed` (method, line 581) `def _prune_if_needed(self)`
- Depends on: [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/loop_state.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py)

## modules/lazy_hostscore.py
- Doc: Host heat score: deterministic 0-100 priority for every known host.
- Layer: utility
- Language: py
- Symbols:
  - `score_host` (function, line 34) `def score_host(inputs)`
  - `rescore` (function, line 96) `def rescore(sessions_dir, allow_network, now)`
  - `_persist` (function, line 182) `def _persist(table, sessions_dir, now)`
  - `load_scores` (function, line 193) `def load_scores(sessions_dir)`
  - `_add` (function, line 49) `def _add(label, points)`
- Depends on: [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cve_feed.py), [`modules/lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_world_diff.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_hostscore.py)

## modules/lazy_installer.py
- Doc: Capability installer for the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `installer_enabled` (function, line 41) `def installer_enabled()`
  - `set_installer_enabled` (function, line 58) `def set_installer_enabled(enabled)`
  - `install_command_for` (function, line 70) `def install_command_for(tool)`
  - `intent_for` (function, line 75) `def intent_for(tool)`
  - `tool_from_intent` (function, line 80) `def tool_from_intent(text)`
  - `steps_for_install` (function, line 88) `def steps_for_install(text)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazyops.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py)

## modules/lazy_intel.py
- Doc: Intel feed from the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_now` (function, line 30) `def _now()`
  - `_log_path` (function, line 35) `def _log_path()`
  - `_mask` (function, line 41) `def _mask(text)`
  - `_append` (function, line 79) `def _append(record)`
  - `infer_source` (function, line 88) `def infer_source(command, intent_text)`
  - `describe_command` (function, line 114) `def describe_command(command)`
  - `record_routing_decision` (function, line 129) `def record_routing_decision(task_id, intent_id, command, intent_text, target, stack)`
  - `record_routing_outcome` (function, line 169) `def record_routing_outcome(task_id, intent_id, command, state, facts, findings, stack)`
  - `read_decisions` (function, line 211) `def read_decisions(task_id, limit)`
  - `mask_configured` (function, line 237) `def mask_configured(text)`
  - `stack_signature` (function, line 272) `def stack_signature(assets)`
  - `_is_ip_literal` (function, line 292) `def _is_ip_literal(value)`
  - `fuse_routing_decisions` (function, line 303) `def fuse_routing_decisions(task_id)`
  - `export_spans` (function, line 342) `def export_spans(task_id, out)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/text.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cli_bridge.py), [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mediation/__init__.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_orchestrator_feedback.py), [`modules/mediation/intel_mediator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mediation/intel_mediator.py), [`tests/test_loop_supervision.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_supervision.py), [`tests/test_mediation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mediation.py)

## modules/lazy_inventory.py
- Doc: Host-reported inventory for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `inventory_blob` (function, line 54) `def inventory_blob(platform)`
  - `parse_blob_output` (function, line 66) `def parse_blob_output(text, platform)`
  - `_LINUX_LINE` (function, line 92) `def _LINUX_LINE(line)`
  - `_WINDOWS_LINE` (function, line 109) `def _WINDOWS_LINE(line)`
  - `_clean_entry` (function, line 119) `def _clean_entry(product, version, os_hint)`
  - `to_sightings` (function, line 138) `def to_sightings(entries, host)`
  - `os_platform_of` (function, line 162) `def os_platform_of(entries)`
- Depends on: [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_feedmatch.py)

## modules/lazy_ledger.py
- Doc: Freshness ledger: TTL windows per verb and target for the loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `window_for` (function, line 32) `def window_for(verb)`
  - `ledger_key` (function, line 53) `def ledger_key(verb, target)`
  - `key_from_command` (function, line 58) `def key_from_command(command, target)`
  - `_addon_run_pair` (function, line 89) `def _addon_run_pair(rest)`
  - `_path` (function, line 114) `def _path(sessions_dir)`
  - `_load` (function, line 125) `def _load(sessions_dir)`
  - `json_load` (function, line 137) `def json_load(path)`
  - `fresh` (function, line 144) `def fresh(verb, target, now, sessions_dir)`
  - `record` (function, line 168) `def record(verb, target, ok, now, sessions_dir)`
  - `stale_first` (function, line 197) `def stale_first(catalog, now, sessions_dir)`
  - `_sort_key` (function, line 215) `def _sort_key(pair)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`tests/test_lazy_ledger.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_ledger.py)


Next: [KB_modules_p11.md](Agent-KB_modules_p11)
