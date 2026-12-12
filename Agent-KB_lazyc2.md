# Subsystem: lazyc2

## lazyc2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/extensions/users.py)

## lazyc2/addon_creator.py
- Doc: LazyAddon creator contract for the LazyOwn C2 web interface.
- Layer: utility
- Language: py
- Symbols:
  - `AddonCreatorConfig` (class, line 71) `class AddonCreatorConfig`
  - `ParamSpec` (class, line 476) `class ParamSpec`
  - `AddonDraft` (class, line 509) `class AddonDraft`
  - `ValidationIssue` (class, line 536) `class ValidationIssue`
  - `AddonValidationError` (class, line 543) `class AddonValidationError(ValueError)`
  - `AddonValidator` (class, line 556) `class AddonValidator`
  - `AddonYamlRenderer` (class, line 863) `class AddonYamlRenderer`
  - `AddonStore` (class, line 948) `class AddonStore`
  - `_multi_values` (function, line 1170) `def _multi_values(form, key)`
  - `_first_value` (function, line 1191) `def _first_value(form, key)`
  - `_parse_bool` (function, line 1202) `def _parse_bool(value)`
  - `parse_addon_form` (function, line 1215) `def parse_addon_form(form)`
  - `_parse_param_rows` (function, line 1254) `def _parse_param_rows(form)`
  - `live_placeholders` (method, line 447) `def live_placeholders(cls)`
  - `to_dict` (method, line 494) `def to_dict(self)`
  - `__init__` (method, line 550) `def __init__(self, issues)`
  - `__init__` (method, line 563) `def __init__(self, draft, config)`
  - `validate` (method, line 577) `def validate(self)`
  - `is_valid` (method, line 591) `def is_valid(self)`
  - `_check_identity` (method, line 595) `def _check_identity(self)`
  - `_check_targeting` (method, line 639) `def _check_targeting(self)`
  - `_check_tool` (method, line 686) `def _check_tool(self)`
  - `_check_params` (method, line 737) `def _check_params(self)`
  - `_check_placeholders` (method, line 810) `def _check_placeholders(self, text, field)`
  - `_is_valid_repo_url` (method, line 854) `def _is_valid_repo_url(value)`
  - `__init__` (method, line 866) `def __init__(self, config)`
  - `render` (method, line 874) `def render(self, draft)`
  - `to_document` (method, line 892) `def to_document(self, draft)`
  - `_render_tool` (method, line 922) `def _render_tool(self, draft)`
  - `__init__` (method, line 957) `def __init__(self, config, base_dir)`
  - `resolve_path` (method, line 972) `def resolve_path(self, name)`
  - `resolve_existing_path` (method, line 987) `def resolve_existing_path(self, name)`
  - `_resolve_target` (method, line 1009) `def _resolve_target(self, name, pattern)`
  - `exists` (method, line 1031) `def exists(self, name)`
  - `save` (method, line 1042) `def save(self, name, yaml_text)`
  - `_atomic_write` (method, line 1066) `def _atomic_write(self, target, text)`
  - `load` (method, line 1096) `def load(self, name)`
  - `delete` (method, line 1119) `def delete(self, name)`
  - `list_all` (method, line 1135) `def list_all(self)`
- Depends on: [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py)
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/addons.py), [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_creator.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_placeholder_coverage.py)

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
- Depends on: [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/api_authz.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/__init__.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/orchestrator.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/extensions/__init__.py), [`lazyc2/extensions/masquerade.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/extensions/masquerade.py), [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/constants.py), [`lazyc2/security/cors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/cors.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/csrf_flow.py), [`lazyc2/security/https_redirect.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/https_redirect.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/services.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_rbac.py)
- Imported by: [`tests/test_c2_boot_parity.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_c2_boot_parity.py)

## lazyc2/models.py
- Doc: C2 data models extracted from lazyc2.py.
- Layer: business_logic
- Language: py
- Symbols:
  - `User` (class, line 16) `class User(UserMixin)`
  - `__init__` (method, line 17) `def __init__(self, user_data)`
- Depends on: [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_rbac.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/auth.py)

## lazyc2/state.py
- Doc: Global C2 server state — namespace for shared mutable objects.
- Layer: utility
- Language: py
