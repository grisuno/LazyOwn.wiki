# modules: dashboard_engine

*Community 12 | 17 files | cohesion 0.44*

## Definition

This community groups 17 file(s) rooted at `modules` with dominant language py (cohesion 0.44). Central symbols: `BinaryAttacker`, `BinaryFinder`, `DashboardEdge`, `DashboardEngine`, `DashboardNode`, `ExploitMatch`, `ExploitRecommender`, `PwnCommandSet`. Core file: [`tests/test_unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/tests/test_unified_dashboard.py) (18 symbols). Documented purpose: Autonomous exploitation and LOLBAS command set.  New chingon commands: auto_pwn, rich_tui, lolbas_list, lolbas_use, exploit_chain, stealth..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py) | py | utility | 8 | yes |
| [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py) | py | utility | 15 | no |
| [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazyvsftp.py) | py | utility | 3 | no |
| [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/sql.py) | py | utility | 3 | no |
| [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/lazygui/__init__.py) | py | utility | 0 | yes |
| [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/lazygui/version.py) | py | utility | 0 | yes |
| [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/dashboard_engine.py) | py | utility | 16 | yes |
| [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/exploit_recommender.py) | py | utility | 16 | yes |
| [`modules/live_surface.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/live_surface.py) | py | utility | 7 | yes |
| [`modules/rich_tui.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/rich_tui.py) | py | utility | 14 | yes |
| [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/unified_dashboard.py) | py | utility | 15 | yes |
| [`skills/mcp_tools/dashboard_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/dashboard_snapshot.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/exploit_recommend.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/exploit_recommend.py) | py | utility | 2 | yes |
| [`skills/mcp_tools/rich_tui_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/rich_tui_snapshot.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/unified_dashboard.py) | py | utility | 1 | yes |
| [`tests/test_live_surface.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/tests/test_live_surface.py) | py | testing | 10 | yes |
| [`tests/test_unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/tests/test_unified_dashboard.py) | py | testing | 18 | yes |

## Key Symbols

- `PwnCommandSet` (class, [`cli/commands/pwn.py:28`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L28)) `class PwnCommandSet(LazyOwnCommandSet)` - Autonomous exploitation, LOLBAS, and advanced attack commands.
- `do_auto_pwn` (method, [`cli/commands/pwn.py:35`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L35)) `def do_auto_pwn(self, line)` - Run the full autonomous exploitation chain against the target.
- `do_rich_tui` (method, [`cli/commands/pwn.py:109`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L109)) `def do_rich_tui(self, line)` - Launch the Rich-based live dashboard TUI.
- `do_exploit_chain` (method, [`cli/commands/pwn.py:158`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L158)) `def do_exploit_chain(self, line)` - AI-driven multi-step exploit chaining with fallback strategies.
- `do_lolbas_list` (method, [`cli/commands/pwn.py:245`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L245)) `def do_lolbas_list(self, line)` - List available LOLBAS (Living Off The Land) techniques from plugins.
- `do_lolbas_use` (method, [`cli/commands/pwn.py:302`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L302)) `def do_lolbas_use(self, line)` - Execute a specific LOLBAS technique.
- `do_stealth_on` (method, [`cli/commands/pwn.py:394`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L394)) `def do_stealth_on(self, line)` - Enable stealth mode for subsequent operations.
- `do_stealth_off` (method, [`cli/commands/pwn.py:422`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py#L422)) `def do_stealth_off(self, line)` - Disable stealth mode.
- `BinaryFinder` (class, [`contrib/legacy/lazypwn.py:24`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L24)) `class BinaryFinder`
- `__init__` (method, [`contrib/legacy/lazypwn.py:25`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L25)) `def __init__(self)`
- `find_suid_binaries` (method, [`contrib/legacy/lazypwn.py:28`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L28)) `def find_suid_binaries(self)`
- `find_capabilities_binaries` (method, [`contrib/legacy/lazypwn.py:36`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L36)) `def find_capabilities_binaries(self)`
- `find_executable_binaries` (method, [`contrib/legacy/lazypwn.py:44`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L44)) `def find_executable_binaries(self)`
- `find_specific_name_binaries` (method, [`contrib/legacy/lazypwn.py:52`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L52)) `def find_specific_name_binaries(self, names)`
- `process_output` (method, [`contrib/legacy/lazypwn.py:61`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L61)) `def process_output(self, output)`
- `get_found_binaries` (method, [`contrib/legacy/lazypwn.py:67`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L67)) `def get_found_binaries(self)`
- `BinaryAttacker` (class, [`contrib/legacy/lazypwn.py:70`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L70)) `class BinaryAttacker`
- `__init__` (method, [`contrib/legacy/lazypwn.py:71`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L71)) `def __init__(self, binary_path)`
- `analyze_with_ltrace` (method, [`contrib/legacy/lazypwn.py:76`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L76)) `def analyze_with_ltrace(self)`
- `extract_strings` (method, [`contrib/legacy/lazypwn.py:83`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L83)) `def extract_strings(self)`
- `prepare_attack` (method, [`contrib/legacy/lazypwn.py:90`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L90)) `def prepare_attack(self)`
- `exploit_with_pwntools` (method, [`contrib/legacy/lazypwn.py:170`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L170)) `def exploit_with_pwntools(self)`
- `main` (function, [`contrib/legacy/lazypwn.py:181`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py#L181)) `def main()`
- `connect` (function, [`contrib/legacy/lazyvsftp.py:7`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazyvsftp.py#L7)) `def connect(host, port)`
- `exploit` (function, [`contrib/legacy/lazyvsftp.py:16`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazyvsftp.py#L16)) `def exploit(host, port)`
- `handle_backdoor` (function, [`contrib/legacy/lazyvsftp.py:61`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazyvsftp.py#L61)) `def handle_backdoor(s)`
- `def_handler` (function, [`contrib/legacy/sql.py:8`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/sql.py#L8)) `def def_handler(sig, frame)`
- `getUnicode` (function, [`contrib/legacy/sql.py:15`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/sql.py#L15)) `def getUnicode(sqli)`
- `makeRequest` (function, [`contrib/legacy/sql.py:22`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/sql.py#L22)) `def makeRequest(sqli_modified)`
- `_parse_nmap_xml_services` (function, [`modules/dashboard_engine.py:39`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/dashboard_engine.py#L39)) `def _parse_nmap_xml_services(sessions_dir)` - Parse all scan_*.nmap.xml files and return {ip: [svc_dicts]}.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 23
- Cross-boundary resolved imports (EXTRACTED): 32

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py))? What purpose do they serve?
- What would break if the most connected file in modules: dashboard_engine changed?
- Should modules: dashboard_engine be split, given cohesion 0.44?

## Sources

- [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/cli/commands/pwn.py)
- [`contrib/legacy/lazypwn.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazypwn.py)
- [`contrib/legacy/lazyvsftp.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/lazyvsftp.py)
- [`contrib/legacy/sql.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/contrib/legacy/sql.py)
- [`lazygui/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/lazygui/__init__.py)
- [`lazygui/version.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/lazygui/version.py)
- [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/dashboard_engine.py)
- [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/exploit_recommender.py)
- [`modules/live_surface.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/live_surface.py)
- [`modules/rich_tui.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/rich_tui.py)
- [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/unified_dashboard.py)
- [`skills/mcp_tools/dashboard_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/dashboard_snapshot.py)
- [`skills/mcp_tools/exploit_recommend.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/exploit_recommend.py)
- [`skills/mcp_tools/rich_tui_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/rich_tui_snapshot.py)
- [`skills/mcp_tools/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/unified_dashboard.py)
- [`tests/test_live_surface.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/tests/test_live_surface.py)
- [`tests/test_unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/tests/test_unified_dashboard.py)
