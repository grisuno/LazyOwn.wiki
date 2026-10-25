# Symbols (page 8 of 45)
Previous: [SYMBOLS_p7.md](Agent-SYMBOLS_p7)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `record` | method | [`core/llm_budget.py:232`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L232) | `def record(self, entry)` |
| `reset` | method | [`core/llm_budget.py:261`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L261) | `def reset(self)` |
| `spent_today` | method | [`core/llm_budget.py:251`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L251) | `def spent_today(self)` |
| `stream_generate` | method | [`core/llm_budget.py:63`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L63) | `def stream_generate(self, prompt)` |
| `stream_generate` | method | [`core/llm_budget.py:430`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L430) | `def stream_generate(self, prompt)` |
| `wrap_backend_with_budget` | function | [`core/llm_budget.py:657`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/llm_budget.py#L657) | `def wrap_backend_with_budget(backend, config, estimator, model, ledger)` |
| `StructuredLogConfig` | class | [`core/logging.py:42`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L42) | `class StructuredLogConfig` |
| `StructuredLogger` | class | [`core/logging.py:139`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L139) | `class StructuredLogger(Logger)` |
| `_ConsoleFormatter` | class | [`core/logging.py:121`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L121) | `class _ConsoleFormatter(Formatter)` |
| `_JsonLineFormatter` | class | [`core/logging.py:71`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L71) | `class _JsonLineFormatter(Formatter)` |
| `__init__` | method | [`core/logging.py:74`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L74) | `def __init__(self, redacted_fields)` |
| `_log_factory` | function | [`core/logging.py:180`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L180) | `def _log_factory(name, config)` |
| `format` | method | [`core/logging.py:78`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L78) | `def format(self, record)` |
| `format` | method | [`core/logging.py:132`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L132) | `def format(self, record)` |
| `get_logger` | function | [`core/logging.py:231`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L231) | `def get_logger(name)` |
| `install_json_handler` | function | [`core/logging.py:251`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L251) | `def install_json_handler(name, config)` |
| `makeRecord` | method | [`core/logging.py:148`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L148) | `def makeRecord(self, name, level, fn, lno, msg, args, exc_info, func, extra, sinfo)` |
| `reconfigure` | function | [`core/logging.py:300`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/logging.py#L300) | `def reconfigure(config)` |
| `create_arp_packet` | function | [`core/network.py:33`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L33) | `def create_arp_packet(src_mac, src_ip, dst_ip, dst_mac)` |
| `get_banner` | function | [`core/network.py:134`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L134) | `def get_banner(ip, port)` |
| `get_network_info` | function | [`core/network.py:154`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L154) | `def get_network_info()` |
| `get_open_ports` | function | [`core/network.py:105`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L105) | `def get_open_ports()` |
| `is_port_in_use` | function | [`core/network.py:120`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L120) | `def is_port_in_use(port, host)` |
| `parse_ip_mac` | function | [`core/network.py:18`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L18) | `def parse_ip_mac(input_string)` |
| `parse_proc_net_file` | function | [`core/network.py:78`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L78) | `def parse_proc_net_file(file_path)` |
| `send_packet` | function | [`core/network.py:66`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/network.py#L66) | `def send_packet(packet, iface)` |
| `OperatorParam` | class | [`core/param_registry.py:114`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L114) | `class OperatorParam` |
| `_entry_to_param` | function | [`core/param_registry.py:204`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L204) | `def _entry_to_param(name, entry)` |
| `_write` | function | [`core/param_registry.py:482`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L482) | `def _write(entries, root)` |
| `apply_to_schema` | function | [`core/param_registry.py:437`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L437) | `def apply_to_schema(root)` |
| `as_entry` | method | [`core/param_registry.py:133`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L133) | `def as_entry(self)` |
| `create_param` | function | [`core/param_registry.py:291`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L291) | `def create_param(name, kind, default, description, category, root)` |
| `delete_param` | function | [`core/param_registry.py:387`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L387) | `def delete_param(name, root)` |
| `effective_value` | function | [`core/param_registry.py:187`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L187) | `def effective_value(entry)` |
| `list_params` | function | [`core/param_registry.py:256`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L256) | `def list_params(root, include_builtin, keyword)` |
| `load_entries` | function | [`core/param_registry.py:226`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L226) | `def load_entries(root)` |
| `normalise_kind` | function | [`core/param_registry.py:172`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L172) | `def normalise_kind(kind)` |
| `operator_specs` | function | [`core/param_registry.py:425`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L425) | `def operator_specs(root)` |
| `param_value` | function | [`core/param_registry.py:411`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L411) | `def param_value(name, root)` |
| `registry_path` | function | [`core/param_registry.py:158`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L158) | `def registry_path(root)` |
| `sync_shell_params` | function | [`core/param_registry.py:459`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L459) | `def sync_shell_params(shell, root)` |
| `to_spec` | method | [`core/param_registry.py:142`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L142) | `def to_spec(self)` |
| `update_param` | function | [`core/param_registry.py:341`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/param_registry.py#L341) | `def update_param(name, default, description, kind, category, root)` |
| `strip_ansi` | function | [`core/parsers.py:15`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/parsers.py#L15) | `def strip_ansi(text)` |
| `FieldKind` | class | [`core/payload_schema.py:77`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L77) | `class FieldKind(StrEnum)` |
| `FieldSpec` | class | [`core/payload_schema.py:104`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L104) | `class FieldSpec` |
| `Severity` | class | [`core/payload_schema.py:95`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L95) | `class Severity(StrEnum)` |
| `ValidationIssue` | class | [`core/payload_schema.py:146`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L146) | `class ValidationIssue` |
| `_coerce_bool` | function | [`core/payload_schema.py:320`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L320) | `def _coerce_bool(raw)` |
| `_coerce_int` | function | [`core/payload_schema.py:305`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L305) | `def _coerce_int(raw)` |
| `_load_operator_specs` | function | [`core/payload_schema.py:1840`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1840) | `def _load_operator_specs()` |
| `_spec` | function | [`core/payload_schema.py:339`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L339) | `def _spec(name, kind, default, description)` |
| `_validate_bool` | function | [`core/payload_schema.py:199`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L199) | `def _validate_bool(value)` |
| `_validate_hex` | function | [`core/payload_schema.py:258`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L258) | `def _validate_hex(value)` |
| `_validate_hostname` | function | [`core/payload_schema.py:224`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L224) | `def _validate_hostname(value)` |
| `_validate_int` | function | [`core/payload_schema.py:175`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L175) | `def _validate_int(value)` |
| `_validate_interface` | function | [`core/payload_schema.py:250`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L250) | `def _validate_interface(value)` |
| `_validate_ip` | function | [`core/payload_schema.py:216`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L216) | `def _validate_ip(value)` |
| `_validate_json_blob` | function | [`core/payload_schema.py:272`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L272) | `def _validate_json_blob(value)` |
| `_validate_opaque` | function | [`core/payload_schema.py:284`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L284) | `def _validate_opaque(_value)` |
| `_validate_os_id` | function | [`core/payload_schema.py:266`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L266) | `def _validate_os_id(value)` |
| `_validate_path` | function | [`core/payload_schema.py:244`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L244) | `def _validate_path(value)` |
| `_validate_port` | function | [`core/payload_schema.py:189`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L189) | `def _validate_port(value)` |
| `_validate_string` | function | [`core/payload_schema.py:169`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L169) | `def _validate_string(value)` |
| `_validate_url` | function | [`core/payload_schema.py:236`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L236) | `def _validate_url(value)` |
| `categories` | function | [`core/payload_schema.py:1828`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1828) | `def categories()` |
| `coerce_value` | function | [`core/payload_schema.py:1670`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1670) | `def coerce_value(key, raw)` |
| `default_payload` | function | [`core/payload_schema.py:1820`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1820) | `def default_payload()` |
| `field_for` | function | [`core/payload_schema.py:1665`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1665) | `def field_for(key)` |
| `format_issue` | function | [`core/payload_schema.py:1802`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1802) | `def format_issue(issue)` |
| `register_specs` | function | [`core/payload_schema.py:1624`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1624) | `def register_specs(specs)` |
| `unregister_specs` | function | [`core/payload_schema.py:1647`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1647) | `def unregister_specs(keys)` |
| `validate_payload` | function | [`core/payload_schema.py:1767`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1767) | `def validate_payload(payload)` |
| `validate_value` | function | [`core/payload_schema.py:1693`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/payload_schema.py#L1693) | `def validate_value(key, value)` |
| `_drain_stderr` | function | [`core/process.py:220`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L220) | `def _drain_stderr()` |
| `_print_run_command_status` | function | [`core/process.py:159`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L159) | `def _print_run_command_status(command, elapsed, exit_code)` |
| `activate_server` | function | [`core/process.py:271`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L271) | `def activate_server(httpd, url, lhost)` |
| `check_go_tool_installed` | function | [`core/process.py:34`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L34) | `def check_go_tool_installed(tool_name)` |
| `check_sudo` | function | [`core/process.py:97`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L97) | `def check_sudo()` |
| `ensure_tmux_session` | function | [`core/process.py:253`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L253) | `def ensure_tmux_session(session_name)` |
| `handle_multiple_rhosts` | function | [`core/process.py:68`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L68) | `def handle_multiple_rhosts(func)` |
| `is_binary_present` | function | [`core/process.py:54`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L54) | `def is_binary_present(binary_name)` |
| `is_package_installed` | function | [`core/process.py:143`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L143) | `def is_package_installed(package_name)` |
| `run` | function | [`core/process.py:108`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L108) | `def run(command)` |
| `run_command` | function | [`core/process.py:183`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L183) | `def run_command(command, timeout)` |
| `wrapper` | function | [`core/process.py:82`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/process.py#L82) | `def wrapper(self)` |
| `active_profile` | function | [`core/profiles.py:40`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/profiles.py#L40) | `def active_profile()` |
| `is_light` | function | [`core/profiles.py:59`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/profiles.py#L59) | `def is_light()` |
| `specs_for_profile` | function | [`core/profiles.py:64`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/profiles.py#L64) | `def specs_for_profile(specs)` |
| `_load_prompt_payload` | function | [`core/prompt.py:17`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L17) | `def _load_prompt_payload()` |
| `copy2clip` | function | [`core/prompt.py:109`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L109) | `def copy2clip(text)` |
| `get_git_info` | function | [`core/prompt.py:35`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L35) | `def get_git_info()` |
| `get_kernel` | function | [`core/prompt.py:68`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L68) | `def get_kernel()` |
| `get_local_ips` | function | [`core/prompt.py:87`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L87) | `def get_local_ips()` |
| `get_terminal_size` | function | [`core/prompt.py:78`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L78) | `def get_terminal_size()` |
| `get_venv_info` | function | [`core/prompt.py:60`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L60) | `def get_venv_info()` |
| `getprompt` | function | [`core/prompt.py:127`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/prompt.py#L127) | `def getprompt()` |
| `BridgeCatalog` | class | [`core/protocols.py:62`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L62) | `class BridgeCatalog(Protocol)` |
| `LLMBackend` | class | [`core/protocols.py:37`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L37) | `class LLMBackend(Protocol)` |
| `MemoryStore` | class | [`core/protocols.py:51`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L51) | `class MemoryStore(Protocol)` |
| `OutcomeEvaluator` | class | [`core/protocols.py:70`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L70) | `class OutcomeEvaluator(Protocol)` |
| `Selector` | class | [`core/protocols.py:17`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L17) | `class Selector(Protocol)` |
| `complete` | method | [`core/protocols.py:40`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L40) | `def complete(self, system, user, max_tokens, temperature)` |
| `evaluate` | method | [`core/protocols.py:73`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L73) | `def evaluate(self, command, output, target, phase)` |
| `filter` | method | [`core/protocols.py:65`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L65) | `def filter(self, phase, os_id)` |
| `get` | method | [`core/protocols.py:56`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L56) | `def get(self, key, default)` |
| `put` | method | [`core/protocols.py:54`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L54) | `def put(self, key, value)` |
| `search` | method | [`core/protocols.py:58`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L58) | `def search(self, query, k)` |
| `suggest` | method | [`core/protocols.py:27`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/protocols.py#L27) | `def suggest(self, target, phase, context)` |
| `generate_reverse_shell_password` | function | [`core/reverse_shell_secret.py:65`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/reverse_shell_secret.py#L65) | `def generate_reverse_shell_password()` |
| `is_configured_password_valid` | function | [`core/reverse_shell_secret.py:74`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/reverse_shell_secret.py#L74) | `def is_configured_password_valid(candidate, minimum_length)` |
| `load_reverse_shell_password` | function | [`core/reverse_shell_secret.py:41`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/reverse_shell_secret.py#L41) | `def load_reverse_shell_password(secret_path)` |
| `seal_reverse_shell_password` | function | [`core/reverse_shell_secret.py:24`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/reverse_shell_secret.py#L24) | `def seal_reverse_shell_password(plaintext)` |
| `get_console` | function | [`core/safe_console.py:42`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_console.py#L42) | `def get_console()` |
| `milestone_glyph` | function | [`core/safe_console.py:57`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_console.py#L57) | `def milestone_glyph(state)` |
| `panel_box` | function | [`core/safe_console.py:52`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_console.py#L52) | `def panel_box()` |
| `progress_bar` | function | [`core/safe_console.py:67`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_console.py#L67) | `def progress_bar(ratio, width)` |
| `supports_unicode` | function | [`core/safe_console.py:33`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_console.py#L33) | `def supports_unicode()` |
| `CommandInjectionError` | class | [`core/safe_exec.py:44`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L44) | `class CommandInjectionError(PermissionError)` |
| `UrlValidationError` | class | [`core/safe_exec.py:48`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L48) | `class UrlValidationError(PermissionError)` |
| `needs_shell` | function | [`core/safe_exec.py:52`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L52) | `def needs_shell(command)` |
| `safe_clear_screen` | function | [`core/safe_exec.py:192`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L192) | `def safe_clear_screen()` |
| `safe_file_read` | function | [`core/safe_exec.py:321`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L321) | `def safe_file_read(path)` |
| `safe_find_tool` | function | [`core/safe_exec.py:305`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L305) | `def safe_find_tool(name)` |
| `safe_git_clone` | function | [`core/safe_exec.py:234`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L234) | `def safe_git_clone(repo_url, target_dir)` |
| `safe_ip_show` | function | [`core/safe_exec.py:268`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L268) | `def safe_ip_show(interface)` |
| `safe_run_argv` | function | [`core/safe_exec.py:106`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L106) | `def safe_run_argv(argv)` |
| `safe_run_shell` | function | [`core/safe_exec.py:146`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L146) | `def safe_run_shell(command)` |
| `safe_system` | function | [`core/safe_exec.py:69`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L69) | `def safe_system(command)` |
| `validate_url` | function | [`core/safe_exec.py:207`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_exec.py#L207) | `def validate_url(url)` |
| `filter_columns` | function | [`core/safe_import.py:32`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_import.py#L32) | `def filter_columns(src_columns, dest_columns)` |
| `is_safe_identifier` | function | [`core/safe_import.py:20`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_import.py#L20) | `def is_safe_identifier(name)` |
| `safe_copy_tree` | function | [`core/safe_import.py:93`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_import.py#L93) | `def safe_copy_tree(src, dest)` |
| `safe_extract_zip` | function | [`core/safe_import.py:51`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_import.py#L51) | `def safe_extract_zip(archive, dest)` |
| `SafeRunResult` | class | [`core/safe_subprocess.py:44`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L44) | `class SafeRunResult` |
| `SafeRunner` | class | [`core/safe_subprocess.py:60`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L60) | `class SafeRunner` |
| `ShellNotAllowedError` | class | [`core/safe_subprocess.py:39`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L39) | `class ShellNotAllowedError(PermissionError)` |
| `__init__` | method | [`core/safe_subprocess.py:70`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L70) | `def __init__(self, audit_log_path)` |
| `_audit` | method | [`core/safe_subprocess.py:176`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L176) | `def _audit(self, record)` |
| `run` | method | [`core/safe_subprocess.py:73`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L73) | `def run(self, argv)` |
| `run_shell` | method | [`core/safe_subprocess.py:105`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/safe_subprocess.py#L105) | `def run_shell(self, command)` |
| `TaskScheduler` | class | [`core/scheduler.py:50`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L50) | `class TaskScheduler` |
| `_TaskInfo` | class | [`core/scheduler.py:41`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L41) | `class _TaskInfo` |
| `__init__` | method | [`core/scheduler.py:61`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L61) | `def __init__(self)` |
| `_cancel_internal` | method | [`core/scheduler.py:224`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L224) | `def _cancel_internal(self, name)` |
| `_run_once_wrapper` | method | [`core/scheduler.py:254`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L254) | `def _run_once_wrapper(self, name, func)` |
| `_run_stdlib_loop` | method | [`core/scheduler.py:268`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L268) | `def _run_stdlib_loop(self)` |
| `_schedule_recurring_stdlib` | method | [`core/scheduler.py:238`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L238) | `def _schedule_recurring_stdlib(self, info)` |
| `_wrapper` | function | [`core/scheduler.py:241`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L241) | `def _wrapper()` |
| `_wrapper` | function | [`core/scheduler.py:257`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L257) | `def _wrapper()` |
| `cancel_task` | method | [`core/scheduler.py:192`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L192) | `def cancel_task(self, name)` |
| `get_scheduler` | function | [`core/scheduler.py:285`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L285) | `def get_scheduler()` |
| `instance` | method | [`core/scheduler.py:73`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L73) | `def instance(cls)` |
| `list_tasks` | method | [`core/scheduler.py:205`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L205) | `def list_tasks(self)` |
| `schedule_once` | method | [`core/scheduler.py:157`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L157) | `def schedule_once(self, name, delay_seconds, func)` |
| `schedule_task` | method | [`core/scheduler.py:123`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L123) | `def schedule_task(self, name, interval_seconds, func)` |
| `start` | method | [`core/scheduler.py:81`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L81) | `def start(self)` |
| `stop` | method | [`core/scheduler.py:100`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/scheduler.py#L100) | `def stop(self)` |
| `anti_debug` | function | [`core/security.py:18`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/security.py#L18) | `def anti_debug()` |
| `generate_certificates` | function | [`core/security.py:58`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/security.py#L58) | `def generate_certificates(output_dir)` |
| `TerminalGuard` | class | [`core/terminal_guard.py:73`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L73) | `class TerminalGuard` |
| `__enter__` | method | [`core/terminal_guard.py:91`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L91) | `def __enter__(self)` |
| `__exit__` | method | [`core/terminal_guard.py:104`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L104) | `def __exit__(self)` |
| `__init__` | method | [`core/terminal_guard.py:85`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L85) | `def __init__(self)` |
| `_tty_fd` | function | [`core/terminal_guard.py:30`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L30) | `def _tty_fd()` |
| `apply_stty_sane` | function | [`core/terminal_guard.py:62`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L62) | `def apply_stty_sane()` |
| `emit_restore_sequences` | function | [`core/terminal_guard.py:41`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L41) | `def emit_restore_sequences()` |
| `restore` | method | [`core/terminal_guard.py:108`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/terminal_guard.py#L108) | `def restore(self)` |
| `truncate_text` | function | [`core/text_utils.py:10`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/text_utils.py#L10) | `def truncate_text(value, max_len, marker)` |
| `check_lhost` | function | [`core/validators.py:40`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L40) | `def check_lhost(lhost)` |
| `check_lport` | function | [`core/validators.py:54`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L54) | `def check_lport(lport)` |
| `check_port` | function | [`core/validators.py:64`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L64) | `def check_port(port, name)` |
| `check_rhost` | function | [`core/validators.py:26`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L26) | `def check_rhost(rhost)` |
| `require_lhost` | function | [`core/validators.py:94`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L94) | `def require_lhost(params)` |
| `require_lport` | function | [`core/validators.py:107`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L107) | `def require_lport(params)` |
| `require_rhost` | function | [`core/validators.py:77`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L77) | `def require_rhost(params)` |
| `require_rport` | function | [`core/validators.py:120`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/core/validators.py#L120) | `def require_rport(params)` |
| `_probe` | function | [`deploy/range/ad-mini/traffic-gen.py:21`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/deploy/range/ad-mini/traffic-gen.py#L21) | `def _probe(host, port)` |
| `main` | function | [`deploy/range/ad-mini/traffic-gen.py:35`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/deploy/range/ad-mini/traffic-gen.py#L35) | `def main()` |
| `Config` | class | [`discord_c2.py:86`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L86) | `class Config` |
| `SecureSessionManager` | class | [`discord_c2.py:27`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L27) | `class SecureSessionManager` |
| `__getitem__` | method | [`discord_c2.py:92`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L92) | `def __getitem__(self, key)` |
| `__init__` | method | [`discord_c2.py:28`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L28) | `def __init__(self)` |
| `__init__` | method | [`discord_c2.py:87`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L87) | `def __init__(self, config_dict)` |
| `add_cli` | function | [`discord_c2.py:206`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L206) | `def add_cli(ctx, new_client_id)` |
| `addcli` | function | [`discord_c2.py:278`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L278) | `def addcli(ctx, new_client_id)` |
| `c2` | function | [`discord_c2.py:283`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L283) | `def c2(ctx)` |
| `check_lockout` | method | [`discord_c2.py:40`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L40) | `def check_lockout(self, user_id)` |
| `check_rate_limit` | method | [`discord_c2.py:49`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L49) | `def check_rate_limit(self, user_id)` |
| `clients` | function | [`discord_c2.py:273`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L273) | `def clients(ctx)` |
| `create_session` | method | [`discord_c2.py:62`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L62) | `def create_session(self, user_id, client_id)` |
| `download_c2` | function | [`discord_c2.py:245`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L245) | `def download_c2(ctx, client_id, file_name)` |
| `exce_cmd` | function | [`discord_c2.py:130`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L130) | `def exce_cmd(ctx)` |
| `handle_file` | function | [`discord_c2.py:216`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L216) | `def handle_file(ctx)` |
| `load_payload` | function | [`discord_c2.py:96`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L96) | `def load_payload()` |
| `on_ready` | function | [`discord_c2.py:103`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L103) | `def on_ready()` |
| `register_failed_attempt` | method | [`discord_c2.py:33`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L33) | `def register_failed_attempt(self, user_id)` |
| `send_connected_clients` | function | [`discord_c2.py:256`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L256) | `def send_connected_clients(ctx)` |
| `start` | function | [`discord_c2.py:108`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L108) | `def start(ctx)` |
| `validate_session` | method | [`discord_c2.py:70`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/discord_c2.py#L70) | `def validate_session(self, user_id)` |
| `ctrl_c` | function | [`external/install_external.sh:13`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/external/install_external.sh#L13) | `` |
| `download` | function | [`external/install_external.sh:18`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/external/install_external.sh#L18) | `` |
| `_jq` | function | [`fast_run_as_r00t.sh:31`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L31) | `` |
| `check_deps` | function | [`fast_run_as_r00t.sh:78`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L78) | `` |
| `check_sudo` | function | [`fast_run_as_r00t.sh:87`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L87) | `` |
| `ensure_gum` | function | [`fast_run_as_r00t.sh:67`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L67) | `` |
| `err_box` | function | [`fast_run_as_r00t.sh:61`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L61) | `` |
| `log` | function | [`fast_run_as_r00t.sh:59`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L59) | `` |
| `parse_args` | function | [`fast_run_as_r00t.sh:96`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L96) | `` |
| `spin` | function | [`fast_run_as_r00t.sh:60`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L60) | `` |
| `start_chown_watcher` | function | [`fast_run_as_r00t.sh:145`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L145) | `` |
| `t_lazyown` | function | [`fast_run_as_r00t.sh:121`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L121) | `` |
| `t_priv_user` | function | [`fast_run_as_r00t.sh:134`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L134) | `` |
| `t_send` | function | [`fast_run_as_r00t.sh:114`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/fast_run_as_r00t.sh#L114) | `` |
| `download_file` | function | [`install.sh:251`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L251) | `` |
| `ensure_gum` | function | [`install.sh:128`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L128) | `` |
| `generate_certificates` | function | [`install.sh:274`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L274) | `` |
| `install_encoder_module` | function | [`install.sh:263`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L263) | `` |
| `install_external_storage` | function | [`install.sh:218`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L218) | `` |
| `install_external_tools` | function | [`install.sh:150`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L150) | `` |
| `install_lazyownbt` | function | [`install.sh:231`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L231) | `` |
| `install_ollama` | function | [`install.sh:206`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L206) | `` |
| `install_python_environment` | function | [`install.sh:165`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L165) | `` |
| `install_system_packages` | function | [`install.sh:139`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L139) | `` |
| `log` | function | [`install.sh:88`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L88) | `` |
| `main` | function | [`install.sh:310`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L310) | `` |
| `seed_payload_config` | function | [`install.sh:281`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L281) | `` |
| `spin_run` | function | [`install.sh:98`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L98) | `` |
| `usage` | function | [`install.sh:49`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L49) | `` |
| `verify_installation` | function | [`install.sh:294`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/install.sh#L294) | `` |
| `main` | function | [`key.py:10`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/key.py#L10) | `def main()` |
| `Alert` | class | [`lazy_sentinel4.py:269`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L269) | `class Alert` |
| `App` | class | [`lazy_sentinel4.py:542`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L542) | `class App(Cmd)` |
| `Database` | class | [`lazy_sentinel4.py:212`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L212) | `class Database` |
| `LazySentinel` | class | [`lazy_sentinel4.py:338`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L338) | `class LazySentinel` |
| `LazySentinelHandler` | class | [`lazy_sentinel4.py:300`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L300) | `class LazySentinelHandler(FileSystemEventHandler)` |
| `RAGManager` | class | [`lazy_sentinel4.py:56`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L56) | `class RAGManager` |
| `__init__` | method | [`lazy_sentinel4.py:59`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L59) | `def __init__(self, model_name, cache_size)` |
| `__init__` | method | [`lazy_sentinel4.py:213`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L213) | `def __init__(self, db_path)` |
| `__init__` | method | [`lazy_sentinel4.py:272`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L272) | `def __init__(self, alert_type, details, severity)` |
| `__init__` | method | [`lazy_sentinel4.py:301`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L301) | `def __init__(self, lazysentinel)` |
| `__init__` | method | [`lazy_sentinel4.py:339`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L339) | `def __init__(self, app, popup_queue, watch_dir, excluded_files, min_file_size)` |
| `__init__` | method | [`lazy_sentinel4.py:543`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L543) | `def __init__(self)` |
| `chunk_text` | method | [`lazy_sentinel4.py:359`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L359) | `def chunk_text(self, text, chunk_size)` |
| `complete_rag_add` | method | [`lazy_sentinel4.py:679`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L679) | `def complete_rag_add(self, text, line, begidx, endidx)` |
| `complete_rag_bulk_add` | method | [`lazy_sentinel4.py:686`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L686) | `def complete_rag_bulk_add(self, text, line, begidx, endidx)` |
| `display_toastr` | method | [`lazy_sentinel4.py:557`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L557) | `def display_toastr(self, file_name, relevant_info, commands, details, severity, duration)` |
| `do_debug` | method | [`lazy_sentinel4.py:595`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L595) | `def do_debug(self, arg)` |
| `do_quit` | method | [`lazy_sentinel4.py:591`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L591) | `def do_quit(self, arg)` |
| `do_rag_add` | method | [`lazy_sentinel4.py:612`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L612) | `def do_rag_add(self, arg)` |
| `do_rag_bulk_add` | method | [`lazy_sentinel4.py:639`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L639) | `def do_rag_bulk_add(self, arg)` |
| `do_rag_query` | method | [`lazy_sentinel4.py:604`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L604) | `def do_rag_query(self, arg)` |
| `do_rag_search` | method | [`lazy_sentinel4.py:658`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L658) | `def do_rag_search(self, arg)` |
| `do_rag_status` | method | [`lazy_sentinel4.py:627`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L627) | `def do_rag_status(self, arg)` |
| `do_rag_toggle` | method | [`lazy_sentinel4.py:634`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L634) | `def do_rag_toggle(self, arg)` |
| `execute` | method | [`lazy_sentinel4.py:241`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L241) | `def execute(self, query, params)` |
| `get_cache_key` | method | [`lazy_sentinel4.py:83`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L83) | `def get_cache_key(self, content)` |
| `get_knowledge_base_stats` | method | [`lazy_sentinel4.py:189`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L189) | `def get_knowledge_base_stats(self)` |
| `initialize` | method | [`lazy_sentinel4.py:217`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L217) | `def initialize(self)` |
| `initialize_cache_table` | method | [`lazy_sentinel4.py:71`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L71) | `def initialize_cache_table(self)` |
| `insert` | method | [`lazy_sentinel4.py:253`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L253) | `def insert(self, query, params)` |
| `invalidate_cache` | method | [`lazy_sentinel4.py:175`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L175) | `def invalidate_cache(self, file_path)` |
| `is_text_file` | method | [`lazy_sentinel4.py:304`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L304) | `def is_text_file(self, file_path)` |
| `load_existing_vectorstore` | method | [`lazy_sentinel4.py:86`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L86) | `def load_existing_vectorstore(self)` |
| `ollama_llm` | method | [`lazy_sentinel4.py:99`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L99) | `def ollama_llm(self, question, context)` |
| `on_created` | method | [`lazy_sentinel4.py:314`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L314) | `def on_created(self, event)` |
| `on_modified` | method | [`lazy_sentinel4.py:326`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L326) | `def on_modified(self, event)` |
| `parse_deepseek_response` | method | [`lazy_sentinel4.py:376`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L376) | `def parse_deepseek_response(self, response_text)` |
| `postcmd` | method | [`lazy_sentinel4.py:567`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L567) | `def postcmd(self, stop, line)` |
| `process_file` | method | [`lazy_sentinel4.py:420`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L420) | `def process_file(self, file_path)` |
| `process_file_to_rag` | method | [`lazy_sentinel4.py:113`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L113) | `def process_file_to_rag(self, file_path)` |
| `query_rag` | method | [`lazy_sentinel4.py:153`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L153) | `def query_rag(self, question)` |
| `sanitize_content` | function | [`lazy_sentinel4.py:45`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L45) | `def sanitize_content(text)` |
| `save_to_db` | method | [`lazy_sentinel4.py:286`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L286) | `def save_to_db(self, db)` |
| `select_relevant_chunk` | method | [`lazy_sentinel4.py:362`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L362) | `def select_relevant_chunk(self, file_content, chunks)` |
| `show_popup` | method | [`lazy_sentinel4.py:402`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L402) | `def show_popup(self, file_name, relevant_info, commands, details)` |
| `stop` | method | [`lazy_sentinel4.py:536`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L536) | `def stop(self)` |
| `to_dict` | method | [`lazy_sentinel4.py:278`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazy_sentinel4.py#L278) | `def to_dict(self)` |
| `CustomDNSResolver` | class | [`lazyc2.py:1829`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1829) | `class CustomDNSResolver(BaseResolver)` |
| `Handler` | class | [`lazyc2.py:728`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L728) | `class Handler(FileSystemEventHandler)` |
| `User` | class | [`lazyc2.py:3141`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3141) | `class User(UserMixin)` |
| `_JsonLogFormatter` | class | [`lazyc2.py:441`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L441) | `class _JsonLogFormatter(Formatter)` |
| `_LazyShellProxy` | class | [`lazyc2.py:2798`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2798) | `class _LazyShellProxy` |
| `__getattr__` | function | [`lazyc2.py:2778`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2778) | `def __getattr__(name)` |
| `__getattr__` | method | [`lazyc2.py:2810`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2810) | `def __getattr__(self, name)` |
| `__init__` | method | [`lazyc2.py:3142`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3142) | `def __init__(self, user_data)` |
| `__setattr__` | method | [`lazyc2.py:2814`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2814) | `def __setattr__(self, name, value)` |
| `_add_security_headers` | function | [`lazyc2.py:2641`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2641) | `def _add_security_headers(response)` |
| `_api_data_inner` | function | [`lazyc2.py:4545`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4545) | `def _api_data_inner()` |
| `_append_beacon_record` | function | [`lazyc2.py:1361`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1361) | `def _append_beacon_record(record)` |
| `_beacon_records_path` | function | [`lazyc2.py:1253`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1253) | `def _beacon_records_path(client_id)` |
| `_bg_cred_reuse` | function | [`lazyc2.py:3902`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3902) | `def _bg_cred_reuse(_ip)` |
| `_bootstrap_initial_admin` | function | [`lazyc2.py:2865`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2865) | `def _bootstrap_initial_admin()` |
| `_build_privesc_command` | function | [`lazyc2.py:3488`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3488) | `def _build_privesc_command(platform)` |
| `_complete_mfa_login` | function | [`lazyc2.py:6195`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6195) | `def _complete_mfa_login()` |
| `_enforce_https_redirect` | function | [`lazyc2.py:2531`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2531) | `def _enforce_https_redirect()` |
| `_enforce_mfa_verified` | function | [`lazyc2.py:2607`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2607) | `def _enforce_mfa_verified()` |
| `_enforce_password_rotation` | function | [`lazyc2.py:2551`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2551) | `def _enforce_password_rotation()` |
| `_engage_publish` | function | [`lazyc2.py:3676`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3676) | `def _engage_publish(_cid, _ip, _host, _user, _platform)` |
| `_enqueue_malleable_command` | function | [`lazyc2.py:1333`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1333) | `def _enqueue_malleable_command(client_id, command)` |
| `_env_tag` | function | [`lazyc2.py:192`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L192) | `def _env_tag()` |
| `_events` | function | [`lazyc2.py:7506`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7506) | `def _events()` |
| `_extract_first_ip` | function | [`lazyc2.py:3732`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3732) | `def _extract_first_ip(raw)` |
| `_get_rbac_user_obj` | function | [`lazyc2.py:3154`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3154) | `def _get_rbac_user_obj(flask_user)` |
| `_group_tasks_for_display` | function | [`lazyc2.py:5497`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5497) | `def _group_tasks_for_display(tasks)` |
| `_handle_404` | function | [`lazyc2.py:2708`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2708) | `def _handle_404(_error)` |
| `_handle_405` | function | [`lazyc2.py:2713`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2713) | `def _handle_405(_error)` |
| `_handle_exception` | function | [`lazyc2.py:2718`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2718) | `def _handle_exception(error)` |
| `_ingest_beacon` | function | [`lazyc2.py:3963`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3963) | `def _ingest_beacon(_ips, _host, _cmd, _out, _user)` |
| `_init_shell` | function | [`lazyc2.py:2751`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2751) | `def _init_shell()` |
| `_is_unspecified_bind_literal` | function | [`lazyc2.py:279`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L279) | `def _is_unspecified_bind_literal(address)` |
| `_is_valid_credential` | function | [`lazyc2.py:3745`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3745) | `def _is_valid_credential(value)` |
| `_listen_address` | function | [`lazyc2.py:252`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L252) | `def _listen_address()` |
| `_load_malleable_recon_state` | function | [`lazyc2.py:1291`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1291) | `def _load_malleable_recon_state(client_id)` |
| `_load_or_create_secret_key` | function | [`lazyc2.py:2661`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2661) | `def _load_or_create_secret_key()` |
| `_load_reverse_shell_password` | function | [`lazyc2.py:5084`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5084) | `def _load_reverse_shell_password(secret_path)` |
| `_log_dns_bind_failure` | function | [`lazyc2.py:1895`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1895) | `def _log_dns_bind_failure(address, error_number)` |
| `_malleable_recon_state_dir` | function | [`lazyc2.py:1263`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1263) | `def _malleable_recon_state_dir(client_id)` |
| `_metrics_before_request` | function | [`lazyc2.py:2525`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2525) | `def _metrics_before_request()` |
| `_mfa_challenge_pending` | function | [`lazyc2.py:2589`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2589) | `def _mfa_challenge_pending()` |
| `_mfa_exempt_endpoint` | function | [`lazyc2.py:2582`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2582) | `def _mfa_exempt_endpoint(endpoint)` |
| `_normalise_platform` | function | [`lazyc2.py:3774`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3774) | `def _normalise_platform(raw_platform)` |
| `_normalize_task_title` | function | [`lazyc2.py:5490`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5490) | `def _normalize_task_title(title)` |
| `_persist_bootstrap_password` | function | [`lazyc2.py:2845`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2845) | `def _persist_bootstrap_password(prefix, password)` |
| `_probe_bind` | function | [`lazyc2.py:331`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L331) | `def _probe_bind(address, port, sock_type)` |
| `_queue_beacon_cmd` | function | [`lazyc2.py:3785`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3785) | `def _queue_beacon_cmd(action, ctx)` |
| `_read_beacon_records` | function | [`lazyc2.py:1391`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1391) | `def _read_beacon_records(client_id)` |
| `_render_enhanced_report` | function | [`lazyc2.py:6852`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6852) | `def _render_enhanced_report()` |
| `_render_legacy_report` | function | [`lazyc2.py:6872`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6872) | `def _render_legacy_report()` |
| `_resolve_bind_address` | function | [`lazyc2.py:376`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L376) | `def _resolve_bind_address(preferred, port, sock_type)` |
| `_resolve_reverse_shell_password` | function | [`lazyc2.py:5098`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5098) | `def _resolve_reverse_shell_password()` |
| `_resolve_secure_template_path` | function | [`lazyc2.py:4210`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4210) | `def _resolve_secure_template_path(template_name)` |
| `_resolve_within` | function | [`lazyc2.py:629`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L629) | `def _resolve_within(allowed_base, name)` |
| `_sanitize_command_output` | function | [`lazyc2.py:559`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L559) | `def _sanitize_command_output(value)` |
| `_sanitize_csv_field` | function | [`lazyc2.py:1210`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1210) | `def _sanitize_csv_field(value, maxlen)` |
| `_sanitize_html` | function | [`lazyc2.py:1173`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1173) | `def _sanitize_html(raw_html)` |
| `_save_malleable_recon_state` | function | [`lazyc2.py:1312`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1312) | `def _save_malleable_recon_state(client_id, state)` |
| `_seal_reverse_shell_password` | function | [`lazyc2.py:5070`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5070) | `def _seal_reverse_shell_password(plaintext)` |
| `_secure_command_queue_path` | function | [`lazyc2.py:1223`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1223) | `def _secure_command_queue_path(client_id)` |
| `_select_specific_bind_address` | function | [`lazyc2.py:298`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L298) | `def _select_specific_bind_address(candidate)` |
| `_target` | method | [`lazyc2.py:2806`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2806) | `def _target(self)` |
| `_try_copy_privesc_tool` | function | [`lazyc2.py:3468`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3468) | `def _try_copy_privesc_tool(platform)` |
| `add_dynamic_data` | function | [`lazyc2.py:2205`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2205) | `def add_dynamic_data(data)` |
| `admin_create_tenant` | function | [`lazyc2.py:6317`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6317) | `def admin_create_tenant()` |
| `admin_delete_user` | function | [`lazyc2.py:6278`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6278) | `def admin_delete_user(user_id)` |
| `admin_reset_mfa` | function | [`lazyc2.py:6266`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6266) | `def admin_reset_mfa(user_id)` |
| `admin_set_role` | function | [`lazyc2.py:6244`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6244) | `def admin_set_role(user_id)` |
| `admin_switch_tenant` | function | [`lazyc2.py:6337`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6337) | `def admin_switch_tenant(tenant_id)` |
| `admin_tenants` | function | [`lazyc2.py:6296`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6296) | `def admin_tenants()` |
| `admin_users` | function | [`lazyc2.py:6229`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6229) | `def admin_users()` |
| `adversary` | function | [`lazyc2.py:5316`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5316) | `def adversary()` |
| `aicmd` | function | [`lazyc2.py:1640`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1640) | `def aicmd(cmd)` |
| `aicmd_deepseek` | function | [`lazyc2.py:1526`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1526) | `def aicmd_deepseek(cmd)` |
| `aicmd_view` | function | [`lazyc2.py:5761`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5761) | `def aicmd_view()` |
| `analyze_behavioral_data` | function | [`lazyc2.py:2459`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2459) | `def analyze_behavioral_data(behavioral_events)` |
| `analyze_campaign_progress` | function | [`lazyc2.py:2487`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2487) | `def analyze_campaign_progress(campaign_id, events)` |
| `api_attack_bundle` | function | [`lazyc2.py:7772`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7772) | `def api_attack_bundle()` |
| `api_attack_graph` | function | [`lazyc2.py:7720`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7720) | `def api_attack_graph()` |
| `api_beacon_results` | function | [`lazyc2.py:6837`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6837) | `def api_beacon_results(client_id)` |
| `api_dashboard` | function | [`lazyc2.py:8350`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8350) | `def api_dashboard()` |
| `api_data` | function | [`lazyc2.py:4522`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4522) | `def api_data()` |
| `api_guard_audit` | function | [`lazyc2.py:7574`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7574) | `def api_guard_audit()` |
| `api_intel_bundle` | function | [`lazyc2.py:7687`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7687) | `def api_intel_bundle()` |
| `api_intel_graph` | function | [`lazyc2.py:7403`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7403) | `def api_intel_graph()` |
| `api_killchain` | function | [`lazyc2.py:6806`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6806) | `def api_killchain()` |
| `api_lazy_mentions` | function | [`lazyc2.py:7651`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7651) | `def api_lazy_mentions()` |
| `api_listeners` | function | [`lazyc2.py:8420`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8420) | `def api_listeners()` |
| `api_listeners_create` | function | [`lazyc2.py:8427`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8427) | `def api_listeners_create()` |
| `api_listeners_delete` | function | [`lazyc2.py:8459`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8459) | `def api_listeners_delete(listener_id)` |
| `api_listeners_start` | function | [`lazyc2.py:8443`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8443) | `def api_listeners_start(listener_id)` |
| `api_listeners_stop` | function | [`lazyc2.py:8451`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8451) | `def api_listeners_stop(listener_id)` |
| `api_loop_broadcast` | function | [`lazyc2.py:7531`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7531) | `def api_loop_broadcast()` |
| `api_loop_broadcast_stream` | function | [`lazyc2.py:7473`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7473) | `def api_loop_broadcast_stream()` |
| `api_loop_graph` | function | [`lazyc2.py:7620`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7620) | `def api_loop_graph()` |
| `api_surface_live` | function | [`lazyc2.py:7313`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7313) | `def api_surface_live()` |
| `attack3d_view` | function | [`lazyc2.py:7369`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7369) | `def attack3d_view()` |
| `attack_bundle_view` | function | [`lazyc2.py:7388`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7388) | `def attack_bundle_view()` |
| `aumentar_elo` | function | [`lazyc2.py:1112`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1112) | `def aumentar_elo(user_id, cantidad)` |
| `aumentar_elo_route` | function | [`lazyc2.py:6458`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6458) | `def aumentar_elo_route(user_id)` |
| `authenticate` | function | [`lazyc2.py:1464`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1464) | `def authenticate()` |
| `banners` | function | [`lazyc2.py:6474`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6474) | `def banners()` |
| `broadcast_view` | function | [`lazyc2.py:7459`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7459) | `def broadcast_view()` |
| `campaign_report` | function | [`lazyc2.py:7998`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7998) | `def campaign_report(campaign_id)` |
| `capture_audio` | function | [`lazyc2.py:7274`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7274) | `def capture_audio()` |
| `capture_image` | function | [`lazyc2.py:7248`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7248) | `def capture_image()` |
| `change_password` | function | [`lazyc2.py:6392`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6392) | `def change_password()` |
| `chatbot` | function | [`lazyc2.py:5194`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5194) | `def chatbot()` |
| `check_auth` | function | [`lazyc2.py:1449`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1449) | `def check_auth(username, password)` |
| `clean_expired_tokens` | function | [`lazyc2.py:610`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L610) | `def clean_expired_tokens()` |
| `clean_json` | function | [`lazyc2.py:618`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L618) | `def clean_json(text)` |
| `compliance_add_evidence` | function | [`lazyc2.py:6635`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6635) | `def compliance_add_evidence()` |
| `compliance_dashboard` | function | [`lazyc2.py:6583`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6583) | `def compliance_dashboard()` |
| `compliance_export` | function | [`lazyc2.py:6685`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6685) | `def compliance_export(format)` |
| `compliance_report` | function | [`lazyc2.py:6605`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6605) | `def compliance_report()` |
| `compliance_verify_evidence` | function | [`lazyc2.py:6671`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6671) | `def compliance_verify_evidence()` |
| `connect` | function | [`lazyc2.py:6937`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6937) | `def connect()` |
| `create_campaign` | function | [`lazyc2.py:7882`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7882) | `def create_campaign()` |
| `create_cves` | function | [`lazyc2.py:1064`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1064) | `def create_cves()` |
| `create_multivector_campaign` | function | [`lazyc2.py:8127`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8127) | `def create_multivector_campaign()` |
| `create_report` | function | [`lazyc2.py:1083`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1083) | `def create_report()` |
| `create_route` | function | [`lazyc2.py:4277`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4277) | `def create_route()` |
| `create_short_url` | function | [`lazyc2.py:4684`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4684) | `def create_short_url()` |
| `create_tool` | function | [`lazyc2.py:5828`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5828) | `def create_tool()` |
| `csrf_protect` | function | [`lazyc2.py:1505`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1505) | `def csrf_protect(view)` |
| `csv_to_html` | function | [`lazyc2.py:5348`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5348) | `def csv_to_html()` |
| `cve` | function | [`lazyc2.py:5570`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5570) | `def cve(cve_id)` |
| `cves` | function | [`lazyc2.py:5544`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5544) | `def cves()` |
| `datetime_now_iso` | function | [`lazyc2.py:1218`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1218) | `def datetime_now_iso()` |
| `decorated` | function | [`lazyc2.py:1483`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1483) | `def decorated()` |
| `decorated` | function | [`lazyc2.py:1496`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1496) | `def decorated()` |
| `decorated` | function | [`lazyc2.py:2627`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2627) | `def decorated()` |
| `decoy` | function | [`lazyc2.py:2017`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2017) | `def decoy()` |
| `decrypt_data` | function | [`lazyc2.py:2064`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2064) | `def decrypt_data(encrypted_data, is_file)` |
| `delete_tool` | function | [`lazyc2.py:5934`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5934) | `def delete_tool(toolname)` |
| `download_file` | function | [`lazyc2.py:4148`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4148) | `def download_file()` |
| `download_files` | function | [`lazyc2.py:4812`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4812) | `def download_files(filename)` |
| `dynamic_route` | function | [`lazyc2.py:4346`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4346) | `def dynamic_route(route_path, data)` |
| `edit_cve` | function | [`lazyc2.py:5585`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5585) | `def edit_cve(cve_id)` |
| `edit_event` | function | [`lazyc2.py:5684`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5684) | `def edit_event(event_name)` |
| `edit_notes` | function | [`lazyc2.py:5619`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5619) | `def edit_notes()` |
| `edit_task` | function | [`lazyc2.py:5510`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5510) | `def edit_task(task_id)` |
| `encrypt_data` | function | [`lazyc2.py:2055`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2055) | `def encrypt_data(data)` |
| `ensure_sessions_dir` | function | [`lazyc2.py:471`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L471) | `def ensure_sessions_dir()` |
| `escape_js` | function | [`lazyc2.py:1148`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1148) | `def escape_js(s)` |
| `escape_js_string` | function | [`lazyc2.py:1437`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1437) | `def escape_js_string(value)` |
| `execute_command` | function | [`lazyc2.py:1800`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1800) | `def execute_command(command)` |
| `extract_attack_vectors` | function | [`lazyc2.py:855`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L855) | `def extract_attack_vectors(nodes, edges)` |
| `favicon` | function | [`lazyc2.py:4460`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4460) | `def favicon()` |
| `format` | method | [`lazyc2.py:444`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L444) | `def format(self, record)` |
| `fromjson` | function | [`lazyc2.py:772`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L772) | `def fromjson(value)` |
| `generalbot` | function | [`lazyc2.py:5332`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5332) | `def generalbot()` |
| `get_client_ip` | function | [`lazyc2.py:2227`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2227) | `def get_client_ip()` |
| `get_config` | function | [`lazyc2.py:7229`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7229) | `def get_config()` |
| `get_connected_clients` | function | [`lazyc2.py:6555`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6555) | `def get_connected_clients()` |
| `get_data` | function | [`lazyc2.py:7802`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7802) | `def get_data()` |
| `get_discovered_hosts` | function | [`lazyc2.py:2100`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2100) | `def get_discovered_hosts()` |
| `get_event_config` | function | [`lazyc2.py:5719`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5719) | `def get_event_config()` |
| `get_event_config_view` | function | [`lazyc2.py:5726`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5726) | `def get_event_config_view()` |
| `get_events` | function | [`lazyc2.py:5786`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5786) | `def get_events()` |
| `get_karma_name` | function | [`lazyc2.py:755`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L755) | `def get_karma_name(elo)` |
| `get_local_ip_addresses` | function | [`lazyc2.py:2150`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2150) | `def get_local_ip_addresses()` |
| `get_notes` | function | [`lazyc2.py:5637`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5637) | `def get_notes()` |
| `get_output` | function | [`lazyc2.py:5027`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5027) | `def get_output()` |
| `get_request_details` | function | [`lazyc2.py:2236`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2236) | `def get_request_details()` |
| `get_results` | function | [`lazyc2.py:5063`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5063) | `def get_results()` |
| `get_safe_file_path` | function | [`lazyc2.py:2389`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2389) | `def get_safe_file_path(user_path)` |
| `get_tasks` | function | [`lazyc2.py:5471`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5471) | `def get_tasks()` |
| `graph` | function | [`lazyc2.py:5447`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5447) | `def graph()` |
| `handle_client` | function | [`lazyc2.py:1998`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1998) | `def handle_client(client_socket, remote_host, remote_port)` |
| `handle_input` | function | [`lazyc2.py:7039`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7039) | `def handle_input(data)` |
| `health_check` | function | [`lazyc2.py:8304`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L8304) | `def health_check()` |
| `implants_check` | function | [`lazyc2.py:838`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L838) | `def implants_check()` |
| `index` | function | [`lazyc2.py:3224`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3224) | `def index()` |
| `intel_bundle_view` | function | [`lazyc2.py:7354`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7354) | `def intel_bundle_view()` |
| `intel_view` | function | [`lazyc2.py:7335`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7335) | `def intel_view()` |
| `internal_server_error` | function | [`lazyc2.py:7220`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7220) | `def internal_server_error(e)` |
| `is_binary` | function | [`lazyc2.py:569`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L569) | `def is_binary(safe_filename)` |
| `is_insecure_credential` | function | [`lazyc2.py:204`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L204) | `def is_insecure_credential(user, pwd)` |
| `is_safe_template_path` | function | [`lazyc2.py:529`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L529) | `def is_safe_template_path(template_path, template_name)` |
| `is_valid_data` | function | [`lazyc2.py:4370`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4370) | `def is_valid_data(data)` |
| `is_valid_route_path` | function | [`lazyc2.py:4363`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4363) | `def is_valid_route_path(route_path)` |
| `is_valid_template_name` | function | [`lazyc2.py:4380`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4380) | `def is_valid_template_name(template_name)` |
| `is_valid_url` | function | [`lazyc2.py:2381`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2381) | `def is_valid_url(url)` |
| `issue_command` | function | [`lazyc2.py:4097`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4097) | `def issue_command()` |
| `killchain_view` | function | [`lazyc2.py:6776`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6776) | `def killchain_view()` |
| `lazybot` | function | [`lazyc2.py:6566`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6566) | `def lazybot()` |
| `lazyphishingai` | function | [`lazyc2.py:7960`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7960) | `def lazyphishingai()` |
| `lazyreport` | function | [`lazyc2.py:6715`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6715) | `def lazyreport()` |
| `lazyreport_view` | function | [`lazyc2.py:6770`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6770) | `def lazyreport_view()` |
| `list_campaigns` | function | [`lazyc2.py:7869`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7869) | `def list_campaigns()` |
| `list_tools` | function | [`lazyc2.py:5818`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L5818) | `def list_tools()` |
| `listener` | function | [`lazyc2.py:6946`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6946) | `def listener()` |
| `listener_command` | function | [`lazyc2.py:7064`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L7064) | `def listener_command(msg)` |
| `listener_connect` | function | [`lazyc2.py:6956`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6956) | `def listener_connect()` |
| `listener_disconnect` | function | [`lazyc2.py:6967`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6967) | `def listener_disconnect()` |
| `load_banners` | function | [`lazyc2.py:786`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L786) | `def load_banners()` |
| `load_cves` | function | [`lazyc2.py:1070`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1070) | `def load_cves()` |
| `load_data` | function | [`lazyc2.py:3185`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3185) | `def load_data()` |
| `load_event_config` | function | [`lazyc2.py:812`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L812) | `def load_event_config()` |
| `load_implant_config` | function | [`lazyc2.py:2341`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2341) | `def load_implant_config(implante)` |
| `load_mitre_data` | function | [`lazyc2.py:806`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L806) | `def load_mitre_data()` |
| `load_note` | function | [`lazyc2.py:1094`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1094) | `def load_note()` |
| `load_notifications` | function | [`lazyc2.py:820`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L820) | `def load_notifications()` |
| `load_routes` | function | [`lazyc2.py:482`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L482) | `def load_routes()` |
| `load_short_urls` | function | [`lazyc2.py:2351`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L2351) | `def load_short_urls()` |
| `load_tasks` | function | [`lazyc2.py:1056`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1056) | `def load_tasks()` |
| `load_user` | function | [`lazyc2.py:3202`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3202) | `def load_user(user_id)` |
| `load_users` | function | [`lazyc2.py:3164`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L3164) | `def load_users()` |
| `load_yaml_safely` | function | [`lazyc2.py:646`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L646) | `def load_yaml_safely(file_path)` |
| `log` | function | [`lazyc2.py:4442`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L4442) | `def log(data)` |
| `login` | function | [`lazyc2.py:6028`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6028) | `def login()` |
| `logout` | function | [`lazyc2.py:6376`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L6376) | `def logout()` |
| `make_serializable` | function | [`lazyc2.py:1200`](https://github.com/grisuno/LazyOwn/blob/d752caa6305d78ef9bc45c3359e0706b20053430/lazyc2.py#L1200) | `def make_serializable(data)` |

Next: [SYMBOLS_p9.md](Agent-SYMBOLS_p9)
