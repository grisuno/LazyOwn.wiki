# cli/commands

*Community 2 | 181 files | cohesion 0.48*

## Definition

This community groups 181 file(s) rooted at `tests` with dominant language py (cohesion 0.48). Central symbols: `AdLabCaptureSpec`, `AdLabCatalogueSpec`, `AdLabGymDefinitionsSpec`, `AdLabRuntimeSpec`, `AntiForensicsCommandSet`, `AppLockerBypassCommandSet`, `AutoFireCommandSet`, `BannerConfig`. Core file: [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) (127 symbols). Documented purpose: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación: 09/06/2024 Licencia: AGPL v3  Descripción: Este archivo contiene l.

## Files

### `tests` (67 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ad_lab_gym.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_ad_lab_gym.py) | py | testing | 25 | yes |
| [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_api_key_resolution.py) | py | testing | 9 | yes |
| [`tests/test_backdoor_random.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_backdoor_random.py) | py | testing | 5 | yes |

### `cli/commands` (66 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_base.py) | py | utility | 7 | yes |
| [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_dormancy.py) | py | utility | 2 | yes |
| [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/anti_forensics.py) | py | utility | 7 | yes |

### `modules` (22 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/__init__.py) | py | utility | 0 | no |
| [`modules/bitm_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/bitm_engine.py) | py | utility | 18 | yes |

### `cli` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) | py | infrastructure | 120 | yes |
| [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/command_registration.py) | py | utility | 13 | yes |

### `core` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/defaults.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/defaults.py) | py | utility | 8 | yes |
| [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/hardening.py) | py | utility | 34 | yes |

### `modules/loop` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) | py | utility | 19 | no |
| [`modules/loop/evidence.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/evidence.py) | py | utility | 10 | yes |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`banner.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/banner.py) | py | utility | 3 | yes |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) | py | utility | 127 | yes |

### `contrib/legacy` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/backdoor/server.c) | c | utility | 1 | no |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) | py | utility | 5 | yes |

*... and 161 more files in this community.*


## Key Symbols

- `image_to_bash` (function, [`banner.py:26`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/banner.py#L26)) `def image_to_bash(image_path, image_res)`
- `list_png_files` (function, [`banner.py:50`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/banner.py#L50)) `def list_png_files()`
- `main` (function, [`banner.py:60`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/banner.py#L60)) `def main()`
- `BannerConfig` (class, [`cli/banner_config.py:59`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L59)) `class BannerConfig` - Centralised constants for the banner renderer and configurator.
- `ColorRegistry` (class, [`cli/banner_config.py:143`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L143)) `class ColorRegistry` - Named ANSI colors operators can assign to any segment.
- `names` (method, [`cli/banner_config.py:170`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L170)) `def names(self)`
- `has` (method, [`cli/banner_config.py:173`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L173)) `def has(self, name)`
- `resolve` (method, [`cli/banner_config.py:176`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L176)) `def resolve(self, name)`
- `cycle` (method, [`cli/banner_config.py:179`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L179)) `def cycle(self, current, direction)`
- `default_name` (method, [`cli/banner_config.py:187`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L187)) `def default_name(self)`
- `GlyphRegistry` (class, [`cli/banner_config.py:191`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L191)) `class GlyphRegistry` - Glyph slots used by the Neon Box renderer with cyclable choices.
- `slots` (method, [`cli/banner_config.py:212`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L212)) `def slots(self)`
- `choices` (method, [`cli/banner_config.py:215`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L215)) `def choices(self, slot)`
- `has` (method, [`cli/banner_config.py:218`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L218)) `def has(self, slot)`
- `default` (method, [`cli/banner_config.py:221`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L221)) `def default(self, slot)`
- `cycle` (method, [`cli/banner_config.py:225`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L225)) `def cycle(self, slot, current, direction)`
- `SegmentSpec` (class, [`cli/banner_config.py:237`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L237)) `class SegmentSpec` - Metadata describing a prompt segment available for toggling.
- `ColorPalette` (class, [`cli/banner_config.py:250`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L250)) `class ColorPalette` - ANSI escape codes for the box chrome itself.
- `RenderContext` (class, [`cli/banner_config.py:268`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L268)) `class RenderContext` - Pre-resolved data delivered to every :class:`SegmentRenderer`.
- `_bracketed` (function, [`cli/banner_config.py:293`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L293)) `def _bracketed(label, value, bullet, value_color, ctx, glyphs)` - Render one bracketed top-row segment with the chosen value color.
- `_middle` (function, [`cli/banner_config.py:307`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L307)) `def _middle(label, value, value_color, ctx, glyphs)` - Render one middle-row segment with the chosen value color.
- `SegmentRenderer` (class, [`cli/banner_config.py:314`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L314)) `class SegmentRenderer(ABC)` - Contract for a single prompt segment.
- `spec` (method, [`cli/banner_config.py:319`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L319)) `def spec(self)`
- `render` (method, [`cli/banner_config.py:322`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L322)) `def render(self, ctx, cfg, color, glyphs)`
- `UserHostSegment` (class, [`cli/banner_config.py:325`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L325)) `class UserHostSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:336`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L336)) `def render(self, ctx, cfg, color, glyphs)`
- `IfaceSegment` (class, [`cli/banner_config.py:340`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L340)) `class IfaceSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:351`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L351)) `def render(self, ctx, cfg, color, glyphs)`
- `LhostSegment` (class, [`cli/banner_config.py:359`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L359)) `class LhostSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:370`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py#L370)) `def render(self, ctx, cfg, color, glyphs)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 519
- Cross-boundary resolved imports (EXTRACTED): 660

## Connections

- [EXTRACTED] depends_on community 6 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 2 <-> 10 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.
- [EXTRACTED] depends_on community 2 <-> 9 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/safe_exec.py.
- [EXTRACTED] depends_on community 2 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports cli/engagement_hooks.py.
- [EXTRACTED] depends_on community 14 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 2 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/commands/c2_profile.py imports modules/c2_profile_engine.py.
- [EXTRACTED] depends_on community 5 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 15 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/cloud_attacks.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/containers.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) via `subprocess` (0 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/engagement_hooks.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/cli_auth.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/parsers.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/logging.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/palette.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/validators.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_base.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/param_registry.py) via `subprocess` (4 hops)

## Open Questions

- Why do 7 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/__init__.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/loop/engine_tasks.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/autonomous_exploit_engine.py) -> [`modules/exploit_engine/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/__init__.py) -> [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/execution.py) -> [`modules/exploit_engine/outcomes.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/exploit_engine/outcomes.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/atomic_exploit_bridge.py) -> [`modules/php2shell_rce.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/php2shell_rce.py) be broken with an interface?
- Is the dangerous import `subprocess` in [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) still required, or can it be isolated?
- What would break if the most connected file in cli/commands changed?
- Should cli/commands be split, given cohesion 0.48?

## Sources

- [`banner.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/banner.py)
- [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py)
- [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/command_registration.py)
- [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_base.py)
- [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_dormancy.py)
- [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/anti_forensics.py)
- [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/applocker_bypass.py)
- [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/bitm.py)
- [`cli/commands/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/browser_sync.py)
- [`cli/commands/c2_profile.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/c2_profile.py)
- [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/c2_session.py)
- [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/campaign.py)
- [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/catalog.py)
- [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/cicd.py)
- [`cli/commands/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/cli_auth.py)
- [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/cloud.py)
- [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/collaboration.py)
- [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/cred.py)
- [`cli/commands/crystal_ball.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/crystal_ball.py)
- [`cli/commands/daemon_ctl.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/daemon_ctl.py)
- *... and 161 more*
