# Subsystem: modules (page 14 of 22)
Previous: [KB_modules_p13.md](Agent-KB_modules_p13)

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
- Imported by: [`contrib/legacy/lazycreate_webshell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazycreate_webshell.py), [`contrib/legacy/lazylogpoisoning.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazylogpoisoning.py), [`contrib/legacy/lazyreversentlmv2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyreversentlmv2.py), [`modules/test_lazyencoder_decoder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/test_lazyencoder_decoder.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)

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
- Imported by: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/containers.py)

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
- Depends on: [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)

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
- Depends on: [`modules/playbook_admin.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_admin.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/__init__.py)
- Imported by: [`cli/commands/lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazymode.py), [`skills/mcp_tools/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/lazymode_playbook.py), [`tests/test_lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazymode_playbook.py)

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
- Depends on: [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/backdoor/server.c), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/browser_sync.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/security_sanitizers.py)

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
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py)
- Imported by: [`modules/mitre_mapper.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mitre_mapper.py), [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bridge.py), [`modules/unified_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_bridge.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_groq_agents.py), [`skills/mcp_tools/bridge_suggest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/bridge_suggest.py), [`skills/mcp_tools/discover_commands.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/discover_commands.py), [`skills/mcp_tools/phase_guide.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/phase_guide.py), [`skills/mcp_tools/session_init.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_init.py), [`tests/test_bridge_catalog_filtered.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bridge_catalog_filtered.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_core_modules.py), [`tests/test_exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploitgym_gym.py), [`tests/test_selection_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_bridge.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_base.py)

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
- Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py)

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
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## modules/lazypoophish.py
- Doc: LazyPoophish: phishing fallback delivery for the LazyOwn autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `fresh_access_token` (function, line 34) `def fresh_access_token(target)`
  - `fallback_ready` (function, line 52) `def fallback_ready(target)`
  - `run_fallback` (function, line 71) `def run_fallback(target, params, template, mode, targets_file, provider, shorten)`
- Depends on: [`modules/chain_tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_tokens.py), [`modules/lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyshortener.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/phishing_orchestrator.py)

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

## modules/lazyshortener.py
- Doc: LazyShortener: URL shortener bridge for LazyOwn phishing delivery.
- Layer: utility
- Language: py
- Symbols:
  - `providers` (function, line 30) `def providers()`
  - `shorten` (function, line 35) `def shorten(url, provider, timeout)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py)
- Imported by: [`modules/lazypoophish.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazypoophish.py)

## modules/lazyvpnshield.sh
- Doc: Author: Nisrin Ahmed aka Wh1teDrvg0n Modify: grisun0
- Layer: utility
- Language: sh
- Symbols:
  - `save_current_rules` (function, line 29)
  - `show_current_rules` (function, line 37)
  - `apply_vpn_rules` (function, line 45)
  - `undo_and_restore_rules` (function, line 86)
  - `main` (function, line 113)
  - `ctrl_c` (function, line 11)
  - `check_sudo` (function, line 16)

## modules/lazywps.sh
- Layer: utility
- Language: sh
- Symbols:
  - `ctrl_c` (function, line 9)

## modules/ledger.py
- Doc: JSONL ledger with size-capped rotation, shared by deception surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `append_row` (function, line 21) `def append_row(path, row, max_bytes)`
  - `_rotate` (function, line 53) `def _rotate(path)`
  - `read_rows` (function, line 65) `def read_rows(path, limit)`
  - `now_row` (function, line 91) `def now_row(extra)`
- Imported by: [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py)

## modules/lesson_ingestor.py
- Doc: Lesson ingestion bridge between EpisodeReflectionEngine and MoERouter.
- Layer: utility
- Language: py
- Symbols:
  - `LessonLearned` (class, line 56) `class LessonLearned`
  - `LessonIngestor` (class, line 78) `class LessonIngestor`
  - `ingest_campaign_lessons` (function, line 285) `def ingest_campaign_lessons(lessons_file)`
  - `ingest_new_campaign_lessons` (function, line 300) `def ingest_new_campaign_lessons(lessons_file)`
  - `from_dict` (method, line 67) `def from_dict(cls, d)`
  - `__init__` (method, line 87) `def __init__(self, lessons_file, router, trainer, boost_reward, seen_file)`
  - `_get_router` (method, line 101) `def _get_router(self)`
  - `_get_trainer` (method, line 113) `def _get_trainer(self)`
  - `_expert_for_topic` (method, line 125) `def _expert_for_topic(self, topic)`
  - `ingest` (method, line 128) `def ingest(self, lesson)`
  - `ingest_all` (method, line 188) `def ingest_all(self, lessons)`
  - `_fingerprint` (method, line 206) `def _fingerprint(lesson)`
  - `_load_seen` (method, line 213) `def _load_seen(self)`
  - `_save_seen` (method, line 224) `def _save_seen(self, seen)`
  - `ingest_new` (method, line 236) `def ingest_new(self)`
  - `_load_from_file` (method, line 265) `def _load_from_file(self)`
- Depends on: [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/moe_router.py)
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/lazyown_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_campaign.py), [`tests/test_lesson_ingestor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lesson_ingestor.py), [`tests/test_lesson_ingestor_startup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lesson_ingestor_startup.py)

## modules/lilsplunky.py
- Doc: Author: Your Name Email: youremail@example.com Creation Date: 14/04/2025 License: AGPL v3...
- Layer: utility
- Language: py
- Symbols:
  - `simple_parse_log_line` (function, line 69) `def simple_parse_log_line(line, file_path)`
  - `store_event` (function, line 108) `def store_event(event_data)`
  - `analyze_with_deepseek` (function, line 123) `def analyze_with_deepseek(log_entry_data)`
  - `LogFileHandler` (class, line 217) `class LogFileHandler(FileSystemEventHandler)`
  - `display_record` (function, line 346) `def display_record(record)`
  - `search_logs` (function, line 382) `def search_logs(query, file_path)`
  - `start_monitoring` (function, line 413) `def start_monitoring(log_dir, mode)`
  - `parse_args` (function, line 446) `def parse_args()`
  - `__init__` (method, line 223) `def __init__(self, log_dir, mode)`
  - `initialize_file_positions` (method, line 229) `def initialize_file_positions(self)`
  - `is_monitored` (method, line 245) `def is_monitored(self, file_path)`
  - `process_file` (method, line 257) `def process_file(self, file_path)`
  - `on_modified` (method, line 331) `def on_modified(self, event)`
  - `on_created` (method, line 336) `def on_created(self, event)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py)

## modules/linux_advanced_payloads.py
- Doc: Advanced Linux payloads — LD_PRELOAD rootkits, eBPF, PAM backdoors, kernel implants.
- Layer: utility
- Language: py
- Symbols:
  - `LinuxAdvancedConfig` (class, line 64) `class LinuxAdvancedConfig`
  - `LinuxAdvancedPayloadFactory` (class, line 92) `class LinuxAdvancedPayloadFactory`
  - `__init__` (method, line 105) `def __init__(self, config, output_dir)`
  - `generate_ld_preload_rootkit` (method, line 110) `def generate_ld_preload_rootkit(self)`
  - `generate_ebpf_payload` (method, line 235) `def generate_ebpf_payload(self)`
  - `_ip_to_hex` (method, line 305) `def _ip_to_hex(ip_str)`
  - `generate_pam_backdoor` (method, line 311) `def generate_pam_backdoor(self)`
  - `generate_systemd_persistence` (method, line 398) `def generate_systemd_persistence(self)`
  - `generate_ssh_persistence` (method, line 458) `def generate_ssh_persistence(self)`
  - `generate_kernel_module` (method, line 519) `def generate_kernel_module(self)`
  - `generate_process_masquerade` (method, line 632) `def generate_process_masquerade(self)`
  - `generate_udev_persistence` (method, line 676) `def generate_udev_persistence(self)`
  - `generate_motd_backdoor` (method, line 689) `def generate_motd_backdoor(self)`
  - `compile_c_source` (method, line 707) `def compile_c_source(self, source, output_name, shared)`
  - `generate_all` (method, line 749) `def generate_all(self)`
  - `list_hook_functions` (method, line 793) `def list_hook_functions()`
  - `list_persistence_methods` (method, line 797) `def list_persistence_methods()`
- Imported by: [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/payload_arsenal.py)

## modules/listener_manager.py
- Doc: Multi-listener manager for LazyOwn C2.
- Layer: utility
- Language: py
- Symbols:
  - `_collect_listener_bind_candidates` (function, line 37) `def _collect_listener_bind_candidates(payload)`
  - `_flag_enabled` (function, line 74) `def _flag_enabled(value)`
  - `_legacy_ssl_context` (function, line 81) `def _legacy_ssl_context(payload)`
  - `_probe_listener_bind` (function, line 112) `def _probe_listener_bind(address, port)`
  - `_resolve_listener_bind_address` (function, line 150) `def _resolve_listener_bind_address(payload, port)`
  - `find_staging_port` (function, line 180) `def find_staging_port(preferred, avoid, attempts)`
  - `Listener` (class, line 224) `class Listener`
  - `ListenerManager` (class, line 255) `class ListenerManager`
  - `to_dict` (method, line 235) `def to_dict(self)`
  - `from_dict` (method, line 245) `def from_dict(cls, data)`
  - `__init__` (method, line 262) `def __init__(self, app, sessions_dir, payload, options_provider)`
  - `set_payload` (method, line 277) `def set_payload(self, payload)`
  - `_bind_address` (method, line 281) `def _bind_address(self, port)`
  - `_listeners_path` (method, line 291) `def _listeners_path(self)`
  - `_load` (method, line 294) `def _load(self)`
  - `_save` (method, line 307) `def _save(self)`
  - `add` (method, line 319) `def add(self, port, ssl, listener_id)`
  - `remove` (method, line 332) `def remove(self, listener_id)`
  - `start` (method, line 345) `def start(self, listener_id)`
  - `stop` (method, line 432) `def stop(self, listener_id)`
  - `_stop` (method, line 440) `def _stop(self, listener)`
  - `start_all` (method, line 453) `def start_all(self)`
  - `stop_all` (method, line 459) `def stop_all(self)`
  - `status` (method, line 464) `def status(self)`
  - `get_default_port` (method, line 476) `def get_default_port(self, fallback)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py)
- Imported by: [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exploit.py), [`cli/commands/privilege_escalation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/privilege_escalation.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`modules/masquerade_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/masquerade_proxy.py)

## modules/live_surface.py
- Doc: Live attack-surface graph derived from the world model.
- Layer: utility
- Language: py
- Symbols:
  - `_is_compromised` (function, line 45) `def _is_compromised(state)`
  - `_node_value` (function, line 50) `def _node_value(centrality)`
  - `_group_for` (function, line 55) `def _group_for(node_id)`
  - `_label_for` (function, line 64) `def _label_for(node_id)`
  - `build_live_graph` (function, line 72) `def build_live_graph(world)`
  - `_emit_node` (function, line 106) `def _emit_node(node_id, state, title)`
  - `_emit_edge` (function, line 126) `def _emit_edge(source, target, relation, weight)`
- Depends on: [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`lazyc2/blueprints/graphs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/graphs.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_dashboard.py), [`tests/test_live_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_live_surface.py)

## modules/llm_adapter.py
- Doc: LLM adapter facade — single import point for all LLM backends used by lazyc2.
- Layer: infrastructure
- Language: py
- Symbols:
  - `safe_groq_client` (function, line 55) `def safe_groq_client(api_key)`
  - `_configure_logging` (function, line 72) `def _configure_logging(debug)`
  - `_read_prompt_file` (function, line 77) `def _read_prompt_file(prompt)`
  - `_read_error` (function, line 85) `def _read_error(prompt)`
  - `_complete` (function, line 89) `def _complete(client, full_prompt, model)`
  - `_process` (function, line 103) `def _process(client, prompt, debug, template, config)`
  - `_orchestrated` (function, line 124) `def _orchestrated(full_prompt, prompt, store, primary_error)`
  - `process_prompt` (function, line 155) `def process_prompt(client, prompt, debug)`
  - `process_prompt_script` (function, line 169) `def process_prompt_script(client, prompt, debug)`
  - `process_prompt_adversary` (function, line 183) `def process_prompt_adversary(client, prompt, debug)`
  - `process_prompt_general` (function, line 197) `def process_prompt_general(client, prompt, debug)`
  - `process_prompt_search` (function, line 211) `def process_prompt_search(client, prompt, debug)`
  - `process_prompt_task` (function, line 225) `def process_prompt_task(client, prompt, debug)`
  - `process_prompt_vuln` (function, line 242) `def process_prompt_vuln(client, prompt, debug, event)`
  - `process_prompt_redop` (function, line 273) `def process_prompt_redop(client, prompt, debug)`
  - `ask_general` (function, line 290) `def ask_general(prompt, debug)`
- Depends on: [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazydeepseekcli.py), [`contrib/legacy/lazyphishingai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyphishingai.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py), [`modules/llm_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_prompts.py)
- Imported by: [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py), [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py), [`slack_c2_bot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py), [`telegram_c2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/telegram_c2.py), [`tests/test_llm_adapter_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_adapter_parity.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_orchestrator.py)


Next: [KB_modules_p15.md](Agent-KB_modules_p15)
