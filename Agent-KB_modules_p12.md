# Subsystem: modules (page 12 of 19)
Previous: [KB_modules_p11.md](Agent-KB_modules_p11)

## modules/lazy_skills.py
- Doc: Skill context injection for planner/worker prompts.
- Layer: utility
- Language: py
- Symbols:
  - `_frontmatter` (function, line 28) `def _frontmatter(text)`
  - `_skill_files` (function, line 42) `def _skill_files()`
  - `_load` (function, line 53) `def _load(path)`
  - `list_skills` (function, line 93) `def list_skills()`
  - `get_skill` (function, line 99) `def get_skill(name)`
  - `match_skills` (function, line 110) `def match_skills(text, limit)`
  - `skills_context` (function, line 126) `def skills_context(text, explicit, auto, budget)`
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/lazyops.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/worker_agentic.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_loop.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_runner.py)

## modules/lazy_summarizer.py
- Doc: Bounded chain summarizer for the Lazy autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `_text_of` (function, line 26) `def _text_of(record)`
  - `should_compact` (function, line 35) `def should_compact(used_chars, budget_chars)`
  - `summarize_chain` (function, line 50) `def summarize_chain(records, budget_chars, complete)`
  - `_digest` (function, line 100) `def _digest(older, complete)`
  - `_truncate_records` (function, line 126) `def _truncate_records(records, budget)`

## modules/lazy_surface_diff.py
- Doc: Surface snapshot and diff: what changed about a host since last look.
- Layer: utility
- Language: py
- Symbols:
  - `snapshot_host` (function, line 52) `def snapshot_host(host)`
  - `fingerprint` (function, line 79) `def fingerprint(state)`
  - `_port_number` (function, line 85) `def _port_number(key)`
  - `diff_hosts` (function, line 93) `def diff_hosts(before, after)`
  - `_load_previous` (function, line 149) `def _load_previous(path)`
  - `current_snapshots` (function, line 160) `def current_snapshots(world)`
  - `refresh` (function, line 192) `def refresh(world, sessions_dir)`
  - `last_diff` (function, line 240) `def last_diff(sessions_dir)`
  - `changed_hosts` (function, line 259) `def changed_hosts(limit, sessions_dir)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/host_policy.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py)
- Imported by: [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_finding_integrity.py)

## modules/lazy_timeline.py
- Doc: Lazy engagement timeline for LazyOwn.
- Layer: utility
- Language: py
- Symbols:
  - `resolve_hostnames` (function, line 36) `def resolve_hostnames(names, resolver)`
  - `_getaddrinfo_resolver` (function, line 60) `def _getaddrinfo_resolver(name)`
  - `record` (function, line 66) `def record(state_path, snaps_dir, keep, dns)`
  - `record_quiet` (function, line 111) `def record_quiet(state_path, snaps_dir, keep, dns)`
  - `find_snapshots` (function, line 135) `def find_snapshots(snaps_dir)`
  - `diff` (function, line 151) `def diff(_old, _new)`
  - `show` (function, line 182) `def show(snaps_dir, last)`
  - `_default_state_path` (function, line 204) `def _default_state_path()`
  - `_extract_hosts` (function, line 211) `def _extract_hosts(state)`
  - `_host_diff` (function, line 233) `def _host_diff(ip, before, after)`
  - `_zombies` (function, line 280) `def _zombies(_old_snapshot, snapshot)`
  - `_prune` (function, line 314) `def _prune(paths, keep)`
  - `_load` (function, line 323) `def _load(source)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py)
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyown.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`tests/test_lazy_intel_wiring.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_intel_wiring.py)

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
- Imported by: [`tests/test_lazy_triage.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_triage.py)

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
- Depends on: [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/process.py)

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
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py)
- Imported by: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intel_fusion.py), [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_hostscore.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/sinks/world_diff.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/sinks/world_diff.py), [`tests/test_lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_world_diff.py), [`tests/test_mediation.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_mediation.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_world_diff_retest.py)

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
  - `_operator_state` (function, line 87) `def _operator_state()`
  - `scoreboard` (function, line 97) `def scoreboard()`
  - `challenge_intel` (function, line 115) `def challenge_intel(challenge_id)`
  - `_killchain_snapshot` (function, line 153) `def _killchain_snapshot()`
  - `_attempt_history` (function, line 163) `def _attempt_history(challenge_id)`
  - `catalogue` (function, line 175) `def catalogue()`
  - `start_challenge` (function, line 199) `def start_challenge(challenge_id, target, spin_lab, notify)`
  - `submit_challenge` (function, line 212) `def submit_challenge(techniques_used, success, run_id)`
  - `stop_challenges` (function, line 224) `def stop_challenges(selector)`
- Depends on: [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/engagement_hooks.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/killchain.py), [`modules/lab_runtime.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lab_runtime.py)
- Imported by: [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/lazybox.py), [`tests/test_lazybox.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazybox.py)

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
- Imported by: [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/cloud.py)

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
- Imported by: [`contrib/legacy/lazycreate_webshell.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/contrib/legacy/lazycreate_webshell.py), [`contrib/legacy/lazylogpoisoning.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/contrib/legacy/lazylogpoisoning.py), [`contrib/legacy/lazyreversentlmv2.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/contrib/legacy/lazyreversentlmv2.py), [`modules/test_lazyencoder_decoder.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/test_lazyencoder_decoder.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py)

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
- Imported by: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/containers.py)

## modules/lazyllmchat.py
- Doc: Interactive LLM chat assistant for the LazyOwn shell.
- Layer: utility
- Language: py
- Symbols:
  - `LazyOwnShellBridge` (class, line 45) `class LazyOwnShellBridge`
  - `SessionContextProvider` (class, line 147) `class SessionContextProvider`
  - `PromptBuilder` (class, line 182) `class PromptBuilder`
  - `LLMEngine` (class, line 242) `class LLMEngine`
  - `LazyOwnPromptRenderer` (class, line 307) `class LazyOwnPromptRenderer`
  - `LazyOwnLLMChat` (class, line 356) `class LazyOwnLLMChat`
  - `main` (function, line 473) `def main()`
  - `__init__` (method, line 53) `def __init__(self, script_path)`
  - `_load_shell` (method, line 64) `def _load_shell(self)`
  - `execute` (method, line 100) `def execute(self, command)`
  - `__init__` (method, line 150) `def __init__(self, session_path)`
  - `get_last_lines` (method, line 158) `def get_last_lines(self, count)`
  - `for_command_analysis` (method, line 194) `def for_command_analysis(command, output, context, history)`
  - `for_direct_query` (method, line 221) `def for_direct_query(query, context, history)`
  - `__init__` (method, line 251) `def __init__(self)`
  - `_load_model` (method, line 258) `def _load_model(self)`
  - `is_ready` (method, line 266) `def is_ready(self)`
  - `ask` (method, line 274) `def ask(self, prompt)`
  - `get_history_text` (method, line 298) `def get_history_text(self)`
  - `render` (method, line 320) `def render(self)`
  - `banner` (method, line 340) `def banner(self)`
  - `__init__` (method, line 359) `def __init__(self)`
  - `_get_context` (method, line 367) `def _get_context(self)`
  - `_run_shell_command` (method, line 371) `def _run_shell_command(self, command)`
  - `_run_system_command` (method, line 385) `def _run_system_command(self, command)`
  - `_analyze` (method, line 411) `def _analyze(self, command, output)`
  - `_direct_query` (method, line 427) `def _direct_query(self, query)`
  - `run` (method, line 439) `def run(self, initial_query)`
  - `target` (function, line 113) `def target()`
  - `no_history_init` (function, line 73) `def no_history_init(self_)`
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/llm_factory.py)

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
- Depends on: [`modules/playbook_admin.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/playbook_admin.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/sdk/lazymode/__init__.py)
- Imported by: [`cli/commands/lazymode.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/lazymode.py), [`skills/mcp_tools/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/lazymode_playbook.py), [`tests/test_lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazymode_playbook.py)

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
  - `_load_security_config` (function, line 46) `def _load_security_config()`
  - `load_headers_from_file` (function, line 94) `def load_headers_from_file(file_path)`
  - `load_data_from_file` (function, line 100) `def load_data_from_file(file_path)`
  - `signal_handler` (function, line 106) `def signal_handler(sig, frame)`
  - `ProxyHandler` (class, line 115) `class ProxyHandler(BaseHTTPRequestHandler)`
  - `run_proxy` (function, line 167) `def run_proxy(port)`
  - `edit_file_with_nano` (function, line 174) `def edit_file_with_nano(content)`
  - `send_request` (function, line 184) `def send_request(url, method, headers, params, data, json_data, proxies, hide_code)`
  - `repeater` (function, line 220) `def repeater(url, method, headers, params, data, json_data, proxies, hide_code)`
  - `lazyfuzz` (function, line 250) `def lazyfuzz(url, method, headers, params, data, json_data, proxies, wordlist_path, hide_code)`
  - `parse_arguments` (function, line 295) `def parse_arguments()`
  - `main` (function, line 319) `def main()`
  - `do_GET` (method, line 116) `def do_GET(self)`
  - `do_POST` (method, line 119) `def do_POST(self)`
  - `_handle_request` (method, line 122) `def _handle_request(self, method)`
- Depends on: [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/backdoor/server.c), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/browser_sync.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/security_sanitizers.py)

## modules/lazyown_bridge.py
- Doc: modules/lazyown_bridge.py
- Layer: utility
- Language: py
- Symbols:
  - `CatalogEntry` (class, line 48) `class CatalogEntry`
  - `CommandCatalog` (class, line 115) `class CommandCatalog`
  - `AbstractSelector` (class, line 3954) `class AbstractSelector(ABC)`
  - `ServiceAwareSelector` (class, line 3972) `class ServiceAwareSelector(AbstractSelector)`
  - `MitreAlignedSelector` (class, line 4012) `class MitreAlignedSelector(AbstractSelector)`
  - `TagSelector` (class, line 4041) `class TagSelector(AbstractSelector)`
  - `ContextEnricher` (class, line 4073) `class ContextEnricher`
  - `PhaseMapper` (class, line 4123) `class PhaseMapper`
  - `BridgeDispatcher` (class, line 4203) `class BridgeDispatcher`
  - `get_dispatcher` (function, line 4379) `def get_dispatcher()`
  - `build_command` (method, line 63) `def build_command(self, target, port, user, password, domain, url, wordlist, lhost, lport)`
  - `matches_service` (method, line 94) `def matches_service(self, services)`
  - `matches_os` (method, line 104) `def matches_os(self, os_hint)`
  - `__init__` (method, line 118) `def __init__(self)`
  - `_populate` (method, line 122) `def _populate(self)`
  - `by_phase` (method, line 3916) `def by_phase(self, phase)`
  - `by_mitre` (method, line 3922) `def by_mitre(self, technique_id)`
  - `by_service` (method, line 3926) `def by_service(self, service_name)`
  - `by_tag` (method, line 3930) `def by_tag(self, tag)`
  - `by_os` (method, line 3933) `def by_os(self, os_hint)`
  - `all_phases` (method, line 3936) `def all_phases(self)`
  - `get` (method, line 3939) `def get(self, command)`
  - `count` (method, line 3945) `def count(self)`
  - `select` (method, line 3956) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `select` (method, line 3975) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `__init__` (method, line 4015) `def __init__(self, technique_id)`
  - `select` (method, line 4019) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `__init__` (method, line 4044) `def __init__(self, tag)`
  - `select` (method, line 4048) `def select(self, catalog, phase, services, has_creds, excluded, os_hint)`
  - `enrich` (method, line 4076) `def enrich(self, entry, target, world_snapshot)`
  - `canonical_kill_chain_order` (method, line 4174) `def canonical_kill_chain_order()`
  - `to_bridge_phase` (method, line 4180) `def to_bridge_phase(self, wm_phase)`
  - `kill_chain_order` (method, line 4193) `def kill_chain_order(self)`
  - `__init__` (method, line 4209) `def __init__(self, catalog, selector, enricher, phase_mapper)`
  - `suggest` (method, line 4221) `def suggest(self, phase, target, services, has_creds, excluded, world_snapshot, mitre_hint, tag_hint, os_hint)`
  - `suggest_sequence` (method, line 4266) `def suggest_sequence(self, phase, target, services, has_creds, excluded, world_snapshot, limit)`
  - `suggest_for_wm_phase` (method, line 4295) `def suggest_for_wm_phase(self, wm_phase_value, target, services, has_creds, excluded, world_snapshot)`
  - `list_phase` (method, line 4313) `def list_phase(self, phase)`
  - `all_phases` (method, line 4317) `def all_phases(self)`
  - `catalog_summary` (method, line 4320) `def catalog_summary(self)`
  - `catalog_summary_filtered` (method, line 4328) `def catalog_summary_filtered(self, phase, os_hint)`
  - `catalog_count` (method, line 4365) `def catalog_count(self)`
  - `phase_kill_chain` (method, line 4368) `def phase_kill_chain(self)`
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/killchain.py)
- Imported by: [`modules/mitre_mapper.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/mitre_mapper.py), [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/bridge.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/unified_bridge.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_groq_agents.py), [`skills/mcp_tools/bridge_suggest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/bridge_suggest.py), [`skills/mcp_tools/discover_commands.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/discover_commands.py), [`skills/mcp_tools/phase_guide.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/phase_guide.py), [`skills/mcp_tools/session_init.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/session_init.py), [`tests/test_bridge_catalog_filtered.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_bridge_catalog_filtered.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_core_modules.py), [`tests/test_exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_exploitgym_gym.py), [`tests/test_selection_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_selection_bridge.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_selectors_base.py)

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


Next: [KB_modules_p13.md](Agent-KB_modules_p13)
