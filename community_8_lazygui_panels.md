# lazygui/panels

*Community 8 | 57 files | cohesion 0.97*

## Definition

This community groups 57 file(s) rooted at `lazygui/panels` with dominant language py (cohesion 0.97). Central symbols: `AnimationConstants`, `AppConstants`, `AppPaths`, `AppSettings`, `Application`, `Backend`, `BackendConstants`, `BackendDescriptor`. Core file: [`tests/test_lazygui_backend.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_backend.py) (59 symbols). Documented purpose: Entry point for ``python -m lazygui``.  Delegates to :class:`lazygui.app.Application` so command-line invocation and programmatic embedding share the same boots.

## Files

### `lazygui/panels` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/panels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/__init__.py) | py | utility | 0 | yes |
| [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/base.py) | py | utility | 4 | yes |
| [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/campaign_panel.py) | py | utility | 9 | yes |

### `lazygui/widgets` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/widgets/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/__init__.py) | py | presentation | 0 | yes |
| [`lazygui/widgets/beacon_command_modal.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/beacon_command_modal.py) | py | presentation | 14 | yes |
| [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/command_palette_list.py) | py | presentation | 10 | yes |

### `lazygui/services` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/services/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/services/__init__.py) | py | business_logic | 0 | yes |
| [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/services/backend.py) | py | business_logic | 20 | yes |

### `lazygui/theme/palettes` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/theme/palettes/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/__init__.py) | py | utility | 1 | yes |
| [`lazygui/theme/palettes/catppuccin_mocha.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/catppuccin_mocha.py) | py | utility | 0 | yes |

### `lazygui/config` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/__init__.py) | py | infrastructure | 0 | yes |
| [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py) | py | infrastructure | 4 | yes |

### `lazygui/theme` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/theme/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/__init__.py) | py | utility | 0 | yes |
| [`lazygui/theme/animations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/animations.py) | py | utility | 6 | yes |

### `tests` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_animations.py) | py | testing | 12 | yes |
| [`tests/test_lazygui_backend.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_backend.py) | py | testing | 59 | yes |

### `lazygui/windows` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/windows/__init__.py) | py | utility | 0 | yes |
| [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/windows/command_palette_window.py) | py | utility | 6 | yes |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/__main__.py) | py | utility | 1 | yes |
| [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py) | py | utility | 14 | yes |

*... and 37 more files in this community.*


## Key Symbols

- `main` (function, [`lazygui/__main__.py:14`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/__main__.py#L14)) `def main()` - Bootstrap the GUI and run the Qt event loop.
- `Application` (class, [`lazygui/app.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L33)) `class Application` - Owns the QApplication instance and the lifetime of every subsystem.
- `__init__` (method, [`lazygui/app.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L36)) `def __init__(self, argv)` - Build constants/settings/theme/backend/main-window.
- `run` (method, [`lazygui/app.py:65`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L65)) `def run(self)` - Show the main window, start the backend, and run the event loop.
- `_discover_credentials` (method, [`lazygui/app.py:73`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L73)) `def _discover_credentials(self)` - Attempt to load auto-generated credentials from the project root.
- `_sync_credentials_to_settings` (method, [`lazygui/app.py:89`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L89)) `def _sync_credentials_to_settings(self, credentials)` - Persist auto-discovered credentials into settings.
- `show_connect_dialog` (method, [`lazygui/app.py:100`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L100)) `def show_connect_dialog(self)` - Open the connection dialog and swap backends if accepted.
- `_build_initial_backend` (method, [`lazygui/app.py:119`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L119)) `def _build_initial_backend(self)` - Instantiate the backend remembered in settings or auto-discovered.
- `_resolve_teamserver_credentials` (method, [`lazygui/app.py:150`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L150)) `def _resolve_teamserver_credentials(self)` - Return ``(username, password)`` from the best available source.
- `_build_backend_from_request` (method, [`lazygui/app.py:167`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L167)) `def _build_backend_from_request(self, request)` - Instantiate a backend based on the dialog return value.
- `_swap_backend` (method, [`lazygui/app.py:175`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L175)) `def _swap_backend(self, new_backend)` - Tear down the previous backend and rebuild the panels around the new one.
- `_start_backend` (method, [`lazygui/app.py:194`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L194)) `def _start_backend(self, backend)` - Connect signal handlers and call ``start()`` on the backend.
- `_configure_qt_attributes` (method, [`lazygui/app.py:213`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L213)) `def _configure_qt_attributes(self)` - Set high-DPI policy before instantiating QApplication.
- `_configure_qt_application_metadata` (method, [`lazygui/app.py:218`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L218)) `def _configure_qt_application_metadata(self)` - Populate organization/application metadata used by ``QSettings``.
- `_configure_logging` (method, [`lazygui/app.py:224`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py#L224)) `def _configure_logging(self)` - Install a basic log configuration directing INFO+ to stderr.
- `C2Credentials` (class, [`lazygui/config/c2_credentials.py:24`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py#L24)) `class C2Credentials` - Parsed credentials from the auto-generated file.
- `empty` (method, [`lazygui/config/c2_credentials.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py#L33)) `def empty(cls)` - Return a sentinel representing no credentials available.
- `load_c2_credentials_from_file` (function, [`lazygui/config/c2_credentials.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py#L38)) `def load_c2_credentials_from_file(file_path)` - Parse `[`.c2_credentials.txt`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/.c2_credentials.txt)` and return username + password.
- `load_c2_credentials` (function, [`lazygui/config/c2_credentials.py:71`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py#L71)) `def load_c2_credentials(project_root)` - Resolve and parse the credentials file relative to ``project_root``.
- `WindowConstants` (class, [`lazygui/config/constants.py:18`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L18)) `class WindowConstants` - Geometry defaults for top-level windows.
- `TimingConstants` (class, [`lazygui/config/constants.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L34)) `class TimingConstants` - Timer intervals expressed in milliseconds.
- `AnimationConstants` (class, [`lazygui/config/constants.py:53`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L53)) `class AnimationConstants` - Durations and geometry for UI entrance/exit animations (milliseconds, pixels).
- `NetworkConstants` (class, [`lazygui/config/constants.py:70`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L70)) `class NetworkConstants` - Defaults for HTTP and WebSocket clients.
- `PtyConstants` (class, [`lazygui/config/constants.py:116`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L116)) `class PtyConstants` - Tunables for the local PTY backend.
- `FontConstants` (class, [`lazygui/config/constants.py:129`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L129)) `class FontConstants` - Font family fallbacks (theme tokens decide colours and sizes).
- `KeybindingConstants` (class, [`lazygui/config/constants.py:154`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L154)) `class KeybindingConstants` - Application-wide keyboard shortcuts in Qt sequence notation.
- `IdentifierConstants` (class, [`lazygui/config/constants.py:172`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L172)) `class IdentifierConstants` - Stable string identifiers for object names and settings keys.
- `ThemeConstants` (class, [`lazygui/config/constants.py:191`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L191)) `class ThemeConstants` - Constants relevant to theme registration.
- `BackendConstants` (class, [`lazygui/config/constants.py:206`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L206)) `class BackendConstants` - Identifiers for the available backend implementations.
- `PanelConstants` (class, [`lazygui/config/constants.py:215`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py#L215)) `class PanelConstants` - Identifiers and labels for dockable panels.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 183
- Cross-boundary resolved imports (EXTRACTED): 7

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [layer strict] [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_animations.py) (testing) -> [`lazygui/widgets/status_badge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/status_badge.py) (presentation)
- [layer strict] [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_animations.py) (testing) -> [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/toast.py) (presentation)
- [layer strict] [`tests/test_lazygui_graph_widget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_graph_widget.py) (testing) -> [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/graph_view.py) (presentation)
- [layer strict] [`tests/test_lazygui_resilience.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_resilience.py) (testing) -> [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/graph_view.py) (presentation)
- [layer strict] [`tests/test_lazygui_resilience.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_resilience.py) (testing) -> [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/toast.py) (presentation)

## Open Questions

- What would break if the most connected file in lazygui/panels changed?
- Should lazygui/panels be split, given cohesion 0.97?

## Sources

- [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/__main__.py)
- [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py)
- [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/__init__.py)
- [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/c2_credentials.py)
- [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py)
- [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/paths.py)
- [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/settings.py)
- [`lazygui/panels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/__init__.py)
- [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/base.py)
- [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/campaign_panel.py)
- [`lazygui/panels/credentials_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/credentials_panel.py)
- [`lazygui/panels/cve_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/cve_panel.py)
- [`lazygui/panels/event_log_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/event_log_panel.py)
- [`lazygui/panels/graph_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/graph_panel.py)
- [`lazygui/panels/history_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/history_panel.py)
- [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/killchain_panel.py)
- [`lazygui/panels/listeners_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/listeners_panel.py)
- [`lazygui/panels/marketplace_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/marketplace_panel.py)
- [`lazygui/panels/sessions_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/sessions_panel.py)
- [`lazygui/panels/terminal_panel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/panels/terminal_panel.py)
- *... and 37 more*
