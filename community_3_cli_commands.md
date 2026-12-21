# cli/commands

*Community 3 | 166 files | cohesion 0.36*

## Definition

This community groups 166 file(s) rooted at `tests` with dominant language py (cohesion 0.36). Central symbols: `AWSAttackEngine`, `AWSConfig`, `AdLabCaptureSpec`, `AdLabCatalogueSpec`, `AdLabGymDefinitionsSpec`, `AdLabRuntimeSpec`, `AndroidCommandSet`, `AntiForensicsCommandSet`. Core file: [`tests/test_c2_autostart.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_autostart.py) (42 symbols). Documented purpose: Base class for phase-scoped ``CommandSet`` modules.  ``LazyOwnCommandSet`` extends :class:`cmd2.CommandSet` with the affordances that the legacy ``do_*`` method.

## Files

### `tests` (80 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ad_lab_gym.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ad_lab_gym.py) | py | testing | 25 | yes |
| [`tests/test_ad_training_lab.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ad_training_lab.py) | py | testing | 6 | yes |
| [`tests/test_adb_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_adb_surface.py) | py | testing | 7 | yes |
| [`tests/test_bdd_infra_range_report.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bdd_infra_range_report.py) | py | testing | 5 | yes |

### `cli/commands` (50 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py) | py | utility | 9 | yes |
| [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py) | py | utility | 2 | yes |
| [`cli/commands/android.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py) | py | utility | 2 | yes |

### `modules` (26 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py) | py | utility | 0 | no |
| [`modules/adb_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/adb_surface.py) | py | utility | 4 | yes |
| [`modules/aws_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/aws_attacks.py) | py | utility | 11 | yes |

### `modules/loop` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/gym_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/gym_context.py) | py | utility | 1 | yes |
| [`modules/loop/lessons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/lessons.py) | py | utility | 8 | yes |
| [`modules/loop/tool_rag.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_rag.py) | py | utility | 7 | yes |

### `cli` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/confirm.py) | py | utility | 2 | yes |
| [`cli/output_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/output_mode.py) | py | utility | 6 | yes |

### `core` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/history.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/history.py) | py | utility | 2 | yes |

### `modules/atomic_exploit` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/atomic_exploit/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/__init__.py) | py | utility | 0 | yes |

### `modules/selection` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/selection/module.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/module.py) | py | utility | 2 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/list_modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/list_modules.py) | py | utility | 1 | yes |

### `static/js` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/select2-4.1.0.min.js) | js | utility | 3 | yes |

*... and 146 more files in this community.*


## Key Symbols

- `extract_flag` (function, [`cli/commands/_base.py:36`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L36)) `def extract_flag(args, flag)` - Extract ``--flag <value>`` pair shared by CommandSets.
- `LazyOwnCommandSet` (class, [`cli/commands/_base.py:53`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L53)) `class LazyOwnCommandSet(CommandSet)` - Base class for every phase ``CommandSet`` defined under ``cli.commands``.
- `_resolve_shell` (method, [`cli/commands/_base.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L67)) `def _resolve_shell(self)` - Return the bound parent shell, or ``None`` before registration.
- `headless` (method, [`cli/commands/_base.py:88`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L88)) `def headless(self)` - Return True when no operator can answer a prompt.
- `ask` (method, [`cli/commands/_base.py:101`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L101)) `def ask(self, label, default)` - Prompt the operator once, honouring headless execution.
- `params` (method, [`cli/commands/_base.py:129`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L129)) `def params(self)` - Return the live ``params`` dict owned by the parent shell.
- `payload` (method, [`cli/commands/_base.py:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L140)) `def payload(self)` - Return the parent shell's ``Config`` wrapper when available.
- `__getattr__` (method, [`cli/commands/_base.py:153`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L153)) `def __getattr__(self, name)` - Forward unknown attribute access to the bound shell or utils.
- `__setattr__` (method, [`cli/commands/_base.py:205`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py#L205)) `def __setattr__(self, name, value)` - Forward prompt attribute writes to the bound shell.
- `PendingCommandSet` (class, [`cli/commands/_dormancy.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py#L30)) `class PendingCommandSet(LazyOwnCommandSet)` - Base class for migrated-but-not-yet-active phase command sets.
- `is_pending` (function, [`cli/commands/_dormancy.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py#L52)) `def is_pending(cs_class)` - Return ``True`` when ``cs_class`` is flagged as a pending migration.
- `AndroidCommandSet` (class, [`cli/commands/android.py:23`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py#L23)) `class AndroidCommandSet(LazyOwnCommandSet)` - Drive an Android device or emulator through the adb client.
- `do_adb` (method, [`cli/commands/android.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py#L30)) `def do_adb(self, line)` - Android Debug Bridge client.
- `AntiForensicsCommandSet` (class, [`cli/commands/anti_forensics.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L32)) `class AntiForensicsCommandSet(LazyOwnCommandSet)` - Anti-forensics operations for post-exploitation cleanup.
- `do_wipe_logs` (method, [`cli/commands/anti_forensics.py:39`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L39)) `def do_wipe_logs(self, line)` - Clear system log files on the remote target.
- `do_wipe_timeline` (method, [`cli/commands/anti_forensics.py:104`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L104)) `def do_wipe_timeline(self, line)` - Scrub file timestamps and shell history on the target.
- `do_shred` (method, [`cli/commands/anti_forensics.py:151`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L151)) `def do_shred(self, line)` - Securely delete files by overwriting before removal.
- `do_wipe_free` (method, [`cli/commands/anti_forensics.py:206`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L206)) `def do_wipe_free(self, line)` - Wipe free disk space to prevent forensic file recovery.
- `do_clean_ad` (method, [`cli/commands/anti_forensics.py:243`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L243)) `def do_clean_ad(self, line)` - Clear Active Directory event logs and cached Kerberos tickets.
- `do_cover_tracks` (method, [`cli/commands/anti_forensics.py:304`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py#L304)) `def do_cover_tracks(self, line)` - Run all anti-forensics operations in sequence.
- `AppLockerBypassCommandSet` (class, [`cli/commands/applocker_bypass.py:99`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L99)) `class AppLockerBypassCommandSet(LazyOwnCommandSet)` - AppLocker and WDAC bypass payload generators.
- `_get_lh` (method, [`cli/commands/applocker_bypass.py:105`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L105)) `def _get_lh(self)`
- `do_applocker_installutil` (method, [`cli/commands/applocker_bypass.py:109`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L109)) `def do_applocker_installutil(self, line)` - Generate an InstallUtil.exe AppLocker bypass payload.
- `do_applocker_msbuild` (method, [`cli/commands/applocker_bypass.py:146`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L146)) `def do_applocker_msbuild(self, line)` - Generate an MSBuild.exe AppLocker bypass payload.
- `do_applocker_regsvcs` (method, [`cli/commands/applocker_bypass.py:173`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L173)) `def do_applocker_regsvcs(self, line)` - Generate a Regsvcs.exe/Regasm.exe AppLocker bypass payload.
- `do_applocker_csc` (method, [`cli/commands/applocker_bypass.py:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L209)) `def do_applocker_csc(self, line)` - Generate a csc.exe compile-and-execute AppLocker bypass.
- `do_applocker_mshta` (method, [`cli/commands/applocker_bypass.py:240`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L240)) `def do_applocker_mshta(self, line)` - Generate an mshta.exe AppLocker bypass payload.
- `do_applocker_rundll32` (method, [`cli/commands/applocker_bypass.py:269`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L269)) `def do_applocker_rundll32(self, line)` - Generate a rundll32.exe AppLocker bypass via SCT scriptlet.
- `do_applocker_presentation` (method, [`cli/commands/applocker_bypass.py:298`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py#L298)) `def do_applocker_presentation(self, line)` - Generate a PresentationHost.exe AppLocker bypass reference.
- `BitMCommandSet` (class, [`cli/commands/bitm.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bitm.py#L24)) `class BitMCommandSet(LazyOwnCommandSet)` - Browser-in-the-Middle — ARP spoofing + JS injection credential harvester.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 345
- Cross-boundary resolved imports (EXTRACTED): 740

## Connections

- [EXTRACTED] depends_on community 7 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 13 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/_base.py imports core/validators.py.
- [EXTRACTED] depends_on community 15 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 14 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports cli/commands/_base.py.

## Risks

- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/help_ui.py) (presentation)
- [dataflow UNCHECKED_ALLOC] [`cli/commands/evasive_payload.py:648`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/evasive_payload.py#L648) `_apply_bypass` `s`: Result of allocator stored in `s` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`cli/commands/exfiltration.py:1383`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py#L1383) `do_exfil_dns` `data`: Result of allocator stored in `data` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`cli/commands/exfiltration.py:1450`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py#L1450) `do_exfil_http` `file_hash`: Result of allocator stored in `file_hash` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`cli/commands/exfiltration.py:1579`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/exfiltration.py#L1579) `do_stage` `data`: Result of allocator stored in `data` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`cli/commands/misc.py:329`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/misc.py#L329) `do_suggest_next` `_idx`: Result of allocator stored in `_idx` is never checked against NULL.

## Open Questions

- Why do 11 file(s) lack file-level docs (e.g. [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py))? What purpose do they serve?
- What would break if the most connected file in cli/commands changed?
- Should cli/commands be split, given cohesion 0.36?

## Sources

- [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_base.py)
- [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/_dormancy.py)
- [`cli/commands/android.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/android.py)
- [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/anti_forensics.py)
- [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/applocker_bypass.py)
- [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bitm.py)
- [`cli/commands/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/browser_sync.py)
- [`cli/commands/capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/capabilities.py)
- [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/catalog.py)
- [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cicd.py)
- [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud.py)
- [`cli/commands/cloud_attacks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cloud_attacks.py)
- [`cli/commands/cve_local.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/cve_local.py)
- [`cli/commands/deception.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/deception.py)
- [`cli/commands/demo.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/demo.py)
- [`cli/commands/dpapi.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dpapi.py)
- [`cli/commands/edr.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/edr.py)
- [`cli/commands/edr_detect.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/edr_detect.py)
- [`cli/commands/encoding.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/encoding.py)
- [`cli/commands/evasive_payload.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/evasive_payload.py)
- *... and 146 more*
