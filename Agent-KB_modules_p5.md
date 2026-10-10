# Subsystem: modules (page 5 of 11)
Previous: [KB_modules_p4.md](Agent-KB_modules_p4)

## modules/hash_cracker.py
- Doc: Hash cracking pipeline — John the Ripper and Hashcat integration.
- Layer: utility
- Language: py
- Symbols:
  - `CrackResult` (class, line 131) `class CrackResult`
  - `HashIdentifier` (class, line 144) `class HashIdentifier`
  - `HashCracker` (class, line 155) `class HashCracker`
  - `crack_secretsdump_output` (method, line 699) `def crack_secretsdump_output(filepath, wordlist, rhost)`
  - `__init__` (method, line 168) `def __init__(self, wordlist, rules, use_hashcat, timeout)`
  - `_resolve_wordlist` (method, line 182) `def _resolve_wordlist(self)`
  - `identify` (method, line 190) `def identify(self, line)`
  - `identify_file` (method, line 277) `def identify_file(self, filepath)`
  - `crack_hash` (method, line 299) `def crack_hash(self, hash_value, hash_type, wordlist)`
  - `crack_file` (method, line 353) `def crack_file(self, filepath, wordlist, hash_types)`
  - `import_to_db` (method, line 409) `def import_to_db(self, results, rhost, workspace_name)`
  - `_crack_hashcat` (method, line 458) `def _crack_hashcat(self, hash_value, hash_type, fmt_info, wordlist)`
  - `_crack_batch_hashcat` (method, line 504) `def _crack_batch_hashcat(self, idents, hash_type, fmt_info, wordlist)`
  - `_crack_john` (method, line 564) `def _crack_john(self, hash_value, hash_type, fmt_info, wordlist)`
  - `_crack_batch_john` (method, line 614) `def _crack_batch_john(self, idents, hash_type, fmt_info, wordlist)`
  - `_parse_hashcat_output` (method, line 675) `def _parse_hashcat_output(stdout, stderr, original)`
  - `_parse_john_show` (method, line 690) `def _parse_john_show(show_output, original)`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/db.py)
- Imported by: [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/security.py), [`tests/test_hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_hash_cracker.py)

## modules/hive_invoke.py
- Doc: modules/hive_invoke.py
- Layer: utility
- Language: py
- Symbols:
  - `_get_toposwarm` (function, line 50) `def _get_toposwarm()`
  - `_find_claude` (function, line 115) `def _find_claude()`
  - `_parse_argv` (function, line 120) `def _parse_argv(argv)`
  - `_run_print_mode` (function, line 150) `def _run_print_mode(prompt, effort, claude_bin)`
  - `_run_interactive_mode` (function, line 172) `def _run_interactive_mode(prompt, effort, claude_bin)`
  - `_run_toposwarm_mode` (function, line 205) `def _run_toposwarm_mode(prompt, effort, bridge)`
  - `main` (function, line 255) `def main(argv)`
- Depends on: [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/toposwarm_bridge.py)

## modules/hostdiscover.sh
- Layer: utility
- Language: sh
- Symbols:
  - `extract_ips_from_arp` (function, line 21)
  - `extract_listening_ips_from_netstat` (function, line 26)

## modules/ia_code_analysis.py
- Doc: CodeAnalyzer: Analyzes source code in a directory and its subdirectories.
- Layer: utility
- Language: py
- Symbols:
  - `CodeAnalyzer` (class, line 28) `class CodeAnalyzer`
  - `analyze_with_deepseek` (method, line 66) `def analyze_with_deepseek(code_content, file_path, mode)`
  - `save_results_to_json` (method, line 123) `def save_results_to_json(results, file_path)`
  - `start_analysis` (method, line 169) `def start_analysis(code_dir, mode)`
  - `parse_args` (method, line 178) `def parse_args()`
  - `__init__` (method, line 33) `def __init__(self, mode)`
  - `analyze_directory` (method, line 37) `def analyze_directory(self, directory)`
  - `analyze_code_file` (method, line 49) `def analyze_code_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/console.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/logging_config.py)

## modules/ia_logs_analysis.py
- Doc: Author: Your Name Email: youremail@example.com Creation Date: 10/06/2024 License: GPL v3...
- Layer: utility
- Language: py
- Symbols:
  - `LogFileHandler` (class, line 54) `class LogFileHandler(FileSystemEventHandler)`
  - `analyze_with_deepseek` (method, line 94) `def analyze_with_deepseek(log_content, mode)`
  - `start_monitoring` (method, line 147) `def start_monitoring(log_dir, mode)`
  - `parse_args` (method, line 168) `def parse_args()`
  - `__init__` (method, line 59) `def __init__(self, mode)`
  - `on_modified` (method, line 64) `def on_modified(self, event)`
  - `analyze_log_file` (method, line 75) `def analyze_log_file(self, file_path)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/console.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/logging_config.py)

## modules/ia_network_analysis.py
- Doc: Autor: grisun0 Fecha de creación: 30/01/2025 Licencia: GPL v3  Descripción: Bot de monitoreo de...
- Layer: utility
- Language: py
- Symbols:
  - `analyze_with_deepseek` (function, line 39) `def analyze_with_deepseek(packet_info, mode)`
  - `packet_callback` (function, line 91) `def packet_callback(packet, mode)`
  - `start_monitoring` (function, line 130) `def start_monitoring(interface, timeout, mode)`
  - `parse_args` (function, line 154) `def parse_args()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/console.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/logging_config.py)

## modules/icmp_client.py
- Doc: encrypt_data: Encrypt bytes with AES-256-GCM returning ``nonce || ciphertext || tag``.
- Layer: infrastructure
- Language: py
- Symbols:
  - `encrypt_data` (function, line 18) `def encrypt_data(data, key)`
  - `decrypt_data` (function, line 34) `def decrypt_data(data, key)`
  - `check_sudo` (function, line 57) `def check_sudo()`
  - `checksum` (function, line 64) `def checksum(source_string)`
  - `send_icmp_packet` (function, line 82) `def send_icmp_packet(dest_addr, data, key)`
  - `receive_icmp_reply` (function, line 117) `def receive_icmp_reply(sock)`
  - `main` (function, line 130) `def main()`

## modules/icmp_server.py
- Doc: encrypt_data: Encrypt bytes with AES-256-GCM returning ``nonce || ciphertext || tag``.
- Layer: utility
- Language: py
- Symbols:
  - `check_sudo` (function, line 44) `def check_sudo()`
  - `encrypt_data` (function, line 55) `def encrypt_data(data, key)`
  - `decrypt_data` (function, line 71) `def decrypt_data(data, key)`
  - `execute_command` (function, line 93) `def execute_command(command)`
  - `send_icmp_reply` (function, line 112) `def send_icmp_reply(sock, addr, data, key)`
  - `checksum` (function, line 132) `def checksum(source_string)`
  - `handle_packet` (function, line 150) `def handle_packet(packet, addr, key, sock)`
  - `listen_for_icmp` (function, line 175) `def listen_for_icmp(interface, key)`
  - `main` (function, line 202) `def main()`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/logging_config.py)
- Imported by: [`tests/test_security_hardening_v3.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_security_hardening_v3.py), [`tests/test_security_hardening_v5.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_security_hardening_v5.py)

## modules/img2bin.py
- Layer: utility
- Language: py
- Symbols:
  - `imagen_a_binario` (function, line 7) `def imagen_a_binario(imagen_input, binario_output, block_size)`
  - `main` (function, line 43) `def main()`

## modules/intelligence_engine.py
- Doc: IntelligenceEngine — unified collection→analysis→intelligence pipeline.
- Layer: utility
- Language: py
- Symbols:
  - `IntelligenceConfig` (class, line 57) `class IntelligenceConfig`
  - `CollectedFact` (class, line 78) `class CollectedFact`
  - `IntelligenceAssessment` (class, line 93) `class IntelligenceAssessment`
  - `CounterIntelFinding` (class, line 108) `class CounterIntelFinding`
  - `IntelligenceEngine` (class, line 119) `class IntelligenceEngine`
  - `get_intelligence_engine` (method, line 931) `def get_intelligence_engine(config)`
  - `__init__` (method, line 142) `def __init__(self, config)`
  - `collect_from_scan` (method, line 153) `def collect_from_scan(self, target)`
  - `collect_from_tool` (method, line 255) `def collect_from_tool(self, output, tool, host)`
  - `collect_from_estorides` (method, line 292) `def collect_from_estorides(self, target)`
  - `collect_from_nuclei` (method, line 334) `def collect_from_nuclei(self, target)`
  - `collect_from_yara` (method, line 376) `def collect_from_yara(self, target_path)`
  - `collect_from_factstore` (method, line 415) `def collect_from_factstore(self)`
  - `analyze` (method, line 477) `def analyze(self)`
  - `_correlate_services_to_vulns` (method, line 494) `def _correlate_services_to_vulns(self)`
  - `_match_known_vulns` (method, line 537) `def _match_known_vulns(fact)`
  - `_correlate_creds_to_hosts` (method, line 565) `def _correlate_creds_to_hosts(self)`
  - `_correlate_domains_to_infrastructure` (method, line 588) `def _correlate_domains_to_infrastructure(self)`
  - `_rank_targets` (method, line 604) `def _rank_targets(self)`
  - `_detect_killchain_gaps` (method, line 644) `def _detect_killchain_gaps(self)`
  - `produce_intelligence` (method, line 685) `def produce_intelligence(self)`
  - `_map_category_to_mitre` (method, line 700) `def _map_category_to_mitre(category)`
  - `produce_counter_intelligence` (method, line 715) `def produce_counter_intelligence(self)`
  - `disseminate` (method, line 765) `def disseminate(self)`
  - `run_full_cycle` (method, line 845) `def run_full_cycle(self, target)`
  - `get_intel_report` (method, line 874) `def get_intel_report(self)`
  - `_is_placeholder` (method, line 925) `def _is_placeholder(value)`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/estorides_importer.py), [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/integrations/nuclei_bridge.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/integrations/nuclei_parser.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/obs_parser.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py), [`modules/yara_scanner.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py)
- Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/mcp_bridge.py), [`cli/commands/recon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/recon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py), [`tests/test_intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_intelligence_engine.py)

## modules/intercept.py
- Doc: User-configurable tool-call interception layer with human-in-loop approvals.
- Layer: utility
- Language: py
- Symbols:
  - `InterceptAction` (class, line 21) `class InterceptAction(str, Enum)`
  - `InterceptConfig` (class, line 33) `class InterceptConfig`
  - `InterceptRule` (class, line 50) `class InterceptRule`
  - `PendingApproval` (class, line 77) `class PendingApproval`
  - `InterceptVerdict` (class, line 92) `class InterceptVerdict`
  - `builtin_rules` (method, line 101) `def builtin_rules()`
  - `Interceptor` (class, line 120) `class Interceptor`
  - `Guard` (class, line 217) `class Guard`
  - `__post_init__` (method, line 61) `def __post_init__(self)`
  - `matches` (method, line 68) `def matches(self, tool, command)`
  - `__init__` (method, line 123) `def __init__(self, rules, ask_timeout_sec)`
  - `rules` (method, line 134) `def rules(self)`
  - `add_rule` (method, line 139) `def add_rule(self, rule)`
  - `remove_rule` (method, line 145) `def remove_rule(self, pattern)`
  - `evaluate` (method, line 154) `def evaluate(self, tool, command)`
  - `decide` (method, line 182) `def decide(self, approval_id, decision)`
  - `pending_approvals` (method, line 196) `def pending_approvals(self)`
  - `approval_status` (method, line 211) `def approval_status(self, approval_id)`
  - `__init__` (method, line 220) `def __init__(self, interceptor)`
  - `interceptor` (method, line 228) `def interceptor(self)`
  - `check` (method, line 232) `def check(self, tool, command)`
  - `record_failure` (method, line 242) `def record_failure(self, source)`
  - `audit_log` (method, line 247) `def audit_log(self, limit)`
  - `attribution` (method, line 252) `def attribution(self)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/enum.py)
- Imported by: [`cli/commands/artex.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/artex.py), [`skills/lazyown_artex_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_artex_bridge.py), [`tests/test_artex_ports_c01_c03.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_artex_ports_c01_c03.py)

## modules/internal_discover.sh
- Layer: utility
- Language: sh

## modules/iptables_portforward.sh
- Layer: utility
- Language: sh
- Symbols:
  - `display_usage` (function, line 29)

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
- Imported by: [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/cloud_attacks.py)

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
  - `priority` (method, line 172) `def priority(target)`
- Depends on: [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/kerberos_core.py)
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/active_directory.py)

## modules/kerberos_core.py
- Doc: Native Kerberos protocol library — AS-REQ, TGS-REQ, ticket parsing, encryption.
- Layer: utility
- Language: py
- Symbols:
  - `KerberosPrincipal` (class, line 139) `class KerberosPrincipal`
  - `EncryptedData` (class, line 157) `class EncryptedData`
  - `KerberosTicket` (class, line 172) `class KerberosTicket`
  - `PACSignature` (class, line 213) `class PACSignature`
  - `PACInfo` (class, line 228) `class PACInfo`
  - `TGSRequest` (class, line 249) `class TGSRequest`
  - `KerberosCrypto` (class, line 271) `class KerberosCrypto`
  - `KerberosCore` (class, line 407) `class KerberosCore`
  - `KerberosErrorParser` (class, line 683) `class KerberosErrorParser`
  - `TicketValidator` (class, line 702) `class TicketValidator`
  - `to_string` (method, line 152) `def to_string(self)`
  - `has_flag` (method, line 207) `def has_flag(self, flag_name)`
  - `__init__` (method, line 277) `def __init__(self)`
  - `derive_aes_key` (method, line 282) `def derive_aes_key(password, salt, etype)`
  - `derive_rc4_key` (method, line 318) `def derive_rc4_key(password)`
  - `aes_encrypt` (method, line 329) `def aes_encrypt(self, key, plaintext, usage)`
  - `aes_decrypt` (method, line 361) `def aes_decrypt(self, key, ciphertext, usage)`
  - `compute_checksum` (method, line 389) `def compute_checksum(key, data, etype)`
  - `__init__` (method, line 421) `def __init__(self, domain, dc_host, dc_ip)`
  - `get_supported_etypes` (method, line 427) `def get_supported_etypes(self)`
  - `build_as_req` (method, line 435) `def build_as_req(self, username, domain, password, etype)`
  - `build_tgs_req` (method, line 489) `def build_tgs_req(self, params)`
  - `parse_as_rep` (method, line 534) `def parse_as_rep(self, as_rep_data, key, etype)`
  - `parse_tgs_rep` (method, line 550) `def parse_tgs_rep(self, tgs_rep_data, session_key, etype)`
  - `decrypt_ticket` (method, line 563) `def decrypt_ticket(self, ticket_data, key, etype)`
  - `parse_pac` (method, line 588) `def parse_pac(self, pac_data)`
  - `_parse_pac_buffer` (method, line 622) `def _parse_pac_buffer(pac, buf_type, buf_data)`
  - `_build_pa_enc_timestamp` (method, line 640) `def _build_pa_enc_timestamp(self, key, etype, timestamp)`
  - `_parse_kdc_rep` (method, line 653) `def _parse_kdc_rep(self, data, key, etype, rep_type)`
  - `_rc4_encrypt` (method, line 667) `def _rc4_encrypt(key, data, usage)`
  - `_rc4_decrypt` (method, line 676) `def _rc4_decrypt(key, data, usage)`
  - `parse_error` (method, line 687) `def parse_error(error_data)`
  - `is_expired` (method, line 706) `def is_expired(endtime, grace_period)`
  - `validate_flags` (method, line 719) `def validate_flags(ticket, required_flags)`
  - `validate_pac_checksums` (method, line 735) `def validate_pac_checksums(pac)`
- Imported by: [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/kerberoasting.py), [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/kerberos_tickets.py)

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
- Depends on: [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/kerberos_core.py)
- Imported by: [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/active_directory.py)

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
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/killchain.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py)

## modules/killchain.py
- Doc: Unified kill-chain — single source of truth consumed by all surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `KillChainConfig` (class, line 38) `class KillChainConfig`
  - `PhaseStatus` (class, line 136) `class PhaseStatus`
  - `KillChain` (class, line 145) `class KillChain`
  - `get_killchain` (method, line 440) `def get_killchain()`
  - `world_model_path` (method, line 116) `def world_model_path(self)`
  - `phase_index` (method, line 120) `def phase_index(self, phase)`
  - `is_valid_phase` (method, line 127) `def is_valid_phase(self, phase)`
  - `config` (method, line 154) `def config()`
  - `phases` (method, line 159) `def phases()`
  - `phase_labels` (method, line 164) `def phase_labels()`
  - `phase_colors` (method, line 169) `def phase_colors()`
  - `phase_rich_colors` (method, line 174) `def phase_rich_colors()`
  - `engagement_phase_to_cli` (method, line 179) `def engagement_phase_to_cli(engagement_value)`
  - `cli_phase_to_host_state` (method, line 191) `def cli_phase_to_host_state(phase)`
  - `current_phase` (method, line 204) `def current_phase(world_model_path)`
  - `advance_phase` (method, line 251) `def advance_phase(new_phase, world_model_path)`
  - `get_progress` (method, line 315) `def get_progress(world_model_path)`
  - `compact_progress` (method, line 364) `def compact_progress(current_phase, phases_entered)`
  - `phases_for_display` (method, line 384) `def phases_for_display()`
  - `phase_index` (method, line 395) `def phase_index(phase)`
  - `snapshot` (method, line 400) `def snapshot(world_model_path)`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py)
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/ai.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/dashboard_tui.py), [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/killchain.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/ops_commands.py), [`cli/recon_plan.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/recon_plan.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/tips_engine.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py), [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazygui/panels/killchain_panel.py), [`modules/kill_chain_viz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/kill_chain_viz.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/lazyown_bridge.py), [`modules/opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/opsec_scorer.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/core_smoke.py), [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/constants.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py), [`tests/test_killchain_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_killchain_snapshot.py), [`tests/test_killchain_unified_v2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_killchain_unified_v2.py)

## modules/kivi.py
- Layer: utility
- Language: py
- Symbols:
  - `ReverseShellApp` (class, line 11) `class ReverseShellApp(App)`
  - `build` (method, line 12) `def build(self)`
  - `connect_to_server` (method, line 27) `def connect_to_server(self, instance)`

## modules/lazy_rbac.py
- Doc: modules/lazy_rbac.py
- Layer: presentation
- Language: py
- Symbols:
  - `Role` (class, line 55) `class Role(Enum)`
  - `Permission` (class, line 66) `class Permission(Enum)`
  - `_UsersFileUnreadable` (class, line 115) `class _UsersFileUnreadable(Exception)`
  - `RBACUser` (class, line 124) `class RBACUser`
  - `RBACStore` (class, line 210) `class RBACStore`
  - `_generate_recovery_codes` (method, line 356) `def _generate_recovery_codes(count)`
  - `TenantConfig` (class, line 368) `class TenantConfig`
  - `TenantManager` (class, line 394) `class TenantManager`
  - `_slugify` (method, line 514) `def _slugify(name)`
  - `init_rbac_store` (method, line 523) `def init_rbac_store(users_path)`
  - `init_tenant_manager` (method, line 527) `def init_tenant_manager(payloads_dir, config_path, default_payload)`
  - `require_role` (method, line 539) `def require_role()`
  - `require_permission` (method, line 565) `def require_permission()`
  - `require_mfa` (method, line 596) `def require_mfa(f)`
  - `_get_rbac_user` (method, line 619) `def _get_rbac_user(flask_user)`
  - `_get_rbac_store` (method, line 632) `def _get_rbac_store()`
  - `get_rbac_store` (method, line 639) `def get_rbac_store()`
  - `set_rbac_store` (method, line 643) `def set_rbac_store(store)`
  - `get_tenant_manager` (method, line 648) `def get_tenant_manager()`
  - `set_tenant_manager` (method, line 655) `def set_tenant_manager(tm)`
  - `check_cli_permission` (method, line 660) `def check_cli_permission(username, permission)`
  - `get_user_role` (method, line 672) `def get_user_role(username)`
  - `generate_mfa_qr_url` (method, line 680) `def generate_mfa_qr_url(secret, username)`
  - `generate_qr_svg` (method, line 689) `def generate_qr_svg(data)`
  - `_qr_choose_version` (method, line 744) `def _qr_choose_version(data)`
  - `_qr_ec_codewords` (method, line 752) `def _qr_ec_codewords(version)`
  - `_qr_encode_alphanumeric` (method, line 757) `def _qr_encode_alphanumeric(data, version)`
  - `_qr_data_bits_for_version` (method, line 812) `def _qr_data_bits_for_version(version)`
  - `_qr_blank_matrix` (method, line 823) `def _qr_blank_matrix(version)`
  - `_qr_place_dark_module` (method, line 832) `def _qr_place_dark_module(matrix, size, version)`
  - `_qr_add_format_info` (method, line 836) `def _qr_add_format_info(modules, size, ecl_bits, mask)`
  - `_qr_svg_error` (method, line 860) `def _qr_svg_error(msg)`
  - `_qr_place_finders` (method, line 869) `def _qr_place_finders(matrix, size)`
  - `_qr_place_timing` (method, line 878) `def _qr_place_timing(matrix, size)`
  - `_qr_data_bits_positions` (method, line 884) `def _qr_data_bits_positions(matrix, size)`
  - `_bits_to_bytes` (method, line 903) `def _bits_to_bytes(bits, data_bits)`
  - `_reed_solomon_encode` (method, line 914) `def _reed_solomon_encode(data, ec_words)`
  - `_qr_best_mask` (method, line 950) `def _qr_best_mask(modules, size)`
  - `_qr_apply_mask` (method, line 963) `def _qr_apply_mask(modules, size, mask)`
  - `_qr_penalty` (method, line 996) `def _qr_penalty(modules, size)`
  - `_qr_render_svg` (method, line 1058) `def _qr_render_svg(modules, size, modules_per_pixel)`
  - `valid_roles` (method, line 62) `def valid_roles(cls)`
  - `to_dict` (method, line 136) `def to_dict(self)`
  - `from_dict` (method, line 140) `def from_dict(cls, data)`
  - `get_role` (method, line 164) `def get_role(self)`
  - `has_permission` (method, line 170) `def has_permission(self, permission)`
  - `can_manage_role` (method, line 174) `def can_manage_role(self, target_role)`
  - `get_mfa_provisioning_uri` (method, line 182) `def get_mfa_provisioning_uri(self)`
  - `verify_totp` (method, line 187) `def verify_totp(self, token)`
  - `verify_recovery_code` (method, line 192) `def verify_recovery_code(self, code)`
  - `consume_recovery_code` (method, line 200) `def consume_recovery_code(self, code)`
  - `__init__` (method, line 213) `def __init__(self, users_path)`
  - `_read_users` (method, line 217) `def _read_users(self)`
  - `_write_users` (method, line 232) `def _write_users(self, users)`
  - `load_all` (method, line 245) `def load_all(self)`
  - `find_by_id` (method, line 249) `def find_by_id(self, user_id)`
  - `find_by_username` (method, line 255) `def find_by_username(self, username)`
  - `save` (method, line 261) `def save(self, user)`
  - `create_user` (method, line 274) `def create_user(self, username, password_hash, role, tenant_id)`
  - `delete_user` (method, line 295) `def delete_user(self, user_id)`
  - `update_role` (method, line 304) `def update_role(self, user_id, new_role)`
  - `enable_mfa` (method, line 314) `def enable_mfa(self, user_id)`
  - `disable_mfa` (method, line 324) `def disable_mfa(self, user_id)`
  - `consume_recovery_code` (method, line 334) `def consume_recovery_code(self, user_id, code)`
  - `ensure_admin` (method, line 343) `def ensure_admin(self, username, password_hash)`
  - `from_payload` (method, line 377) `def from_payload(cls, tenant_id, name, payload_path)`
  - `to_dict` (method, line 386) `def to_dict(self)`
  - `from_dict` (method, line 390) `def from_dict(cls, data)`
  - `__init__` (method, line 397) `def __init__(self, payloads_dir, config_path, default_payload)`
  - `_load_config` (method, line 410) `def _load_config(self)`
  - `_save_config` (method, line 421) `def _save_config(self)`
  - `list_tenants` (method, line 431) `def list_tenants(self)`
  - `get_active` (method, line 434) `def get_active(self)`
  - `get_active_payload_path` (method, line 439) `def get_active_payload_path(self)`
  - `get_active_sessions_dir` (method, line 445) `def get_active_sessions_dir(self)`
  - `get_payload_for_tenant` (method, line 451) `def get_payload_for_tenant(self, tenant_id)`
  - `create_tenant` (method, line 457) `def create_tenant(self, name, base_payload)`
  - `switch_tenant` (method, line 486) `def switch_tenant(self, tenant_id)`
  - `delete_tenant` (method, line 495) `def delete_tenant(self, tenant_id)`
  - `ensure_default_tenant` (method, line 504) `def ensure_default_tenant(self)`
  - `decorator` (method, line 542) `def decorator(f)`
  - `decorator` (method, line 568) `def decorator(f)`
  - `decorated` (method, line 600) `def decorated()`
  - `gf_mul` (method, line 927) `def gf_mul(a, b)`
  - `decorated` (method, line 544) `def decorated()`
  - `decorated` (method, line 570) `def decorated()`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/enum.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py)
- Imported by: [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/session_ops.py), [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/engagement_hooks.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/tips_engine.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/auth.py), [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/users.py), [`lazyc2/models.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/models.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/cli_auth.py), [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/collab_bp.py)


Next: [KB_modules_p6.md](Agent-KB_modules_p6)
