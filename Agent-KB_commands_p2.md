# Subsystem: commands (page 2 of 5)
Previous: [KB_commands.md](Agent-KB_commands)

## cli/commands/cred.py
- Doc: Credential Access command set.
- Layer: utility
- Language: py
- Symbols:
  - `CredentialAccessCommandSet` (class, line 51) `class CredentialAccessCommandSet(LazyOwnCommandSet)`
  - `CredMigratedCommandSet` (class, line 133) `class CredMigratedCommandSet(LazyOwnCommandSet)`
  - `do_hashcat` (method, line 58) `def do_hashcat(self, line)`
  - `do_john2hash` (method, line 67) `def do_john2hash(self, line)`
  - `do_hydra` (method, line 75) `def do_hydra(self, line)`
  - `do_medusa` (method, line 87) `def do_medusa(self, line)`
  - `do_crunch` (method, line 95) `def do_crunch(self, line)`
  - `do_cewl` (method, line 103) `def do_cewl(self, line)`
  - `do_creds_py` (method, line 115) `def do_creds_py(self, line)`
  - `do_spraykatz` (method, line 120) `def do_spraykatz(self, line)`
  - `_rotate_existing_credentials` (method, line 137) `def _rotate_existing_credentials(self, credentials_file_path)`
  - `do_createhash` (method, line 165) `def do_createhash(self, line)`
  - `do_createcredentials` (method, line 219) `def do_createcredentials(self, line)`
  - `do_cred` (method, line 265) `def do_cred(self, line)`
  - `do_searchhash` (method, line 318) `def do_searchhash(self, line)`
  - `do_smalldic` (method, line 354) `def do_smalldic(self, list)`
  - `do_dacledit` (method, line 392) `def do_dacledit(self, line)`
  - `do_generatedic` (method, line 469) `def do_generatedic(self, line)`
  - `do_createmail` (method, line 739) `def do_createmail(self, line)`
  - `do_passwordspray` (method, line 787) `def do_passwordspray(self, line)`
  - `do_addusers` (method, line 819) `def do_addusers(self, line)`
  - `do_passtightvnc` (method, line 841) `def do_passtightvnc(self, line)`
  - `do_transform` (method, line 888) `def do_transform(self, line)`
  - `do_username_anarchy` (method, line 916) `def do_username_anarchy(self, line)`
  - `do_john2keepas` (method, line 1022) `def do_john2keepas(self, line)`
  - `do_keepass` (method, line 1071) `def do_keepass(self, line)`
  - `do_crack_cisco_7_password` (method, line 1136) `def do_crack_cisco_7_password(self, line)`
  - `do_cubespraying` (method, line 1161) `def do_cubespraying(self, line)`
  - `do_john2zip` (method, line 1225) `def do_john2zip(self, line)`
  - `do_createusers_and_hashs` (method, line 1286) `def do_createusers_and_hashs(self, line)`
  - `do_refill_password` (method, line 1332) `def do_refill_password(self, line)`
  - `do_rocky` (method, line 1368) `def do_rocky(self, line)`
  - `do_adsso_spray` (method, line 1404) `def do_adsso_spray(self, line)`
  - `single_combo` (function, line 494) `def single_combo(name, characters, file, total, flag)`
  - `double_combo` (function, line 517) `def double_combo(name, characters, file, total, flag)`
  - `triple_combo` (function, line 541) `def triple_combo(name, characters, file, total, flag)`
  - `fourth_combo` (function, line 566) `def fourth_combo(name, characters, file, total, flag)`
  - `fifth_combo` (function, line 592) `def fifth_combo(name, characters, file, total, flag)`
  - `sixth_combo` (function, line 619) `def sixth_combo(name, characters, file, total, flag)`
  - `intercalate_combo` (function, line 645) `def intercalate_combo(name, characters, file, total, flag)`
  - `expand_regex` (function, line 677) `def expand_regex(regex)`
  - `alternate_case` (function, line 661) `def alternate_case(s)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py), [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/categories.py)
- Imported by: [`tests/test_credentials_rotation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_credentials_rotation.py)

## cli/commands/crystal_ball.py
- Doc: Crystal Ball CLI command set — privilege escalation vector prediction.
- Layer: utility
- Language: py
- Symbols:
  - `CrystalBallCommandSet` (class, line 20) `class CrystalBallCommandSet(LazyOwnCommandSet)`
  - `_auto_detect_enum_file` (function, line 119) `def _auto_detect_enum_file()`
  - `_safe_filename` (function, line 151) `def _safe_filename(name)`
  - `do_crystal_ball` (method, line 27) `def do_crystal_ball(self, line)`
  - `do_privesc_suggest` (method, line 110) `def do_privesc_suggest(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/privesc_predictor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/privesc_predictor.py)

## cli/commands/cve_local.py
- Doc: CVE local snapshot CommandSet.
- Layer: utility
- Language: py
- Symbols:
  - `_build_sync_parser` (function, line 18) `def _build_sync_parser()`
  - `_build_search_parser` (function, line 26) `def _build_search_parser()`
  - `CveLocalCommandSet` (class, line 35) `class CveLocalCommandSet(LazyOwnCommandSet)`
  - `do_cve_sync` (method, line 43) `def do_cve_sync(self, args)`
  - `do_cve_search` (method, line 59) `def do_cve_search(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/daemon_ctl.py
- Doc: Autonomous daemon control extracted from the miscellaneous cluster.
- Layer: utility
- Language: py
- Symbols:
  - `DaemonControlCommandSet` (class, line 17) `class DaemonControlCommandSet(LazyOwnCommandSet)`
  - `do_daemon_mode` (method, line 24) `def do_daemon_mode(self, line)`
  - `do_daemon_pause` (method, line 63) `def do_daemon_pause(self, line)`
  - `do_daemon_resume` (method, line 82) `def do_daemon_resume(self, line)`
  - `do_daemon_veto` (method, line 97) `def do_daemon_veto(self, line)`
  - `do_daemon_focus` (method, line 141) `def do_daemon_focus(self, line)`
  - `do_daemon_approve` (method, line 175) `def do_daemon_approve(self, line)`
  - `do_gatecheck` (method, line 224) `def do_gatecheck(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/goals.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intercept.py), [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/daemon_control.py)
- Imported by: [`tests/test_daemon_ctl_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_daemon_ctl_command_set.py)

## cli/commands/database.py
- Doc: Database commands — workspace isolation, host/service/vuln management, nmap import, export, and...
- Layer: data_access
- Language: py
- Symbols:
  - `DatabaseCommandSet` (class, line 26) `class DatabaseCommandSet(LazyOwnCommandSet)`
  - `shlex_split` (function, line 560) `def shlex_split(text)`
  - `_get_db` (method, line 32) `def _get_db(self)`
  - `_active_workspace` (method, line 40) `def _active_workspace(self)`
  - `do_db_init` (method, line 57) `def do_db_init(self, line)`
  - `do_db_workspace` (method, line 75) `def do_db_workspace(self, line)`
  - `do_db_hosts` (method, line 124) `def do_db_hosts(self, line)`
  - `do_db_services` (method, line 185) `def do_db_services(self, line)`
  - `do_db_vulns` (method, line 213) `def do_db_vulns(self, line)`
  - `do_retest` (method, line 267) `def do_retest(self, line)`
  - `do_db_creds` (method, line 349) `def do_db_creds(self, line)`
  - `do_db_loot` (method, line 393) `def do_db_loot(self, line)`
  - `do_db_notes` (method, line 433) `def do_db_notes(self, line)`
  - `do_db_import` (method, line 471) `def do_db_import(self, line)`
  - `do_db_export` (method, line 509) `def do_db_export(self, line)`
  - `do_db_status` (method, line 543) `def do_db_status(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/finding_lifecycle.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## cli/commands/deception.py
- Doc: Deception shell commands: alert escalation and honeytoken tripwires.
- Layer: utility
- Language: py
- Symbols:
  - `DeceptionCommandSet` (class, line 14) `class DeceptionCommandSet(LazyOwnCommandSet)`
  - `do_deception` (method, line 21) `def do_deception(self, line)`
  - `do_honeytokens` (method, line 98) `def do_honeytokens(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)

## cli/commands/defaults.py
- Doc: Build-defaults inspection and override command set.
- Layer: utility
- Language: py
- Symbols:
  - `DefaultsCommandSet` (class, line 38) `class DefaultsCommandSet(LazyOwnCommandSet)`
  - `do_defaults` (method, line 45) `def do_defaults(self, line)`
  - `_show` (method, line 60) `def _show(self, section)`
  - `_set` (method, line 77) `def _set(self, name, value)`
- Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py)

## cli/commands/demo.py
- Doc: End-to-end demo command — MCP registration plus the golden path.
- Layer: utility
- Language: py
- Symbols:
  - `DemoCommandSet` (class, line 22) `class DemoCommandSet(LazyOwnCommandSet)`
  - `do_demo` (method, line 29) `def do_demo(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)

## cli/commands/diagnostics.py
- Doc: Diagnostics CommandSet (Tier 2 pilot).
- Layer: utility
- Language: py
- Symbols:
  - `DiagnosticsCommandSet` (class, line 23) `class DiagnosticsCommandSet(LazyOwnCommandSet)`
  - `do_sys_runtime` (method, line 30) `def do_sys_runtime(self, _statement)`
  - `do_sys_payload_keys` (method, line 41) `def do_sys_payload_keys(self, _statement)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)
- Imported by: [`tests/test_cli_command_sets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cli_command_sets.py)

## cli/commands/dns_exfil.py
- Doc: DNS exfiltration and covert channel command set.
- Layer: utility
- Language: py
- Symbols:
  - `_sanitize_filename` (function, line 36) `def _sanitize_filename(name)`
  - `DNSExfilCommandSet` (class, line 44) `class DNSExfilCommandSet(LazyOwnCommandSet)`
  - `do_dns_beacon` (method, line 51) `def do_dns_beacon(self, line)`
  - `do_doh_beacon` (method, line 97) `def do_doh_beacon(self, line)`
  - `do_cloud_exfil` (method, line 146) `def do_cloud_exfil(self, line)`
  - `do_dns_exfil_listen` (method, line 201) `def do_dns_exfil_listen(self, line)`
  - `do_dns_beacon_status` (method, line 287) `def do_dns_beacon_status(self, line)`
  - `do_http_exfil_server` (method, line 308) `def do_http_exfil_server(self, line)`
  - `do_smb_exfil` (method, line 408) `def do_smb_exfil(self, line)`
  - `do_exfil_start_server` (method, line 442) `def do_exfil_start_server(self, line)`
  - `_extract` (method, line 488) `def _extract(args, flag)`
  - `ExfilHandler` (class, line 331) `class ExfilHandler(BaseHTTPRequestHandler)`
  - `do_POST` (method, line 332) `def do_POST(self)`
  - `log_message` (method, line 393) `def log_message(self, fmt)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/backdoor/server.c), [`modules/cloud_exfil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/cloud_exfil.py), [`modules/dns_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dns_beacon.py), [`modules/doh_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/doh_beacon.py)

## cli/commands/dpapi.py
- Doc: DPAPI credential harvesting command set.
- Layer: utility
- Language: py
- Symbols:
  - `DPAPICommandSet` (class, line 23) `class DPAPICommandSet(LazyOwnCommandSet)`
  - `do_dpapi_harvest` (method, line 30) `def do_dpapi_harvest(self, line)`
  - `do_dpapi_masterkeys` (method, line 66) `def do_dpapi_masterkeys(self, line)`
  - `do_dpapi_blob` (method, line 113) `def do_dpapi_blob(self, line)`
  - `_extract` (method, line 151) `def _extract(args, flag)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/dpapi_harvester.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/dpapi_harvester.py)

## cli/commands/edr.py
- Doc: EDR catalogue CommandSet — Windows and Linux Docker gym EDR administration.
- Layer: utility
- Language: py
- Symbols:
  - `EdrCommandSet` (class, line 26) `class EdrCommandSet(LazyOwnCommandSet)`
  - `_payload` (method, line 32) `def _payload(self)`
  - `_manager_host` (method, line 35) `def _manager_host(self, host_override)`
  - `_guest_exec` (method, line 44) `def _guest_exec(self, machine, command, timeout)`
  - `_guest_upload` (method, line 52) `def _guest_upload(self, machine, local, guest_path)`
  - `_download` (method, line 60) `def _download(self, profile, local)`
  - `do_edr` (method, line 78) `def do_edr(self, line)`
  - `_list` (method, line 140) `def _list(self)`
  - `_machines` (method, line 153) `def _machines(self)`
  - `_resolve_machine` (method, line 167) `def _resolve_machine(self, selector, platform)`
  - `_dispatch` (method, line 178) `def _dispatch(self, action, name, manager_host, machine_selector)`
  - `_manager` (method, line 213) `def _manager(self, profile)`
  - `_install` (method, line 231) `def _install(self, profile, machine, manager_host)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`tests/test_edr_targets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_edr_targets.py)

## cli/commands/edr_detect.py
- Doc: EDR Detection command set.
- Layer: utility
- Language: py
- Symbols:
  - `EDRDetectCommandSet` (class, line 27) `class EDRDetectCommandSet(LazyOwnCommandSet)`
  - `do_edr_detect` (method, line 34) `def do_edr_detect(self, line)`
  - `do_edr_profile` (method, line 84) `def do_edr_profile(self, line)`
  - `do_edr_script` (method, line 140) `def do_edr_script(self, line)`
  - `_extract` (method, line 173) `def _extract(args, flag)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/edr_detector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/edr_detector.py)

## cli/commands/encoding.py
- Doc: Encoding commands extracted from misc.py.
- Layer: utility
- Language: py
- Symbols:
  - `EncodingCommandSet` (class, line 31) `class EncodingCommandSet(LazyOwnCommandSet)`
  - `do_urlencode` (method, line 38) `def do_urlencode(self, line)`
  - `do_urldecode` (method, line 67) `def do_urldecode(self, line)`
  - `do_encode` (method, line 96) `def do_encode(self, line)`
  - `do_decode` (method, line 136) `def do_decode(self, line)`
  - `do_rot` (method, line 174) `def do_rot(self, line)`
  - `do_rotf` (method, line 214) `def do_rotf(self, line)`
  - `do_encoderpayload` (method, line 260) `def do_encoderpayload(self, line)`
  - `do_base64encode` (method, line 362) `def do_base64encode(self, line)`
  - `do_base64decode` (method, line 390) `def do_base64decode(self, line)`
  - `do_encodewinbase64` (method, line 421) `def do_encodewinbase64(self, line)`
  - `do_ip2hex` (method, line 484) `def do_ip2hex(self, line)`
  - `do_hex_to_plaintext` (method, line 510) `def do_hex_to_plaintext(self, line)`
  - `double_base64_encode` (function, line 282) `def double_base64_encode(cmd)`
  - `apply_obfuscations` (function, line 310) `def apply_obfuscations(cmd)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)
- Imported by: [`tests/test_encoding_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_encoding_command_set.py)

## cli/commands/enum.py
- Doc: Enumeration command set.
- Layer: utility
- Language: py
- Symbols:
  - `EnumCommandSet` (class, line 31) `class EnumCommandSet(LazyOwnCommandSet)`
  - `do_smbclient` (method, line 38) `def do_smbclient(self, line)`
  - `do_smbclient_impacket` (method, line 108) `def do_smbclient_impacket(self, line)`
  - `do_smbclient_py` (method, line 178) `def do_smbclient_py(self, line)`
  - `do_smbmap` (method, line 225) `def do_smbmap(self, line)`
  - `do_getnpusers` (method, line 345) `def do_getnpusers(self, line)`
  - `do_psexec` (method, line 390) `def do_psexec(self, line)`
  - `do_psexec_py` (method, line 446) `def do_psexec_py(self, line)`
  - `do_rpcdump` (method, line 502) `def do_rpcdump(self, line)`
  - `do_enum4linux` (method, line 528) `def do_enum4linux(self, line)`
  - `do_rpcclient` (method, line 558) `def do_rpcclient(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py)
- Imported by: [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/graph_overlay.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette_command.py), [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`core/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/command_allowlist.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/backend.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/models.py), [`modules/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bof_registry.py), [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_profile_engine.py), [`modules/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_bus.py), [`modules/failure_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/failure_verdict.py), [`modules/guardrails/contracts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/contracts.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intercept.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py), [`modules/loop/terminal_reason.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/terminal_reason.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/obs_parser.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/opsec_scorer.py), [`modules/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sleep_obfuscation.py), [`modules/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/socks_proxy.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py), [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/claude_md_orchestrator/models.py), [`skills/lazyown_hooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_hooks.py), [`skills/lazyown_permissions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_permissions.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_policy.py)

## cli/commands/estorides.py
- Doc: Estorides integration commands — bidirectional feedback loop with passive OSINT.
- Layer: utility
- Language: py
- Symbols:
  - `_yellow` (function, line 43) `def _yellow(text)`
  - `_green` (function, line 47) `def _green(text)`
  - `EstoridesCommandSet` (class, line 51) `class EstoridesCommandSet(LazyOwnCommandSet)`
  - `_check_estorides` (method, line 57) `def _check_estorides(self)`
  - `do_estorides_seed` (method, line 73) `def do_estorides_seed(self, line)`
  - `do_estorides_import` (method, line 189) `def do_estorides_import(self, line)`
  - `_preview_entities` (method, line 319) `def _preview_entities(self, entities)`
  - `do_estorides_loop` (method, line 337) `def do_estorides_loop(self, line)`
  - `do_estorides_surface` (method, line 441) `def do_estorides_surface(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/estorides_importer.py)

## cli/commands/evasive_payload.py
- Doc: Auto-Adaptive Payload command set.
- Layer: utility
- Language: py
- Symbols:
  - `EvasivePayloadCommandSet` (class, line 248) `class EvasivePayloadCommandSet(LazyOwnCommandSet)`
  - `_generate_shellcode` (function, line 586) `def _generate_shellcode(lhost, lport, target_os, arch)`
  - `_apply_bypass` (function, line 615) `def _apply_bypass(shellcode, technique, target_os)`
  - `_format_payload` (function, line 665) `def _format_payload(shellcode, fmt, lhost, lport)`
  - `_auto_select_bypass` (function, line 717) `def _auto_select_bypass(target_os)`
  - `_format_ext` (function, line 731) `def _format_ext(fmt)`
  - `_extract_flag` (function, line 736) `def _extract_flag(args, flag)`
  - `do_evasive_payload` (method, line 255) `def do_evasive_payload(self, line)`
  - `do_mutate_shellcode` (method, line 307) `def do_mutate_shellcode(self, line)`
  - `do_detect_edr` (method, line 360) `def do_detect_edr(self, line)`
  - `do_evasive` (method, line 415) `def do_evasive(self, line)`
  - `_print_usage` (method, line 514) `def _print_usage(self, fmt, path, lhost, lport)`
  - `do_evasion` (method, line 533) `def do_evasion(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evasion_engine.py), [`modules/evasive_payloads.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/evasive_payloads.py)

## cli/commands/exfiltration.py
- Doc: Data Exfiltration command set.
- Layer: utility
- Language: py
- Symbols:
  - `_sessions_path` (function, line 142) `def _sessions_path(base_path)`
  - `_read_first_credential` (function, line 147) `def _read_first_credential(credentials_file)`
  - `_extract_flag` (function, line 170) `def _extract_flag(args, flag)`
  - `_split_file` (function, line 187) `def _split_file(file_path, output_dir, chunk_size)`
  - `_send_telegram_file` (function, line 208) `def _send_telegram_file(file_path, bot_token, chat_id, caption)`
  - `_send_discord_file` (function, line 231) `def _send_discord_file(file_path, webhook_url, filename)`
  - `_upload_s3_presigned` (function, line 251) `def _upload_s3_presigned(file_path, bucket, object_key, access_key, secret_key, region)`
  - `ExfiltrationCommandSet` (class, line 327) `class ExfiltrationCommandSet(LazyOwnCommandSet)`
  - `_sign` (function, line 296) `def _sign(key, msg)`
  - `do_encrypt` (method, line 334) `def do_encrypt(self, line)`
  - `do_decrypt` (method, line 361) `def do_decrypt(self, line)`
  - `do_evilwinrm` (method, line 389) `def do_evilwinrm(self, line)`
  - `do_secretsdump` (method, line 460) `def do_secretsdump(self, line)`
  - `do_getuserspns` (method, line 534) `def do_getuserspns(self, line)`
  - `do_gitdumper` (method, line 568) `def do_gitdumper(self, line)`
  - `do_evidence` (method, line 593) `def do_evidence(self, line)`
  - `do_getadusers` (method, line 673) `def do_getadusers(self, line)`
  - `do_adgetpass` (method, line 734) `def do_adgetpass(self, line)`
  - `do_samdump2` (method, line 799) `def do_samdump2(self, line)`
  - `do_reg_py` (method, line 824) `def do_reg_py(self, line)`
  - `do_unzip` (method, line 851) `def do_unzip(self, line)`
  - `do_getnthash_py` (method, line 873) `def do_getnthash_py(self, line)`
  - `do_upload_gofile` (method, line 905) `def do_upload_gofile(self, line)`
  - `do_rsync` (method, line 967) `def do_rsync(self, line)`
  - `do_gmsadumper` (method, line 1004) `def do_gmsadumper(self, line)`
  - `do_dploot` (method, line 1043) `def do_dploot(self, line)`
  - `_resolve_dploot_args` (method, line 1089) `def _resolve_dploot_args(self, action, domain)`
  - `download_file_from_c2` (method, line 1125) `def download_file_from_c2(self, file_name, clientid)`
  - `do_download_c2` (method, line 1165) `def do_download_c2(self, line)`
  - `do_exfil_s3` (method, line 1182) `def do_exfil_s3(self, line)`
  - `do_exfil_telegram` (method, line 1227) `def do_exfil_telegram(self, line)`
  - `do_exfil_discord` (method, line 1272) `def do_exfil_discord(self, line)`
  - `do_exfil_gcs` (method, line 1315) `def do_exfil_gcs(self, line)`
  - `do_exfil_dns` (method, line 1357) `def do_exfil_dns(self, line)`
  - `do_exfil_http` (method, line 1416) `def do_exfil_http(self, line)`
  - `do_exfil_auto` (method, line 1486) `def do_exfil_auto(self, line)`
  - `do_stage` (method, line 1544) `def do_stage(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)

## cli/commands/exploit.py
- Doc: Exploitation command set.
- Layer: utility
- Language: py
- Symbols:
  - `ExploitCommandSet` (class, line 53) `class ExploitCommandSet(LazyOwnCommandSet)`
  - `ExploitMigratedCommandSet` (class, line 253) `class ExploitMigratedCommandSet(LazyOwnCommandSet)`
  - `do_sqlmap` (method, line 60) `def do_sqlmap(self, line)`
  - `do_rev` (method, line 85) `def do_rev(self, line)`
  - `do_commix` (method, line 102) `def do_commix(self, line)`
  - `do_download_exploit` (method, line 121) `def do_download_exploit(self, line)`
  - `do_img2cookie` (method, line 142) `def do_img2cookie(self, line)`
  - `do_wrapper` (method, line 166) `def do_wrapper(self, line)`
  - `do_kusa` (method, line 184) `def do_kusa(self, line)`
  - `do_ticketer` (method, line 194) `def do_ticketer(self, line)`
  - `do_www` (method, line 208) `def do_www(self, line)`
  - `do_cp` (method, line 258) `def do_cp(self, line)`
  - `do_createcookie` (method, line 299) `def do_createcookie(self, line)`
  - `do_py3ttyup` (method, line 343) `def do_py3ttyup(self, line)`
  - `do_pyautomate` (method, line 379) `def do_pyautomate(self, line)`
  - `do_winbase64payload` (method, line 433) `def do_winbase64payload(self, line)`
  - `do_createdll` (method, line 562) `def do_createdll(self, line)`
  - `do_seo` (method, line 620) `def do_seo(self, line)`
  - `do_padbuster` (method, line 655) `def do_padbuster(self, line)`
  - `do_cacti_exploit` (method, line 701) `def do_cacti_exploit(self, line)`
  - `do_shellshock` (method, line 786) `def do_shellshock(self, line)`
  - `do_powerserver` (method, line 848) `def do_powerserver(self, line)`
  - `do_sqli` (method, line 911) `def do_sqli(self, line)`
  - `do_sharpshooter` (method, line 942) `def do_sharpshooter(self, line)`
  - `do_shellfire` (method, line 986) `def do_shellfire(self, line)`
  - `do_downloader` (method, line 1110) `def do_downloader(self, line)`
  - `do_eternal` (method, line 1190) `def do_eternal(self, line)`
  - `do_rejetto_hfs_exec` (method, line 1234) `def do_rejetto_hfs_exec(self, line)`
  - `do_ms08_067_netapi` (method, line 1271) `def do_ms08_067_netapi(self, line)`
  - `do_xss` (method, line 1308) `def do_xss(self, line)`
  - `do_template_helper_serializer` (method, line 1353) `def do_template_helper_serializer(self, line)`
  - `do_xsstrike` (method, line 1397) `def do_xsstrike(self, line)`
  - `do_sireprat` (method, line 1465) `def do_sireprat(self, line)`
  - `do_upload_bypass` (method, line 1577) `def do_upload_bypass(self, line)`
  - `do_pywhisker` (method, line 1638) `def do_pywhisker(self, line)`
  - `do_owneredit` (method, line 1688) `def do_owneredit(self, line)`
  - `do_gettgtpkinit_py` (method, line 1734) `def do_gettgtpkinit_py(self, line)`
  - `do_gets4uticket_py` (method, line 1785) `def do_gets4uticket_py(self, line)`
  - `do_aclpwn_py` (method, line 1832) `def do_aclpwn_py(self, line)`
  - `do_addspn_py` (method, line 1880) `def do_addspn_py(self, line)`
  - `do_printerbug_py` (method, line 1924) `def do_printerbug_py(self, line)`
  - `do_krbrelayx_py` (method, line 1978) `def do_krbrelayx_py(self, line)`
  - `do_autoblody` (method, line 2023) `def do_autoblody(self, line)`
  - `do_unicode_WAFbypass` (method, line 2139) `def do_unicode_WAFbypass(self, line)`
  - `do_sqli_mssql_test` (method, line 2194) `def do_sqli_mssql_test(self, line)`
  - `do_pyoracle2` (method, line 2232) `def do_pyoracle2(self, line)`
  - `do_lfi` (method, line 2314) `def do_lfi(self, line)`
  - `do_greatSCT` (method, line 2356) `def do_greatSCT(self, line)`
  - `do_sqsh` (method, line 2401) `def do_sqsh(self, line)`
  - `do_jwt_tool` (method, line 2446) `def do_jwt_tool(self, line)`
  - `do_filtering` (method, line 2490) `def do_filtering(self, line)`
  - `do_lol` (method, line 2516) `def do_lol(self, line)`
  - `do_utf` (method, line 2601) `def do_utf(self, line)`
  - `do_digdug` (method, line 2645) `def do_digdug(self, line)`
  - `do_sshexploit` (method, line 2703) `def do_sshexploit(self, line)`
  - `do_excelntdonut` (method, line 2772) `def do_excelntdonut(self, line)`
  - `do_ntpdate` (method, line 2828) `def do_ntpdate(self, line)`
  - `do_adcs_check` (method, line 2852) `def do_adcs_check(self, line)`
  - `do_chain` (method, line 2911) `def do_chain(self, line)`
  - `do_exploit_recommend` (method, line 3037) `def do_exploit_recommend(self, line)`
  - `setup_handler` (function, line 731) `def setup_handler(config_file, lhost, lport)`
  - `cacti_exploit` (function, line 754) `def cacti_exploit(config_file, host)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/adcs_attacks.py), [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/categories.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_chain.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_recommender.py), [`modules/listener_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/listener_manager.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`tests/test_chain_list_command.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_chain_list_command.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py)

## cli/commands/exploitdb.py
- Doc: ExploitDB phase CommandSet.
- Layer: utility
- Language: py
- Symbols:
  - `ExploitdbCommandSet` (class, line 23) `class ExploitdbCommandSet(LazyOwnCommandSet)`
  - `do_exploitdb_sync` (method, line 37) `def do_exploitdb_sync(self, args)`
  - `do_exploitdb_scan` (method, line 53) `def do_exploitdb_scan(self, args)`
  - `do_exploitdb_gen` (method, line 67) `def do_exploitdb_gen(self, args)`
  - `do_exploitdb_cscan` (method, line 98) `def do_exploitdb_cscan(self, args)`
  - `do_exploitdb_ccompile` (method, line 112) `def do_exploitdb_ccompile(self, args)`
  - `do_exploitdb_run` (method, line 128) `def do_exploitdb_run(self, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/exploitgym.py
- Doc: ExploitGym CLI command set — real-world exploit benchmark harness.
- Layer: utility
- Language: py
- Symbols:
  - `ExploitGymCommandSet` (class, line 36) `class ExploitGymCommandSet(LazyOwnCommandSet)`
  - `do_exploitgym` (method, line 43) `def do_exploitgym(self, line)`
  - `_egym_status` (method, line 90) `def _egym_status(self, _args)`
  - `_egym_setup` (method, line 120) `def _egym_setup(self, args)`
  - `_egym_list` (method, line 149) `def _egym_list(self, args)`
  - `_egym_pull` (method, line 181) `def _egym_pull(self, args)`
  - `_egym_run` (method, line 198) `def _egym_run(self, args)`
  - `_egym_verify` (method, line 245) `def _egym_verify(self, args)`
  - `_egym_score` (method, line 258) `def _egym_score(self, args)`
  - `_egym_docs` (method, line 289) `def _egym_docs(self, _args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploitgym_gym.py)
- Imported by: [`tests/test_exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploitgym_gym.py)

## cli/commands/exposure_autofire.py
- Doc: Autofire command set: intelligence closing the loop into chains.
- Layer: utility
- Language: py
- Symbols:
  - `AutoFireCommandSet` (class, line 13) `class AutoFireCommandSet(LazyOwnCommandSet)`
  - `do_lazyautofire` (method, line 20) `def do_lazyautofire(self, line)`
  - `_fire` (method, line 55) `def _fire(self, engine, args)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## cli/commands/exposure_intel.py
- Doc: Target-aware exploit-intelligence exposure command set.
- Layer: utility
- Language: py
- Symbols:
  - `LazyIntelCommandSet` (class, line 32) `class LazyIntelCommandSet(LazyOwnCommandSet)`
  - `_extract_target` (function, line 154) `def _extract_target(args)`
  - `do_lazyintel` (method, line 39) `def do_lazyintel(self, line)`
  - `_flag` (method, line 93) `def _flag(self, args, flag)`
  - `_print_report` (method, line 101) `def _print_report(self, report, target, quiet)`
  - `_print_checks` (method, line 125) `def _print_checks(self, report)`
  - `_autofire_hook` (method, line 137) `def _autofire_hook(self, report)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exposure.py)

## cli/commands/exposure_inventory.py
- Doc: Exploit intelligence feeding command set: lazy_search and lazyinventory.
- Layer: utility
- Language: py
- Symbols:
  - `IntelOpsCommandSet` (class, line 16) `class IntelOpsCommandSet(LazyOwnCommandSet)`
  - `_merge_port_sightings` (function, line 170) `def _merge_port_sightings(engine, target, host_rows)`
  - `do_lazysearch` (method, line 30) `def do_lazysearch(self, line)`
  - `do_lazyinventory` (method, line 71) `def do_lazyinventory(self, line)`
  - `_ingest` (method, line 111) `def _ingest(self, engine, rest)`
  - `_fill_platform` (method, line 158) `def _fill_platform(self, engine, entries, capture_text)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)


Next: [KB_commands_p3.md](Agent-KB_commands_p3)
