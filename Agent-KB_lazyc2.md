# Subsystem: lazyc2

## lazyc2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/auth.py), [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/users.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/phishing/campaigns.py)

## lazyc2/addon_creator.py
- Doc: LazyAddon creator contract for the LazyOwn C2 web interface.
- Layer: utility
- Language: py
- Symbols:
  - `AddonCreatorConfig` (class, line 71) `class AddonCreatorConfig`
  - `ParamSpec` (class, line 474) `class ParamSpec`
  - `AddonDraft` (class, line 507) `class AddonDraft`
  - `ValidationIssue` (class, line 534) `class ValidationIssue`
  - `AddonValidationError` (class, line 541) `class AddonValidationError(ValueError)`
  - `AddonValidator` (class, line 554) `class AddonValidator`
  - `AddonYamlRenderer` (class, line 861) `class AddonYamlRenderer`
  - `AddonStore` (class, line 946) `class AddonStore`
  - `_multi_values` (function, line 1168) `def _multi_values(form, key)`
  - `_first_value` (function, line 1189) `def _first_value(form, key)`
  - `_parse_bool` (function, line 1200) `def _parse_bool(value)`
  - `parse_addon_form` (function, line 1213) `def parse_addon_form(form)`
  - `_parse_param_rows` (function, line 1252) `def _parse_param_rows(form)`
  - `live_placeholders` (method, line 445) `def live_placeholders(cls)`
  - `to_dict` (method, line 492) `def to_dict(self)`
  - `__init__` (method, line 548) `def __init__(self, issues)`
  - `__init__` (method, line 561) `def __init__(self, draft, config)`
  - `validate` (method, line 575) `def validate(self)`
  - `is_valid` (method, line 589) `def is_valid(self)`
  - `_check_identity` (method, line 593) `def _check_identity(self)`
  - `_check_targeting` (method, line 637) `def _check_targeting(self)`
  - `_check_tool` (method, line 684) `def _check_tool(self)`
  - `_check_params` (method, line 735) `def _check_params(self)`
  - `_check_placeholders` (method, line 808) `def _check_placeholders(self, text, field)`
  - `_is_valid_repo_url` (method, line 852) `def _is_valid_repo_url(value)`
  - `__init__` (method, line 864) `def __init__(self, config)`
  - `render` (method, line 872) `def render(self, draft)`
  - `to_document` (method, line 890) `def to_document(self, draft)`
  - `_render_tool` (method, line 920) `def _render_tool(self, draft)`
  - `__init__` (method, line 955) `def __init__(self, config, base_dir)`
  - `resolve_path` (method, line 970) `def resolve_path(self, name)`
  - `resolve_existing_path` (method, line 985) `def resolve_existing_path(self, name)`
  - `_resolve_target` (method, line 1007) `def _resolve_target(self, name, pattern)`
  - `exists` (method, line 1029) `def exists(self, name)`
  - `save` (method, line 1040) `def save(self, name, yaml_text)`
  - `_atomic_write` (method, line 1064) `def _atomic_write(self, target, text)`
  - `load` (method, line 1094) `def load(self, name)`
  - `delete` (method, line 1117) `def delete(self, name)`
  - `list_all` (method, line 1133) `def list_all(self)`
- Depends on: [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/addon_args.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py)
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/addons.py), [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_addon_args.py), [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_addon_creator.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_placeholder_coverage.py)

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
  - `_enforce_https_redirect` (function, line 249) `def _enforce_https_redirect()`
  - `_handle_404` (function, line 254) `def _handle_404(_error)`
  - `_handle_405` (function, line 258) `def _handle_405(_error)`
  - `_handle_exception` (function, line 262) `def _handle_exception(error)`
  - `_add_security_headers` (function, line 268) `def _add_security_headers(response)`
  - `_FactoryUser` (class, line 221) `class _FactoryUser(UserMixin)`
  - `__init__` (method, line 222) `def __init__(self, data)`
- Depends on: [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/api_authz.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/__init__.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/orchestrator.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/__init__.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/extensions/masquerade.py), [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/constants.py), [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/cors.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/csrf_flow.py), [`lazyc2/security/https_redirect.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/https_redirect.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/services.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_rbac.py)
- Imported by: [`tests/test_c2_boot_parity.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_boot_parity.py)

## lazyc2/models.py
- Doc: C2 data models extracted from lazyc2.py.
- Layer: business_logic
- Language: py
- Symbols:
  - `User` (class, line 16) `class User(UserMixin)`
  - `__init__` (method, line 17) `def __init__(self, user_data)`
- Depends on: [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_rbac.py)

## lazyc2/state.py
- Doc: Global C2 server state — namespace for shared mutable objects.
- Layer: utility
- Language: py
- Imported by: [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/jquery-3.5.1.slim.min.js)
