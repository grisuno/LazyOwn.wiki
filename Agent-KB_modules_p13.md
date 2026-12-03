# Subsystem: modules (page 13 of 20)
Previous: [KB_modules_p12.md](Agent-KB_modules_p12)

## modules/lazy_triage.py
- Doc: Triage doctrine: evidence floors, verdict algebra and signature dedup.
- Layer: utility
- Language: py
- Symbols:
  - `rank` (function, line 42) `def rank(verdict)`
  - `hard_evidence` (function, line 47) `def hard_evidence(kind, facts)`
  - `apply_rules` (function, line 80) `def apply_rules(verdict, kind, facts)`
  - `signature_for` (function, line 108) `def signature_for(kind, fields)`
  - `SignatureStore` (class, line 135) `class SignatureStore`
  - `__init__` (method, line 138) `def __init__(self, sessions_dir, ttl)`
  - `fresh_signature` (method, line 144) `def fresh_signature(self, signature, now)`
  - `reset` (method, line 162) `def reset(self)`
  - `_load` (method, line 166) `def _load(self)`
  - `_save` (method, line 176) `def _save(self, store)`
- Imported by: [`tests/test_lazy_triage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_triage.py)

## modules/lazy_verify.py
- Doc: Structured read-only verification of loop findings.
- Layer: utility
- Language: py
- Symbols:
  - `_cap` (function, line 50) `def _cap(text, cap)`
  - `_host_port` (function, line 55) `def _host_port(finding_text, poc)`
  - `plan_checks` (function, line 82) `def plan_checks(finding_text, poc)`
  - `_nmap_available` (function, line 135) `def _nmap_available()`
  - `run_check` (function, line 145) `def run_check(check, executor)`
  - `verdict_from_checks` (function, line 221) `def verdict_from_checks(checks_results)`
  - `verify_finding` (function, line 239) `def verify_finding(finding_text, poc, executor)`
  - `_add` (function, line 102) `def _add(kind, command, check_port)`
- Depends on: [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py)

## modules/lazy_world_diff.py
- Doc: World-surface diff: host snapshots, change detection, ghost liveness.
- Layer: utility
- Language: py
- Symbols:
  - `SurfaceChange` (class, line 65) `class SurfaceChange`
  - `host_snapshot` (function, line 78) `def host_snapshot(world, ip)`
  - `snapshot_fingerprint` (function, line 119) `def snapshot_fingerprint(state)`
  - `_port_number` (function, line 124) `def _port_number(key)`
  - `diff_snapshots` (function, line 131) `def diff_snapshots(before, after)`
  - `_changes_path` (function, line 172) `def _changes_path(sessions_dir)`
  - `_load_changes` (function, line 176) `def _load_changes(sessions_dir)`
  - `_as_change` (function, line 192) `def _as_change(change)`
  - `record_changes` (function, line 200) `def record_changes(changes, sessions_dir, now)`
  - `recent_changes` (function, line 260) `def recent_changes(sessions_dir, days, host)`
  - `prune_changes` (function, line 270) `def prune_changes(sessions_dir, keep_days)`
  - `load_host_snapshots` (function, line 290) `def load_host_snapshots(sessions_dir)`
  - `save_host_snapshots` (function, line 301) `def save_host_snapshots(snapshots, sessions_dir)`
  - `campaign_snapshots` (function, line 312) `def campaign_snapshots(sessions_dir)`
  - `ghost_endpoints` (function, line 366) `def ghost_endpoints(snapshot, limit)`
  - `name_resolves` (function, line 395) `def name_resolves(host, resolver)`
  - `_default_resolve` (function, line 406) `def _default_resolve(host)`
  - `_default_probe` (function, line 415) `def _default_probe(ip, port, scheme, host)`
  - `load_ghosts` (function, line 435) `def load_ghosts(sessions_dir)`
  - `ghost_state_apply` (function, line 447) `def ghost_state_apply(host, answers, sessions_dir, now)`
  - `find_ghost_hosts` (function, line 489) `def find_ghost_hosts(candidates, snapshots, checker, resolver, cap)`
  - `snapshot_engagement` (function, line 528) `def snapshot_engagement(sessions_dir, now, world)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/intel_fusion.py), [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_hostscore.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/sinks/world_diff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/sinks/world_diff.py), [`tests/test_lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_world_diff.py), [`tests/test_mediation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mediation.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_world_diff_retest.py)

## modules/lazyatack.sh
- Doc: Nombre del script: lazyatack.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `mostrar_ayuda` (function, line 21)
  - `validar_ip` (function, line 33)
  - `validar_url` (function, line 49)
  - `descargar_seclists` (function, line 107)
  - `escanear_puertos` (function, line 115)
  - `escanear_puertos_especificos` (function, line 121)
  - `enumerar_http` (function, line 127)
  - `iniciar_servidor_http` (function, line 133)
  - `configurar_netcat` (function, line 139)
  - `enviar_archivo_netcat` (function, line 145)
  - `verificar_conectividad` (function, line 151)
  - `verificar_curl` (function, line 158)
  - `configurar_shell_reversa` (function, line 165)
  - `escuchar_shell` (function, line 171)
  - `monitorear_procesos` (function, line 177)
  - `ejecutar_wfuzz` (function, line 188)
  - `comprobar_sudo` (function, line 194)
  - `explotar_lfi` (function, line 200)
  - `configurar_tty` (function, line 206)
  - `eliminar_archivos` (function, line 217)
  - `obtener_root_shell` (function, line 223)
  - `enumerar_suid` (function, line 230)
  - `listar_timers` (function, line 236)
  - `comprobar_rutas` (function, line 242)
  - `abusar_tar` (function, line 248)
  - `enumerar_puertos` (function, line 254)
  - `eliminar_contenedores_docker` (function, line 260)
  - `escanear_red` (function, line 266)
  - `menu_servidor` (function, line 272)
  - `menu_cliente` (function, line 307)

## modules/lazybox.py
- Doc: LazyBox — gym catalogue, launch surface and gamification intelligence.
- Layer: utility
- Language: py
- Symbols:
  - `_challenge_rows` (function, line 29) `def _challenge_rows()`
  - `_scenario_rows` (function, line 60) `def _scenario_rows()`
  - `_winbox_lab_row` (function, line 93) `def _winbox_lab_row()`
  - `_external_lab_row` (function, line 132) `def _external_lab_row()`
  - `_vm_lab_rows` (function, line 169) `def _vm_lab_rows()`
  - `_operator_state` (function, line 187) `def _operator_state()`
  - `scoreboard` (function, line 197) `def scoreboard()`
  - `challenge_intel` (function, line 215) `def challenge_intel(challenge_id)`
  - `_killchain_snapshot` (function, line 253) `def _killchain_snapshot()`
  - `_attempt_history` (function, line 263) `def _attempt_history(challenge_id)`
  - `catalogue` (function, line 275) `def catalogue()`
  - `start_challenge` (function, line 299) `def start_challenge(challenge_id, target, spin_lab, notify)`
  - `submit_challenge` (function, line 312) `def submit_challenge(techniques_used, success, run_id)`
  - `stop_challenges` (function, line 324) `def stop_challenges(selector)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/engagement_state.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/engagement_state.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/killchain.py), [`modules/lab_runtime.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lab_runtime.py), [`modules/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/voidbox_gym.py)
- Imported by: [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/lazybox.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazybox.py)

## modules/lazybrutesshuserenum.sh
- Doc: Función para manejar el interruptor de señal Ctrl+C
- Layer: utility
- Language: sh

## modules/lazyclonewars.sh
- Doc: Lista de repositorios (nombre y URL)
- Layer: utility
- Language: sh

## modules/lazycloud.py
- Doc: Cloud-native attack module for AWS, Azure, and GCP.
- Layer: utility
- Language: py
- Symbols:
  - `CloudResource` (class, line 87) `class CloudResource`
  - `CloudFinding` (class, line 98) `class CloudFinding`
  - `CloudMetadataHarvester` (class, line 108) `class CloudMetadataHarvester`
  - `CloudBucketEnumerator` (class, line 248) `class CloudBucketEnumerator`
  - `CloudIAMEnumerator` (class, line 342) `class CloudIAMEnumerator`
  - `CloudScanner` (class, line 390) `class CloudScanner`
  - `__init__` (method, line 111) `def __init__(self, timeout)`
  - `session` (method, line 116) `def session(self)`
  - `_get` (method, line 122) `def _get(self, url, headers)`
  - `harvest_aws` (method, line 139) `def harvest_aws(self)`
  - `harvest_azure` (method, line 184) `def harvest_azure(self)`
  - `harvest_gcp` (method, line 208) `def harvest_gcp(self)`
  - `harvest_all` (method, line 231) `def harvest_all(self)`
  - `__init__` (method, line 251) `def __init__(self, timeout)`
  - `session` (method, line 256) `def session(self)`
  - `_check_url` (method, line 262) `def _check_url(self, url)`
  - `enumerate_s3` (method, line 278) `def enumerate_s3(self, prefix, buckets)`
  - `enumerate_azure_storage` (method, line 303) `def enumerate_azure_storage(self, prefix, accounts)`
  - `enumerate_gcp_storage` (method, line 321) `def enumerate_gcp_storage(self, prefix, buckets)`
  - `enumerate_aws_iam` (method, line 345) `def enumerate_aws_iam(self, access_key, secret_key, session_token)`
  - `__init__` (method, line 393) `def __init__(self, target_domain, timeout)`
  - `full_scan` (method, line 400) `def full_scan(self, target_prefix, sessions_dir)`
  - `quick_metadata` (method, line 456) `def quick_metadata(self)`
  - `quick_buckets` (method, line 460) `def quick_buckets(self, prefix)`
  - `_aws_sig` (function, line 361) `def _aws_sig(key, msg)`
  - `_sign` (function, line 364) `def _sign(key, msg)`
- Imported by: [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/cloud.py)

## modules/lazycurl.sh
- Doc: Nombre del script: lazycurl.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `ctrl_c` (function, line 23)
  - `show_help` (function, line 29)
  - `execute_curl` (function, line 52)

## modules/lazydorks.py
- Doc: LazyDorks: target-aware Google and GitHub dork generator for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `categories` (function, line 96) `def categories()`
  - `queries` (function, line 101) `def queries(category, domain, org)`
  - `all_queries` (function, line 123) `def all_queries(domain, org)`
  - `write_report` (function, line 137) `def write_report(path, domain, org)`

## modules/lazyencoder_decoder.py
- Layer: utility
- Language: py
- Symbols:
  - `base64_encode` (function, line 4) `def base64_encode(data)`
  - `base64_decode` (function, line 8) `def base64_decode(data)`
  - `caesar_cipher` (function, line 13) `def caesar_cipher(text, shift)`
  - `caesar_decipher` (function, line 27) `def caesar_decipher(text, shift)`
  - `key_substitution` (function, line 31) `def key_substitution(text, key)`
  - `key_substitution_reverse` (function, line 47) `def key_substitution_reverse(text, key)`
  - `encode` (function, line 63) `def encode(data, shift, key)`
  - `encode_string` (function, line 75) `def encode_string(data, shift, key)`
  - `decode` (function, line 82) `def decode(data, shift, key)`
  - `decode_string` (function, line 94) `def decode_string(data, shift, key)`
- Imported by: [`contrib/legacy/lazycreate_webshell.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/contrib/legacy/lazycreate_webshell.py), [`contrib/legacy/lazylogpoisoning.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/contrib/legacy/lazylogpoisoning.py), [`contrib/legacy/lazyreversentlmv2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/contrib/legacy/lazyreversentlmv2.py), [`modules/test_lazyencoder_decoder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/test_lazyencoder_decoder.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## modules/lazyevilwimrm.sh
- Doc: execute_evil_winrm: Función para ejecutar evil-winrm y verificar la salida
- Layer: utility
- Language: sh
- Symbols:
  - `execute_evil_winrm` (function, line 14)

## modules/lazygat.sh
- Doc: Nombre del script: lazygath.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh

## modules/lazyk8s.py
- Doc: Container and Kubernetes attack module.
- Layer: utility
- Language: py
- Symbols:
  - `ContainerResource` (class, line 20) `class ContainerResource`
  - `ContainerFinding` (class, line 30) `class ContainerFinding`
  - `DockerEnumerator` (class, line 41) `class DockerEnumerator`
  - `K8sEnumerator` (class, line 267) `class K8sEnumerator`
  - `ContainerEscapeTechniques` (class, line 642) `class ContainerEscapeTechniques`
  - `ContainerRuntimeDetector` (class, line 777) `class ContainerRuntimeDetector`
  - `__init__` (method, line 44) `def __init__(self, socket_path)`
  - `is_socket_accessible` (method, line 47) `def is_socket_accessible(self)`
  - `_docker_api` (method, line 51) `def _docker_api(self, endpoint)`
  - `list_containers` (method, line 70) `def list_containers(self)`
  - `list_images` (method, line 94) `def list_images(self)`
  - `inspect_container` (method, line 118) `def inspect_container(self, container_id)`
  - `check_privileged_containers` (method, line 140) `def check_privileged_containers(self)`
  - `check_sensitive_mounts` (method, line 165) `def check_sensitive_mounts(self)`
  - `check_docker_socket_mount` (method, line 199) `def check_docker_socket_mount(self)`
  - `check_capabilities` (method, line 220) `def check_capabilities(self)`
  - `full_check` (method, line 253) `def full_check(self)`
  - `__init__` (method, line 270) `def __init__(self, kubeconfig, token, api_server)`
  - `_load_kubeconfig` (method, line 277) `def _load_kubeconfig(self)`
  - `_get_k8s_api` (method, line 288) `def _get_k8s_api(self, path)`
  - `list_pods` (method, line 372) `def list_pods(self, namespace)`
  - `list_namespaces` (method, line 399) `def list_namespaces(self)`
  - `list_secrets` (method, line 422) `def list_secrets(self, namespace)`
  - `list_service_accounts` (method, line 477) `def list_service_accounts(self, namespace)`
  - `check_rbac` (method, line 516) `def check_rbac(self)`
  - `check_pod_escape_vectors` (method, line 548) `def check_pod_escape_vectors(self)`
  - `full_check` (method, line 600) `def full_check(self, sessions_dir)`
  - `detect_current_environment` (method, line 702) `def detect_current_environment()`
  - `detect_runtime` (method, line 821) `def detect_runtime()`
  - `detect_mounts` (method, line 892) `def detect_mounts()`
  - `detect_dangerous_capabilities` (method, line 939) `def detect_dangerous_capabilities()`
  - `auto_detect_all` (method, line 1010) `def auto_detect_all()`
- Imported by: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/containers.py)

## modules/lazyllmchat.py
- Doc: Interactive LLM chat assistant for the LazyOwn shell.
- Layer: utility
- Language: py
- Symbols:
  - `LazyOwnShellBridge` (class, line 44) `class LazyOwnShellBridge`
  - `SessionContextProvider` (class, line 146) `class SessionContextProvider`
  - `PromptBuilder` (class, line 181) `class PromptBuilder`
  - `LLMEngine` (class, line 241) `class LLMEngine`
  - `LazyOwnPromptRenderer` (class, line 306) `class LazyOwnPromptRenderer`
  - `LazyOwnLLMChat` (class, line 355) `class LazyOwnLLMChat`
  - `main` (function, line 472) `def main()`
  - `__init__` (method, line 52) `def __init__(self, script_path)`
  - `_load_shell` (method, line 63) `def _load_shell(self)`
  - `execute` (method, line 99) `def execute(self, command)`
  - `__init__` (method, line 149) `def __init__(self, session_path)`
  - `get_last_lines` (method, line 157) `def get_last_lines(self, count)`
  - `for_command_analysis` (method, line 193) `def for_command_analysis(command, output, context, history)`
  - `for_direct_query` (method, line 220) `def for_direct_query(query, context, history)`
  - `__init__` (method, line 250) `def __init__(self)`
  - `_load_model` (method, line 257) `def _load_model(self)`
  - `is_ready` (method, line 265) `def is_ready(self)`
  - `ask` (method, line 273) `def ask(self, prompt)`
  - `get_history_text` (method, line 297) `def get_history_text(self)`
  - `render` (method, line 319) `def render(self)`
  - `banner` (method, line 339) `def banner(self)`
  - `__init__` (method, line 358) `def __init__(self)`
  - `_get_context` (method, line 366) `def _get_context(self)`
  - `_run_shell_command` (method, line 370) `def _run_shell_command(self, command)`
  - `_run_system_command` (method, line 384) `def _run_system_command(self, command)`
  - `_analyze` (method, line 410) `def _analyze(self, command, output)`
  - `_direct_query` (method, line 426) `def _direct_query(self, query)`
  - `run` (method, line 438) `def run(self, initial_query)`
  - `target` (function, line 112) `def target()`
  - `no_history_init` (function, line 72) `def no_history_init(self_)`
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py)

## modules/lazylynis.sh
- Doc: Verificar si se proporcionó un argumento para el host remoto
- Layer: utility
- Language: sh
- Symbols:
  - `check_sudo` (function, line 32)

## modules/lazymasscan.sh
- Doc: Nombre del script: lazymasscan.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `extract_ports_info` (function, line 74)
  - `run_masscan_script` (function, line 94)
  - `print_row` (function, line 117)
  - `ctrl_c` (function, line 20)

## modules/lazymobilerevshell.sh
- Doc: Verificar si se pasaron los argumentos de IP y puerto
- Layer: utility
- Language: sh

## modules/lazymode_playbook.py
- Doc: Run and list lazymode-powered exploit playbooks.
- Layer: utility
- Language: py
- Symbols:
  - `_iter_steps` (function, line 33) `def _iter_steps(data)`
  - `is_vector_playbook` (function, line 55) `def is_vector_playbook(data)`
  - `list_vector_playbooks` (function, line 67) `def list_vector_playbooks(directory)`
  - `_resolve` (function, line 102) `def _resolve(name, root)`
  - `_prepare_script` (function, line 131) `def _prepare_script(source, target)`
  - `run_playbook` (function, line 152) `def run_playbook(name, target, directory, timeout)`
- Depends on: [`modules/playbook_admin.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_admin.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/lazymode/__init__.py)
- Imported by: [`cli/commands/lazymode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazymode.py), [`skills/mcp_tools/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazymode_playbook.py), [`tests/test_lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazymode_playbook.py)

## modules/lazynmap.sh
- Doc: Nombre del script: lazynmap.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `cleanup` (function, line 29)
  - `fix_sessions_owner` (function, line 93)
  - `nmaptest` (function, line 148)
  - `discover_network` (function, line 168)
  - `extract_ports_info` (function, line 837)
  - `run_nmap_script` (function, line 863)
  - `print_row` (function, line 896)
  - `ctrl_c` (function, line 38)

## modules/lazyown_bprfuzzer.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Symbols:
  - `_load_security_config` (function, line 47) `def _load_security_config()`
  - `load_headers_from_file` (function, line 116) `def load_headers_from_file(file_path)`
  - `load_data_from_file` (function, line 122) `def load_data_from_file(file_path)`
  - `_normalise_proxy_host` (function, line 128) `def _normalise_proxy_host(value)`
  - `_payload_proxy_hosts` (function, line 141) `def _payload_proxy_hosts()`
  - `configure_proxy_allowlist` (function, line 156) `def configure_proxy_allowlist(hosts)`
  - `_is_loopback_host` (function, line 171) `def _is_loopback_host(host)`
  - `_allowed_proxy_host` (function, line 175) `def _allowed_proxy_host(host)`
  - `_validated_proxy_target` (function, line 187) `def _validated_proxy_target(url)`
  - `signal_handler` (function, line 220) `def signal_handler(sig, frame)`
  - `ProxyHandler` (class, line 229) `class ProxyHandler(BaseHTTPRequestHandler)`
  - `run_proxy` (function, line 290) `def run_proxy(port, allowed_hosts)`
  - `edit_file_with_nano` (function, line 306) `def edit_file_with_nano(content)`
  - `send_request` (function, line 316) `def send_request(url, method, headers, params, data, json_data, proxies, hide_code)`
  - `repeater` (function, line 352) `def repeater(url, method, headers, params, data, json_data, proxies, hide_code)`
  - `lazyfuzz` (function, line 382) `def lazyfuzz(url, method, headers, params, data, json_data, proxies, wordlist_path, hide_code)`
  - `parse_arguments` (function, line 427) `def parse_arguments()`
  - `main` (function, line 451) `def main()`
  - `do_GET` (method, line 230) `def do_GET(self)`
  - `do_POST` (method, line 233) `def do_POST(self)`
  - `_request_url` (method, line 236) `def _request_url(self)`
  - `_handle_request` (method, line 242) `def _handle_request(self, method)`
- Depends on: [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/backdoor/server.c), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/browser_sync.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/security_sanitizers.py)

## modules/lazyown_bridge.py
- Doc: modules/lazyown_bridge.py
- Layer: utility
- Language: py
- Symbols:
  - `CatalogEntry` (class, line 49) `class CatalogEntry`
  - `CommandCatalog` (class, line 116) `class CommandCatalog`
  - `AbstractSelector` (class, line 195) `class AbstractSelector(ABC)`
  - `ServiceAwareSelector` (class, line 213) `class ServiceAwareSelector(AbstractSelector)`
  - `MitreAlignedSelector` (class, line 253) `class MitreAlignedSelector(AbstractSelector)`
  - `TagSelector` (class, line 282) `class TagSelector(AbstractSelector)`
  - `ContextEnricher` (class, line 314) `class ContextEnricher`
  - `PhaseMapper` (class, line 364) `class PhaseMapper`
  - `BridgeDispatcher` (class, line 444) `class BridgeDispatcher`
  - `get_dispatcher` (function, line 620) `def get_dispatcher()`
  - `build_command` (method, line 64) `def build_command(self, target, port, user, password, domain, url, wordlist, lhost, lport)`
  - `matches_service` (method, line 95) `def matches_service(self, services)`
  - `matches_os` (method, line 105) `def matches_os(self, os_hint)`
  - `__init__` (method, line 119) `def __init__(self)`
  - `_populate` (method, line 123) `def _populate(self)`
  - `by_phase` (method, line 157) `def by_phase(self, phase)`
  - `by_mitre` (method, line 163) `def by_mitre(self, technique_id)`
  - `by_service` (method, line 167) `def by_service(self, service_name)`
  - `by_tag` (method, line 171) `def by_tag(self, tag)`
  - `by_os` (method, line 174) `def by_os(self, os_hint)`
  - `all_phases` (method, line 177) `def all_phases(self)`
  - `get` (method, line 180) `def get(self, command)`
  - `count` (method, line 186) `def count(self)`
  - `select` (method, line 197) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `select` (method, line 216) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `__init__` (method, line 256) `def __init__(self, technique_id)`
  - `select` (method, line 260) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `__init__` (method, line 285) `def __init__(self, tag)`
  - `select` (method, line 289) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `enrich` (method, line 317) `def enrich(self, entry, target, world_snapshot)`
  - `canonical_kill_chain_order` (method, line 415) `def canonical_kill_chain_order()`
  - `to_bridge_phase` (method, line 421) `def to_bridge_phase(self, wm_phase)`
  - `kill_chain_order` (method, line 434) `def kill_chain_order(self)`
  - `__init__` (method, line 450) `def __init__(self, catalog, selector, enricher, phase_mapper)`
  - `suggest` (method, line 462) `def suggest(self, phase, target, services, has_creds, excluded, world_snapshot, mitre_hint, tag_hint, os_hint)`
  - `suggest_sequence` (method, line 507) `def suggest_sequence(self, phase, target, services, has_creds, excluded, world_snapshot, limit)`
  - `suggest_for_wm_phase` (method, line 536) `def suggest_for_wm_phase(self, wm_phase_value, target, services, has_creds, excluded, world_snapshot)`
  - `list_phase` (method, line 554) `def list_phase(self, phase)`
  - `all_phases` (method, line 558) `def all_phases(self)`
  - `catalog_summary` (method, line 561) `def catalog_summary(self)`
  - `catalog_summary_filtered` (method, line 569) `def catalog_summary_filtered(self, phase, os_hint)`
  - `catalog_count` (method, line 606) `def catalog_count(self)`
  - `phase_kill_chain` (method, line 609) `def phase_kill_chain(self)`
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/killchain.py)
- Imported by: [`modules/mitre_mapper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mitre_mapper.py), [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/selection/bridge.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/unified_bridge.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_groq_agents.py), [`skills/mcp_tools/bridge_suggest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/bridge_suggest.py), [`skills/mcp_tools/discover_commands.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/discover_commands.py), [`skills/mcp_tools/phase_guide.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/phase_guide.py), [`skills/mcp_tools/session_init.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_init.py), [`tests/test_bridge_catalog_filtered.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_bridge_catalog_filtered.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_modules.py), [`tests/test_exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_exploitgym_gym.py), [`tests/test_selection_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selection_bridge.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_selectors_base.py)

## modules/lazyown_metaextract0r.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Symbols:
  - `signal_handler` (function, line 42) `def signal_handler(sig, frame)`
  - `extract_pdf_metadata` (function, line 51) `def extract_pdf_metadata(file_path)`
  - `extract_docx_metadata` (function, line 62) `def extract_docx_metadata(file_path)`
  - `extract_ole_metadata` (function, line 73) `def extract_ole_metadata(file_path)`
  - `extract_image_metadata` (function, line 85) `def extract_image_metadata(file_path)`
  - `extract_metadata` (function, line 96) `def extract_metadata(file_path)`
  - `find_and_extract_metadata` (function, line 109) `def find_and_extract_metadata(directory, output_file)`
  - `parse_arguments` (function, line 130) `def parse_arguments()`
  - `main` (function, line 140) `def main()`

## modules/lazyown_parquet_tool.py
- Doc: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación...
- Layer: utility
- Language: py
- Symbols:
  - `highlight_term` (function, line 34) `def highlight_term(text, term)`
  - `search_in_parquet` (function, line 39) `def search_in_parquet(term, parquet_files)`
  - `buscar_binarios` (function, line 53) `def buscar_binarios(args)`
  - `ejecutar_opciones` (function, line 136) `def ejecutar_opciones()`

## modules/lazyownerweb.py
- Layer: utility
- Language: py
- Symbols:
  - `send_request` (function, line 36) `def send_request(url, params, method)`
  - `test_injection` (function, line 49) `def test_injection(url, payloads, param_name, detection_strings, method)`
  - `main` (function, line 59) `def main()`
- Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py)

## modules/lazypassgen.py
- Doc: LazyPassGen: target-aware weak-password generator for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `_split_entities` (function, line 45) `def _split_entities(target)`
  - `_leetspeak` (function, line 62) `def _leetspeak(word)`
  - `_mutations` (function, line 77) `def _mutations(words)`
  - `generate` (function, line 115) `def generate(target)`
  - `export` (function, line 135) `def export(target, path)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py)

## modules/lazypoophish.py
- Doc: LazyPoophish: phishing fallback delivery for the LazyOwn autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `fresh_access_token` (function, line 34) `def fresh_access_token(target)`
  - `fallback_ready` (function, line 52) `def fallback_ready(target)`
  - `run_fallback` (function, line 71) `def run_fallback(target, params, template, mode, targets_file, provider, shorten)`
- Depends on: [`modules/chain_tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_tokens.py), [`modules/lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyshortener.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/phishing_orchestrator.py)

## modules/lazypsexec.sh
- Doc: execute_psexec: Función para ejecutar psexec y verificar la salida
- Layer: utility
- Language: sh
- Symbols:
  - `execute_psexec` (function, line 15)

## modules/lazyreverse_shell.sh
- Doc: Nombre del script: lazyreverse_shell.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `mostrar_ayuda` (function, line 21)
  - `validar_ip` (function, line 31)

## modules/lazyrtpflood.sh
- Layer: utility
- Language: sh


Next: [KB_modules_p14.md](Agent-KB_modules_p14)
