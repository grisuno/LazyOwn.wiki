# Subsystem: commands (page 5 of 5)
Previous: [KB_commands_p4.md](Agent-KB_commands_p4)

## cli/commands/security.py
- Doc: OPSEC and security commands — risk scoring, credential sealing, rotation.
- Layer: utility
- Language: py
- Symbols:
  - `SecurityCommandSet` (class, line 21) `class SecurityCommandSet(LazyOwnCommandSet)`
  - `do_opsec` (method, line 27) `def do_opsec(self, line)`
  - `do_seal_credentials` (method, line 107) `def do_seal_credentials(self, _line)`
  - `do_rotate_aes` (method, line 128) `def do_rotate_aes(self, _line)`
  - `do_unseal_credentials` (method, line 151) `def do_unseal_credentials(self, _line)`
  - `do_crack_hashes` (method, line 171) `def do_crack_hashes(self, line)`
  - `complete_opsec` (method, line 268) `def complete_opsec(self, text, line, begidx, endidx)`
  - `complete_crack_hashes` (method, line 277) `def complete_crack_hashes(self, text, line, begidx, endidx)`
  - `do_crack_facts` (method, line 282) `def do_crack_facts(self, line)`
  - `complete_crack_facts` (method, line 336) `def complete_crack_facts(self, text, line, begidx, endidx)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py), [`modules/crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/crack_consumer.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/hash_cracker.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/opsec_scorer.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_facts.py)

## cli/commands/session_ops.py
- Doc: Session and campaign operations extracted from the miscellaneous cluster.
- Layer: utility
- Language: py
- Symbols:
  - `_strip_shell_quotes` (function, line 72) `def _strip_shell_quotes(value)`
  - `SessionOpsCommandSet` (class, line 86) `class SessionOpsCommandSet(LazyOwnCommandSet)`
  - `do_note` (method, line 93) `def do_note(self, line)`
  - `do_l00t` (method, line 118) `def do_l00t(self, line)`
  - `do_loot` (method, line 167) `def do_loot(self, line)`
  - `do_pivot` (method, line 175) `def do_pivot(self, line)`
  - `do_tasks` (method, line 200) `def do_tasks(self, line)`
  - `do_scans` (method, line 233) `def do_scans(self, line)`
  - `do_sitrep` (method, line 250) `def do_sitrep(self, line)`
  - `do_assign` (method, line 267) `def do_assign(self, line)`
  - `do_tenant` (method, line 332) `def do_tenant(self, line)`
  - `do_scope` (method, line 405) `def do_scope(self, line)`
  - `do_show` (method, line 471) `def do_show(self, line)`
  - `do_list` (method, line 547) `def do_list(self, line)`
  - `do_run` (method, line 576) `def do_run(self, line)`
  - `do_payload` (method, line 615) `def do_payload(self, line)`
  - `do_next` (method, line 666) `def do_next(self, line)`
  - `do_frontier` (method, line 710) `def do_frontier(self, line)`
  - `do_traces` (method, line 754) `def do_traces(self, line)`
  - `do_chainmode` (method, line 835) `def do_chainmode(self, line)`
  - `do_engage` (method, line 886) `def do_engage(self, line)`
  - `do_pipeline` (method, line 1013) `def do_pipeline(self, line)`
  - `do_lazyscript` (method, line 1104) `def do_lazyscript(self, line)`
  - `do_hunt` (method, line 1136) `def do_hunt(self, line)`
  - `do_resume` (method, line 1227) `def do_resume(self, line)`
  - `do_getseclist` (method, line 1249) `def do_getseclist(self, line)`
  - `do_download_resources` (method, line 1287) `def do_download_resources(self, line)`
  - `do_collab_join` (method, line 1320) `def do_collab_join(self, line)`
  - `do_kick` (method, line 1351) `def do_kick(self, line)`
  - `do_qa` (method, line 1400) `def do_qa(self, line)`
  - `do_clock` (method, line 1462) `def do_clock(self, line)`
  - `do_gencert` (method, line 1510) `def do_gencert(self, line)`
  - `do_load_session` (method, line 1522) `def do_load_session(self, line)`
  - `do_clone_site` (method, line 1572) `def do_clone_site(self, line)`
  - `do_msfshellcoder` (method, line 1620) `def do_msfshellcoder(self, line)`
  - `do_event_log` (method, line 1747) `def do_event_log(self, line)`
  - `do_state_snapshot` (method, line 1777) `def do_state_snapshot(self, line)`
  - `do_route` (method, line 1816) `def do_route(self, line)`
  - `_flag_value` (function, line 950) `def _flag_value(flag_name)`
  - `_flag_value` (function, line 1062) `def _flag_value(flag_name)`
- Depends on: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/aliases.py), [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/autosuggest.py), [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/chain_mode.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/config_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/config_history.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/ops_commands.py), [`cli/session_resumer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/session_resumer.py), [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/show.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py), [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/enrich.py), [`modules/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_bus.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py), [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/module_registry.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/payload_factory.py), [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/pipeline_engine.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/state_manager.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_bridge.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)
- Imported by: [`tests/test_auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_auto_crypto.py), [`tests/test_cli_assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_assign.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py), [`tests/test_session_ops_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_ops_command_set.py)

## cli/commands/shellsys.py
- Doc: Local shell and system extracted from the miscellaneous cluster.
- Layer: utility
- Language: py
- Symbols:
  - `_print_cleanup_plan` (function, line 28) `def _print_cleanup_plan(plan, include_sensitive)`
  - `_print_groups` (function, line 62) `def _print_groups(groups, list_entries)`
  - `_count` (function, line 75) `def _count(groups)`
  - `ShellSysCommandSet` (class, line 80) `class ShellSysCommandSet(LazyOwnCommandSet)`
  - `do_sh` (method, line 87) `def do_sh(self, line)`
  - `do_sys` (method, line 119) `def do_sys(self, line)`
  - `do_pwd` (method, line 167) `def do_pwd(self, line)`
  - `do_nano` (method, line 203) `def do_nano(self, line)`
  - `do_cron` (method, line 227) `def do_cron(self, line)`
  - `do_clean` (method, line 273) `def do_clean(self, line)`
  - `do_fixperm` (method, line 349) `def do_fixperm(self, line)`
  - `do_fixel` (method, line 382) `def do_fixel(self, line)`
  - `do_pop` (method, line 415) `def do_pop(self, line)`
  - `do_tab` (method, line 452) `def do_tab(self, line)`
  - `lazyrun_command` (function, line 262) `def lazyrun_command()`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`tests/test_session_reclaim.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_reclaim.py), [`tests/test_shellsys_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shellsys_command_set.py)

## cli/commands/sidequest.py
- Doc: Side-question CommandSet: read-only review of loop decision checkpoints.
- Layer: utility
- Language: py
- Symbols:
  - `SidequestCommandSet` (class, line 18) `class SidequestCommandSet(LazyOwnCommandSet)`
  - `do_sidequest` (method, line 25) `def do_sidequest(self, statement)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/sleep_obfuscation.py
- Doc: Sleep obfuscation CommandSet — beacon memory evasion technique management.
- Layer: utility
- Language: py
- Symbols:
  - `SleepObfuscationCommandSet` (class, line 16) `class SleepObfuscationCommandSet(LazyOwnCommandSet)`
  - `do_sleep_list` (method, line 23) `def do_sleep_list(self, line)`
  - `do_sleep_info` (method, line 50) `def do_sleep_info(self, line)`
  - `do_sleep_configure` (method, line 82) `def do_sleep_configure(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sleep_obfuscation.py)

## cli/commands/socks_proxy.py
- Doc: SOCKS proxy CommandSet — beacon tunneling configuration.
- Layer: utility
- Language: py
- Symbols:
  - `SocksProxyCommandSet` (class, line 18) `class SocksProxyCommandSet(LazyOwnCommandSet)`
  - `do_socks_config` (method, line 25) `def do_socks_config(self, line)`
  - `do_socks_sessions` (method, line 75) `def do_socks_sessions(self, line)`
  - `do_socks_export` (method, line 94) `def do_socks_export(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/socks_proxy.py)

## cli/commands/supply_chain.py
- Doc: Supply Chain Attack command set.
- Layer: utility
- Language: py
- Symbols:
  - `SupplyChainCommandSet` (class, line 88) `class SupplyChainCommandSet(LazyOwnCommandSet)`
  - `_parse_requirements` (function, line 282) `def _parse_requirements(filepath)`
  - `_parse_package_json` (function, line 307) `def _parse_package_json(filepath)`
  - `_parse_gemfile` (function, line 328) `def _parse_gemfile(filepath)`
  - `_parse_cargo_toml` (function, line 348) `def _parse_cargo_toml(filepath)`
  - `_parse_go_mod` (function, line 377) `def _parse_go_mod(filepath)`
  - `_parse_pom_xml` (function, line 397) `def _parse_pom_xml(filepath)`
  - `_pypi_exists` (function, line 425) `def _pypi_exists(package_name)`
  - `is_internal_name` (function, line 450) `def is_internal_name(name)`
  - `_extract_flag` (function, line 475) `def _extract_flag(args, flag)`
  - `do_depconfuse` (method, line 95) `def do_depconfuse(self, line)`
  - `do_package_squat` (method, line 140) `def do_package_squat(self, line)`
  - `do_depscan` (method, line 216) `def do_depscan(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)

## cli/commands/surface.py
- Doc: Attack-surface operations: confirmed discovery scans, estorides fusion.
- Layer: utility
- Language: py
- Symbols:
  - `SurfaceCommandSet` (class, line 36) `class SurfaceCommandSet(LazyOwnCommandSet)`
  - `do_scandiscovery` (method, line 43) `def do_scandiscovery(self, line)`
  - `do_estorides_intel` (method, line 86) `def do_estorides_intel(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/attack_surface3d.py), [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/estorides_fusion.py), [`modules/surface_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/surface_ops.py)

## cli/commands/ux.py
- Doc: Usability commands: hud, undo, config_diff, cheat, suggest.
- Layer: utility
- Language: py
- Symbols:
  - `UxCommandSet` (class, line 39) `class UxCommandSet(LazyOwnCommandSet)`
  - `do_hud` (method, line 46) `def do_hud(self, line)`
  - `do_undo` (method, line 85) `def do_undo(self, line)`
  - `do_config_diff` (method, line 115) `def do_config_diff(self, line)`
  - `do_cheat` (method, line 140) `def do_cheat(self, line)`
  - `do_toast` (method, line 167) `def do_toast(self, line)`
  - `do_suggest` (method, line 261) `def do_suggest(self, line)`
  - `_candidate_commands` (method, line 281) `def _candidate_commands(self)`
  - `_find_cheat_section` (method, line 298) `def _find_cheat_section(query)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/config_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/config_history.py), [`cli/fuzzy_match.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/fuzzy_match.py), [`cli/output_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/output_mode.py), [`cli/session_hud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/session_hud.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/toast_bus.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)

## cli/commands/verb_admin.py
- Doc: Operator administration of the autonomous-loop verb catalog.
- Layer: utility
- Language: py
- Symbols:
  - `VerbAdminConfig` (class, line 23) `class VerbAdminConfig`
  - `_row_text` (function, line 35) `def _row_text(entry)`
  - `VerbCommandSet` (class, line 45) `class VerbCommandSet(LazyOwnCommandSet)`
  - `do_verb` (method, line 52) `def do_verb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_catalog.py)

## cli/commands/voidbox_gym.py
- Doc: VoidBox gym CLI command set — Windows-sandbox behavioural triage.
- Layer: utility
- Language: py
- Symbols:
  - `VoidBoxGymCommandSet` (class, line 17) `class VoidBoxGymCommandSet(LazyOwnCommandSet)`
  - `do_voidbox` (method, line 24) `def do_voidbox(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/voidbox_gym.py)

## cli/commands/winbox_gym.py
- Doc: WinBox lab CommandSet — VM lifecycle, guest execution and gym matrix.
- Layer: utility
- Language: py
- Symbols:
  - `WinboxCommandSet` (class, line 44) `class WinboxCommandSet(LazyOwnCommandSet)`
  - `_extract_flag` (function, line 523) `def _extract_flag(args, flag)`
  - `_extract_bool` (function, line 546) `def _extract_bool(args, flag)`
  - `do_winbox` (method, line 51) `def do_winbox(self, line)`
  - `_overview` (method, line 121) `def _overview(self)`
  - `_bootstrap` (method, line 127) `def _bootstrap(self)`
  - `_status` (method, line 151) `def _status(self)`
  - `_lifecycle` (method, line 178) `def _lifecycle(self, action, rest)`
  - `_lab_ready` (method, line 200) `def _lab_ready(self, rest)`
  - `_exec` (method, line 234) `def _exec(self, rest)`
  - `_interactive_passthrough` (method, line 268) `def _interactive_passthrough(self, action, rest)`
  - `_tools` (method, line 281) `def _tools(self, rest)`
  - `_upload` (method, line 292) `def _upload(self, rest)`
  - `_eventlogs` (method, line 302) `def _eventlogs(self, rest)`
  - `_net` (method, line 317) `def _net(self, rest)`
  - `_defense` (method, line 333) `def _defense(self, tool, rest)`
  - `_snapshot` (method, line 349) `def _snapshot(self, rest)`
  - `_resolve` (method, line 371) `def _resolve(self, rest)`
  - `_gym` (method, line 390) `def _gym(self, rest)`
  - `_gym_matrix` (method, line 427) `def _gym_matrix(self, action, rest)`
  - `_confirmed` (method, line 510) `def _confirmed(self, rest)`
  - `_lab_notify` (function, line 215) `def _lab_notify(message)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/apt_distil/sources.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/sources.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py)

