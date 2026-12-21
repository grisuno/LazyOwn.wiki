# Subsystem: extensions

## lazyc2/extensions/__init__.py
- Doc: Shared C2 extension modules.
- Layer: infrastructure
- Language: py
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_c2_short_urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_short_urls.py), [`tests/test_masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_masquerade_profiles.py)

## lazyc2/extensions/decoy.py
- Doc: Decoy / honeypot page for unauthenticated visitors.
- Layer: presentation
- Language: py
- Symbols:
  - `decoy_response` (function, line 19) `def decoy_response()`
  - `_alert_trigger` (function, line 77) `def _alert_trigger(mode, path, client_ip)`
  - `_maze_response` (function, line 103) `def _maze_response()`
- Depends on: [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/deception_alerts.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/tarpit_maze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/tarpit_maze.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/addons.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py), [`lazyc2/blueprints/compliance.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/compliance.py), [`lazyc2/blueprints/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/emulation.py), [`lazyc2/blueprints/graphs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/graphs.py), [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/operations.py), [`lazyc2/blueprints/promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/promptpacks.py), [`lazyc2/blueprints/tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/tools.py), [`tests/test_deception_layers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_deception_layers.py)

## lazyc2/extensions/masquerade.py
- Doc: Masquerade wiring for the C2 HTTP surface.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_is_werkzeug_default_page` (function, line 49) `def _is_werkzeug_default_page(body)`
  - `resolved_config` (function, line 63) `def resolved_config()`
  - `current_profile` (function, line 92) `def current_profile()`
  - `apply_masquerade` (function, line 100) `def apply_masquerade(app)`
  - `MasqueradeRequestHandler` (class, line 136) `class MasqueradeRequestHandler(WSGIRequestHandler)`
  - `request_handler_class` (function, line 207) `def request_handler_class(profile)`
  - `masquerade_ssl_context` (function, line 225) `def masquerade_ssl_context(certfile, keyfile, profile)`
  - `listener_options` (function, line 256) `def listener_options(wants_tls)`
  - `_shape_masquerade_headers` (function, line 114) `def _shape_masquerade_headers(response)`
  - `version_string` (method, line 146) `def version_string(self)`
  - `date_string` (method, line 150) `def date_string(self)`
  - `handle_one_request` (method, line 154) `def handle_one_request(self)`
  - `_profile_headers` (method, line 167) `def _profile_headers(self)`
  - `send_response` (method, line 180) `def send_response(self, code, message)`
  - `send_error` (method, line 186) `def send_error(self, code, message, explain)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_masquerade_profiles.py)

## lazyc2/extensions/short_urls.py
- Doc: Short URL management shim for the C2 phishing module.
- Layer: infrastructure
- Language: py
- Symbols:
  - `configure` (function, line 32) `def configure(sessions_phishing_dir)`
  - `_get_safe_file_path` (function, line 46) `def _get_safe_file_path(user_path)`
  - `is_valid_url` (function, line 76) `def is_valid_url(url)`
- Depends on: [`lazyc2/phishing/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/paths.py), [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/short_urls_store.py)
- Imported by: [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py)

## lazyc2/extensions/storage.py
- Doc: JSON-file storage helpers for the C2 web interface.
- Layer: data_access
- Language: py
- Symbols:
  - `configure` (function, line 20) `def configure(sessions_dir)`
  - `_session_path` (function, line 30) `def _session_path(name)`
  - `_atomic_write` (function, line 42) `def _atomic_write(path, text)`
  - `_write_json` (function, line 61) `def _write_json(path, payload, mode)`
  - `_read_json` (function, line 74) `def _read_json(path, default)`
  - `load_tasks` (function, line 93) `def load_tasks()`
  - `save_tasks` (function, line 102) `def save_tasks(tasks)`
  - `load_cves` (function, line 111) `def load_cves()`
  - `save_cves` (function, line 120) `def save_cves(cves)`
  - `load_note` (function, line 129) `def load_note()`
  - `save_note` (function, line 148) `def save_note(content)`
  - `load_event_config` (function, line 157) `def load_event_config()`
  - `save_event_config` (function, line 170) `def save_event_config(config)`
  - `load_notifications` (function, line 179) `def load_notifications()`
  - `save_notifications` (function, line 201) `def save_notifications(notifications)`
  - `load_banners` (function, line 210) `def load_banners()`
  - `load_routes` (function, line 232) `def load_routes()`
  - `save_routes` (function, line 247) `def save_routes(routes)`
- Imported by: [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py), [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/operations.py)

## lazyc2/extensions/text_utils.py
- Doc: Small text helpers shared by the C2 monolith and its package modules.
- Layer: infrastructure
- Language: py
- Symbols:
  - `clean_json` (function, line 17) `def clean_json(text)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py)

## lazyc2/extensions/users.py
- Doc: User management utilities for the C2 auth module.
- Layer: infrastructure
- Language: py
- Symbols:
  - `configure` (function, line 16) `def configure(users_path)`
  - `load_users` (function, line 26) `def load_users()`
  - `save_users` (function, line 48) `def save_users(users)`
  - `get_karma_name` (function, line 83) `def get_karma_name(elo)`
  - `is_insecure_credential` (function, line 108) `def is_insecure_credential(user, pwd)`
- Depends on: [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/__init__.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_rbac.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`tests/test_testme_law_imports.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_law_imports.py)

## lazyc2/extensions/yaml_loader.py
- Doc: Path-confined YAML loading shared by the C2 monolith and its blueprints.
- Layer: infrastructure
- Language: py
- Symbols:
  - `resolve_within` (function, line 31) `def resolve_within(allowed_base, name)`
  - `load_yaml_safely` (function, line 49) `def load_yaml_safely(file_path)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py)
