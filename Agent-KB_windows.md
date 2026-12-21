# Subsystem: windows

## lazygui/windows/__init__.py
- Doc: Top-level windows and dialogs.
- Layer: utility
- Language: py
- Depends on: [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/command_palette_window.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/main_window.py)

## lazygui/windows/command_palette_window.py
- Doc: Frameless palette window invoked by ``Ctrl+K``.
- Layer: utility
- Language: py
- Symbols:
  - `CommandPaletteWindow` (class, line 15) `class CommandPaletteWindow(QWidget)`
  - `__init__` (method, line 18) `def __init__(self, constants, actions, parent)`
  - `set_actions` (method, line 43) `def set_actions(self, actions)`
  - `keyPressEvent` (method, line 48) `def keyPressEvent(self, event)`
  - `showEvent` (method, line 71) `def showEvent(self, event)`
  - `_on_action_invoked` (method, line 77) `def _on_action_invoked(self, action)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/command_palette_list.py)
- Imported by: [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/__init__.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/main_window.py)

## lazygui/windows/connect_dialog.py
- Doc: Connection dialog for picking a backend.
- Layer: utility
- Language: py
- Symbols:
  - `ConnectionRequest` (class, line 39) `class ConnectionRequest`
  - `ConnectDialog` (class, line 50) `class ConnectDialog(QDialog)`
  - `__init__` (method, line 53) `def __init__(self, constants, settings, paths, parent)`
  - `request` (method, line 105) `def request(self)`
  - `persist_choice` (method, line 120) `def persist_choice(self)`
  - `_build_local_page` (method, line 135) `def _build_local_page(self)`
  - `_build_teamserver_page` (method, line 150) `def _build_teamserver_page(self)`
  - `_restore_last_choice` (method, line 168) `def _restore_last_choice(self)`
  - `_on_kind_changed` (method, line 184) `def _on_kind_changed(self, index)`
- Depends on: [`lazygui/config/c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py), [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/models.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/teamserver_backend.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/__init__.py)

## lazygui/windows/main_window.py
- Doc: Operator console main window.
- Layer: utility
- Language: py
- Symbols:
  - `MainWindow` (class, line 39) `class MainWindow(QMainWindow)`
  - `__init__` (method, line 42) `def __init__(self, constants, settings, theme_manager, backend, event_log, parent)`
  - `closeEvent` (method, line 103) `def closeEvent(self, event)`
  - `showEvent` (method, line 112) `def showEvent(self, event)`
  - `_on_backend_status` (method, line 119) `def _on_backend_status(self, status)`
  - `_install_layout` (method, line 124) `def _install_layout(self)`
  - `_install_menu_bar` (method, line 151) `def _install_menu_bar(self)`
  - `_install_toolbar` (method, line 191) `def _install_toolbar(self)`
  - `_install_statusbar` (method, line 215) `def _install_statusbar(self)`
  - `_install_shortcuts` (method, line 240) `def _install_shortcuts(self)`
  - `_persist_geometry_and_state` (method, line 264) `def _persist_geometry_and_state(self)`
  - `_restore_geometry_and_state` (method, line 272) `def _restore_geometry_and_state(self)`
  - `_build_palette_actions` (method, line 281) `def _build_palette_actions(self)`
  - `_make_panel_toggle` (method, line 320) `def _make_panel_toggle(self, panel)`
  - `_make_theme_apply` (method, line 331) `def _make_theme_apply(self, identifier)`
  - `_on_operator_changed` (method, line 339) `def _on_operator_changed(self, operator)`
  - `_on_event_logged` (method, line 346) `def _on_event_logged(self, record)`
  - `_on_theme_changed` (method, line 351) `def _on_theme_changed(self, tokens)`
  - `_on_theme_menu_action` (method, line 359) `def _on_theme_menu_action(self)`
  - `_on_sessions_count_changed` (method, line 367) `def _on_sessions_count_changed(self, sessions)`
  - `_on_dashboard_updated` (method, line 372) `def _on_dashboard_updated(self, dashboard)`
  - `_show_beacon_command_modal` (method, line 376) `def _show_beacon_command_modal(self)`
  - `_show_command_palette` (method, line 384) `def _show_command_palette(self)`
  - `_emit_request_connect` (method, line 396) `def _emit_request_connect(self)`
  - `window_requests_connect` (method, line 400) `def window_requests_connect(self)`
  - `_tick_clock` (method, line 410) `def _tick_clock(self)`
  - `status_badge` (method, line 417) `def status_badge(self)`
  - `panels` (method, line 422) `def panels(self)`
  - `_toggle` (function, line 323) `def _toggle()`
  - `_apply` (function, line 334) `def _apply()`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/backend.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/event_log.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/models.py), [`lazygui/theme/animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/animations.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/manager.py), [`lazygui/theme/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/tokens.py), [`lazygui/widgets/beacon_command_modal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/beacon_command_modal.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/command_palette_list.py), [`lazygui/widgets/status_badge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/status_badge.py), [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/toast.py), [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/command_palette_window.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py), [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/__init__.py)
