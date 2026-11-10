# API (page 21 of 28)
Previous: [API_p20.md](Agent-API_p20)

## modules/yara_scanner.py
Imported by: [`cli/commands/postexp_migrated.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/postexp_migrated.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/intelligence_engine.py)
- `YaraScanner.__init__` (method) [`modules/yara_scanner.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L31) `def __init__(self, rules_dir, auto_compile)`
- `YaraScanner.ensure_directory` (method) [`modules/yara_scanner.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L41) `def ensure_directory(self)` -- Create the YARA rules directory if it does not exist.
- `YaraScanner.compile_all` (method) [`modules/yara_scanner.py:54`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L54) `def compile_all(self)` -- Compile all .yar files in the rules directory.
- `YaraScanner.scan_file` (method) [`modules/yara_scanner.py:98`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L98) `def scan_file(self, filepath, timeout)` -- Scan a single file with all compiled YARA rules.
- `target` (function) [`modules/yara_scanner.py:137`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L137) `def target()`
- `YaraScanner.scan_directory` (method) [`modules/yara_scanner.py:187`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L187) `def scan_directory(self, directory, recursive, extensions, max_files)` -- Scan all files in a directory recursively.
- `YaraScanner.add_rule` (method) [`modules/yara_scanner.py:258`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L258) `def add_rule(self, name, content)` -- Add a new YARA rule to the rules directory.
- `YaraScanner.list_rules` (method) [`modules/yara_scanner.py:277`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L277) `def list_rules(self)` -- List all YARA rules in the rules directory.
- `YaraScanner.download_community_rules` (method) [`modules/yara_scanner.py:300`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L300) `def download_community_rules(self)` -- Attempt to download community YARA rules from popular repositories.
- `YaraScanner.ioc_scan` (method) [`modules/yara_scanner.py:328`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L328) `def ioc_scan(self, target_path, iocs)` -- Scan for IOCs (hashes, strings, registry keys) in a file/directory.
- `create_default_rules` (function) [`modules/yara_scanner.py:371`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/yara_scanner.py#L371) `def create_default_rules()` -- Create a set of default YARA rules for common threats.

## plugins/generate_c_reverse_shell.lua
- `generate_c_reverse_shell` (function) [`plugins/generate_c_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_c_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_c_reverse_shell.lua:108`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_c_reverse_shell.lua#L108)

## plugins/generate_cleanup_commands.lua
- `generate_cleanup_commands` (function) [`plugins/generate_cleanup_commands.lua:3`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_cleanup_commands.lua#L3)

## plugins/generate_html_payload.lua
- `generate_html_payload` (function) [`plugins/generate_html_payload.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_html_payload.lua#L1)

## plugins/generate_lateral_command.lua
- `generate_lateral_command` (function) [`plugins/generate_lateral_command.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lateral_command.lua#L4)

## plugins/generate_linux_asm_reverse_shell.lua
- `generate_linux_asm_reverse_shell` (function) [`plugins/generate_linux_asm_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_asm_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_linux_asm_reverse_shell.lua:121`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_asm_reverse_shell.lua#L121)

## plugins/generate_linux_raw_shellcode.lua
- `generate_linux_raw_shellcode` (function) [`plugins/generate_linux_raw_shellcode.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_linux_raw_shellcode.lua#L1)

## plugins/generate_lolbird.lua
- `write_file` (function) [`plugins/generate_lolbird.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L4)
- `read_file` (function) [`plugins/generate_lolbird.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L12)
- `xor_hex_string` (function) [`plugins/generate_lolbird.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L21)
- `xor_string` (function) [`plugins/generate_lolbird.lua:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L31)
- `generate_lolbird_ps1` (function) [`plugins/generate_lolbird.lua:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L44)
- `Xor` (function) [`plugins/generate_lolbird.lua:64`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_lolbird.lua#L64)

## plugins/generate_msfvenom_loader.lua
- `execute_command_to_file` (function) [`plugins/generate_msfvenom_loader.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L2)
- `read_file` (function) [`plugins/generate_msfvenom_loader.lua:7`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L7)
- `hex_to_nasm` (function) [`plugins/generate_msfvenom_loader.lua:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L18)
- `generate_loader` (function) [`plugins/generate_msfvenom_loader.lua:49`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L49)
- `generate_msfvenom_loader` (function) [`plugins/generate_msfvenom_loader.lua:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader.lua#L104)

## plugins/generate_msfvenom_loader_windows.lua
- `generate_msfvenom_loader_windows` (function) [`plugins/generate_msfvenom_loader_windows.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_msfvenom_loader_windows.lua#L2)

## plugins/generate_reverse_shell.lua
- `generate_reverse_shell` (function) [`plugins/generate_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_reverse_shell.lua#L1)

## plugins/generate_stub.lua
- `write_file` (function) [`plugins/generate_stub.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L4)
- `read_file` (function) [`plugins/generate_stub.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L12)
- `xor_data` (function) [`plugins/generate_stub.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L21)
- `xor_string` (function) [`plugins/generate_stub.lua:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L30)
- `generate_stub_ps1` (function) [`plugins/generate_stub.lua:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/generate_stub.lua#L43)

## plugins/init_plugins.lua
- `load_plugin` (function) [`plugins/init_plugins.lua:6`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/init_plugins.lua#L6)

## plugins/kerberos_harvest.lua
- `kerberos_harvest` (function) [`plugins/kerberos_harvest.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/kerberos_harvest.lua#L1)

## plugins/lolbas_certutil_download_exec.lua
- `write_file` (function) [`plugins/lolbas_certutil_download_exec.lua:5`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L5)
- `read_file` (function) [`plugins/lolbas_certutil_download_exec.lua:13`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L13)
- `xor_data` (function) [`plugins/lolbas_certutil_download_exec.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_download_exec.lua#L21)

## plugins/lolbas_certutil_exe.lua
- `run_msfvenom` (function) [`plugins/lolbas_certutil_exe.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_certutil_exe.lua#L2)

## plugins/lolbas_wmic_xsl_execution.lua
- `write_file` (function) [`plugins/lolbas_wmic_xsl_execution.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/lolbas_wmic_xsl_execution.lua#L4)

## plugins/parse_nmap_with_xmlstarlet.lua
- `parse_nmap_with_xmlstarlet` (function) [`plugins/parse_nmap_with_xmlstarlet.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/parse_nmap_with_xmlstarlet.lua#L1)

## plugins/run_nuclei_on_nmap_files.lua
- `run_nuclei_on_nmap_files` (function) [`plugins/run_nuclei_on_nmap_files.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/run_nuclei_on_nmap_files.lua#L1)

## plugins/run_python_rev_c2.lua
- `run_python_rev_c2` (function) [`plugins/run_python_rev_c2.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/run_python_rev_c2.lua#L2)

## plugins/rundll32_sct_from_url.lua
- `write_file` (function) [`plugins/rundll32_sct_from_url.lua:4`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L4)
- `read_file` (function) [`plugins/rundll32_sct_from_url.lua:12`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L12)
- `base64_encode` (function) [`plugins/rundll32_sct_from_url.lua:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L22)
- `generate_sct` (function) [`plugins/rundll32_sct_from_url.lua:58`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/rundll32_sct_from_url.lua#L58)

## plugins/validate_shellcode.lua
- `hex_to_bytes` (function) [`plugins/validate_shellcode.lua:2`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L2)
- `esc_hex_to_bytes` (function) [`plugins/validate_shellcode.lua:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L21)
- `hex_list_to_byte_values` (function) [`plugins/validate_shellcode.lua:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L65)
- `validate_shellcode` (function) [`plugins/validate_shellcode.lua:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/validate_shellcode.lua#L81)

## plugins/visualize_network.lua
- `visualize_network` (function) [`plugins/visualize_network.lua:1`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/plugins/visualize_network.lua#L1)

## poc_tui/app.py
Depends on: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/containers.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/lazyown.py)
Imported by: [`poc_tui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/__main__.py), [`poc_tui/run.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/run.py), [`poc_tui/test_app.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/test_app.py)
- `ShellBackend.__init__` (method) [`poc_tui/app.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L47) `def __init__(self, base_dir)`
- `ShellBackend.import_shell_class` (method) [`poc_tui/app.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L53) `def import_shell_class(self)` -- Import LazyOwnShell in the main thread (required for signal handlers).
- `ShellBackend.start` (method) [`poc_tui/app.py:71`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L71) `def start(self)` -- Instantiate LazyOwnShell (must be called from main thread).
- `ShellBackend.run` (method) [`poc_tui/app.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L83) `def run(self, cmd)` -- Execute a command and return its captured output.
- `ShellBackend.get_commands` (method) [`poc_tui/app.py:106`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L106) `def get_commands(self)` -- Return {command_name: help_text} from the live shell.
- `ShellBackend.get_aliases` (method) [`poc_tui/app.py:119`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L119) `def get_aliases(self)`
- `ShellBackend.stop` (method) [`poc_tui/app.py:124`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L124) `def stop(self)`
- `DashboardPanel.__init__` (method) [`poc_tui/app.py:140`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L140) `def __init__(self, base_dir)`
- `DashboardPanel.compose` (method) [`poc_tui/app.py:144`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L144) `def compose(self)`
- `DashboardPanel.refresh_data` (method) [`poc_tui/app.py:165`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L165) `def refresh_data(self, backend, cmd_count)` -- Pull latest state from the LIVE shell params (not stale disk file).
- `PluginBrowser.__init__` (method) [`poc_tui/app.py:198`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L198) `def __init__(self)`
- `PluginBrowser.compose` (method) [`poc_tui/app.py:201`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L201) `def compose(self)`
- `PluginBrowser.update_commands` (method) [`poc_tui/app.py:207`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L207) `def update_commands(self, commands)`
- `OutputPanel.__init__` (method) [`poc_tui/app.py:248`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L248) `def __init__(self)`
- `OutputPanel.compose` (method) [`poc_tui/app.py:252`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L252) `def compose(self)`
- `OutputPanel.write_renderable` (method) [`poc_tui/app.py:258`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L258) `def write_renderable(self, renderable)` -- Write a Rich renderable (no markup parsing applied).
- `OutputPanel.write_markup` (method) [`poc_tui/app.py:263`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L263) `def write_markup(self, text)` -- Write a trusted internal string with Rich markup.
- `OutputPanel.append_command` (method) [`poc_tui/app.py:268`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L268) `def append_command(self, cmd)`
- `OutputPanel.append_result` (method) [`poc_tui/app.py:273`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L273) `def append_result(self, text, success)` -- Write real shell output, converting ANSI — never markup-parsed.
- `OutputPanel.append_error` (method) [`poc_tui/app.py:283`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L283) `def append_error(self, text)` -- Write a TUI-side error message (plain, no markup from unsafe text).
- `OutputPanel.append_system` (method) [`poc_tui/app.py:287`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L287) `def append_system(self, text)` -- Write a TUI-side status message.
- `LazyOwnTUI.__init__` (method) [`poc_tui/app.py:394`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L394) `def __init__(self, base_dir)`
- `LazyOwnTUI.compose` (method) [`poc_tui/app.py:405`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L405) `def compose(self)`
- `LazyOwnTUI.on_mount` (method) [`poc_tui/app.py:418`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L418) `def on_mount(self)` -- Start the real cmd2 shell backend.
- `LazyOwnTUI.execute_command` (method) [`poc_tui/app.py:470`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L470) `def execute_command(self, cmd_str)` -- Send command to real cmd2 shell, display captured output.
- `LazyOwnTUI.action_clear_output` (method) [`poc_tui/app.py:539`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L539) `def action_clear_output(self)`
- `LazyOwnTUI.action_tab_complete` (method) [`poc_tui/app.py:544`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L544) `def action_tab_complete(self)`
- `LazyOwnTUI.action_toggle_sidebar` (method) [`poc_tui/app.py:549`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L549) `def action_toggle_sidebar(self)`
- `LazyOwnTUI.action_refresh_dashboard` (method) [`poc_tui/app.py:555`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L555) `def action_refresh_dashboard(self)`
- `LazyOwnTUI.action_quit` (method) [`poc_tui/app.py:561`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L561) `def action_quit(self)` -- Clean shutdown: drop the queue, stop the shell, exit the app.
- `LazyOwnTUI.on_command_submitted` (method) [`poc_tui/app.py:577`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L577) `def on_command_submitted(self, event)`
- `LazyOwnTUI.on_key` (method) [`poc_tui/app.py:586`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L586) `def on_key(self, event)`
- `main` (function) [`poc_tui/app.py:629`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py#L629) `def main()`

## poc_tui/config.py
Imported by: [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py)
- `PayloadConfig.reload` (method) [`poc_tui/config.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L21) `def reload(self)` -- Re-read payload.json from disk.
- `PayloadConfig.save` (method) [`poc_tui/config.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L28) `def save(self)` -- Persist current state back to payload.json.
- `PayloadConfig.get` (method) [`poc_tui/config.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L35) `def get(self, key, default)`
- `PayloadConfig.set` (method) [`poc_tui/config.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L38) `def set(self, key, value)`
- `PayloadConfig.keys` (method) [`poc_tui/config.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L41) `def keys(self)`
- `PayloadConfig.items` (method) [`poc_tui/config.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py#L44) `def items(self)`

## poc_tui/plugin_loader.py
Depends on: [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/config.py)
- `PluginLoader.__init__` (method) [`poc_tui/plugin_loader.py:91`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L91) `def __init__(self, config, base_dir)`
- `wrapper` (function) [`poc_tui/plugin_loader.py:117`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L117) `def wrapper(arg)`
- `PluginLoader.load_all` (method) [`poc_tui/plugin_loader.py:139`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L139) `def load_all(self)` -- Load yaml addons, lua plugins, and .tool files.
- `wrapper` (function) [`poc_tui/plugin_loader.py:172`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L172) `def wrapper(arg)`
- `wrapper` (function) [`poc_tui/plugin_loader.py:269`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L269) `def wrapper(arg)`
- `_LuaAppProxy.__init__` (method) [`poc_tui/plugin_loader.py:294`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L294) `def __init__(self, config)`
- `_LuaAppProxy.params` (method) [`poc_tui/plugin_loader.py:298`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L298) `def params(self)`
- `_LuaAppProxy.one_cmd` (method) [`poc_tui/plugin_loader.py:301`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/plugin_loader.py#L301) `def one_cmd(self, cmd)`

## poc_tui/run.py
Depends on: [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/app.py)
Imported by: [`static/hexabot/hexabot-spinner.js`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/static/hexabot/hexabot-spinner.js)
- `main` (function) [`poc_tui/run.py:9`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/poc_tui/run.py#L9) `def main()`

## readmeneitor.py
- `normalize_trailing_newline` (function) [`readmeneitor.py:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L74) `def normalize_trailing_newline(output_path)` -- Collapse a generated file tail to exactly one newline.
- `load_command_index` (function) [`readmeneitor.py:83`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L83) `def load_command_index(index_path)` -- Load and parse the command index JSON file.
- `build_command_map` (function) [`readmeneitor.py:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L104) `def build_command_map(index_data)` -- Build a lookup dict from command name to its metadata.
- `extract_docstrings_from_file` (function) [`readmeneitor.py:132`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L132) `def extract_docstrings_from_file(filepath)` -- Parse a single Python file with AST and extract docstrings of ``do_*`` methods.
- `extract_docstrings_from_dir` (function) [`readmeneitor.py:161`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L161) `def extract_docstrings_from_dir(dirpath)` -- Recursively scan a directory for Python files and extract all ``do_*`` docstrings.
- `group_commands_by_phase` (function) [`readmeneitor.py:187`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L187) `def group_commands_by_phase(cmd_map)` -- Group command names by their kill-chain phase.
- `extract_functions_from_file` (function) [`readmeneitor.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L209) `def extract_functions_from_file(filepath)` -- Parse a Python file with AST and extract docstrings of public functions.
- `write_utils_md` (function) [`readmeneitor.py:241`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L241) `def write_utils_md(functions, output_path)` -- Generate UTILS.md with a helper-function reference for `[`utils.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/utils.py)`.
- `write_commands_md` (function) [`readmeneitor.py:276`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L276) `def write_commands_md(cmd_map, docstrings, groups, output_path)` -- Generate COMMANDS.md with a table of contents and per-phase command reference.
- `convert_to_html` (function) [`readmeneitor.py:343`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L343) `def convert_to_html(md_path, html_path)` -- Convert the generated Markdown file to HTML using pandoc.
- `main` (function) [`readmeneitor.py:379`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/readmeneitor.py#L379) `def main()` -- Entry point: scan sources, load metadata, and generate reference docs.

## run_topoexploit_agent.sh
- `banner` (function) [`run_topoexploit_agent.sh:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/run_topoexploit_agent.sh#L29)
- `start_api` (function) [`run_topoexploit_agent.sh:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/run_topoexploit_agent.sh#L38)

## scripts/activate_migrations.py
- `find_migrated_sets` (function) [`scripts/activate_migrations.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L32) `def find_migrated_sets()` -- Return paths to all *_migrated.py files using PendingCommandSet.
- `extract_command_names` (function) [`scripts/activate_migrations.py:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L42) `def extract_command_names(migrated_path)` -- Extract do_* method names from a migrated CommandSet file.
- `find_in_lazyown` (function) [`scripts/activate_migrations.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L52) `def find_in_lazyown(command_names)` -- Return {name: (start_line, end_line)} for commands in lazyown.py.
- `remove_from_lazyown` (function) [`scripts/activate_migrations.py:62`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L62) `def remove_from_lazyown(locations, dry_run)` -- Remove the specified do_* methods from lazyown.py.
- `activate_migrated_file` (function) [`scripts/activate_migrations.py:75`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L75) `def activate_migrated_file(migrated_path, dry_run)` -- Change PendingCommandSet to LazyOwnCommandSet in the migrated file.
- `main` (function) [`scripts/activate_migrations.py:88`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/activate_migrations.py#L88) `def main()`

## scripts/backfill_addon_os_trigger.py
- `classify_os` (function) [`scripts/backfill_addon_os_trigger.py:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L104) `def classify_os(filename)` -- Return a MITRE-platform string for the addon based on filename.
- `known_trigger` (function) [`scripts/backfill_addon_os_trigger.py:121`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L121) `def known_trigger(name)` -- Return the curated trigger tuple for an addon, or ``()``.
- `render_trigger` (function) [`scripts/backfill_addon_os_trigger.py:127`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L127) `def render_trigger(trigger)` -- Render the trigger field as inline YAML matching the project style.
- `patch` (function) [`scripts/backfill_addon_os_trigger.py:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L141) `def patch(path)` -- Return the new file content with ``os`` and ``trigger`` inserted.
- `main` (function) [`scripts/backfill_addon_os_trigger.py:175`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/backfill_addon_os_trigger.py#L175) `def main()` -- Walk every addon and rewrite files that need backfilling.

## scripts/broadcom_wps_drive.sh
- `log` (function) [`scripts/broadcom_wps_drive.sh:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L53)
- `warn` (function) [`scripts/broadcom_wps_drive.sh:54`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L54)
- `die` (function) [`scripts/broadcom_wps_drive.sh:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L55)
- `usage` (function) [`scripts/broadcom_wps_drive.sh:57`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L57)
- `payload_value` (function) [`scripts/broadcom_wps_drive.sh:61`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L61)
- `parse_flags` (function) [`scripts/broadcom_wps_drive.sh:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L81)
- `detect_interface` (function) [`scripts/broadcom_wps_drive.sh:151`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L151)
- `is_wireless` (function) [`scripts/broadcom_wps_drive.sh:162`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L162)
- `apply_interface` (function) [`scripts/broadcom_wps_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L166)
- `resolve_interface` (function) [`scripts/broadcom_wps_drive.sh:170`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L170)
- `is_root` (function) [`scripts/broadcom_wps_drive.sh:190`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L190)
- `have_sudo` (function) [`scripts/broadcom_wps_drive.sh:194`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L194)
- `elevate` (function) [`scripts/broadcom_wps_drive.sh:200`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L200)
- `interface_mode` (function) [`scripts/broadcom_wps_drive.sh:210`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L210)
- `interface_up` (function) [`scripts/broadcom_wps_drive.sh:216`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L216)
- `python_bin` (function) [`scripts/broadcom_wps_drive.sh:227`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L227)
- `has_scapy` (function) [`scripts/broadcom_wps_drive.sh:231`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L231)
- `do_monitor` (function) [`scripts/broadcom_wps_drive.sh:235`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L235)
- `do_unmonitor` (function) [`scripts/broadcom_wps_drive.sh:247`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L247)
- `ensure_monitor_mode` (function) [`scripts/broadcom_wps_drive.sh:259`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L259)
- `run_fingerprint` (function) [`scripts/broadcom_wps_drive.sh:268`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L268)
- `run_yara` (function) [`scripts/broadcom_wps_drive.sh:308`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L308)
- `do_status` (function) [`scripts/broadcom_wps_drive.sh:325`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L325)
- `do_doctor` (function) [`scripts/broadcom_wps_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L348)
- `main` (function) [`scripts/broadcom_wps_drive.sh:404`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/broadcom_wps_drive.sh#L404)

## scripts/check_contract_manifest.py
Imported by: [`tests/test_contract_manifest.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_contract_manifest.py)
- `check_manifest` (function) [`scripts/check_contract_manifest.py:176`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L176) `def check_manifest(config)` -- Return the list of documented contracts that are missing on disk.
- `main` (function) [`scripts/check_contract_manifest.py:229`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/check_contract_manifest.py#L229) `def main(argv)` -- Run the manifest check and return the process exit code.

## scripts/devtools/command_audit.py
Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/lazyown.py)
- `argparser_commands` (function) [`scripts/devtools/command_audit.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L40) `def argparser_commands(config)` -- Return the command names decorated with ``@with_argparser``.
- `audit` (function) [`scripts/devtools/command_audit.py:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L65) `def audit(config)` -- Run the dispatch and parser audit.
- `main` (function) [`scripts/devtools/command_audit.py:105`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/command_audit.py#L105) `def main(argv)` -- Run the audit and return the process exit code.

## scripts/devtools/core_smoke.py
Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/hardening.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/payload_schema.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/db.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/killchain.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/payload_factory.py)
- `check_surfaces` (function) [`scripts/devtools/core_smoke.py:64`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L64) `def check_surfaces(config)` -- Return the dotted names that are missing from the imported modules.
- `check_calls` (function) [`scripts/devtools/core_smoke.py:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L81) `def check_calls()` -- Exercise a small safe subset of the public API.
- `main` (function) [`scripts/devtools/core_smoke.py:118`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/devtools/core_smoke.py#L118) `def main()` -- Run the smoke check and return the process exit code.

## scripts/dirtyinit_drive.sh
- `log` (function) [`scripts/dirtyinit_drive.sh:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L65)
- `warn` (function) [`scripts/dirtyinit_drive.sh:66`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L66)
- `die` (function) [`scripts/dirtyinit_drive.sh:67`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L67)
- `payload_value` (function) [`scripts/dirtyinit_drive.sh:69`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L69)
- `parse_flags` (function) [`scripts/dirtyinit_drive.sh:89`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L89)
- `require_adb` (function) [`scripts/dirtyinit_drive.sh:130`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L130)
- `require_device` (function) [`scripts/dirtyinit_drive.sh:134`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L134)
- `find_sdk` (function) [`scripts/dirtyinit_drive.sh:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L141)
- `find_ndk` (function) [`scripts/dirtyinit_drive.sh:152`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L152)
- `find_build_tools` (function) [`scripts/dirtyinit_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L166)
- `find_android_jar` (function) [`scripts/dirtyinit_drive.sh:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L173)
- `find_ndk_clang` (function) [`scripts/dirtyinit_drive.sh:185`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L185)
- `find_java_tool` (function) [`scripts/dirtyinit_drive.sh:201`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L201)
- `pack_apk` (function) [`scripts/dirtyinit_drive.sh:211`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L211)
- `compile_activity` (function) [`scripts/dirtyinit_drive.sh:255`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L255)
- `do_build` (function) [`scripts/dirtyinit_drive.sh:265`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L265)
- `do_install` (function) [`scripts/dirtyinit_drive.sh:329`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L329)
- `do_launch` (function) [`scripts/dirtyinit_drive.sh:340`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L340)
- `tap_button` (function) [`scripts/dirtyinit_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L348)
- `do_auto` (function) [`scripts/dirtyinit_drive.sh:382`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L382)
- `do_extract` (function) [`scripts/dirtyinit_drive.sh:393`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L393)
- `do_stage` (function) [`scripts/dirtyinit_drive.sh:402`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L402)
- `do_run` (function) [`scripts/dirtyinit_drive.sh:412`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L412)
- `do_logs` (function) [`scripts/dirtyinit_drive.sh:418`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L418)
- `do_status` (function) [`scripts/dirtyinit_drive.sh:423`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L423)
- `do_doctor` (function) [`scripts/dirtyinit_drive.sh:468`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L468)
- `do_help` (function) [`scripts/dirtyinit_drive.sh:525`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L525)
- `main` (function) [`scripts/dirtyinit_drive.sh:529`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/dirtyinit_drive.sh#L529)

## scripts/generate_sbom.py
- `parse_requirement` (function) [`scripts/generate_sbom.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L25) `def parse_requirement(line)` -- Split one requirements line into (name, pinned_version|None).
- `collect_components` (function) [`scripts/generate_sbom.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L37) `def collect_components(with_ml)` -- Parse requirements files into CycloneDX components, deduplicated.
- `project_version` (function) [`scripts/generate_sbom.py:68`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L68) `def project_version()` -- Read the package version from pyproject.toml.
- `build_sbom` (function) [`scripts/generate_sbom.py:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L74) `def build_sbom(with_ml)` -- Assemble the CycloneDX document.
- `main` (function) [`scripts/generate_sbom.py:92`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/generate_sbom.py#L92) `def main()` -- CLI entry point.

## scripts/journal.py
Imported by: [`scripts/read_journal.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/read_journal.py), [`tests/test_journal.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_journal.py)
- `JournalConfig.from_git_remote` (method) [`scripts/journal.py:71`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L71) `def from_git_remote(cls, remote, category)` -- Build a config from the ``origin`` remote of the current checkout.
- `Journal.repo_id` (method) [`scripts/journal.py:184`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L184) `def repo_id(self)` -- The GraphQL node id of the repository.
- `Journal.category_id` (method) [`scripts/journal.py:192`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L192) `def category_id(self)` -- The GraphQL node id of the journal category.
- `Journal.post` (method) [`scripts/journal.py:206`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L206) `def post(self, title, body)` -- Create a journal entry and return its number, url, and title.
- `Journal.entries` (method) [`scripts/journal.py:223`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L223) `def entries(self, limit)` -- Return the most recently updated journal entries.
- `main` (function) [`scripts/journal.py:264`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py#L264) `def main(argv)` -- Run the journal CLI and return the process exit code.

## scripts/lazy_llamacpp_serve.sh
- `healthy` (function) [`scripts/lazy_llamacpp_serve.sh:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_llamacpp_serve.sh#L33)

## scripts/lazy_llamacpp_setup.sh
- `ask` (function) [`scripts/lazy_llamacpp_setup.sh:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_llamacpp_setup.sh#L40)

## scripts/lazy_opencode_config.py
Imported by: [`skills/mcp_tools/opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/opencode_config.py)
- `patch_opencode` (function) [`scripts/lazy_opencode_config.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L46) `def patch_opencode(set_default, host)` -- Merge the llamacpp provider into the opencode config.
- `patch_hermes` (function) [`scripts/lazy_opencode_config.py:93`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L93) `def patch_hermes(host)` -- Point the hermes config at the local llama.cpp server.
- `main` (function) [`scripts/lazy_opencode_config.py:150`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py#L150) `def main(argv)` -- CLI entry: ``--target opencode|hermes|both [--set-default]``.

## scripts/mcp_call.py
- `_ToolAnswer.__init__` (method) [`scripts/mcp_call.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L46) `def __init__(self, text, is_error)`
- `main` (function) [`scripts/mcp_call.py:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mcp_call.py#L173) `def main(argv)` -- Parse the CLI, execute one MCP tool and print its answer.

## scripts/migrate_commandsets.py
- `merge_phase` (function) [`scripts/migrate_commandsets.py:117`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L117) `def merge_phase(phase, dry_run)` -- Merge one phase's migrated methods into its clean file.
- `main` (function) [`scripts/migrate_commandsets.py:158`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_commandsets.py#L158) `def main()`

## scripts/migrate_lazyown.py
Imported by: [`tests/test_migrate_lazyown_generator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_migrate_lazyown_generator.py)
- `extract_method` (function) [`scripts/migrate_lazyown.py:88`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L88) `def extract_method(source, node)` -- Return the raw source text of a function definition.
- `rewrite_globals` (function) [`scripts/migrate_lazyown.py:96`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L96) `def rewrite_globals(method_source)` -- Replace bare module-global names with ``self.params[...]``.
- `build_migrated_module` (function) [`scripts/migrate_lazyown.py:124`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L124) `def build_migrated_module(phase, category, methods)` -- Return the source text of a migrated ``CommandSet`` module.
- `main` (function) [`scripts/migrate_lazyown.py:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/migrate_lazyown.py#L173) `def main()`

## scripts/mutate.sh
- `runners` (function) [`scripts/mutate.sh:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L29)
- `changed_sources` (function) [`scripts/mutate.sh:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L33)
- `usage` (function) [`scripts/mutate.sh:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutate.sh#L40)

## scripts/mutation_gate.py
- `discover_runners` (function) [`scripts/mutation_gate.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L25) `def discover_runners()` -- Return sorted curated mutation runners.
- `run_runner` (function) [`scripts/mutation_gate.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L34) `def run_runner(path, timeout_s)` -- Execute one mutation runner.
- `main` (function) [`scripts/mutation_gate.py:63`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/mutation_gate.py#L63) `def main(argv)` -- Entry point for the mutation gate.

## scripts/publish_wiki.sh
- `log` (function) [`scripts/publish_wiki.sh:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L37)
- `fail` (function) [`scripts/publish_wiki.sh:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L38)
- `write_home` (function) [`scripts/publish_wiki.sh:58`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L58)
- `write_installation` (function) [`scripts/publish_wiki.sh:92`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L92)
- `write_c2_api` (function) [`scripts/publish_wiki.sh:150`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L150)
- `write_plugins` (function) [`scripts/publish_wiki.sh:174`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L174)
- `write_sidebar` (function) [`scripts/publish_wiki.sh:188`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L188)
- `write_footer` (function) [`scripts/publish_wiki.sh:207`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/publish_wiki.sh#L207)

## scripts/read_journal.py
Depends on: [`scripts/journal.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/journal.py)
- `main` (function) [`scripts/read_journal.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/read_journal.py#L29) `def main(argv)` -- Print the recent journal entries and return the process exit code.

## scripts/smoke_onboarding.sh
- `check` (function) [`scripts/smoke_onboarding.sh:8`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/smoke_onboarding.sh#L8)

## scripts/sync_doc_stats.py
- `canonical_command_count` (function) [`scripts/sync_doc_stats.py:87`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L87) `def canonical_command_count(root)` -- Read the canonical command count from the committed command index.
- `project_version` (function) [`scripts/sync_doc_stats.py:100`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L100) `def project_version(root)` -- Read the package version from pyproject.toml, ``0.0.0`` when absent.
- `measure_stats` (function) [`scripts/sync_doc_stats.py:109`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L109) `def measure_stats(root)` -- Measure every published count from the live tree.
- `render` (function) [`scripts/sync_doc_stats.py:136`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L136) `def render(template, stats)` -- Format one replacement template with the measured stats.
- `sync` (function) [`scripts/sync_doc_stats.py:141`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L141) `def sync(check, stats, root)` -- Apply or verify every replacement; return the list of stale spots.
- `main` (function) [`scripts/sync_doc_stats.py:165`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/sync_doc_stats.py#L165) `def main()` -- CLI entry point.

## scripts/top_tier_check.py
- `fail` (function) [`scripts/top_tier_check.py:23`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L23) `def fail(message)`
- `ok` (function) [`scripts/top_tier_check.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L28) `def ok(message)`
- `count_cli_commands` (function) [`scripts/top_tier_check.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L32) `def count_cli_commands()`
- `count_mcp_tools` (function) [`scripts/top_tier_check.py:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L43) `def count_mcp_tools()`
- `count_addons` (function) [`scripts/top_tier_check.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L48) `def count_addons()`
- `check_versions` (function) [`scripts/top_tier_check.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L52) `def check_versions()`
- `check_doc_counts` (function) [`scripts/top_tier_check.py:70`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L70) `def check_doc_counts(commands, mcp, addons)`
- `check_tracked_secrets` (function) [`scripts/top_tier_check.py:81`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L81) `def check_tracked_secrets()`
- `check_release_inputs` (function) [`scripts/top_tier_check.py:108`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L108) `def check_release_inputs()`
- `main` (function) [`scripts/top_tier_check.py:116`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/top_tier_check.py#L116) `def main()`

## scripts/update_apt_atomic_ids.py
- `build_technique_index` (function) [`scripts/update_apt_atomic_ids.py:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/update_apt_atomic_ids.py#L22) `def build_technique_index(atomics_path)` -- Map technique_id -> list of {atomic_id, name, description}.
- `update_playbooks` (function) [`scripts/update_apt_atomic_ids.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/update_apt_atomic_ids.py#L46) `def update_playbooks(index, playbook_dir)`

## scripts/validate_agent_contract.sh
- `pass` (function) [`scripts/validate_agent_contract.sh:23`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/validate_agent_contract.sh#L23)
- `fail` (function) [`scripts/validate_agent_contract.sh:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/validate_agent_contract.sh#L27)
- `check` (function) [`scripts/validate_agent_contract.sh:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/validate_agent_contract.sh#L32)
- `check_no_hardcoded_passwords` (function) [`scripts/validate_agent_contract.sh:59`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/validate_agent_contract.sh#L59) -- -- No hardcoded credentials outside payload.json --- Pentest help-text, doc placeholders (<...>), template vars ({{...
- `check_no_hardcoded_wordlists` (function) [`scripts/validate_agent_contract.sh:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/validate_agent_contract.sh#L74) -- -- No hardcoded wordlist paths outside payload.json --- Help-text examples, docstrings and filesystem hints are...

## skills/aci_planner.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/aci_plan.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_plan.py), [`skills/mcp_tools/aci_replan.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_replan.py), [`skills/mcp_tools/aci_status.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_status.py), [`tests/test_aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_aci_planner.py)
- `AttackPhase.to_dict` (method) [`skills/aci_planner.py:171`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L171) `def to_dict(self)` -- Serialize to dict for JSON persistence.
- `AttackPhase.from_dict` (method) [`skills/aci_planner.py:176`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L176) `def from_dict(cls, d)` -- Deserialize from dict.
- `ACIPlan.active_phase` (method) [`skills/aci_planner.py:199`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L199) `def active_phase(self)` -- Return the first phase that is active or pending.
- `ACIPlan.completion_pct` (method) [`skills/aci_planner.py:207`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L207) `def completion_pct(self)` -- Percentage of phases that are done or skipped.
- `ACIPlan.to_dict` (method) [`skills/aci_planner.py:214`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L214) `def to_dict(self)` -- Serialize to dict for JSON persistence.
- `ACIPlan.from_dict` (method) [`skills/aci_planner.py:221`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L221) `def from_dict(cls, d)` -- Deserialize from dict.
- `ACIPlanner.__init__` (method) [`skills/aci_planner.py:463`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L463) `def __init__(self, api_key, objectives_file, plan_file)`
- `ACIPlanner.plan` (method) [`skills/aci_planner.py:473`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L473) `def plan(self, goal, phase_filter)` -- Decompose *goal* into an ACIPlan, inject objectives, persist.
- `ACIEngine.__init__` (method) [`skills/aci_planner.py:606`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L606) `def __init__(self, api_key, plan_file, objectives_file, history_file, replan_threshold)`
- `ACIEngine.status` (method) [`skills/aci_planner.py:620`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L620) `def status(self)` -- Return a structured status dict for the active plan.
- `ACIEngine.should_replan` (method) [`skills/aci_planner.py:660`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L660) `def should_replan(self, plan)` -- Return True when the plan is stalled and a replan is warranted.
- `ACIEngine.replan` (method) [`skills/aci_planner.py:673`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L673) `def replan(self, reason)` -- Generate a new set of objectives for blocked/remaining phases.
- `ACIEngine.complete` (method) [`skills/aci_planner.py:743`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L743) `def complete(self)` -- Mark the active plan as completed and archive it.
- `ACIReflector.__init__` (method) [`skills/aci_planner.py:799`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L799) `def __init__(self, lessons_file)`
- `ACIReflector.reflect` (method) [`skills/aci_planner.py:802`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L802) `def reflect(self, plan)` -- Analyse *plan* and generate lessons.
- `mcp_aci_plan` (function) [`skills/aci_planner.py:867`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L867) `def mcp_aci_plan(goal, target, scope, domain, os_hint, phase_filter)` -- Plan an engagement goal and return a JSON summary.
- `mcp_aci_status` (function) [`skills/aci_planner.py:925`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L925) `def mcp_aci_status()` -- Return live status of the active ACI plan as JSON.
- `mcp_aci_replan` (function) [`skills/aci_planner.py:942`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L942) `def mcp_aci_replan(reason)` -- Force adaptive replanning of the active ACI plan.
- `main` (function) [`skills/aci_planner.py:1005`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py#L1005) `def main(argv)` -- Entry point for CLI usage.

## skills/autonomous_daemon.py
Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/config.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/asset_graph.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/db.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/detection_oracle.py), [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/enrich.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_consumers.py), [`modules/evidence.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/evidence.py), [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/finding_lifecycle.py), [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/goals.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/intercept.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/killchain.py), [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/llm_pool.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py), [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/metrics.py), [`modules/notify.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/notify.py), [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/obs_parser.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/orchestrator_config.py), [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/planner.py), [`modules/reactive_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/reactive_engine.py), [`modules/rl_trainer.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/rl_trainer.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/selection/base.py), [`modules/selection/chain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/selection/chain.py), [`modules/selection/cred_spray.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/selection/cred_spray.py), [`modules/selection/registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/selection/registry.py), [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/sinks/findings.py), [`modules/toolset.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/toolset.py), [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/traffic_recorder.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py), [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_llm.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py)
Imported by: [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/database.py), [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/session_ops.py), [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/autonomous_events.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_events.py), [`skills/mcp_tools/autonomous_inject.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_inject.py), [`skills/mcp_tools/autonomous_start.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_start.py), [`skills/mcp_tools/autonomous_status.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_status.py), [`skills/mcp_tools/autonomous_stop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_stop.py), [`skills/mcp_tools/engage_approve.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_approve.py), [`skills/mcp_tools/engage_list_pending.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_list_pending.py), [`skills/mcp_tools/engage_status.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_status.py), [`skills/mcp_tools/engage_target.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_target.py), [`skills/tests/test_autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/tests/test_autonomous_daemon.py), [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/unified_orchestrator.py), [`tests/test_autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_autonomous_replay.py), [`tests/test_chain_selector.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_chain_selector.py), [`tests/test_daemon_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_daemon_loop.py), [`tests/test_engage_gates.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_engage_gates.py), [`tests/test_engage_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_engage_orchestrator.py), [`tests/test_loop_objective_wiring.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_loop_objective_wiring.py), [`tests/test_metrics_aware_selector.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_metrics_aware_selector.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_moe_rl_swan.py), [`tests/test_pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_pipeline_engine.py), [`tests/test_scope_bound_auto_gate.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_scope_bound_auto_gate.py)
- `compute_decision_seed` (function) [`skills/autonomous_daemon.py:400`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L400) `def compute_decision_seed(objective_id, step_n, source)` -- Return a deterministic identifier for a daemon decision.
- `ICommandRunner.run` (method) [`skills/autonomous_daemon.py:432`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L432) `def run(self, command, timeout)` -- Execute command within timeout seconds.
- `ICommandRunner.name` (method) [`skills/autonomous_daemon.py:437`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L437) `def name(self)` -- Human-readable identifier for this runner.
- `MCPCommandRunner.name` (method) [`skills/autonomous_daemon.py:488`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L488) `def name(self)`
- `MCPCommandRunner.run` (method) [`skills/autonomous_daemon.py:491`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L491) `def run(self, command, timeout)` -- Try to import and call the MCP runner.
- `PTYCommandRunner.name` (method) [`skills/autonomous_daemon.py:508`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L508) `def name(self)`
- `PTYCommandRunner.run` (method) [`skills/autonomous_daemon.py:511`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L511) `def run(self, command, timeout)` -- Execute command via PTY.
- `CommandRunnerChain.__init__` (method) [`skills/autonomous_daemon.py:598`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L598) `def __init__(self, runners)`
- `CommandRunnerChain.name` (method) [`skills/autonomous_daemon.py:604`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L604) `def name(self)`
- `CommandRunnerChain.run` (method) [`skills/autonomous_daemon.py:607`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L607) `def run(self, command, timeout)` -- Try each runner in sequence.
- `ICommandSelector.select` (method) [`skills/autonomous_daemon.py:686`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L686) `def select(self, target, phase, context)` -- Return a CommandDecision or None if this selector has no suggestion.
- `ReactiveSelector.__init__` (method) [`skills/autonomous_daemon.py:701`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L701) `def __init__(self, reactive_engine)`
- `ReactiveSelector.register_output` (method) [`skills/autonomous_daemon.py:705`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L705) `def register_output(self, output, command, platform)` -- Feed reactive engine with last command output to generate new decisions.
- `ReactiveSelector.select` (method) [`skills/autonomous_daemon.py:732`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L732) `def select(self, target, phase, context)` -- Pop and return the pending reactive decision if present.
- `ParquetSelector.__init__` (method) [`skills/autonomous_daemon.py:747`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L747) `def __init__(self, pdb, fail_counts)`
- `ParquetSelector.select` (method) [`skills/autonomous_daemon.py:751`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L751) `def select(self, target, phase, context)` -- Return the most-frequent successful command for this phase.
- `BridgeSelector.__init__` (method) [`skills/autonomous_daemon.py:793`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L793) `def __init__(self, dispatcher, fail_counts)`
- `BridgeSelector.select` (method) [`skills/autonomous_daemon.py:797`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L797) `def select(self, target, phase, context)` -- Return a bridge catalog suggestion for this phase.
- `LLMSelector.select` (method) [`skills/autonomous_daemon.py:863`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L863) `def select(self, target, phase, context)` -- Return an LLM-suggested command with catalog context, or None if disabled.
- `SWANSelector.select` (method) [`skills/autonomous_daemon.py:987`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L987) `def select(self, target, phase, context)` -- Ask the best MoE expert for a command recommendation.
- `FallbackSelector.select` (method) [`skills/autonomous_daemon.py:1033`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1033) `def select(self, target, phase, context)` -- Return the static fallback command for this phase.
- `MetricsAwareSelector.__init__` (method) [`skills/autonomous_daemon.py:1070`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1070) `def __init__(self, wrapped, metrics_source, min_success_rate, min_attempts, window_seconds, cache_ttl_s, clock)` -- Initialise the decorator.
- `MetricsAwareSelector.wrapped` (method) [`skills/autonomous_daemon.py:1116`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1116) `def wrapped(self)` -- Return the underlying selector for introspection in tests.
- `MetricsAwareSelector.select` (method) [`skills/autonomous_daemon.py:1202`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1202) `def select(self, target, phase, context)` -- Honour the :class:`ICommandSelector` contract.
- `UnifiedBrainSelector.__init__` (method) [`skills/autonomous_daemon.py:1293`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1293) `def __init__(self)`
- `UnifiedBrainSelector.select` (method) [`skills/autonomous_daemon.py:1296`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1296) `def select(self, target, phase, context)` -- Build a SelectionContext and return the cascade's first decision.
- `CredentialSpraySelector.__init__` (method) [`skills/autonomous_daemon.py:1341`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1341) `def __init__(self, fail_counts)`
- `CredentialSpraySelector.select` (method) [`skills/autonomous_daemon.py:1345`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1345) `def select(self, target, phase, context)` -- Return a spray command when credentials + matching service are available.
- `ChainSelector.__init__` (method) [`skills/autonomous_daemon.py:1399`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1399) `def __init__(self)` -- Initialise the per-target proposal ledger.
- `ChainSelector.select` (method) [`skills/autonomous_daemon.py:1403`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1403) `def select(self, target, phase, context)` -- Return an ``apt_chain`` decision for the best-matching chain, or None.
- `CascadeStrategy.__init__` (method) [`skills/autonomous_daemon.py:1439`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1439) `def __init__(self, selectors)`
- `CascadeStrategy.next_command` (method) [`skills/autonomous_daemon.py:1442`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1442) `def next_command(self, target, phase, context)` -- Try each selector in order.
- `StrategyEngine.__init__` (method) [`skills/autonomous_daemon.py:1477`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1477) `def __init__(self, runner, selectors)`
- `StrategyEngine.register_output` (method) [`skills/autonomous_daemon.py:1504`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1504) `def register_output(self, output, command, platform, success)` -- Feed the reactive selector with the last command output.
- `StrategyEngine.next_command` (method) [`skills/autonomous_daemon.py:1518`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1518) `def next_command(self, target, phase, services, os_hint, goal)` -- Select the next command for target/phase using the cascade.
- `IObjectiveHandler.handle` (method) [`skills/autonomous_daemon.py:1560`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1560) `def handle(self, objective_id, objective_text, target, context)` -- Execute objective and return a list of step results.
- `ExecutionEngine.__init__` (method) [`skills/autonomous_daemon.py:1582`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1582) `def __init__(self, strategy, max_steps, world_model, obs_parser, facts, loop)`
- `ExecutionEngine.handle` (method) [`skills/autonomous_daemon.py:1598`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1598) `def handle(self, objective_id, objective_text, target, context)` -- Synchronous entry point.
- `ExecutionEngine.run_async` (method) [`skills/autonomous_daemon.py:1608`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L1608) `def run_async(self, objective_id, objective_text, target)` -- Asyncio entry point used by objective_loop.
- `DroneCoordinator.__init__` (method) [`skills/autonomous_daemon.py:2965`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L2965) `def __init__(self)`
- `DroneCoordinator.process_findings` (method) [`skills/autonomous_daemon.py:2970`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L2970) `def process_findings(self, findings, target, objective_id, payload_key)` -- Launch drones for relevant findings.
- `EnginePhaseResult.did_switch` (method) [`skills/autonomous_daemon.py:3273`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3273) `def did_switch(self)` -- True when the orchestrator used a fallback tool.
- `IToolFallbackResolver.next_tool` (method) [`skills/autonomous_daemon.py:3282`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3282) `def next_tool(self, failed_command, phase, attempt)` -- Return the next candidate command or None when exhausted.
- `StaticFallbackResolver.next_tool` (method) [`skills/autonomous_daemon.py:3299`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3299) `def next_tool(self, failed_command, phase, attempt)`
- `BridgeFallbackResolver.__init__` (method) [`skills/autonomous_daemon.py:3321`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3321) `def __init__(self, dispatcher)`
- `BridgeFallbackResolver.next_tool` (method) [`skills/autonomous_daemon.py:3346`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3346) `def next_tool(self, failed_command, phase, attempt)`
- `_ShellDetector.__init__` (method) [`skills/autonomous_daemon.py:3373`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3373) `def __init__(self, narrator)`
- `_ShellDetector.poll` (method) [`skills/autonomous_daemon.py:3378`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3378) `def poll(self, target)` -- Return the newly-detected client_ids since the previous poll.
- `_ShellDetector.detect_in_output` (method) [`skills/autonomous_daemon.py:3419`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3419) `def detect_in_output(self, output, target)` -- Return True when a shell/root-shell signal appears in command output.
- `EngageOrchestrator.__init__` (method) [`skills/autonomous_daemon.py:3465`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3465) `def __init__(self, target, runner, narrator, approval_gate, fallback_resolver, shell_detector, plan...`
- `EngageOrchestrator.engagement_id` (method) [`skills/autonomous_daemon.py:3510`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3510) `def engagement_id(self)` -- Stable id for this engagement (correlates events in logs).
- `EngageOrchestrator.run` (method) [`skills/autonomous_daemon.py:3514`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L3514) `def run(self)` -- Drive the full plan against the configured target.
- `mcp_engage_target` (function) [`skills/autonomous_daemon.py:4158`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4158) `def mcp_engage_target(target, max_switches_per_step, detach, auto)` -- Public MCP / CLI entry point for the engage verb.
- `mcp_engage_status` (function) [`skills/autonomous_daemon.py:4248`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4248) `def mcp_engage_status(last_n)` -- Return the last N lines of sessions/engagement.log plus pending approvals.
- `mcp_engage_approve` (function) [`skills/autonomous_daemon.py:4274`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4274) `def mcp_engage_approve(approval_id, decision, operator)` -- Resolve a pending approval. decision must be 'approved' or 'denied'.
- `mcp_engage_list_pending` (function) [`skills/autonomous_daemon.py:4299`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4299) `def mcp_engage_list_pending()` -- List every pending approval awaiting an operator decision.
- `cmd_engage` (function) [`skills/autonomous_daemon.py:4317`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4317) `def cmd_engage(target, max_switches_per_step, detach)` -- CLI helper bound to the `engage <ip>` daemon subcommand.
- `objective_loop` (function) [`skills/autonomous_daemon.py:4393`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4393) `def objective_loop(max_steps, loop)` -- Root autonomous loop: takes pending objectives from objectives.jsonl and executes them without waiting for Claude...
- `world_model_watcher` (function) [`skills/autonomous_daemon.py:4540`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4540) `def world_model_watcher(loop)` -- Watch world_model.json.
- `heartbeat_loop` (function) [`skills/autonomous_daemon.py:4733`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4733) `def heartbeat_loop()` -- Emit heartbeat and write status every HEARTBEAT_S seconds.
- `cmd_run` (function) [`skills/autonomous_daemon.py:4860`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4860) `def cmd_run(max_steps)` -- Run daemon in foreground (debug mode).
- `cmd_start` (function) [`skills/autonomous_daemon.py:4869`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4869) `def cmd_start(max_steps)` -- Fork, detach, and run daemon in background.
- `cmd_stop` (function) [`skills/autonomous_daemon.py:4899`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4899) `def cmd_stop()` -- Send SIGTERM to the running daemon.
- `cmd_status` (function) [`skills/autonomous_daemon.py:4916`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4916) `def cmd_status()` -- Print current daemon status to stdout.
- `cmd_inject` (function) [`skills/autonomous_daemon.py:4932`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4932) `def cmd_inject(text, priority)` -- Inject an objective from the CLI, split into verifiable sub-goals.
- `mcp_autonomous_start` (function) [`skills/autonomous_daemon.py:4966`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L4966) `def mcp_autonomous_start(max_steps, backend)` -- Start the autonomous daemon in a background thread (for MCP calls).
- `mcp_autonomous_stop` (function) [`skills/autonomous_daemon.py:5008`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L5008) `def mcp_autonomous_stop()` -- Stop the autonomous daemon.
- `mcp_autonomous_status` (function) [`skills/autonomous_daemon.py:5024`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L5024) `def mcp_autonomous_status()` -- Current daemon state: objectives, steps, drones, phase.
- `mcp_autonomous_inject` (function) [`skills/autonomous_daemon.py:5037`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L5037) `def mcp_autonomous_inject(text, priority, target)` -- Inject an objective into the daemon queue and into sessions/tasks.json.
- `mcp_autonomous_events` (function) [`skills/autonomous_daemon.py:5081`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py#L5081) `def mcp_autonomous_events(last_n)` -- Read the last N events from autonomous_events.jsonl.

## skills/autonomous_replay.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py)
Imported by: [`tests/test_autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_autonomous_replay.py)
- `ReplayReport.to_dict` (method) [`skills/autonomous_replay.py:114`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L114) `def to_dict(self)` -- Return the report as a JSON-serialisable dictionary.
- `EventLogReader.__init__` (method) [`skills/autonomous_replay.py:136`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L136) `def __init__(self, path)` -- Initialise the reader.
- `EventLogReader.path` (method) [`skills/autonomous_replay.py:147`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L147) `def path(self)` -- Return the source path.
- `EventLogReader.read` (method) [`skills/autonomous_replay.py:152`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L152) `def read(self)` -- Return every event in the log, oldest first.
- `EventLogReader.slice` (method) [`skills/autonomous_replay.py:177`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L177) `def slice(self, events, from_event_id, to_event_id)` -- Return the inclusive subrange of *events* by ``id``.
- `ReplayDispatcher.__init__` (method) [`skills/autonomous_replay.py:221`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L221) `def __init__(self, reader, seed_fn)` -- Initialise the dispatcher.
- `ReplayDispatcher.trace` (method) [`skills/autonomous_replay.py:325`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L325) `def trace(self, from_event_id, to_event_id)` -- Replay the recorded decision sequence without executing it.
- `ReplayDispatcher.execute` (method) [`skills/autonomous_replay.py:357`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L357) `def execute(self, from_event_id, to_event_id, runner, timeout)` -- Replay the recorded sequence and re-run each command.
- `replay` (function) [`skills/autonomous_replay.py:473`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_replay.py#L473) `def replay(from_event_id, to_event_id, mode, events_path, runner, timeout)` -- Convenience entry point used by the MCP tool layer.

## skills/claude_md_orchestrator/bdd_agent.py
Depends on: [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/config.py), [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/models.py), [`skills/claude_md_orchestrator/tdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/tdd_agent.py), [`skills/claude_md_orchestrator/validators.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/validators.py)
- `run` (function) [`skills/claude_md_orchestrator/bdd_agent.py:151`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/bdd_agent.py#L151) `def run(contract, spec, suite, config)` -- Run the implementation agent for one contract.

## skills/claude_md_orchestrator/boy_scout.py
Depends on: [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/config.py), [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/models.py), [`skills/claude_md_orchestrator/validators.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/validators.py)
- `run` (function) [`skills/claude_md_orchestrator/boy_scout.py:90`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/boy_scout.py#L90) `def run(state, config)` -- Run the boy scout pass for one contract.
- `write_report` (function) [`skills/claude_md_orchestrator/boy_scout.py:110`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/boy_scout.py#L110) `def write_report(report, config)` -- Persist the boy scout proposal to disk.

## skills/claude_md_orchestrator/cicd_agent.py
Depends on: [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/config.py), [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/models.py)
- `run` (function) [`skills/claude_md_orchestrator/cicd_agent.py:177`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/claude_md_orchestrator/cicd_agent.py#L177) `def run(contract, spec, report, config)` -- Run the CI and CD agent for one contract.


Next: [API_p22.md](Agent-API_p22)
