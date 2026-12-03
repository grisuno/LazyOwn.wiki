# Subsystem: commands (page 3 of 5)
Previous: [KB_commands_p2.md](Agent-KB_commands_p2)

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
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/confirm.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_bdd_infra_range_report.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bdd_infra_range_report.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_infra_disposable.py)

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
  - `_lab_migrate` (method, line 78) `def _lab_migrate(self, scenario, container_name)`
  - `do_lab` (method, line 93) `def do_lab(self, line)`
  - `_lab_list` (method, line 145) `def _lab_list(self)`
  - `_lab_start` (method, line 159) `def _lab_start(self, scenario)`
  - `_lab_stop` (method, line 205) `def _lab_stop(self, scenario)`
  - `_range_dispatch` (method, line 218) `def _range_dispatch(self, args)`
  - `_range_list` (method, line 250) `def _range_list(self)`
  - `_range_start` (method, line 259) `def _range_start(self, profile)`
  - `_range_container_state` (method, line 296) `def _range_container_state(self, container)`
  - `_range_wait_healthy` (method, line 321) `def _range_wait_healthy(self, compose, timeout)`
  - `_range_verify` (method, line 353) `def _range_verify(self, profile)`
  - `_tcp_reachable` (method, line 390) `def _tcp_reachable(host, port, timeout)`
  - `_range_container_ip` (method, line 407) `def _range_container_ip(self, container)`
  - `_range_stop` (method, line 418) `def _range_stop(self, profile)`
  - `_range_status` (method, line 431) `def _range_status(self)`
  - `_lab_container_state` (method, line 442) `def _lab_container_state(self, container_name)`
  - `_lab_status` (method, line 456) `def _lab_status(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_infra_disposable.py), [`tests/test_lab_target_visibility.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lab_target_visibility.py)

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
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/categories.py), [`modules/domain_dominance.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/domain_dominance.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_adaptive.py
- Doc: LazyAdaptive policy inspector for the ``adaptive`` fallback contract.
- Layer: utility
- Language: py
- Symbols:
  - `LazyAdaptiveCommandSet` (class, line 18) `class LazyAdaptiveCommandSet(LazyOwnCommandSet)`
  - `do_lazy_adaptive` (method, line 24) `def do_lazy_adaptive(self, line)`
  - `_print_policy` (method, line 40) `def _print_policy(self)`
  - `_print_graph` (method, line 50) `def _print_graph(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/failure_verdict.py), [`modules/lazy_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_fallback.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_creds.py
- Doc: LazyCreds shell commands: default-credential knowledge base lookups.
- Layer: utility
- Language: py
- Symbols:
  - `LazyCredsCommandSet` (class, line 21) `class LazyCredsCommandSet(LazyOwnCommandSet)`
  - `do_lazycreds` (method, line 28) `def do_lazycreds(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_dorks.py
- Doc: LazyDorks shell command: render target dork playbooks into session artefacts.
- Layer: utility
- Language: py
- Symbols:
  - `_slug` (function, line 18) `def _slug(domain)`
  - `LazyDorksCommandSet` (class, line 30) `class LazyDorksCommandSet(LazyOwnCommandSet)`
  - `do_lazydork` (method, line 37) `def do_lazydork(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_hebb.py
- Doc: LazyHebb shell commands: zero-inference synaptic memory for agents.
- Layer: utility
- Language: py
- Symbols:
  - `LazyHebbCommandSet` (class, line 13) `class LazyHebbCommandSet(LazyOwnCommandSet)`
  - `do_lazyhebb` (method, line 20) `def do_lazyhebb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_oob.py
- Doc: LazyOob shell commands: local OOB canary for blind SSRF/RCE callbacks.
- Layer: utility
- Language: py
- Symbols:
  - `LazyOobCommandSet` (class, line 22) `class LazyOobCommandSet(LazyOwnCommandSet)`
  - `do_lazyoob` (method, line 29) `def do_lazyoob(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/lazy_passgen.py
- Doc: LazyPassGen shell command: target-aware weak password generation.
- Layer: utility
- Language: py
- Symbols:
  - `LazyPassGenCommandSet` (class, line 14) `class LazyPassGenCommandSet(LazyOwnCommandSet)`
  - `do_lazypassgen` (method, line 21) `def do_lazypassgen(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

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
  - `_log_run` (method, line 152) `def _log_run(self, verb, rendered, output, returncode)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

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
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_orchestrator.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_mentions.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/findings.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_guardrails.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py)

## cli/commands/lazymode.py
- Doc: Lazymode playbook command set.
- Layer: utility
- Language: py
- Symbols:
  - `LazymodeCommandSet` (class, line 20) `class LazymodeCommandSet(LazyOwnCommandSet)`
  - `do_lazymode_pb` (method, line 27) `def do_lazymode_pb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazymode_playbook.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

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
  - `do_lazy_graph` (method, line 276) `def do_lazy_graph(self, line)`
  - `do_lazy_context` (method, line 305) `def do_lazy_context(self, line)`
  - `do_lazy_skill` (method, line 326) `def do_lazy_skill(self, line)`
  - `do_lazy_workspace` (method, line 410) `def do_lazy_workspace(self, line)`
  - `do_lazy_selfupdate` (method, line 463) `def do_lazy_selfupdate(self, line)`
  - `do_lazy_planner` (method, line 491) `def do_lazy_planner(self, line)`
  - `do_lazy_frontier` (method, line 510) `def do_lazy_frontier(self, line)`
  - `do_lazy_worker` (method, line 522) `def do_lazy_worker(self, line)`
  - `do_lazy_trace` (method, line 562) `def do_lazy_trace(self, line)`
  - `do_lazy_broadcast` (method, line 615) `def do_lazy_broadcast(self, line)`
  - `do_lazy_commander` (method, line 650) `def do_lazy_commander(self, line)`
  - `do_lazy_deviations` (method, line 698) `def do_lazy_deviations(self, line)`
  - `do_lazy_blindspot` (method, line 733) `def do_lazy_blindspot(self, line)`
  - `do_lazy_hint` (method, line 759) `def do_lazy_hint(self, line)`
  - `do_lazy_intent` (method, line 771) `def do_lazy_intent(self, line)`
  - `do_lazy_intent_delete` (method, line 796) `def do_lazy_intent_delete(self, line)`
  - `do_lazy_goal` (method, line 839) `def do_lazy_goal(self, line)`
  - `do_lazy_constraint` (method, line 878) `def do_lazy_constraint(self, line)`
  - `do_lazy_scope` (method, line 896) `def do_lazy_scope(self, line)`
  - `do_lazy_todo` (method, line 914) `def do_lazy_todo(self, line)`
  - `do_lazy_asset` (method, line 936) `def do_lazy_asset(self, line)`
  - `do_lazy_enrich` (method, line 977) `def do_lazy_enrich(self, line)`
  - `do_lazy_traffic` (method, line 989) `def do_lazy_traffic(self, line)`
  - `do_lazy_guard` (method, line 1210) `def do_lazy_guard(self, line)`
  - `do_lazy_finding` (method, line 1311) `def do_lazy_finding(self, line)`
  - `do_lazy_retest` (method, line 1376) `def do_lazy_retest(self, line)`
  - `do_lazy_steer` (method, line 1395) `def do_lazy_steer(self, line)`
  - `do_lazy_kill` (method, line 1407) `def do_lazy_kill(self, line)`
  - `do_lazy_pause` (method, line 1419) `def do_lazy_pause(self, line)`
  - `do_lazy_resume` (method, line 1429) `def do_lazy_resume(self, line)`
  - `do_lazy_report` (method, line 1439) `def do_lazy_report(self, line)`
  - `do_lazy_runtime` (method, line 1456) `def do_lazy_runtime(self, line)`
  - `do_lazy_payload_keys` (method, line 1503) `def do_lazy_payload_keys(self, line)`
  - `do_lazy_fact` (method, line 1515) `def do_lazy_fact(self, line)`
  - `do_lazy_node` (method, line 1543) `def do_lazy_node(self, line)`
  - `do_lazy_evidence` (method, line 1563) `def do_lazy_evidence(self, line)`
  - `do_lazy_ask` (method, line 1630) `def do_lazy_ask(self, line)`
  - `_agent_main_tools` (method, line 1656) `def _agent_main_tools(self, task_id)`
  - `_agent_main_prompt` (method, line 1773) `def _agent_main_prompt(self, task_id)`
  - `do_lazy_agent` (method, line 1784) `def do_lazy_agent(self, line)`
  - `do_lazy_company` (method, line 1885) `def do_lazy_company(self, line)`
  - `do_lazy_tool` (method, line 1907) `def do_lazy_tool(self, line)`
  - `do_lazy_verb` (method, line 1979) `def do_lazy_verb(self, line)`
  - `do_lazy_stage` (method, line 2077) `def do_lazy_stage(self, line)`
  - `do_lazy_mode` (method, line 2105) `def do_lazy_mode(self, line)`
  - `do_lazy_addon` (method, line 2131) `def do_lazy_addon(self, line)`
  - `do_lazy_notify` (method, line 2249) `def do_lazy_notify(self, line)`
  - `do_lazy_trigger` (method, line 2297) `def do_lazy_trigger(self, line)`
  - `do_lazy_llm` (method, line 2386) `def do_lazy_llm(self, line)`
  - `do_lazy_compact` (method, line 2523) `def do_lazy_compact(self, line)`
  - `do_lazy_status` (method, line 2595) `def do_lazy_status(self, line)`
  - `do_lazy_overview` (method, line 2619) `def do_lazy_overview(self, line)`
  - `do_lazy_archive` (method, line 2624) `def do_lazy_archive(self, line)`
  - `do_lazy_template` (method, line 2655) `def do_lazy_template(self, line)`
  - `do_lazy_category` (method, line 2686) `def do_lazy_category(self, line)`
  - `do_lazy_chat` (method, line 2707) `def do_lazy_chat(self, line)`
  - `do_lazy_scheduler` (method, line 2740) `def do_lazy_scheduler(self, line)`
  - `do_lazy_gate` (method, line 2767) `def do_lazy_gate(self, line)`
  - `do_lazy_loop` (method, line 2812) `def do_lazy_loop(self, line)`
  - `do_lazy_sandbox` (method, line 2819) `def do_lazy_sandbox(self, line)`
  - `do_lazy_install` (method, line 2882) `def do_lazy_install(self, line)`
  - `do_lazy_pacing` (method, line 2920) `def do_lazy_pacing(self, line)`
  - `do_loop_trace` (method, line 2967) `def do_loop_trace(self, line)`
  - `_complete` (function, line 670) `def _complete(prompt, max_tokens)`
  - `run_command` (function, line 1661) `def run_command(command)`
  - `list_tasks` (function, line 1683) `def list_tasks()`
  - `task_graph` (function, line 1687) `def task_graph(task)`
  - `task_findings` (function, line 1691) `def task_findings(task)`
  - `campaign_sitrep` (function, line 1695) `def campaign_sitrep()`
  - `add_hint` (function, line 1708) `def add_hint(text)`
  - `steer_intent` (function, line 1715) `def steer_intent(intent, message)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/addon_args.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/addon_updater.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/custom_tools.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_agent.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_cli_bridge.py), [`modules/lazy_commander.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_commander.py), [`modules/lazy_deviations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_deviations.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/lazy_installer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_installer.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_proxy.py), [`modules/lazy_roles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_roles.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/lazy_sandbox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_sandbox.py), [`modules/lazy_skill_mirror.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_skill_mirror.py), [`modules/lazy_skills.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_skills.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py), [`modules/selfupdate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/selfupdate.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/traffic_recorder.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_addon_args.py), [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_asset_gate.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_agent.py), [`tests/test_lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_engine.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py)

## cli/commands/loop_audit.py
- Doc: Loop audit shell commands: navigate the campaign timeline of a loop.
- Layer: utility
- Language: py
- Symbols:
  - `LoopAuditCommandSet` (class, line 18) `class LoopAuditCommandSet(LazyOwnCommandSet)`
  - `do_loop_audit` (method, line 25) `def do_loop_audit(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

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
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/marketplace_config.py), [`cli/plugin_tiers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/plugin_tiers.py), [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/addon_updater.py), [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/module_registry.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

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
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/masquerade_profiles.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/orchestrator_config.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/mcp_bridge.py
- Doc: MCP verb bridge — one command language for operators and agents.
- Layer: utility
- Language: py
- Symbols:
  - `_build_auto_populate_parser` (function, line 55) `def _build_auto_populate_parser()`
  - `_build_facts_show_parser` (function, line 72) `def _build_facts_show_parser()`
  - `_build_rag_query_parser` (function, line 89) `def _build_rag_query_parser()`
  - `_build_parquet_query_parser` (function, line 97) `def _build_parquet_query_parser()`
  - `_build_threat_model_parser` (function, line 116) `def _build_threat_model_parser()`
  - `_build_playbook_run_parser` (function, line 129) `def _build_playbook_run_parser()`
  - `McpBridgeCommandSet` (class, line 143) `class McpBridgeCommandSet(LazyOwnCommandSet)`
  - `do_auto_populate` (method, line 151) `def do_auto_populate(self, args)`
  - `do_facts_show` (method, line 261) `def do_facts_show(self, args)`
  - `do_rag_query` (method, line 286) `def do_rag_query(self, args)`
  - `do_parquet_query` (method, line 316) `def do_parquet_query(self, args)`
  - `do_threat_model` (method, line 378) `def do_threat_model(self, args)`
  - `do_playbook_run` (method, line 431) `def do_playbook_run(self, args)`
  - `do_auto_loop` (method, line 489) `def do_auto_loop(self, line)`
  - `do_session_state` (method, line 516) `def do_session_state(self, line)`
  - `do_campaign_sitrep` (method, line 521) `def do_campaign_sitrep(self, line)`
  - `do_timeline` (method, line 526) `def do_timeline(self, line)`
  - `_delegate` (method, line 530) `def _delegate(self, command, line)`
  - `_refresh_aliases` (method, line 538) `def _refresh_aliases(self)`
  - `_executor` (function, line 475) `def _executor(command, host)`
- Depends on: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/aliases.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/autonomous.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intelligence_engine.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_engine.py), [`modules/session_rag.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/session_rag.py), [`modules/threat_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/threat_model.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_facts.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_cli_assign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_cli_assign.py), [`tests/test_loop_auto_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_auto_orchestrator.py)

## cli/commands/misc.py
- Doc: misc commands migrated from lazyown.py.
- Layer: utility
- Language: py
- Symbols:
  - `MiscMigratedCommandSet` (class, line 57) `class MiscMigratedCommandSet(LazyOwnCommandSet)`
  - `__getattr__` (function, line 1170) `def __getattr__(name)`
  - `do_lazygui` (method, line 62) `def do_lazygui(self, line)`
  - `do_notify` (method, line 86) `def do_notify(self, arg)`
  - `do_EOF` (method, line 105) `def do_EOF(self, line)`
  - `_handle_killchain_auto` (method, line 144) `def _handle_killchain_auto(self, spec)`
  - `do_palette` (method, line 173) `def do_palette(self, line)`
  - `do_graph_search` (method, line 198) `def do_graph_search(self, line)`
  - `do_neighbors` (method, line 226) `def do_neighbors(self, line)`
  - `do_god_nodes` (method, line 253) `def do_god_nodes(self, line)`
  - `do_suggest_next` (method, line 272) `def do_suggest_next(self, line)`
  - `do_recommend_next` (method, line 400) `def do_recommend_next(self, line)`
  - `do_explore` (method, line 454) `def do_explore(self, line)`
  - `do_prev` (method, line 485) `def do_prev(self, line)`
  - `do_dashboard` (method, line 522) `def do_dashboard(self, line)`
  - `do_palette_k` (method, line 557) `def do_palette_k(self, line)`
  - `do_browse` (method, line 586) `def do_browse(self, line)`
  - `do_timeline_browser` (method, line 608) `def do_timeline_browser(self, line)`
  - `do_graph_overlay` (method, line 627) `def do_graph_overlay(self, line)`
  - `do_toast_clear` (method, line 647) `def do_toast_clear(self, line)`
  - `do_exit` (method, line 667) `def do_exit(self, arg)`
  - `_persist_chainmode` (method, line 722) `def _persist_chainmode(self, enabled)`
  - `do_banner` (method, line 740) `def do_banner(self, line)`
  - `do_config_banner` (method, line 750) `def do_config_banner(self, line)`
  - `do_aliass` (method, line 794) `def do_aliass(self, line)`
  - `do_graph` (method, line 822) `def do_graph(self, line)`
  - `do_h` (method, line 882) `def do_h(self, arg)`
  - `do_v` (method, line 928) `def do_v(self, arg)`
  - `do_links` (method, line 974) `def do_links(self, line)`
  - `do_news` (method, line 1037) `def do_news(self, line)`
  - `do_check_update` (method, line 1050) `def do_check_update(self, line)`
  - `do_addalias` (method, line 1097) `def do_addalias(self, arglist)`
  - `do_listaliases` (method, line 1149) `def do_listaliases(self, _)`
- Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/assign.py), [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/banner_config.py), [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/command_chain.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/dashboard_tui.py), [`cli/exploration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/exploration.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/exploration_view.py), [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_advisor.py), [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_overlay.py), [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette_command.py), [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette_overlay.py), [`cli/sessions_browser.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/sessions_browser.py), [`cli/timeline_browser.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/timeline_browser.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/toast_bus.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`modules/advisory_feeds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/advisory_feeds.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_crypto.py), [`tests/test_daemon_ctl_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_daemon_ctl_command_set.py), [`tests/test_encoding_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_encoding_command_set.py), [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_help_ui_command_set.py), [`tests/test_nethelpers_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_nethelpers_command_set.py), [`tests/test_session_ops_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_ops_command_set.py), [`tests/test_shellsys_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shellsys_command_set.py)

## cli/commands/mitre_coverage.py
- Doc: MITRE ATT&CK coverage CommandSet.
- Layer: utility
- Language: py
- Symbols:
  - `_build_parser` (function, line 19) `def _build_parser()`
  - `MitreCoverageCommandSet` (class, line 26) `class MitreCoverageCommandSet(LazyOwnCommandSet)`
  - `do_mitre_coverage` (method, line 34) `def do_mitre_coverage(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/mobile_macos.py
- Doc: Mobile & macOS exploitation command set.
- Layer: utility
- Language: py
- Symbols:
  - `MobileMacOSCommandSet` (class, line 96) `class MobileMacOSCommandSet(LazyOwnCommandSet)`
  - `_extract_flag` (function, line 351) `def _extract_flag(args, flag)`
  - `_adb_argv` (function, line 361) `def _adb_argv(serial)`
  - `_is_safe_output_path` (function, line 368) `def _is_safe_output_path(path)`
  - `is_binary_present` (function, line 374) `def is_binary_present(name)`
  - `do_android_enum` (method, line 103) `def do_android_enum(self, line)`
  - `do_android_apk` (method, line 171) `def do_android_apk(self, line)`
  - `do_macos_persist` (method, line 216) `def do_macos_persist(self, line)`
  - `do_macos_keychain` (method, line 274) `def do_macos_keychain(self, line)`
  - `do_macos_tcc` (method, line 323) `def do_macos_tcc(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/validators.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/module_manager.py
- Doc: Module management commands — search, use, back, and active module context.
- Layer: utility
- Language: py
- Symbols:
  - `ModuleManagerCommandSet` (class, line 36) `class ModuleManagerCommandSet(LazyOwnCommandSet)`
  - `_get_registry` (method, line 42) `def _get_registry(self)`
  - `_get_active_module` (method, line 50) `def _get_active_module(self)`
  - `_get_active_options` (method, line 56) `def _get_active_options(self)`
  - `do_search` (method, line 71) `def do_search(self, line)`
  - `do_use` (method, line 111) `def do_use(self, line)`
  - `do_back` (method, line 162) `def do_back(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/module_registry.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/netattack.py
- Doc: Windows network-attack surface command set: plan, attest, show.
- Layer: utility
- Language: py
- Symbols:
  - `_signing_evidence_path` (function, line 24) `def _signing_evidence_path()`
  - `_world_evidence` (function, line 29) `def _world_evidence()`
  - `NetAttackCommandSet` (class, line 52) `class NetAttackCommandSet(LazyOwnCommandSet)`
  - `do_lazy_netattack` (method, line 59) `def do_lazy_netattack(self, line)`
  - `_attest` (method, line 83) `def _attest(self, args)`
  - `_show_attestations` (method, line 103) `def _show_attestations(self)`
  - `_plan` (method, line 114) `def _plan(self, target)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_triggers.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/nethelpers.py
- Doc: Network helpers extracted from the miscellaneous cluster.
- Layer: utility
- Language: py
- Symbols:
  - `NetworkHelpersCommandSet` (class, line 31) `class NetworkHelpersCommandSet(LazyOwnCommandSet)`
  - `do_ip` (method, line 38) `def do_ip(self, line)`
  - `do_ipp` (method, line 120) `def do_ipp(self, line)`
  - `do_rhost` (method, line 201) `def do_rhost(self, line)`
  - `do_rrhost` (method, line 254) `def do_rrhost(self, line)`
  - `do_addhosts` (method, line 295) `def do_addhosts(self, line)`
  - `do_ip2asn` (method, line 319) `def do_ip2asn(self, line)`
  - `do_ignorearp` (method, line 348) `def do_ignorearp(self, line)`
  - `do_ignoreicmp` (method, line 383) `def do_ignoreicmp(self, line)`
  - `do_acknowledgearp` (method, line 418) `def do_acknowledgearp(self, line)`
  - `do_acknowledgeicmp` (method, line 453) `def do_acknowledgeicmp(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`tests/test_nethelpers_command_set.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_nethelpers_command_set.py)

## cli/commands/opsec_cleanup.py
- Doc: OPSEC and cleanup commands — scoring, log tamper, forensic cleaner, timestomp, memory, network.
- Layer: utility
- Language: py
- Symbols:
  - `OpsecCleanupCommandSet` (class, line 19) `class OpsecCleanupCommandSet(LazyOwnCommandSet)`
  - `do_opsec_score` (method, line 25) `def do_opsec_score(self, line)`
  - `do_log_tamper` (method, line 97) `def do_log_tamper(self, line)`
  - `do_forensic_clean` (method, line 162) `def do_forensic_clean(self, line)`
  - `do_timestomp` (method, line 219) `def do_timestomp(self, line)`
  - `do_memory_clean` (method, line 288) `def do_memory_clean(self, line)`
  - `do_network_opsec` (method, line 342) `def do_network_opsec(self, line)`
  - `do_auditd_disable` (method, line 445) `def do_auditd_disable(self, line)`
  - `do_sysmon_disable` (method, line 468) `def do_sysmon_disable(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/forensic_cleaner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/forensic_cleaner.py), [`modules/log_tamper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/log_tamper.py), [`modules/memory_cleaner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/memory_cleaner.py), [`modules/network_opsec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/network_opsec.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/opsec_scorer.py), [`modules/timestomper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/timestomper.py)


Next: [KB_commands_p4.md](Agent-KB_commands_p4)
