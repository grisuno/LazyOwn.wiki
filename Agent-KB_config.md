# Subsystem: config

## lazygui/config/__init__.py
- Doc: Configuration layer.
- Layer: infrastructure
- Language: py
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py)

## lazygui/config/c2_credentials.py
- Doc: C2 auto-generated credentials discovery.
- Layer: infrastructure
- Language: py
- Symbols:
  - `C2Credentials` (class, line 24) `class C2Credentials`
  - `load_c2_credentials_from_file` (function, line 38) `def load_c2_credentials_from_file(file_path)`
  - `load_c2_credentials` (function, line 71) `def load_c2_credentials(project_root)`
  - `empty` (method, line 33) `def empty(cls)`
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/config/c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py)

## lazygui/config/c2_endpoint.py
- Doc: Live C2 endpoint discovery for the operator console.
- Layer: presentation
- Language: py
- Symbols:
  - `load_payload` (function, line 35) `def load_payload(project_root)`
  - `configured_host` (function, line 51) `def configured_host(payload)`
  - `configured_port` (function, line 67) `def configured_port(payload)`
  - `configured_scheme` (function, line 82) `def configured_scheme(project_root)`
  - `payload_base_url` (function, line 96) `def payload_base_url(project_root)`
  - `_host_reachable` (function, line 109) `def _host_reachable(host, port)`
  - `resolve_base_url` (function, line 126) `def resolve_base_url(project_root, saved_url)`
  - `resolve_credentials` (function, line 156) `def resolve_credentials(project_root, saved_username, saved_password)`
- Depends on: [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/teamserver_backend.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py), [`tests/test_lazygui_c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_c2_endpoint.py)

## lazygui/config/constants.py
- Doc: Immutable application constants.
- Layer: infrastructure
- Language: py
- Symbols:
  - `WindowConstants` (class, line 18) `class WindowConstants`
  - `TimingConstants` (class, line 34) `class TimingConstants`
  - `AnimationConstants` (class, line 53) `class AnimationConstants`
  - `NetworkConstants` (class, line 70) `class NetworkConstants`
  - `PtyConstants` (class, line 118) `class PtyConstants`
  - `FontConstants` (class, line 131) `class FontConstants`
  - `KeybindingConstants` (class, line 156) `class KeybindingConstants`
  - `IdentifierConstants` (class, line 174) `class IdentifierConstants`
  - `ThemeConstants` (class, line 193) `class ThemeConstants`
  - `BackendConstants` (class, line 208) `class BackendConstants`
  - `PanelConstants` (class, line 217) `class PanelConstants`
  - `EventLogConstants` (class, line 241) `class EventLogConstants`
  - `CommandPaletteConstants` (class, line 250) `class CommandPaletteConstants`
  - `AppConstants` (class, line 259) `class AppConstants`
  - `panel_labels` (method, line 276) `def panel_labels(self)`
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/__init__.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py), [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/base.py), [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/campaign_panel.py), [`lazygui/panels/credentials_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/credentials_panel.py), [`lazygui/panels/cve_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/cve_panel.py), [`lazygui/panels/event_log_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/event_log_panel.py), [`lazygui/panels/graph_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/graph_panel.py), [`lazygui/panels/history_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/history_panel.py), [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/killchain_panel.py), [`lazygui/panels/listeners_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/listeners_panel.py), [`lazygui/panels/loops_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/loops_panel.py), [`lazygui/panels/marketplace_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/marketplace_panel.py), [`lazygui/panels/sessions_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/sessions_panel.py), [`lazygui/panels/terminal_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/terminal_panel.py), [`lazygui/panels/timeline_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/timeline_panel.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/event_log.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/factory.py), [`lazygui/services/local_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/local_backend.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/teamserver_backend.py), [`lazygui/theme/animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/animations.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/manager.py), [`lazygui/theme/qss_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/qss_builder.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/command_palette_list.py), [`lazygui/widgets/event_log_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/event_log_view.py), [`lazygui/widgets/filter_bar.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/filter_bar.py), [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/graph_view.py), [`lazygui/widgets/terminal_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/terminal_view.py), [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/toast.py), [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/command_palette_window.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/main_window.py), [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_animations.py), [`tests/test_lazygui_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_backend.py), [`tests/test_lazygui_graph_widget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_graph_widget.py), [`tests/test_lazygui_resilience.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_resilience.py)

## lazygui/config/paths.py
- Doc: Filesystem layout resolver.
- Layer: infrastructure
- Language: py
- Symbols:
  - `AppPaths` (class, line 19) `class AppPaths`
  - `_detect_project_root` (function, line 79) `def _detect_project_root()`
  - `config_dir` (method, line 32) `def config_dir(self)`
  - `settings_file` (method, line 39) `def settings_file(self)`
  - `layout_file` (method, line 44) `def layout_file(self)`
  - `project_run_script` (method, line 49) `def project_run_script(self)`
  - `lazyc2_script` (method, line 54) `def lazyc2_script(self)`
  - `c2_credentials_path` (method, line 59) `def c2_credentials_path(self)`
  - `sessions_dir` (method, line 69) `def sessions_dir(self)`
  - `ensure_config_dir` (method, line 73) `def ensure_config_dir(self)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/__init__.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/factory.py), [`lazygui/services/local_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/local_backend.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py)

## lazygui/config/settings.py
- Doc: Persisted user settings.
- Layer: infrastructure
- Language: py
- Symbols:
  - `AppSettings` (class, line 27) `class AppSettings`
  - `load` (method, line 35) `def load(cls, constants, paths)`
  - `save` (method, line 47) `def save(self)`
  - `get` (method, line 55) `def get(self, key, default)`
  - `set` (method, line 59) `def set(self, key, value)`
  - `theme_id` (method, line 64) `def theme_id(self)`
  - `theme_id` (method, line 69) `def theme_id(self, value)`
  - `last_backend_id` (method, line 73) `def last_backend_id(self)`
  - `last_backend_id` (method, line 78) `def last_backend_id(self, value)`
  - `last_teamserver_url` (method, line 84) `def last_teamserver_url(self)`
  - `last_teamserver_url` (method, line 94) `def last_teamserver_url(self, value)`
  - `last_operator_name` (method, line 98) `def last_operator_name(self)`
  - `last_operator_name` (method, line 107) `def last_operator_name(self, value)`
  - `last_teamserver_password` (method, line 111) `def last_teamserver_password(self)`
  - `last_teamserver_password` (method, line 116) `def last_teamserver_password(self, value)`
  - `c2_credentials_loaded` (method, line 120) `def c2_credentials_loaded(self)`
  - `c2_credentials_loaded` (method, line 125) `def c2_credentials_loaded(self, value)`
  - `snapshot` (method, line 128) `def snapshot(self)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/__init__.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/manager.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/main_window.py)
