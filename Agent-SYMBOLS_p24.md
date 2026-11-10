# Symbols (page 24 of 51)
Previous: [SYMBOLS_p23.md](Agent-SYMBOLS_p23)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `get_username_from_pid` | function | [`modules/win_rootkit/win_ring3_rootkit.cpp:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/win_rootkit/win_ring3_rootkit.cpp#L42) | `char* get_username_from_pid(DWORD pid)` |
| `hook_CreateFile` | function | [`modules/win_rootkit/win_ring3_rootkit.cpp:85`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/win_rootkit/win_ring3_rootkit.cpp#L85) | `HANDLE WINAPI hook_CreateFile(CONST char* path, DWORD access, DWORD share, LPSECURITY_ATTRIBUTES ...` |
| `hook_FindFirstFile` | function | [`modules/win_rootkit/win_ring3_rootkit.cpp:75`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/win_rootkit/win_ring3_rootkit.cpp#L75) | `HANDLE WINAPI hook_FindFirstFile(CONST char* path, WIN32_FIND_DATA* find_data)` |
| `should_hide_pid` | function | [`modules/win_rootkit/win_ring3_rootkit.cpp:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/win_rootkit/win_ring3_rootkit.cpp#L65) | `int should_hide_pid(const char* pid)` |
| `_c_locale_process_env` | function | [`modules/winbox_gym.py:190`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L190) | `def _c_locale_process_env()` |
| `_canonical_state` | function | [`modules/winbox_gym.py:164`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L164) | `def _canonical_state(raw)` |
| `_clean_snapshot_present` | function | [`modules/winbox_gym.py:508`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L508) | `def _clean_snapshot_present()` |
| `_complete_partial_build` | function | [`modules/winbox_gym.py:645`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L645) | `def _complete_partial_build(notify)` |
| `_emit_notify` | function | [`modules/winbox_gym.py:179`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L179) | `def _emit_notify(notifier, message)` |
| `_guest_probe_z_drive` | function | [`modules/winbox_gym.py:767`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L767) | `def _guest_probe_z_drive()` |
| `_guest_probe_z_drive_retries` | function | [`modules/winbox_gym.py:781`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L781) | `def _guest_probe_z_drive_retries()` |
| `_install_disk_is_substantial` | function | [`modules/winbox_gym.py:537`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L537) | `def _install_disk_is_substantial()` |
| `_load_yaml` | function | [`modules/winbox_gym.py:205`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L205) | `def _load_yaml(path)` |
| `_missing_prereqs` | function | [`modules/winbox_gym.py:407`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L407) | `def _missing_prereqs()` |
| `_prereq_path` | function | [`modules/winbox_gym.py:392`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L392) | `def _prereq_path(name)` |
| `_recover_partial_build` | function | [`modules/winbox_gym.py:705`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L705) | `def _recover_partial_build(notify, build_timeout)` |
| `_repair_guest_ntfs` | function | [`modules/winbox_gym.py:588`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L588) | `def _repair_guest_ntfs(notify)` |
| `_stream_command` | function | [`modules/winbox_gym.py:1002`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1002) | `def _stream_command(argv)` |
| `_verify_provisioning` | function | [`modules/winbox_gym.py:798`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L798) | `def _verify_provisioning(notify)` |
| `_vm_built_from` | function | [`modules/winbox_gym.py:1164`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1164) | `def _vm_built_from(status)` |
| `_wait_for_shutdown` | function | [`modules/winbox_gym.py:560`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L560) | `def _wait_for_shutdown(timeout, notify)` |
| `_winbox_disk_path` | function | [`modules/winbox_gym.py:634`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L634) | `def _winbox_disk_path()` |
| `attack_readiness` | function | [`modules/winbox_gym.py:1234`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1234) | `def attack_readiness(params)` |
| `binary_path` | function | [`modules/winbox_gym.py:335`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L335) | `def binary_path()` |
| `chain_for` | function | [`modules/winbox_gym.py:242`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L242) | `def chain_for(vuln_id, path)` |
| `check_readiness` | function | [`modules/winbox_gym.py:412`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L412) | `def check_readiness(params)` |
| `ensure_installed` | function | [`modules/winbox_gym.py:340`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L340) | `def ensure_installed(params, timeout)` |
| `ensure_lab_ready` | function | [`modules/winbox_gym.py:822`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L822) | `def ensure_lab_ready(params)` |
| `ensure_prereqs` | function | [`modules/winbox_gym.py:453`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L453) | `def ensure_prereqs(timeout)` |
| `ensure_vm_running` | function | [`modules/winbox_gym.py:1184`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1184) | `def ensure_vm_running(timeout)` |
| `exploit_for` | function | [`modules/winbox_gym.py:252`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L252) | `def exploit_for(vuln_id, path)` |
| `get` | function | [`modules/winbox_gym.py:233`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L233) | `def get(vuln_id, path)` |
| `load_index` | function | [`modules/winbox_gym.py:222`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L222) | `def load_index(path)` |
| `main` | function | [`modules/winbox_gym.py:1262`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1262) | `def main()` |
| `record_artifact` | function | [`modules/winbox_gym.py:1211`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1211) | `def record_artifact(name, output)` |
| `resolve_target` | function | [`modules/winbox_gym.py:1170`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1170) | `def resolve_target()` |
| `run_cli` | function | [`modules/winbox_gym.py:924`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L924) | `def run_cli(args, timeout)` |
| `summary` | function | [`modules/winbox_gym.py:311`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L311) | `def summary(path)` |
| `validate_matrix` | function | [`modules/winbox_gym.py:262`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L262) | `def validate_matrix(path)` |
| `vm_ip` | function | [`modules/winbox_gym.py:1148`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1148) | `def vm_ip()` |
| `vm_status` | function | [`modules/winbox_gym.py:1113`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L1113) | `def vm_status(timeout)` |
| `vulnerabilities` | function | [`modules/winbox_gym.py:227`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/winbox_gym.py#L227) | `def vulnerabilities(path)` |
| `list_entries` | function | [`modules/workspace.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L46) | `def list_entries(rel)` |
| `make_dir` | function | [`modules/workspace.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L83) | `def make_dir(rel)` |
| `read_text` | function | [`modules/workspace.py:63`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L63) | `def read_text(rel, limit)` |
| `remove` | function | [`modules/workspace.py:90`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L90) | `def remove(rel)` |
| `resolve` | function | [`modules/workspace.py:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L27) | `def resolve(rel)` |
| `root` | function | [`modules/workspace.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L21) | `def root()` |
| `write_text` | function | [`modules/workspace.py:72`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/workspace.py#L72) | `def write_text(rel, content)` |
| `CredentialEntry` | class | [`modules/world_model.py:412`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L412) | `class CredentialEntry` |
| `DomainEntry` | class | [`modules/world_model.py:438`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L438) | `class DomainEntry` |
| `EmailEntry` | class | [`modules/world_model.py:430`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L430) | `class EmailEntry` |
| `EngagementPhase` | class | [`modules/world_model.py:391`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L391) | `class EngagementPhase(StrEnum)` |
| `HostEntry` | class | [`modules/world_model.py:588`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L588) | `class HostEntry` |
| `HostState` | class | [`modules/world_model.py:375`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L375) | `class HostState(StrEnum)` |
| `NetworkGraph` | class | [`modules/world_model.py:468`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L468) | `class NetworkGraph` |
| `NetworkRelation` | class | [`modules/world_model.py:446`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L446) | `class NetworkRelation` |
| `ServiceInfo` | class | [`modules/world_model.py:403`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L403) | `class ServiceInfo` |
| `VulnerabilityEntry` | class | [`modules/world_model.py:421`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L421) | `class VulnerabilityEntry` |
| `WorldModel` | class | [`modules/world_model.py:769`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L769) | `class WorldModel` |
| `_PhaseDeriver` | class | [`modules/world_model.py:644`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L644) | `class _PhaseDeriver` |
| `__init__` | method | [`modules/world_model.py:491`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L491) | `def __init__(self)` |
| `__init__` | method | [`modules/world_model.py:777`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L777) | `def __init__(self, path)` |
| `_cred_value` | method | [`modules/world_model.py:1206`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1206) | `def _cred_value(cred)` |
| `_decrypt_payload_text` | function | [`modules/world_model.py:220`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L220) | `def _decrypt_payload_text(text, password, salt)` |
| `_derive_crypto_key` | function | [`modules/world_model.py:78`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L78) | `def _derive_crypto_key(password, salt)` |
| `_encrypt_payload` | function | [`modules/world_model.py:200`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L200) | `def _encrypt_payload(payload, password, salt)` |
| `_load` | method | [`modules/world_model.py:1339`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1339) | `def _load(self)` |
| `_load_or_create_salt` | function | [`modules/world_model.py:157`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L157) | `def _load_or_create_salt(salt_path)` |
| `_machine_password` | function | [`modules/world_model.py:87`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L87) | `def _machine_password()` |
| `_master_password` | function | [`modules/world_model.py:128`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L128) | `def _master_password()` |
| `_read_encrypted_dict` | function | [`modules/world_model.py:259`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L259) | `def _read_encrypted_dict(path)` |
| `_save` | method | [`modules/world_model.py:1320`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1320) | `def _save(self)` |
| `add_credential` | method | [`modules/world_model.py:897`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L897) | `def add_credential(self, value, host, service)` |
| `add_domain` | method | [`modules/world_model.py:992`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L992) | `def add_domain(self, domain, host, context)` |
| `add_email` | method | [`modules/world_model.py:986`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L986) | `def add_email(self, address, host, context)` |
| `add_host` | method | [`modules/world_model.py:793`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L793) | `def add_host(self, ip)` |
| `add_note` | method | [`modules/world_model.py:853`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L853) | `def add_note(self, ip, note)` |
| `add_relation` | method | [`modules/world_model.py:498`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L498) | `def add_relation(self, relation)` |
| `add_relation` | method | [`modules/world_model.py:1218`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1218) | `def add_relation(self, source, target, relation, weight)` |
| `add_service` | method | [`modules/world_model.py:597`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L597) | `def add_service(self, svc)` |
| `add_service` | method | [`modules/world_model.py:836`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L836) | `def add_service(self, ip, port, name, version, protocol)` |
| `add_vulnerability` | method | [`modules/world_model.py:980`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L980) | `def add_vulnerability(self, description, host, cve, severity)` |
| `advance` | method | [`modules/world_model.py:601`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L601) | `def advance(self, new_state)` |
| `advance_host` | method | [`modules/world_model.py:827`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L827) | `def advance_host(self, ip, new_state)` |
| `can_advance_to` | method | [`modules/world_model.py:387`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L387) | `def can_advance_to(self, next_state)` |
| `consume_policy_facts` | method | [`modules/world_model.py:1079`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1079) | `def consume_policy_facts(self, facts_path)` |
| `degree_centrality` | method | [`modules/world_model.py:518`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L518) | `def degree_centrality(self)` |
| `derive` | method | [`modules/world_model.py:658`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L658) | `def derive(self, hosts)` |
| `from_dict` | method | [`modules/world_model.py:572`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L572) | `def from_dict(cls, data)` |
| `from_dict` | method | [`modules/world_model.py:621`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L621) | `def from_dict(cls, d)` |
| `get_host` | method | [`modules/world_model.py:874`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L874) | `def get_host(self, ip)` |
| `get_hosts_summary` | method | [`modules/world_model.py:886`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L886) | `def get_hosts_summary(self)` |
| `get_phase` | method | [`modules/world_model.py:1254`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1254) | `def get_phase(self)` |
| `get_suggested_tools` | method | [`modules/world_model.py:1258`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1258) | `def get_suggested_tools(self)` |
| `get_world_model` | function | [`modules/world_model.py:1457`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1457) | `def get_world_model(path)` |
| `graph_snapshot` | method | [`modules/world_model.py:1247`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1247) | `def graph_snapshot(self)` |
| `in_degree` | method | [`modules/world_model.py:510`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L510) | `def in_degree(self, node)` |
| `link_credential_to_failure` | method | [`modules/world_model.py:950`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L950) | `def link_credential_to_failure(self, value, host)` |
| `link_credential_to_success` | method | [`modules/world_model.py:929`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L929) | `def link_credential_to_success(self, value, host)` |
| `neighbors` | method | [`modules/world_model.py:506`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L506) | `def neighbors(self, node)` |
| `out_degree` | method | [`modules/world_model.py:514`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L514) | `def out_degree(self, node)` |
| `pivot_candidates` | method | [`modules/world_model.py:533`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L533) | `def pivot_candidates(self, top_k)` |
| `pivot_candidates` | method | [`modules/world_model.py:1239`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1239) | `def pivot_candidates(self, top_k)` |
| `rank` | method | [`modules/world_model.py:384`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L384) | `def rank(self)` |
| `read_section` | method | [`modules/world_model.py:1412`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1412) | `def read_section(self, key)` |
| `read_state_dict` | function | [`modules/world_model.py:292`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L292) | `def read_state_dict(path)` |
| `reload` | method | [`modules/world_model.py:1369`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1369) | `def reload(self)` |
| `remove_host` | method | [`modules/world_model.py:811`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L811) | `def remove_host(self, ip)` |
| `reset` | method | [`modules/world_model.py:1385`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1385) | `def reset(self)` |
| `reset_host` | method | [`modules/world_model.py:801`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L801) | `def reset_host(self, ip)` |
| `set_os_hint` | method | [`modules/world_model.py:860`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L860) | `def set_os_hint(self, ip, os_hint)` |
| `snapshot` | method | [`modules/world_model.py:1396`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1396) | `def snapshot(self)` |
| `to_context_string` | method | [`modules/world_model.py:1261`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1261) | `def to_context_string(self)` |
| `to_dict` | method | [`modules/world_model.py:555`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L555) | `def to_dict(self)` |
| `to_dict` | method | [`modules/world_model.py:609`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L609) | `def to_dict(self)` |
| `update_from_findings` | method | [`modules/world_model.py:1006`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1006) | `def update_from_findings(self, findings)` |
| `write_section` | method | [`modules/world_model.py:1429`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L1429) | `def write_section(self, key, value)` |
| `write_state_dict` | function | [`modules/world_model.py:327`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py#L327) | `def write_state_dict(path, data)` |
| `YAMLPromptGenerator` | class | [`modules/yaml_generator.py:17`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L17) | `class YAMLPromptGenerator` |
| `__init__` | method | [`modules/yaml_generator.py:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L18) | `def __init__(self, provider, api_key)` |
| `_load_model` | method | [`modules/yaml_generator.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L32) | `def _load_model(self)` |
| `create_yaml_addon` | method | [`modules/yaml_generator.py:109`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L109) | `def create_yaml_addon(self, user_request, output_dir)` |
| `extract_yaml_from_markdown` | method | [`modules/yaml_generator.py:100`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L100) | `def extract_yaml_from_markdown(self, text)` |
| `generate_prompt` | method | [`modules/yaml_generator.py:54`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L54) | `def generate_prompt(self, user_request)` |
| `load_payload` | method | [`modules/yaml_generator.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L25) | `def load_payload(self)` |
| `main` | function | [`modules/yaml_generator.py:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yaml_generator.py#L141) | `def main()` |
| `YaraScanner` | class | [`modules/yara_scanner.py:23`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L23) | `class YaraScanner` |
| `__init__` | method | [`modules/yara_scanner.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L31) | `def __init__(self, rules_dir, auto_compile)` |
| `_format_match` | method | [`modules/yara_scanner.py:162`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L162) | `def _format_match(self, match)` |
| `_load_external_vars` | method | [`modules/yara_scanner.py:45`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L45) | `def _load_external_vars(self)` |
| `_scan_with_timeout` | method | [`modules/yara_scanner.py:129`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L129) | `def _scan_with_timeout(self, filepath, externals, timeout)` |
| `_sha256` | method | [`modules/yara_scanner.py:250`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L250) | `def _sha256(filepath)` |
| `add_rule` | method | [`modules/yara_scanner.py:258`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L258) | `def add_rule(self, name, content)` |
| `compile_all` | method | [`modules/yara_scanner.py:54`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L54) | `def compile_all(self)` |
| `create_default_rules` | function | [`modules/yara_scanner.py:371`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L371) | `def create_default_rules()` |
| `download_community_rules` | method | [`modules/yara_scanner.py:300`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L300) | `def download_community_rules(self)` |
| `ensure_directory` | method | [`modules/yara_scanner.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L41) | `def ensure_directory(self)` |
| `ioc_scan` | method | [`modules/yara_scanner.py:328`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L328) | `def ioc_scan(self, target_path, iocs)` |
| `list_rules` | method | [`modules/yara_scanner.py:277`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L277) | `def list_rules(self)` |
| `scan_directory` | method | [`modules/yara_scanner.py:187`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L187) | `def scan_directory(self, directory, recursive, extensions, max_files)` |
| `scan_file` | method | [`modules/yara_scanner.py:98`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L98) | `def scan_file(self, filepath, timeout)` |
| `target` | function | [`modules/yara_scanner.py:137`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L137) | `def target()` |
| `all` | function | [`plugins/generate_c_reverse_shell.lua:108`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_c_reverse_shell.lua#L108) | `` |
| `generate_c_reverse_shell` | function | [`plugins/generate_c_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_c_reverse_shell.lua#L1) | `` |
| `generate_cleanup_commands` | function | [`plugins/generate_cleanup_commands.lua:3`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_cleanup_commands.lua#L3) | `` |
| `generate_html_payload` | function | [`plugins/generate_html_payload.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_html_payload.lua#L1) | `` |
| `generate_lateral_command` | function | [`plugins/generate_lateral_command.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lateral_command.lua#L4) | `` |
| `all` | function | [`plugins/generate_linux_asm_reverse_shell.lua:121`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_asm_reverse_shell.lua#L121) | `` |
| `generate_linux_asm_reverse_shell` | function | [`plugins/generate_linux_asm_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_asm_reverse_shell.lua#L1) | `` |
| `generate_linux_raw_shellcode` | function | [`plugins/generate_linux_raw_shellcode.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_raw_shellcode.lua#L1) | `` |
| `Xor` | function | [`plugins/generate_lolbird.lua:64`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L64) | `` |
| `generate_lolbird_ps1` | function | [`plugins/generate_lolbird.lua:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L44) | `` |
| `read_file` | function | [`plugins/generate_lolbird.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L12) | `` |
| `write_file` | function | [`plugins/generate_lolbird.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L4) | `` |
| `xor_hex_string` | function | [`plugins/generate_lolbird.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L21) | `` |
| `xor_string` | function | [`plugins/generate_lolbird.lua:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L31) | `` |
| `execute_command_to_file` | function | [`plugins/generate_msfvenom_loader.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L2) | `` |
| `generate_loader` | function | [`plugins/generate_msfvenom_loader.lua:49`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L49) | `` |
| `generate_msfvenom_loader` | function | [`plugins/generate_msfvenom_loader.lua:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L104) | `` |
| `hex_to_nasm` | function | [`plugins/generate_msfvenom_loader.lua:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L18) | `` |
| `read_file` | function | [`plugins/generate_msfvenom_loader.lua:7`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L7) | `` |
| `generate_msfvenom_loader_windows` | function | [`plugins/generate_msfvenom_loader_windows.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader_windows.lua#L2) | `` |
| `generate_reverse_shell` | function | [`plugins/generate_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_reverse_shell.lua#L1) | `` |
| `generate_stub_ps1` | function | [`plugins/generate_stub.lua:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L43) | `` |
| `read_file` | function | [`plugins/generate_stub.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L12) | `` |
| `write_file` | function | [`plugins/generate_stub.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L4) | `` |
| `xor_data` | function | [`plugins/generate_stub.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L21) | `` |
| `xor_string` | function | [`plugins/generate_stub.lua:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L30) | `` |
| `load_plugin` | function | [`plugins/init_plugins.lua:6`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/init_plugins.lua#L6) | `` |
| `kerberos_harvest` | function | [`plugins/kerberos_harvest.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/kerberos_harvest.lua#L1) | `` |
| `read_file` | function | [`plugins/lolbas_certutil_download_exec.lua:13`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L13) | `` |
| `write_file` | function | [`plugins/lolbas_certutil_download_exec.lua:5`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L5) | `` |
| `xor_data` | function | [`plugins/lolbas_certutil_download_exec.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L21) | `` |
| `run_msfvenom` | function | [`plugins/lolbas_certutil_exe.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_exe.lua#L2) | `` |
| `write_file` | function | [`plugins/lolbas_wmic_xsl_execution.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_wmic_xsl_execution.lua#L4) | `` |
| `parse_nmap_with_xmlstarlet` | function | [`plugins/parse_nmap_with_xmlstarlet.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/parse_nmap_with_xmlstarlet.lua#L1) | `` |
| `run_nuclei_on_nmap_files` | function | [`plugins/run_nuclei_on_nmap_files.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/run_nuclei_on_nmap_files.lua#L1) | `` |
| `run_python_rev_c2` | function | [`plugins/run_python_rev_c2.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/run_python_rev_c2.lua#L2) | `` |
| `base64_encode` | function | [`plugins/rundll32_sct_from_url.lua:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L22) | `` |
| `generate_sct` | function | [`plugins/rundll32_sct_from_url.lua:58`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L58) | `` |
| `read_file` | function | [`plugins/rundll32_sct_from_url.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L12) | `` |
| `write_file` | function | [`plugins/rundll32_sct_from_url.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L4) | `` |
| `esc_hex_to_bytes` | function | [`plugins/validate_shellcode.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L21) | `` |
| `hex_list_to_byte_values` | function | [`plugins/validate_shellcode.lua:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L65) | `` |
| `hex_to_bytes` | function | [`plugins/validate_shellcode.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L2) | `` |
| `validate_shellcode` | function | [`plugins/validate_shellcode.lua:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L81) | `` |
| `visualize_network` | function | [`plugins/visualize_network.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/visualize_network.lua#L1) | `` |
| `DashboardPanel` | class | [`poc_tui/app.py:137`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L137) | `class DashboardPanel(Static)` |
| `LazyOwnTUI` | class | [`poc_tui/app.py:297`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L297) | `class LazyOwnTUI(App)` |
| `OutputPanel` | class | [`poc_tui/app.py:240`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L240) | `class OutputPanel(VerticalScroll)` |
| `PluginBrowser` | class | [`poc_tui/app.py:195`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L195) | `class PluginBrowser(Static)` |
| `ShellBackend` | class | [`poc_tui/app.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L44) | `class ShellBackend` |
| `__init__` | method | [`poc_tui/app.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L47) | `def __init__(self, base_dir)` |
| `__init__` | method | [`poc_tui/app.py:140`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L140) | `def __init__(self, base_dir)` |
| `__init__` | method | [`poc_tui/app.py:198`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L198) | `def __init__(self)` |
| `__init__` | method | [`poc_tui/app.py:248`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L248) | `def __init__(self)` |
| `__init__` | method | [`poc_tui/app.py:394`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L394) | `def __init__(self, base_dir)` |
| `_auto_refresh_dashboard` | method | [`poc_tui/app.py:464`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L464) | `def _auto_refresh_dashboard(self)` |
| `_drain_queue` | method | [`poc_tui/app.py:495`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L495) | `def _drain_queue(self)` |
| `_guess_category` | method | [`poc_tui/app.py:223`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L223) | `def _guess_category(name, help_text)` |
| `_init_backend` | function | [`poc_tui/app.py:429`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L429) | `def _init_backend()` |
| `_log` | method | [`poc_tui/app.py:255`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L255) | `def _log(self)` |
| `_on_backend_ready` | method | [`poc_tui/app.py:444`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L444) | `def _on_backend_ready(self)` |
| `_show_result` | method | [`poc_tui/app.py:525`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L525) | `def _show_result(self, result)` |
| `_tab_complete` | method | [`poc_tui/app.py:605`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L605) | `def _tab_complete(self, inp)` |
| `_work` | function | [`poc_tui/app.py:510`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L510) | `def _work()` |
| `action_clear_output` | method | [`poc_tui/app.py:539`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L539) | `def action_clear_output(self)` |
| `action_quit` | method | [`poc_tui/app.py:561`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L561) | `def action_quit(self)` |
| `action_refresh_dashboard` | method | [`poc_tui/app.py:555`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L555) | `def action_refresh_dashboard(self)` |
| `action_tab_complete` | method | [`poc_tui/app.py:544`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L544) | `def action_tab_complete(self)` |
| `action_toggle_sidebar` | method | [`poc_tui/app.py:549`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L549) | `def action_toggle_sidebar(self)` |
| `append_command` | method | [`poc_tui/app.py:268`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L268) | `def append_command(self, cmd)` |
| `append_error` | method | [`poc_tui/app.py:283`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L283) | `def append_error(self, text)` |
| `append_result` | method | [`poc_tui/app.py:273`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L273) | `def append_result(self, text, success)` |
| `append_system` | method | [`poc_tui/app.py:287`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L287) | `def append_system(self, text)` |
| `compose` | method | [`poc_tui/app.py:144`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L144) | `def compose(self)` |
| `compose` | method | [`poc_tui/app.py:201`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L201) | `def compose(self)` |
| `compose` | method | [`poc_tui/app.py:252`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L252) | `def compose(self)` |
| `compose` | method | [`poc_tui/app.py:405`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L405) | `def compose(self)` |
| `execute_command` | method | [`poc_tui/app.py:470`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L470) | `def execute_command(self, cmd_str)` |
| `get_aliases` | method | [`poc_tui/app.py:119`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L119) | `def get_aliases(self)` |
| `get_commands` | method | [`poc_tui/app.py:106`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L106) | `def get_commands(self)` |
| `import_shell_class` | method | [`poc_tui/app.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L53) | `def import_shell_class(self)` |
| `main` | function | [`poc_tui/app.py:629`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L629) | `def main()` |
| `on_command_submitted` | method | [`poc_tui/app.py:577`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L577) | `def on_command_submitted(self, event)` |
| `on_key` | method | [`poc_tui/app.py:586`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L586) | `def on_key(self, event)` |
| `on_mount` | method | [`poc_tui/app.py:418`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L418) | `def on_mount(self)` |
| `refresh_data` | method | [`poc_tui/app.py:165`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L165) | `def refresh_data(self, backend, cmd_count)` |
| `run` | method | [`poc_tui/app.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L83) | `def run(self, cmd)` |
| `start` | method | [`poc_tui/app.py:71`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L71) | `def start(self)` |
| `stop` | method | [`poc_tui/app.py:124`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L124) | `def stop(self)` |
| `update_commands` | method | [`poc_tui/app.py:207`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L207) | `def update_commands(self, commands)` |
| `write_markup` | method | [`poc_tui/app.py:263`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L263) | `def write_markup(self, text)` |
| `write_renderable` | method | [`poc_tui/app.py:258`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L258) | `def write_renderable(self, renderable)` |
| `PayloadConfig` | class | [`poc_tui/config.py:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L12) | `class PayloadConfig` |
| `__contains__` | method | [`poc_tui/config.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L53) | `def __contains__(self, key)` |
| `__getitem__` | method | [`poc_tui/config.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L47) | `def __getitem__(self, key)` |
| `__post_init__` | method | [`poc_tui/config.py:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L18) | `def __post_init__(self)` |
| `__setitem__` | method | [`poc_tui/config.py:50`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L50) | `def __setitem__(self, key, value)` |
| `get` | method | [`poc_tui/config.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L35) | `def get(self, key, default)` |
| `items` | method | [`poc_tui/config.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L44) | `def items(self)` |
| `keys` | method | [`poc_tui/config.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L41) | `def keys(self)` |
| `reload` | method | [`poc_tui/config.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L21) | `def reload(self)` |
| `save` | method | [`poc_tui/config.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L28) | `def save(self)` |
| `set` | method | [`poc_tui/config.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L38) | `def set(self, key, value)` |
| `PluginLoader` | class | [`poc_tui/plugin_loader.py:84`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L84) | `class PluginLoader` |
| `PluginSpec` | class | [`poc_tui/plugin_loader.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L29) | `class PluginSpec` |
| `_LuaAppProxy` | class | [`poc_tui/plugin_loader.py:291`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L291) | `class _LuaAppProxy` |
| `__init__` | method | [`poc_tui/plugin_loader.py:91`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L91) | `def __init__(self, config, base_dir)` |
| `__init__` | method | [`poc_tui/plugin_loader.py:294`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L294) | `def __init__(self, config)` |
| `_list_files` | method | [`poc_tui/plugin_loader.py:131`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L131) | `def _list_files(self, directory)` |
| `_load_lua_plugins` | method | [`poc_tui/plugin_loader.py:223`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L223) | `def _load_lua_plugins(self)` |
| `_load_tool_files` | method | [`poc_tui/plugin_loader.py:248`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L248) | `def _load_tool_files(self)` |
| `_load_yaml_addons` | method | [`poc_tui/plugin_loader.py:148`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L148) | `def _load_yaml_addons(self)` |
| `_lua_register` | method | [`poc_tui/plugin_loader.py:114`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L114) | `def _lua_register(self, name, func)` |
| `_register_tool` | method | [`poc_tui/plugin_loader.py:261`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L261) | `def _register_tool(self, data)` |
| `_register_yaml_addon` | method | [`poc_tui/plugin_loader.py:161`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L161) | `def _register_yaml_addon(self, data)` |
| `_replace_placeholders` | function | [`poc_tui/plugin_loader.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L41) | `def _replace_placeholders(command, params)` |
| `_setup_lua` | method | [`poc_tui/plugin_loader.py:105`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L105) | `def _setup_lua(self)` |
| `_subst` | function | [`poc_tui/plugin_loader.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L52) | `def _subst(match)` |
| `_validate_clone_url` | function | [`poc_tui/plugin_loader.py:62`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L62) | `def _validate_clone_url(url)` |
| `load_all` | method | [`poc_tui/plugin_loader.py:139`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L139) | `def load_all(self)` |
| `one_cmd` | method | [`poc_tui/plugin_loader.py:301`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L301) | `def one_cmd(self, cmd)` |
| `params` | method | [`poc_tui/plugin_loader.py:298`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L298) | `def params(self)` |
| `wrapper` | function | [`poc_tui/plugin_loader.py:117`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L117) | `def wrapper(arg)` |
| `wrapper` | function | [`poc_tui/plugin_loader.py:172`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L172) | `def wrapper(arg)` |
| `wrapper` | function | [`poc_tui/plugin_loader.py:269`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L269) | `def wrapper(arg)` |
| `main` | function | [`poc_tui/run.py:9`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/run.py#L9) | `def main()` |
| `TestLazyOwnTUIApp` | class | [`poc_tui/test_app.py:100`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L100) | `class TestLazyOwnTUIApp` |
| `TestShellBackend` | class | [`poc_tui/test_app.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L32) | `class TestShellBackend` |
| `_make_backend` | function | [`poc_tui/test_app.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L26) | `def _make_backend()` |
| `_run_async` | function | [`poc_tui/test_app.py:17`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L17) | `def _run_async(coro)` |
| `_t` | function | [`poc_tui/test_app.py:106`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L106) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:115`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L115) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:126`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L126) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:136`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L136) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:152`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L152) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:165`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L165) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:182`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L182) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:198`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L198) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:210`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L210) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:225`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L225) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:235`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L235) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:248`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L248) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:270`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L270) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:291`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L291) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:307`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L307) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:321`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L321) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:342`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L342) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:361`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L361) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:374`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L374) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:399`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L399) | `def _t()` |
| `_t` | function | [`poc_tui/test_app.py:414`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L414) | `def _t()` |
| `test_app_creates` | method | [`poc_tui/test_app.py:101`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L101) | `def test_app_creates(self)` |
| `test_app_starts_stops` | method | [`poc_tui/test_app.py:105`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L105) | `def test_app_starts_stops(self)` |
| `test_backend_ready` | method | [`poc_tui/test_app.py:234`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L234) | `def test_backend_ready(self)` |
| `test_buffer_cleared` | method | [`poc_tui/test_app.py:86`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L86) | `def test_buffer_cleared(self)` |
| `test_busy_command_shows_running_indicator` | method | [`poc_tui/test_app.py:373`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L373) | `def test_busy_command_shows_running_indicator(self)` |
| `test_command_output_visible_in_screenshot` | method | [`poc_tui/test_app.py:411`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L411) | `def test_command_output_visible_in_screenshot(self)` |
| `test_commands_queue_serialized` | method | [`poc_tui/test_app.py:318`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L318) | `def test_commands_queue_serialized(self)` |
| `test_execute_help` | method | [`poc_tui/test_app.py:135`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L135) | `def test_execute_help(self)` |
| `test_focus_returns_after_command` | method | [`poc_tui/test_app.py:341`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L341) | `def test_focus_returns_after_command(self)` |
| `test_get_aliases` | method | [`poc_tui/test_app.py:71`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L71) | `def test_get_aliases(self)` |
| `test_get_commands` | method | [`poc_tui/test_app.py:62`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L62) | `def test_get_commands(self)` |
| `test_history_down` | method | [`poc_tui/test_app.py:181`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L181) | `def test_history_down(self)` |
| `test_history_up` | method | [`poc_tui/test_app.py:164`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L164) | `def test_history_up(self)` |
| `test_init_sets_base_dir` | method | [`poc_tui/test_app.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L33) | `def test_init_sets_base_dir(self)` |
| `test_input_cleared_after_submit` | method | [`poc_tui/test_app.py:151`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L151) | `def test_input_cleared_after_submit(self)` |
| `test_input_has_focus` | method | [`poc_tui/test_app.py:125`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L125) | `def test_input_has_focus(self)` |
| `test_layout_all_panels_render_in_screenshot` | method | [`poc_tui/test_app.py:392`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L392) | `def test_layout_all_panels_render_in_screenshot(self)` |
| `test_output_renders_ansi_codes` | method | [`poc_tui/test_app.py:358`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L358) | `def test_output_renders_ansi_codes(self)` |
| `test_panels_visible` | method | [`poc_tui/test_app.py:114`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L114) | `def test_panels_visible(self)` |
| `test_q_is_quit_not_shell_alias` | method | [`poc_tui/test_app.py:288`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L288) | `def test_q_is_quit_not_shell_alias(self)` |
| `test_quit` | method | [`poc_tui/test_app.py:224`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L224) | `def test_quit(self)` |
| `test_quit_word_not_sent_to_backend` | method | [`poc_tui/test_app.py:304`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L304) | `def test_quit_word_not_sent_to_backend(self)` |
| `test_run_before_start` | method | [`poc_tui/test_app.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L37) | `def test_run_before_start(self)` |
| `test_run_help` | method | [`poc_tui/test_app.py:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L55) | `def test_run_help(self)` |
| `test_run_show` | method | [`poc_tui/test_app.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L48) | `def test_run_show(self)` |
| `test_set_and_show` | method | [`poc_tui/test_app.py:78`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L78) | `def test_set_and_show(self)` |
| `test_set_updates_dashboard` | method | [`poc_tui/test_app.py:247`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L247) | `def test_set_updates_dashboard(self)` |
| `test_show_command_output_in_log` | method | [`poc_tui/test_app.py:269`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L269) | `def test_show_command_output_in_log(self)` |
| `test_start_and_stop` | method | [`poc_tui/test_app.py:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L42) | `def test_start_and_stop(self)` |
| `test_tab_complete` | method | [`poc_tui/test_app.py:197`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L197) | `def test_tab_complete(self)` |
| `test_toggle_sidebar` | method | [`poc_tui/test_app.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py#L209) | `def test_toggle_sidebar(self)` |
| `_build_substitutions` | function | [`pwntomate.py:113`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/pwntomate.py#L113) | `def _build_substitutions(host_addr, port, toolname_value, basedir_value, tunnel)` |
| `_fix_sessions_owner` | function | [`pwntomate.py:143`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/pwntomate.py#L143) | `def _fix_sessions_owner()` |
| `_run_tool` | function | [`pwntomate.py:203`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/pwntomate.py#L203) | `def _run_tool(cmd)` |
| `build_command_map` | function | [`readmeneitor.py:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L104) | `def build_command_map(index_data)` |
| `convert_to_html` | function | [`readmeneitor.py:343`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L343) | `def convert_to_html(md_path, html_path)` |
| `extract_docstrings_from_dir` | function | [`readmeneitor.py:161`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L161) | `def extract_docstrings_from_dir(dirpath)` |
| `extract_docstrings_from_file` | function | [`readmeneitor.py:132`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L132) | `def extract_docstrings_from_file(filepath)` |
| `extract_functions_from_file` | function | [`readmeneitor.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L209) | `def extract_functions_from_file(filepath)` |
| `group_commands_by_phase` | function | [`readmeneitor.py:187`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L187) | `def group_commands_by_phase(cmd_map)` |
| `load_command_index` | function | [`readmeneitor.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L83) | `def load_command_index(index_path)` |
| `main` | function | [`readmeneitor.py:379`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L379) | `def main()` |
| `normalize_trailing_newline` | function | [`readmeneitor.py:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L74) | `def normalize_trailing_newline(output_path)` |
| `write_commands_md` | function | [`readmeneitor.py:276`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L276) | `def write_commands_md(cmd_map, docstrings, groups, output_path)` |
| `write_utils_md` | function | [`readmeneitor.py:241`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L241) | `def write_utils_md(functions, output_path)` |
| `banner` | function | [`run_topoexploit_agent.sh:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/run_topoexploit_agent.sh#L29) | `` |
| `start_api` | function | [`run_topoexploit_agent.sh:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/run_topoexploit_agent.sh#L38) | `` |
| `MigrationError` | class | [`scripts/activate_migrations.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L28) | `class MigrationError(Exception)` |
| `activate_migrated_file` | function | [`scripts/activate_migrations.py:75`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L75) | `def activate_migrated_file(migrated_path, dry_run)` |
| `extract_command_names` | function | [`scripts/activate_migrations.py:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L42) | `def extract_command_names(migrated_path)` |
| `find_in_lazyown` | function | [`scripts/activate_migrations.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L52) | `def find_in_lazyown(command_names)` |
| `find_migrated_sets` | function | [`scripts/activate_migrations.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L32) | `def find_migrated_sets()` |
| `main` | function | [`scripts/activate_migrations.py:88`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L88) | `def main()` |
| `remove_from_lazyown` | function | [`scripts/activate_migrations.py:62`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L62) | `def remove_from_lazyown(locations, dry_run)` |
| `classify_os` | function | [`scripts/backfill_addon_os_trigger.py:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L104) | `def classify_os(filename)` |
| `known_trigger` | function | [`scripts/backfill_addon_os_trigger.py:121`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L121) | `def known_trigger(name)` |
| `main` | function | [`scripts/backfill_addon_os_trigger.py:175`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L175) | `def main()` |
| `patch` | function | [`scripts/backfill_addon_os_trigger.py:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L141) | `def patch(path)` |
| `render_trigger` | function | [`scripts/backfill_addon_os_trigger.py:127`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L127) | `def render_trigger(trigger)` |
| `apply_interface` | function | [`scripts/broadcom_wps_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L166) | `` |
| `detect_interface` | function | [`scripts/broadcom_wps_drive.sh:151`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L151) | `` |
| `die` | function | [`scripts/broadcom_wps_drive.sh:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L55) | `` |
| `do_doctor` | function | [`scripts/broadcom_wps_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L348) | `` |
| `do_monitor` | function | [`scripts/broadcom_wps_drive.sh:235`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L235) | `` |
| `do_status` | function | [`scripts/broadcom_wps_drive.sh:325`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L325) | `` |
| `do_unmonitor` | function | [`scripts/broadcom_wps_drive.sh:247`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L247) | `` |
| `elevate` | function | [`scripts/broadcom_wps_drive.sh:200`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L200) | `` |
| `ensure_monitor_mode` | function | [`scripts/broadcom_wps_drive.sh:259`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L259) | `` |
| `has_scapy` | function | [`scripts/broadcom_wps_drive.sh:231`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L231) | `` |
| `have_sudo` | function | [`scripts/broadcom_wps_drive.sh:194`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L194) | `` |
| `interface_mode` | function | [`scripts/broadcom_wps_drive.sh:210`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L210) | `` |
| `interface_up` | function | [`scripts/broadcom_wps_drive.sh:216`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L216) | `` |
| `is_root` | function | [`scripts/broadcom_wps_drive.sh:190`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L190) | `` |
| `is_wireless` | function | [`scripts/broadcom_wps_drive.sh:162`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L162) | `` |
| `log` | function | [`scripts/broadcom_wps_drive.sh:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L53) | `` |
| `main` | function | [`scripts/broadcom_wps_drive.sh:404`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L404) | `` |
| `parse_flags` | function | [`scripts/broadcom_wps_drive.sh:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L81) | `` |
| `payload_value` | function | [`scripts/broadcom_wps_drive.sh:61`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L61) | `` |
| `python_bin` | function | [`scripts/broadcom_wps_drive.sh:227`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L227) | `` |
| `resolve_interface` | function | [`scripts/broadcom_wps_drive.sh:170`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L170) | `` |
| `run_fingerprint` | function | [`scripts/broadcom_wps_drive.sh:268`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L268) | `` |
| `run_yara` | function | [`scripts/broadcom_wps_drive.sh:308`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L308) | `` |
| `usage` | function | [`scripts/broadcom_wps_drive.sh:57`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L57) | `` |
| `warn` | function | [`scripts/broadcom_wps_drive.sh:54`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L54) | `` |
| `ManifestConfig` | class | [`scripts/check_contract_manifest.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L34) | `class ManifestConfig` |
| `__post_init__` | method | [`scripts/check_contract_manifest.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L53) | `def __post_init__(self)` |
| `_collect_doc_imports` | function | [`scripts/check_contract_manifest.py:163`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L163) | `def _collect_doc_imports(text)` |
| `_dotted_symbol_exists` | function | [`scripts/check_contract_manifest.py:112`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L112) | `def _dotted_symbol_exists(token, config)` |
| `_extract_dotted_tokens` | function | [`scripts/check_contract_manifest.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L209) | `def _extract_dotted_tokens(text, config)` |
| `_extract_path_tokens` | function | [`scripts/check_contract_manifest.py:138`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L138) | `def _extract_path_tokens(text, config)` |
| `_iter_table_cells` | function | [`scripts/check_contract_manifest.py:127`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L127) | `def _iter_table_cells(text)` |
| `_module_path` | function | [`scripts/check_contract_manifest.py:100`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L100) | `def _module_path(module, config)` |
| `_resolve` | method | [`scripts/check_contract_manifest.py:58`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L58) | `def _resolve(self, path)` |
| `_resolve_reference` | function | [`scripts/check_contract_manifest.py:154`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L154) | `def _resolve_reference(token, config)` |
| `_top_level_names` | function | [`scripts/check_contract_manifest.py:72`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L72) | `def _top_level_names(path)` |
| `check_manifest` | function | [`scripts/check_contract_manifest.py:176`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L176) | `def check_manifest(config)` |
| `main` | function | [`scripts/check_contract_manifest.py:229`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L229) | `def main(argv)` |
| `AuditConfig` | class | [`scripts/devtools/command_audit.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L25) | `class AuditConfig` |
| `argparser_commands` | function | [`scripts/devtools/command_audit.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L40) | `def argparser_commands(config)` |
| `audit` | function | [`scripts/devtools/command_audit.py:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L65) | `def audit(config)` |
| `main` | function | [`scripts/devtools/command_audit.py:105`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L105) | `def main(argv)` |
| `SmokeConfig` | class | [`scripts/devtools/core_smoke.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L20) | `class SmokeConfig` |
| `check_calls` | function | [`scripts/devtools/core_smoke.py:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L81) | `def check_calls()` |
| `check_surfaces` | function | [`scripts/devtools/core_smoke.py:64`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L64) | `def check_surfaces(config)` |
| `main` | function | [`scripts/devtools/core_smoke.py:118`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L118) | `def main()` |
| `compile_activity` | function | [`scripts/dirtyinit_drive.sh:255`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L255) | `` |
| `die` | function | [`scripts/dirtyinit_drive.sh:67`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L67) | `` |
| `do_auto` | function | [`scripts/dirtyinit_drive.sh:382`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L382) | `` |
| `do_build` | function | [`scripts/dirtyinit_drive.sh:265`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L265) | `` |
| `do_doctor` | function | [`scripts/dirtyinit_drive.sh:468`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L468) | `` |
| `do_extract` | function | [`scripts/dirtyinit_drive.sh:393`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L393) | `` |
| `do_help` | function | [`scripts/dirtyinit_drive.sh:525`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L525) | `` |
| `do_install` | function | [`scripts/dirtyinit_drive.sh:329`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L329) | `` |
| `do_launch` | function | [`scripts/dirtyinit_drive.sh:340`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L340) | `` |
| `do_logs` | function | [`scripts/dirtyinit_drive.sh:418`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L418) | `` |
| `do_run` | function | [`scripts/dirtyinit_drive.sh:412`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L412) | `` |
| `do_stage` | function | [`scripts/dirtyinit_drive.sh:402`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L402) | `` |
| `do_status` | function | [`scripts/dirtyinit_drive.sh:423`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L423) | `` |
| `find_android_jar` | function | [`scripts/dirtyinit_drive.sh:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L173) | `` |
| `find_build_tools` | function | [`scripts/dirtyinit_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L166) | `` |
| `find_java_tool` | function | [`scripts/dirtyinit_drive.sh:201`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L201) | `` |
| `find_ndk` | function | [`scripts/dirtyinit_drive.sh:152`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L152) | `` |
| `find_ndk_clang` | function | [`scripts/dirtyinit_drive.sh:185`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L185) | `` |
| `find_sdk` | function | [`scripts/dirtyinit_drive.sh:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L141) | `` |
| `log` | function | [`scripts/dirtyinit_drive.sh:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L65) | `` |
| `main` | function | [`scripts/dirtyinit_drive.sh:529`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L529) | `` |
| `pack_apk` | function | [`scripts/dirtyinit_drive.sh:211`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L211) | `` |
| `parse_flags` | function | [`scripts/dirtyinit_drive.sh:89`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L89) | `` |
| `payload_value` | function | [`scripts/dirtyinit_drive.sh:69`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L69) | `` |
| `require_adb` | function | [`scripts/dirtyinit_drive.sh:130`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L130) | `` |
| `require_device` | function | [`scripts/dirtyinit_drive.sh:134`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L134) | `` |
| `tap_button` | function | [`scripts/dirtyinit_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L348) | `` |
| `warn` | function | [`scripts/dirtyinit_drive.sh:66`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L66) | `` |
| `build_sbom` | function | [`scripts/generate_sbom.py:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L74) | `def build_sbom(with_ml)` |
| `collect_components` | function | [`scripts/generate_sbom.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L37) | `def collect_components(with_ml)` |
| `main` | function | [`scripts/generate_sbom.py:92`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L92) | `def main()` |
| `parse_requirement` | function | [`scripts/generate_sbom.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L25) | `def parse_requirement(line)` |
| `project_version` | function | [`scripts/generate_sbom.py:68`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L68) | `def project_version()` |
| `Journal` | class | [`scripts/journal.py:149`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L149) | `class Journal` |
| `JournalConfig` | class | [`scripts/journal.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L53) | `class JournalConfig` |
| `JournalError` | class | [`scripts/journal.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L48) | `class JournalError(RuntimeError)` |
| `_build_parser` | function | [`scripts/journal.py:245`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L245) | `def _build_parser()` |
| `_default_runner` | function | [`scripts/journal.py:124`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L124) | `def _default_runner(args)` |
| `_git_remote_slug` | function | [`scripts/journal.py:114`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L114) | `def _git_remote_slug()` |
| `_graphql` | method | [`scripts/journal.py:163`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L163) | `def _graphql(self, query, variables)` |
| `_run_git` | function | [`scripts/journal.py:90`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L90) | `def _run_git(args)` |
| `category_id` | method | [`scripts/journal.py:192`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L192) | `def category_id(self)` |
| `entries` | method | [`scripts/journal.py:223`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L223) | `def entries(self, limit)` |
| `from_git_remote` | method | [`scripts/journal.py:71`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L71) | `def from_git_remote(cls, remote, category)` |
| `main` | function | [`scripts/journal.py:264`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L264) | `def main(argv)` |
| `post` | method | [`scripts/journal.py:206`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L206) | `def post(self, title, body)` |
| `repo_id` | method | [`scripts/journal.py:184`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L184) | `def repo_id(self)` |
| `healthy` | function | [`scripts/lazy_llamacpp_serve.sh:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_llamacpp_serve.sh#L33) | `` |
| `ask` | function | [`scripts/lazy_llamacpp_setup.sh:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_llamacpp_setup.sh#L40) | `` |
| `_backup` | function | [`scripts/lazy_opencode_config.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L29) | `def _backup(path)` |
| `_hermes_path` | function | [`scripts/lazy_opencode_config.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L41) | `def _hermes_path()` |
| `_opencode_path` | function | [`scripts/lazy_opencode_config.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L36) | `def _opencode_path()` |
| `main` | function | [`scripts/lazy_opencode_config.py:150`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L150) | `def main(argv)` |
| `patch_hermes` | function | [`scripts/lazy_opencode_config.py:93`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L93) | `def patch_hermes(host)` |
| `patch_opencode` | function | [`scripts/lazy_opencode_config.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L46) | `def patch_opencode(set_default, host)` |
| `_LoopSettings` | class | [`scripts/mcp_call.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L52) | `class _LoopSettings` |
| `_ToolAnswer` | class | [`scripts/mcp_call.py:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L43) | `class _ToolAnswer` |
| `__init__` | method | [`scripts/mcp_call.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L46) | `def __init__(self, text, is_error)` |
| `_build_parser` | function | [`scripts/mcp_call.py:152`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L152) | `def _build_parser()` |
| `_call_once` | function | [`scripts/mcp_call.py:116`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L116) | `def _call_once(settings, command)` |
| `_extract_answer` | function | [`scripts/mcp_call.py:100`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L100) | `def _extract_answer(result)` |
| `_parse_arguments` | function | [`scripts/mcp_call.py:80`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L80) | `def _parse_arguments(raw)` |
| `_server_command` | function | [`scripts/mcp_call.py:61`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L61) | `def _server_command()` |
| `main` | function | [`scripts/mcp_call.py:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L173) | `def main(argv)` |
| `_append_methods` | function | [`scripts/migrate_commandsets.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L83) | `def _append_methods(clean_path, methods)` |
| `_extract_method_source` | function | [`scripts/migrate_commandsets.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L38) | `def _extract_method_source(source, method_name)` |
| `_find_class_end` | function | [`scripts/migrate_commandsets.py:69`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L69) | `def _find_class_end(source_lines)` |
| `_method_names_from_file` | function | [`scripts/migrate_commandsets.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L52) | `def _method_names_from_file(filepath)` |
| `main` | function | [`scripts/migrate_commandsets.py:158`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L158) | `def main()` |
| `merge_phase` | function | [`scripts/migrate_commandsets.py:117`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L117) | `def merge_phase(phase, dry_run)` |
| `_category_from_decorator` | function | [`scripts/migrate_lazyown.py:70`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L70) | `def _category_from_decorator(decorator)` |
| `_indent_level` | function | [`scripts/migrate_lazyown.py:84`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L84) | `def _indent_level(line)` |
| `build_migrated_module` | function | [`scripts/migrate_lazyown.py:124`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L124) | `def build_migrated_module(phase, category, methods)` |
| `extract_method` | function | [`scripts/migrate_lazyown.py:88`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L88) | `def extract_method(source, node)` |
| `main` | function | [`scripts/migrate_lazyown.py:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L173) | `def main()` |
| `rewrite_globals` | function | [`scripts/migrate_lazyown.py:96`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L96) | `def rewrite_globals(method_source)` |
| `changed_sources` | function | [`scripts/mutate.sh:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L33) | `` |
| `runners` | function | [`scripts/mutate.sh:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L29) | `` |
| `usage` | function | [`scripts/mutate.sh:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L40) | `` |
| `discover_runners` | function | [`scripts/mutation_gate.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L25) | `def discover_runners()` |
| `main` | function | [`scripts/mutation_gate.py:63`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L63) | `def main(argv)` |
| `run_runner` | function | [`scripts/mutation_gate.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L34) | `def run_runner(path, timeout_s)` |
| `fail` | function | [`scripts/publish_wiki.sh:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L38) | `` |
| `log` | function | [`scripts/publish_wiki.sh:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L37) | `` |
| `write_c2_api` | function | [`scripts/publish_wiki.sh:150`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L150) | `` |
| `write_footer` | function | [`scripts/publish_wiki.sh:207`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L207) | `` |
| `write_home` | function | [`scripts/publish_wiki.sh:58`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L58) | `` |
| `write_installation` | function | [`scripts/publish_wiki.sh:92`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L92) | `` |
| `write_plugins` | function | [`scripts/publish_wiki.sh:174`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L174) | `` |
| `write_sidebar` | function | [`scripts/publish_wiki.sh:188`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L188) | `` |
| `_build_parser` | function | [`scripts/read_journal.py:19`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/read_journal.py#L19) | `def _build_parser()` |
| `main` | function | [`scripts/read_journal.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/read_journal.py#L29) | `def main(argv)` |
| `check` | function | [`scripts/smoke_onboarding.sh:8`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/smoke_onboarding.sh#L8) | `` |
| `canonical_command_count` | function | [`scripts/sync_doc_stats.py:87`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L87) | `def canonical_command_count(root)` |

Next: [SYMBOLS_p25.md](Agent-SYMBOLS_p25)
