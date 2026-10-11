# cli: status_bar

*Community 4 | 61 files | cohesion 0.51*

## Definition

This community groups 61 file(s) rooted at `tests` with dominant language py (cohesion 0.51). Central symbols: `AptPlaybook`, `AptPlaybookEngine`, `AtomicTestRef`, `AutoSuggestEngine`, `CalderaAbilityRef`, `CategoryResolver`, `CategorySpec`, `ChainModeConfig`. Core file: [`tests/test_command_palette.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_command_palette.py) (238 symbols). Documented purpose: LazyOwn CLI infrastructure.  Tier 2 introduces a declarative, modular layer above `[`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/lazyown.py)`:  - `[`cli/aliases.yaml`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/aliases.yaml)` and :func:`cli.aliases.load_aliases` p.

## Files

### `cli` (26 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/__init__.py) | py | utility | 0 | yes |
| [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py) | py | utility | 27 | yes |
| [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/chain_mode.py) | py | utility | 23 | yes |
| [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/command_form.py) | py | utility | 31 | yes |
| [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/contextual_help.py) | py | utility | 10 | yes |
| [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/graph_advisor.py) | py | utility | 52 | yes |

### `tests` (26 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_autosuggest.py) | py | testing | 41 | yes |
| [`tests/test_chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_chain_mode.py) | py | testing | 28 | yes |
| [`tests/test_command_form.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_command_form.py) | py | testing | 13 | yes |
| [`tests/test_command_palette.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_command_palette.py) | py | testing | 238 | yes |
| [`tests/test_evidence_hints.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/tests/test_evidence_hints.py) | py | testing | 35 | yes |

### `poc_tui` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`poc_tui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/poc_tui/__main__.py) | py | utility | 0 | yes |
| [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/poc_tui/app.py) | py | utility | 47 | yes |
| [`poc_tui/run.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/poc_tui/run.py) | py | utility | 1 | yes |
| [`poc_tui/test_app.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/poc_tui/test_app.py) | py | testing | 56 | yes |

### `core` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/safe_console.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/core/safe_console.py) | py | utility | 5 | yes |
| [`core/text_utils.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/core/text_utils.py) | py | utility | 1 | yes |

### `modules` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/modules/apt_playbooks.py) | py | utility | 15 | yes |
| [`modules/lazyk8s.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/modules/lazyk8s.py) | py | utility | 32 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/commands/containers.py) | py | infrastructure | 7 | yes |

*... and 41 more files in this community.*


## Key Symbols

- `SuggestionContext` (class, [`cli/autosuggest.py:50`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L50)) `class SuggestionContext` - Inputs available to every suggestion provider.
- `Suggestion` (class, [`cli/autosuggest.py:71`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L71)) `class Suggestion` - One next-command suggestion with its rationale.
- `SuggestionProvider` (class, [`cli/autosuggest.py:92`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L92)) `class SuggestionProvider(Protocol)` - Provider contract: examine context, return one suggestion or ``None``.
- `suggest` (method, [`cli/autosuggest.py:95`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L95)) `def suggest(self, context)`
- `CompositeProvider` (class, [`cli/autosuggest.py:98`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L98)) `class CompositeProvider` - Aggregator that returns the highest-scoring suggestion across providers.
- `__init__` (method, [`cli/autosuggest.py:105`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L105)) `def __init__(self, providers)` - Store the provider chain.
- `suggest` (method, [`cli/autosuggest.py:115`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L115)) `def suggest(self, context)` - Return the best suggestion across the chain, or ``None``.
- `KillChainProvider` (class, [`cli/autosuggest.py:134`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L134)) `class KillChainProvider` - Provider backed by the static kill-chain adjacency map.
- `__init__` (method, [`cli/autosuggest.py:143`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L143)) `def __init__(self, chain, phase_priority)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:162`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L162)) `def suggest(self, context)` - Return the first unseen adjacency, or phase fallback, or ``None``.
- `GraphProvider` (class, [`cli/autosuggest.py:189`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L189)) `class GraphProvider` - Provider backed by the graphify knowledge-graph advisor.
- `__init__` (method, [`cli/autosuggest.py:197`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L197)) `def __init__(self, advisor)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:221`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L221)) `def suggest(self, context)` - Query the advisor and adapt the top result to a :class:`Suggestion`.
- `AutoSuggestEngine` (class, [`cli/autosuggest.py:245`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L245)) `class AutoSuggestEngine` - Stateful holder for the active ghost-text suggestion.
- `__init__` (method, [`cli/autosuggest.py:254`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L254)) `def __init__(self, provider)` - Store the provider and enabled flag.
- `enabled` (method, [`cli/autosuggest.py:270`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L270)) `def enabled(self)` - Whether the engine refreshes suggestions on each command.
- `set_enabled` (method, [`cli/autosuggest.py:274`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L274)) `def set_enabled(self, value)` - Toggle the engine without losing the provider chain.
- `current` (method, [`cli/autosuggest.py:284`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L284)) `def current(self)` - Return the suggestion last computed, or ``None`` when cleared.
- `clear` (method, [`cli/autosuggest.py:288`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L288)) `def clear(self)` - Drop the active suggestion (called after accept or abort).
- `refresh` (method, [`cli/autosuggest.py:292`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L292)) `def refresh(self, context)` - Recompute the suggestion from the provider chain.
- `accept` (method, [`cli/autosuggest.py:309`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L309)) `def accept(self)` - Return the active command string and clear the suggestion.
- `display_text` (method, [`cli/autosuggest.py:317`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L317)) `def display_text(self)` - Return the ANSI-coloured ghost-text fragment for legacy callers.
- `_truncate` (method, [`cli/autosuggest.py:335`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L335)) `def _truncate(value, max_len)` - Return ``value`` shortened to ``max_len`` characters with an ellipsis.
- `format_hint_line` (method, [`cli/autosuggest.py:342`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L342)) `def format_hint_line(suggestion)` - Build the dim hint string surfaced after each command.
- `render_hint_line` (method, [`cli/autosuggest.py:375`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L375)) `def render_hint_line(engine)` - Print one dim hint line for the engine's active suggestion.
- `_hint_console` (method, [`cli/autosuggest.py:411`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L411)) `def _hint_console()` - Return a lazily-initialised :class:`rich.console.Console`.
- `build_default_engine` (method, [`cli/autosuggest.py:427`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py#L427)) `def build_default_engine(advisor, chain, phase_priority)` - Wire the canonical provider chain used by the cmd2 shell.
- `_ChainEscExit` (class, [`cli/chain_mode.py:73`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/chain_mode.py#L73)) `class _ChainEscExit(Exception)` - Internal signal: the operator pressed ESC at the chain prompt.
- `_read_line_unix` (method, [`cli/chain_mode.py:77`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/chain_mode.py#L77)) `def _read_line_unix(prompt)` - Read one line in raw TTY mode, honouring ESC, Ctrl+C and backspace.
- `_read_line_windows` (method, [`cli/chain_mode.py:136`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/chain_mode.py#L136)) `def _read_line_windows(prompt)` - Read one line on Windows, honouring ESC, Ctrl+C and backspace.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 235
- Cross-boundary resolved imports (EXTRACTED): 133

## Connections

- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 4 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/chain_mode.py imports core/logging.py.
- [EXTRACTED] depends_on community 12 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/command_chain.py imports cli/reactive_hints.py.
- [EXTRACTED] depends_on community 3 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/command_explorer.py imports cli/palette.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette.py) via `subprocess` (2 hops)

## Open Questions

- What would break if the most connected file in cli: status_bar changed?
- Should cli: status_bar be split, given cohesion 0.51?

## Sources

- [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/__init__.py)
- [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/autosuggest.py)
- [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/chain_mode.py)
- [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/command_form.py)
- [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/commands/containers.py)
- [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/contextual_help.py)
- [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/graph_advisor.py)
- [`cli/graph_overlay.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/graph_overlay.py)
- [`cli/noise_verbs.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/noise_verbs.py)
- [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette.py)
- [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette_command.py)
- [`cli/palette_graph.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette_graph.py)
- [`cli/palette_overlay.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette_overlay.py)
- [`cli/palette_telemetry.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/palette_telemetry.py)
- [`cli/phase_labels.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/phase_labels.py)
- [`cli/protips.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/protips.py)
- [`cli/purple_tui.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/purple_tui.py)
- [`cli/reactive_hints.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/reactive_hints.py)
- [`cli/recommendation.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/recommendation.py)
- [`cli/recommendation_signals.py`](https://github.com/grisuno/LazyOwn/blob/a922d093bdbfa2fc4ca32fd34e7d7e401c97eca3/cli/recommendation_signals.py)
- *... and 41 more*
