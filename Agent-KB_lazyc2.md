# Subsystem: lazyc2

## lazyc2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/auth.py), [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/extensions/users.py)

## lazyc2/addon_creator.py
- Doc: LazyAddon creator contract for the LazyOwn C2 web interface.
- Layer: utility
- Language: py
- Symbols:
  - `AddonCreatorConfig` (class, line 71) `class AddonCreatorConfig`
  - `ParamSpec` (class, line 465) `class ParamSpec`
  - `AddonDraft` (class, line 498) `class AddonDraft`
  - `ValidationIssue` (class, line 525) `class ValidationIssue`
  - `AddonValidationError` (class, line 532) `class AddonValidationError(ValueError)`
  - `AddonValidator` (class, line 545) `class AddonValidator`
  - `AddonYamlRenderer` (class, line 848) `class AddonYamlRenderer`
  - `AddonStore` (class, line 933) `class AddonStore`
  - `_multi_values` (function, line 1155) `def _multi_values(form, key)`
  - `_first_value` (function, line 1176) `def _first_value(form, key)`
  - `_parse_bool` (function, line 1187) `def _parse_bool(value)`
  - `parse_addon_form` (function, line 1200) `def parse_addon_form(form)`
  - `_parse_param_rows` (function, line 1239) `def _parse_param_rows(form)`
  - `live_placeholders` (method, line 442) `def live_placeholders(cls)`
  - `to_dict` (method, line 483) `def to_dict(self)`
  - `__init__` (method, line 539) `def __init__(self, issues)`
  - `__init__` (method, line 552) `def __init__(self, draft, config)`
  - `validate` (method, line 566) `def validate(self)`
  - `is_valid` (method, line 580) `def is_valid(self)`
  - `_check_identity` (method, line 584) `def _check_identity(self)`
  - `_check_targeting` (method, line 628) `def _check_targeting(self)`
  - `_check_tool` (method, line 675) `def _check_tool(self)`
  - `_check_params` (method, line 726) `def _check_params(self)`
  - `_check_placeholders` (method, line 799) `def _check_placeholders(self, text, field)`
  - `_is_valid_repo_url` (method, line 839) `def _is_valid_repo_url(value)`
  - `__init__` (method, line 851) `def __init__(self, config)`
  - `render` (method, line 859) `def render(self, draft)`
  - `to_document` (method, line 877) `def to_document(self, draft)`
  - `_render_tool` (method, line 907) `def _render_tool(self, draft)`
  - `__init__` (method, line 942) `def __init__(self, config, base_dir)`
  - `resolve_path` (method, line 957) `def resolve_path(self, name)`
  - `resolve_existing_path` (method, line 972) `def resolve_existing_path(self, name)`
  - `_resolve_target` (method, line 994) `def _resolve_target(self, name, pattern)`
  - `exists` (method, line 1016) `def exists(self, name)`
  - `save` (method, line 1027) `def save(self, name, yaml_text)`
  - `_atomic_write` (method, line 1051) `def _atomic_write(self, target, text)`
  - `load` (method, line 1081) `def load(self, name)`
  - `delete` (method, line 1104) `def delete(self, name)`
  - `list_all` (method, line 1120) `def list_all(self)`
- Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/param_registry.py)
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/addons.py), [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_addon_creator.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_param_registry.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_placeholder_coverage.py)

## lazyc2/app_factory.py
- Doc: Flask application factory for the LazyOwn C2 server.
- Layer: presentation
- Language: py
- Symbols:
  - `_load_payload_config` (function, line 36) `def _load_payload_config()`
  - `_build_api_key_store` (function, line 45) `def _build_api_key_store(payload)`
  - `_load_or_create_secret_key` (function, line 64) `def _load_or_create_secret_key(sessions_dir)`
  - `_make_security_config` (function, line 78) `def _make_security_config(payload)`
  - `create_app` (function, line 92) `def create_app()`
  - `_factory_load_user` (function, line 139) `def _factory_load_user(user_id)`
  - `_handle_404` (function, line 178) `def _handle_404(_error)`
  - `_handle_405` (function, line 182) `def _handle_405(_error)`
  - `_handle_exception` (function, line 186) `def _handle_exception(error)`
  - `_add_security_headers` (function, line 193) `def _add_security_headers(response)`
  - `_FactoryUser` (class, line 143) `class _FactoryUser(UserMixin)`
  - `__init__` (method, line 144) `def __init__(self, data)`
- Depends on: [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/api_authz.py), [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/__init__.py), [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/loops.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/loops.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/blueprints/orchestrator.py), [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/extensions/__init__.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/services.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_rbac.py)

## lazyc2/models.py
- Doc: C2 data models extracted from lazyc2.py.
- Layer: business_logic
- Language: py
- Symbols:
  - `User` (class, line 16) `class User(UserMixin)`
  - `__init__` (method, line 17) `def __init__(self, user_data)`
- Depends on: [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_rbac.py)

## lazyc2/state.py
- Doc: Global C2 server state — namespace for shared mutable objects.
- Layer: utility
- Language: py
- Imported by: [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/static/js/jquery-3.5.1.slim.min.js)
