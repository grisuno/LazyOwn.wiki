# cli

*Community 8 | 68 files | cohesion 0.49*

## Definition

This community groups 68 file(s) rooted at `tests` with dominant language py (cohesion 0.49). Central symbols: `AddonInfo`, `AddonRegistry`, `Alert`, `App`, `AutoSuggestEngine`, `BinarySpec`, `BinaryStatus`, `ChainModeConfig`. Core file: [`tests/test_command_palette.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_command_palette.py) (238 symbols). Documented purpose: LazyOwn CLI infrastructure.  Tier 2 introduces a declarative, modular layer above `[`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazyown.py)`:  - `[`cli/aliases.yaml`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.yaml)` and :func:`cli.aliases.load_aliases` p.

## Files

### `tests` (30 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_autosuggest.py) | py | testing | 41 | yes |
| [`tests/test_chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_chain_mode.py) | py | testing | 28 | yes |
| [`tests/test_command_form.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_command_form.py) | py | testing | 13 | yes |
| [`tests/test_command_palette.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_command_palette.py) | py | testing | 238 | yes |
| [`tests/test_console_stdio.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_console_stdio.py) | py | testing | 14 | yes |

### `cli` (28 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/__init__.py) | py | utility | 0 | yes |
| [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py) | py | utility | 27 | yes |
| [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/chain_mode.py) | py | utility | 23 | yes |
| [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_explorer.py) | py | utility | 7 | yes |
| [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_form.py) | py | utility | 31 | yes |

### `core` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/console.py) | py | utility | 11 | yes |
| [`core/error_advice.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/error_advice.py) | py | utility | 5 | yes |
| [`core/profiles.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/profiles.py) | py | utility | 3 | yes |
| [`core/safe_console.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/safe_console.py) | py | utility | 5 | yes |
| [`core/text_utils.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/text_utils.py) | py | utility | 1 | yes |

### `modules` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/goals.py) | py | utility | 13 | yes |
| [`modules/privesc_predictor.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/privesc_predictor.py) | py | utility | 17 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazy_sentinel4.py) | py | utility | 47 | no |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py) | py | presentation | 16 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/palette.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/mcp_tools/palette.py) | py | utility | 1 | yes |

*... and 48 more files in this community.*


## Key Symbols

- `SuggestionContext` (class, [`cli/autosuggest.py:50`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L50)) `class SuggestionContext` - Inputs available to every suggestion provider.
- `Suggestion` (class, [`cli/autosuggest.py:71`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L71)) `class Suggestion` - One next-command suggestion with its rationale.
- `SuggestionProvider` (class, [`cli/autosuggest.py:92`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L92)) `class SuggestionProvider(Protocol)` - Provider contract: examine context, return one suggestion or ``None``.
- `suggest` (method, [`cli/autosuggest.py:95`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L95)) `def suggest(self, context)`
- `CompositeProvider` (class, [`cli/autosuggest.py:98`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L98)) `class CompositeProvider` - Aggregator that returns the highest-scoring suggestion across providers.
- `__init__` (method, [`cli/autosuggest.py:105`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L105)) `def __init__(self, providers)` - Store the provider chain.
- `suggest` (method, [`cli/autosuggest.py:115`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L115)) `def suggest(self, context)` - Return the best suggestion across the chain, or ``None``.
- `KillChainProvider` (class, [`cli/autosuggest.py:134`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L134)) `class KillChainProvider` - Provider backed by the static kill-chain adjacency map.
- `__init__` (method, [`cli/autosuggest.py:143`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L143)) `def __init__(self, chain, phase_priority)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:162`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L162)) `def suggest(self, context)` - Return the first unseen adjacency, or phase fallback, or ``None``.
- `GraphProvider` (class, [`cli/autosuggest.py:189`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L189)) `class GraphProvider` - Provider backed by the graphify knowledge-graph advisor.
- `__init__` (method, [`cli/autosuggest.py:197`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L197)) `def __init__(self, advisor)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:221`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L221)) `def suggest(self, context)` - Query the advisor and adapt the top result to a :class:`Suggestion`.
- `AutoSuggestEngine` (class, [`cli/autosuggest.py:245`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L245)) `class AutoSuggestEngine` - Stateful holder for the active ghost-text suggestion.
- `__init__` (method, [`cli/autosuggest.py:254`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L254)) `def __init__(self, provider)` - Store the provider and enabled flag.
- `enabled` (method, [`cli/autosuggest.py:270`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L270)) `def enabled(self)` - Whether the engine refreshes suggestions on each command.
- `set_enabled` (method, [`cli/autosuggest.py:274`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L274)) `def set_enabled(self, value)` - Toggle the engine without losing the provider chain.
- `current` (method, [`cli/autosuggest.py:284`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L284)) `def current(self)` - Return the suggestion last computed, or ``None`` when cleared.
- `clear` (method, [`cli/autosuggest.py:288`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L288)) `def clear(self)` - Drop the active suggestion (called after accept or abort).
- `refresh` (method, [`cli/autosuggest.py:292`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L292)) `def refresh(self, context)` - Recompute the suggestion from the provider chain.
- `accept` (method, [`cli/autosuggest.py:309`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L309)) `def accept(self)` - Return the active command string and clear the suggestion.
- `display_text` (method, [`cli/autosuggest.py:317`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L317)) `def display_text(self)` - Return the ANSI-coloured ghost-text fragment for legacy callers.
- `_truncate` (function, [`cli/autosuggest.py:335`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L335)) `def _truncate(value, max_len)` - Return ``value`` shortened to ``max_len`` characters with an ellipsis.
- `format_hint_line` (function, [`cli/autosuggest.py:342`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L342)) `def format_hint_line(suggestion)` - Build the dim hint string surfaced after each command.
- `render_hint_line` (function, [`cli/autosuggest.py:375`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L375)) `def render_hint_line(engine)` - Print one dim hint line for the engine's active suggestion.
- `_hint_console` (function, [`cli/autosuggest.py:411`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L411)) `def _hint_console()` - Return a lazily-initialised :class:`rich.console.Console`.
- `build_default_engine` (function, [`cli/autosuggest.py:427`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py#L427)) `def build_default_engine(advisor, chain, phase_priority)` - Wire the canonical provider chain used by the cmd2 shell.
- `_ChainEscExit` (class, [`cli/chain_mode.py:73`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/chain_mode.py#L73)) `class _ChainEscExit(Exception)` - Internal signal: the operator pressed ESC at the chain prompt.
- `_read_line_unix` (function, [`cli/chain_mode.py:77`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/chain_mode.py#L77)) `def _read_line_unix(prompt)` - Read one line in raw TTY mode, honouring ESC, Ctrl+C and backspace.
- `_read_line_windows` (function, [`cli/chain_mode.py:136`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/chain_mode.py#L136)) `def _read_line_windows(prompt)` - Read one line on Windows, honouring ESC, Ctrl+C and backspace.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 269
- Cross-boundary resolved imports (EXTRACTED): 172

## Connections

- [EXTRACTED] depends_on community 8 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 8 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/registry.py.
- [EXTRACTED] depends_on community 8 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/chain_mode.py imports core/logging.py.
- [EXTRACTED] depends_on community 7 <-> 8 (strength 0.9): Extracted import edge crosses communities: cli/command_chain.py imports cli/reactive_hints.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/console.py) via `subprocess` (5 hops)
- [layer strict] [`tests/test_exploration_and_addons.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_exploration_and_addons.py) (testing) -> [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/exploration_view.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py) (presentation)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazy_sentinel4.py))? What purpose do they serve?
- What would break if the most connected file in cli changed?
- Should cli be split, given cohesion 0.49?

## Sources

- [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/__init__.py)
- [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/autosuggest.py)
- [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/chain_mode.py)
- [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_explorer.py)
- [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/command_form.py)
- [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/help_ui.py)
- [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/config_status.py)
- [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/contextual_help.py)
- [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/doctor.py)
- [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/exploration_view.py)
- [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/marketplace_config.py)
- [`cli/noise_verbs.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/noise_verbs.py)
- [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette.py)
- [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette_command.py)
- [`cli/palette_graph.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette_graph.py)
- [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette_overlay.py)
- [`cli/palette_telemetry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/palette_telemetry.py)
- [`cli/phase_labels.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/phase_labels.py)
- [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/protips.py)
- [`cli/reactive_hints.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/reactive_hints.py)
- *... and 48 more*
