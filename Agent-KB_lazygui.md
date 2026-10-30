# Subsystem: lazygui

## lazygui/__init__.py
- Doc: LazyOwn Operator Console.
- Layer: utility
- Language: py
- Depends on: [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/version.py)

## lazygui/__main__.py
- Doc: Entry point for ``python -m lazygui``.
- Layer: utility
- Language: py
- Symbols:
  - `main` (function, line 14) `def main()`
- Depends on: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/app.py)

## lazygui/app.py
- Doc: Application bootstrap.
- Layer: utility
- Language: py
- Symbols:
  - `Application` (class, line 33) `class Application`
  - `__init__` (method, line 36) `def __init__(self, argv)`
  - `run` (method, line 65) `def run(self)`
  - `_discover_credentials` (method, line 73) `def _discover_credentials(self)`
  - `_sync_credentials_to_settings` (method, line 89) `def _sync_credentials_to_settings(self, credentials)`
  - `show_connect_dialog` (method, line 100) `def show_connect_dialog(self)`
  - `_build_initial_backend` (method, line 119) `def _build_initial_backend(self)`
  - `_resolve_teamserver_credentials` (method, line 150) `def _resolve_teamserver_credentials(self)`
  - `_build_backend_from_request` (method, line 167) `def _build_backend_from_request(self, request)`
  - `_swap_backend` (method, line 175) `def _swap_backend(self, new_backend)`
  - `_start_backend` (method, line 194) `def _start_backend(self, backend)`
  - `_configure_qt_attributes` (method, line 213) `def _configure_qt_attributes(self)`
  - `_configure_qt_application_metadata` (method, line 218) `def _configure_qt_application_metadata(self)`
  - `_configure_logging` (method, line 224) `def _configure_logging(self)`
- Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/core/logging.py), [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/c2_credentials.py), [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/config/settings.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/backend.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/event_log.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/factory.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/models.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/services/teamserver_backend.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/theme/manager.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/windows/main_window.py)
- Imported by: [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/__main__.py)

## lazygui/version.py
- Doc: Single source of truth for the package version string.
- Layer: utility
- Language: py
- Imported by: [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/lazygui/__init__.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/modules/exploit_recommender.py)
