# cli/commands

*Community 1 | 162 files | cohesion 0.48*

## Definition

This community groups 162 file(s) rooted at `cli/commands` with dominant language py (cohesion 0.48). Central symbols: `AESdecrypt`, `AESencrypt`, `AdLabCaptureSpec`, `AdLabCatalogueSpec`, `AdLabGymDefinitionsSpec`, `AdLabRuntimeSpec`, `AntiForensicsCommandSet`, `AppLockerBypassCommandSet`. Core file: [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/utils.py) (126 symbols). Documented purpose: Autor: Gris Iscomeback Correo electrónico: grisiscomeback[at]gmail[dot]com Fecha de creación: 09/06/2024 Licencia: AGPL v3  Descripción: Este archivo contiene l.

## Files

### `cli/commands` (68 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/_base.py) | py | utility | 7 | yes |
| [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/anti_forensics.py) | py | utility | 7 | yes |
| [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/applocker_bypass.py) | py | utility | 9 | yes |
| [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/bitm.py) | py | utility | 8 | yes |

### `tests` (49 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ad_lab_gym.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_ad_lab_gym.py) | py | testing | 25 | yes |
| [`tests/test_api_key_resolution.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_api_key_resolution.py) | py | testing | 9 | yes |
| [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_atomic_exploit_bridge.py) | py | testing | 38 | yes |

### `modules` (24 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py) | py | utility | 0 | no |
| [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_cli.py) | py | utility | 11 | yes |
| [`modules/bitm_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/bitm_engine.py) | py | utility | 18 | yes |

### `core` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/crypto.py) | py | utility | 7 | yes |
| [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/hardening.py) | py | utility | 34 | yes |
| [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/host_policy.py) | py | business_logic | 3 | yes |

### `cli` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) | py | infrastructure | 120 | yes |
| [`cli/config_history.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/config_history.py) | py | infrastructure | 9 | yes |
| [`cli/confirm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/confirm.py) | py | utility | 2 | yes |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`banner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/banner.py) | py | utility | 3 | yes |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/utils.py) | py | utility | 126 | yes |

### `modules/loop` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/loop/worker_gating.py) | py | utility | 7 | no |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/list_modules.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_modules.py) | py | utility | 1 | yes |

*... and 142 more files in this community.*


## Key Symbols

- `image_to_bash` (function, [`banner.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/banner.py#L26)) `def image_to_bash(image_path, image_res)`
- `list_png_files` (function, [`banner.py:50`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/banner.py#L50)) `def list_png_files()`
- `main` (function, [`banner.py:60`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/banner.py#L60)) `def main()`
- `BannerConfig` (class, [`cli/banner_config.py:59`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L59)) `class BannerConfig` - Centralised constants for the banner renderer and configurator.
- `ColorRegistry` (class, [`cli/banner_config.py:143`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L143)) `class ColorRegistry` - Named ANSI colors operators can assign to any segment.
- `names` (method, [`cli/banner_config.py:170`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L170)) `def names(self)`
- `has` (method, [`cli/banner_config.py:173`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L173)) `def has(self, name)`
- `resolve` (method, [`cli/banner_config.py:176`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L176)) `def resolve(self, name)`
- `cycle` (method, [`cli/banner_config.py:179`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L179)) `def cycle(self, current, direction)`
- `default_name` (method, [`cli/banner_config.py:187`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L187)) `def default_name(self)`
- `GlyphRegistry` (class, [`cli/banner_config.py:191`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L191)) `class GlyphRegistry` - Glyph slots used by the Neon Box renderer with cyclable choices.
- `slots` (method, [`cli/banner_config.py:212`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L212)) `def slots(self)`
- `choices` (method, [`cli/banner_config.py:215`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L215)) `def choices(self, slot)`
- `has` (method, [`cli/banner_config.py:218`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L218)) `def has(self, slot)`
- `default` (method, [`cli/banner_config.py:221`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L221)) `def default(self, slot)`
- `cycle` (method, [`cli/banner_config.py:225`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L225)) `def cycle(self, slot, current, direction)`
- `SegmentSpec` (class, [`cli/banner_config.py:237`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L237)) `class SegmentSpec` - Metadata describing a prompt segment available for toggling.
- `ColorPalette` (class, [`cli/banner_config.py:250`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L250)) `class ColorPalette` - ANSI escape codes for the box chrome itself.
- `RenderContext` (class, [`cli/banner_config.py:268`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L268)) `class RenderContext` - Pre-resolved data delivered to every :class:`SegmentRenderer`.
- `_bracketed` (function, [`cli/banner_config.py:293`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L293)) `def _bracketed(label, value, bullet, value_color, ctx, glyphs)` - Render one bracketed top-row segment with the chosen value color.
- `_middle` (function, [`cli/banner_config.py:307`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L307)) `def _middle(label, value, value_color, ctx, glyphs)` - Render one middle-row segment with the chosen value color.
- `SegmentRenderer` (class, [`cli/banner_config.py:314`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L314)) `class SegmentRenderer(ABC)` - Contract for a single prompt segment.
- `spec` (method, [`cli/banner_config.py:319`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L319)) `def spec(self)`
- `render` (method, [`cli/banner_config.py:322`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L322)) `def render(self, ctx, cfg, color, glyphs)`
- `UserHostSegment` (class, [`cli/banner_config.py:325`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L325)) `class UserHostSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:336`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L336)) `def render(self, ctx, cfg, color, glyphs)`
- `IfaceSegment` (class, [`cli/banner_config.py:340`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L340)) `class IfaceSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:351`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L351)) `def render(self, ctx, cfg, color, glyphs)`
- `LhostSegment` (class, [`cli/banner_config.py:359`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L359)) `class LhostSegment(SegmentRenderer)`
- `render` (method, [`cli/banner_config.py:370`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py#L370)) `def render(self, ctx, cfg, color, glyphs)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 469
- Cross-boundary resolved imports (EXTRACTED): 562

## Connections

- [EXTRACTED] depends_on community 7 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 5 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/crypto.py.
- [EXTRACTED] depends_on community 1 <-> 10 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.
- [EXTRACTED] depends_on community 3 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/command_form.py imports cli/commands/containers.py.
- [EXTRACTED] depends_on community 16 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 2 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/automation.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 12 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/bof_registry.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/commands/c2_session.py imports modules/c2_surfaces.py.
- [EXTRACTED] depends_on community 0 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 17 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/cloud_attacks.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) via `subprocess` (0 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/parsers.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/engagement_hooks.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/cli_auth.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/palette.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/payload_schema.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/enum.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/llm_factory.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/param_registry.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/_base.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/validators.py) via `subprocess` (4 hops)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`cli/commands/exploitdb.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/exploitdb.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/loop/worker_agentic.py) -> [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/harness.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py) -> [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/hardening.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/credential_vault.py) be broken with an interface?
- Is the dangerous import `subprocess` in [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py) still required, or can it be isolated?
- What would break if the most connected file in cli/commands changed?
- Should cli/commands be split, given cohesion 0.48?

## Sources

- [`banner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/banner.py)
- [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/banner_config.py)
- [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/_base.py)
- [`cli/commands/anti_forensics.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/anti_forensics.py)
- [`cli/commands/applocker_bypass.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/applocker_bypass.py)
- [`cli/commands/bitm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/bitm.py)
- [`cli/commands/c2_profile.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/c2_profile.py)
- [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/c2_session.py)
- [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/campaign.py)
- [`cli/commands/catalog.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/catalog.py)
- [`cli/commands/cicd.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/cicd.py)
- [`cli/commands/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/cli_auth.py)
- [`cli/commands/cloud.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/cloud.py)
- [`cli/commands/collaboration.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/collaboration.py)
- [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/command_and_control.py)
- [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/containers.py)
- [`cli/commands/cred.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/cred.py)
- [`cli/commands/cred_migrated.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/cred_migrated.py)
- [`cli/commands/crystal_ball.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/crystal_ball.py)
- [`cli/commands/database.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/database.py)
- *... and 142 more*
