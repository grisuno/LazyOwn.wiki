# Subsystem: core (page 2 of 2)
Previous: [KB_core.md](Agent-KB_core)

## core/payload_schema.py
- Doc: Declarative schema and validation for `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/payload.json)`.
- Layer: utility
- Language: py
- Symbols:
  - `FieldKind` (class, line 79) `class FieldKind(StrEnum)`
  - `Severity` (class, line 98) `class Severity(StrEnum)`
  - `FieldSpec` (class, line 107) `class FieldSpec`
  - `ValidationIssue` (class, line 149) `class ValidationIssue`
  - `_validate_string` (function, line 172) `def _validate_string(value)`
  - `_validate_int` (function, line 178) `def _validate_int(value)`
  - `_validate_port` (function, line 192) `def _validate_port(value)`
  - `_validate_bool` (function, line 202) `def _validate_bool(value)`
  - `_validate_ip` (function, line 219) `def _validate_ip(value)`
  - `_validate_hostname` (function, line 227) `def _validate_hostname(value)`
  - `_validate_url` (function, line 239) `def _validate_url(value)`
  - `_validate_path` (function, line 247) `def _validate_path(value)`
  - `_validate_interface` (function, line 253) `def _validate_interface(value)`
  - `_validate_hex` (function, line 261) `def _validate_hex(value)`
  - `_validate_os_id` (function, line 269) `def _validate_os_id(value)`
  - `_validate_json_blob` (function, line 275) `def _validate_json_blob(value)`
  - `_validate_list` (function, line 287) `def _validate_list(value)`
  - `_coerce_list` (function, line 312) `def _coerce_list(raw)`
  - `_validate_opaque` (function, line 326) `def _validate_opaque(_value)`
  - `_validate_fraction` (function, line 330) `def _validate_fraction(value)`
  - `_validate_c2_tls_verify` (function, line 349) `def _validate_c2_tls_verify(value)`
  - `_coerce_int` (function, line 389) `def _coerce_int(raw)`
  - `_coerce_bool` (function, line 404) `def _coerce_bool(raw)`
  - `_spec` (function, line 424) `def _spec(name, kind, default, description)`
  - `register_specs` (function, line 2711) `def register_specs(specs)`
  - `unregister_specs` (function, line 2734) `def unregister_specs(keys)`
  - `field_for` (function, line 2752) `def field_for(key)`
  - `coerce_value` (function, line 2757) `def coerce_value(key, raw)`
  - `validate_value` (function, line 2780) `def validate_value(key, value)`
  - `validate_payload` (function, line 2854) `def validate_payload(payload)`
  - `format_issue` (function, line 2889) `def format_issue(issue)`
  - `default_payload` (function, line 2907) `def default_payload()`
  - `categories` (function, line 2915) `def categories()`
  - `_load_operator_specs` (function, line 2927) `def _load_operator_specs()`
- Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/enum.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/param_registry.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/llm_factory.py)
- Imported by: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/assign.py), [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/params_ops.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/session_ops.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/wizard.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/__init__.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/config.py), [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/param_registry.py), [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/lazyc2/addon_creator.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/lazyown.py), [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/scripts/devtools/core_smoke.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/sdk/facade.py), [`skills/mcp_tools/set_config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/skills/mcp_tools/set_config.py), [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_api_key_resolution.py), [`tests/test_audit_remediation.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_audit_remediation.py), [`tests/test_auto_pwn_config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_auto_pwn_config.py), [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_core_config.py), [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_core_defaults.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_infra_disposable.py), [`tests/test_param_registry.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_param_registry.py), [`tests/test_payload_native.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_payload_native.py), [`tests/test_payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_payload_schema.py), [`tests/test_php2shell_addon.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_php2shell_addon.py), [`tests/test_placeholder_coverage.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_placeholder_coverage.py), [`tests/test_shell_params_seeding.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_shell_params_seeding.py)

## core/process.py
- Doc: Process and subprocess utilities for the LazyOwn framework.
- Layer: business_logic
- Language: py
- Symbols:
  - `check_go_tool_installed` (function, line 34) `def check_go_tool_installed(tool_name)`
  - `is_binary_present` (function, line 54) `def is_binary_present(binary_name)`
  - `handle_multiple_rhosts` (function, line 68) `def handle_multiple_rhosts(func)`
  - `check_sudo` (function, line 97) `def check_sudo()`
  - `run` (function, line 108) `def run(command)`
  - `is_package_installed` (function, line 143) `def is_package_installed(package_name)`
  - `_print_run_command_status` (function, line 159) `def _print_run_command_status(command, elapsed, exit_code)`
  - `run_command` (function, line 183) `def run_command(command, timeout)`
  - `_purple_sync_capture` (function, line 255) `def _purple_sync_capture(command, exit_code)`
  - `ensure_tmux_session` (function, line 272) `def ensure_tmux_session(session_name)`
  - `activate_server` (function, line 290) `def activate_server(httpd, url, lhost)`
  - `wrapper` (function, line 82) `def wrapper(self)`
  - `_drain_stderr` (function, line 221) `def _drain_stderr()`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/console.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/safe_exec.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/safe_subprocess.py), [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/validators.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/__init__.py)
- Imported by: [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/lazyops.py), [`cli/commands/misc.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/misc.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/mobile_macos.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/__init__.py), [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/auto_purple.py), [`modules/lazy_verify.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/lazy_verify.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/sdk/facade.py), [`static/js/particles.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/static/js/particles.js), [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/static/js/vis-network.min.js), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_lazy_runner.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/utils.py)

## core/profiles.py
- Doc: Runtime profiles: ``light`` vs ``full`` installations.
- Layer: utility
- Language: py
- Symbols:
  - `active_profile` (function, line 40) `def active_profile()`
  - `is_light` (function, line 59) `def is_light()`
  - `specs_for_profile` (function, line 64) `def specs_for_profile(specs)`
- Imported by: [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/doctor.py), [`cli/wizard.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/wizard.py), [`tests/test_profiles.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_profiles.py)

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
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/config.py)
- Imported by: [`key.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/key.py), [`static/hexabot/hexabot-spinner.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/static/hexabot/hexabot-spinner.js), [`static/js/quill-2.0.3.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/static/js/quill-2.0.3.js)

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
- Imported by: [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_channels/base.py), [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_channels/discord.py), [`modules/c2_channels/slack.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_channels/slack.py), [`modules/c2_channels/telegram.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_channels/telegram.py), [`tests/_c2_channel_fakes.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/_c2_channel_fakes.py), [`tests/test_c2_channels.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_c2_channels.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_core.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/console.py)
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/autosuggest.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/ops_commands.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/tips_engine.py), [`modules/loop_progress.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/loop_progress.py), [`tests/test_safe_console.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_safe_console.py)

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
  - `safe_run_shell` (function, line 297) `def safe_run_shell(command)`
  - `safe_clear_screen` (function, line 355) `def safe_clear_screen()`
  - `validate_url` (function, line 370) `def validate_url(url)`
  - `safe_git_clone` (function, line 397) `def safe_git_clone(repo_url, target_dir)`
  - `safe_ip_show` (function, line 431) `def safe_ip_show(interface)`
  - `safe_find_tool` (function, line 468) `def safe_find_tool(name)`
  - `safe_file_read` (function, line 484) `def safe_file_read(path)`
- Imported by: [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/banner_config.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/pwn.py), [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/shellsys.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/process.py), [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/safe_subprocess.py), [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/lazyc2/blueprints/api_v1.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/atomic_exploit_bridge.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/atomic_resolver.py), [`modules/bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/bof_delivery.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/chain_runner.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/command_executor.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/conditional_hooks.py), [`modules/dns_beacon.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/dns_beacon.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/exploit_engine/execution.py), [`modules/exploit_engine/pivot.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/exploit_engine/pivot.py), [`modules/exploit_engine/privesc.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/exploit_engine/privesc.py), [`modules/lazyshortener.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/lazyshortener.py), [`modules/metasploitable_migrations.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/metasploitable_migrations.py), [`modules/payload_native.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/payload_native.py), [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/php2shell_rce.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/playbook_engine.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/ttpscope_bridge.py), [`modules/winbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/winbox_gym.py), [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_atomic_exploit_bridge.py), [`tests/test_executor_kernel.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_executor_kernel.py), [`tests/test_group_kill.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_group_kill.py), [`tests/test_security_hardening_v4.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_security_hardening_v4.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_shell_semantics.py)

## core/safe_import.py
- Doc: Fail-closed import of attacker-supplied campaign packages.
- Layer: utility
- Language: py
- Symbols:
  - `is_safe_identifier` (function, line 20) `def is_safe_identifier(name)`
  - `filter_columns` (function, line 32) `def filter_columns(src_columns, dest_columns)`
  - `safe_extract_zip` (function, line 51) `def safe_extract_zip(archive, dest)`
  - `safe_copy_tree` (function, line 93) `def safe_copy_tree(src, dest)`
- Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/campaign.py), [`tests/test_campaign_import_safety.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_campaign_import_safety.py)

## core/safe_subprocess.py
- Doc: Safe subprocess runner for the LazyOwn framework.
- Layer: utility
- Language: py
- Symbols:
  - `ShellNotAllowedError` (class, line 39) `class ShellNotAllowedError(PermissionError)`
  - `SafeRunResult` (class, line 44) `class SafeRunResult`
  - `SafeRunner` (class, line 60) `class SafeRunner`
  - `__init__` (method, line 70) `def __init__(self, audit_log_path)`
  - `run` (method, line 73) `def run(self, argv)`
  - `run_shell` (method, line 105) `def run_shell(self, command)`
  - `_audit` (method, line 176) `def _audit(self, record)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/safe_exec.py)
- Imported by: [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/process.py), [`tests/test_safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_safe_subprocess.py), [`tests/test_safe_subprocess_behavior.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_safe_subprocess_behavior.py), [`tests/test_security_hardening.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_security_hardening.py), [`tests/test_shell_semantics.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_shell_semantics.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/utils.py)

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
- Depends on: [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/browser_sync_extension/background.js)

## core/security.py
- Doc: Security helpers for LazyOwn — anti-debug, certificate generation.
- Layer: utility
- Language: py
- Symbols:
  - `anti_debug` (function, line 18) `def anti_debug()`
  - `generate_certificates` (function, line 58) `def generate_certificates(output_dir)`

## core/session_secrets.py
- Doc: Session-scoped secret rotation.
- Layer: utility
- Language: py
- Symbols:
  - `rotate_session_secrets` (function, line 38) `def rotate_session_secrets(config_obj, sessions_dir)`
  - `ensure_session_secrets` (function, line 72) `def ensure_session_secrets(config_obj, rotate, sessions_dir)`
  - `_valid_session_token` (function, line 106) `def _valid_session_token(value, hex_len)`
  - `_mirror` (function, line 115) `def _mirror(config_obj, aes_hex, rat_key, session_magic)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/config.py)
- Imported by: [`cli/commands/shellsys.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/shellsys.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/lazyc2.py), [`modules/c2_agent.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_agent.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_builder.py), [`tests/test_session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_session_secrets.py)

## core/terminal_guard.py
- Doc: Terminal state guard for interactive automation.
- Layer: utility
- Language: py
- Symbols:
  - `_tty_fd` (function, line 30) `def _tty_fd()`
  - `emit_restore_sequences` (function, line 41) `def emit_restore_sequences()`
  - `apply_stty_sane` (function, line 62) `def apply_stty_sane()`
  - `TerminalGuard` (class, line 73) `class TerminalGuard`
  - `__init__` (method, line 85) `def __init__(self)`
  - `__enter__` (method, line 91) `def __enter__(self)`
  - `__exit__` (method, line 104) `def __exit__(self)`
  - `restore` (method, line 108) `def restore(self)`
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/lazy_runner.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_lazy_runner.py)

## core/text_utils.py
- Doc: Shared text helpers for terminal surfaces.
- Layer: utility
- Language: py
- Symbols:
  - `truncate_text` (function, line 10) `def truncate_text(value, max_len, marker)`
- Imported by: [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/autosuggest.py), [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/graph_overlay.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/palette_command.py), [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/palette_overlay.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/tips_engine.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/toast_bus.py)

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
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/console.py), [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/host_policy.py)
- Imported by: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/_base.py), [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/enum.py), [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/mobile_macos.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/pwn.py), [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/__init__.py), [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/core/process.py), [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/c2_builder.py), [`tests/test_core.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_core.py), [`tests/test_host_policy.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_host_policy.py), [`tests/test_input_fuzz.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_input_fuzz.py), [`tests/test_require_guards.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/tests/test_require_guards.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/utils.py)

