# Subsystem: blueprints (page 2 of 2)
Previous: [KB_blueprints.md](Agent-KB_blueprints)

## lazyc2/blueprints/orchestrator.py
- Doc: Orchestrator REST + web panel for the LazyOwn C2 dashboard.
- Layer: presentation
- Language: py
- Symbols:
  - `_error` (function, line 56) `def _error(message, status)`
  - `_namespaced_path` (function, line 61) `def _namespaced_path(name)`
  - `_world_snapshot` (function, line 66) `def _world_snapshot()`
  - `_status_payload` (function, line 86) `def _status_payload()`
  - `status` (function, line 102) `def status()`
  - `world` (function, line 109) `def world()`
  - `verbs` (function, line 123) `def verbs()`
  - `_read_body_name` (function, line 139) `def _read_body_name()`
  - `verbs_toggle` (function, line 147) `def verbs_toggle()`
  - `stages_toggle` (function, line 164) `def stages_toggle()`
  - `stage_names` (function, line 178) `def stage_names()`
  - `triggers` (function, line 191) `def triggers()`
  - `triggers_add` (function, line 200) `def triggers_add()`
  - `triggers_seed` (function, line 220) `def triggers_seed()`
  - `triggers_delete` (function, line 229) `def triggers_delete(trigger_id)`
  - `panel` (function, line 240) `def panel()`
  - `panel_json` (function, line 260) `def panel_json()`
- Depends on: [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/api.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_triggers.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/trigger_policy.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/verb_catalog.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_api.py)

## lazyc2/blueprints/phishing.py
- Doc: Phishing blueprint for the LazyOwn C2 server.
- Layer: presentation
- Language: py
- Symbols:
  - `_get_config` (function, line 46) `def _get_config(key, default)`
  - `create_short_url` (function, line 53) `def create_short_url()`
  - `track_interaction` (function, line 93) `def track_interaction(short_url)`
  - `update_short_url` (function, line 130) `def update_short_url(short_url)`
  - `delete_short_url` (function, line 157) `def delete_short_url(short_url)`
  - `redirect_to_file` (function, line 175) `def redirect_to_file(short_url)`
  - `webserver_report` (function, line 199) `def webserver_report(filename)`
  - `download_files` (function, line 217) `def download_files(filename)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/extensions/short_urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/short_urls.py), [`lazyc2/phishing/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/paths.py), [`lazyc2/phishing/stage_files.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/stage_files.py), [`lazyc2/security/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/auth.py), [`lazyc2/security/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/validators.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/security_sanitizers.py)
- Imported by: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py)

## lazyc2/blueprints/promptpacks.py
- Doc: Prompt-pack blueprint — reversible memory-file packs over HTTP.
- Layer: presentation
- Language: py
- Symbols:
  - `_config` (function, line 28) `def _config()`
  - `_manager` (function, line 35) `def _manager()`
  - `_allowed_target` (function, line 42) `def _allowed_target(raw)`
  - `promptpacks_status` (function, line 60) `def promptpacks_status()`
  - `promptpacks_apply` (function, line 71) `def promptpacks_apply()`
  - `promptpacks_remove` (function, line 95) `def promptpacks_remove()`
  - `promptpacks_restore` (function, line 109) `def promptpacks_restore()`
- Depends on: [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/session_auth.py), [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/decoy.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py), [`modules/lazy_promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_promptpacks.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- Imported by: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py)

## lazyc2/blueprints/session_auth.py
- Doc: Session-based authentication gate for operator dashboard blueprints.
- Layer: presentation
- Language: py
- Symbols:
  - `require_operator_session` (function, line 20) `def require_operator_session(blueprint, login_endpoint)`
  - `_guard` (function, line 36) `def _guard()`
- Imported by: [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/addons.py), [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/campaign.py), [`lazyc2/blueprints/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/configurator.py), [`lazyc2/blueprints/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/emulation.py), [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/lazybox.py), [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/operations.py), [`lazyc2/blueprints/promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/promptpacks.py), [`tests/test_c2_campaign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_campaign.py), [`tests/test_loop_configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_configurator.py), [`tests/test_loop_llm_profile_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_profile_surface.py), [`tests/test_loop_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_service.py)

## lazyc2/blueprints/tools.py
- Doc: Custom tool management blueprint for the C2 dashboard.
- Layer: presentation
- Language: py
- Symbols:
  - `_registry` (function, line 21) `def _registry()`
  - `_payload` (function, line 26) `def _payload()`
  - `list_tools` (function, line 34) `def list_tools()`
  - `create_tool` (function, line 45) `def create_tool()`
  - `view_tool` (function, line 67) `def view_tool(toolname)`
  - `update_tool` (function, line 82) `def update_tool(toolname)`
  - `delete_tool` (function, line 105) `def delete_tool(toolname)`
- Depends on: [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/decoy.py), [`lazyc2/security/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/auth.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py), [`lazyc2/tools_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/tools_registry.py)
- Imported by: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/__init__.py)

