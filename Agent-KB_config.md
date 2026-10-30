# Subsystem: config

## lazygui/config/__init__.py
- Doc: Configuration layer.
- Layer: infrastructure
- Language: py
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/settings.py)

## lazygui/config/c2_credentials.py
- Doc: C2 auto-generated credentials discovery.
- Layer: infrastructure
- Language: py
- Symbols:
  - `C2Credentials` (class, line 24) `class C2Credentials`
  - `load_c2_credentials_from_file` (function, line 38) `def load_c2_credentials_from_file(file_path)`
  - `load_c2_credentials` (function, line 71) `def load_c2_credentials(project_root)`
  - `empty` (method, line 33) `def empty(cls)`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/core/logging.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/app.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/connect_dialog.py)

## lazygui/config/constants.py
- Doc: Immutable application constants.
- Layer: infrastructure
- Language: py
- Symbols:
  - `WindowConstants` (class, line 18) `class WindowConstants`
  - `TimingConstants` (class, line 34) `class TimingConstants`
  - `NetworkConstants` (class, line 48) `class NetworkConstants`
  - `PtyConstants` (class, line 86) `class PtyConstants`
  - `FontConstants` (class, line 99) `class FontConstants`
  - `KeybindingConstants` (class, line 124) `class KeybindingConstants`
  - `IdentifierConstants` (class, line 142) `class IdentifierConstants`
  - `ThemeConstants` (class, line 161) `class ThemeConstants`
  - `BackendConstants` (class, line 176) `class BackendConstants`
  - `PanelConstants` (class, line 185) `class PanelConstants`
  - `EventLogConstants` (class, line 205) `class EventLogConstants`
  - `CommandPaletteConstants` (class, line 214) `class CommandPaletteConstants`
  - `AppConstants` (class, line 223) `class AppConstants`
  - `panel_labels` (method, line 239) `def panel_labels(self)`
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/__init__.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/settings.py), [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/base.py), [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/campaign_panel.py), [`lazygui/panels/credentials_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/credentials_panel.py), [`lazygui/panels/cve_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/cve_panel.py), [`lazygui/panels/event_log_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/event_log_panel.py), [`lazygui/panels/graph_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/graph_panel.py), [`lazygui/panels/history_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/history_panel.py), [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/killchain_panel.py), [`lazygui/panels/listeners_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/listeners_panel.py), [`lazygui/panels/marketplace_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/marketplace_panel.py), [`lazygui/panels/registry.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/registry.py), [`lazygui/panels/sessions_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/sessions_panel.py), [`lazygui/panels/terminal_panel.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/panels/terminal_panel.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/event_log.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/factory.py), [`lazygui/services/local_backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/local_backend.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/teamserver_backend.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/theme/manager.py), [`lazygui/theme/qss_builder.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/theme/qss_builder.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/widgets/command_palette_list.py), [`lazygui/widgets/event_log_view.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/widgets/event_log_view.py), [`lazygui/widgets/filter_bar.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/widgets/filter_bar.py), [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/widgets/graph_view.py), [`lazygui/widgets/terminal_view.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/widgets/terminal_view.py), [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/command_palette_window.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/main_window.py), [`tests/test_lazygui_backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/tests/test_lazygui_backend.py), [`tests/test_lazygui_graph_widget.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/tests/test_lazygui_graph_widget.py)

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
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/constants.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/__init__.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/settings.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/factory.py), [`lazygui/services/local_backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/local_backend.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/connect_dialog.py)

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
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/core/logging.py), [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/paths.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/app.py), [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/__init__.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/theme/manager.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/main_window.py)
