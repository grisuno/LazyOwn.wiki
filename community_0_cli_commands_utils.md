# cli/commands: utils

*Community 0 | 125 files | cohesion 0.55*

## Definition

This community groups 125 file(s) rooted at `cli/commands` with dominant language py (cohesion 0.55). Central symbols: `AddonHotReloader`, `AddonInfo`, `AddonRegistry`, `AliasResolver`, `AntiForensicsCommandSet`, `AppLockerBypassCommandSet`, `AuditCommandSet`, `BitMCommandSet`. Core file: [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) (124 symbols). Documented purpose: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación: 09/06/2024 Licencia: GPL v3  Descripción: Este archivo contiene la.

## Files

### `cli/commands` (48 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_base.py) | py | utility | 7 | yes |
| [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_dormancy.py) | py | utility | 2 | yes |
| [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/anti_forensics.py) | py | utility | 7 | yes |

### `tests` (30 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_api_key_resolution.py) | py | testing | 9 | yes |
| [`tests/test_bdd_infra_range_report.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_bdd_infra_range_report.py) | py | testing | 5 | yes |
| [`tests/test_campaign_import_safety.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_campaign_import_safety.py) | py | testing | 14 | yes |

### `modules` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/bitm_engine.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/bitm_engine.py) | py | utility | 18 | yes |
| [`modules/c2_builder.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/c2_builder.py) | py | infrastructure | 21 | yes |
| [`modules/categories.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/categories.py) | py | utility | 0 | yes |

### `cli` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py) | py | utility | 7 | yes |
| [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py) | py | utility | 69 | yes |

### `core` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/defaults.py) | py | utility | 8 | yes |
| [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/hardening.py) | py | utility | 16 | yes |

### `contrib/legacy` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`banner.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/banner.py) | py | utility | 3 | yes |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) | py | utility | 124 | yes |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/backdoor/server.c) | c | utility | 1 | no |

### `scripts/devtools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/scripts/devtools/core_smoke.py) | py | utility | 4 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/lazyown_mcp_opencode.py) | py | utility | 3 | yes |

*... and 105 more files in this community.*


## Key Symbols

- `image_to_bash` (function, [`banner.py:26`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/banner.py#L26)) `def image_to_bash(image_path, image_res)`
- `list_png_files` (function, [`banner.py:50`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/banner.py#L50)) `def list_png_files()`
- `main` (function, [`banner.py:60`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/banner.py#L60)) `def main()`
- `_SafeFormatDict` (class, [`cli/aliases.py:29`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L29)) `class _SafeFormatDict(dict)` - ``str.format_map`` source that returns ``""`` for missing/None values.
- `__missing__` (method, [`cli/aliases.py:32`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L32)) `def __missing__(self, key)`
- `__getitem__` (method, [`cli/aliases.py:35`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L35)) `def __getitem__(self, key)`
- `_substitute` (function, [`cli/aliases.py:42`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L42)) `def _substitute(template, payload)` - Render ``template`` against ``payload`` placeholders.
- `template_placeholders` (function, [`cli/aliases.py:56`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L56)) `def template_placeholders(template)` - Return the ``{name}`` placeholders referenced by ``template``.
- `empty_placeholders` (function, [`cli/aliases.py:72`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L72)) `def empty_placeholders(template, context)` - Return placeholders whose rendered value against ``context`` is empty.
- `load_aliases` (function, [`cli/aliases.py:77`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py#L77)) `def load_aliases(payload, path, lazy)` - Return the cmd2 alias map.
- `PayloadProvider` (class, [`cli/cli_enhancements.py:40`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L40)) `class PayloadProvider(Protocol)` - Read-only view onto `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/payload.json)` style configuration.
- `get` (method, [`cli/cli_enhancements.py:43`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L43)) `def get(self, key, default)`
- `keys` (method, [`cli/cli_enhancements.py:44`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L44)) `def keys(self)`
- `CommandLister` (class, [`cli/cli_enhancements.py:47`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L47)) `class CommandLister(Protocol)` - Source of command metadata for indexing / fuzzy matching.
- `commands` (method, [`cli/cli_enhancements.py:50`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L50)) `def commands(self)`
- `TerminalIO` (class, [`cli/cli_enhancements.py:53`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L53)) `class TerminalIO(Protocol)` - Minimal duck-typed prompt/print pair so tests can fake it.
- `prompt` (method, [`cli/cli_enhancements.py:56`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L56)) `def prompt(self, message, default)`
- `emit` (method, [`cli/cli_enhancements.py:57`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L57)) `def emit(self, line)`
- `CommandInfo` (class, [`cli/cli_enhancements.py:61`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L61)) `class CommandInfo` - Lightweight description of a shell command.
- `FuzzyMatch` (class, [`cli/cli_enhancements.py:75`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L75)) `class FuzzyMatch` - A scored fuzzy match against a CommandInfo.
- `FuzzyCommandIndex` (class, [`cli/cli_enhancements.py:83`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L83)) `class FuzzyCommandIndex` - Search a command catalogue with token-aware fuzzy matching.
- `__init__` (method, [`cli/cli_enhancements.py:91`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L91)) `def __init__(self, source)`
- `search` (method, [`cli/cli_enhancements.py:94`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L94)) `def search(self, query, limit)` - Return the top ``limit`` matches ordered by descending score.
- `_score` (method, [`cli/cli_enhancements.py:109`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L109)) `def _score(info, q)`
- `CompletionResult` (class, [`cli/cli_enhancements.py:138`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L138)) `class CompletionResult` - A single tab-completion suggestion.
- `PayloadAwareCompleter` (class, [`cli/cli_enhancements.py:145`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L145)) `class PayloadAwareCompleter` - Suggest values from `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/payload.json)` for context-sensitive arguments.
- `__init__` (method, [`cli/cli_enhancements.py:164`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L164)) `def __init__(self, payload, addon_lister, plugin_lister, credential_lister)`
- `complete` (method, [`cli/cli_enhancements.py:176`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L176)) `def complete(self, command, partial)` - Return suggestions for ``partial`` given the leading ``command``.
- `_suggest_payload_keys` (method, [`cli/cli_enhancements.py:196`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L196)) `def _suggest_payload_keys(self, partial)`
- `_suggest_targets` (method, [`cli/cli_enhancements.py:202`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py#L202)) `def _suggest_targets(self, partial)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 411
- Cross-boundary resolved imports (EXTRACTED): 292

## Connections

- [EXTRACTED] depends_on community 3 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/aliases.py imports core/config.py.
- [EXTRACTED] depends_on community 8 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/safe_exec.py.
- [EXTRACTED] depends_on community 12 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 9 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/bof_registry.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 0 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/commands/campaign.py imports modules/db.py.
- [EXTRACTED] depends_on community 13 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/commands/cloud_attacks.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 0 <-> 7 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control_migrated.py imports cli/assign.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_base.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/validators.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/host_policy.py) via `subprocess` (5 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/banner_config.py) -> [`core/safe_subprocess.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/core/safe_subprocess.py) via `subprocess` (5 hops)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py)
- [cycle] [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/auto_registry.py) -> [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/command_executor.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/auto_registry.py)
- [cycle] [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/auto_registry.py) -> [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/command_executor.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/modules/auto_registry.py)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_security_hardening_v5.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/tests/test_security_hardening_v5.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/lazyc2/blueprints/addons.py) (presentation)

## Open Questions

- Why do 5 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in cli/commands: utils changed?
- Should cli/commands: utils be split, given cohesion 0.55?

## Sources

- [`banner.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/banner.py)
- [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/aliases.py)
- [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/cli_enhancements.py)
- [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_base.py)
- [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/_dormancy.py)
- [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/anti_forensics.py)
- [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/applocker_bypass.py)
- [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/audit.py)
- [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/bitm.py)
- [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/campaign.py)
- [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/catalog.py)
- [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/cicd.py)
- [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/cloud.py)
- [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/command_and_control.py)
- [`cli/commands/command_and_control_migrated.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/command_and_control_migrated.py)
- [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/cred.py)
- [`cli/commands/cred_migrated.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/cred_migrated.py)
- [`cli/commands/crystal_ball.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/crystal_ball.py)
- [`cli/commands/defaults.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/defaults.py)
- [`cli/commands/demo.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/cli/commands/demo.py)
- *... and 105 more*
