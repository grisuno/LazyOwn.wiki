# Subsystem: security

## lazyc2/security/__init__.py
- Layer: utility
- Language: py
- Imported by: [`tests/test_c2_operations_blueprints.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_operations_blueprints.py), [`tests/test_c2_short_urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_short_urls.py), [`tests/test_security_lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_lazyc2.py)

## lazyc2/security/auth.py
- Doc: Authentication primitives for the C2 operator surface.
- Layer: presentation
- Language: py
- Symbols:
  - `set_boot_credentials` (function, line 27) `def set_boot_credentials(username, password)`
  - `boot_credentials` (function, line 39) `def boot_credentials()`
  - `_rbac` (function, line 44) `def _rbac()`
  - `_matches_boot` (function, line 58) `def _matches_boot(username, password)`
  - `check_auth` (function, line 63) `def check_auth(username, password)`
  - `authenticate` (function, line 89) `def authenticate()`
  - `session_token_authenticated` (function, line 98) `def session_token_authenticated()`
  - `requires_auth_or_session` (function, line 113) `def requires_auth_or_session(f)`
  - `requires_auth` (function, line 135) `def requires_auth(f)`
  - `decorated` (function, line 122) `def decorated()`
  - `decorated` (function, line 139) `def decorated()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/beacon_creator.py), [`lazyc2/blueprints/beacons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/beacons.py), [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py), [`lazyc2/blueprints/graphs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/graphs.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py), [`lazyc2/blueprints/tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/tools.py), [`lazyc2/listeners/blueprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/listeners/blueprint.py), [`tests/test_security_codeql_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_codeql_batch.py)

## lazyc2/security/cli_credentials.py
- Doc: CLI boot credentials: owner-only credential file and RBAC registration.
- Layer: utility
- Language: py
- Symbols:
  - `write_credentials_file` (function, line 23) `def write_credentials_file(username, password, path)`
  - `resolve_boot_credentials` (function, line 40) `def resolve_boot_credentials(user, password, rotate_on_boot, generator, is_insecure)`
  - `register_cli_user` (function, line 73) `def register_cli_user(store, username, password, hash_password, create_role)`
  - `prune_generated_cli_users` (function, line 113) `def prune_generated_cli_users(store, keep_username)`
- Depends on: [`modules/c2_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_credentials.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_c2_credential_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_credential_bootstrap.py)

## lazyc2/security/command_allowlist.py
- Doc: Command allowlist policy for the LazyOwn C2 ``/api/run`` endpoint.
- Layer: utility
- Language: py
- Symbols:
  - `CommandRejectionReason` (class, line 36) `class CommandRejectionReason(StrEnum)`
  - `CommandDecision` (class, line 48) `class CommandDecision`
  - `CommandAllowlist` (class, line 70) `class CommandAllowlist`
  - `to_dict` (method, line 61) `def to_dict(self)`
  - `__init__` (method, line 82) `def __init__(self, allowed, audit_log_path)`
  - `allowed` (method, line 94) `def allowed(self)`
  - `check` (method, line 98) `def check(self, command)`
  - `_audit` (method, line 126) `def _audit(self, decision, command)`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/enum.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_allowlist.py), [`tests/test_command_allowlist_behavior.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_command_allowlist_behavior.py)

## lazyc2/security/constants.py
- Doc: Security constants and validation patterns for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`lazyc2/security/html_sanitizer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/html_sanitizer.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/services.py), [`lazyc2/security/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/validators.py), [`tests/test_c2_boot_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_boot_parity.py)

## lazyc2/security/cors.py
- Doc: CORS origin allowlist policy for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `CorsConfigError` (class, line 50) `class CorsConfigError(ValueError)`
  - `CorsPolicy` (class, line 54) `class CorsPolicy`
  - `_local_interface_addresses` (function, line 210) `def _local_interface_addresses()`
  - `_origin_matches` (function, line 240) `def _origin_matches(allowed, candidate)`
  - `_effective_port` (function, line 265) `def _effective_port(parts)`
  - `_scheme_of` (function, line 282) `def _scheme_of(origin)`
  - `_host_of` (function, line 289) `def _host_of(origin)`
  - `__init__` (method, line 74) `def __init__(self, env, lhost, allowed_origins, c2_port, extra_socketio_ports)`
  - `env` (method, line 89) `def env(self)`
  - `resolve_origins` (method, line 93) `def resolve_origins(self)`
  - `origins_for_socketio` (method, line 114) `def origins_for_socketio(self)`
  - `is_allowed` (method, line 140) `def is_allowed(self, origin)`
  - `_socketio_ports` (method, line 161) `def _socketio_ports(self)`
  - `_collect_candidates` (method, line 170) `def _collect_candidates(self)`
  - `_clean` (method, line 179) `def _clean(candidates)`
  - `_dev_fallback_origins` (method, line 189) `def _dev_fallback_origins(self)`
  - `_dev_fallback` (method, line 206) `def _dev_fallback(self)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_c2_boot_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_boot_parity.py), [`tests/test_cors_behavior.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cors_behavior.py), [`tests/test_cors_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cors_policy.py), [`tests/test_cors_socketio_regression.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_cors_socketio_regression.py)

## lazyc2/security/csrf.py
- Doc: CSRF protection policy for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `CSRFPolicy` (class, line 48) `class CSRFPolicy`
  - `__init__` (method, line 69) `def __init__(self, header, form_field, cookie_name, exempt_paths, secret)`
  - `header` (method, line 85) `def header(self)`
  - `cookie_name` (method, line 90) `def cookie_name(self)`
  - `issue` (method, line 94) `def issue(self, session_id)`
  - `rotate` (method, line 111) `def rotate(self, session_id)`
  - `forget` (method, line 126) `def forget(self, session_id)`
  - `validate` (method, line 130) `def validate(self, session_id, candidate)`
  - `is_exempt` (method, line 147) `def is_exempt(self, path)`
  - `extract_token` (method, line 163) `def extract_token(self, request)`
  - `check_request` (method, line 182) `def check_request(self, session_id, request)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/addons.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf_flow.py), [`tests/test_csrf_behavior.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_behavior.py), [`tests/test_csrf_cookie_flags.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_cookie_flags.py), [`tests/test_csrf_flow_e2e.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_flow_e2e.py), [`tests/test_csrf_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_policy.py)

## lazyc2/security/csrf_flow.py
- Doc: End-to-end CSRF token flow for the LazyOwn C2 web layer.
- Layer: presentation
- Language: py
- Symbols:
  - `ensure_session_key` (function, line 43) `def ensure_session_key(session)`
  - `request_session_id` (function, line 59) `def request_session_id(policy, request, session)`
  - `make_csrf_protect` (function, line 82) `def make_csrf_protect(policy, enabled_fn, basic_authenticated_fn)`
  - `csrf_guard` (function, line 117) `def csrf_guard(view)`
  - `register_csrf_flow` (function, line 145) `def register_csrf_flow(app, policy, enabled_fn, secure_fn)`
  - `token_cookie_name` (function, line 221) `def token_cookie_name()`
  - `csrf_protect` (function, line 100) `def csrf_protect(view)`
  - `wrapper` (function, line 132) `def wrapper()`
  - `_cookie_secure` (function, line 166) `def _cookie_secure()`
  - `_prepare_csrf_token` (function, line 176) `def _prepare_csrf_token()`
  - `_attach_csrf_cookies` (function, line 190) `def _attach_csrf_cookies(response)`
  - `_inject_csrf_token` (function, line 217) `def _inject_csrf_token()`
  - `wrapper` (function, line 102) `def wrapper()`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/csrf.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`lazyc2/blueprints/beacon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/beacon_creator.py), [`lazyc2/blueprints/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/configurator.py), [`lazyc2/blueprints/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/emulation.py), [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/gym.py), [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/lazybox.py), [`lazyc2/blueprints/loop_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_api.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazyc2/blueprints/promptpacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/promptpacks.py), [`lazyc2/blueprints/tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/tools.py), [`tests/test_csrf_cookie_flags.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_cookie_flags.py), [`tests/test_csrf_flow_e2e.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_csrf_flow_e2e.py)

## lazyc2/security/health.py
- Doc: Health report assembly for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `gather_health` (function, line 20) `def gather_health(probes, on_error)`
  - `build_health_report` (function, line 46) `def build_health_report(checks, detailed, daemon_status)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_health_report.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_health_report.py)

## lazyc2/security/html_sanitizer.py
- Doc: HTML sanitizer backed by ``bleach`` for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `_strip_dangerous_blocks` (function, line 51) `def _strip_dangerous_blocks(raw_html)`
  - `_dangerous_tag_at` (function, line 100) `def _dangerous_tag_at(lowered, index)`
  - `sanitize_html` (function, line 114) `def sanitize_html(raw_html, allowed_tags, allowed_attributes)`
- Depends on: [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/constants.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_html_sanitizer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_html_sanitizer.py)

## lazyc2/security/https_redirect.py
- Doc: HTTPS redirect policy for the LazyOwn C2 web layer.
- Layer: presentation
- Language: py
- Symbols:
  - `RedirectResponse` (class, line 29) `class RedirectResponse`
  - `HTTPSRedirect` (class, line 41) `class HTTPSRedirect`
  - `__init__` (method, line 51) `def __init__(self, env, enabled)`
  - `enabled` (method, line 56) `def enabled(self)`
  - `evaluate` (method, line 60) `def evaluate(self, request)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_https_redirect.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_https_redirect.py)

## lazyc2/security/services.py
- Doc: Security services for the LazyOwn C2 web layer.
- Layer: business_logic
- Language: py
- Symbols:
  - `SecretKeyManager` (class, line 19) `class SecretKeyManager`
  - `SafeFileService` (class, line 56) `class SafeFileService`
  - `AESKeyManager` (class, line 157) `class AESKeyManager`
  - `UploadSizeValidator` (class, line 188) `class UploadSizeValidator`
  - `__init__` (method, line 30) `def __init__(self, sessions_dir)`
  - `get_or_create` (method, line 33) `def get_or_create(self)`
  - `__init__` (method, line 63) `def __init__(self, base_dir)`
  - `_resolve_safe` (method, line 68) `def _resolve_safe(self, relative_path)`
  - `read_bytes` (method, line 91) `def read_bytes(self, relative_path)`
  - `read_text` (method, line 107) `def read_text(self, relative_path, encoding)`
  - `write_bytes` (method, line 124) `def write_bytes(self, relative_path, data)`
  - `exists` (method, line 141) `def exists(self, relative_path)`
  - `__init__` (method, line 163) `def __init__(self, key_file)`
  - `get_or_generate` (method, line 166) `def get_or_generate(self)`
  - `__init__` (method, line 194) `def __init__(self, max_size_bytes)`
  - `validate` (method, line 197) `def validate(self, content_length)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/constants.py), [`lazyc2/security/validators.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/validators.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/app_factory.py), [`tests/test_security_lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_lazyc2.py)

## lazyc2/security/token_gate.py
- Doc: Session-token gate: bearer tokens issued by the C2 backend.
- Layer: presentation
- Language: py
- Symbols:
  - `_token_bytes` (function, line 44) `def _token_bytes(length)`
  - `_IssuedToken` (class, line 57) `class _IssuedToken`
  - `SessionTokenGate` (class, line 70) `class SessionTokenGate`
  - `_is_sse_request` (function, line 263) `def _is_sse_request()`
  - `extract_token` (function, line 273) `def extract_token()`
  - `install_token_gate` (function, line 307) `def install_token_gate(app, gate, is_exempt)`
  - `enabled` (method, line 92) `def enabled(self)`
  - `expired` (method, line 101) `def expired(self)`
  - `check` (method, line 111) `def check(self, presented)`
  - `_check_operator_token` (method, line 133) `def _check_operator_token(self, presented)`
  - `issue_for_operator` (method, line 148) `def issue_for_operator(self, operator)`
  - `revoke_operator` (method, line 167) `def revoke_operator(self, operator)`
  - `issue_ticket` (method, line 178) `def issue_ticket(self)`
  - `_consume_ticket` (method, line 192) `def _consume_ticket(self, presented)`
  - `rotate` (method, line 213) `def rotate(self)`
  - `expires_at_epoch` (method, line 228) `def expires_at_epoch(self)`
  - `issue_session_cookie_kwargs` (method, line 238) `def issue_session_cookie_kwargs(self, secure)`
  - `_enforce_session_token` (function, line 330) `def _enforce_session_token()`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/auth.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_hardening_round.py), [`tests/test_token_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_token_gate.py)

## lazyc2/security/trusted_proxy.py
- Doc: Trusted proxy resolver for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `TrustedProxyResolver` (class, line 30) `class TrustedProxyResolver`
  - `__init__` (method, line 42) `def __init__(self, trusted_count, operator_allowlist)`
  - `trusted_count` (method, line 53) `def trusted_count(self)`
  - `client_ip` (method, line 57) `def client_ip(self, remote_addr, x_forwarded_for)`
  - `is_operator` (method, line 80) `def is_operator(self, ip)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`tests/test_trusted_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_trusted_proxy.py)

## lazyc2/security/validators.py
- Doc: Input validators for the LazyOwn C2 web layer.
- Layer: utility
- Language: py
- Symbols:
  - `validate_route_path` (function, line 25) `def validate_route_path(route_path)`
  - `validate_template_name` (function, line 47) `def validate_template_name(template_name)`
  - `validate_yaml_filename` (function, line 69) `def validate_yaml_filename(filename)`
  - `validate_request_data` (function, line 87) `def validate_request_data(data)`
  - `validate_aes_key` (function, line 103) `def validate_aes_key(key)`
  - `validate_password_length` (function, line 119) `def validate_password_length(password)`
  - `validate_upload_size` (function, line 135) `def validate_upload_size(content_length)`
  - `validate_file_path_within_base` (function, line 151) `def validate_file_path_within_base(file_path, base_dir)`
  - `resolve_contained_file_path` (function, line 176) `def resolve_contained_file_path(raw_url, base_dir)`
- Depends on: [`lazyc2/security/constants.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/constants.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/bots.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/bots.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/services.py), [`tests/test_security_lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_lazyc2.py), [`tests/test_short_url_file_containment.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_short_url_file_containment.py)
