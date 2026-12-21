# lazygui/panels

*Community 12 | 61 files | cohesion 0.96*

## Definition

This community groups 61 file(s) rooted at `lazygui/panels` with dominant language py (cohesion 0.96). Central symbols: `AnimationConstants`, `AppConstants`, `AppPaths`, `AppSettings`, `Application`, `Backend`, `BackendConstants`, `BackendDescriptor`. Core file: [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/teamserver_backend.py) (73 symbols). Documented purpose: Entry point for ``python -m lazygui``.  Delegates to :class:`lazygui.app.Application` so command-line invocation and programmatic embedding share the same boots.

## Files

### `lazygui/panels` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/panels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/__init__.py) | py | utility | 0 | yes |
| [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/base.py) | py | utility | 4 | yes |
| [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/campaign_panel.py) | py | utility | 6 | yes |

### `lazygui/widgets` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/widgets/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/__init__.py) | py | presentation | 0 | yes |
| [`lazygui/widgets/beacon_command_modal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/beacon_command_modal.py) | py | presentation | 14 | yes |
| [`lazygui/widgets/command_palette_list.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/command_palette_list.py) | py | presentation | 10 | yes |

### `lazygui/services` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/services/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/__init__.py) | py | business_logic | 0 | yes |
| [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/backend.py) | py | business_logic | 34 | yes |

### `lazygui/theme/palettes` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/theme/palettes/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/palettes/__init__.py) | py | utility | 1 | yes |
| [`lazygui/theme/palettes/catppuccin_mocha.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/palettes/catppuccin_mocha.py) | py | utility | 0 | yes |

### `lazygui/config` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/__init__.py) | py | infrastructure | 0 | yes |
| [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py) | py | infrastructure | 4 | yes |

### `tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_animations.py) | py | testing | 12 | yes |
| [`tests/test_lazygui_backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_backend.py) | py | testing | 59 | yes |

### `lazygui/theme` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/theme/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/__init__.py) | py | utility | 0 | yes |
| [`lazygui/theme/animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/theme/animations.py) | py | utility | 6 | yes |

### `lazygui/windows` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/windows/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/__init__.py) | py | utility | 0 | yes |
| [`lazygui/windows/command_palette_window.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/windows/command_palette_window.py) | py | utility | 6 | yes |

### `lazygui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__main__.py) | py | utility | 1 | yes |
| [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py) | py | utility | 15 | yes |

*... and 41 more files in this community.*


## Key Symbols

- `main` (function, [`lazygui/__main__.py:14`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__main__.py#L14)) `def main()` - Bootstrap the GUI and run the Qt event loop.
- `Application` (class, [`lazygui/app.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L34)) `class Application` - Owns the QApplication instance and the lifetime of every subsystem.
- `__init__` (method, [`lazygui/app.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L37)) `def __init__(self, argv)` - Build constants/settings/theme/backend/main-window.
- `run` (method, [`lazygui/app.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L66)) `def run(self)` - Show the main window, start the backend, and run the event loop.
- `_discover_credentials` (method, [`lazygui/app.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L74)) `def _discover_credentials(self)` - Load the live C2 credentials from the project root.
- `_sync_credentials_to_settings` (method, [`lazygui/app.py:88`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L88)) `def _sync_credentials_to_settings(self, credentials)` - Persist auto-discovered credentials into settings.
- `show_connect_dialog` (method, [`lazygui/app.py:99`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L99)) `def show_connect_dialog(self)` - Open the connection dialog and swap backends if accepted.
- `_build_initial_backend` (method, [`lazygui/app.py:118`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L118)) `def _build_initial_backend(self)` - Instantiate the backend remembered in settings or auto-discovered.
- `_resolve_teamserver_url` (method, [`lazygui/app.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L149)) `def _resolve_teamserver_url(self)` - Return the saved C2 URL or the one `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)` configures.
- `_resolve_teamserver_credentials` (method, [`lazygui/app.py:161`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L161)) `def _resolve_teamserver_credentials(self)` - Return ``(username, password)`` from the best available source.
- `_build_backend_from_request` (method, [`lazygui/app.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L179)) `def _build_backend_from_request(self, request)` - Instantiate a backend based on the dialog return value.
- `_swap_backend` (method, [`lazygui/app.py:187`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L187)) `def _swap_backend(self, new_backend)` - Tear down the previous backend and rebuild the panels around the new one.
- `_start_backend` (method, [`lazygui/app.py:206`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L206)) `def _start_backend(self, backend)` - Connect signal handlers and call ``start()`` on the backend.
- `_configure_qt_attributes` (method, [`lazygui/app.py:225`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L225)) `def _configure_qt_attributes(self)` - Set high-DPI policy before instantiating QApplication.
- `_configure_qt_application_metadata` (method, [`lazygui/app.py:230`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L230)) `def _configure_qt_application_metadata(self)` - Populate organization/application metadata used by ``QSettings``.
- `_configure_logging` (method, [`lazygui/app.py:236`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py#L236)) `def _configure_logging(self)` - Install a basic log configuration directing INFO+ to stderr.
- `C2Credentials` (class, [`lazygui/config/c2_credentials.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py#L24)) `class C2Credentials` - Parsed credentials from the auto-generated file.
- `empty` (method, [`lazygui/config/c2_credentials.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py#L33)) `def empty(cls)` - Return a sentinel representing no credentials available.
- `load_c2_credentials_from_file` (function, [`lazygui/config/c2_credentials.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py#L38)) `def load_c2_credentials_from_file(file_path)` - Parse `[`.c2_credentials.txt`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/.c2_credentials.txt)` and return username + password.
- `load_c2_credentials` (function, [`lazygui/config/c2_credentials.py:71`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py#L71)) `def load_c2_credentials(project_root)` - Resolve and parse the credentials file relative to ``project_root``.
- `load_payload` (function, [`lazygui/config/c2_endpoint.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L35)) `def load_payload(project_root)` - Read `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)` from ``project_root``.
- `configured_host` (function, [`lazygui/config/c2_endpoint.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L51)) `def configured_host(payload)` - Return the C2 bind host: ``c2_bind_address``, then ``lhost``, then loopback.
- `configured_port` (function, [`lazygui/config/c2_endpoint.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L67)) `def configured_port(payload)` - Return ``c2_port`` coerced to int, falling back to the default.
- `configured_scheme` (function, [`lazygui/config/c2_endpoint.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L82)) `def configured_scheme(project_root)` - Return ``https`` when the local TLS pair exists, else ``http``.
- `payload_base_url` (function, [`lazygui/config/c2_endpoint.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L96)) `def payload_base_url(project_root)` - Build the C2 URL declared by `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)`.
- `_host_reachable` (function, [`lazygui/config/c2_endpoint.py:109`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L109)) `def _host_reachable(host, port)` - TCP-probe ``host:port`` with a short timeout.
- `resolve_base_url` (function, [`lazygui/config/c2_endpoint.py:126`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L126)) `def resolve_base_url(project_root, saved_url)` - Return the C2 URL the console should connect to.
- `resolve_credentials` (function, [`lazygui/config/c2_endpoint.py:156`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py#L156)) `def resolve_credentials(project_root, saved_username, saved_password)` - Return ``(username, password, source)`` for the teamserver login.
- `WindowConstants` (class, [`lazygui/config/constants.py:18`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py#L18)) `class WindowConstants` - Geometry defaults for top-level windows.
- `TimingConstants` (class, [`lazygui/config/constants.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py#L34)) `class TimingConstants` - Timer intervals expressed in milliseconds.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 195
- Cross-boundary resolved imports (EXTRACTED): 14

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [layer strict] [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_animations.py) (testing) -> [`lazygui/widgets/status_badge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/status_badge.py) (presentation)
- [layer strict] [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_animations.py) (testing) -> [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/toast.py) (presentation)
- [layer strict] [`tests/test_lazygui_c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_c2_endpoint.py) (testing) -> [`lazygui/config/c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py) (presentation)
- [layer strict] [`tests/test_lazygui_graph_widget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_graph_widget.py) (testing) -> [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/graph_view.py) (presentation)
- [layer strict] [`tests/test_lazygui_resilience.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_resilience.py) (testing) -> [`lazygui/widgets/graph_view.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/graph_view.py) (presentation)
- [layer strict] [`tests/test_lazygui_resilience.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazygui_resilience.py) (testing) -> [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/widgets/toast.py) (presentation)

## Open Questions

- What would break if the most connected file in lazygui/panels changed?
- Should lazygui/panels be split, given cohesion 0.96?

## Sources

- [`lazygui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/__main__.py)
- [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/app.py)
- [`lazygui/config/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/__init__.py)
- [`lazygui/config/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_credentials.py)
- [`lazygui/config/c2_endpoint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/c2_endpoint.py)
- [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/constants.py)
- [`lazygui/config/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/paths.py)
- [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/config/settings.py)
- [`lazygui/panels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/__init__.py)
- [`lazygui/panels/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/base.py)
- [`lazygui/panels/campaign_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/campaign_panel.py)
- [`lazygui/panels/credentials_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/credentials_panel.py)
- [`lazygui/panels/cve_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/cve_panel.py)
- [`lazygui/panels/event_log_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/event_log_panel.py)
- [`lazygui/panels/graph_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/graph_panel.py)
- [`lazygui/panels/history_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/history_panel.py)
- [`lazygui/panels/killchain_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/killchain_panel.py)
- [`lazygui/panels/listeners_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/listeners_panel.py)
- [`lazygui/panels/loops_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/loops_panel.py)
- [`lazygui/panels/marketplace_panel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/panels/marketplace_panel.py)
- *... and 41 more*
