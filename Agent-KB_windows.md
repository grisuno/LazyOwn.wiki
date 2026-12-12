# Subsystem: windows

## lazygui/windows/__init__.py
- Doc: Top-level windows and dialogs.
- Layer: utility
- Language: py
- Depends on: [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/command_palette_window.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/main_window.py)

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
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/constants.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/widgets/command_palette_list.py)
- Imported by: [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/__init__.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/main_window.py)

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
  - `_on_kind_changed` (method, line 186) `def _on_kind_changed(self, index)`
- Depends on: [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/c2_credentials.py), [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/settings.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/models.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/teamserver_backend.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/app.py), [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/__init__.py)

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
  - `_install_menu_bar` (method, line 147) `def _install_menu_bar(self)`
  - `_install_toolbar` (method, line 187) `def _install_toolbar(self)`
  - `_install_statusbar` (method, line 211) `def _install_statusbar(self)`
  - `_install_shortcuts` (method, line 236) `def _install_shortcuts(self)`
  - `_persist_geometry_and_state` (method, line 260) `def _persist_geometry_and_state(self)`
  - `_restore_geometry_and_state` (method, line 268) `def _restore_geometry_and_state(self)`
  - `_build_palette_actions` (method, line 277) `def _build_palette_actions(self)`
  - `_make_panel_toggle` (method, line 316) `def _make_panel_toggle(self, panel)`
  - `_make_theme_apply` (method, line 327) `def _make_theme_apply(self, identifier)`
  - `_on_operator_changed` (method, line 335) `def _on_operator_changed(self, operator)`
  - `_on_event_logged` (method, line 342) `def _on_event_logged(self, record)`
  - `_on_theme_changed` (method, line 347) `def _on_theme_changed(self, tokens)`
  - `_on_theme_menu_action` (method, line 355) `def _on_theme_menu_action(self)`
  - `_on_sessions_count_changed` (method, line 363) `def _on_sessions_count_changed(self, sessions)`
  - `_on_dashboard_updated` (method, line 368) `def _on_dashboard_updated(self, dashboard)`
  - `_show_beacon_command_modal` (method, line 372) `def _show_beacon_command_modal(self)`
  - `_show_command_palette` (method, line 380) `def _show_command_palette(self)`
  - `_emit_request_connect` (method, line 392) `def _emit_request_connect(self)`
  - `window_requests_connect` (method, line 396) `def window_requests_connect(self)`
  - `_tick_clock` (method, line 406) `def _tick_clock(self)`
  - `status_badge` (method, line 413) `def status_badge(self)`
  - `panels` (method, line 418) `def panels(self)`
  - `_toggle` (function, line 319) `def _toggle()`
  - `_apply` (function, line 330) `def _apply()`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/constants.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/config/settings.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/backend.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/event_log.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/models.py), [`lazygui/theme/animations.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/theme/animations.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/theme/manager.py), [`lazygui/theme/tokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/theme/tokens.py), [`lazygui/widgets/beacon_command_modal.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/widgets/beacon_command_modal.py), [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/widgets/command_palette_list.py), [`lazygui/widgets/status_badge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/widgets/status_badge.py), [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/widgets/toast.py), [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/command_palette_window.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/app.py), [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/windows/__init__.py)
