# Subsystem: lazygui

## lazygui/__init__.py
- Doc: LazyOwn Operator Console.
- Layer: utility
- Language: py
- Depends on: [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/version.py)

## lazygui/__main__.py
- Doc: Entry point for ``python -m lazygui``.
- Layer: utility
- Language: py
- Symbols:
  - `main` (function, line 14) `def main()`
- Depends on: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py)

## lazygui/app.py
- Doc: Application bootstrap.
- Layer: utility
- Language: py
- Symbols:
  - `Application` (class, line 34) `class Application`
  - `__init__` (method, line 37) `def __init__(self, argv)`
  - `run` (method, line 66) `def run(self)`
  - `_discover_credentials` (method, line 74) `def _discover_credentials(self)`
  - `_sync_credentials_to_settings` (method, line 88) `def _sync_credentials_to_settings(self, credentials)`
  - `show_connect_dialog` (method, line 99) `def show_connect_dialog(self)`
  - `_build_initial_backend` (method, line 118) `def _build_initial_backend(self)`
  - `_resolve_teamserver_url` (method, line 149) `def _resolve_teamserver_url(self)`
  - `_resolve_teamserver_credentials` (method, line 161) `def _resolve_teamserver_credentials(self)`
  - `_build_backend_from_request` (method, line 179) `def _build_backend_from_request(self, request)`
  - `_swap_backend` (method, line 187) `def _swap_backend(self, new_backend)`
  - `_start_backend` (method, line 206) `def _start_backend(self, backend)`
  - `_configure_qt_attributes` (method, line 225) `def _configure_qt_attributes(self)`
  - `_configure_qt_application_metadata` (method, line 230) `def _configure_qt_application_metadata(self)`
  - `_configure_logging` (method, line 236) `def _configure_logging(self)`
- Depends on: [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py), [`lazygui/config/c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py), [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py), [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/backend.py), [`lazygui/services/event_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/event_log.py), [`lazygui/services/factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/factory.py), [`lazygui/services/models.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/models.py), [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/teamserver_backend.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/manager.py), [`lazygui/windows/connect_dialog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/connect_dialog.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/main_window.py)
- Imported by: [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__main__.py)

## lazygui/version.py
- Doc: Single source of truth for the package version string.
- Layer: utility
- Language: py
- Imported by: [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__init__.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_recommender.py)
