# Subsystem: commands (page 3 of 5)
Previous: [KB_commands_p2.md](Agent-KB_commands_p2)

## cli/commands/exposure_sentinel.py
- Doc: Internal sentinel command set: provision, dispatch, ingest, checks.
- Layer: utility
- Language: py
- Symbols:
  - `SentinelCommandSet` (class, line 14) `class SentinelCommandSet(LazyOwnCommandSet)`
  - `_latest_sightings_path` (function, line 192) `def _latest_sightings_path()`
  - `do_lazysentinel` (method, line 21) `def do_lazysentinel(self, line)`
  - `_provision` (method, line 53) `def _provision(self, rest)`
  - `_dispatch` (method, line 69) `def _dispatch(self, rest)`
  - `_ingest` (method, line 91) `def _ingest(self, rest)`
  - `_checks` (method, line 131) `def _checks(self, rest)`
  - `_print_brief` (method, line 155) `def _print_brief(self, report)`
  - `_autofire_hook` (method, line 166) `def _autofire_hook(self, reports)`
  - `_provision_record` (method, line 180) `def _provision_record(self, record_id)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/exposure_timeline.py
- Doc: Engagement timeline command set: snapshots, diffs and zombies.
- Layer: utility
- Language: py
- Symbols:
  - `TimelineCommandSet` (class, line 24) `class TimelineCommandSet(LazyOwnCommandSet)`
  - `do_lazytimeline` (method, line 31) `def do_lazytimeline(self, line)`
  - `_record` (method, line 64) `def _record(self, engine, args, json_out)`
  - `_show` (method, line 87) `def _show(self, engine, args, json_out)`
  - `_diff` (method, line 100) `def _diff(self, engine, args, json_out)`
  - `_zombie` (method, line 127) `def _zombie(self, engine, json_out, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/feeds.py
- Doc: LazyFeeds shell commands: the ``lazyfeed`` operator surface.
- Layer: utility
- Language: py
- Symbols:
  - `FeedsCommandSet` (class, line 12) `class FeedsCommandSet(LazyOwnCommandSet)`
  - `do_lazyfeed` (method, line 22) `def do_lazyfeed(self, line)`
  - `_list` (method, line 65) `def _list(self, args)`
  - `_show` (method, line 79) `def _show(self, args)`
  - `_sync` (method, line 92) `def _sync(self, args)`
  - `_stock` (method, line 112) `def _stock(self, args)`
  - `_stage` (method, line 128) `def _stage(self, args)`
  - `_intel` (method, line 147) `def _intel(self, args)`
  - `_explain` (method, line 160) `def _explain(self, args)`
  - `_technique` (method, line 169) `def _technique(self, args)`
  - `_lab` (method, line 178) `def _lab(self, args)`
  - `_versions` (method, line 194) `def _versions(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py)

## cli/commands/golden_paths.py
- Doc: Golden-path solver commands.
- Layer: utility
- Language: py
- Symbols:
  - `GoldenPathsCommandSet` (class, line 35) `class GoldenPathsCommandSet(LazyOwnCommandSet)`
  - `do_golden_paths` (method, line 42) `def do_golden_paths(self, line)`
  - `_build` (method, line 65) `def _build(self, top_k)`
  - `_show` (method, line 86) `def _show(self)`
  - `_push` (method, line 100) `def _push(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/gym_matrix.py
- Doc: Metasploitable 2 gym matrix commands.
- Layer: utility
- Language: py
- Symbols:
  - `_extract_flag` (function, line 35) `def _extract_flag(args, flag)`
  - `_extract_bool` (function, line 56) `def _extract_bool(args, flag)`
  - `GymMetasploitableCommandSet` (class, line 73) `class GymMetasploitableCommandSet(LazyOwnCommandSet)`
  - `do_gym_metasploitable` (method, line 80) `def do_gym_metasploitable(self, line)`
  - `_plan` (method, line 112) `def _plan(self, top_k, only)`
  - `_run` (method, line 136) `def _run(self, top_k, only, dry_run)`
  - `_report` (method, line 165) `def _report(self)`
  - `_verify` (method, line 181) `def _verify(self, rest)`
  - `_target` (method, line 200) `def _target(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/help_ui.py
- Doc: Help, tutorial and phase guidance extracted from the miscellaneous cluster.
- Layer: presentation
- Language: py
- Symbols:
  - `HelpUiCommandSet` (class, line 29) `class HelpUiCommandSet(LazyOwnCommandSet)`
  - `do_wizard` (method, line 36) `def do_wizard(self, line)`
  - `do_tutorial` (method, line 151) `def do_tutorial(self, line)`
  - `do_help_phase` (method, line 175) `def do_help_phase(self, line)`
  - `do_help_status` (method, line 208) `def do_help_status(self, line)`
  - `do_ctx_help` (method, line 221) `def do_ctx_help(self, line)`
  - `do_ctx` (method, line 242) `def do_ctx(self, line)`
  - `do_command_explorer` (method, line 254) `def do_command_explorer(self, line)`
  - `do_config_status` (method, line 287) `def do_config_status(self, line)`
  - `do_tui_theme` (method, line 308) `def do_tui_theme(self, line)`
  - `do_doctor` (method, line 334) `def do_doctor(self, line)`
  - `do_karma` (method, line 369) `def do_karma(self, line)`
  - `do_tgrep` (method, line 404) `def do_tgrep(self, line)`
  - `do_phase` (method, line 421) `def do_phase(self, line)`
  - `do_killchain` (method, line 455) `def do_killchain(self, line)`
  - `_save` (function, line 67) `def _save(key, value)`
- Depends on: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/aliases.py), [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_explorer.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/config_status.py), [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/contextual_help.py), [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/doctor.py), [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/engagement_hooks.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/ops_commands.py), [`cli/tui_theme.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tui_theme.py), [`cli/tutorial.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tutorial.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard.py), [`cli/wizard_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/wizard_scope.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py)

## cli/commands/infra.py
- Doc: Disposable infrastructure commands -- redirectors, C2, cloud IaC.
- Layer: utility
- Language: py
- Symbols:
  - `_run_capture` (function, line 52) `def _run_capture(argv, timeout)`
  - `_binary_present` (function, line 65) `def _binary_present(name)`
  - `_parse_tunnel_urls` (function, line 77) `def _parse_tunnel_urls(log_text)`
  - `InfraCommandSet` (class, line 93) `class InfraCommandSet(LazyOwnCommandSet)`
  - `_c2_port` (method, line 99) `def _c2_port(self)`
  - `_load_state` (method, line 110) `def _load_state(self)`
  - `_save_state` (method, line 123) `def _save_state(self, state)`
  - `do_infra` (method, line 136) `def do_infra(self, line)`
  - `_infra_redirector` (method, line 170) `def _infra_redirector(self, args)`
  - `_redirector_spawn` (method, line 202) `def _redirector_spawn(self, count, port)`
  - `_redirector_list` (method, line 262) `def _redirector_list(self)`
  - `_redirector_kill` (method, line 291) `def _redirector_kill(self, args)`
  - `_infra_deploy` (method, line 308) `def _infra_deploy(self, args)`
  - `_ask_provider` (method, line 326) `def _ask_provider(self)`
  - `_deploy_local` (method, line 344) `def _deploy_local(self)`
  - `_deploy_cloud` (method, line 364) `def _deploy_cloud(self, provider, region)`
  - `_infra_destroy` (method, line 411) `def _infra_destroy(self, args)`
  - `_infra_status` (method, line 447) `def _infra_status(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/confirm.py)
- Imported by: [`tests/test_bdd_infra_range_report.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bdd_infra_range_report.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_infra_disposable.py)

## cli/commands/lab.py
- Doc: Lab environment commands -- spin up vulnerable practice targets.
- Layer: utility
- Language: py
- Symbols:
  - `LabCommandSet` (class, line 27) `class LabCommandSet(LazyOwnCommandSet)`
  - `_docker_available` (method, line 33) `def _docker_available(self)`
  - `_running_containers` (method, line 37) `def _running_containers(self)`
  - `_running_range_containers` (method, line 41) `def _running_range_containers(self)`
  - `_container_name` (method, line 45) `def _container_name(self, scenario)`
  - `_container_ip` (method, line 49) `def _container_ip(self, container_name)`
  - `_lab_ensure_web` (method, line 53) `def _lab_ensure_web(self, scenario, container_name)`
  - `_print_lab_target` (method, line 57) `def _print_lab_target(self, scenario, container_name, ports)`
  - `_print_vm_target` (method, line 78) `def _print_vm_target(self, result)`
  - `_lab_compat` (method, line 102) `def _lab_compat(self, scenario)`
  - `_lab_migrate` (method, line 129) `def _lab_migrate(self, scenario, container_name)`
  - `do_lab` (method, line 144) `def do_lab(self, line)`
  - `_lab_list` (method, line 199) `def _lab_list(self)`
  - `_print_external_labs` (method, line 218) `def _print_external_labs(self)`
  - `_lab_start` (method, line 234) `def _lab_start(self, scenario)`
  - `_lab_stop` (method, line 293) `def _lab_stop(self, scenario)`
  - `_range_dispatch` (method, line 306) `def _range_dispatch(self, args)`
  - `_range_list` (method, line 338) `def _range_list(self)`
  - `_range_start` (method, line 347) `def _range_start(self, profile)`
  - `_range_container_state` (method, line 384) `def _range_container_state(self, container)`
  - `_range_wait_healthy` (method, line 409) `def _range_wait_healthy(self, compose, timeout)`
  - `_range_verify` (method, line 441) `def _range_verify(self, profile)`
  - `_tcp_reachable` (method, line 478) `def _tcp_reachable(host, port, timeout)`
  - `_range_container_ip` (method, line 495) `def _range_container_ip(self, container)`
  - `_range_stop` (method, line 506) `def _range_stop(self, profile)`
  - `_range_status` (method, line 519) `def _range_status(self)`
  - `_lab_container_state` (method, line 530) `def _lab_container_state(self, container_name)`
  - `_lab_status` (method, line 544) `def _lab_status(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_infra_disposable.py), [`tests/test_lab_target_visibility.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lab_target_visibility.py)

## cli/commands/lateral.py
- Doc: Lateral Movement command set.
- Layer: utility
- Language: py
- Symbols:
  - `LateralMovementCommandSet` (class, line 39) `class LateralMovementCommandSet(LazyOwnCommandSet)`
  - `LateralMigratedCommandSet` (class, line 155) `class LateralMigratedCommandSet(LazyOwnCommandSet)`
  - `do_socat` (method, line 46) `def do_socat(self, line)`
  - `do_chisel` (method, line 58) `def do_chisel(self, line)`
  - `do_set_proxychains` (method, line 74) `def do_set_proxychains(self, line)`
  - `do_ngrok` (method, line 92) `def do_ngrok(self, line)`
  - `do_ligolo` (method, line 99) `def do_ligolo(self, line)`
  - `do_nc` (method, line 111) `def do_nc(self, line)`
  - `do_wmiexec` (method, line 126) `def do_wmiexec(self, line)`
  - `do_ssh` (method, line 134) `def do_ssh(self, line)`
  - `do_vpn` (method, line 160) `def do_vpn(self, line)`
  - `do_id_rsa` (method, line 234) `def do_id_rsa(self, line)`
  - `do_sshd` (method, line 308) `def do_sshd(self, line)`
  - `do_wifipass` (method, line 335) `def do_wifipass(self, line)`
  - `do_bloodyAD` (method, line 365) `def do_bloodyAD(self, line)`
  - `do_getTGT` (method, line 459) `def do_getTGT(self, line)`
  - `do_tord` (method, line 507) `def do_tord(self, line)`
  - `do_shadowsocks` (method, line 542) `def do_shadowsocks(self, line)`
  - `do_rnc` (method, line 623) `def do_rnc(self, line)`
  - `do_gospherus` (method, line 685) `def do_gospherus(self, line)`
  - `do_mssqlcli` (method, line 755) `def do_mssqlcli(self, line)`
  - `do_penelope` (method, line 808) `def do_penelope(self, line)`
  - `do_stormbreaker` (method, line 925) `def do_stormbreaker(self, line)`
  - `do_regeorg` (method, line 971) `def do_regeorg(self, line)`
  - `do_targetedKerberoas` (method, line 1019) `def do_targetedKerberoas(self, line)`
  - `do_dcomexec` (method, line 1092) `def do_dcomexec(self, line)`
  - `do_upload_c2` (method, line 1163) `def do_upload_c2(self, line)`
  - `do_wmiexecpro` (method, line 1192) `def do_wmiexecpro(self, line)`
  - `do_lateral_mov_lin` (method, line 1409) `def do_lateral_mov_lin(self, line)`
  - `do_addcli` (method, line 1470) `def do_addcli(self, line)`
  - `do_dominion` (method, line 1485) `def do_dominion(self, line)`
  - `install_wmiexecpro` (function, line 1231) `def install_wmiexecpro()`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/categories.py), [`modules/domain_dominance.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/domain_dominance.py)

## cli/commands/lazy_adaptive.py
- Doc: LazyAdaptive policy inspector for the ``adaptive`` fallback contract.
- Layer: utility
- Language: py
- Symbols:
  - `LazyAdaptiveCommandSet` (class, line 18) `class LazyAdaptiveCommandSet(LazyOwnCommandSet)`
  - `do_lazy_adaptive` (method, line 24) `def do_lazy_adaptive(self, line)`
  - `_print_policy` (method, line 40) `def _print_policy(self)`
  - `_print_graph` (method, line 50) `def _print_graph(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/failure_verdict.py), [`modules/lazy_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_fallback.py)

## cli/commands/lazy_creds.py
- Doc: LazyCreds shell commands: default-credential knowledge base lookups.
- Layer: utility
- Language: py
- Symbols:
  - `LazyCredsCommandSet` (class, line 21) `class LazyCredsCommandSet(LazyOwnCommandSet)`
  - `do_lazycreds` (method, line 28) `def do_lazycreds(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazy_dorks.py
- Doc: LazyDorks shell command: render target dork playbooks into session artefacts.
- Layer: utility
- Language: py
- Symbols:
  - `_slug` (function, line 18) `def _slug(domain)`
  - `LazyDorksCommandSet` (class, line 30) `class LazyDorksCommandSet(LazyOwnCommandSet)`
  - `do_lazydork` (method, line 37) `def do_lazydork(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazy_hebb.py
- Doc: LazyHebb shell commands: zero-inference synaptic memory for agents.
- Layer: utility
- Language: py
- Symbols:
  - `LazyHebbCommandSet` (class, line 13) `class LazyHebbCommandSet(LazyOwnCommandSet)`
  - `do_lazyhebb` (method, line 20) `def do_lazyhebb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazy_oob.py
- Doc: LazyOob shell commands: local OOB canary for blind SSRF/RCE callbacks.
- Layer: utility
- Language: py
- Symbols:
  - `LazyOobCommandSet` (class, line 22) `class LazyOobCommandSet(LazyOwnCommandSet)`
  - `do_lazyoob` (method, line 29) `def do_lazyoob(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazy_passgen.py
- Doc: LazyPassGen shell command: target-aware weak password generation.
- Layer: utility
- Language: py
- Symbols:
  - `LazyPassGenCommandSet` (class, line 14) `class LazyPassGenCommandSet(LazyOwnCommandSet)`
  - `do_lazypassgen` (method, line 21) `def do_lazypassgen(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazy_poc.py
- Doc: LazyPoc shell commands: catalogued PoC scripts as reusable verbs.
- Layer: utility
- Language: py
- Symbols:
  - `LazyPocCommandSet` (class, line 18) `class LazyPocCommandSet(LazyOwnCommandSet)`
  - `do_lazy_poc` (method, line 24) `def do_lazy_poc(self, line)`
  - `_list` (method, line 66) `def _list(self, registry)`
  - `_info` (method, line 81) `def _info(self, registry, name)`
  - `_run` (method, line 102) `def _run(self, registry, name, target, overrides)`
  - `_log_run` (method, line 151) `def _log_run(self, verb, rendered, output, returncode)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/lazyloop.py
- Doc: Lazy queue and misc command set.
- Layer: utility
- Language: py
- Symbols:
  - `_engine` (function, line 22) `def _engine()`
  - `LazyQueueCommandSet` (class, line 29) `class LazyQueueCommandSet(LazyOwnCommandSet)`
  - `do_lazy_sync` (method, line 36) `def do_lazy_sync(self, line)`
  - `do_lazy_intents` (method, line 51) `def do_lazy_intents(self, line)`
  - `do_lazy_delete` (method, line 71) `def do_lazy_delete(self, line)`
  - `do_lazy_findings` (method, line 110) `def do_lazy_findings(self, line)`
  - `do_lazy_handoff` (method, line 180) `def do_lazy_handoff(self, line)`
  - `do_lazy_verdict` (method, line 190) `def do_lazy_verdict(self, line)`
  - `do_lazy_mention` (method, line 213) `def do_lazy_mention(self, line)`
  - `do_lazy_approve` (method, line 248) `def do_lazy_approve(self, line)`
  - `do_lazy_fleet` (method, line 270) `def do_lazy_fleet(self, line)`
  - `do_lazy_orchestrator` (method, line 335) `def do_lazy_orchestrator(self, line)`
  - `do_lazy_view` (method, line 364) `def do_lazy_view(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_orchestrator.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_bridge.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_mentions.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sinks/findings.py)
- Imported by: [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_guardrails.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_orchestrator.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## cli/commands/lazymode.py
- Doc: Lazymode playbook command set.
- Layer: utility
- Language: py
- Symbols:
  - `LazymodeCommandSet` (class, line 20) `class LazymodeCommandSet(LazyOwnCommandSet)`
  - `do_lazymode_pb` (method, line 27) `def do_lazymode_pb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazymode_playbook.py)

## cli/commands/lazyops.py
- Doc: Lazy autonomous loop commands (single orchestrator, lazy_* surface).
- Layer: utility
- Language: py
- Symbols:
  - `_engine` (function, line 35) `def _engine()`
  - `LazyCommandSet` (class, line 42) `class LazyCommandSet(LazyOwnCommandSet)`
  - `_task_id` (method, line 48) `def _task_id(self, args)`
  - `_require_task` (method, line 61) `def _require_task(self, args)`
  - `_free_text` (method, line 69) `def _free_text(args)`
  - `do_lazy_dispatch` (method, line 95) `def do_lazy_dispatch(self, line)`
  - `do_lazy_task` (method, line 154) `def do_lazy_task(self, line)`
  - `do_lazy_graph` (method, line 432) `def do_lazy_graph(self, line)`
  - `do_lazy_context` (method, line 461) `def do_lazy_context(self, line)`
  - `do_lazy_knowledge` (method, line 498) `def do_lazy_knowledge(self, line)`
  - `do_lazy_discovery` (method, line 528) `def do_lazy_discovery(self, line)`
  - `do_lazy_skill` (method, line 546) `def do_lazy_skill(self, line)`
  - `do_lazy_workspace` (method, line 674) `def do_lazy_workspace(self, line)`
  - `do_lazy_selfupdate` (method, line 727) `def do_lazy_selfupdate(self, line)`
  - `do_lazy_planner` (method, line 755) `def do_lazy_planner(self, line)`
  - `do_lazy_frontier` (method, line 816) `def do_lazy_frontier(self, line)`
  - `do_lazy_worker` (method, line 843) `def do_lazy_worker(self, line)`
  - `do_lazy_trace` (method, line 883) `def do_lazy_trace(self, line)`
  - `do_lazy_broadcast` (method, line 936) `def do_lazy_broadcast(self, line)`
  - `do_lazy_commander` (method, line 971) `def do_lazy_commander(self, line)`
  - `do_lazy_deviations` (method, line 1019) `def do_lazy_deviations(self, line)`
  - `do_lazy_blindspot` (method, line 1054) `def do_lazy_blindspot(self, line)`
  - `do_lazy_dreamer` (method, line 1086) `def do_lazy_dreamer(self, line)`
  - `do_lazy_hint` (method, line 1122) `def do_lazy_hint(self, line)`
  - `do_lazy_intent` (method, line 1134) `def do_lazy_intent(self, line)`
  - `do_lazy_intent_delete` (method, line 1159) `def do_lazy_intent_delete(self, line)`
  - `do_lazy_goal` (method, line 1202) `def do_lazy_goal(self, line)`
  - `do_lazy_constraint` (method, line 1241) `def do_lazy_constraint(self, line)`
  - `do_lazy_scope` (method, line 1259) `def do_lazy_scope(self, line)`
  - `do_lazy_todo` (method, line 1277) `def do_lazy_todo(self, line)`
  - `do_lazy_asset` (method, line 1299) `def do_lazy_asset(self, line)`
  - `do_lazy_enrich` (method, line 1340) `def do_lazy_enrich(self, line)`
  - `do_lazy_traffic` (method, line 1352) `def do_lazy_traffic(self, line)`
  - `do_lazy_diff_identity` (method, line 1592) `def do_lazy_diff_identity(self, line)`
  - `do_lazy_affinity` (method, line 1622) `def do_lazy_affinity(self, line)`
  - `do_lazy_guard` (method, line 1646) `def do_lazy_guard(self, line)`
  - `do_lazy_finding` (method, line 1753) `def do_lazy_finding(self, line)`
  - `do_lazy_retest` (method, line 1818) `def do_lazy_retest(self, line)`
  - `do_lazy_steer` (method, line 1837) `def do_lazy_steer(self, line)`
  - `do_lazy_kill` (method, line 1849) `def do_lazy_kill(self, line)`
  - `do_lazy_pause` (method, line 1861) `def do_lazy_pause(self, line)`
  - `do_lazy_resume` (method, line 1871) `def do_lazy_resume(self, line)`
  - `do_lazy_report` (method, line 1881) `def do_lazy_report(self, line)`
  - `do_lazy_runtime` (method, line 1898) `def do_lazy_runtime(self, line)`
  - `do_lazy_payload_keys` (method, line 1945) `def do_lazy_payload_keys(self, line)`
  - `do_lazy_fact` (method, line 1957) `def do_lazy_fact(self, line)`
  - `do_lazy_node` (method, line 1985) `def do_lazy_node(self, line)`
  - `do_lazy_evidence` (method, line 2005) `def do_lazy_evidence(self, line)`
  - `do_lazy_ask` (method, line 2072) `def do_lazy_ask(self, line)`
  - `_agent_main_tools` (method, line 2098) `def _agent_main_tools(self, task_id)`
  - `_agent_main_prompt` (method, line 2215) `def _agent_main_prompt(self, task_id)`
  - `do_lazy_agent` (method, line 2226) `def do_lazy_agent(self, line)`
  - `do_lazy_company` (method, line 2327) `def do_lazy_company(self, line)`
  - `do_lazy_tool` (method, line 2349) `def do_lazy_tool(self, line)`
  - `do_lazy_verb` (method, line 2421) `def do_lazy_verb(self, line)`
  - `do_lazy_stage` (method, line 2519) `def do_lazy_stage(self, line)`
  - `do_lazy_mode` (method, line 2547) `def do_lazy_mode(self, line)`
  - `do_lazy_addon` (method, line 2573) `def do_lazy_addon(self, line)`
  - `do_lazy_notify` (method, line 2725) `def do_lazy_notify(self, line)`
  - `do_lazy_trigger` (method, line 2773) `def do_lazy_trigger(self, line)`
  - `do_lazy_llm` (method, line 2872) `def do_lazy_llm(self, line)`
  - `do_lazy_compact` (method, line 3084) `def do_lazy_compact(self, line)`
  - `do_lazy_status` (method, line 3156) `def do_lazy_status(self, line)`
  - `do_lazy_overview` (method, line 3180) `def do_lazy_overview(self, line)`
  - `do_lazy_archive` (method, line 3185) `def do_lazy_archive(self, line)`
  - `do_lazy_template` (method, line 3216) `def do_lazy_template(self, line)`
  - `do_lazy_category` (method, line 3247) `def do_lazy_category(self, line)`
  - `do_lazy_chat` (method, line 3268) `def do_lazy_chat(self, line)`
  - `do_lazy_scheduler` (method, line 3301) `def do_lazy_scheduler(self, line)`
  - `do_lazy_gate` (method, line 3328) `def do_lazy_gate(self, line)`
  - `do_lazy_loop` (method, line 3373) `def do_lazy_loop(self, line)`
  - `do_lazy_sandbox` (method, line 3380) `def do_lazy_sandbox(self, line)`
  - `do_lazy_install` (method, line 3443) `def do_lazy_install(self, line)`
  - `do_lazy_pacing` (method, line 3481) `def do_lazy_pacing(self, line)`
  - `do_loop_trace` (method, line 3528) `def do_loop_trace(self, line)`
  - `_complete` (function, line 991) `def _complete(prompt, max_tokens)`
  - `run_command` (function, line 2103) `def run_command(command)`
  - `list_tasks` (function, line 2125) `def list_tasks()`
  - `task_graph` (function, line 2129) `def task_graph(task)`
  - `task_findings` (function, line 2133) `def task_findings(task)`
  - `campaign_sitrep` (function, line 2137) `def campaign_sitrep()`
  - `add_hint` (function, line 2150) `def add_hint(text)`
  - `steer_intent` (function, line 2157) `def steer_intent(intent, message)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/addon_args.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/addon_updater.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/custom_tools.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_agent.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cli_bridge.py), [`modules/lazy_commander.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_commander.py), [`modules/lazy_deviations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_deviations.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py), [`modules/lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exploit.py), [`modules/lazy_installer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_installer.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_proxy.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_roles.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/lazy_sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_sandbox.py), [`modules/lazy_skill_mirror.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_skill_mirror.py), [`modules/lazy_skills.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_skills.py), [`modules/llm_timeouts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_timeouts.py), [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/selfupdate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selfupdate.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/traffic_recorder.py)
- Imported by: [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args.py), [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_asset_gate.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_agent.py), [`tests/test_lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_engine.py), [`tests/test_lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_exploit.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## cli/commands/loop_audit.py
- Doc: Loop audit shell commands: navigate the campaign timeline of a loop.
- Layer: utility
- Language: py
- Symbols:
  - `LoopAuditCommandSet` (class, line 18) `class LoopAuditCommandSet(LazyOwnCommandSet)`
  - `do_loop_audit` (method, line 25) `def do_loop_audit(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/marketplace.py
- Doc: Plugin/addon marketplace commands.
- Layer: utility
- Language: py
- Symbols:
  - `_safe_git_clone` (function, line 47) `def _safe_git_clone(repo_url, dest, depth)`
  - `MarketplaceCommandSet` (class, line 62) `class MarketplaceCommandSet(LazyOwnCommandSet)`
  - `_registry` (method, line 68) `def _registry(self)`
  - `_tiers` (method, line 74) `def _tiers(self)`
  - `_ratings_path` (method, line 78) `def _ratings_path(self)`
  - `_tier_label` (method, line 82) `def _tier_label(self, name, tiers)`
  - `_installed_plugins` (method, line 86) `def _installed_plugins(self)`
  - `do_marketplace` (method, line 104) `def do_marketplace(self, line)`
  - `_mp_list` (method, line 178) `def _mp_list(self, tier_filter)`
  - `_mp_search` (method, line 206) `def _mp_search(self, query)`
  - `_mp_install` (method, line 244) `def _mp_install(self, name)`
  - `_mp_update` (method, line 303) `def _mp_update(self)`
  - `_mp_update_addons` (method, line 336) `def _mp_update_addons(self, args)`
  - `_mp_info` (method, line 354) `def _mp_info(self, name)`
  - `_mp_rate` (method, line 401) `def _mp_rate(self, name, raw_stars)`
  - `_mp_ratings` (method, line 415) `def _mp_ratings(self, name)`
  - `_mp_interactive_config` (method, line 435) `def _mp_interactive_config(self)`
  - `do_marketplace_config` (method, line 447) `def do_marketplace_config(self, line)`
  - `_mp_toggle_addon` (method, line 490) `def _mp_toggle_addon(self, name, enable_state)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/marketplace_config.py), [`cli/plugin_tiers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/plugin_tiers.py), [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/addon_updater.py), [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/module_registry.py)

## cli/commands/masquerade.py
- Doc: Masquerade shell commands: fake-stack shield and machine-wide proxy.
- Layer: utility
- Language: py
- Symbols:
  - `MasqueradeCommandSet` (class, line 13) `class MasqueradeCommandSet(LazyOwnCommandSet)`
  - `do_masquerade` (method, line 20) `def do_masquerade(self, line)`
  - `_print_config_status` (method, line 90) `def _print_config_status(self, config, manager)`
  - `_print_profiles` (method, line 117) `def _print_profiles(self)`
  - `_print_profile_preview` (method, line 126) `def _print_profile_preview(self, name)`
  - `_print_proxy_status` (method, line 145) `def _print_proxy_status(self, manager)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## cli/commands/mcp_bridge.py
- Doc: MCP verb bridge — one command language for operators and agents.
- Layer: utility
- Language: py
- Symbols:
  - `_build_auto_populate_parser` (function, line 55) `def _build_auto_populate_parser()`
  - `_build_facts_show_parser` (function, line 78) `def _build_facts_show_parser()`
  - `_build_rag_query_parser` (function, line 95) `def _build_rag_query_parser()`
  - `_build_parquet_query_parser` (function, line 103) `def _build_parquet_query_parser()`
  - `_build_threat_model_parser` (function, line 122) `def _build_threat_model_parser()`
  - `_build_playbook_run_parser` (function, line 135) `def _build_playbook_run_parser()`
  - `McpBridgeCommandSet` (class, line 149) `class McpBridgeCommandSet(LazyOwnCommandSet)`
  - `do_auto_populate` (method, line 157) `def do_auto_populate(self, args)`
  - `do_facts_show` (method, line 267) `def do_facts_show(self, args)`
  - `do_rag_query` (method, line 292) `def do_rag_query(self, args)`
  - `do_parquet_query` (method, line 322) `def do_parquet_query(self, args)`
  - `do_threat_model` (method, line 384) `def do_threat_model(self, args)`
  - `do_playbook_run` (method, line 437) `def do_playbook_run(self, args)`
  - `do_auto_loop` (method, line 495) `def do_auto_loop(self, line)`
  - `do_session_state` (method, line 522) `def do_session_state(self, line)`
  - `do_campaign_sitrep` (method, line 527) `def do_campaign_sitrep(self, line)`
  - `do_timeline` (method, line 532) `def do_timeline(self, line)`
  - `_delegate` (method, line 536) `def _delegate(self, command, line)`
  - `_refresh_aliases` (method, line 544) `def _refresh_aliases(self)`
  - `_executor` (function, line 481) `def _executor(command, host)`
- Depends on: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/aliases.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/autonomous.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intelligence_engine.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`modules/session_rag.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_rag.py), [`modules/threat_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/threat_model.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_facts.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py)
- Imported by: [`tests/test_cli_assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_assign.py), [`tests/test_loop_auto_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_auto_orchestrator.py)


Next: [KB_commands_p4.md](Agent-KB_commands_p4)
