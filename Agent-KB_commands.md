# Subsystem: commands (page 1 of 5)
Pages: [KB_commands.md](Agent-KB_commands), [KB_commands_p2.md](Agent-KB_commands_p2), [KB_commands_p3.md](Agent-KB_commands_p3), [KB_commands_p4.md](Agent-KB_commands_p4), [KB_commands_p5.md](Agent-KB_commands_p5)

## cli/commands/__init__.py
- Doc: Phase-scoped CommandSet modules.
- Layer: utility
- Language: py
- Imported by: [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_improvements_spec.py)

## cli/commands/_base.py
- Doc: Base class for phase-scoped ``CommandSet`` modules.
- Layer: utility
- Language: py
- Symbols:
  - `extract_flag` (function, line 36) `def extract_flag(args, flag)`
  - `LazyOwnCommandSet` (class, line 53) `class LazyOwnCommandSet(CommandSet)`
  - `_resolve_shell` (method, line 67) `def _resolve_shell(self)`
  - `headless` (method, line 88) `def headless(self)`
  - `ask` (method, line 101) `def ask(self, label, default)`
  - `params` (method, line 129) `def params(self)`
  - `payload` (method, line 140) `def payload(self)`
  - `__getattr__` (method, line 153) `def __getattr__(self, name)`
  - `__setattr__` (method, line 205) `def __setattr__(self, name, value)`
- Depends on: [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/autonomous.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py)
- Imported by: [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py), [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/active_directory.py), [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py), [`cli/commands/android.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py), [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py), [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py), [`cli/commands/apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/apt_distil.py), [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/audit.py), [`cli/commands/automation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/automation.py), [`cli/commands/beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py), [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bitm.py), [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py), [`cli/commands/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/browser_sync.py), [`cli/commands/c2_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/c2_profile.py), [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/c2_session.py), [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/caldera.py), [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/campaign.py), [`cli/commands/capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/capabilities.py), [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/catalog.py), [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cicd.py), [`cli/commands/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cli_auth.py), [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud.py), [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud_attacks.py), [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/collaboration.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/containers.py), [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cred.py), [`cli/commands/crystal_ball.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/crystal_ball.py), [`cli/commands/cve_local.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cve_local.py), [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/daemon_ctl.py), [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/database.py), [`cli/commands/deception.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/deception.py), [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/defaults.py), [`cli/commands/demo.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/demo.py), [`cli/commands/diagnostics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/diagnostics.py), [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dns_exfil.py), [`cli/commands/dpapi.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dpapi.py), [`cli/commands/edr.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/edr.py), [`cli/commands/edr_detect.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/edr_detect.py), [`cli/commands/encoding.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/encoding.py), [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py), [`cli/commands/estorides.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/estorides.py), [`cli/commands/evasive_payload.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/evasive_payload.py), [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py), [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploit.py), [`cli/commands/exploitdb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploitdb.py), [`cli/commands/exploitgym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploitgym.py), [`cli/commands/exposure_autofire.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exposure_autofire.py), [`cli/commands/exposure_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exposure_intel.py), [`cli/commands/exposure_inventory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exposure_inventory.py), [`cli/commands/exposure_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exposure_sentinel.py), [`cli/commands/exposure_timeline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exposure_timeline.py), [`cli/commands/feeds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/feeds.py), [`cli/commands/golden_paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/golden_paths.py), [`cli/commands/gym_matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/gym_matrix.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py), [`cli/commands/infra.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/infra.py), [`cli/commands/lab.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lab.py), [`cli/commands/lateral.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lateral.py), [`cli/commands/lazy_adaptive.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_adaptive.py), [`cli/commands/lazy_creds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_creds.py), [`cli/commands/lazy_dorks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_dorks.py), [`cli/commands/lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_hebb.py), [`cli/commands/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_oob.py), [`cli/commands/lazy_passgen.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_passgen.py), [`cli/commands/lazy_poc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazy_poc.py), [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyloop.py), [`cli/commands/lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazymode.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`cli/commands/loop_audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/loop_audit.py), [`cli/commands/marketplace.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/marketplace.py), [`cli/commands/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/masquerade.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mcp_bridge.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py), [`cli/commands/mitre_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mitre_coverage.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/mobile_macos.py), [`cli/commands/module_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/module_manager.py), [`cli/commands/netattack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/netattack.py), [`cli/commands/nethelpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/nethelpers.py), [`cli/commands/opsec_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/opsec_cleanup.py), [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/orchestration.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py), [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/payload_arsenal.py), [`cli/commands/payload_generation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/payload_generation.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/persist.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/phishing_wizard.py), [`cli/commands/pivoting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pivoting.py), [`cli/commands/postexp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/postexp.py), [`cli/commands/privilege_escalation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/privilege_escalation.py), [`cli/commands/prompt_packs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/prompt_packs.py), [`cli/commands/purple_team.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/purple_team.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`cli/commands/scan.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/scan.py), [`cli/commands/scopesentry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/scopesentry.py), [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/security.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/session_ops.py), [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/shellsys.py), [`cli/commands/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/sidequest.py), [`cli/commands/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/sleep_obfuscation.py), [`cli/commands/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/socks_proxy.py), [`cli/commands/supply_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/supply_chain.py), [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/surface.py), [`cli/commands/ux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ux.py), [`cli/commands/verb_admin.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/verb_admin.py), [`cli/commands/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/voidbox_gym.py), [`cli/commands/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/winbox_gym.py), [`tests/test_cli_command_sets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_command_sets.py), [`tests/test_command_set_migration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_set_migration.py), [`tests/test_daemon_ctl_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_daemon_ctl_command_set.py), [`tests/test_encoding_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_encoding_command_set.py), [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py), [`tests/test_nethelpers_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_nethelpers_command_set.py), [`tests/test_prompt_refresh.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_prompt_refresh.py), [`tests/test_session_ops_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_ops_command_set.py), [`tests/test_shellsys_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shellsys_command_set.py)

## cli/commands/_dormancy.py
- Doc: Dormancy marker for incrementally migrated command sets.
- Layer: utility
- Language: py
- Symbols:
  - `PendingCommandSet` (class, line 30) `class PendingCommandSet(LazyOwnCommandSet)`
  - `is_pending` (function, line 52) `def is_pending(cs_class)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)
- Imported by: [`tests/test_command_set_migration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_set_migration.py), [`tests/test_daemon_ctl_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_daemon_ctl_command_set.py), [`tests/test_encoding_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_encoding_command_set.py), [`tests/test_exploitdb_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploitdb_command_set.py), [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_improvements_spec.py), [`tests/test_nethelpers_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_nethelpers_command_set.py), [`tests/test_session_ops_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_ops_command_set.py), [`tests/test_shellsys_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_shellsys_command_set.py)

## cli/commands/active_directory.py
- Doc: Active Directory attack commands — Kerberos, tickets, delegation, DACL, GPO, kerberoasting.
- Layer: utility
- Language: py
- Symbols:
  - `ActiveDirectoryCommandSet` (class, line 22) `class ActiveDirectoryCommandSet(LazyOwnCommandSet)`
  - `do_kerberos_ticket` (method, line 28) `def do_kerberos_ticket(self, line)`
  - `do_delegation_enum` (method, line 169) `def do_delegation_enum(self, line)`
  - `do_delegation_attack` (method, line 205) `def do_delegation_attack(self, line)`
  - `do_dacl_abuse` (method, line 229) `def do_dacl_abuse(self, line)`
  - `do_gpo_abuse` (method, line 263) `def do_gpo_abuse(self, line)`
  - `do_kerberoast` (method, line 307) `def do_kerberoast(self, line)`
  - `do_adcs_esc` (method, line 354) `def do_adcs_esc(self, line)`
  - `do_adcs_request` (method, line 374) `def do_adcs_request(self, line)`
  - `do_kerberos_build` (method, line 462) `def do_kerberos_build(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py), [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/adcs_attacks.py), [`modules/dacl_abuse.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dacl_abuse.py), [`modules/delegation_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/delegation_attacks.py), [`modules/gpo_abuse.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gpo_abuse.py), [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/kerberoasting.py), [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/kerberos_core.py), [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/kerberos_tickets.py)
- Imported by: [`tests/test_wired_orphans.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_wired_orphans.py)

## cli/commands/ai.py
- Doc: Artificial Intelligence command set.
- Layer: utility
- Language: py
- Symbols:
  - `AiCommandSet` (class, line 74) `class AiCommandSet(LazyOwnCommandSet)`
  - `do_bedrock_gateway` (method, line 81) `def do_bedrock_gateway(self, line)`
  - `do_ask` (method, line 120) `def do_ask(self, line)`
  - `do_groq` (method, line 208) `def do_groq(self, line)`
  - `do_poolcheck` (method, line 239) `def do_poolcheck(self, line)`
  - `do_ai_playbook` (method, line 296) `def do_ai_playbook(self, line)`
  - `do_ai_toggle` (method, line 403) `def do_ai_toggle(self, _arg)`
  - `do_llm_budget` (method, line 420) `def do_llm_budget(self, line)`
  - `_serve` (function, line 262) `def _serve(member_id, backend_name, text)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/confirm.py), [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py), [`modules/bedrock_gateway.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bedrock_gateway.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py), [`modules/llm_adapter.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_adapter.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py), [`modules/llm_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_prompts.py), [`modules/llm_yaml_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_yaml_repair.py), [`modules/sidequestion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sidequestion.py)
- Imported by: [`tests/test_ai_commands_llm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ai_commands_llm.py)

## cli/commands/android.py
- Doc: Android Debug Bridge commands.
- Layer: utility
- Language: py
- Symbols:
  - `AndroidCommandSet` (class, line 23) `class AndroidCommandSet(LazyOwnCommandSet)`
  - `do_adb` (method, line 30) `def do_adb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`modules/adb_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/adb_surface.py)
- Imported by: [`tests/test_adb_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_adb_surface.py)

## cli/commands/anti_forensics.py
- Doc: Anti-Forensics command set.
- Layer: utility
- Language: py
- Symbols:
  - `AntiForensicsCommandSet` (class, line 32) `class AntiForensicsCommandSet(LazyOwnCommandSet)`
  - `do_wipe_logs` (method, line 39) `def do_wipe_logs(self, line)`
  - `do_wipe_timeline` (method, line 104) `def do_wipe_timeline(self, line)`
  - `do_shred` (method, line 151) `def do_shred(self, line)`
  - `do_wipe_free` (method, line 206) `def do_wipe_free(self, line)`
  - `do_clean_ad` (method, line 243) `def do_clean_ad(self, line)`
  - `do_cover_tracks` (method, line 304) `def do_cover_tracks(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/confirm.py), [`cli/output_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/output_mode.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)

## cli/commands/applocker_bypass.py
- Doc: AppLocker and WDAC bypass command set.
- Layer: utility
- Language: py
- Symbols:
  - `AppLockerBypassCommandSet` (class, line 99) `class AppLockerBypassCommandSet(LazyOwnCommandSet)`
  - `_get_lh` (method, line 105) `def _get_lh(self)`
  - `do_applocker_installutil` (method, line 109) `def do_applocker_installutil(self, line)`
  - `do_applocker_msbuild` (method, line 146) `def do_applocker_msbuild(self, line)`
  - `do_applocker_regsvcs` (method, line 173) `def do_applocker_regsvcs(self, line)`
  - `do_applocker_csc` (method, line 209) `def do_applocker_csc(self, line)`
  - `do_applocker_mshta` (method, line 240) `def do_applocker_mshta(self, line)`
  - `do_applocker_rundll32` (method, line 269) `def do_applocker_rundll32(self, line)`
  - `do_applocker_presentation` (method, line 298) `def do_applocker_presentation(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)

## cli/commands/apt_distil.py
- Doc: apt_distil CommandSet: scenario experience, EDR feedback and gym epochs.
- Layer: utility
- Language: py
- Symbols:
  - `AptDistilCommandSet` (class, line 14) `class AptDistilCommandSet(LazyOwnCommandSet)`
  - `do_apt_distil` (method, line 21) `def do_apt_distil(self, line)`
  - `_task_id` (method, line 62) `def _task_id(self, args)`
  - `_ingest` (method, line 71) `def _ingest(self, args)`
  - `_stats` (method, line 87) `def _stats(self, args)`
  - `_block` (method, line 107) `def _block(self, args)`
  - `_scan` (method, line 117) `def _scan(self, args)`
  - `_edr` (method, line 153) `def _edr(self, args)`
  - `_epochs` (method, line 174) `def _epochs(self, args)`
  - `_clear` (method, line 205) `def _clear(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/apt_distil/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/__init__.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## cli/commands/audit.py
- Doc: Audit-mode CommandSet: fuzzy finder, forms, status tail, transcript grep.
- Layer: utility
- Language: py
- Symbols:
  - `AuditCommandSet` (class, line 107) `class AuditCommandSet(LazyOwnCommandSet)`
  - `collect_hygiene_findings` (function, line 349) `def collect_hygiene_findings(payload)`
  - `_read_credentials` (function, line 394) `def _read_credentials(shell)`
  - `__init__` (method, line 116) `def __init__(self)`
  - `_ensure_fuzzy` (method, line 125) `def _ensure_fuzzy(self)`
  - `_ensure_completer` (method, line 132) `def _ensure_completer(self)`
  - `_ensure_transcript` (method, line 153) `def _ensure_transcript(self)`
  - `_ensure_hot_reloader` (method, line 160) `def _ensure_hot_reloader(self)`
  - `do_fz` (method, line 175) `def do_fz(self, statement)`
  - `do_form` (method, line 193) `def do_form(self, statement)`
  - `do_status_tail` (method, line 211) `def do_status_tail(self, statement)`
  - `do_grep_log` (method, line 249) `def do_grep_log(self, statement)`
  - `do_reload_addons` (method, line 278) `def do_reload_addons(self, _statement)`
  - `do_audit_complete_keys` (method, line 303) `def do_audit_complete_keys(self, statement)`
  - `do_hygiene_audit` (method, line 319) `def do_hygiene_audit(self, statement)`
  - `_truthy` (function, line 360) `def _truthy(raw)`
- Depends on: [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)
- Imported by: [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_audit_remediation.py), [`tests/test_cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_enhancements.py)

## cli/commands/automation.py
- Doc: Automation command set — credential reuse, conditional hooks, operator profiles.
- Layer: utility
- Language: py
- Symbols:
  - `AutomationCommandSet` (class, line 17) `class AutomationCommandSet(LazyOwnCommandSet)`
  - `do_cred_reuse` (method, line 24) `def do_cred_reuse(self, line)`
  - `do_cred_mark_failed` (method, line 57) `def do_cred_mark_failed(self, line)`
  - `do_hooks_list` (method, line 78) `def do_hooks_list(self, line)`
  - `do_hooks_enable` (method, line 101) `def do_hooks_enable(self, line)`
  - `do_hooks_add` (method, line 129) `def do_hooks_add(self, line)`
  - `do_hooks_remove` (method, line 150) `def do_hooks_remove(self, line)`
  - `do_hooks_fire` (method, line 172) `def do_hooks_fire(self, line)`
  - `do_operators` (method, line 202) `def do_operators(self, line)`
  - `do_operator_create` (method, line 229) `def do_operator_create(self, line)`
  - `do_operator_load` (method, line 264) `def do_operator_load(self, line)`
  - `do_operator_delete` (method, line 292) `def do_operator_delete(self, line)`
  - `do_hooks` (method, line 314) `def do_hooks(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/categories.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/conditional_hooks.py), [`modules/credential_reuse.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/credential_reuse.py), [`modules/operator_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operator_profiles.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/state_manager.py)

## cli/commands/beacon_mutation.py
- Doc: Mutation-engine CommandSet for Windows beacon recipes.
- Layer: utility
- Language: py
- Symbols:
  - `matrix_rows` (function, line 33) `def matrix_rows(store, run_id)`
  - `BeaconMutationCommandSet` (class, line 38) `class BeaconMutationCommandSet(LazyOwnCommandSet)`
  - `_llm_complete` (method, line 44) `def _llm_complete(self, prompt, max_tokens)`
  - `do_beacon_mutate` (method, line 66) `def do_beacon_mutate(self, line)`
  - `_status` (method, line 136) `def _status(self, store)`
  - `_show` (method, line 149) `def _show(self, store, recipe_id)`
  - `_export` (method, line 156) `def _export(self, store, recipe_id, destination)`
  - `_matrix` (method, line 168) `def _matrix(self, store, args)`
  - `_matrix_caveats` (method, line 216) `def _matrix_caveats()`
  - `_run` (method, line 225) `def _run(self, rest)`
  - `_recipe_platform` (method, line 276) `def _recipe_platform(self, recipe_id, edr_name)`
  - `_resolve_target` (method, line 304) `def _resolve_target(self, selector, payload)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/beacon_mutation/matrix.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/matrix.py), [`modules/beacon_mutation/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/service.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- Imported by: [`tests/test_beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_mutation.py), [`tests/test_edr_targets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_edr_targets.py)

## cli/commands/bitm.py
- Doc: Browser-in-the-Middle CLI command set.
- Layer: utility
- Language: py
- Symbols:
  - `BitMCommandSet` (class, line 24) `class BitMCommandSet(LazyOwnCommandSet)`
  - `do_bitm` (method, line 31) `def do_bitm(self, line)`
  - `_bitm_start` (method, line 94) `def _bitm_start(self, args)`
  - `_bitm_stop` (method, line 168) `def _bitm_stop(self)`
  - `_bitm_status` (method, line 191) `def _bitm_status(self)`
  - `_bitm_inject` (method, line 214) `def _bitm_inject(self, args)`
  - `_bitm_harvest` (method, line 239) `def _bitm_harvest(self)`
  - `_bitm_cleanup` (method, line 257) `def _bitm_cleanup(self)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/bitm_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bitm_engine.py)

## cli/commands/bof_registry.py
- Doc: BOF marketplace CommandSet — Beacon Object File discovery, staging and delivery.
- Layer: utility
- Language: py
- Symbols:
  - `BofMarketplaceCommandSet` (class, line 44) `class BofMarketplaceCommandSet(LazyOwnCommandSet)`
  - `_ensure_staging_dir` (method, line 51) `def _ensure_staging_dir()`
  - `_stage_bof` (method, line 56) `def _stage_bof(self, bof_name)`
  - `do_bof_search` (method, line 87) `def do_bof_search(self, line)`
  - `do_bof_info` (method, line 108) `def do_bof_info(self, line)`
  - `do_bof_install` (method, line 143) `def do_bof_install(self, line)`
  - `do_bof_stage` (method, line 171) `def do_bof_stage(self, line)`
  - `do_bof_run` (method, line 191) `def do_bof_run(self, line)`
  - `do_bof_train` (method, line 248) `def do_bof_train(self, line)`
  - `do_bof_deploy` (method, line 310) `def do_bof_deploy(self, line)`
  - `do_bof_beacons` (method, line 359) `def do_bof_beacons(self, line)`
  - `do_bof_results` (method, line 378) `def do_bof_results(self, line)`
  - `do_bof_desktop` (method, line 410) `def do_bof_desktop(self, line)`
  - `do_bof_uninstall` (method, line 520) `def do_bof_uninstall(self, line)`
  - `do_bof_list` (method, line 542) `def do_bof_list(self, line)`
  - `do_bof_catalog` (method, line 574) `def do_bof_catalog(self, line)`
  - `_ensure_stage_token` (method, line 609) `def _ensure_stage_token(self)`
  - `_ensure_beacon_staged` (method, line 634) `def _ensure_beacon_staged(self)`
  - `_build_fileless_oneliner` (method, line 689) `def _build_fileless_oneliner(self, stage_token)`
  - `do_bsb_stage` (method, line 735) `def do_bsb_stage(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_config_builder.py), [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_history.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_registry.py)

## cli/commands/browser_sync.py
- Doc: BrowserSync shell commands: operator browser identity into the proxy.
- Layer: utility
- Language: py
- Symbols:
  - `BrowserSyncCommandSet` (class, line 13) `class BrowserSyncCommandSet(LazyOwnCommandSet)`
  - `do_browsersync` (method, line 20) `def do_browsersync(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/c2_profile.py
- Doc: C2 profile CommandSet — extended malleable C2 profiles (TLS, DNS, SMB, WS).
- Layer: utility
- Language: py
- Symbols:
  - `C2ProfileCommandSet` (class, line 18) `class C2ProfileCommandSet(LazyOwnCommandSet)`
  - `do_c2_profiles` (method, line 25) `def do_c2_profiles(self, line)`
  - `do_c2_tls` (method, line 50) `def do_c2_tls(self, line)`
  - `do_c2_dns` (method, line 69) `def do_c2_dns(self, line)`
  - `do_c2_rotate` (method, line 90) `def do_c2_rotate(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_profile_engine.py)

## cli/commands/c2_session.py
- Doc: C2 session CommandSet — headless server, agent deploy, exec, loot.
- Layer: utility
- Language: py
- Symbols:
  - `_creds_from_credentials_file` (function, line 27) `def _creds_from_credentials_file()`
  - `_creds_from_server_log` (function, line 36) `def _creds_from_server_log()`
  - `_cached_session_token` (function, line 61) `def _cached_session_token()`
  - `_credentials_work` (function, line 77) `def _credentials_work(srv, user, password)`
  - `_adopt_child_credentials` (function, line 122) `def _adopt_child_credentials(srv)`
  - `_lab_auth` (function, line 147) `def _lab_auth()`
  - `_fresh_lab_creds` (function, line 178) `def _fresh_lab_creds()`
  - `_token_cache_path` (function, line 189) `def _token_cache_path()`
  - `_exchange_c2_session_token` (function, line 198) `def _exchange_c2_session_token(user, password, port)`
  - `_server` (function, line 235) `def _server(user, password, port)`
  - `_tls_verify` (function, line 246) `def _tls_verify()`
  - `_issue` (function, line 274) `def _issue(client_id, command, auth, https_port)`
  - `C2SessionCommandSet` (class, line 309) `class C2SessionCommandSet(LazyOwnCommandSet)`
  - `do_c2_server` (method, line 316) `def do_c2_server(self, line)`
  - `do_c2_reboot` (method, line 367) `def do_c2_reboot(self, line)`
  - `do_c2_deploy` (method, line 451) `def do_c2_deploy(self, line)`
  - `do_c2_exec` (method, line 501) `def do_c2_exec(self, line)`
  - `do_c2token` (method, line 548) `def do_c2token(self, line)`
  - `do_c2_loot` (method, line 592) `def do_c2_loot(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_agent.py), [`modules/c2_client/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_client/__init__.py), [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_credentials.py), [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_surfaces.py)
- Imported by: [`tests/test_edr_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_edr_catalog.py)

## cli/commands/caldera.py
- Doc: Caldera-style command set — operation lifecycle, TTP coverage, and planner.
- Layer: utility
- Language: py
- Symbols:
  - `_service` (function, line 47) `def _service()`
  - `_resolve_manager` (function, line 52) `def _resolve_manager()`
  - `_resolve_coverage` (function, line 56) `def _resolve_coverage()`
  - `_resolve_planner` (function, line 60) `def _resolve_planner(shell)`
  - `CalderaCommandSet` (class, line 67) `class CalderaCommandSet(LazyOwnCommandSet)`
  - `_shell` (method, line 73) `def _shell(self)`
  - `do_op_list` (method, line 81) `def do_op_list(self, line)`
  - `do_op_create` (method, line 97) `def do_op_create(self, line)`
  - `do_op_plan` (method, line 115) `def do_op_plan(self, line)`
  - `do_op_start` (method, line 138) `def do_op_start(self, line)`
  - `do_op_pause` (method, line 163) `def do_op_pause(self, line)`
  - `do_op_resume` (method, line 180) `def do_op_resume(self, line)`
  - `do_op_stop` (method, line 197) `def do_op_stop(self, line)`
  - `do_op_status` (method, line 214) `def do_op_status(self, line)`
  - `do_op_timeline` (method, line 246) `def do_op_timeline(self, line)`
  - `do_op_report` (method, line 269) `def do_op_report(self, line)`
  - `do_ttp_matrix` (method, line 287) `def do_ttp_matrix(self, line)`
  - `do_ttp_rebuild` (method, line 296) `def do_ttp_rebuild(self, line)`
  - `do_ttp_show` (method, line 306) `def do_ttp_show(self, line)`
  - `do_plan` (method, line 333) `def do_plan(self, line)`
  - `do_plan_detail` (method, line 361) `def do_plan_detail(self, line)`
  - `do_emulation_step` (method, line 388) `def do_emulation_step(self, line)`
  - `do_plan_apply` (method, line 434) `def do_plan_apply(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py), [`modules/emulation/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/facade.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py)

## cli/commands/campaign.py
- Doc: Campaign export/import commands — portable engagement packages.
- Layer: utility
- Language: py
- Symbols:
  - `CampaignCommandSet` (class, line 38) `class CampaignCommandSet(LazyOwnCommandSet)`
  - `do_campaign` (method, line 45) `def do_campaign(self, line)`
  - `_gather_campaign_manifest` (method, line 94) `def _gather_campaign_manifest(self, name)`
  - `_campaign_export` (method, line 130) `def _campaign_export(self, name)`
  - `_campaign_import` (method, line 179) `def _campaign_import(self, package_path)`
  - `_campaign_list` (method, line 300) `def _campaign_list(self)`
  - `_campaign_status` (method, line 332) `def _campaign_status(self)`
  - `do_lazy_campaign` (method, line 356) `def do_lazy_campaign(self, line)`
  - `_campaign_int_flag` (method, line 439) `def _campaign_int_flag(args, flag)`
  - `_campaign_float_flag` (method, line 450) `def _campaign_float_flag(args, flag)`
  - `do_lazy_cortex` (method, line 461) `def do_lazy_cortex(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/safe_import.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py), [`modules/campaign_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_ledger.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/session_cortex.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_cortex.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## cli/commands/capabilities.py
- Doc: Capability-proof operator commands.
- Layer: utility
- Language: py
- Symbols:
  - `CapabilitiesCommandSet` (class, line 27) `class CapabilitiesCommandSet(LazyOwnCommandSet)`
  - `do_capabilities` (method, line 34) `def do_capabilities(self, line)`
  - `_matrix` (method, line 77) `def _matrix(self, _args)`
  - `_validate` (method, line 91) `def _validate(self, _args)`
  - `_show` (method, line 105) `def _show(self, args)`
  - `_discover` (method, line 126) `def _discover(self, args)`
  - `_export` (method, line 144) `def _export(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/catalog.py
- Doc: Command catalog — browse all registered commands by keyword, phase or category.
- Layer: utility
- Language: py
- Symbols:
  - `CatalogCommandSet` (class, line 19) `class CatalogCommandSet(LazyOwnCommandSet)`
  - `shlex_split` (function, line 111) `def shlex_split(text)`
  - `_index` (method, line 25) `def _index(self)`
  - `do_catalog` (method, line 33) `def do_catalog(self, line)`
  - `_filter_commands` (method, line 88) `def _filter_commands(self, commands, keyword)`
  - `_print_hits` (method, line 95) `def _print_hits(self, hits, label)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)

## cli/commands/cicd.py
- Doc: CI/CD Enumeration command set.
- Layer: utility
- Language: py
- Symbols:
  - `CICDCommandSet` (class, line 27) `class CICDCommandSet(LazyOwnCommandSet)`
  - `do_cicd_scan` (method, line 34) `def do_cicd_scan(self, line)`
  - `do_cicd_secrets` (method, line 97) `def do_cicd_secrets(self, line)`
  - `do_jenkins_enum` (method, line 140) `def do_jenkins_enum(self, line)`
  - `do_gitlab_enum` (method, line 185) `def do_gitlab_enum(self, line)`
  - `do_mfa_bypass` (method, line 231) `def do_mfa_bypass(self, line)`
  - `_extract` (method, line 290) `def _extract(args, flag)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/cicd_enumerator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cicd_enumerator.py), [`modules/mfa_bypass.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mfa_bypass.py)

## cli/commands/cli_auth.py
- Doc: CLI authentication command set — login/logout/whoami.
- Layer: utility
- Language: py
- Symbols:
  - `CliAuthCommandSet` (class, line 27) `class CliAuthCommandSet(LazyOwnCommandSet)`
  - `do_login` (method, line 34) `def do_login(self, line)`
  - `do_register` (method, line 117) `def do_register(self, line)`
  - `do_logout` (method, line 191) `def do_logout(self, line)`
  - `do_whoami` (method, line 224) `def do_whoami(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cli_auth.py)

## cli/commands/cloud.py
- Doc: Cloud attack command set.
- Layer: utility
- Language: py
- Symbols:
  - `CloudCommandSet` (class, line 30) `class CloudCommandSet(LazyOwnCommandSet)`
  - `_get_cloud_scanner` (method, line 36) `def _get_cloud_scanner(self)`
  - `do_cloud_metadata` (method, line 49) `def do_cloud_metadata(self, _line)`
  - `do_cloud_buckets` (method, line 98) `def do_cloud_buckets(self, line)`
  - `do_cloud_scan` (method, line 148) `def do_cloud_scan(self, line)`
  - `do_cloud_iam` (method, line 187) `def do_cloud_iam(self, _line)`
  - `do_cloud_enum` (method, line 239) `def do_cloud_enum(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/confirm.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/cloud_enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cloud_enum.py), [`modules/lazycloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazycloud.py)
- Imported by: [`cli/commands/exfiltration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py)

## cli/commands/cloud_attacks.py
- Doc: Cloud attack commands — Azure AD/Entra ID, AWS, GCP, Kubernetes, cross-cloud, SaaS.
- Layer: utility
- Language: py
- Symbols:
  - `CloudAttackCommandSet` (class, line 17) `class CloudAttackCommandSet(LazyOwnCommandSet)`
  - `do_entra_attack` (method, line 23) `def do_entra_attack(self, line)`
  - `do_aws_privesc` (method, line 125) `def do_aws_privesc(self, line)`
  - `do_gcp_privesc` (method, line 215) `def do_gcp_privesc(self, line)`
  - `do_k8s_attack` (method, line 302) `def do_k8s_attack(self, line)`
  - `do_cross_cloud` (method, line 387) `def do_cross_cloud(self, line)`
  - `do_saas_enum` (method, line 470) `def do_saas_enum(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/aws_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/aws_attacks.py), [`modules/cross_cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cross_cloud.py), [`modules/entra_id_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/entra_id_attacks.py), [`modules/gcp_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/gcp_attacks.py), [`modules/k8s_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/k8s_attacks.py), [`modules/saas_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/saas_attacks.py)

## cli/commands/collaboration.py
- Doc: Collaboration CLI commands — multi-operator teamwork from the shell.
- Layer: utility
- Language: py
- Symbols:
  - `CollaborationCommandSet` (class, line 20) `class CollaborationCommandSet(LazyOwnCommandSet)`
  - `_get_collab` (method, line 26) `def _get_collab(self)`
  - `_resolve_target` (method, line 38) `def _resolve_target(self, target)`
  - `do_lock_target` (method, line 48) `def do_lock_target(self, line)`
  - `do_unlock_target` (method, line 89) `def do_unlock_target(self, line)`
  - `do_team_status` (method, line 114) `def do_team_status(self, line)`
  - `do_team_chat` (method, line 169) `def do_team_chat(self, line)`
  - `do_share_finding` (method, line 199) `def do_share_finding(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/collab_bp.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py)

## cli/commands/command_and_control.py
- Doc: Command & Control command set.
- Layer: utility
- Language: py
- Symbols:
  - `CommandAndControlCommandSet` (class, line 65) `class CommandAndControlCommandSet(LazyOwnCommandSet)`
  - `select_agent_flavour` (function, line 307) `def select_agent_flavour(run_tests, platform)`
  - `CommandAndControlMigratedCommandSet` (class, line 338) `class CommandAndControlMigratedCommandSet(LazyOwnCommandSet)`
  - `do_c2_status` (method, line 72) `def do_c2_status(self, _line)`
  - `do_c2_beacons` (method, line 129) `def do_c2_beacons(self, _line)`
  - `do_c2_keygen` (method, line 165) `def do_c2_keygen(self, _line)`
  - `do_c2_quickstart` (method, line 182) `def do_c2_quickstart(self, _line)`
  - `do_c2_beacon_cmd` (method, line 229) `def do_c2_beacon_cmd(self, line)`
  - `do_c2_implant` (method, line 264) `def do_c2_implant(self, line)`
  - `do_msf` (method, line 343) `def do_msf(self, line)`
  - `do_c2` (method, line 681) `def do_c2(self, line)`
  - `do_listener` (method, line 810) `def do_listener(self, line)`
  - `do_sandbox` (method, line 955) `def do_sandbox(self, line)`
  - `do_msfrpc` (method, line 997) `def do_msfrpc(self, line)`
  - `do_sliver_server` (method, line 1021) `def do_sliver_server(self, line)`
  - `do_empire` (method, line 1138) `def do_empire(self, line)`
  - `do_automsf` (method, line 1188) `def do_automsf(self, line)`
  - `do_iis_webdav_upload_asp` (method, line 1256) `def do_iis_webdav_upload_asp(self, line)`
  - `do_duckyspark` (method, line 1293) `def do_duckyspark(self, line)`
  - `do_emp3r0r` (method, line 1500) `def do_emp3r0r(self, line)`
  - `do_atomic_tests` (method, line 1564) `def do_atomic_tests(self, line)`
  - `do_atomic_gen` (method, line 1589) `def do_atomic_gen(self, line)`
  - `_latest_sweep_evidence` (method, line 1604) `def _latest_sweep_evidence(self, target)`
  - `do_atomic_shell` (method, line 1629) `def do_atomic_shell(self, line)`
  - `do_atomic_clean` (method, line 1721) `def do_atomic_clean(self, line)`
  - `do_atomic_emulate` (method, line 1758) `def do_atomic_emulate(self, line)`
  - `do_beacon_loop` (method, line 1818) `def do_beacon_loop(self, line)`
  - `do_atomic_agent` (method, line 1926) `def do_atomic_agent(self, line)`
  - `do_attack_plan` (method, line 2115) `def do_attack_plan(self, line)`
  - `do_apt_chain` (method, line 2292) `def do_apt_chain(self, line)`
  - `do_chain_distill` (method, line 2614) `def do_chain_distill(self, line)`
  - `do_apt_playbook` (method, line 2664) `def do_apt_playbook(self, line)`
  - `do_mitre_test` (method, line 2784) `def do_mitre_test(self, line)`
  - `do_generate_playbook` (method, line 2892) `def do_generate_playbook(self, line)`
  - `do_my_playbook` (method, line 3074) `def do_my_playbook(self, line)`
  - `do_caldera` (method, line 3131) `def do_caldera(self, line)`
  - `do_caldera_import` (method, line 3182) `def do_caldera_import(self, line)`
  - `do_caldera_export` (method, line 3272) `def do_caldera_export(self, line)`
  - `_api` (function, line 837) `def _api(method, endpoint, payload)`
  - `run_lateral` (function, line 1885) `def run_lateral(peers, options)`
  - `_authorize_beacon_command` (function, line 1900) `def _authorize_beacon_command(command)`
  - `_authorize_command` (function, line 2418) `def _authorize_command(command)`
  - `_load_ability` (function, line 3206) `def _load_ability(ability_file)`
  - `_ability_to_step` (function, line 3213) `def _ability_to_step(ability)`
  - `_check_host` (function, line 1904) `def _check_host(host)`
  - `_check_host` (function, line 2429) `def _check_host(host)`
  - `_check_network` (function, line 2436) `def _check_network(network)`
- Depends on: [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/aliases.py), [`cli/apt_chain_support.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/apt_chain_support.py), [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py), [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_playbooks.py), [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_cli.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_resolver.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_delivery.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_builder.py), [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_credentials.py), [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_approval.py), [`modules/chain_distill.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_distill.py), [`modules/chain_facts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_facts.py), [`modules/chain_family.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_family.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py), [`modules/chain_state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_state.py), [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_synth.py), [`modules/chain_tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_tokens.py), [`modules/listener_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/listener_manager.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/msf_resource.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/msf_resource.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/shell_session_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/shell_session_store.py)
- Imported by: [`tests/test_apt_chain_admin.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_apt_chain_admin.py), [`tests/test_apt_chain_integration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_apt_chain_integration.py), [`tests/test_command_control_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_control_agent.py), [`tests/test_gym_cli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_gym_cli.py)

## cli/commands/containers.py
- Doc: Container and Kubernetes attack command set.
- Layer: infrastructure
- Language: py
- Symbols:
  - `ContainerCommandSet` (class, line 30) `class ContainerCommandSet(LazyOwnCommandSet)`
  - `do_docker_enum` (method, line 37) `def do_docker_enum(self, _line)`
  - `do_k8s_enum` (method, line 101) `def do_k8s_enum(self, _line)`
  - `do_container_escape` (method, line 169) `def do_container_escape(self, _line)`
  - `do_k8s_pods` (method, line 239) `def do_k8s_pods(self, line)`
  - `do_k8s_secrets` (method, line 283) `def do_k8s_secrets(self, line)`
  - `do_container_detect` (method, line 334) `def do_container_detect(self, _line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/lazyk8s.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyk8s.py)
- Imported by: [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_form.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py), [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/graph_overlay.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/lazy_orchestrator.py), [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette_overlay.py), [`cli/purple_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/purple_tui.py), [`cli/sessions_browser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/sessions_browser.py), [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/surface_tui.py), [`cli/timeline_browser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/timeline_browser.py), [`cli/tui_forms.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/tui_forms.py), [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/app.py)


Next: [KB_commands_p2.md](Agent-KB_commands_p2)
