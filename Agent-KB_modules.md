# Subsystem: modules (page 1 of 20)
Pages: [KB_modules.md](Agent-KB_modules), [KB_modules_p2.md](Agent-KB_modules_p2), [KB_modules_p3.md](Agent-KB_modules_p3), [KB_modules_p4.md](Agent-KB_modules_p4), [KB_modules_p5.md](Agent-KB_modules_p5), [KB_modules_p6.md](Agent-KB_modules_p6), [KB_modules_p7.md](Agent-KB_modules_p7), [KB_modules_p8.md](Agent-KB_modules_p8), [KB_modules_p9.md](Agent-KB_modules_p9), [KB_modules_p10.md](Agent-KB_modules_p10), [KB_modules_p11.md](Agent-KB_modules_p11), [KB_modules_p12.md](Agent-KB_modules_p12), [KB_modules_p13.md](Agent-KB_modules_p13), [KB_modules_p14.md](Agent-KB_modules_p14), [KB_modules_p15.md](Agent-KB_modules_p15), [KB_modules_p16.md](Agent-KB_modules_p16), [KB_modules_p17.md](Agent-KB_modules_p17), [KB_modules_p18.md](Agent-KB_modules_p18), [KB_modules_p19.md](Agent-KB_modules_p19), [KB_modules_p20.md](Agent-KB_modules_p20)

## modules/49803.py
- Doc: Exploit Title: OpenPLC 3 - Remote Code Execution (Authenticated) Date: 25/04/2021 Exploit...
- Layer: utility
- Language: py
- Symbols:
  - `auth` (function, line 43) `def auth()`
  - `injection` (function, line 69) `def injection()`
  - `connection` (function, line 106) `def connection()`

## modules/CVE-2018-15133.php
- Layer: utility
- Language: php

## modules/CVE-2023-28432.py
- Doc: _lab_tolerant_post: POST to *url* verifying certificates, with the lab-gated fallback.
- Layer: utility
- Language: py
- Symbols:
  - `_lab_tolerant_post` (function, line 13) `def _lab_tolerant_post(url)`
  - `poc` (function, line 28) `def poc(url)`
  - `run_urls` (function, line 61) `def run_urls(urls)`
- Depends on: [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/http.py)

## modules/LazyOwnExplorer.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Symbols:
  - `AutocompleteEntry` (class, line 30) `class AutocompleteEntry(Entry)`
  - `LazyOwnGUI` (class, line 104) `class LazyOwnGUI(Tk)`
  - `__init__` (method, line 31) `def __init__(self, get_suggestions_func)`
  - `changed` (method, line 45) `def changed(self, name, index, mode)`
  - `selection` (method, line 68) `def selection(self, event)`
  - `move_up` (method, line 75) `def move_up(self, event)`
  - `move_down` (method, line 87) `def move_down(self, event)`
  - `comparison` (method, line 99) `def comparison(self, pattern)`
  - `__init__` (method, line 105) `def __init__(self)`
  - `create_widgets` (method, line 119) `def create_widgets(self)`
  - `load_parquet_files` (method, line 181) `def load_parquet_files(self)`
  - `get_unique_values` (method, line 241) `def get_unique_values(self)`
  - `search` (method, line 248) `def search(self)`
  - `search_in_parquet` (method, line 267) `def search_in_parquet(self, term)`
  - `on_row_double_click` (method, line 278) `def on_row_double_click(self, event)`
  - `show_row_details` (method, line 283) `def show_row_details(self, row)`
  - `add_new_attack_vector` (method, line 305) `def add_new_attack_vector(self)`
  - `scan_system_for_binaries` (method, line 357) `def scan_system_for_binaries(self)`
  - `show_scan_results` (method, line 374) `def show_scan_results(self, binaries)`
  - `export_to_csv` (method, line 385) `def export_to_csv(self)`
  - `get_suggestions` (function, line 124) `def get_suggestions(term)`
  - `save_new_vector` (function, line 325) `def save_new_vector()`
  - `is_binary` (function, line 358) `def is_binary(file_path)`

## modules/__init__.py
- Layer: utility
- Language: py
- Imported by: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/apt_chain_support.py), [`cli/commands/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/browser_sync.py), [`cli/commands/cve_local.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/cve_local.py), [`cli/commands/deception.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/deception.py), [`cli/commands/edr.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/edr.py), [`cli/commands/exploitdb.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exploitdb.py), [`cli/commands/exposure_autofire.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exposure_autofire.py), [`cli/commands/exposure_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exposure_intel.py), [`cli/commands/exposure_inventory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exposure_inventory.py), [`cli/commands/exposure_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exposure_sentinel.py), [`cli/commands/exposure_timeline.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exposure_timeline.py), [`cli/commands/golden_paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/golden_paths.py), [`cli/commands/gym_matrix.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/gym_matrix.py), [`cli/commands/lab.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lab.py), [`cli/commands/lazy_creds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_creds.py), [`cli/commands/lazy_dorks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_dorks.py), [`cli/commands/lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_hebb.py), [`cli/commands/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_oob.py), [`cli/commands/lazy_passgen.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_passgen.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazy_poc.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazyops.py), [`cli/commands/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/loop_audit.py), [`cli/commands/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/masquerade.py), [`cli/commands/mitre_coverage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mitre_coverage.py), [`cli/commands/netattack.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/netattack.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pivoting.py), [`cli/commands/purple_team.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/purple_team.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pwn.py), [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/shellsys.py), [`cli/commands/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/sidequest.py), [`cli/commands/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/winbox_gym.py), [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/orchestrator_assets_tabs.py), [`cli/session_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/session_brief.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/orchestrator.py), [`lazyc2/security/auth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/auth.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/ad_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ad_gym.py), [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/agent_runner.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/session_manager.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/attack_surface3d.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/browser_sync.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_runner.py), [`modules/ctf_signalman.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ctf_signalman.py), [`modules/exploit_engine/profiling.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/profiling.py), [`modules/gym_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gym_cleanup.py), [`modules/gym_matrix_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gym_matrix_runner.py), [`modules/gym_winbox_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gym_winbox_runner.py), [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intel_fusion.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intelligence_engine.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_agent.py), [`modules/lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_autofire.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_exposure.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`modules/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazybox.py), [`modules/lazypassgen.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazypassgen.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_verdict.py), [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/evidence.py), [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/planner_bridge.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/stores.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/tokens.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_agentic.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_gating.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_guardrails.py), [`modules/loop_preflight.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_preflight.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_triggers.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/masquerade_proxy.py), [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/module_registry.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py), [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/selection/edb.py), [`modules/selection/poc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/selection/poc.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/findings.py), [`modules/sinks/loop_state.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/loop_state.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/verb_catalog.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_opencode.py), [`skills/mcp_tools/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_intel.py), [`skills/mcp_tools/lazy_workspace.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_workspace.py), [`skills/mcp_tools/winbox_eventlogs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_eventlogs.py), [`skills/mcp_tools/winbox_exec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_exec.py), [`skills/mcp_tools/winbox_gym_list.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_list.py), [`skills/mcp_tools/winbox_gym_plan.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_plan.py), [`skills/mcp_tools/winbox_gym_run.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_run.py), [`skills/mcp_tools/winbox_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_snapshot.py), [`skills/mcp_tools/winbox_status.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_status.py), [`skills/mcp_tools/winbox_tools.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_tools.py), [`skills/mcp_tools/winbox_vm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_vm.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/conftest.py), [`tests/test_ad_lab_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_ad_lab_gym.py), [`tests/test_apt_chain_admin.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_apt_chain_admin.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_exploit_bridge.py), [`tests/test_auto_pwn_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_pwn_config.py), [`tests/test_auto_pwn_coverage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_pwn_coverage.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_autonomous_ops.py), [`tests/test_behavior_id.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_behavior_id.py), [`tests/test_bootstrap_no_network.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bootstrap_no_network.py), [`tests/test_bprfuzzer_identity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bprfuzzer_identity.py), [`tests/test_bprfuzzer_ssrf.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bprfuzzer_ssrf.py), [`tests/test_browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_browser_sync.py), [`tests/test_c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_agent.py), [`tests/test_c2_agent_dual.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_agent_dual.py), [`tests/test_c2_autostart.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_autostart.py), [`tests/test_chain_distill_scope.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_chain_distill_scope.py), [`tests/test_chain_selector.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_chain_selector.py), [`tests/test_cve_local.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_cve_local.py), [`tests/test_daemon_shell_detector.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_daemon_shell_detector.py), [`tests/test_defense_stages.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_defense_stages.py), [`tests/test_edr_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_edr_catalog.py), [`tests/test_finding_enrich.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_finding_enrich.py), [`tests/test_golden_path.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_golden_path.py), [`tests/test_gym_cleanup_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cleanup_policy.py), [`tests/test_gym_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cli.py), [`tests/test_gym_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_lifecycle.py), [`tests/test_gym_matrix_ctf.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_matrix_ctf.py), [`tests/test_gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_registry.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hardening_round.py), [`tests/test_harness_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_harness_mode.py), [`tests/test_intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_intel_fusion.py), [`tests/test_intel_selector.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_intel_selector.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_agent.py), [`tests/test_lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_autofire.py), [`tests/test_lazy_bridge_traffic.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_bridge_traffic.py), [`tests/test_lazy_continuation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_continuation.py), [`tests/test_lazy_creds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_creds.py), [`tests/test_lazy_deviations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_deviations.py), [`tests/test_lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_exposure.py), [`tests/test_lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_feedmatch.py), [`tests/test_lazy_finalizer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_finalizer.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_handoff.py), [`tests/test_lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_hebb.py), [`tests/test_lazy_intel_wiring.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_intel_wiring.py), [`tests/test_lazy_inventory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_inventory.py), [`tests/test_lazy_ledger.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_ledger.py), [`tests/test_lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_oob.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_orchestrator.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py), [`tests/test_lazy_runner_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner_fallback.py), [`tests/test_lazy_scope.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_scope.py), [`tests/test_lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_search.py), [`tests/test_lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_sentinel.py), [`tests/test_lazy_timeline.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_timeline.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_worker_safety.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazybox.py), [`tests/test_lazydorks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazydorks.py), [`tests/test_lazypassgen.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazypassgen.py), [`tests/test_lazypoophish.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazypoophish.py), [`tests/test_lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazyshortener.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_orchestrator.py), [`tests/test_loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_audit.py), [`tests/test_loop_audit_feedback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_audit_feedback.py), [`tests/test_loop_auto_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_auto_orchestrator.py), [`tests/test_loop_budget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_budget.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_citation_judge.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_cli_catalog.py), [`tests/test_loop_evidence_wiring.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_evidence_wiring.py), [`tests/test_loop_exit_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_exit_gate.py), [`tests/test_loop_leases_integration.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_leases_integration.py), [`tests/test_loop_manager_outcome.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_manager_outcome.py), [`tests/test_loop_mentions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_mentions.py), [`tests/test_loop_network_scope.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_network_scope.py), [`tests/test_loop_objective_wiring.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_objective_wiring.py), [`tests/test_loop_parallelism_and_comms.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_parallelism_and_comms.py), [`tests/test_loop_preflight.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_preflight.py), [`tests/test_loop_scan_banner_guard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_scan_banner_guard.py), [`tests/test_loop_trace.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_trace.py), [`tests/test_masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_masquerade_profiles.py), [`tests/test_masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_masquerade_proxy.py), [`tests/test_mitre_mapper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mitre_mapper.py), [`tests/test_module_registry_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_module_registry_bridge.py), [`tests/test_opencode_mcp_harness.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_opencode_mcp_harness.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_api.py), [`tests/test_orchestrator_loop_substrate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_loop_substrate.py), [`tests/test_orchestrator_pacing.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_pacing.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_orchestrator_yaml.py), [`tests/test_os_probe.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_os_probe.py), [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_outcome_bus.py), [`tests/test_php2shell_poc_addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_poc_addons.py), [`tests/test_php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_rce.py), [`tests/test_pi_leg.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_pi_leg.py), [`tests/test_playbook_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_playbook_chain.py), [`tests/test_poc_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_poc_registry.py), [`tests/test_purple_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_purple_sync.py), [`tests/test_retry_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_retry_session.py), [`tests/test_safety_gates.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safety_gates.py), [`tests/test_scope_deny_priority.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_scope_deny_priority.py), [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_sanitizers.py), [`tests/test_selection_module.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selection_module.py), [`tests/test_selection_technique_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selection_technique_chain.py), [`tests/test_selection_wiring.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selection_wiring.py), [`tests/test_session_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_brief.py), [`tests/test_session_reclaim.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_reclaim.py), [`tests/test_shell_session_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_session_store.py), [`tests/test_sidequest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_sidequest.py), [`tests/test_single_implementation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_single_implementation.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_ss_cve_context.py), [`tests/test_stage_cap_contract.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_stage_cap_contract.py), [`tests/test_trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_trigger_policy.py), [`tests/test_ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_ttpscope_bridge.py), [`tests/test_unified_bridge_delegate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_unified_bridge_delegate.py), [`tests/test_verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_verb_catalog.py), [`tests/test_voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_voidbox_gym.py), [`tests/test_winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_winbox_gym.py)

## modules/ad_gym.py
- Doc: AD lab gym catalogue (Docker Samba DC): index, exploits, chains.
- Layer: utility
- Language: py
- Symbols:
  - `_load_yaml` (function, line 27) `def _load_yaml(path)`
  - `load_index` (function, line 38) `def load_index(path)`
  - `vulnerabilities` (function, line 43) `def vulnerabilities(path)`
  - `get` (function, line 49) `def get(vuln_id, path)`
  - `chain_for` (function, line 58) `def chain_for(vuln_id, path)`
  - `exploit_for` (function, line 68) `def exploit_for(vuln_id, path)`
  - `validate_matrix` (function, line 78) `def validate_matrix(path)`
  - `summary` (function, line 127) `def summary(path)`
  - `readiness` (function, line 146) `def readiness()`
  - `main` (function, line 166) `def main()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_registry.py)

## modules/adcs_attacks.py
- Doc: Active Directory Certificate Services (AD CS) attack module.
- Layer: utility
- Language: py
- Symbols:
  - `CertificateTemplate` (class, line 14) `class CertificateTemplate`
  - `ADCSCertipyWrapper` (class, line 69) `class ADCSCertipyWrapper`
  - `esc_vulnerabilities` (method, line 35) `def esc_vulnerabilities(self)`
  - `__init__` (method, line 80) `def __init__(self, certipy_path, timeout)`
  - `_find_certipy` (method, line 85) `def _find_certipy()`
  - `_run` (method, line 93) `def _run(self, args, capture)`
  - `find_certificate_authorities` (method, line 113) `def find_certificate_authorities(self, username, password, domain, dc_ip, hashes)`
  - `_parse_ca_output` (method, line 157) `def _parse_ca_output(output)`
  - `enumerate_templates` (method, line 189) `def enumerate_templates(self, username, password, domain, dc_ip, hashes)`
  - `_parse_template_output` (method, line 232) `def _parse_template_output(self, output)`
  - `request_certificate_esc1` (method, line 268) `def request_certificate_esc1(self, username, password, domain, dc_ip, ca_name, template_name, target_user, output_file)`
  - `request_certificate_esc8` (method, line 322) `def request_certificate_esc8(self, username, password, domain, dc_ip, ca_server, template_name, output_file)`
  - `authenticate_with_certificate` (method, line 367) `def authenticate_with_certificate(self, cert_file, domain, dc_ip, username)`
  - `assess_vulnerability` (method, line 411) `def assess_vulnerability(self, username, password, domain, dc_ip, hashes)`
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py), [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/exploit.py), [`tests/test_wired_orphans.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_wired_orphans.py)

## modules/addon_updater.py
- Doc: Git update contract for lazyaddons.
- Layer: utility
- Language: py
- Symbols:
  - `AddonUpdateResult` (class, line 33) `class AddonUpdateResult`
  - `_read_addon` (function, line 61) `def _read_addon(path)`
  - `load_addons` (function, line 73) `def load_addons(lazyaddons_dir)`
  - `_safe_target` (function, line 107) `def _safe_target(install_path, root)`
  - `_git` (function, line 135) `def _git(path)`
  - `_worktree_root` (function, line 150) `def _worktree_root(path, repository_root)`
  - `update_addon` (function, line 166) `def update_addon(name, lazyaddons_dir, root, dry_run)`
  - `update_all` (function, line 260) `def update_all(names, lazyaddons_dir, root, dry_run, audit_path)`
  - `_audit` (function, line 313) `def _audit(summary, path)`
  - `to_dict` (method, line 46) `def to_dict(self)`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazyops.py), [`cli/commands/marketplace.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/marketplace.py), [`tests/test_addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_addon_updater.py)

## modules/advisory_feeds.py
- Doc: Advisory feed scrapers and CVE searchers.
- Layer: utility
- Language: py
- Symbols:
  - `exploitalert` (function, line 31) `def exploitalert(content)`
  - `packetstormsecurity` (function, line 70) `def packetstormsecurity(content)`
  - `nvddb` (function, line 108) `def nvddb(content)`
  - `find_ss` (function, line 154) `def find_ss(keyword)`
  - `find_ea` (function, line 216) `def find_ea(keyword)`
  - `find_ps` (function, line 266) `def find_ps(keyword)`
  - `scrape_news` (function, line 298) `def scrape_news()`
  - `display_news` (function, line 333) `def display_news(titles, links, scores)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/dependencies.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/dependencies.py)
- Imported by: [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/misc.py)

## modules/agent_runner.py
- Doc: LazyOwn AI Agent - Ultimate Edition Improvements: anti-hang timeout, memory management, argument...
- Layer: utility
- Language: py
- Symbols:
  - `configure_logging` (function, line 64) `def configure_logging(debug)`
  - `AgentTool` (class, line 70) `class AgentTool`
  - `CommandMetadata` (class, line 131) `class CommandMetadata`
  - `ASTToolExtractor` (class, line 138) `class ASTToolExtractor`
  - `_tool_call_snapshot` (function, line 177) `def _tool_call_snapshot(tool_call)`
  - `AgentRunner` (class, line 194) `class AgentRunner`
  - `_fence_tool_result` (function, line 485) `def _fence_tool_result(result)`
  - `LazyOwnShellWrapper` (class, line 499) `class LazyOwnShellWrapper`
  - `VulnBotCLI` (class, line 578) `class VulnBotCLI`
  - `interactive_mode` (function, line 639) `def interactive_mode(bot)`
  - `parse_args` (function, line 663) `def parse_args()`
  - `main` (function, line 673) `def main()`
  - `__init__` (method, line 73) `def __init__(self, name, description, func, parameters, required)`
  - `to_api_format` (method, line 81) `def to_api_format(self)`
  - `execute` (method, line 87) `def execute(self)`
  - `extract_commands_from_file` (method, line 142) `def extract_commands_from_file(file_path, prefix)`
  - `__init__` (method, line 197) `def __init__(self, model, system_prompt, max_iterations)`
  - `_reset_history` (method, line 211) `def _reset_history(self)`
  - `_manage_memory` (method, line 214) `def _manage_memory(self)`
  - `register_tool` (method, line 222) `def register_tool(self, tool)`
  - `register_tool_from_instance` (method, line 225) `def register_tool_from_instance(self, func)`
  - `register_tools_from_metadata` (method, line 243) `def register_tools_from_metadata(self, commands, executor)`
  - `get_tools_for_api` (method, line 270) `def get_tools_for_api(self)`
  - `run` (method, line 275) `def run(self, user_input)`
  - `_call_model` (method, line 299) `def _call_model(self)`
  - `_stream_call` (method, line 345) `def _stream_call(self, model_name, messages, max_tokens)`
  - `_emit_delta` (method, line 419) `def _emit_delta(self, kind, text)`
  - `_process_tool_call` (method, line 438) `def _process_tool_call(self, tool_call)`
  - `__init__` (method, line 502) `def __init__(self, script_path)`
  - `_load_shell` (method, line 509) `def _load_shell(self)`
  - `execute_command` (method, line 532) `def execute_command(self, command)`
  - `get_commands_summary` (method, line 571) `def get_commands_summary(self)`
  - `__init__` (method, line 579) `def __init__(self, provider, mode, debug, script_path)`
  - `_load_model` (method, line 591) `def _load_model(self)`
  - `_setup_agent` (method, line 606) `def _setup_agent(self)`
  - `process_request` (method, line 634) `def process_request(self, user_input)`
  - `target` (function, line 539) `def target()`
  - `make_executor` (function, line 247) `def make_executor(cmd_name)`
  - `wrapper` (function, line 248) `def wrapper(command)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ai_model.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/boundary.py)
- Imported by: [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_agent.py), [`modules/vulnbot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/vulnbot.py), [`tests/test_lazy_streaming.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_streaming.py)

## modules/ai_exploit_chain.py
- Doc: AI-Driven Exploit Chaining Engine.
- Layer: utility
- Language: py
- Symbols:
  - `ExploitChainContext` (class, line 200) `class ExploitChainContext`
  - `AIExploitChainer` (class, line 224) `class AIExploitChainer`
  - `__init__` (method, line 236) `def __init__(self)`
  - `reason` (method, line 262) `def reason(self, context)`
  - `evaluate_failure` (method, line 283) `def evaluate_failure(result)`
  - `select_next_strategy` (method, line 295) `def select_next_strategy(self, context)`
  - `estimate_confidence` (method, line 326) `def estimate_confidence(self, strategy, profile)`
  - `build_chain_plan` (method, line 368) `def build_chain_plan(self, context)`
  - `adapt_chain` (method, line 405) `def adapt_chain(self, context, new_info)`
  - `_ensure` (method, line 464) `def _ensure(context, strategy)`
  - `_parse_shell_hints` (method, line 469) `def _parse_shell_hints(self, output, context)`
- Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/autonomous_exploit_engine.py)
- Imported by: [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pwn.py), [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mediation/engine_mediator.py), [`skills/mcp_tools/exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploit_chain.py), [`tests/test_engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_engine_mediator.py)

## modules/ai_fallback.py
- Doc: LazyOwn AI Fallback Chain
- Layer: utility
- Language: py
- Symbols:
  - `AIResult` (class, line 106) `class AIResult`
  - `_ollama_available` (function, line 116) `def _ollama_available()`
  - `_best_ollama_model` (function, line 124) `def _best_ollama_model()`
  - `_ollama_call` (function, line 151) `def _ollama_call(model, system, user, max_tokens, temperature)`
  - `_is_quota_error` (function, line 195) `def _is_quota_error(exc)`
  - `_groq_call` (function, line 200) `def _groq_call(api_key, system, user, max_tokens, temperature)`
  - `_toposwarm_call` (function, line 237) `def _toposwarm_call(prompt, system)`
  - `_chain_groq_attempted` (function, line 261) `def _chain_groq_attempted(result)`
  - `call` (function, line 274) `def call(prompt, system, api_key, max_tokens, temperature)`
  - `_fallback_warning` (function, line 350) `def _fallback_warning(orch)`
  - `_summarize_attempts` (function, line 355) `def _summarize_attempts(orch)`
  - `_total_failure_result` (function, line 360) `def _total_failure_result(orch, local_error)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_orchestrator.py), [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/toposwarm_bridge.py)
- Imported by: [`modules/timeline_narrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/timeline_narrator.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_llm_orchestrator.py)

## modules/ai_model.py
- Doc: Concrete language model backends for LazyOwn.
- Layer: business_logic
- Language: py
- Symbols:
  - `AIModel` (class, line 50) `class AIModel(ABC)`
  - `_LazyImporter` (class, line 102) `class _LazyImporter`
  - `GroqModel` (class, line 134) `class GroqModel(AIModel)`
  - `OllamaModel` (class, line 249) `class OllamaModel(AIModel)`
  - `LlamaCppModel` (class, line 318) `class LlamaCppModel(AIModel)`
  - `OpenAIModel` (class, line 439) `class OpenAIModel(AIModel)`
  - `AnthropicModel` (class, line 498) `class AnthropicModel(AIModel)`
  - `DeepSeekModel` (class, line 554) `class DeepSeekModel(AIModel)`
  - `OpenCodeModel` (class, line 617) `class OpenCodeModel(AIModel)`
  - `generate` (method, line 61) `def generate(self, prompt)`
  - `stream_generate` (method, line 65) `def stream_generate(self, prompt)`
  - `complete` (method, line 68) `def complete(self, system, user, max_tokens, temperature)`
  - `groq` (method, line 110) `def groq(cls)`
  - `openai` (method, line 118) `def openai(cls)`
  - `anthropic` (method, line 126) `def anthropic(cls)`
  - `__init__` (method, line 142) `def __init__(self, api_key, model)`
  - `_model_chain` (method, line 146) `def _model_chain(self)`
  - `generate` (method, line 160) `def generate(self, prompt)`
  - `stream_generate` (method, line 188) `def stream_generate(self, prompt)`
  - `complete` (method, line 221) `def complete(self, system, user, max_tokens, temperature)`
  - `__init__` (method, line 257) `def __init__(self, model, host)`
  - `generate` (method, line 265) `def generate(self, prompt)`
  - `stream_generate` (method, line 286) `def stream_generate(self, prompt)`
  - `__init__` (method, line 329) `def __init__(self, model, host)`
  - `_chat` (method, line 346) `def _chat(self, messages, max_tokens, stream)`
  - `generate` (method, line 367) `def generate(self, prompt)`
  - `stream_generate` (method, line 387) `def stream_generate(self, prompt)`
  - `complete` (method, line 418) `def complete(self, system, user, max_tokens, temperature)`
  - `__init__` (method, line 445) `def __init__(self, api_key, model)`
  - `generate` (method, line 449) `def generate(self, prompt)`
  - `stream_generate` (method, line 460) `def stream_generate(self, prompt)`
  - `complete` (method, line 475) `def complete(self, system, user, max_tokens, temperature)`
  - `__init__` (method, line 504) `def __init__(self, api_key, model)`
  - `generate` (method, line 508) `def generate(self, prompt)`
  - `stream_generate` (method, line 520) `def stream_generate(self, prompt)`
  - `complete` (method, line 534) `def complete(self, system, user, max_tokens, temperature)`
  - `__init__` (method, line 561) `def __init__(self, api_key, model)`
  - `generate` (method, line 568) `def generate(self, prompt)`
  - `stream_generate` (method, line 579) `def stream_generate(self, prompt)`
  - `complete` (method, line 594) `def complete(self, system, user, max_tokens, temperature)`
  - `__init__` (method, line 627) `def __init__(self, api_key, model, base_url)`
  - `generate` (method, line 640) `def generate(self, prompt)`
  - `stream_generate` (method, line 651) `def stream_generate(self, prompt)`
  - `complete` (method, line 666) `def complete(self, system, user, max_tokens, temperature)`
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py)
- Imported by: [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/contrib/legacy/lazyllmchat.py), [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/agent_runner.py), [`modules/llm_client.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_client.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`modules/vulnbot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/vulnbot.py), [`modules/yaml_generator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/yaml_generator.py)

## modules/amsi.c
- Doc: ¡Gracias a Saad!
- Layer: utility
- Language: c
- Symbols:
  - `LoadNtFunctions` (function, line 38) `void LoadNtFunctions()`
  - `AMS1patch_OpenSession_jne` (function, line 66) `void AMS1patch_OpenSession_jne(HANDLE hproc)`
  - `AMS1patch_OpenSession_ret` (function, line 116) `void AMS1patch_OpenSession_ret(HANDLE hproc)`
  - `AMS1patch_ScanBuffer_ret` (function, line 166) `void AMS1patch_ScanBuffer_ret(HANDLE hproc)`
  - `AMS1patch_RastaMouse` (function, line 215) `void AMS1patch_RastaMouse(HANDLE hproc)`
  - `AMS1patch_E_ACCESSDENIED` (function, line 274) `void AMS1patch_E_ACCESSDENIED(HANDLE hproc)`
  - `AMS1patch_E_HANDLE` (function, line 326) `void AMS1patch_E_HANDLE(HANDLE hproc)`
  - `AMS1patch_E_OUTOFMEMORY` (function, line 378) `void AMS1patch_E_OUTOFMEMORY(HANDLE hproc)`
  - `main` (function, line 428) `int main(int argc, char** argv)`
  - `NT_SUCCESS` (macro, line 11) `#define NT_SUCCESS(Status)`

## modules/amt_auth_bypass.py
- Layer: utility
- Language: py
- Symbols:
  - `start` (function, line 4) `def start()`
  - `BlankAuthResponse` (class, line 8) `class BlankAuthResponse`
  - `request` (method, line 11) `def request(self, flow)`

## modules/apt_playbooks.py
- Doc: APT Playbook Engine — map public APT reports to executable Atomic Red Team chains.
- Layer: utility
- Language: py
- Symbols:
  - `AtomicTestRef` (class, line 41) `class AtomicTestRef`
  - `CalderaAbilityRef` (class, line 48) `class CalderaAbilityRef`
  - `PlaybookAction` (class, line 65) `class PlaybookAction`
  - `_actions_from_raw` (function, line 88) `def _actions_from_raw(raw)`
  - `PhaseStep` (class, line 116) `class PhaseStep`
  - `AptPlaybook` (class, line 128) `class AptPlaybook`
  - `AptPlaybookEngine` (class, line 176) `class AptPlaybookEngine`
  - `from_dict` (method, line 137) `def from_dict(cls, data)`
  - `to_summary` (method, line 163) `def to_summary(self)`
  - `__init__` (method, line 179) `def __init__(self, playbook_dir)`
  - `_load_all` (method, line 184) `def _load_all(self)`
  - `list_playbooks` (method, line 196) `def list_playbooks(self)`
  - `get` (method, line 199) `def get(self, name)`
  - `validate` (method, line 203) `def validate(self, pb, atomic_path)`
  - `_build_atomic_index` (method, line 264) `def _build_atomic_index(self, atomic_yaml_path)`
  - `generate_attack_plan` (method, line 278) `def generate_attack_plan(self, pb, output_path)`
  - `report_json` (method, line 295) `def report_json(self, pb, output_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_resolver.py)
- Imported by: [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/apt_chain_support.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/orchestrator_assets_tabs.py), [`modules/beacon_kinds.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_kinds.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/emulation_runner.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/operation.py), [`modules/playbook_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_chain.py), [`modules/selection/playbook.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/selection/playbook.py), [`tests/test_atomic_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_loop.py), [`tests/test_emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_emulation_runner.py), [`tests/test_playbook_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_playbook_chain.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selectors_capabilities.py)

## modules/askpass.py
- Doc: Graphical sudo askpass helpers for desktop sudo prompts.
- Layer: utility
- Language: py
- Symbols:
  - `display_available` (function, line 24) `def display_available()`
  - `find_native_askpass` (function, line 36) `def find_native_askpass()`
  - `create_zenity_askpass` (function, line 65) `def create_zenity_askpass()`
  - `graphical_askpass_path` (function, line 96) `def graphical_askpass_path()`
  - `graphical_sudo_available` (function, line 116) `def graphical_sudo_available()`
  - `graphical_sudo_env` (function, line 125) `def graphical_sudo_env()`
  - `sudo_graphical_requested` (function, line 138) `def sudo_graphical_requested(payload)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py)
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`tests/test_askpass.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_askpass.py)

## modules/asset_graph.py
- Doc: Campaign scope coverage query for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `coverage_for` (function, line 12) `def coverage_for(db, workspace_id, scope)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py)

## modules/atomic_cli.py
- Doc: Non-interactive, agent-safe implementation for atomic_tests / atomic_gen.
- Layer: utility
- Language: py
- Symbols:
  - `default_platform_for_target` (function, line 39) `def default_platform_for_target(params)`
  - `parse_atomic_line` (function, line 64) `def parse_atomic_line(line)`
  - `_resolver` (function, line 152) `def _resolver()`
  - `_print` (function, line 159) `def _print(shell, text)`
  - `_warn` (function, line 170) `def _warn(text)`
  - `_is_autonomous` (function, line 179) `def _is_autonomous()`
  - `_wants_interactive` (function, line 197) `def _wants_interactive(non_interactive)`
  - `_safe_copy` (function, line 202) `def _safe_copy(text)`
  - `_load_credentials` (function, line 217) `def _load_credentials(params, non_interactive)`
  - `_prompt_choice` (function, line 243) `def _prompt_choice(count, prompt, non_interactive)`
  - `run_atomic_tests` (function, line 257) `def run_atomic_tests(params, line, shell)`
  - `_sanitized_script_name` (function, line 464) `def _sanitized_script_name(test_id, extension)`
  - `run_atomic_gen` (function, line 470) `def run_atomic_gen(params, line, shell)`
- Depends on: [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/autonomous.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/prompt.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_resolver.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/lazy_osinfer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_osinfer.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`tests/test_atomic_headless.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_headless.py), [`tests/test_atomic_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_loop.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_handoff.py)

## modules/atomic_enricher.py
- Doc: — Enrich techniques.parquet with structured derived columns.
- Layer: utility
- Language: py
- Symbols:
  - `_parse_platforms` (function, line 122) `def _parse_platforms(raw)`
  - `_parse_scope` (function, line 135) `def _parse_scope(name)`
  - `_parse_complexity` (function, line 142) `def _parse_complexity(command)`
  - `_parse_keyword_tags` (function, line 152) `def _parse_keyword_tags(name, description)`
  - `_tactic_prefix` (function, line 164) `def _tactic_prefix(mitre_id)`
  - `enrich` (function, line 173) `def enrich(force)`
  - `_to_pylist` (function, line 204) `def _to_pylist(val)`
  - `load_enriched` (function, line 215) `def load_enriched()`
  - `query_atomic` (function, line 232) `def query_atomic(keyword, mitre_id, platform, scope, has_prereqs, complexity, limit, include_command)`
- Imported by: [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_groq_agents.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py), [`skills/mcp_tools/atomic_resolve.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_resolve.py), [`skills/mcp_tools/atomic_search.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_search.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_modules.py)

## modules/atomic_exploit_bridge.py
- Doc: Atomic exploit catalogue bridge — one YAML per exploit under ``exploits/``.
- Layer: utility
- Language: py
- Symbols:
  - `auto` (function, line 98) `def auto(target, lhost, max_attempts, stop_on_shell, task_id, exploits_dir, scan_dir)`
  - `emulate` (function, line 202) `def emulate(target, techniques, playbook, platform, lhost, per_technique, exploits_dir, scan_dir, include_manual...`
  - `record_outcome` (function, line 236) `def record_outcome(spec, target, shell, output, task_id, intent_id, surfaces_dir, port, service, product, version...`
  - `main` (function, line 324) `def main()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/atomic_exploit/evidence.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/evidence.py), [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/executor.py), [`modules/atomic_exploit/parser.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/parser.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/session_manager.py), [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_surfaces.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/emulation_runner.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`modules/ad_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ad_gym.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_agent.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/emulation_runner.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/execution.py), [`modules/exploit_engine/matching.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/matching.py), [`modules/exploit_engine/outcomes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/outcomes.py), [`modules/lazy_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_fallback.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/daemon_reward.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/daemon_reward.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/engine_verdict.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_ai_bridge.py), [`modules/metasploitable_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/metasploitable_gym.py), [`modules/shell_session_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/shell_session_store.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/winbox_gym.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/atomic_clean.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_clean.py), [`skills/mcp_tools/atomic_shell.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_shell.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_exploit_bridge.py), [`tests/test_c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_surfaces.py), [`tests/test_emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_emulation_runner.py), [`tests/test_exploit_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_exploit_fingerprint.py), [`tests/test_gym_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_gym_cli.py), [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_handoff.py), [`tests/test_loop_idempotent_retest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_idempotent_retest.py), [`tests/test_loop_scan_banner_guard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_scan_banner_guard.py), [`tests/test_metasploitable_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_metasploitable_gym.py), [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_outcome_bus.py), [`tests/test_php2shell_poc_addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_poc_addons.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_t0027_regressions.py)

## modules/atomic_resolver.py
- Doc: Central MITRE ATT&CK <-> Atomic Red Team translator.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_mitre_id` (function, line 66) `def normalize_mitre_id(raw)`
  - `is_mitre_id` (function, line 84) `def is_mitre_id(raw)`
  - `normalize_guid` (function, line 93) `def normalize_guid(raw)`
  - `is_guid` (function, line 109) `def is_guid(raw)`
  - `normalize_platform` (function, line 118) `def normalize_platform(raw)`
  - `AtomicTest` (class, line 131) `class AtomicTest`
  - `_safe_yaml_files` (function, line 171) `def _safe_yaml_files(atomics_dir)`
  - `_test_from_raw` (function, line 192) `def _test_from_raw(test, mitre_id)`
  - `AtomicResolver` (class, line 219) `class AtomicResolver`
  - `get_resolver` (function, line 483) `def get_resolver(atomics_dir)`
  - `resolve_technique` (function, line 491) `def resolve_technique(mitre_id, platform, atomics_dir)`
  - `resolve_chain` (function, line 501) `def resolve_chain(techniques, platform, atomics_dir)`
  - `build_variables` (function, line 511) `def build_variables(test, rhost, domain, rport, username, password)`
  - `render_command` (function, line 547) `def render_command(template, variables)`
  - `technique_env_override` (function, line 555) `def technique_env_override()`
  - `mitre_url` (method, line 147) `def mitre_url(self)`
  - `to_dict` (method, line 151) `def to_dict(self)`
  - `__init__` (method, line 226) `def __init__(self, atomics_dir)`
  - `available` (method, line 233) `def available(self)`
  - `ensure_repo` (method, line 237) `def ensure_repo(self)`
  - `build_index` (method, line 265) `def build_index(self, force)`
  - `_build_parquet_index` (method, line 307) `def _build_parquet_index(self)`
  - `guids_for_technique` (method, line 364) `def guids_for_technique(self, mitre_id)`
  - `get_by_guid` (method, line 370) `def get_by_guid(self, guid)`
  - `list_for_technique` (method, line 376) `def list_for_technique(self, mitre_id, platform)`
  - `resolve` (method, line 393) `def resolve(self, query, platform)`
  - `chain` (method, line 439) `def chain(self, techniques, platform, first_match_only)`
  - `stats` (method, line 474) `def stats(self)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_exec.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/command_and_control.py), [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/apt_playbooks.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_cli.py), [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/emulation_runner.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ttpscope_bridge.py), [`skills/mcp_tools/atomic_resolve.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_resolve.py), [`skills/mcp_tools/ttp_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/ttp_chain.py), [`tests/test_atomic_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_loop.py), [`tests/test_atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_resolver.py)

## modules/attack_surface3d.py
- Doc: Attack-surface 3D intel module: C2-centred campaign graph.
- Layer: utility
- Language: py
- Symbols:
  - `_family_color` (function, line 112) `def _family_color(name)`
  - `_pagerank` (function, line 123) `def _pagerank(ids, pairs, alpha, max_iter, tol)`
  - `_host_of` (function, line 153) `def _host_of(node)`
  - `build_attack_graph` (function, line 159) `def build_attack_graph(sessions_dir, payload_path, est_cap)`
  - `_intel_id_map` (function, line 411) `def _intel_id_map(intel, key_to_id)`
  - `_doc` (function, line 423) `def _doc(node)`
  - `_symbols` (function, line 447) `def _symbols(node)`
  - `_enrich` (function, line 475) `def _enrich(nodes, edges)`
  - `refresh_summary` (function, line 615) `def refresh_summary(graph, sessions_dir)`
  - `add_edge` (function, line 167) `def add_edge(src, dst, kind, evidence, weight, color)`
  - `tag` (function, line 189) `def tag(nid, source)`
- Depends on: [`cli/surface_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/surface_graph.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/estorides_fusion.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/finding_lifecycle.py), [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intel_fusion.py)
- Imported by: [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/surface.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`modules/sinks/attack_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/attack_graph.py), [`tests/test_attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_attack_surface3d.py), [`tests/test_world_graph.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_world_graph.py)

## modules/auto_loop_memory.py
- Doc: Persistent memory for the auto loop.
- Layer: utility
- Language: py
- Symbols:
  - `PendingDecision` (class, line 45) `class PendingDecision`
  - `FailureMemory` (class, line 53) `class FailureMemory`
  - `DecisionPersistence` (class, line 213) `class DecisionPersistence`
  - `__init__` (method, line 56) `def __init__(self, filepath)`
  - `path` (method, line 63) `def path(self)`
  - `make_key` (method, line 68) `def make_key(target, category, command)`
  - `base_of` (method, line 75) `def base_of(command)`
  - `record_failure` (method, line 79) `def record_failure(self, target, category, command)`
  - `failure_count` (method, line 89) `def failure_count(self, target, category, command)`
  - `count_for_base` (method, line 94) `def count_for_base(self, target, base_command)`
  - `veto_base` (method, line 105) `def veto_base(self, target, base_command)`
  - `is_blocked` (method, line 115) `def is_blocked(self, target, base_command, bonus_key)`
  - `failure_count_strict` (method, line 123) `def failure_count_strict(self, target, key)`
  - `blocked_bases` (method, line 128) `def blocked_bases(self, target)`
  - `clear_target` (method, line 140) `def clear_target(self, target)`
  - `sanctioned_bases` (method, line 146) `def sanctioned_bases(self, target)`
  - `_trim` (method, line 161) `def _trim(self)`
  - `save` (method, line 168) `def save(self)`
  - `_load` (method, line 187) `def _load(self)`
  - `__init__` (method, line 216) `def __init__(self, filepath)`
  - `push` (method, line 221) `def push(self, command, reason)`
  - `pop` (method, line 230) `def pop(self)`
  - `peek` (method, line 238) `def peek(self)`
  - `__len__` (method, line 242) `def __len__(self)`
  - `save` (method, line 245) `def save(self)`
  - `_load` (method, line 259) `def _load(self)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/worker_memory.py), [`tests/test_auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_loop_memory.py), [`tests/test_failure_memory_veto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_failure_memory_veto.py)


Next: [KB_modules_p2.md](Agent-KB_modules_p2)
