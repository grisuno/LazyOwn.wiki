# Subsystem: core (page 2 of 2)
Previous: [KB_core.md](Agent-KB_core)

## core/payload_schema.py
- Doc: Declarative schema and validation for `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/payload.json)`.
- Layer: utility
- Language: py
- Symbols:
  - `FieldKind` (class, line 96) `class FieldKind(StrEnum)`
  - `Severity` (class, line 115) `class Severity(StrEnum)`
  - `FieldSpec` (class, line 124) `class FieldSpec`
  - `ValidationIssue` (class, line 166) `class ValidationIssue`
  - `_validate_string` (function, line 189) `def _validate_string(value)`
  - `_validate_int` (function, line 195) `def _validate_int(value)`
  - `_validate_port` (function, line 209) `def _validate_port(value)`
  - `_validate_bool` (function, line 219) `def _validate_bool(value)`
  - `_validate_ip` (function, line 236) `def _validate_ip(value)`
  - `_validate_hostname` (function, line 244) `def _validate_hostname(value)`
  - `_validate_url` (function, line 256) `def _validate_url(value)`
  - `_validate_path` (function, line 264) `def _validate_path(value)`
  - `_validate_interface` (function, line 270) `def _validate_interface(value)`
  - `_value_preview` (function, line 278) `def _value_preview(value, limit)`
  - `_validate_hex` (function, line 283) `def _validate_hex(value)`
  - `_validate_os_id` (function, line 291) `def _validate_os_id(value)`
  - `_validate_json_blob` (function, line 297) `def _validate_json_blob(value)`
  - `_validate_list` (function, line 309) `def _validate_list(value)`
  - `_coerce_list` (function, line 334) `def _coerce_list(raw)`
  - `_validate_opaque` (function, line 348) `def _validate_opaque(_value)`
  - `_validate_fraction` (function, line 352) `def _validate_fraction(value)`
  - `_validate_c2_tls_verify` (function, line 371) `def _validate_c2_tls_verify(value)`
  - `_coerce_int` (function, line 411) `def _coerce_int(raw)`
  - `_coerce_bool` (function, line 426) `def _coerce_bool(raw)`
  - `_spec` (function, line 446) `def _spec(name, kind, default, description)`
  - `register_specs` (function, line 2795) `def register_specs(specs)`
  - `unregister_specs` (function, line 2818) `def unregister_specs(keys)`
  - `field_for` (function, line 2836) `def field_for(key)`
  - `coerce_value` (function, line 2841) `def coerce_value(key, raw)`
  - `validate_value` (function, line 2864) `def validate_value(key, value)`
  - `validate_payload` (function, line 2938) `def validate_payload(payload)`
  - `format_issue` (function, line 2973) `def format_issue(issue)`
  - `default_payload` (function, line 2991) `def default_payload()`
  - `categories` (function, line 2999) `def categories()`
  - `_load_operator_specs` (function, line 3011) `def _load_operator_specs()`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/enum.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py)
- Imported by: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/assign.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/params_ops.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/session_ops.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/wizard.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/addon_creator.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_factory.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/scripts/devtools/core_smoke.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/facade.py), [`skills/mcp_tools/set_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/set_config.py), [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_api_key_resolution.py), [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_audit_remediation.py), [`tests/test_auto_pwn_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_pwn_config.py), [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_config.py), [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core_defaults.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_infra_disposable.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_param_registry.py), [`tests/test_payload_native.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_payload_native.py), [`tests/test_payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_payload_schema.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_placeholder_coverage.py), [`tests/test_shell_params_seeding.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_params_seeding.py)

## core/process.py
- Doc: Process and subprocess utilities for the LazyOwn framework.
- Layer: business_logic
- Language: py
- Symbols:
  - `check_go_tool_installed` (function, line 34) `def check_go_tool_installed(tool_name)`
  - `is_binary_present` (function, line 54) `def is_binary_present(binary_name)`
  - `handle_multiple_rhosts` (function, line 68) `def handle_multiple_rhosts(func)`
  - `check_sudo` (function, line 97) `def check_sudo()`
  - `is_package_installed` (function, line 108) `def is_package_installed(package_name)`
  - `_print_run_command_status` (function, line 124) `def _print_run_command_status(command, elapsed, exit_code)`
  - `run_command` (function, line 148) `def run_command(command, timeout)`
  - `register_command_observer` (function, line 230) `def register_command_observer(observer)`
  - `_notify_command_observers` (function, line 256) `def _notify_command_observers(command, exit_code)`
  - `ensure_tmux_session` (function, line 272) `def ensure_tmux_session(session_name)`
  - `activate_server` (function, line 290) `def activate_server(httpd, url, lhost)`
  - `wrapper` (function, line 82) `def wrapper(self)`
  - `_drain_stderr` (function, line 193) `def _drain_stderr()`
  - `_unsubscribe` (function, line 246) `def _unsubscribe()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_exec.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/validators.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/lazyops.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/misc.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mobile_macos.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_purple.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`modules/lazy_verify.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_verify.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/facade.py), [`static/js/particles.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/particles.js), [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/vis-network.min.js), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/profiles.py
- Doc: Runtime profiles: ``light`` vs ``full`` installations.
- Layer: utility
- Language: py
- Symbols:
  - `active_profile` (function, line 40) `def active_profile()`
  - `is_light` (function, line 59) `def is_light()`
  - `specs_for_profile` (function, line 64) `def specs_for_profile(specs)`
- Imported by: [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/doctor.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/wizard.py), [`tests/test_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_profiles.py)

## core/prompt.py
- Doc: Prompt builder for LazyOwn CLI and C2 dashboard banner.
- Layer: utility
- Language: py
- Symbols:
  - `_load_prompt_payload` (function, line 17) `def _load_prompt_payload()`
  - `get_git_info` (function, line 35) `def get_git_info()`
  - `get_venv_info` (function, line 60) `def get_venv_info()`
  - `get_kernel` (function, line 68) `def get_kernel()`
  - `get_terminal_size` (function, line 78) `def get_terminal_size()`
  - `get_local_ips` (function, line 87) `def get_local_ips()`
  - `copy2clip` (function, line 109) `def copy2clip(text)`
  - `getprompt` (function, line 127) `def getprompt()`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py)
- Imported by: [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_cli.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`scripts/key.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/scripts/key.py), [`static/hexabot/hexabot-spinner.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js), [`static/js/quill-2.0.3.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/quill-2.0.3.js)

## core/protocols.py
- Doc: Stable structural interfaces (PEP 544 ``Protocol``) for high-level orchestration.
- Layer: utility
- Language: py
- Symbols:
  - `Selector` (class, line 18) `class Selector(Protocol)`
  - `LLMBackend` (class, line 38) `class LLMBackend(Protocol)`
  - `MemoryStore` (class, line 52) `class MemoryStore(Protocol)`
  - `BridgeCatalog` (class, line 63) `class BridgeCatalog(Protocol)`
  - `OutcomeEvaluator` (class, line 71) `class OutcomeEvaluator(Protocol)`
  - `C2Message` (class, line 85) `class C2Message`
  - `C2Channel` (class, line 100) `class C2Channel(Protocol)`
  - `suggest` (method, line 28) `def suggest(self, target, phase, context)`
  - `complete` (method, line 41) `def complete(self, system, user, max_tokens, temperature)`
  - `put` (method, line 55) `def put(self, key, value)`
  - `get` (method, line 57) `def get(self, key, default)`
  - `search` (method, line 59) `def search(self, query, k)`
  - `filter` (method, line 66) `def filter(self, phase, os_id)`
  - `evaluate` (method, line 74) `def evaluate(self, command, output, target, phase)`
  - `send` (method, line 110) `def send(self, text)`
  - `poll` (method, line 113) `def poll(self)`
- Imported by: [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/base.py), [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/discord.py), [`modules/c2_channels/slack.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/slack.py), [`modules/c2_channels/telegram.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/telegram.py), [`tests/_c2_channel_fakes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/_c2_channel_fakes.py), [`tests/test_c2_channels.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_channels.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core.py)

## core/safe_console.py
- Doc: Terminal-safe Rich console factory.
- Layer: utility
- Language: py
- Symbols:
  - `supports_unicode` (function, line 33) `def supports_unicode()`
  - `get_console` (function, line 42) `def get_console()`
  - `panel_box` (function, line 52) `def panel_box()`
  - `milestone_glyph` (function, line 57) `def milestone_glyph(state)`
  - `progress_bar` (function, line 67) `def progress_bar(ratio, width)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py)
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/autosuggest.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/ops_commands.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/tips_engine.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_progress.py), [`tests/test_safe_console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safe_console.py)

## core/safe_exec.py
- Doc: Centralized safe command execution for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `_new_session_enabled` (function, line 37) `def _new_session_enabled()`
  - `CommandInjectionError` (class, line 67) `class CommandInjectionError(PermissionError)`
  - `UrlValidationError` (class, line 71) `class UrlValidationError(PermissionError)`
  - `needs_shell` (function, line 75) `def needs_shell(command)`
  - `safe_system` (function, line 92) `def safe_system(command)`
  - `_kill_process_tree` (function, line 129) `def _kill_process_tree(process, group)`
  - `_drain_pipe` (function, line 162) `def _drain_pipe(stream, deadline)`
  - `_communicate_group_managed` (function, line 202) `def _communicate_group_managed(process, timeout, input_data, group)`
  - `safe_run_argv` (function, line 242) `def safe_run_argv(argv)`
  - `resolve_shell_policy` (function, line 308) `def resolve_shell_policy(command)`
  - `safe_run_shell` (function, line 346) `def safe_run_shell(command)`
  - `safe_clear_screen` (function, line 404) `def safe_clear_screen()`
  - `validate_url` (function, line 419) `def validate_url(url)`
  - `safe_git_clone` (function, line 446) `def safe_git_clone(repo_url, target_dir)`
  - `safe_ip_show` (function, line 480) `def safe_ip_show(interface)`
  - `safe_find_tool` (function, line 517) `def safe_find_tool(name)`
  - `safe_file_read` (function, line 533) `def safe_file_read(path)`
- Imported by: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/banner_config.py), [`cli/commands/edr.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/edr.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pwn.py), [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/shellsys.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_subprocess.py), [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/api_v1.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/executor.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/session_manager.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_resolver.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_runner.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/command_executor.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/conditional_hooks.py), [`modules/dns_beacon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dns_beacon.py), [`modules/doh_beacon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/doh_beacon.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/execution.py), [`modules/exploit_engine/pivot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/pivot.py), [`modules/exploit_engine/privesc.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_engine/privesc.py), [`modules/lazy_osinfer.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_osinfer.py), [`modules/lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyshortener.py), [`modules/metasploitable_migrations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/metasploitable_migrations.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/payload_native.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/php2shell_rce.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_engine.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ttpscope_bridge.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/winbox_gym.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_atomic_exploit_bridge.py), [`tests/test_executor_kernel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_executor_kernel.py), [`tests/test_group_kill.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_group_kill.py), [`tests/test_safe_shell_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safe_shell_policy.py), [`tests/test_security_hardening_v4.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_hardening_v4.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_semantics.py)

## core/safe_import.py
- Doc: Fail-closed import of attacker-supplied campaign packages.
- Layer: utility
- Language: py
- Symbols:
  - `is_safe_identifier` (function, line 20) `def is_safe_identifier(name)`
  - `filter_columns` (function, line 32) `def filter_columns(src_columns, dest_columns)`
  - `safe_extract_zip` (function, line 51) `def safe_extract_zip(archive, dest)`
  - `safe_copy_tree` (function, line 93) `def safe_copy_tree(src, dest)`
- Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/campaign.py), [`tests/test_campaign_import_safety.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_campaign_import_safety.py)

## core/safe_subprocess.py
- Doc: Safe subprocess runner for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `ShellNotAllowedError` (class, line 40) `class ShellNotAllowedError(PermissionError)`
  - `SafeRunResult` (class, line 45) `class SafeRunResult`
  - `SafeRunner` (class, line 61) `class SafeRunner`
  - `__init__` (method, line 77) `def __init__(self, audit_log_path)`
  - `run` (method, line 86) `def run(self, argv)`
  - `run_shell` (method, line 118) `def run_shell(self, command)`
  - `_audit` (method, line 189) `def _audit(self, record)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/safe_exec.py)
- Imported by: [`tests/test_safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safe_subprocess.py), [`tests/test_safe_subprocess_behavior.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_safe_subprocess_behavior.py), [`tests/test_security_hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_security_hardening.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/scheduler.py
- Doc: Centralized task scheduler for the LazyOwn framework.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_TaskInfo` (class, line 41) `class _TaskInfo`
  - `TaskScheduler` (class, line 50) `class TaskScheduler`
  - `get_scheduler` (function, line 285) `def get_scheduler()`
  - `__init__` (method, line 61) `def __init__(self)`
  - `instance` (method, line 73) `def instance(cls)`
  - `start` (method, line 81) `def start(self)`
  - `stop` (method, line 100) `def stop(self)`
  - `schedule_task` (method, line 123) `def schedule_task(self, name, interval_seconds, func)`
  - `schedule_once` (method, line 157) `def schedule_once(self, name, delay_seconds, func)`
  - `cancel_task` (method, line 192) `def cancel_task(self, name)`
  - `list_tasks` (method, line 205) `def list_tasks(self)`
  - `_cancel_internal` (method, line 224) `def _cancel_internal(self, name)`
  - `_schedule_recurring_stdlib` (method, line 238) `def _schedule_recurring_stdlib(self, info)`
  - `_run_once_wrapper` (method, line 254) `def _run_once_wrapper(self, name, func)`
  - `_run_stdlib_loop` (method, line 268) `def _run_stdlib_loop(self)`
  - `_wrapper` (function, line 241) `def _wrapper()`
  - `_wrapper` (function, line 257) `def _wrapper()`
- Depends on: [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/browser_sync_extension/background.js)

## core/secrets.py
- Doc: Secret storage, sealing and credential environment handling.
- Layer: utility
- Language: py
- Symbols:
  - `require_encryption_key` (function, line 25) `def require_encryption_key(env_key, secret_file)`
  - `build_sshpass_command` (function, line 53) `def build_sshpass_command(password, ssh_args)`
  - `set_sshpass_env` (function, line 82) `def set_sshpass_env(password)`
  - `store_secret_owner_only` (function, line 101) `def store_secret_owner_only(path, text)`
  - `_seal_key` (function, line 136) `def _seal_key(sessions_dir)`
  - `seal_secret` (function, line 150) `def seal_secret(plaintext)`
  - `unseal_secret` (function, line 185) `def unseal_secret(stored)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/errors.py)
- Imported by: [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/auto_crypto.py), [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/bof_registry.py), [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/c2_session.py), [`cli/commands/persist.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/persist.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/phishing_wizard.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/wizard.py), [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/api_authz.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/paths.py), [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/session_secrets.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/addons.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/blueprints/phishing.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/phishing/campaigns.py), [`lazyc2/security/csrf.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/csrf.py), [`lazyc2/security/csrf_flow.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/csrf_flow.py), [`lazyc2/security/services.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/services.py), [`lazyc2/security/token_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/security/token_gate.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit/session_manager.py), [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_pivot.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bof_delivery.py), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/browser_sync.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_agent.py), [`modules/chain_approval.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_approval.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/cli_auth.py), [`modules/dga.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dga.py), [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/evasion_engine.py), [`modules/gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gym_registry.py), [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/honeytokens.py), [`modules/lab_runtime.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lab_runtime.py), [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_oob.py), [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_rbac.py), [`modules/lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_sentinel.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/boundary.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/php2shell_rce.py), [`modules/webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/webshell_session.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/aci_planner.py), [`skills/lazyown_campaign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_campaign.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py), [`tests/test_aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_aci_planner.py), [`tests/test_auto_crypto_fallback.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_auto_crypto_fallback.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_hardening_round.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/security.py
- Doc: Security helpers for LazyOwn — anti-debug, certificate generation.
- Layer: utility
- Language: py
- Symbols:
  - `anti_debug` (function, line 18) `def anti_debug()`
  - `generate_certificates` (function, line 58) `def generate_certificates(output_dir)`
- Depends on: [`core/masquerade_profiles.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/masquerade_profiles.py)

## core/session_secrets.py
- Doc: Session-scoped secret rotation.
- Layer: utility
- Language: py
- Symbols:
  - `rotate_session_secrets` (function, line 38) `def rotate_session_secrets(config_obj, sessions_dir)`
  - `_rekey_sealed_credentials` (function, line 74) `def _rekey_sealed_credentials(payload, old_key, new_key)`
  - `ensure_session_secrets` (function, line 114) `def ensure_session_secrets(config_obj, rotate, sessions_dir)`
  - `_valid_session_token` (function, line 148) `def _valid_session_token(value, hex_len)`
  - `_mirror` (function, line 157) `def _mirror(config_obj, aes_hex, rat_key, session_magic)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/credential_vault.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/crypto.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/secrets.py)
- Imported by: [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/shellsys.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_agent.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`tests/test_session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_session_secrets.py)

## core/terminal_guard.py
- Doc: Terminal state guard for interactive automation.
- Layer: utility
- Language: py
- Symbols:
  - `_tty_fd` (function, line 33) `def _tty_fd()`
  - `emit_restore_sequences` (function, line 44) `def emit_restore_sequences()`
  - `apply_stty_sane` (function, line 65) `def apply_stty_sane()`
  - `TerminalGuard` (class, line 76) `class TerminalGuard`
  - `__init__` (method, line 88) `def __init__(self)`
  - `__enter__` (method, line 94) `def __enter__(self)`
  - `__exit__` (method, line 107) `def __exit__(self)`
  - `restore` (method, line 111) `def restore(self)`
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_runner.py)

## core/text.py
- Doc: Text hardening: HTML escaping, emoji detection and secret redaction.
- Layer: utility
- Language: py
- Symbols:
  - `escape_html_content` (function, line 58) `def escape_html_content(value)`
  - `escape_powershell_single_quoted` (function, line 70) `def escape_powershell_single_quoted(value)`
  - `_is_emoji_codepoint` (function, line 82) `def _is_emoji_codepoint(code)`
  - `contains_emoji` (function, line 90) `def contains_emoji(text)`
  - `iter_emoji_spans` (function, line 105) `def iter_emoji_spans(text)`
  - `redact_text` (function, line 121) `def redact_text(text)`
  - `redact_secrets` (function, line 143) `def redact_secrets(text)`
  - `redact_command_line` (function, line 164) `def redact_command_line(text)`
  - `_mask` (function, line 132) `def _mask(match)`
- Imported by: [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/phishing_wizard.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/dashboard_tui.py), [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/doctor.py), [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/exploration_view.py), [`cli/lazy_monitor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_monitor.py), [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/lazy_orchestrator.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/ops_commands.py), [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/orchestrator_assets_tabs.py), [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/protips.py), [`cli/purple_tui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/purple_tui.py), [`cli/session_brief.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/session_brief.py), [`cli/splash.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/splash.py), [`cli/style.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/style.py), [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/surface_tui.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/toast_bus.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/wizard.py), [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/contrib/legacy/lazyhoneypot.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_intel.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_progress.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_bus.py), [`modules/phishing_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/phishing_orchestrator.py), [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/poc_tui/app.py), [`static/js/bootstrap-4.5.2.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/bootstrap-4.5.2.min.js), [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/html2pdf.bundle.min.js), [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/jquery-3.5.1.slim.min.js), [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/js/select2-4.1.0.min.js), [`tests/test_tui_themes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_tui_themes.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## core/text_utils.py
- Doc: Shared text helpers for terminal surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `truncate_text` (function, line 10) `def truncate_text(value, max_len, marker)`
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/autosuggest.py), [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_overlay.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette_command.py), [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette_overlay.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/toast_bus.py)

## core/tls.py
- Doc: TLS context policies for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `tls_secure_context` (function, line 24) `def tls_secure_context(extra_ca)`
  - `tls_lab_unverified_allowed` (function, line 46) `def tls_lab_unverified_allowed(host)`
  - `tls_lab_fallback_context` (function, line 73) `def tls_lab_fallback_context()`
- Imported by: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/hardening.py)

## core/validators.py
- Doc: Input validators for runtime configuration values.
- Layer: utility
- Language: py
- Symbols:
  - `check_rhost` (function, line 26) `def check_rhost(rhost)`
  - `check_lhost` (function, line 40) `def check_lhost(lhost)`
  - `check_lport` (function, line 54) `def check_lport(lport)`
  - `check_port` (function, line 64) `def check_port(port, name)`
  - `require_rhost` (function, line 77) `def require_rhost(params)`
  - `require_lhost` (function, line 94) `def require_lhost(params)`
  - `require_lport` (function, line 107) `def require_lport(params)`
  - `require_rport` (function, line 120) `def require_rport(params)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/host_policy.py)
- Imported by: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py), [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/enum.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/mobile_macos.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/pwn.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/__init__.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/process.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_builder.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_core.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_host_policy.py), [`tests/test_input_fuzz.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_input_fuzz.py), [`tests/test_require_guards.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_require_guards.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

