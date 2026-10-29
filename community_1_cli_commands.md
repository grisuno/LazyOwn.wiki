# cli/commands

*Community 1 | 151 files | cohesion 0.51*

## Definition

This community groups 151 file(s) rooted at `cli/commands` with dominant language py (cohesion 0.51). Central symbols: `AESdecrypt`, `AESencrypt`, `AddonHotReloader`, `AddonInfo`, `AddonRegistry`, `AddonUpdateResult`, `AliasResolver`, `AntiForensicsCommandSet`. Core file: [`utils.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/utils.py) (126 symbols). Documented purpose: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación: 09/06/2024 Licencia: AGPL v3  Descripción: Este archivo contiene l.

## Files

### `cli/commands` (54 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/_base.py) | py | utility | 7 | yes |
| [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/_dormancy.py) | py | utility | 2 | yes |
| [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/anti_forensics.py) | py | utility | 7 | yes |

### `tests` (42 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/tests/test_addon_updater.py) | py | testing | 13 | yes |
| [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/tests/test_api_key_resolution.py) | py | testing | 9 | yes |
| [`tests/test_backdoor_random.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/tests/test_backdoor_random.py) | py | testing | 5 | yes |

### `modules` (28 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/addon_updater.py) | py | utility | 10 | yes |
| [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/beacon_config_builder.py) | py | infrastructure | 14 | yes |
| [`modules/bitm_engine.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/bitm_engine.py) | py | utility | 18 | yes |

### `cli` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py) | py | utility | 8 | yes |
| [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) | py | infrastructure | 120 | yes |
| [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/cli_enhancements.py) | py | utility | 69 | yes |

### `core` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/crypto.py) | py | utility | 7 | yes |
| [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/hardening.py) | py | utility | 34 | yes |

### `contrib/legacy` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`banner.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/banner.py) | py | utility | 3 | yes |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/utils.py) | py | utility | 126 | yes |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/backdoor/server.c) | c | utility | 1 | no |

### `scripts/devtools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/devtools/core_smoke.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/scripts/devtools/core_smoke.py) | py | utility | 4 | yes |

*... and 131 more files in this community.*


## Key Symbols

- `image_to_bash` (function, [`banner.py:26`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/banner.py#L26)) `def image_to_bash(image_path, image_res)`
- `list_png_files` (function, [`banner.py:50`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/banner.py#L50)) `def list_png_files()`
- `main` (function, [`banner.py:60`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/banner.py#L60)) `def main()`
- `_SafeFormatDict` (class, [`cli/aliases.py:29`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L29)) `class _SafeFormatDict(dict)` - ``str.format_map`` source that returns ``""`` for missing/None values.
- `__missing__` (method, [`cli/aliases.py:32`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L32)) `def __missing__(self, key)`
- `__getitem__` (method, [`cli/aliases.py:35`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L35)) `def __getitem__(self, key)`
- `_substitute` (function, [`cli/aliases.py:42`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L42)) `def _substitute(template, payload)` - Render ``template`` against ``payload`` placeholders.
- `template_placeholders` (function, [`cli/aliases.py:56`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L56)) `def template_placeholders(template)` - Return the ``{name}`` placeholders referenced by ``template``.
- `empty_placeholders` (function, [`cli/aliases.py:72`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L72)) `def empty_placeholders(template, context)` - Return placeholders whose rendered value against ``context`` is empty.
- `alias_with_trailing_args` (function, [`cli/aliases.py:77`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L77)) `def alias_with_trailing_args(expanded, original)` - Append the operator's trailing arguments to an expanded alias.
- `load_aliases` (function, [`cli/aliases.py:100`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py#L100)) `def load_aliases(payload, path, lazy)` - Return the cmd2 alias map.
- `BannerConfig` (class, [`cli/banner_config.py:59`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L59)) `class BannerConfig` - Centralised constants for the banner renderer and configurator.
- `ColorRegistry` (class, [`cli/banner_config.py:143`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L143)) `class ColorRegistry` - Named ANSI colors operators can assign to any segment.
- `names` (method, [`cli/banner_config.py:170`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L170)) `def names(self)`
- `has` (method, [`cli/banner_config.py:173`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L173)) `def has(self, name)`
- `resolve` (method, [`cli/banner_config.py:176`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L176)) `def resolve(self, name)`
- `cycle` (method, [`cli/banner_config.py:179`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L179)) `def cycle(self, current, direction)`
- `default_name` (method, [`cli/banner_config.py:187`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L187)) `def default_name(self)`
- `GlyphRegistry` (class, [`cli/banner_config.py:191`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L191)) `class GlyphRegistry` - Glyph slots used by the Neon Box renderer with cyclable choices.
- `slots` (method, [`cli/banner_config.py:212`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L212)) `def slots(self)`
- `choices` (method, [`cli/banner_config.py:215`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L215)) `def choices(self, slot)`
- `has` (method, [`cli/banner_config.py:218`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L218)) `def has(self, slot)`
- `default` (method, [`cli/banner_config.py:221`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L221)) `def default(self, slot)`
- `cycle` (method, [`cli/banner_config.py:225`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L225)) `def cycle(self, slot, current, direction)`
- `SegmentSpec` (class, [`cli/banner_config.py:237`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L237)) `class SegmentSpec` - Metadata describing a prompt segment available for toggling.
- `ColorPalette` (class, [`cli/banner_config.py:250`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L250)) `class ColorPalette` - ANSI escape codes for the box chrome itself.
- `RenderContext` (class, [`cli/banner_config.py:268`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L268)) `class RenderContext` - Pre-resolved data delivered to every :class:`SegmentRenderer`.
- `_bracketed` (function, [`cli/banner_config.py:293`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L293)) `def _bracketed(label, value, bullet, value_color, ctx, glyphs)` - Render one bracketed top-row segment with the chosen value color.
- `_middle` (function, [`cli/banner_config.py:307`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L307)) `def _middle(label, value, value_color, ctx, glyphs)` - Render one middle-row segment with the chosen value color.
- `SegmentRenderer` (class, [`cli/banner_config.py:314`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py#L314)) `class SegmentRenderer(ABC)` - Contract for a single prompt segment.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 455
- Cross-boundary resolved imports (EXTRACTED): 384

## Connections

- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 1 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/aliases.py imports core/config.py.
- [EXTRACTED] depends_on community 1 <-> 8 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.
- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/safe_exec.py.
- [EXTRACTED] depends_on community 11 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 6 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 0 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 12 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/cloud_attacks.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 9 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control_migrated.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 2 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/containers.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) via `subprocess` (0 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/engagement_hooks.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/parsers.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/cli_auth.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/palette.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/logging.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/enum.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/payload_schema.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/_base.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/utils.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/validators.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/param_registry.py) via `subprocess` (4 hops)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/lazy_loop.py) -> [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/loop_triggers.py) -> [`modules/trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/trigger_policy.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/mediation/hub.py) -> [`modules/mediation/telemetry_mediator.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/mediation/telemetry_mediator.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/skills/lazyown_mcp.py) -> [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/exploitgym_gym.py) -> [`modules/redteam_gym.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/modules/redteam_gym.py) be broken with an interface?
- Is the dangerous import `subprocess` in [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py) still required, or can it be isolated?
- What would break if the most connected file in cli/commands changed?
- Should cli/commands be split, given cohesion 0.51?

## Sources

- [`banner.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/banner.py)
- [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/aliases.py)
- [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/banner_config.py)
- [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/cli_enhancements.py)
- [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/_base.py)
- [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/_dormancy.py)
- [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/anti_forensics.py)
- [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/applocker_bypass.py)
- [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/audit.py)
- [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/bitm.py)
- [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/bof_registry.py)
- [`cli/commands/c2_profile.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/c2_profile.py)
- [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/campaign.py)
- [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/catalog.py)
- [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/cicd.py)
- [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/cloud.py)
- [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/command_and_control.py)
- [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/cred.py)
- [`cli/commands/cred_migrated.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/cred_migrated.py)
- [`cli/commands/crystal_ball.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/cli/commands/crystal_ball.py)
- *... and 131 more*
