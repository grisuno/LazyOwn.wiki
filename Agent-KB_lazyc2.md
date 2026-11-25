# Subsystem: lazyc2

## lazyc2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/auth.py), [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/users.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/phishing/campaigns.py)

## lazyc2/addon_creator.py
- Doc: LazyAddon creator contract for the LazyOwn C2 web interface.
- Layer: utility
- Language: py
- Symbols:
  - `AddonCreatorConfig` (class, line 71) `class AddonCreatorConfig`
  - `ParamSpec` (class, line 473) `class ParamSpec`
  - `AddonDraft` (class, line 506) `class AddonDraft`
  - `ValidationIssue` (class, line 533) `class ValidationIssue`
  - `AddonValidationError` (class, line 540) `class AddonValidationError(ValueError)`
  - `AddonValidator` (class, line 553) `class AddonValidator`
  - `AddonYamlRenderer` (class, line 856) `class AddonYamlRenderer`
  - `AddonStore` (class, line 941) `class AddonStore`
  - `_multi_values` (function, line 1163) `def _multi_values(form, key)`
  - `_first_value` (function, line 1184) `def _first_value(form, key)`
  - `_parse_bool` (function, line 1195) `def _parse_bool(value)`
  - `parse_addon_form` (function, line 1208) `def parse_addon_form(form)`
  - `_parse_param_rows` (function, line 1247) `def _parse_param_rows(form)`
  - `live_placeholders` (method, line 444) `def live_placeholders(cls)`
  - `to_dict` (method, line 491) `def to_dict(self)`
  - `__init__` (method, line 547) `def __init__(self, issues)`
  - `__init__` (method, line 560) `def __init__(self, draft, config)`
  - `validate` (method, line 574) `def validate(self)`
  - `is_valid` (method, line 588) `def is_valid(self)`
  - `_check_identity` (method, line 592) `def _check_identity(self)`
  - `_check_targeting` (method, line 636) `def _check_targeting(self)`
  - `_check_tool` (method, line 683) `def _check_tool(self)`
  - `_check_params` (method, line 734) `def _check_params(self)`
  - `_check_placeholders` (method, line 807) `def _check_placeholders(self, text, field)`
  - `_is_valid_repo_url` (method, line 847) `def _is_valid_repo_url(value)`
  - `__init__` (method, line 859) `def __init__(self, config)`
  - `render` (method, line 867) `def render(self, draft)`
  - `to_document` (method, line 885) `def to_document(self, draft)`
  - `_render_tool` (method, line 915) `def _render_tool(self, draft)`
  - `__init__` (method, line 950) `def __init__(self, config, base_dir)`
  - `resolve_path` (method, line 965) `def resolve_path(self, name)`
  - `resolve_existing_path` (method, line 980) `def resolve_existing_path(self, name)`
  - `_resolve_target` (method, line 1002) `def _resolve_target(self, name, pattern)`
  - `exists` (method, line 1024) `def exists(self, name)`
  - `save` (method, line 1035) `def save(self, name, yaml_text)`
  - `_atomic_write` (method, line 1059) `def _atomic_write(self, target, text)`
  - `load` (method, line 1089) `def load(self, name)`
  - `delete` (method, line 1112) `def delete(self, name)`
  - `list_all` (method, line 1128) `def list_all(self)`
- Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/param_registry.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/payload_schema.py)
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/addons.py), [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_addon_creator.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_placeholder_coverage.py)

## lazyc2/app_factory.py
- Doc: Flask application factory for the LazyOwn C2 server.
- Layer: presentation
- Language: py
- Symbols:
  - `_load_payload_config` (function, line 37) `def _load_payload_config()`
  - `_build_api_key_store` (function, line 46) `def _build_api_key_store(payload)`
  - `_load_or_create_secret_key` (function, line 65) `def _load_or_create_secret_key(sessions_dir)`
  - `_make_security_config` (function, line 79) `def _make_security_config(payload)`
  - `create_app` (function, line 93) `def create_app()`
  - `_factory_load_user` (function, line 140) `def _factory_load_user(user_id)`
  - `_handle_404` (function, line 180) `def _handle_404(_error)`
  - `_handle_405` (function, line 184) `def _handle_405(_error)`
  - `_handle_exception` (function, line 188) `def _handle_exception(error)`
  - `_add_security_headers` (function, line 195) `def _add_security_headers(response)`
  - `_FactoryUser` (class, line 144) `class _FactoryUser(UserMixin)`
  - `__init__` (method, line 145) `def __init__(self, data)`
- Depends on: [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/__init__.py), [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/lazybox.py), [`lazyc2/blueprints/loops.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/loops.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/orchestrator.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/__init__.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/security/services.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/lazy_rbac.py)

## lazyc2/models.py
- Doc: C2 data models extracted from lazyc2.py.
- Layer: business_logic
- Language: py
- Symbols:
  - `User` (class, line 16) `class User(UserMixin)`
  - `__init__` (method, line 17) `def __init__(self, user_data)`
- Depends on: [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/lazy_rbac.py)

## lazyc2/state.py
- Doc: Global C2 server state — namespace for shared mutable objects.
- Layer: utility
- Language: py
- Imported by: [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/static/js/jquery-3.5.1.slim.min.js)
