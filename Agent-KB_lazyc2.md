# Subsystem: lazyc2

## lazyc2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/users.py), [`tests/test_c2_bots_blueprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_bots_blueprint.py), [`tests/test_c2_dns_server.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_dns_server.py)

## lazyc2/addon_creator.py
- Doc: LazyAddon creator contract for the LazyOwn C2 web interface.
- Layer: utility
- Language: py
- Symbols:
  - `AddonCreatorConfig` (class, line 71) `class AddonCreatorConfig`
  - `ParamSpec` (class, line 476) `class ParamSpec`
  - `AddonDraft` (class, line 509) `class AddonDraft`
  - `ValidationIssue` (class, line 537) `class ValidationIssue`
  - `AddonValidationError` (class, line 544) `class AddonValidationError(ValueError)`
  - `AddonValidator` (class, line 557) `class AddonValidator`
  - `AddonYamlRenderer` (class, line 882) `class AddonYamlRenderer`
  - `AddonStore` (class, line 969) `class AddonStore`
  - `_multi_values` (function, line 1191) `def _multi_values(form, key)`
  - `_first_value` (function, line 1212) `def _first_value(form, key)`
  - `_parse_bool` (function, line 1223) `def _parse_bool(value)`
  - `parse_addon_form` (function, line 1236) `def parse_addon_form(form)`
  - `_parse_param_rows` (function, line 1276) `def _parse_param_rows(form)`
  - `live_placeholders` (method, line 447) `def live_placeholders(cls)`
  - `to_dict` (method, line 494) `def to_dict(self)`
  - `__init__` (method, line 551) `def __init__(self, issues)`
  - `__init__` (method, line 564) `def __init__(self, draft, config)`
  - `validate` (method, line 578) `def validate(self)`
  - `is_valid` (method, line 592) `def is_valid(self)`
  - `_check_identity` (method, line 596) `def _check_identity(self)`
  - `_check_targeting` (method, line 640) `def _check_targeting(self)`
  - `_check_tool` (method, line 687) `def _check_tool(self)`
  - `_check_params` (method, line 756) `def _check_params(self)`
  - `_check_placeholders` (method, line 829) `def _check_placeholders(self, text, field)`
  - `_is_valid_repo_url` (method, line 873) `def _is_valid_repo_url(value)`
  - `__init__` (method, line 885) `def __init__(self, config)`
  - `render` (method, line 893) `def render(self, draft)`
  - `to_document` (method, line 911) `def to_document(self, draft)`
  - `_render_tool` (method, line 943) `def _render_tool(self, draft)`
  - `__init__` (method, line 978) `def __init__(self, config, base_dir)`
  - `resolve_path` (method, line 993) `def resolve_path(self, name)`
  - `resolve_existing_path` (method, line 1008) `def resolve_existing_path(self, name)`
  - `_resolve_target` (method, line 1030) `def _resolve_target(self, name, pattern)`
  - `exists` (method, line 1052) `def exists(self, name)`
  - `save` (method, line 1063) `def save(self, name, yaml_text)`
  - `_atomic_write` (method, line 1087) `def _atomic_write(self, target, text)`
  - `load` (method, line 1117) `def load(self, name)`
  - `delete` (method, line 1140) `def delete(self, name)`
  - `list_all` (method, line 1156) `def list_all(self)`
- Depends on: [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/addon_args.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py)
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/addons.py), [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args.py), [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_creator.py), [`tests/test_lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_exploit.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_placeholder_coverage.py)

## lazyc2/app_factory.py
- Doc: Flask application factory for the LazyOwn C2 server.
- Layer: presentation
- Language: py
- Symbols:
  - `_load_payload_config` (function, line 43) `def _load_payload_config()`
  - `_build_api_key_store` (function, line 52) `def _build_api_key_store(payload)`
  - `_load_or_create_secret_key` (function, line 71) `def _load_or_create_secret_key(sessions_dir)`
  - `_tls_deployed` (function, line 100) `def _tls_deployed(payload)`
  - `_make_security_config` (function, line 105) `def _make_security_config(payload)`
  - `_build_cors_policy` (function, line 120) `def _build_cors_policy(payload)`
  - `_build_csrf_stack` (function, line 139) `def _build_csrf_stack(payload)`
  - `create_app` (function, line 162) `def create_app()`
  - `_enabled` (function, line 151) `def _enabled()`
  - `_secure` (function, line 155) `def _secure()`
  - `_factory_load_user` (function, line 217) `def _factory_load_user(user_id)`
  - `_enforce_https_redirect` (function, line 256) `def _enforce_https_redirect()`
  - `_handle_404` (function, line 261) `def _handle_404(_error)`
  - `_handle_405` (function, line 265) `def _handle_405(_error)`
  - `_handle_exception` (function, line 269) `def _handle_exception(error)`
  - `_add_security_headers` (function, line 275) `def _add_security_headers(response)`
  - `_FactoryUser` (class, line 221) `class _FactoryUser(UserMixin)`
  - `__init__` (method, line 222) `def __init__(self, data)`
- Depends on: [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/api_authz.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/orchestrator.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/__init__.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/masquerade.py), [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/constants.py), [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/cors.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py), [`lazyc2/security/https_redirect.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/https_redirect.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/services.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py)
- Imported by: [`tests/test_c2_boot_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_boot_parity.py)

## lazyc2/bots.py
- Doc: AI bot command helpers for the C2 dashboard.
- Layer: utility
- Language: py
- Symbols:
  - `command_spec` (function, line 48) `def command_spec(command)`
  - `_post_ollama` (function, line 60) `def _post_ollama(messages)`
  - `aicmd_deepseek` (function, line 76) `def aicmd_deepseek(cmd, shell)`
  - `search_database` (function, line 141) `def search_database(term, data_path)`
- Depends on: [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/parsers.py)
- Imported by: [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py)

## lazyc2/dashboard.py
- Doc: Aggregated dashboard payload builder for the C2 server.
- Layer: utility
- Language: py
- Symbols:
  - `_read_json` (function, line 25) `def _read_json(path)`
  - `_read_recent_events` (function, line 45) `def _read_recent_events(path, limit)`
  - `_facts_by_host` (function, line 73) `def _facts_by_host(raw)`
  - `_killchain_snapshot` (function, line 98) `def _killchain_snapshot()`
  - `build_dashboard` (function, line 109) `def build_dashboard(sessions_dir, connected_clients, results)`
- Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_c2_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_dashboard.py)

## lazyc2/dns_server.py
- Doc: Optional C2 DNS server and TCP bridge.
- Layer: utility
- Language: py
- Symbols:
  - `CommandDNSResolver` (class, line 47) `class CommandDNSResolver(BaseResolver)`
  - `log_bind_failure` (function, line 134) `def log_bind_failure(logger, address, error_number, port)`
  - `start_dns_server` (function, line 169) `def start_dns_server()`
  - `tcp_bridge` (function, line 222) `def tcp_bridge(local_port, remote_host, remote_port)`
  - `handle_client` (function, line 266) `def handle_client(client_socket, remote_host, remote_port, logger)`
  - `__init__` (method, line 56) `def __init__(self, lhost, command_allowlist, logger)`
  - `resolve` (method, line 61) `def resolve(self, request, handler)`
- Depends on: [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/backdoor/server.c)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py)

## lazyc2/models.py
- Doc: C2 data models extracted from lazyc2.py.
- Layer: business_logic
- Language: py
- Symbols:
  - `User` (class, line 16) `class User(UserMixin)`
  - `__init__` (method, line 17) `def __init__(self, user_data)`
- Depends on: [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py)

## lazyc2/state.py
- Doc: Global C2 server state — namespace for shared mutable objects.
- Layer: utility
- Language: py

## lazyc2/tools_registry.py
- Doc: Custom tool registry for the C2 dashboard.
- Layer: utility
- Language: py
- Symbols:
  - `ToolRegistryError` (class, line 29) `class ToolRegistryError(Exception)`
  - `ToolNotFound` (class, line 33) `class ToolNotFound(ToolRegistryError)`
  - `ToolValidationError` (class, line 37) `class ToolValidationError(ToolRegistryError)`
  - `render_command` (function, line 41) `def render_command(command, config)`
  - `ToolRegistry` (class, line 59) `class ToolRegistry`
  - `__init__` (method, line 62) `def __init__(self, tools_dir)`
  - `directory` (method, line 66) `def directory(self)`
  - `_path` (method, line 70) `def _path(self, name)`
  - `_read` (method, line 77) `def _read(self, path)`
  - `list` (method, line 89) `def list(self)`
  - `names` (method, line 111) `def names(self)`
  - `get` (method, line 118) `def get(self, name)`
  - `save` (method, line 133) `def save(self, name, command, trigger, active)`
  - `delete` (method, line 158) `def delete(self, name)`
- Depends on: [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/addon_args.py)
- Imported by: [`lazyc2/blueprints/tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/tools.py), [`tests/test_c2_tools_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_tools_registry.py)
