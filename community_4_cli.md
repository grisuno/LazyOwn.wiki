# cli

*Community 4 | 112 files | cohesion 0.56*

## Definition

This community groups 112 file(s) rooted at `tests` with dominant language py (cohesion 0.56). Central symbols: `AddonInfo`, `AddonRegistry`, `Alert`, `App`, `AutoSuggestEngine`, `BackendAdapterSpec`, `BackendRegistry`, `BackendRegistrySpec`. Core file: [`tests/test_command_palette.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_command_palette.py) (238 symbols). Documented purpose: LazyOwn CLI infrastructure.  Tier 2 introduces a declarative, modular layer above `[`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/lazyown.py)`:  - `[`cli/aliases.yaml`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/aliases.yaml)` and :func:`cli.aliases.load_aliases` p.

## Files

### `tests` (50 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_autosuggest.py) | py | testing | 41 | yes |
| [`tests/test_chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_chain_mode.py) | py | testing | 28 | yes |
| [`tests/test_command_form.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_command_form.py) | py | testing | 13 | yes |

### `cli` (39 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/__init__.py) | py | utility | 0 | yes |
| [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py) | py | utility | 27 | yes |
| [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/chain_mode.py) | py | utility | 23 | yes |

### `skills/mcp_tools` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/graph_neighbors.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/skills/mcp_tools/graph_neighbors.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/graph_search.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/skills/mcp_tools/graph_search.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/graph_suggest_next.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/skills/mcp_tools/graph_suggest_next.py) | py | utility | 1 | yes |

### `cli/commands` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/__init__.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/__init__.py) | py | utility | 0 | yes |
| [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/_dormancy.py) | py | utility | 2 | yes |
| [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py) | py | presentation | 16 | yes |

### `core` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/core/console.py) | py | utility | 11 | yes |
| [`core/error_advice.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/core/error_advice.py) | py | utility | 5 | yes |
| [`core/profiles.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/core/profiles.py) | py | utility | 3 | yes |

### `modules` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/engage_summary.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/modules/engage_summary.py) | py | utility | 8 | yes |
| [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/modules/enrich.py) | py | utility | 11 | yes |
| [`modules/evidence.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/modules/evidence.py) | py | utility | 10 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/lazy_sentinel4.py) | py | utility | 47 | no |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/skills/unified_orchestrator.py) | py | utility | 59 | yes |

*... and 92 more files in this community.*


## Key Symbols

- `SuggestionContext` (class, [`cli/autosuggest.py:50`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L50)) `class SuggestionContext` - Inputs available to every suggestion provider.
- `Suggestion` (class, [`cli/autosuggest.py:71`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L71)) `class Suggestion` - One next-command suggestion with its rationale.
- `SuggestionProvider` (class, [`cli/autosuggest.py:92`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L92)) `class SuggestionProvider(Protocol)` - Provider contract: examine context, return one suggestion or ``None``.
- `suggest` (method, [`cli/autosuggest.py:95`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L95)) `def suggest(self, context)`
- `CompositeProvider` (class, [`cli/autosuggest.py:98`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L98)) `class CompositeProvider` - Aggregator that returns the highest-scoring suggestion across providers.
- `__init__` (method, [`cli/autosuggest.py:105`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L105)) `def __init__(self, providers)` - Store the provider chain.
- `suggest` (method, [`cli/autosuggest.py:115`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L115)) `def suggest(self, context)` - Return the best suggestion across the chain, or ``None``.
- `KillChainProvider` (class, [`cli/autosuggest.py:134`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L134)) `class KillChainProvider` - Provider backed by the static kill-chain adjacency map.
- `__init__` (method, [`cli/autosuggest.py:143`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L143)) `def __init__(self, chain, phase_priority)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:162`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L162)) `def suggest(self, context)` - Return the first unseen adjacency, or phase fallback, or ``None``.
- `GraphProvider` (class, [`cli/autosuggest.py:189`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L189)) `class GraphProvider` - Provider backed by the graphify knowledge-graph advisor.
- `__init__` (method, [`cli/autosuggest.py:197`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L197)) `def __init__(self, advisor)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:221`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L221)) `def suggest(self, context)` - Query the advisor and adapt the top result to a :class:`Suggestion`.
- `AutoSuggestEngine` (class, [`cli/autosuggest.py:245`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L245)) `class AutoSuggestEngine` - Stateful holder for the active ghost-text suggestion.
- `__init__` (method, [`cli/autosuggest.py:254`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L254)) `def __init__(self, provider)` - Store the provider and enabled flag.
- `enabled` (method, [`cli/autosuggest.py:270`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L270)) `def enabled(self)` - Whether the engine refreshes suggestions on each command.
- `set_enabled` (method, [`cli/autosuggest.py:274`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L274)) `def set_enabled(self, value)` - Toggle the engine without losing the provider chain.
- `current` (method, [`cli/autosuggest.py:284`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L284)) `def current(self)` - Return the suggestion last computed, or ``None`` when cleared.
- `clear` (method, [`cli/autosuggest.py:288`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L288)) `def clear(self)` - Drop the active suggestion (called after accept or abort).
- `refresh` (method, [`cli/autosuggest.py:292`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L292)) `def refresh(self, context)` - Recompute the suggestion from the provider chain.
- `accept` (method, [`cli/autosuggest.py:309`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L309)) `def accept(self)` - Return the active command string and clear the suggestion.
- `display_text` (method, [`cli/autosuggest.py:317`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L317)) `def display_text(self)` - Return the ANSI-coloured ghost-text fragment for legacy callers.
- `_truncate` (function, [`cli/autosuggest.py:335`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L335)) `def _truncate(value, max_len)` - Return ``value`` shortened to ``max_len`` characters with an ellipsis.
- `format_hint_line` (function, [`cli/autosuggest.py:342`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L342)) `def format_hint_line(suggestion)` - Build the dim hint string surfaced after each command.
- `render_hint_line` (function, [`cli/autosuggest.py:375`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L375)) `def render_hint_line(engine)` - Print one dim hint line for the engine's active suggestion.
- `_hint_console` (function, [`cli/autosuggest.py:411`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L411)) `def _hint_console()` - Return a lazily-initialised :class:`rich.console.Console`.
- `build_default_engine` (function, [`cli/autosuggest.py:427`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py#L427)) `def build_default_engine(advisor, chain, phase_priority)` - Wire the canonical provider chain used by the cmd2 shell.
- `_ChainEscExit` (class, [`cli/chain_mode.py:73`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/chain_mode.py#L73)) `class _ChainEscExit(Exception)` - Internal signal: the operator pressed ESC at the chain prompt.
- `_read_line_unix` (function, [`cli/chain_mode.py:77`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/chain_mode.py#L77)) `def _read_line_unix(prompt)` - Read one line in raw TTY mode, honouring ESC, Ctrl+C and backspace.
- `_read_line_windows` (function, [`cli/chain_mode.py:136`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/chain_mode.py#L136)) `def _read_line_windows(prompt)` - Read one line on Windows, honouring ESC, Ctrl+C and backspace.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 396
- Cross-boundary resolved imports (EXTRACTED): 283

## Connections

- [EXTRACTED] depends_on community 4 <-> 7 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/chain_mode.py imports core/logging.py.
- [EXTRACTED] depends_on community 6 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/command_chain.py imports cli/reactive_hints.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/_dormancy.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/palette.py) via `subprocess` (2 hops)
- [layer strict] [`tests/test_exploration_and_addons.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_exploration_and_addons.py) (testing) -> [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/exploration_view.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py) (presentation)
- [dataflow UNCHECKED_ALLOC] [`cli/commands/misc_migrated.py:333`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/misc_migrated.py#L333) `do_suggest_next` `_idx`: Result of allocator stored in `_idx` is never checked against NULL.

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`lazy_sentinel4.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/lazy_sentinel4.py))? What purpose do they serve?
- What would break if the most connected file in cli changed?
- Should cli be split, given cohesion 0.56?

## Sources

- [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/__init__.py)
- [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/autosuggest.py)
- [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/chain_mode.py)
- [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/command_explorer.py)
- [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/command_form.py)
- [`cli/commands/__init__.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/__init__.py)
- [`cli/commands/_dormancy.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/_dormancy.py)
- [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/help_ui.py)
- [`cli/commands/misc_migrated.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/misc_migrated.py)
- [`cli/commands/orchestration.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/commands/orchestration.py)
- [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/config_status.py)
- [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/contextual_help.py)
- [`cli/dashboard_layout.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/dashboard_layout.py)
- [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/dashboard_tui.py)
- [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/doctor.py)
- [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/exploration_view.py)
- [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/graph_advisor.py)
- [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/graph_overlay.py)
- [`cli/killchain.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/killchain.py)
- [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/cli/marketplace_config.py)
- *... and 92 more*
